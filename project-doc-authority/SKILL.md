---
name: project-doc-authority
description: Use before any implementation and when writing or changing design, placing project documentation or proposing durable records. Resolve governing design, readiness, conflicts and delivery impact.
---

# Project Doc Authority

## Core Rule

Use this authority model unless the project explicitly declares another:

1. Project instructions and skills define documentation taxonomy; they and agent instructions define process. Explicit project root or parent authorities may refine the taxonomy.
2. Additional project-declared authorities own only declared bounded facts and define their relationship to default layers.
3. Feature docs at `doc/features/<feature>/design.md` own user-visible product contracts for one feature.
4. Optional system docs at `doc/systems/<system>/design.md` preserve shared architectural intent.
5. Optional package or workspace-project `doc/design.md` preserves local boundary intent.
6. Specialized process records own only their declared process constraints.
7. `implementation-planning` owns the delivery inventory and reconciliation with design.
8. Implementation follows the applicable design and approved assignment.

Keep design focused on the intended product, system and package contracts.
Exclude work progress, task lists, historical results and temporary transition details.

Exploration memory and historical backlog item findings support reasoning but never override design authority.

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

- Workspace project: an independently packageable, publishable, deployable, or reusable local artifact such as a package, service, library, app, or plugin.
- Subproject: a non-root workspace project.
- Aggregating directory: a directory containing workspace projects but not itself one.
- Module: a language-level module or source file that is not independently packageable.

Use project-specific vocabulary when it exists, but keep these ownership distinctions.

## Design Docs

Code and tests describe the implemented architecture. Feature docs govern product behavior.
Keep a system or package decision only if it constrains future changes or explains a consequential
choice beyond the current work and its intent cannot reliably be recovered from code, tests or
other authorities. A deliberate exclusion may qualify even when the code shows no such path.
Omit recoverable API inventories, algorithms and wiring. Omit empty documents. Preserve unique
obligations and rigor coverage before removing a document. Promote a constraint as soon as
other work depends on it. Keep proposed implementation choices in backlog item notes as needed.

An aggregating directory may omit `doc/`; shared `doc/design.md` is allowed only when the project explicitly uses it for decisions across child workspace projects.

A workspace-project design may define only:

- Decisions about itself.
- Its public boundary guarantees, requirements, valid inputs, and valid outputs.
- Assumptions or constraints about dependency APIs it consumes.

It must not set dependency-internal policy, consumer architecture or behavior, or decisions justified by unrelated systems outside the workspace project. `## Non-goals` is exempt from this scope limit.

## Design Structure

System and package docs may use just the headings needed to find decisions and any distinct
rigor declaration. Feature design and other required full design entries use this structure.

1. `# Goals` first.
2. Optional `## Non-goals` under goals.
3. `# Decisions` second.
4. `# Engineering Rigor` third.

Where present, state the problem under `# Goals`. Reserve `# Decisions` for enduring requirements
and architectural choices that constrain valid implementations. Include conditions
that affect what must hold. Leave private mechanics open when alternatives preserve
the contract.

Keep implementation and migration steps, progress, history and temporary limitations
out of target design. Exclude verification plans, procedures, test instrumentation
and results. Express any additional required outcome in its owning contract.
Do not duplicate requirements as acceptance criteria.

For `# Engineering Rigor`, follow `engineering-rigor` for versioned profiles, modifiers,
declaration format, composition and conflicts. Keep generic definitions there and
scope-specific requirements in the owning design or a linked normative supplement.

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

Feature docs govern observable behavior, including UI states, disabled actions and failures,
even for a single package. They may name the participating systems and packages.

Keep internal architecture, storage models, provider mechanics and private state machines out of feature docs.

System and package docs must satisfy feature contracts without duplicating them.

Split feature docs, mockups, and other supplements are authoritative only when the feature `design.md` links them and states their role.

## Additional Authorities

Use an additional project-declared authority only for bounded truth that is neither user-visible product behavior nor implementation architecture and cannot honestly belong to one package.

Its declaration must identify owning documents, precise semantic boundary, expected consumers, and conflict relationship to feature, system, and package authority. It owns only those facts; dependent docs must not silently redefine them. If a consumer needs a declared fact changed, update or explicitly reconcile this authority before dependent design or code.

## System Docs

Keep enduring constraints that pass the retention test above and have no single package owner.
These satisfy feature requirements and govern affected package boundaries.

## Contract Placement

Place each contract by asking who owns the fact:

- User-visible product behavior belongs to the feature doc.
- Preserve qualifying shared intent in system docs and local intent in package docs.
- Resolve applicable rigor across the authority chain even when optional docs are absent.
- Bounded non-product, non-architecture truth that no package can own belongs to a declared additional authority.
- Work sequencing, progress, blockers and acceptance status belong to `implementation-planning`.
- Temporary execution inputs, outputs, logs, and artifacts follow `agent-workspace`'s task
  artifact lifecycle, defaulting to `.aipm/tasks/<name>/`. They supply evidence, not authoritative
  decisions. Preserve lasting knowledge through design, costly investigation memory or committed backlog item history.
- Root or parent docs own a contract only when the project explicitly assigns them that role.

Do not duplicate shared rules in child docs unless needed to define child-owned behavior.

## Design changes

Every substantive change to authoritative design requires
[delivery reconciliation](../implementation-planning/SKILL.md#reconcile-delivery)
before handoff, even on a documentation-only assignment. Include additions,
revisions, ownership transfers and removals in entry points, normative
supplements, GUI contracts, rigor declarations and other declared authorities.
Editorial changes that preserve meaning and ownership need no delivery work.

## Architecture Readiness

Trace each affected responsibility to its owner. Follow references and search for
adjacent owners even when the starting document has no link. For an interaction,
check both the owner of the behavior and the owner of the surface or service that
delivers it. Check those sources before concluding that a decision is missing.

Before coding, understand the affected implementation and tests. Resolve product requirements,
enduring constraints and effective rigor. Choose an approach sufficiently clear to implement
and verify the affected slice. A backlog item may hold the entire proposed implementation design.
A missing optional document alone never blocks work. Existing code shows actual behavior
but cannot authorize a violation.

Check the following dimensions when they are relevant to the slice:

- ownership, responsibility splits, dependencies, and public boundaries;
- identities, state transitions, lifecycle, dataflow, concurrency, and consistency;
- failure, cancellation, retry, recovery, and partial-publication behavior;
- supported resource, performance, security, privacy, and operating limits;
- observable outcomes precise enough to distinguish a valid implementation from a violation.

Resolve missing or conflicting requirements with their owner before dependent work.
An open implementation choice within those requirements can be settled during planning.
Investigate uncertainty and stop affected work for unresolved material conflicts.

## Parent Consultation

Before implementing in a workspace project or changing child docs, consult relevant feature, system, package, and project-declared parent or root authority docs. This is a workflow rule; do not add reminders such as "consult parent design" or "inherits parent contract" to design docs unless the operator explicitly asks for that wording.

For large documents, inspect headings and routing first. Read the relevant sections,
shared rules and applicable parent guarantees. Follow references only as far as the
affected responsibilities require. A link alone never requires a full read or recursive
traversal. Reuse unchanged findings and revisit exact sources when requirements change
or retained context leaves a consequential question open.

## Conflict Handling

When governing requirements agree, an implementation, test, plan or note that violates
them is a discrepancy. Correct it within the assignment or report it for follow-up.
Never weaken a requirement to match existing behavior.

If governing requirements conflict, the intended outcome remains materially unclear or
the request conflicts with authority, stop dependent work and ask the Operator to resolve
the choice. When the assignment explicitly changes the contract, update its owner first.
Continue any authorized investigation or reconciliation that does not assume the outcome.
