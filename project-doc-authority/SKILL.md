---
name: project-doc-authority
description: Use when deciding where to keep project documentation or proposing new durable records. Resolve ownership, design structure, architecture readiness and conflicts.
---

# Project Doc Authority

## Core Rule

Use this authority model unless the project explicitly declares another:

1. Project instructions and skills define documentation taxonomy; they and agent instructions define process. Explicit project root or parent authorities may refine the taxonomy.
2. Additional project-declared authorities own only declared bounded facts and define their relationship to default layers.
3. Feature docs at `doc/features/<feature>/design.md` own user-visible product contracts for one feature.
4. System docs at `doc/systems/<system>/design.md` own internal cross-feature or cross-package technical architecture.
5. Workspace-project, package, or subproject `doc/design.md` owns that artifact's public boundary contract.
6. Specialized process records own only their declared process constraints.
7. `implementation-planning` owns work ordering and temporary working notes.
8. Implementation follows the applicable design and approved assignment.

Keep design focused on the intended product, system and package contracts.
Exclude work progress, task lists, historical results and temporary transition details.

Exploration memory and failure notes support reasoning but never override design authority.

## Durable documentation

Use the documentation categories and locations authorized by the project or its
skills. Routine additions within their declared scope need no further approval.

Before introducing a new durable category, storage location or authority, explain
what needs to persist, why existing locations are unsuitable and what you propose.
Wait for explicit Operator approval. This includes non-authoritative records and
creating or expanding standing agent instructions such as `AGENTS.md`. Recognizing
an instruction file as authoritative does not authorize writing it.
Do not bypass approval with a standalone file, an unrelated category or permanent
use of temporary storage.

## Default Vocabulary

- Workspace project: an independently packageable, deployable, or reusable local artifact such as a package, service, library, app, or plugin.
- Subproject: a non-root workspace project.
- Aggregating directory: a directory containing workspace projects but not itself one.
- Module: a language-level module or source file that is not independently packageable.

Use project-specific vocabulary when it exists, but keep these ownership distinctions.

## Design Docs

When project convention requires package design docs, every workspace project must have `doc/design.md`.

An aggregating directory may omit `doc/`; shared `doc/design.md` is allowed only when the project explicitly uses it for decisions across child workspace projects.

A workspace-project design may define only:

- Decisions about itself.
- Its public boundary guarantees, requirements, valid inputs, and valid outputs.
- Assumptions or constraints about dependency APIs it consumes.

It must not set dependency-internal policy, consumer architecture or behavior, or decisions justified by unrelated systems outside the workspace project. `## Non-goals` is exempt from this scope limit.

## Design Structure

Every authoritative `design.md` governed by this taxonomy has:

1. `# Goals` first.
2. Optional `## Non-goals` under goals.
3. `# Decisions` second.
4. `# Engineering Rigor` third.

State the problem under `# Goals`. Reserve `# Decisions` for enduring requirements
and architectural choices that constrain valid implementations. Include conditions
that affect what must hold. Leave private mechanics open when alternatives preserve
the contract.

Keep implementation and migration steps, progress, history and temporary limitations
out of target design. Exclude verification plans, procedures, test instrumentation
and results. Express any additional required outcome in its owning contract.
Do not duplicate requirements as acceptance criteria.

Use `# Engineering Rigor` to select the versioned rigor profile and modifiers governing the doc's
scope. Apply the `engineering-rigor` skill for its declaration format, catalog, composition, and
conflict rules. Keep generic profile definitions in that skill and scope-specific requirements in
the owning design entry point or a normative supplement linked from it.

## Authority Decomposition

Group related decisions under descriptive headings that readers can locate by task or
responsibility. Improve section boundaries before splitting a document. Size alone never
justifies splitting or weakening a contract. Keep decisions together when the same consumer
normally needs them together. Entry points own shared rules and route readers to supplements.

Before splitting, merging, substantially pruning, or reviewing the decomposition of an
authoritative design entry point or its normative supplements, read [Authority Decomposition
Workflow](references/authority-decomposition.md) in full and follow it as normative. It owns the
contract-preservation, co-reading, entry-routing, pruning, and selective-read validation rules.

## Feature Docs

It may define product behavior, UI contracts, user-visible states, disabled and failure behavior, and which systems or packages implement the feature.

It must not define internal cross-package architecture, storage models, provider or backend mechanics, lifecycle state machines, or package-private details.

For user-visible behavior, feature docs outrank system and package docs, which must satisfy rather than duplicate feature contracts.

Split feature docs, mockups, and other supplements are authoritative only when the feature `design.md` links them and states their role.

## Additional Authorities

Use an additional project-declared authority only for bounded truth that is neither user-visible product behavior nor implementation architecture and cannot honestly belong to one package.

Its declaration must identify owning documents, precise semantic boundary, expected consumers, and conflict relationship to feature, system, and package authority. It owns only those facts; dependent docs must not silently redefine them. If a consumer needs a declared fact changed, update or explicitly reconcile this authority before dependent design or code.

## System Docs

It may define cross-package responsibility splits, canonical internal concepts, dataflow, storage and projection policy, consistency and lifecycle rules, retry/cancellation/recovery behavior, backend or provider integration policy, and shared performance or security constraints.

System docs must satisfy feature-owned user-visible contracts. They outrank package docs for cross-package technical invariants; package docs retain package-local public boundaries and private implementation details.

## Contract Placement

Place each contract by asking who owns the fact:

- User-visible product behavior belongs to the feature doc.
- Internal technical rules shared across features, peer or sibling projects, parent-level orchestration, runtime boundaries, or anything no single project boundary owns belong to the system doc.
- One workspace project's boundary contract belongs to its `doc/design.md`.
- The rigor contract for a feature, system, or workspace project belongs to that scope's
  `# Engineering Rigor` section; applicable guarantees compose across the authority chain.
- Bounded non-product, non-architecture truth that no package can own belongs to a declared additional authority.
- Work sequencing, progress, blockers and acceptance status belong to `implementation-planning`.
- Temporary execution inputs, outputs, logs, and artifacts follow `agent-workspace`'s task
  artifact lifecycle, defaulting to `.aipm/tasks/<name>/`. They supply evidence, not authoritative
  decisions. Preserve lasting knowledge in established design, memory, or failure locations.
- Root or parent docs own a contract only when the project explicitly assigns them that role.

Do not duplicate shared rules in child docs unless needed to define child-owned behavior.

## Architecture Readiness

Trace each affected responsibility to its owner. Follow references and search for
adjacent owners even when the starting document has no link. For an interaction,
check both the owner of the behavior and the owner of the surface or service that
delivers it. Check those sources before concluding that a decision is missing.

The architecture is ready when the owning documents settle every choice that
materially affects required behavior or architectural boundaries.

Check the following dimensions when they are relevant to the slice:

- ownership, responsibility splits, dependencies, and public boundaries;
- identities, state transitions, lifecycle, dataflow, concurrency, and consistency;
- failure, cancellation, retry, recovery, and partial-publication behavior;
- supported resource, performance, security, privacy, and operating limits;
- observable outcomes precise enough to distinguish a valid implementation from a violation.

Do not infer a design decision from a component name, task title, test, mockup or
source layout when the controlling behavior or ownership remains unstated.

If a material choice is missing, contradictory, or recorded only outside design authority,
stop implementation planning for that slice
and update the owning design authority first. Bounded research or diagnosis may gather the evidence
needed for that update, but it does not authorize implementation against an unresolved target.

## Parent Consultation

Before implementing in a workspace project or changing child docs, consult relevant feature, system, package, and project-declared parent or root authority docs. This is a workflow rule; do not add reminders such as "consult parent design" or "inherits parent contract" to design docs unless the operator explicitly asks for that wording.

For large documents, inspect headings and routing first. Read the relevant sections,
shared rules and applicable parent guarantees. Follow references only as far as the
affected responsibilities require. A link alone never requires a full read or recursive
traversal. Reuse unchanged findings and revisit exact sources when requirements change
or retained context leaves a consequential question open.

## Conflict Handling

If an operator request, plan, implementation, test, or note contradicts design authority, stop and ask the operator to resolve it unless the task explicitly updates the authoritative docs first.

Design docs must not contradict themselves or each other. Fix any conflict in the authority chain before relying on lower-level docs or code.
