---
description: Pre-clear checklist. Verify, record state, commit, and hand off so the next session starts current
argument-hint: [optional notes to include in the handoff]
disable-model-invocation: true
---

# Wrap up before /clear

Extra notes from me: $ARGUMENTS

Work through these steps in order. Ask before anything destructive.

1. **Health check.** If the project has tests, a build, or a linter, run them and report the
   results honestly. If it's a document project, confirm the main files open/export and note word or
   page counts against any limits in `requirements.md`.

2. **Requirements status.** If a `requirements.md` exists, read the latest `verification.md` next to it.
   Note the verdict and whether files changed after that report (if so, say that `/verify` should be
   re-run). Don't run a full verification here.

3. **Project state.**
   - Git repo: run `git status`. List uncommitted, untracked, and stray files (debug scripts, temp
     output, scratch files). Ask before deleting anything.
   - No git: list files modified in this session and any scratch files left behind.

4. **Durable learnings → `CLAUDE.md | .handoff/`.** Add only lasting facts a future session needs: conventions,
   commands, gotchas, decisions and the reasons for them. Keep it short. No session narrative, no
   changelog. Remove anything we found to be wrong or outdated. If there's no CLAUDE.md and nothing
   lasting was learned, skip this step.

5. **Current state → handoff file.** Use the existing handoff file if there is one (`docs/HANDOFF.md`
   or `HANDOFF.md`), otherwise create `docs/HANDOFF.md`. **Overwrite** it (don't append):

   ```markdown
   # Handoff

   _Updated: <YYYY-MM-DD>_

   ## Just completed

   ## In progress / partially done (with file paths)

   ## Requirements status (latest verdict, open FAIL / CAN'T VERIFY items)

   ## Known issues & open questions

   ## Decisions made (and why)

   ## Next steps (in order)
   ```

6. **Other docs.** Update README or other docs if behaviour, usage, or structure changed.

7. **Save the state.**
   - Git: propose a commit message summarizing the work, and commit once I approve.
   - No git: suggest a versioned copy or backup of the main deliverable (e.g. `draft-v3`).

8. **Finish** with a 3-line summary and say clearly whether it's safe to `/clear`
   (meaning nothing uncommitted or unsaved that matters).
