# Worked examples

Every call follows SKILL.md (absolute `-C` path, background run, heredoc prompt).

Second opinion on a design:
```bash
"${CLAUDE_SKILL_DIR}/scripts/codex-run.sh" ask -C "/path/to/project" --effort high <<'EOF'
Goal: assess the risks of moving session storage from Redis to Postgres.
Read src/session/ and its tests. Sessions expire by TTL and several app instances share the store; both must keep working (decided).
Do not modify files or install anything; analysis only.
Answer with risks ranked by severity, each with an ID and file:line evidence; list assumptions and anything you could not verify separately.
EOF
```

A diagnosis with a recipe (the wrapper adds the answer shape and sandbox notes):
```bash
"${CLAUDE_SKILL_DIR}/scripts/codex-run.sh" ask -C "/path/to/project" --recipe diagnose <<'EOF'
Goal: find why `npm test -- orders` fails since commit abc123 with "TypeError: total is undefined".
Read src/orders/ and test/orders.test.ts. I ran the test once (output above); I suspect the new discount code path (not verified).
Answer in Korean.
EOF
```

Built-in review of uncommitted changes:
```bash
"${CLAUDE_SKILL_DIR}/scripts/codex-run.sh" review -C "/path/to/project" --uncommitted
```

Adversarial review of a branch, with a focus (`challenge`):
```bash
"${CLAUDE_SKILL_DIR}/scripts/codex-run.sh" challenge -C "/path/to/project" --base main "the retry and refund paths"
```

Delegate a task that does not touch test infrastructure, with `--verify` (rule 4) and the `fix` recipe (it adds the report shape and "Do not commit."):
```bash
"${CLAUDE_SKILL_DIR}/scripts/codex-run.sh" delegate -C "/path/to/project" --recipe fix --verify "npm test" <<'EOF'
Add input validation to POST /users in src/routes/users.ts.
Done when a missing, empty or whitespace-only name returns 400 in the existing error-response shape and valid input behaves as before.
Add a test next to the existing route tests. Keep the current uncommitted changes; no new dependencies; do not change package.json or test config.
Run the route tests; if you cannot, report the command and why.
EOF
```

Follow-up on that session (read-only):
```bash
"${CLAUDE_SKILL_DIR}/scripts/codex-run.sh" resume -C "/path/to/project" <session-id> <<'EOF'
Since your last turn: nothing changed in the tree; I ran `npm test` and all 42 tests passed.
Why did you choose a regex over a schema library?
EOF
```
