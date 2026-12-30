# Agent Implementation Spec Guidelines

Read `CLAUDE.md` for repository context, product conventions, and publishing rules. This document owns the detailed requirements contract for the paired document workflow: `agent-implementation-spec.md` (complete requirements) plus `prd.md` (its readable summary).

## Adoption and document ownership

- New projects have the row `| **Requirements Format** | agent-spec-v1 |` in the overview table of `brief.md`. Other documents refer to this marker as `Requirements Format: agent-spec-v1`; match the table row, not that literal string. `/start-project` and the brief template supply it; manual project creation must retain it.
- For a marked project, `/prd-generator` creates `agent-implementation-spec.md` first and derives `prd.md` from it when requirements are ready. The initial scaffold remains brief, PM notes, and input references.
- An existing `agent-implementation-spec.md` also identifies an adopted project. Existing unmarked projects without this file are legacy: they use their current PRDs and `templates/projects/prd-legacy.md`. Do not convert them unless the user requests migration.
- `agent-implementation-spec.md` owns complete product requirements and confirmed implementation constraints. `prd.md` is its readable summary, aiming for roughly 200 lines as a soft target. Neither artifact has a hard line cap or requires splitting by length.
- `brief.md` holds discovery goals; `pm-notes.md` holds reasoning and decision history; `input-references.md` indexes evidence. Designs, solution designs, tracking plans, and QA documents support the spec. Surface contradictions rather than silently changing requirements to match another artifact.
- If a marked project's spec is missing, report that gap before deriving detailed implementation, design, or QA guidance from the short PRD. A draft can be produced from available evidence, with unresolved behavior listed explicitly.

## Required content

Use `templates/projects/agent-implementation-spec.md`. Keep the following sections in order; omit empty subheadings. For a conditional area that does not apply, explain that briefly rather than filling it with invented requirements.

1. **Purpose and Scope:** Problem, users, intended outcome, included capabilities, explicit exclusions, success measures, and targets when agreed.
2. **Current Behavior and Intended Change:** Existing behavior, the requested changes, and compatibility requirements. Identify unverified current behavior.
3. **Context and Dependencies:** Relevant product facts, target application/repository when known, required supporting material, dependencies, approved designs, and source evidence. State why each required reference matters.
4. **Functional Requirements:** Group requirements by capability with stable `REQ1`, `REQ2`, etc. IDs. Specify required versus optional behavior, actor, trigger, preconditions, inputs, results, business rules, permissions, and limits as applicable.
5. **Flows and States:** Main and alternative journeys, transitions, empty/loading/error states, cancellation, retries, and recovery where relevant. Define the expected outcome for each applicable failure.
6. **Data and Integration Contracts:** Required information, validation, ownership, persistence, system interactions, and confirmed technical constraints. Include established APIs and schemas when available.
7. **Acceptance Criteria and Verification:** Complete, observable pass/fail outcomes grouped by functional area. Use `AC1`, `AC2`, etc., map each to requirement IDs, and provide representative inputs and expected results, boundary cases, failures, and relevant regressions.
8. **Delivery Considerations:** Applicable analytics, compatibility, migration, rollout, operational requirements, and implementation dependencies. Reference tracking plans and specialist documents where they exist.
9. **Decisions and Remaining Questions:** Confirmed decisions and their sources, assumptions, unresolved blockers, and engineering choices delegated to the agent. Explain the constraints around delegated choices.

## Authoring rules

### Complete and grounded

- Include enough product context and required behavior for an implementation agent to work without reconstructing conversations. Links provide supporting evidence, not a substitute for specifying behavior.
- Before handing the file to an agent outside this repository, include required supporting files or accessible links. Summarize essential facts where a reference is unavailable, and flag any remaining dependency that blocks implementation.
- Technical facts must come from inspected code or supplied context. Do not invent repository paths, commands, APIs, schemas, architecture, thresholds, or credentials.
- Include confirmed technical and design decisions when they affect implementation. The short PRD's preference for product language does not prohibit those details in the spec.
- If the target codebase is unavailable, say so. Describe required contracts and known constraints, and distinguish what the implementing agent must inspect from unresolved product decisions.
- Distinguish confirmed requirements, proposals, and assumptions. Ask targeted questions about gaps that affect scope, behavior, or validation. Do not ask a fixed number of questions or repeat questions already answered by evidence.
- Cover applicable failures and boundaries concretely. Avoid vague requirements such as "handle errors gracefully" or "make it fast" without an observable outcome or an agreed threshold.
- Respect repository content conventions, including the exclusion of accessibility sections.

### Readiness and implementation freedom

- Use `**Status:** Draft` while material scope, behavior, or required dependencies are unresolved. List each blocker, the affected requirements, and who or what can resolve it.
- Use `**Status:** Ready` only when required product behavior is resolved, acceptance criteria cover it, required references are usable, and no material product blockers remain.
- Ready does not mean shipped or approved for publication/deployment. Record rollout evidence separately.
- Routine engineering choices may remain with the implementation agent when their constraints are explicit. These choices do not require fictional architecture or a prescribed file-by-file plan.
- If an assumption changes required behavior, resolve it before marking Ready. An agent may investigate independent work while reporting a blocker; it must not silently decide product policy.

### Traceability and maintenance

- Keep requirement and AC IDs stable across revisions. Append new IDs; do not renumber surviving entries to close gaps or reuse removed IDs for a different meaning.
- Every required behavior must map to acceptance criteria. Each AC must point to the requirement(s) it verifies. Use the existing functional-area grouping, not one duplicated checklist per user job.
- Put each detailed requirement in one authoritative place. Add a table of contents when navigation would benefit; divide content by coherent capabilities only when needed, with the main spec listing required supporting files.
- Update changed behavior in the spec, then affected ACs, readiness, and the PRD summary in the same change. A summary-only copy edit need not alter the spec; a product decision raised through a PRD edit must propagate into it.
- Downstream designs, prototypes, and QA documents cite the relevant IDs. Proposed changes become requirements only after the decision is confirmed and incorporated into the spec.

## PRD summary and publishing

Use `templates/projects/prd.md` for adopted projects. Include problem, users, goal, success measures, scope, main user jobs, important constraints, selected acceptance outcomes, risks, and unresolved decisions.

- Keep the consolidated `## Acceptance Criteria` before Risks & Mitigation. Reuse selected spec AC IDs, even if the numbers are not consecutive. State that this is a selection; the spec owns the full checklist.
- The PRD should stand on its own for a reader. Summarize the expected outcomes, not just references to numbered requirements.
- Put local spec links, including links to individual criteria, only under `## Agent Handoff`. Keep AC IDs elsewhere as plain text so publishing does not depend on a local path.
- Keep Confluence/Jira frontmatter on the PRD as described in `CLAUDE.md`. Preserve existing identifiers when updating documents. The spec has no publishing frontmatter by default and does not create another Jira issue.
- Publish/update the PRD by default. Apply `docs/confluence-content-filtering.md` to the outgoing content, including removal of the local Agent Handoff section. The local pair retains its links.

## Review before delivery

- Confirm the project format and preserve legacy workspaces unless migration was requested.
- Check required sections, evidence, expected failure behavior, and requirement-to-AC coverage.
- Check readiness against unresolved decisions and required references.
- Check that the PRD's scope, metrics, selected ACs, and risks match the spec.
- Verify local links and publishing frontmatter; never truncate behavior to meet a line target.
- Report remaining blockers and explicitly delegated engineering choices with the delivered pair.
