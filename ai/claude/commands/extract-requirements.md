---
description: Extract a fixed, verifiable requirements checklist from a brief, outline, assignment, or spec
argument-hint: <path to brief/outline file or its folder>
disable-model-invocation: true
---
# Extract requirements

Source: $ARGUMENTS

## Find the source
- If a file path was given, use it. If a folder was given, use every brief-like file in it
  (outline, assignment, brief, spec, rubric, instructions) and list which ones you read.
- If nothing was given, look under `docs/` for likely brief files and **ask me which to use**. Don't guess.

## Rules
- Write exactly one file: `.handoff/requirements.md`, in the main worktree's root (in git:
  `"$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")/.handoff/"`). It's local:
  unless the repo already tracks `.handoff/`, make sure `/.handoff/` is listed in
  `$(git rev-parse --git-common-dir)/info/exclude` (never `.gitignore`).
- If `.handoff/requirements.md` already exists, it may be FROZEN. Show me a summary of what would change and
  **ask before overwriting**. Preserve any answers I've already written under Ambiguities.
- Do not edit the source brief. Do not create or change any implementation, content, or draft files.
- Only include requirements supported by the source text. Do not invent requirements, best practices,
  or "nice to haves". If something is implied but not stated, put it under Ambiguities as a question.
- Every item must be checkable as met / not met. Rewrite vague wording into a testable statement,
  but keep the Source quote so I can check your rewrite against the original.

## What to extract (include the implicit items too)
- **R — Requirements**: what the work must do or contain (features, behaviour, sections, topics, analyses).
- **D — Deliverables**: every artifact to hand in (code, report, README, diagrams, slides, video, data).
- **S — Submission & format rules**: file names, formats, folder/zip structure, language/version,
  allowed libraries or sources, word/page limits, citation style, due-date-related rules.
- **Q — Quality criteria**: rubric criteria that need judgment. Phrase each as a meets/doesn't-meet bar
  using the rubric's own descriptor for a passing/target level (e.g. "Addresses at least one
  counterargument with a cited source"), never as "is good/strong/clear".

## Output format for requirements.md

```markdown
# Requirements: <project name>

- **Source:** <path(s) read>
- **Status:** DRAFT  <!-- change to FROZEN after review; only change when the brief changes -->
- **Last updated:** <YYYY-MM-DD>

## Requirements

### R1: <short title>
- **Requirement:** <one testable statement>
- **Source:** "<short exact quote>" (<section/page>)
- **Verify by:** <test name / command / file-exists check / section+page check / manual review>
- **Weight:** <rubric marks or %, or "not stated">

<!-- repeat for every R, then ## Deliverables (D1…), ## Submission & format (S1…), ## Quality criteria (Q1…) -->

## Ambiguities
- **A1.** <question>. Affects: <IDs>
  - **Answer:** _(to fill in)_

## Not requirements
- <things mentioned as optional, suggested, or examples only, with a source quote>
```

## When done
Reply with: the counts per category, the total weight covered (if a rubric exists), the full list of
Ambiguities, and a reminder that I should review the file, answer the ambiguities, and set
`Status: FROZEN` before running `/verify`.
