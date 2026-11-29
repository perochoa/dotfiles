---
description: Read-only verification of the current state against a frozen requirements checklist
argument-hint: [optional scope, e.g. "R1-R4" or "only src/api"]
disable-model-invocation: true
---
# Verify

Arguments: $ARGUMENTS

1. **Locate the checklist.** Use `.handoff/requirements.md` in the main worktree's root (in git:
   `"$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")/.handoff/"`). If it
   doesn't exist, tell me to run `/extract-requirements` first and stop.

2. **Check it's ready.** If `Status` isn't `FROZEN`, or any Ambiguity has no answer, tell me and ask
   whether to proceed anyway. Verifying against a draft gives unstable results.

3. **Delegate to the `verifier` subagent** so the check runs with fresh context. Pass it:
   - the path to `requirements.md`
   - the scope (from the arguments, or "all items")
   - if this is a git repo: the output of `git status --short` and `git diff --stat` against the
     main branch, so it knows what changed
   Tell it to follow its instructions and output format exactly. Do not add your own opinions to its findings.

4. **Save the report.** Write the verifier's report verbatim to `.handoff/verification.md`, next to
   `requirements.md` (overwrite any previous one). This is the only file you may write.

5. **Show me:** the verdict line, the results table, and the blocking issues in full. For nits,
   just give the count and point to `verification.md`.

Do not fix anything in this command. Fixes happen in `/fix-blocking`.
