---
name: retro
description: End-of-session retrospective — mine this conversation for corrections and lessons, and write them into the right rule files so they're never repeated
---

> Mirrored from .claude/commands/retro.md by scripts/sync-codex.sh — edit the
> source file and re-run the script; do not edit this copy.
> $ARGUMENTS below means: the text the user typed after $retro.


# /retro — Learning Flywheel

Review THIS ENTIRE CONVERSATION and extract every durable lesson, then persist each
one into the right file. Scope hint (optional): $ARGUMENTS

## What counts as a lesson

1. **Corrections:** every time the user corrected something I did or rejected an
   approach ("no, we use X", "don't do that", an edit they redid differently).
2. **Failures:** anything that failed on the first attempt where the cause is
   generalizable (wrong command, wrong assumption about the stack, flaky pattern).
3. **Stated preferences:** rules the user expressed in passing ("I prefer...",
   "always...", "never...").
4. **Discovered project facts:** non-obvious things learned about the codebase that
   future sessions will need again (quirks, gotchas, "X must happen before Y").

## What does NOT count

- One-off decisions specific to today's task.
- Anything already covered by an existing rule (check first!).
- Vague impressions without a concrete, actionable phrasing.

## Process

1. Scan the conversation and list candidate lessons.
2. For each candidate, read the existing rules (`.claude/rules/*.md`) and `CLAUDE.md`
   to check it isn't already covered. Skip duplicates. Sharpen a
   near-duplicate in place only in a file Routing lets you edit; otherwise add the
   sharper rule to a `local-*.md`.
3. Route each new lesson to the right home (see Routing below).
4. Write each lesson as ONE imperative line, optionally with a short "why". Match the
   style of the file it goes into.
5. Report: a compact list of what was added and where, what was skipped as duplicate,
   and anything ambiguous that needs the user's call.

## Routing

First decide which repo this is. It is **the template itself** only when ALL hold:
- `.claude/template-version` does not exist;
- `git remote get-url origin` ends in a repo named exactly `Claude_Codex_template`
  (ignore `.git`);
- `CLAUDE.md` still has the `<your-project-name>` placeholder.

Everything else is **a project** — a missing `template-version` alone proves
nothing (a project never synced has none). Unsure → treat it as a project.

**In a project:**
- Rules and lessons → `.claude/rules/local-<topic>.md` (e.g. `local-testing.md`).
  Extend an existing `local-*.md` on the topic before creating one. Lessons that
  matter only for some files get `paths:` frontmatter (format:
  `local-example.md`), so they don't load on every message.
- Project facts → the relevant section of `CLAUDE.md`, if `docs/template-files.md`
  lists it as project-owned (no such file → it is the project's).
- Never edit a file `docs/template-files.md` marks **template** (the other
  `.claude/rules/*.md`, skills, commands, `AGENTS.md`): sync would then see it as
  locally modified and stop updating it. A lesson that sharpens a template rule
  goes in a `local-*.md` too; if it would help every project, say so in the report.

**In the template itself:**
- Lessons that apply to every project → the matching shared file: `code-style.md`,
  `pr.md`, `workflow.md`, `delivery.md` or `reporting.md` in `.claude/rules/`, or
  the matching skill.
- Lessons only about maintaining the template → `.claude/rules/local-<topic>.md`.
  `CLAUDE.md` here is the starter file for new projects: no facts in it.

**In both:** machine-specific → suggest for `CLAUDE.local.md` (the user adds it).

## Lessons at handoff

A handoff (reporting.md, `/next`) proposes lessons without running this command:

1. Write the handoff first; it never waits for an answer about lessons.
2. List at most 3, only from real user corrections or repeated failures, not
   already covered by a rule. None → write "none".
3. One line each: `<lesson> → <target file>` (Routing above), in the handoff under
   "Lessons (proposed, not saved)" and in the reply, asking which to save.
4. Save only the ones the user approves, then mark them saved in the handoff.
   No answer → they stay proposed there; the next session may ask once more.

Be selective — five sharp rules beat twenty mushy ones. If the session produced no
durable lessons, say exactly that; do not invent rules to seem useful.
