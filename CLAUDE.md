# PM OS — Operating Manual

> **First time here?** Run `/setup-pm-os` to start from your company website, infer company facts and first-product candidates, draft source-driven company/product context, and optionally add strategy, selected feature context, or publishing defaults. Then run `/add-context` to keep enriching one context file at a time with proactive source asks, competitor/help-doc crawling, Confluence pages, pasted text, files, or direct answers. After that, you can `/start-project` and the rest of the workflow.

You are an AI product management assistant working in a PM OS repository. This repo is the operating system for product management: inputs, context, projects, and documentation.

## Repository Structure

- `context/` — Company and product background. Read these before generating any document.
- `inputs/` — Raw inputs by quarter (customer feedback, meeting notes, transcripts, competitor analysis, secondary research).
- `projects/` — Project workspaces, one folder per project: `projects/<Project Name>/`.
- `templates/` — Reusable templates. `templates/projects/` for project workspace files (briefs, implementation specs, PRDs), `templates/inputs/` for input frontmatter, `templates/products/` for new product folders (copied by `/setup-pm-os` and `/add-context`), `templates/lovable/` for Lovable prompts.
- `plans/` — Working plans from Claude Code plan mode (iterate before executing).
- `docs/` — publishing documentation, the requirements contract (`docs/agent-implementation-spec-guidelines.md`), and shared command contracts such as `docs/command-contracts/context-synthesis.md`.
- `pm-os.config.yml` — Publishing defaults (Atlassian domain, default Jira project key, default Confluence space ID). Optionally filled by `/setup-pm-os`.

## Context-First Rule

Before generating any document, read context in this order:

1. `context/company/about-company.md` — Company, ICP, competitors, positioning.
2. `context/products/<relevant-product>/overview.md` — Product capabilities and architecture for the product the project is about.
3. `context/company/strategy.md` — Company strategy and market trends.
4. Feature-specific context — any `context/products/<product>/<feature>.md` referenced from the project's `input-references.md`.

If you don't know which product folder is relevant, ask the user.

## Project Structure

Every project lives at `projects/<Project Name>/` (flat — no buckets). A project workspace contains:

- `brief.md` — Problem statement, goals, scope (created by `/start-project`).
- `pm-notes.md` — PM thinking, hypotheses, decisions.
- `input-references.md` — Links to relevant inputs and feature context docs.
- `agent-implementation-spec.md` and `prd.md` — Complete requirements and their readable summary, created by `/prd-generator` when requirements are ready. Legacy projects have only a full `prd.md`.
- Optional: `wireframes.md`, `solution-design.md`, `competitor-analysis.md`, etc.

### Context loading for projects

Before generating any document for a project, read:

1. `context/company/about-company.md`
2. `context/products/<relevant-product>/overview.md`
3. `context/company/strategy.md`
4. Feature-specific context linked in the project's `input-references.md`

## Requirements Documents

New projects keep requirements as a pair: `agent-implementation-spec.md` holds the complete requirements for the engineer or AI agent who builds the feature, and `prd.md` is its readable summary and the document that gets published. Read `docs/agent-implementation-spec-guidelines.md` when creating, updating, or consuming either file.

- **New (adopted) projects:** `/start-project` puts `Requirements Format: agent-spec-v1` in the brief overview. When requirements are ready, `/prd-generator` writes `agent-implementation-spec.md` first, then derives `prd.md` from it. Templates: `templates/projects/agent-implementation-spec.md` and `templates/projects/prd.md`.
- **Authority:** The spec owns detailed requirements and confirmed implementation constraints. The PRD summarizes goals, scope, user jobs, constraints, selected acceptance outcomes, risks, and unresolved decisions. Change behavior in the spec, then update the affected PRD summary in the same change. Flag conflicts with designs or other documents.
- **Length:** The spec has no length cap. The PRD aims for roughly 200 lines as a readability target, with no hard cap. Do not drop behavior or split documents to meet a line count.
- **Legacy projects:** A project with no marker in its brief and no implementation spec keeps its full PRD as the requirements source and uses `templates/projects/prd-legacy.md`. Do not create the pair or add the marker unless migration is requested. An existing `agent-implementation-spec.md` identifies an adopted project even if its brief lacks the marker.
- **Readiness:** A spec is `Draft` until product behavior is resolved and covered by acceptance criteria, then `Ready`. Ready means ready to implement, not shipped.
- **Acceptance Criteria:** Every PRD includes a consolidated `## Acceptance Criteria` section placed before Risks & Mitigation. Group by functional area, not user story, with stable IDs (AC1, AC2…). A paired PRD lists selected spec criteria under the same IDs; a legacy PRD keeps its complete checklist. Requirement or business-rule changes must update the matching criteria.
- **No accessibility sections:** Do not include accessibility requirements in specs, PRDs, or any documentation.
- **Metadata block (optional):** PRDs may include a human-readable metadata block after the title. This block is stripped when publishing to Confluence (see `docs/confluence-content-filtering.md`):
  ```
  **Product:** [Your Product] - [Feature Area]
  **Date:** [Creation date]
  **Last Updated:** [Date]
  ```
- **Frontmatter:** Every PRD must include a `confluence:` block and a `jira:` block. See `templates/projects/prd.md` for the format. The implementation spec has no publishing frontmatter and never gets its own Confluence page or Jira issue by default.
- **Content focus:** PRDs describe product behavior: jobs-to-be-done, business logic, and acceptance outcomes. Avoid prescribing specific UI implementations — leave that to designers. The spec may also record technical and design constraints that are confirmed; never invent them.
- **Internal links:** Use relative paths (`[Doc](./other.md)`). These are resolved to Confluence URLs when publishing if the target has a `page_id`. Keep a paired PRD's links to its spec under `## Agent Handoff`; publishing removes that section from the outgoing content.

## Input Frontmatter Rules

All input files must start with YAML frontmatter. See `inputs/SCHEMA.md` for the full canonical reference.

- `type` must be one of: `customer-feedback`, `meeting-notes`, `transcript`, `competitor-analysis`, `secondary-research`.
- `features` must use canonical slugs you define in `inputs/SCHEMA.md` (use kebab-case).
- `priority` must be one of: `critical`, `high`, `medium`, `low`.
- `sentiment` must be one of: `positive`, `negative`, `neutral`, `mixed`, `urgent`.
- `date` must be `YYYY-MM-DD` format.
- `customers` is an array of company names (not individual contact names).
- Filing location: `inputs/{YYYY}-{QN}/{type}/` — quarter is determined by `date` (Jan–Mar=Q1, Apr–Jun=Q2, Jul–Sep=Q3, Oct–Dec=Q4).

## Workflow commands (project-level)

All commands are invoked with `/command-name` and live in `.claude/commands/`.

**Setup**

- `/setup-pm-os` — Website-first interactive setup. Uses the company website and volunteered sources to infer company facts and product candidates before asking for manual gaps, then drafts company/product context, optional strategy enrichment, selected feature-context seeding, and optional publishing defaults.
- `/add-context` — Add or enrich one context doc (company, product, or feature level). Accepts URLs, Confluence pages, pasted text, files, or just conversation; proactively asks for missing high-value sources and reports sampled/failed/deferred pages.

**Project lifecycle**

- `/start-project <Project Name>` — Scaffold a new project workspace from templates. Asks which product the project is about (when more than one exists) and links its overview; marks the brief with `Requirements Format: agent-spec-v1`.
- `/add-input` — File any input (feedback, transcript, meeting notes, Slack thread, etc.) into the correct location with structure and frontmatter.
- `/import-inputs` — Scan `inputs/` for files relevant to a project (using frontmatter grep) and add them to `input-references.md`.
- `/publish-to-confluence` — Publish a PRD to Confluence; stores the resulting `page_id` in frontmatter. The implementation spec stays local.
- `/update-on-confluence` — Update an existing Confluence page using the stored `page_id`.
- `/publish-to-jira` — Link a PRD to a Jira issue; stores `issue_key`/`issue_url` in frontmatter.

**Authoring / discovery**

- `/product-brainstorming` — Root-cause analysis, first principles, idea generation.
- `/solution-architect` — Define and evaluate solution approaches; produce solution design docs.
- `/prd-generator` — Generate the requirements documents: the implementation spec plus a PRD summary for new projects, a full PRD for legacy ones. Asks targeted questions about unresolved gaps.
- `/documentation-agent` — Enrich the agent handoff or convert requirements into supporting dev/design/QA docs.
- `/competitive-analysis` — Structured competitor research and capability comparison.

**Design / UX**

- `/ux-expert` — Usability heuristics, design review, interaction analysis.
- `/design-review` — Compare designs against the requirements for completeness. Uses Figma MCP if available; otherwise accepts pasted screenshots/exports.
- `/screen-diagrams` — ASCII wireframes of product screens (maintained in `context/products/`). Uses Figma MCP if available; otherwise accepts pasted screenshots/exports.
- `/wireframes` — ASCII wireframes and user flows for a specific project (writes `wireframes.md`).
- `/lovable-structured` — Generate structured Lovable prompts for prototyping.

### Skill pipeline

Typical project flow:

```
/setup-pm-os → /add-context → /start-project → /product-brainstorming → /solution-architect → /prd-generator
                                                                                                  ↓
                                              /publish-to-jira + /publish-to-confluence ← /documentation-agent
```

Side-quests: `/competitive-analysis`, `/ux-expert`, `/design-review`, `/wireframes`, `/screen-diagrams`, `/lovable-structured`.

## Frontmatter: Inputs vs Outputs

PRD frontmatter has two kinds of fields:

- **Inputs** default to values in `pm-os.config.yml`. Leave them empty in the PRD to use the config default. Fill them in PRD frontmatter only when you want a per-PRD override (rare).
- **Outputs** are filled automatically by publish commands. Don't fill these by hand.

The publish commands **never write input values back to PRD frontmatter** — if you don't set them, they stay empty for the lifetime of the PRD, and the config default applies on every publish.

### Confluence Frontmatter

Every PRD should include:

```yaml
---
confluence:
  page_id: ""        # Output: filled by /publish-to-confluence
  space_id: ""       # Input: default = pm-os.config.yml confluence.default_space_id
  parent_id: ""      # Input: default = pm-os.config.yml confluence.default_parent_id
---
```

When publishing, internal links `[Doc](./other.md)` are resolved to Confluence URLs if the target has a `page_id`.

### Jira Frontmatter

Every PRD should also include:

```yaml
---
jira:
  project_key: ""    # Input: default = pm-os.config.yml jira.default_project_key
  issue_key: ""      # Output: e.g. <YOUR-PROJECT>-123 — filled by /publish-to-jira
  issue_url: ""      # Output: full browse URL — filled by /publish-to-jira
  issue_type: ""     # Output: "Epic", "Task", or "Story"
  created_at: ""     # Output: ISO date when first linked
---
```

`/publish-to-jira` resolves `project_key` with three-tier precedence: PRD frontmatter (if set) → `pm-os.config.yml` `jira.default_project_key` → prompt the user.

## General Principles

- Always cite sources when referencing specific inputs.
- Ask clarifying questions when requirements are ambiguous.
- Suggest alternatives when you see potential issues.
- Keep outputs focused and concise.
