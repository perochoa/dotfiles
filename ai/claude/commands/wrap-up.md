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
   page counts against any limits in `.handoff/requirements.md`.

2. **Requirements status.** If `.handoff/requirements.md` exists, read `.handoff/verification.md`.
   Note the verdict and whether files changed after that report (if so, say that `/verify` should be
   re-run). Don't run a full verification here.

3. **Project state.**
   - Git repo: run `git status`. List uncommitted, untracked, and stray files (debug scripts, temp
     output, scratch files). Ask before deleting anything.
   - No git: list files modified in this session and any scratch files left behind.

4. **Handoff → `.handoff/<branch>.md`.** The handoff is local and lives in the project's `.handoff/` folder.
   - **Name:** the current branch with `/` replaced by `-` (`feat/room-creation` →
     `.handoff/feat-room-creation.md`). On `main` or with no git, use the doc for the topic we worked
     on, or name it after the branch the work is headed for.
   - **Location:** in the main worktree, so it survives removing linked worktrees:
     `"$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")/.handoff/"`.
   - **Keep it local:** unless the repo already tracks `.handoff/`, make sure `/.handoff/` is listed in
     `$(git rev-parse --git-common-dir)/info/exclude` (add it if missing). Never use `.gitignore`,
     never `git add -f` it.
   - **Rewrite it in place**, don't append. Remove anything no longer true. Keep it short, and record
     facts the code and git history don't already show. No secrets or credentials.

   ```markdown
   # <branch>

   ## Goal

   ## Status
   <!-- done / in progress (with file paths) / next, as checklists; latest /verify verdict and open FAIL / CAN'T VERIFY items -->

   ## Decisions
   <!-- with the why -->

   ## Gotchas
   <!-- dead ends, surprises, commands that matter -->

   ## Key files

   ## Open questions
   ```

   When the work is merged or abandoned, set `Status` to done or abandoned.

5. **Lasting project facts.** If the project already has a `CLAUDE.md`, add only lasting
   facts a future session needs there (conventions, commands, gotchas that outlive this branch) and
   remove anything we found to be wrong. Don't create one for this; branch-specific state goes in
   the handoff. Don't commit it unless the repo already tracks it.

6. **Other docs.** Update README or other docs if behaviour, usage, or structure changed.

7. **Save the state.**
   - Git: propose a commit for the finished work and commit once I approve. Follow the git rules in
     `~/.claude/CLAUDE.md`. Never on `main`; message `<branch>: <lowercase subject>`; no AI
     attribution. Never stage `.handoff/` or local AI config. Don't push.
   - No git: suggest a versioned copy or backup of the main deliverable (e.g. `draft-v3`).

8. **Finish** with a 3-line summary, the handoff path, and say clearly whether it's safe to `/clear`
   (meaning nothing uncommitted or unsaved that matters).
