---
name: knowledge-base-starter
description: Use when someone wants to start their own planning knowledge base, decision log, or "read first, append last" notes system for a project, or asks to scaffold a decisions.md, area map, and plan template that compounds across sessions.
---

# Knowledge Base Starter

Scaffold a small, personal knowledge base from one worked example so planning knowledge
compounds across sessions. The user customizes it freely afterward.

Prompt-first and agent-agnostic: no bundled scripts, hooks, validators, or shell commands.
Create files with your own native file-write tool. Paths are relative to the root the user
chooses; do not assume a path separator, operating system, or home directory.

## The Loop

- **Read first:** before work in an area, read the area's block in the map (`README.md`) and
  that area's "Currently active decisions", then search `decisions.md` for key terms.
- **Append last:** after work, record non-obvious choices as decisions and update the area's
  Next action.

## One-Time Scaffolding

This skill only scaffolds. It never upgrades, migrates, or rewrites an existing knowledge
base. Re-running only adds missing pieces (for example a new area), after confirmation.

## Flow

1. **Interview (at most 3 questions, each skippable; state the default you will use):**
   - Root location. Default: a `knowledge/` folder in the current project. Alternative: a
     separate folder or repository the user names.
   - First area name. Default: derived from the project or repo name.
   - Where the steering block goes. Default: the project's `AGENTS.md`, or `CLAUDE.md` if
     that is what the project already uses. Use a user-global agent file only if the user
     explicitly picks it.
2. **Check what exists** at the root and in the agent file. Never overwrite an existing file.
   If a target file exists, show a diff of the proposed change and ask before touching it.
3. **Confirm once.** Show in a single message: the root location, the full list of files to
   create, and the exact steering text (see below). Write nothing until the user agrees.
4. **Write the files** with your native file-write tool, filling placeholders from the
   interview and today's date. Use the templates in `templates/` (paths relative to this
   skill folder):
   - `templates/kb-readme.md` -> `<root>/README.md` (the map)
   - `templates/decisions.md` -> `<root>/<area>/decisions.md`
   - `templates/plan.md` -> `<root>/templates/plan.md` (the example plan template)
   - Steering block -> the chosen agent file, appended between the markers. If the file
     already contains a `knowledge-base:begin` marker (a rerun to add an area), leave the
     existing block unchanged and do not append another.
5. **Self-check** (below), fix gaps, then report what was written and how to customize it.

## Steering Block

Write this text verbatim at the end of the chosen agent file, substituting only `<root>`
(the area is resolved at use time). Include both marker lines so the block is easy to find
and remove:

```markdown
<!-- knowledge-base:begin -->
## Planning knowledge base

Knowledge lives in `<root>/`, one folder per area (the repo or component being worked on).
This block covers only writes to `<root>/`; it does not change what else you may edit.

Before starting work in an area:
- Read that area's block in `<root>/README.md` (status and next action), then the
  "Currently active decisions" list in that area's `decisions.md`.
- Search that `decisions.md` for the change's key terms and read every matching entry,
  including superseded ones, so rejected paths are not re-walked.

While working on a task that changes code, plans, or configuration:
- When you make a non-obvious choice, add a decision entry (Context, Decision, Rejected
  alternatives, Constraints) to the area's `decisions.md` right away.
- At the end of that work, update the area's Next action (with date) in `<root>/README.md`.

On read-only tasks (reviews, research, questions), do not write to `<root>/`; suggest the
entry or update instead. If the user says not to record something, don't.
<!-- knowledge-base:end -->
```

## Self-Check

After writing, verify by reading the files back:

- Every file has the content from its template, with no unfilled `<placeholder>` left except
  intentional ones in `templates/plan.md` and the illustrative "What lives where" tree in
  the map (leave that tree generic).
- The map lists the first area with Status, Next action (dated), and links to its
  `decisions.md`.
- `decisions.md` has the "Currently active decisions" list at the top, and the example entry
  has all four fields (Context, Decision, Rejected alternatives, Constraints) plus Status,
  Date, Refs, and is marked as an example to delete.
- The plan template has frontmatter (title, area, ticket, status, date, related_docs) and its
  sections.
- The agent file contains exactly one begin marker and one end marker, and its prior content
  is unchanged.
- No file outside the confirmed list was created or changed.

## Customizing

Tell the user: rename, add, or drop sections freely; add areas by repeating the map block
and creating another `<area>/decisions.md`. The templates are one example, not a standard.

## Guardrails

- Write only after the single confirmation. Never overwrite; diff and ask instead.
- Do not run shell commands, install tools, or add automation as part of this skill.
- Do not write to a user-global agent file unless explicitly asked.
- Do not read or copy someone else's knowledge base; scaffold from the bundled templates.
- Keep it minimal. Do not add areas, plans, or decisions the user did not ask for.

## Trigger Phrases

- "set up a knowledge base for my planning notes"
- "start a decisions log"
- "scaffold a read-first, append-last notes system"
- "add a new area to my knowledge base"

## Not a Trigger

Do not invoke to upgrade or migrate an existing knowledge base, to write a single plan or
decision into one that already exists, or for general documentation or README requests.
