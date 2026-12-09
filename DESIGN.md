# Codex skill for Claude Code — design

Date: 2026-09-16
Status: implemented (mode table updated with what the smoke test on Codex 0.154.0 / Windows actually required)

## Goal

Let Claude Code call the locally installed OpenAI Codex CLI (`codex` 0.154.0) for
two purposes:

1. **Second opinion / code review** — Codex reads the repo, never writes.
2. **Delegation** — Codex implements or modifies code in the workspace; Claude
   then verifies the result.

Follow-up turns on a prior Codex session are supported via `resume`.

## Non-goals

- MCP server / structured tool schema (may come later; the script is the seam).
- Streaming Codex's progress events into Claude — only the final message and a
  post-run `git status` matter.
- Any path that bypasses Codex's sandbox or approval flow.
- PowerShell twin (`codex-run.ps1`). Bash only; Claude Code on Windows already
  ships Git Bash.

## Deliverables

```
codex-skill/                          # the repo is a Claude Code plugin marketplace
├── .claude-plugin/marketplace.json   # marketplace "codex-skill" listing one plugin, source "./"
├── .claude-plugin/plugin.json        # plugin "codex"; skills live under ./skills/
├── skills/codex/SKILL.md             # when/how Claude uses it (core rules; loaded on every trigger)
├── skills/codex/references/          # read on demand: consult.md (multi-turn discussion), output.md, status.md,
│                                     #   prompting.md (no recipe), examples.md
├── skills/codex/recipes/             # --recipe text appended to the prompt (NAME.txt, _read-only.txt)
├── skills/codex/schemas/             # challenge.schema.json (--output-schema)
├── skills/codex/scripts/codex-run.sh # the wrapper (bash, Git Bash compatible)
├── DESIGN.md                         # this spec
├── tests/fake-codex                  # test double for the `codex` CLI, used by test-unit.sh
├── tests/test-unit.sh                # offline unit harness (no network; fake-codex on PATH)
├── tests/test-smoke.sh               # hits the real Codex API on the user's account; not run in CI
├── .gitattributes                    # forces LF line endings for the shell scripts on Windows
└── .gitignore                        # excludes tests/.work and other per-run scratch (git-ignored)
```

Installed as a user-scope plugin so it works in every project. Claude Code copies
the plugin into its own cache, so SKILL.md never hard-codes an install path: it
calls the wrapper as `"${CLAUDE_SKILL_DIR}/scripts/codex-run.sh"`, which Claude
Code fills in with the skill's folder when the skill loads.

## Script interface

```
codex-run.sh review   [-C DIR] [-m MODEL] [--effort X] [--uncommitted | --base BRANCH | --commit SHA]
codex-run.sh ask      [-C DIR] [-m MODEL] [--effort X] [--recipe NAME] [PROMPT | -]
codex-run.sh delegate [-C DIR] [-m MODEL] [--effort X] [--recipe fix] [PROMPT | -]
codex-run.sh resume   [-C DIR] [-m MODEL] [--effort X] (--last | SESSION_ID) [--mode read-only|workspace-write] [--recipe NAME] [PROMPT | -]
codex-run.sh status   [-C DIR] [--last | SESSION_ID] [--resets | --use-reset]
```

- `SESSION_ID` must be the UUID printed on the `session:` line; anything else
  (empty, thread names, values starting with `-`) is a usage error before
  codex is invoked. There is no `--` passthrough; a prompt that starts with
  `-` must be given on stdin.
- `PROMPT` is the last positional argument. Resolution rules:
  - PROMPT given → use it.
  - PROMPT is `-`, or omitted while stdin is piped → read stdin
    (heredoc-friendly, avoids shell quoting problems on Windows).
  - PROMPT omitted while stdin is a TTY → usage error immediately (never
    block a human at an interactive terminal waiting for stdin).
  - Resulting prompt empty or whitespace-only → usage error.
- `review` takes **no** PROMPT: in 0.154.0 `--uncommitted`, `--base`, `--commit`
  are mutually exclusive with the positional prompt (verified:
  `error: the argument '--uncommitted' cannot be used with '[PROMPT]'`).
  Free-form review instructions go through `ask`.
- `-C DIR` defaults to `$PWD`. The script `cd`s into DIR before invoking codex
  (needed because `exec resume` has no `-C`; also scopes `--last` to that repo).
- `-m MODEL` is passed through. `--effort X` becomes
  `-c model_reasoning_effort="X"`; X is a passthrough string, not validated by
  the wrapper (codex does not reject unknown values at startup either).
  Documented values: `low | medium | high` plus whatever the installed Codex
  accepts.
- `--color never` is always passed on subcommands that accept it.

## Mode → codex invocation

| mode | command | permissions |
|---|---|---|
| `review` | `codex exec -s read-only --color never review <target> -c sandbox_mode="read-only" RO PLAT` — default target `--uncommitted` | read-only, enforced by the wrapper (not assumed from the reviewer). `-s` lives on `exec` (the `review` subcommand has no `-s`); the `-c sandbox_mode` override is added on `review` as well so the guarantee does not depend on how the parent flag propagates. `-m` and `-c` are also accepted by the `review` subcommand itself (verified via `codex exec review --help`). |
| `ask` | `codex exec -s read-only RO PLAT --color never --json -o OUT --skip-git-repo-check -` | read-only |
| `challenge` | `codex exec -s read-only RO PLAT --color never --json -o OUT --output-schema SCHEMA --skip-git-repo-check -` with a prompt the wrapper builds (see "Challenge" below) | read-only, same policy as `ask`; needs a git work tree |
| `delegate` | `codex exec --approve-for-me PLAT --color never --json -o OUT --skip-git-repo-check -` | workspace-write; approval requests are routed through Codex automatic review, subject to the effective policy/config. **No explicit `-s`**: in 0.154.0 `--approve-for-me` is mutually exclusive with `--sandbox` (verified: `error: the argument '--sandbox <SANDBOX_MODE>' cannot be used with '--approve-for-me'`) and already selects the workspace-write sandbox. |
| `resume` | `codex exec resume (--last \| ID) POLICY PLAT --json -o OUT --skip-git-repo-check -` | resumes conversation context; execution permissions are resolved from **this** invocation, default `read-only` |
| `status` | `codex --version`, `codex login status`; otherwise reads `$CODEX_HOME/config.toml` and `$CODEX_HOME/sessions/**/rollout-*-<id>.jsonl` (verified layout, 0.154.0: `session_meta` line 1 with `cwd`/`thread_source`; `turn_context` with effective `model`/`effort`/`sandbox_policy`/`approval_policy`; `token_count` events with `total_token_usage` and `rate_limits`) | no `codex exec`, no API call, no sandbox needed. Header (version, login, config model/effort/reviewer, wrapper policy, rate limits from the newest `token_count`) plus, with `--last` (newest `thread_source: user` session whose cwd is DIR — the auto reviewer's `guardian_review` threads are skipped) or SESSION_ID, that session's model/sandbox/approval and token totals |
| `status --resets` / `--use-reset` | as `status`, plus `codex app-server` over stdio JSON-RPC (verified, 0.163.0): `initialize` → `initialized` → `account/rateLimits/read` (live `rateLimits` + `rateLimitResetCredits {availableCount, credits[]}`); `--use-reset` then sends `account/rateLimitResetCredit/consume {creditId, idempotencyKey}` for the soonest-expiring available credit and reads again. `creditId` is sent only when every credit row parsed (row count = `"resetType"` count, each row has `id`/`status`/`expiresAt`) and the available rows equal `availableCount`; otherwise (count only, capped list, braces inside a string) it is omitted and the server picks. Each RPC has an absolute 60s deadline (`CODEX_RUN_RPC_TIMEOUT`) that interleaved notifications do not extend; on close the server gets stdin EOF, 5s (`CODEX_RUN_APP_GRACE`), SIGTERM, another 5s, then SIGKILL. Parsing uses bash regexes and avoids `$(...)` in the hot paths (each fork costs ~30ms on Windows) | API call on the user's account, no sandbox, no `exec`. The live `limits:` line replaces the recorded one; if the read fails, the recorded line is shown with `resets:  unavailable: <reason>` and exit 1. `--use-reset` spends a credit (irreversible): outcome `reset` / `alreadyRedeemed` exit 0, `nothingToReset` / `noCredit` / anything else exit 1. A fresh UUIDv4 idempotency key per run, so a re-run is a new attempt |

Where:

- `RO` = `-c approval_policy="never"` — removes the only path out of a read-only sandbox (an approved escalation). Verified: with the user's `approvals_reviewer = "auto_review"` config and without `RO`, a read-only run still wrote a file.
- `POLICY` for `resume` = `-c sandbox_mode="read-only" RO` (default) or, for `--mode workspace-write`, `-c sandbox_mode="workspace-write" -c approval_policy="on-request" -c approvals_reviewer="auto_review"` — exactly what `--approve-for-me` expands to in 0.154.0 (from the binary's own strings), spelled out because `exec resume` has no such flag.
- `PLAT` = `-c windows.sandbox="<level>"` on Windows only (`$OSTYPE` is `msys*` or `cygwin*`), level from `CODEX_RUN_WINDOWS_SANDBOX` (`unelevated` default, `elevated` allowed, anything else is a usage error). See "Windows sandbox" below.

### Windows sandbox

Smoke-testing on the user's Windows 10 machine showed that Codex 0.154.0 has **no OS sandbox on Windows unless its Windows sandbox backend is enabled** (`[windows] sandbox = "unelevated" | "elevated"` in config.toml; docs: learn.chatgpt.com/docs/windows/windows-sandbox). Without it:

- `-s read-only` on its own did not stop a write (`codex exec -s read-only "create a.txt"` → file created; the command ran through PowerShell, no approval event, `auto_review` in effect).
- `-s read-only -c approval_policy="never"` stopped the write but also every read (`Get-Content` "blocked by policy"), because PowerShell commands are not in Codex's safe-command list. Same with `--ignore-user-config`.

With `-c windows.sandbox="unelevated"` (restricted token + ACL boundary, no admin needed), read-only is enforced by the OS: reads and directory listings succeed, and `[System.IO.File]::WriteAllText`, `Set-Content`, `New-Item` and `cmd /c echo >` all fail with `UnauthorizedAccessException`; `--approve-for-me` still writes inside the workspace. The wrapper therefore passes it on every Windows invocation rather than depending on the user's config.toml. Sandboxed commands have no network access, so `curl`/installs fail in `ask`/`review`; the wrapper passes `--search` on every call, and the `web_search` tool runs on OpenAI's side, so Codex can still search the web.

Facts about `codex exec resume` in 0.154.0 that drive the design (verified via
`--help`): it accepts `-m`, `--json`, `-o`, `--skip-git-repo-check`, `-c`; it
does **not** accept `-s/--sandbox`, `-C`, or `--approve-for-me`. Hence the
sandbox is enforced with `-c sandbox_mode=...` and the default is `read-only`
so `ask → resume` can never silently gain write access.
`--mode workspace-write` must be explicit.

(Resolved during the smoke test: the approval keys 0.154.0 honours are
`approval_policy` and `approvals_reviewer`; see the mode table above.)

The wrapper never emits `--dangerously-bypass-approvals-and-sandbox` or
`--dangerously-bypass-hook-trust`, and no caller-supplied value can reach argv
as a flag: positionals are validated (SESSION_ID must be a UUID, `review`
takes none), option values may not start with `-`, there is no `--`
passthrough, and the prompt travels on stdin. (`codex exec resume` does
accept the bypass flag if handed one — verified — which is why the
positional validation matters.)

Sandbox invariants the wrapper guarantees on its own, without relying on Codex
subcommand defaults or the user's config.toml: `review` and `ask` always carry
`-s read-only` plus `approval_policy="never"`; `resume` always carries an
explicit `-c sandbox_mode=...` plus the matching approval policy; on Windows
every mode carries `-c windows.sandbox=...`; only `delegate` and
`resume --mode workspace-write` can write.

### Resume session verification

`SESSION_ID` is validated as a UUID by the wrapper, in `parse_args`, before
codex is ever invoked (see "Script interface" above): an empty string, a
thread name, or any other non-UUID value is a usage error, exit 1. This
replaces the earlier design where a non-UUID id (or an empty one) was passed
straight through to codex and only caught later, if at all, by the
`thread_id` comparison below — that comparison now only ever compares two
UUIDs.

Codex has been observed to start a fresh thread when given a non-existent
session id instead of failing. To prevent a silent "resume" that is actually
a new session, an explicit-`SESSION_ID` resume compares the requested id with
the `thread_id` in the `thread.started` event of the JSONL stream:

```
requested SESSION_ID = A
thread.started.thread_id = B
A != B  →  stderr error, exit 1, keep JSONL
```

If the JSONL stream has no `thread.started` event at all (empty `thread_id`),
the comparison cannot run: the wrapper prints a warning to stderr
(`could not verify that session ... was resumed`) but does not fail the call,
since the underlying run may still have succeeded.

`--last` is excluded from this check (the expected id is not known in
advance); passing `--last` together with a SESSION_ID-shaped positional
argument is itself a usage error (exit 1, "not both") rather than silently
picking one.

### No `jq` dependency

Git Bash does not guarantee `jq`. The only JSON the wrapper needs to read is
the `thread.started` event, which is a flat one-line object:

```json
{"type":"thread.started","thread_id":"019d..."}
```

Extract `thread_id` with `sed`/`grep`, not `jq`.

## Output contract (stdout)

```
[codex <mode>] cwd=<DIR> model=<model or "default">
session: <thread id>          # parsed from the --json `thread.started` event; line omitted if not found

<final assistant message from the -o file>

--- git status after Codex ---   # delegate, and resume with --mode workspace-write; only if DIR is a git repo
 M src/foo.ts
?? src/bar.ts
```

- `session:` is printed on every path where the event stream has a
  `thread.started` event, Codex failures included (a follow-up `resume` needs it).
- The trailer is deliberately named "git status after Codex": on an already
  dirty repo it cannot distinguish Codex's edits from pre-existing ones.
  Claude still runs `git diff` itself; the verification report below only
  narrows down where to look.
- After the trailer, write runs (delegate, resume `--mode workspace-write`)
  print a `--- codex-run verification ---` report, also when Codex fails:
  - Snapshot: before the run, every path `git status --porcelain -z` lists,
    with its XY status and the `git hash-object` of the file on disk; after
    the run the same. A path whose entry differs is reported as "changed during
    the run" (the snapshot sees state, not authorship); equal entries are
    counted as "left alone". Outside git: files newer than a marker
    file (no `.git`/`node_modules`, at most 200).
  - HEAD before/after, with `git log` of any new commits (rule 8).
  - Warnings (observed facts only): non-zero exit, no files changed, empty
    final message, HEAD moved, session was not resumed.
  - Message hints, printed apart from the warnings: lines of the final message
    matching "could not / skipped / failed / sandbox ...". The pattern is broad
    on purpose and matches success sentences too, so it is not a warning.
  - Also printed when `resume SESSION_ID` started a different thread in write
    mode: files may already have changed there. `--verify` is skipped then.
  - `--verify CMD` runs after a successful Codex run, in DIR, outside Codex's
    sandbox, bounded by `CODEX_RUN_VERIFY_TIMEOUT` (600s). Failure or timeout
    makes the wrapper exit 4; Codex's own failures keep Codex's exit code. The
    file list is taken before the command runs (stated in the report). The
    command runs before Claude has read the diff, so SKILL.md limits it to
    tasks that do not touch build/test/CI files.

### `error=<kind>` line

Exit codes cannot identify the failing party: Codex's own exit code is passed
through and the npm launcher reserves no range for wrappers. Every failure the
wrapper recognises therefore also prints one `codex-run: error=<kind> [k=v ...]`
line on stderr: `args`, `codex_missing`, `usage_guard`, `codex_exit codex_rc=N`,
`session_mismatch requested=A started=B`, `verify_failed verify_rc=N`,
`verify_timeout`. A full JSON envelope was considered and rejected: the consumer
is an LLM reading text, and assembling JSON in bash adds escaping risk.

## Usage guard

`delegate`, `resume --mode workspace-write` and any run with `--effort
high|xhigh|max` first read the last rate-limit reading Codex recorded in
`$CODEX_HOME/sessions` (the same offline source as `status`): the newest
`token_count` event of the most recently *written* rollout file. Rollout file
names carry the session's creation time, and a resumed session appends to its
original file, so ordering by name would pick a stale reading. (Needs GNU
`find -printf`; with BSD find the name order is the fallback.) If a window is at
or above `CODEX_RUN_USAGE_LIMIT` percent (default 80, `off` disables), the
wrapper exits 3 before starting anything, so Claude can ask the user. A window
whose `resets_at` is already past is skipped, since that reading is stale.
`--ignore-usage` bypasses the check. The reading is not live; `status
--resets` gives live numbers.
- `review` has no `--json`/`-o`; its stdout is passed through unchanged after
  the header line.

## Challenge

An adversarial review: the same targets as `review`, but Codex is told to look for the strongest reasons the
change should not ship, and must answer in `skills/codex/schemas/challenge.schema.json` (`--output-schema`,
verified on Codex 0.172.0): `verdict` (`ship` | `needs-attention`), `summary`, `findings[]` (severity, title,
file, line range, failure, recommendation, confidence) and `open_questions[]`.

Idea taken from the OpenAI Codex plugin for Claude Code (`/codex:adversarial-review`), rebuilt for this wrapper
with its own prompt and schema. What differs, and why:

- **The wrapper writes the prompt, not Claude.** Claude passes at most a short FOCUS sentence. SKILL.md gains
  one table row, and Claude writes no review prompt, so the Claude-side token cost per call goes down.
- **The change goes in the prompt** when `git diff` (or `git show`) is at most `CODEX_RUN_INLINE_DIFF_BYTES`
  (default 60000); a larger one is replaced by the `--stat` list and the command to run. Untracked files are
  listed (up to 50) for Codex to read. A target with no changes prints `nothing to challenge` and exits 0
  without calling Codex. The git calls use `--no-ext-diff`, `color.ui=never` and `core.quotepath=off`.
- **Compact rendering.** The JSON answer is printed as a verdict, findings sorted critical → low and open
  questions, by a short node script fed on stdin (Git Bash rewrites path-like arguments for Windows programs).
  No reasoning summary is printed. Without node, or when the answer is not the schema, the raw text is shown
  with a warning; exit status stays Codex's.
- **Not taken:** the background job registry, the stop-time review gate and the rescue subagent. Each adds
  Claude turns or context per use.

## Recipes

`--recipe NAME` (`ask`, `delegate`, `resume`) turns the prompt into a `<task>` block and appends
`skills/codex/recipes/NAME.txt`; read-only runs also get `recipes/_read-only.txt` (writes fail, no network
for shell commands, report "could not run (sandbox)"). Recipes: `review`, `diagnose`, `research` (read-only
runs only) and `fix` (write runs only; ends with "Do not commit."). A recipe used with the wrong kind of run
is a usage error, so a read-only recipe never tells a write run it cannot write, and `fix` never asks a
read-only run to edit. The header shows ` recipe=NAME`.

Idea taken from the OpenAI Codex plugin's prompting skill (XML blocks for output contracts, follow-through,
verification, grounding and scope), written anew for this wrapper. The point is token cost on Claude's side:
the plugin has Claude (or a subagent) compose these blocks per call; here they live in files the wrapper
reads, SKILL.md names the four recipes in one paragraph, and the answer-shape and sandbox guidance Claude
used to write by hand moved to `references/prompting.md`, read only when no recipe fits.

The recipe text is read from the skill folder found from the script's own path before `cd DIR`, so a
relative wrapper path works; challenge's schema uses the same root.

## Raw JSONL log

- `umask 077` is set before any temp file is created, so the JSONL and the
  `-o` output file are owner-readable only on Unix-like filesystems.
- Created with `mktemp` under `${TMPDIR:-/tmp}/codex-run/`.
- **Success:** deleted.
- **Failure:** kept; path printed to stderr.
- `CODEX_RUN_KEEP_LOG=1`: kept regardless; path printed to stderr.

Rationale: the event stream can contain prompts, file contents and model
output; it should not accumulate silently.

## Error handling

| condition | behaviour |
|---|---|
| `codex` not on PATH | message on stderr, exit 2 |
| no mode / unknown mode | usage, exit 1 |
| `review` with more than one of `--uncommitted/--base/--commit`, or a PROMPT | usage, exit 1 |
| `resume` without `--last` or SESSION_ID, or `--mode` outside the two values | usage, exit 1 |
| `resume SESSION_ID` not a UUID (empty, thread name, or otherwise malformed) | usage, exit 1, codex never invoked |
| `resume --last` together with a UUID-shaped positional argument | usage, exit 1 ("pass either --last or SESSION_ID, not both") |
| option value for `-C`/`-m`/`--effort`/`--base`/`--commit`/`--mode` starts with `-` | usage, exit 1 (reuses that option's "needs a ..." message), codex never invoked |
| PROMPT omitted and stdin is a TTY (ask/delegate/resume) | usage, exit 1 |
| empty or whitespace-only prompt for ask/delegate/resume | usage, exit 1 |
| `-C DIR` missing | message, exit 1 (before invoking codex) |
| codex exits non-zero | `session:` line if known, `error=codex_exit codex_rc=N`, last 20 lines of codex stderr, partial `-o` content if present, exit with codex's code, keep JSONL |
| `review` fails | same as above, except the (always-empty, since `review` writes no JSONL) events log is not kept |
| `resume SESSION_ID` emitted a different `thread_id` | stderr error + `error=session_mismatch`, `session:` line naming the new thread, exit 1, keep JSONL; write mode still prints the change report and skips `--verify` |
| `resume SESSION_ID` given but no `thread.started` event in the stream | warning on stderr, exit code unchanged (cannot verify, does not fail the call) |

## SKILL.md contents

Frontmatter `name: codex`, description listing the triggers.

Triggers (deliberately narrow so generic "think about it differently" requests
do not fire):
`codex`, `코덱스`, `codex 리뷰`, `codex한테 시켜/맡겨`, `코덱스한테도 물어봐`,
`Codex second opinion`, "다른 모델, 특히 Codex 의견".

Rules for Claude:
1. Always pass `-C` with the absolute project path; feed prompts via heredoc on stdin.
2. Bash tool `run_in_background: true` with `timeout: 7200000`; report when done.
3. After `delegate` (or `resume --mode workspace-write`): run `git diff` and
   review the changes yourself before telling the user it's done — Codex's
   output is a proposal, not a verified result.
4. Present Codex's answer attributed as Codex's; keep your own assessment separate.
5. Never edit the script to add bypass flags.
6. `resume` defaults to read-only; pass `--mode workspace-write` only when the
   follow-up is meant to edit files.

Mode table with one example each.

## Test plan (executed during implementation)

1. **Usage validation** (no codex invoked): no args; unknown mode;
   `review --base x --commit y`; `review "prompt"`; `resume` with no target;
   `ask` with empty stdin; `ask` with whitespace-only stdin; `ask` with no
   PROMPT and stdin attached to a TTY (simulated with `script`/`</dev/tty`
   where available, otherwise by asserting the `[ -t 0 ]` branch in a unit
   harness); `-C /nonexistent`.
2. **ask / session extraction** — temp dir, trivial prompt → answer printed,
   `session:` line present, JSONL deleted on success.
3. **delegate / write / status** — temp git repo, "create hello.txt containing hi"
   → file exists, trailer shows `?? hello.txt`. Capture SESSION_ID.
4. **resume read-only** — `resume -C "$repo" "$SESSION_ID" "create should-not-exist.txt"`
   with default mode → file does not exist afterwards.
5. **resume workspace-write** — `resume -C "$repo" "$SESSION_ID" --mode workspace-write "create resumed.txt"`
   → file exists. If it stalls on approval, investigate the real `-c` key (see above).
6. **`--last` repo scoping** — `resume -C "$repo" --last "..."` inside the repo
   resumes the expected session (compare the printed `session:` id).
7. **review** — `review -C "$repo" --uncommitted` → review text printed.
8. **failure path** — force a codex error (e.g. `-m nonexistent-model`) → stderr
   tail shown, non-zero exit, JSONL path printed and file kept.
9. **bogus SESSION_ID** — `resume -C "$repo" 00000000-0000-0000-0000-000000000000 "hi"`
   → must not silently succeed as a fresh session: either Codex itself errors,
   or the wrapper detects the `thread_id` mismatch and exits 1 with the JSONL kept.

Tests 2–9 hit the real Codex API on the user's account; keep prompts tiny.
