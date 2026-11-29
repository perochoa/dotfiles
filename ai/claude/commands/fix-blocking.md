---
description: Fix only the blocking issues from the latest verification report
argument-hint: [optional issue IDs, e.g. B1 B3]
disable-model-invocation: true
---
# Fix blocking issues

Arguments: $ARGUMENTS

1. **Locate the report.** Use `.handoff/verification.md` in the main worktree's root (in git:
   `"$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")/.handoff/"`). If there
   isn't one, tell me to run `/verify` first and stop.

2. **Pick the scope.** Fix the blocking issues listed (B1, B2…), or only the IDs I gave.
   If the report has no blocking issues, say so and stop.

3. **Fix, staying in scope:**
   - Change only what's needed to resolve each blocking issue.
   - Do **not** act on nits, refactor, restyle, rename, or touch unrelated files.
   - If a fix would mean changing or reinterpreting a requirement, or the right fix is unclear,
     stop and ask me.
   - Do not edit `requirements.md` or `verification.md`.

4. **Check each fix** using that requirement's "Verify by" method (run the test or command, check
   the file or section) and show me the result.

5. **Report:** for each issue fixed, give a line on what changed (file paths) and the check result.
   Do **not** declare the work complete. Tell me to run `/verify` again, because only a fresh
   verification decides that.
