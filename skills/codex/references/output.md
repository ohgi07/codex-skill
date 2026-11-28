# codex-run output, warnings and failures

## Layout

```
[codex <mode>] cwd=<dir> model=<model|default>
session: <id>

<Codex's final message>

--- git status after Codex ---
 M src/foo.ts
?? src/bar.ts

--- codex-run verification ---
files changed during the run: 2   (changes already present before the run and left alone: 1)
   M src/foo.ts   (+12 -3)
  ?? src/bar.ts   (new file, 40 lines; read it)
warnings:
  (none)
message hints (phrases worth checking in Codex's reply; not a verdict):
  - I could not run the e2e tests (sandbox)
(the list above was taken before --verify ran; files the command creates are not in it)
verify: PASSED  $ npm test
```

- `model=default` means no `-m` was given; the wrapper does not report the model actually used — `status <session-id>` does.
- `session:` appears whenever the run emitted a `thread.started` event, on success and on failure; use it with `resume <id>`. Never printed by `review` (Codex's review text follows the header as-is) or `status`.
- The `git status` trailer appears only for `delegate` / `resume --mode workspace-write` inside a git work tree, and only when Codex succeeded. It is a plain `git status --short`, so on a dirty tree it also lists pre-existing changes.
- The verification report appears for the same runs with or without git, and also when Codex fails or a resume started the wrong session.
  - **"files changed during the run"** compares the tree before and after (git status code + content hash of each listed path). It sees state, not authorship: anything else writing to the tree during the run shows up too, and a change only to the index with the same work-tree content is not seen. `[had changes before the run; the numbers include them]` marks a path that was already dirty.
  - Outside git it lists files modified since the run started (no deletions, at most 200, `.git` and `node_modules` skipped).
- **Warnings** are observed facts: non-zero Codex exit, no files changed, empty final message, HEAD moved, session was not resumed.
- **Message hints** are lines of Codex's reply matching "could not / skipped / failed / sandbox / 못했 …". The match is broad ("Fixed the sandbox issue" matches), so read the line before treating it as a problem.
- `verify:` is `PASSED`, `FAILED (exit N)`, `TIMED OUT after Ns`, `skipped (Codex failed)` or `skipped (session was not resumed)`, followed by the command's last 20 output lines. The file list is taken before the command runs. Without a `timeout` command on PATH it prints a note and runs without a time limit.

## Failures

Every failure the wrapper recognises prints one `codex-run: error=<kind> …` line on stderr. Go by that line: the
exit code alone cannot say who failed, because Codex's own exit code is passed through unchanged.

| `error=` | exit | what happened | what to do |
|---|---|---|---|
| `args` | 1 | bad arguments, missing `-C` directory, unknown session in `status` | fix the call; nothing ran |
| `codex_missing` | 2 | `codex` not on PATH | check the caller's PATH and get explicit user approval before installing the CLI |
| `usage_guard` | 3 | last recorded usage ≥ `CODEX_RUN_USAGE_LIMIT` | SKILL.md rule 11; nothing ran |
| `codex_exit codex_rc=N` | N | Codex itself failed | read the stderr tail and `--- partial output ---`; in write modes check the tree — nothing was rolled back |
| `session_mismatch requested=A started=B` | 1 | `resume A` started a new thread B without the earlier context | the answer is not printed; in write modes the change report still shows what B changed and `--verify` is skipped. Resume B only if its result is what you wanted, otherwise start over |
| `verify_failed verify_rc=N` | 4 | Codex succeeded, the `--verify` command failed | read the diff and the command output |
| `verify_timeout` | 4 | the `--verify` command exceeded `CODEX_RUN_VERIFY_TIMEOUT` | same |

On a Codex failure the wrapper prints the last 20 lines of Codex's stderr, error events from the event stream,
`--- partial output ---` if a partial message exists, and `codex-run: events log kept at <path>` (`ask` /
`delegate` / `resume`, only if the log is non-empty). The log is also kept on `session_mismatch`, and on success
with `CODEX_RUN_KEEP_LOG=1`.

`resume <SESSION_ID>` with no `thread.started` event at all only warns (`could not verify that session … was
resumed`); the exit code is unchanged.

`status` failures (live read failed, reset not used) exit 1 with their reason on the `resets:` / `reset:` line;
see `status.md`.

## “Model is not supported” with a ChatGPT account

A `codex_exit` can include “not supported when using Codex with a ChatGPT account” for a mistyped model ID
(slug), a model unavailable to the account, or an outdated CLI. Check the retained events log for the slug in
`error` or `turn.failed` and any preceding “Model metadata … not found” item. The metadata warning alone only
means the CLI used fallback metadata.

1. In the shell that ran the wrapper, run `"${CLAUDE_SKILL_DIR}/scripts/codex-run.sh" status -C "/path/to/project"`.
   Record the CLI path, version, login and configured model. Compare the rejected slug with the requested `-m` value or, if omitted,
   the config default. Check exact `slug` entries in `${CODEX_HOME:-$HOME/.codex}/models_cache.json` if present.
   Even a freshly written cache reflects the installed client's catalog. An absent entry cannot establish
   account eligibility. A minimal read-only `ask -m <known-working slug>` can confirm that the login works. Take
   that slug from an earlier successful session (`status <session-id>` shows its `model=`) or from
   `models_cache.json`; never guess a name.
2. For an npm installation, compare the installed version with `npm view @openai/codex version` (a read-only
   registry query). If a newer version exists, show both versions and ask for **explicit user approval** before
   running `npm install -g @openai/codex@latest`. For another installation method, use its updater only with
   the same approval. If the user declines, offer the known-working model for this run.
3. Check the installer's exit code and run wrapper `status` again in the original shell to verify the active
   path and version. On Windows, exit 0 with an `EPERM` cleanup warning can mean a running process still holds
   an old temporary executable. Codex processes started before the upgrade keep running the old binary until
   restarted. Let the user restart them when ready. If the app and terminal disagree, compare the CLI path and
   version in each.
4. In a fresh read-only `ask`, retry the exact rejected slug on the same login with a short prompt. If the
   configured default also failed, repeat without `-m`. Success after the version change strongly indicates
   the old CLI was the issue for that slug. If the current CLI still rejects it, check the spelling, re-read
   `models_cache.json` (the retry may have refreshed it), and ask the user to look at the models `/model` offers
   in an interactive `codex` session (it needs a terminal; the wrapper cannot run it). Report any unresolved
   availability question and get the user's agreement before substituting a model.
