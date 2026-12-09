# codex-skill

A [Claude Code](https://docs.claude.com/en/docs/claude-code) skill that lets Claude call the locally installed
[OpenAI Codex CLI](https://github.com/openai/codex) for a second opinion, a code review, or a delegated
implementation task — and then check Codex's work instead of taking its word for it.

You ask in plain language ("ask Codex what it thinks of this design", "codex 리뷰 해줘", "have Codex implement
this"), and Claude runs the wrapper script with the right mode, sandbox and prompt, then reports Codex's answer
separately from its own assessment.

## What it does

| mode | what Codex can do | typical request |
|---|---|---|
| `review` | read only | "Have Codex review my uncommitted changes" |
| `challenge` | read only | "Have Codex argue why this branch should not ship" |
| `ask` | read only | "Ask Codex for a second opinion on this approach" |
| `delegate` | edit files in the project | "Let Codex implement the validation" |
| `resume` | read only by default, write on request | "Ask Codex why it chose that" |
| `status` | nothing (reads local Codex state) | "How much Codex usage do I have left?" |

What the wrapper adds on top of `codex exec`:

- **Real sandboxing for read-only modes.** `ask`, `review` and read-only `resume` run with Codex's read-only
  sandbox and `approval_policy=never`, so a "just look" request cannot turn into file edits.
- **Verification after write runs.** `delegate` snapshots the tree before and after and prints which files Codex
  touched, which changes were already there, whether HEAD moved, and suspicious phrases in Codex's reply
  ("could not", "skipped"). `--verify "npm test"` runs your test command afterwards.
- **A usage guard.** Write runs and high-effort runs stop before starting when Codex's last recorded rate-limit
  usage is above a threshold (default 80%), so Claude asks you first.
- **Status without an API call.** `status` shows the Codex version, login, configured model and effort, and token
  totals of a past session from `~/.codex`; `status --resets` reads live limits and reset credits.
- **No silent commits.** Delegated prompts end with "Do not commit"; Claude reviews the diff and commits itself.
- **Failures that say who failed.** Every failure prints a `codex-run: error=<kind>` line (`usage_guard`,
  `codex_exit codex_rc=N`, `session_mismatch`, `verify_failed`, …), and the session id and change report are
  printed on failure paths too.
- **Adversarial review in a fixed shape.** `challenge` sends Codex the change with a "find the reasons not to
  ship" stance and a JSON schema, then prints a verdict and findings sorted by severity (file:lines, problem,
  fix, confidence). Claude only adds an optional focus sentence, so the call stays short on both sides.
- **Prompt recipes.** `--recipe review|diagnose|research|fix` (`ask`, `delegate`, `resume`) wraps Claude's task in
  fixed instructions for the answer shape, grounding and checks, plus the read-only sandbox notes, kept in
  `skills/codex/recipes/`. Claude writes only the task; the boilerplate costs no Claude tokens.
- **Multi-turn discussions.** "Discuss this with Codex" follows a fixed 2–3 round procedure on one session:
  independent review, counterpoints per claim, keep/revise/withdraw, then a summary of agreement and open issues.

`skills/codex/SKILL.md` holds the rules Claude follows, with details in `skills/codex/references/` that Claude reads
only when needed; `DESIGN.md` explains why the wrapper works the way it does.

## Requirements

- Claude Code
- Codex CLI on `PATH` and logged in (`npm i -g @openai/codex`, then `codex login`)
- Optional: Node.js, used by `challenge` to print Codex's JSON answer compactly (without it the JSON is shown
  as is). A Codex CLI installed with npm already brings it.
- bash 4 or newer, git, and coreutils. On Windows, the Git Bash that Claude Code uses is enough. On macOS the
  system bash (3.2) is too old; install a newer one, e.g. `brew install bash`.

Developed and tested on Windows with Git Bash. Other platforms should work wherever the requirements are met, but
have seen less testing.

## Install

This repository is a Claude Code plugin marketplace, so you install it by its GitHub address.

**Claude Code in a terminal** — enter these inside a Claude Code session:

```text
/plugin marketplace add ohgi07/codex-skill
/plugin install codex@codex-skill
```

From an ordinary shell prompt, the same thing is:

```bash
claude plugin marketplace add ohgi07/codex-skill
claude plugin install codex@codex-skill
```

**Claude Desktop (Code tab)** — open **Customize → Plugins → Add → Add marketplace**, choose **Add from a
repository**, paste `https://github.com/ohgi07/codex-skill`, then install **codex** from that marketplace.
Adding the marketplace alone does not install the plugin.

Start a new session afterwards. The skill shows up as `codex:codex`; you can also just say "ask Codex …".

To update later: `/plugin marketplace update codex-skill`.

## Using the wrapper directly

Claude normally runs it for you, but it works on its own too. From a clone of this repository:

```bash
skills/codex/scripts/codex-run.sh --help

skills/codex/scripts/codex-run.sh review -C "/path/to/project" --uncommitted

skills/codex/scripts/codex-run.sh ask -C "/path/to/project" --effort high <<'EOF'
What are the risks of moving session storage from Redis to Postgres? Read src/session/ first.
EOF
```

Environment variables: `CODEX_RUN_USAGE_LIMIT` (guard threshold in percent, or `off`), `CODEX_RUN_VERIFY_TIMEOUT`
(seconds, default 600), `CODEX_RUN_INLINE_DIFF_BYTES` (largest diff `challenge` sends inline, default 60000), `CODEX_RUN_KEEP_LOG=1` (keep the raw event log), and on Windows
`CODEX_RUN_WINDOWS_SANDBOX=elevated` (use Codex's elevated sandbox backend).

## Tests

```bash
bash tests/test-unit.sh    # offline; puts a fake `codex` on PATH
bash tests/test-smoke.sh   # calls the real Codex CLI and uses your Codex quota
```

## Notes

- `delegate` lets Codex change files on disk immediately, and `--verify` runs a command with your own permissions
  outside Codex's sandbox. Read the diff before trusting either.
- `status --use-reset` spends a rate-limit reset credit and cannot be undone. The skill tells Claude to do it only
  after you confirm.
- This is an independent project, not affiliated with OpenAI or Anthropic.

## License

[MIT](LICENSE)
