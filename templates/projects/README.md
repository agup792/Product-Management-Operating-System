# templates/projects/

Scaffolds for per-project files. `/start-project` and `/prd-generator` read from here when creating a new project workspace. The rules for the spec + PRD pair are in `docs/agent-implementation-spec-guidelines.md`.

## Files alongside this README

| File | Used by | Purpose |
|---|---|---|
| `brief.md` | `/start-project` | Problem statement, goals, scope, success criteria. Copied into a new project as the starting point. |
| `pm-notes.md` | `/start-project` | PM scratchpad. Hypotheses, decisions, open questions. |
| `input-references.md` | `/start-project` | Linked inputs and feature context. Filled in over time via `/import-inputs` plus manual edits. |
| `agent-implementation-spec.md` | `/prd-generator` | Complete requirements for new projects: numbered requirements, flows and states, data contracts, acceptance criteria, decisions and blockers. No publishing frontmatter. |
| `prd.md` | `/prd-generator` | The PRD summary scaffold for new projects, derived from the implementation spec. Includes the canonical Confluence/Jira frontmatter and an `Agent Handoff` section that links to the spec. |
| `prd-legacy.md` | `/prd-generator` | The full single-document PRD scaffold, for legacy projects that have no `Requirements Format: agent-spec-v1` marker and no implementation spec. |
| `competitor-analysis.md` | `/competitive-analysis` | Per-project competitor research scaffold. |

## Editing these templates

- Changes apply to **future** projects, not past ones.
- Keep frontmatter schemas in sync with `CLAUDE.md` and `inputs/SCHEMA.md`. If you add a field to `prd.md`'s jira block, update `prd-legacy.md` and CLAUDE.md too.
- If you find yourself wanting *per-project* changes, fix the project's local copy instead.

## Adding new templates

If a new template would be reused across many projects (say, `discovery-readout.md` or `launch-checklist.md`), add it here and update whichever skill should copy it.
