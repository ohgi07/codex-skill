# Prompting without a recipe

Read this when no `--recipe` fits the task (see SKILL.md, "Writing the prompt"). A recipe adds these parts for you; without one, write them yourself after the four parts in SKILL.md.

## Answer shape

- `ask`: findings ranked by importance, each with an ID and `file:line` evidence; assumptions and unverified points listed separately.
- `delegate`: files changed, what was done, test results, open problems.

## Read-only runs (`ask`, `resume` without `--mode workspace-write`)

Also tell Codex:

- Put reports or patches in the final message, not in files: writes fail.
- A test or build that needs to write caches, snapshots or generated files is blocked by the sandbox. Report that as "could not run (sandbox)", distinct from a test that ran and failed.
- Its web search tool works, but commands that need network (installs, `curl`) fail in the sandbox.

If a test result matters, run it yourself and pass Codex the exact command and output.

## What the recipes add

The text lives in `skills/codex/recipes/` (`NAME.txt`, plus `_read-only.txt` for read-only runs). Your prompt becomes the `<task>` block; the recipe's blocks follow it:

- `review`: output contract (findings by severity with IDs, `file:line`, failure, fix; assumptions apart), grounding, second-order checks, a final materiality check.
- `diagnose`: output contract (root cause, evidence, smallest next step, causes ruled out), keep investigating without asking, no guessed facts, check the cause explains every symptom.
- `research`: output contract (facts with sources, recommendation, trade-offs, open questions), facts vs. inferences, citations.
- `fix`: output contract (changes, files, checks and results, risks), finish the fix, run checks and re-run on failure, smallest safe change, "Do not commit."
