# [Feature Name] — Agent Implementation Spec

**Status:** Draft
**Product:** [Your Product] - [Feature Area]
**Last Updated:** [YYYY-MM-DD]
**PRD:** [Readable summary](./prd.md)

<!-- Follow CLAUDE.md and docs/agent-implementation-spec-guidelines.md.
This file owns detailed requirements. It has no line cap or publishing frontmatter.
Replace authoring prompts with grounded content. Keep Status Draft while material
product questions or required references remain unresolved. -->

## Purpose and Scope

**Problem:** [Specific pain point and why it matters]
**Users:** [Actors/personas]
**Outcome:** [Intended user or business outcome]

**In scope:**
- [Capability]

**Out of scope:**
- [Explicit exclusion]

**Success measures:**
| Measure | Baseline | Agreed target | How measured |
|---------|----------|---------------|--------------|
| [Measure] | [Known value or unknown] | [Confirmed target or unresolved] | [Method] |

## Current Behavior and Intended Change

| Area | Current behavior and evidence | Intended change | Compatibility requirement |
|------|-------------------------------|-----------------|---------------------------|
| [Area] | [Observed or supplied fact; mark unverified claims] | [Change] | [Behavior to preserve] |

## Context and Dependencies

**Product context:** [Facts the implementing agent needs]
**Target application/repository:** [Known location, or explicitly unknown]
**Codebase inspection:** [What was inspected; remaining discovery needed]

| Reference or dependency | Why it matters | Required for implementation? | Availability |
|-------------------------|----------------|------------------------------|--------------|
| [Source/design/document] | [Essential facts summarized here] | [Yes/No] | [Accessible link/file or blocker] |

## Functional Requirements

### [Capability]

**REQ1 — [Requirement title]**
- **Priority:** [Required / Optional]
- **Actor and trigger:** [Who or what initiates the behavior]
- **Preconditions and inputs:** [Relevant state and information]
- **Expected result:** [Observable behavior and output]
- **Rules and permissions:** [Decision logic, defaults, limits, visibility]
- **Failure behavior:** [Applicable invalid input/failure and expected result]
- **Verification:** AC1, AC2

<!-- Repeat requirements as needed, assigning stable REQ IDs.
Omit non-applicable subfields; do not invent limits or defaults. -->

## Flows and States

### [Main journey]

1. [Starting state and action]
2. [System response]
3. [Outcome]

| State or condition | Trigger | Expected result / next state | Related requirements |
|--------------------|---------|------------------------------|----------------------|
| [Main/alternative/empty/loading/error state] | [Event] | [Result, recovery or cancellation] | REQ1 |

<!-- Cover retries, recovery, cancellation, and boundaries when relevant. -->

## Data and Integration Contracts

**Required information and validation:** [Inputs, outputs, validation rules]
**Ownership and persistence:** [Who owns data; storage/lifetime requirements]
**System interactions:** [Dependencies and externally observable contracts]
**Confirmed technical/design constraints:** [Established decisions with sources]
**Implementation discovery:** [What the agent must inspect or choose within constraints]

<!-- Include known API/schema examples when supported by code or supplied context.
Do not fabricate architecture, paths, credentials, or commands. -->

## Acceptance Criteria and Verification

### [Functional area]

- AC1 (REQ1): [Given a specific state/input, when an action occurs, the observable outcome is ...]
- AC2 (REQ1): [Boundary or failure outcome]

**Representative scenarios:**
| Scenario | Input / starting state | Expected result | Criteria |
|----------|------------------------|-----------------|----------|
| [Happy path, boundary, error or regression] | [Concrete example] | [Pass/fail outcome] | AC1 |

**Verification approach:** [How outcomes can be checked; known commands only]

## Delivery Considerations

**Analytics:** [Required measures/events; link a tracking plan if one exists]
**Migration and compatibility:** [Applicable requirements or why none apply]
**Rollout and operations:** [Confirmed rollout constraints and operational outcomes]
**Implementation dependencies:** [Ordering that matters; independently deliverable work]
**Risks and mitigation:** [Material delivery risks and handling]

## Decisions and Remaining Questions

**Confirmed decisions:**
| Decision | Source / rationale | Affected requirements |
|----------|--------------------|-----------------------|
| [Decision] | [Evidence] | REQ1 |

**Assumptions:** [State assumptions and their implications explicitly]

**Blockers:**
| Unresolved decision / dependency | Impact | Who or what resolves it |
|--------------------------------|--------|-------------------------|
| [Question; use "None" only when verified] | [Affected behavior/requirements] | [Owner or source] |

**Delegated engineering choices:** [Choices the agent may make and their constraints]
**Readiness assessment:** [Why Draft or Ready; remaining work before implementation]
