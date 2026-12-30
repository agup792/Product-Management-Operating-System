---
confluence:
  page_id: ""              # Filled by /publish-to-confluence
  space_id: ""             # Optional override of pm-os.config.yml confluence.default_space_id
  parent_id: ""            # Optional override of pm-os.config.yml confluence.default_parent_id
jira:
  project_key: ""          # Optional override of pm-os.config.yml jira.default_project_key
  issue_key: ""            # Filled by /publish-to-jira
  issue_url: ""            # Filled by /publish-to-jira
  issue_type: ""           # "Epic", "Task", or "Story"
  created_at: ""           # ISO date when first linked
---

<!-- Summary template for projects using agent-spec-v1. Read CLAUDE.md and
     docs/agent-implementation-spec-guidelines.md. Derive this document from
     agent-implementation-spec.md, which owns the complete requirements.
     Aim for roughly 200 lines; there is no hard cap. Remove the authoring
     comments from the finished PRD; the note under Agent Handoff may stay, because
     that section is never published. Legacy projects use prd-legacy.md instead. -->

# [Feature Name]

**Product:** [Your Product] - [Feature Area]
**Last Updated:** [YYYY-MM-DD]

## Problem & Goal

**Problem:** [Specific pain point]
**For whom:** [Target users]
**Goal:** [Intended outcome]
**Success measures:** [Agreed measures and targets from the spec]

## Scope

**Included:** [Capabilities in this delivery]
**Excluded:** [Important boundaries or later phases]

## Related PRDs

<!-- Omit this section when there are no related PRDs. -->

**Dependencies:**
- [Related PRD](./related-prd.md) — [Why it matters]

**Context:**
- [Background document](./context-document.md) — [Relevant context]

## Requirements

### [User job]

**What & Why:** [User outcome and why it matters]
**Must have:** [Main capabilities summarized from the spec]
**Business rules:** [Key rules the reader needs to understand]

<!-- Add jobs as needed. Summarize detailed rules and edge cases accurately;
     the implementation spec contains their complete definition. -->

## Constraints

**Design baseline:** [Established patterns/design references]
**Business and dependencies:** [Important constraints and dependencies]

## Acceptance Criteria

A selection of the acceptance outcomes. The full checklist is in the project's implementation spec, which is kept in the PM repository rather than published.

<!-- Reuse the spec's AC IDs, even when the selection leaves gaps in the numbering.
     Keep the IDs as plain text here; links to the spec belong under Agent Handoff. -->

### [Functional area]

- AC1: [Observable outcome summarized from the same spec criterion]
- AC2: [Another selected outcome]

## Risks & Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| [Risk] | [Impact] | [Handling] |

## Open Decisions

- [Unresolved product/design decision, impact, and owner; match the spec]

## Agent Handoff

<!-- Local only: this whole section is removed from the content sent to Confluence. -->

[Complete requirements and acceptance criteria](./agent-implementation-spec.md)

**Readiness:** [Draft / Ready — match the spec; Ready does not mean shipped]
