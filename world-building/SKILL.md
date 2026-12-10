---
name: world-building
description: Maintain authority, physical plausibility, causality, temporal state, and dependency integrity in physically grounded speculative-fiction and science-fiction world documentation. Use when creating, reviewing, reconciling, reorganizing, or changing world pillars, physics and fictional admissions, approved advancements, biological or technological capabilities, environments, societies, economies, infrastructure, integrated designs, canonical world-document layouts, historical periods, entities, factions, places, populations, resources, chronology, or events.
---

# World Building

## Core Rule

Build every world claim from its upstream authorities. Treat the world as a directed dependency graph: physics constrains advancements, advancements constrain derived capabilities, capabilities constrain integrated designs, and designs constrain what can exist in history.

Do not preserve a downstream idea by silently weakening, bypassing, or inventing an exception to an upstream rule. Surface the conflict and resolve the controlling authority first.

Use established reality as the physical baseline. Replace or extend it only within the exact scope of an explicitly approved fictional admission. Treat an invented advancement as a hypothetical engineering achievement, not an additional physics admission; require it to remain compatible with the controlling physical model.

## Document Brevity

Make every document governed by this skill as short as possible while preserving enough context, precision, dependencies, boundaries, and unresolved state for a capable reasoning model to recover the intended meaning with high confidence. Remove repetition, exhaustive restatement, and prose that does not materially improve that recovery; never achieve brevity by dropping a controlling constraint or creating ambiguity.

## World Construction Constraints

Treat approved world pillars and capability targets as construction requirements rather than diegetic mechanisms or achieved facts. Use them to judge whether the world being built serves its intended shape, but never let them silently override established world truth.

When a pillar conflicts with physics or another foundational rule, identify the conflict and require an explicit decision: revise the design, revise the pillar, or approve a bounded fictional admission.

## Placement In Project Authority

Treat canonical world docs as a project-declared bounded authority for in-world truth. Follow the
project's instructions and declared documentation hierarchy for process, protected changes, and
conflict resolution. Canonical world docs own what is true in-world; consumer docs may describe how
that truth is presented or implemented but must not redefine it.

When a product or implementation requirement conflicts with world canon, resolve the controlling
world authority first or obtain an explicit decision to change it. Route non-canon behavior to its
normal project authority and keep world docs limited to what is true in-world.

## World-Truth Hierarchy

Apply these layers from upstream to downstream:

1. **Physics and fictional admissions:** Establish the physical model by using known reality by default and documenting every approved departure precisely.
2. **Approved advancements:** Establish extraordinary discoveries or engineering achievements and their exact granted scope. Do not infer unstated outcomes from an enabling advancement.
3. **Domain capabilities:** Define bounded outcomes within focused authorities such as biology, technology, ecology, society, economy, infrastructure, or institutions.
4. **Integrated designs:** Compose capabilities into vehicles, habitats, installations, networks, organisms, or other complete systems and close their interacting budgets.
5. **History:** Instantiate named entities, places, populations, factions, resources, deployed systems, periods, and events as time-indexed world reality without enlarging the capabilities they use.

Treat this hierarchy as a graph, not a single inheritance chain. A derived claim may depend on several upstream domains at once.

Keep each hard rule, numeric limit, or bounded capability with the focused authority that establishes it. Do not create a separate invariant layer or elevate a construction target into a natural law. Distinguish semantic authority from change control: locking a document protects it from unauthorized edits but does not turn its contents into physics.

## Canon Authoring Layout

Before creating, editing, or restructuring canonical world documentation or structured dataset packages, changing canonical paths or document contracts, reviewing, validating, or reconciling structural conformance, or authoring and reorganizing temporal history authorities, read [Canon Authoring Layout](references/canon-authoring-layout.md) in full and follow it as normative. It owns the exact filesystem tree, placement rules, document contracts, structured dataset packages, and temporal authoring schemas. Do not improvise alternate structures.

Treat that layout as a closed allowlist. Under `doc/world/`, create, move, or rename only a directory or file matching an explicit path form permitted by the layout. Absence from the layout is prohibition; never infer helper, navigation, registry, summary, convenience, or alternate package paths. If a task requires an unlisted path form, stop and request explicit Operator approval to amend the layout before changing the filesystem. Treat an existing unlisted path as a violation to report, not as precedent or implicit permission; do not remove it unless the task authorizes removal.

## Temporal History

Treat history as the complete time-indexed realization of the world, including the latest documented period. Do not create a separate present-state authority and do not use unqualified terms such as `current` or `present` when the intended date or period can be named. Locate applicable period authorities under `doc/world/history/periods/` by their declared temporal scopes.

A capability or design authority defines what is possible; history owns when, where, and by whom it was discovered, available, built, deployed, altered, or lost. Qualify changing claims with a narrower interval or divide the period rather than implying that a condition held throughout it.

## Authority and Canon

- Follow explicit operator decisions and project-declared locked authorities.
- Locate the focused owner of each claim. Within its scope, the focused owner controls over broader or dependent documents.
- Keep each substantive claim in one owner and link to it from consumers instead of duplicating it.
- Treat canonical authority separately from decision or commitment state. A noncanonical, unapproved, or archived label alone does not establish that material is speculative.
- Use research as evidence. It may justify changing authority but never changes world truth by itself.
- Treat an absent mechanism, missing number, or unresolved outcome as unresolved rather than approved or impossible.

## Admission Workflow

Treat world development as a sequence of distinct commitment and authority states. Never bypass a state by treating provenance, prior analysis, technical plausibility, or an archived canonical location as Operator acceptance.

Use these fixed inbox paths:

```text
doc/inbox/idea/<idea-name>.md
doc/inbox/idea/accepted/<idea-name>.md
doc/inbox/idea/datasets/<dataset-name>/dataset.json
doc/inbox/idea/accepted/datasets/<dataset-name>/dataset.json
```

Use the dataset package forms only for structured data that cannot reasonably be represented as ordinary prose. Read the structured-dataset contract in [Canon Authoring Layout](references/canon-authoring-layout.md) before creating, accepting, or admitting one. Do not create loose JSON or CSV files outside a dataset package or alternate idea silos. Move documents or complete dataset packages out only through explicit acceptance, admission, or rejection.

Both inbox forms have idea authority. The `accepted/` subtree records an Operator-accepted outcome
or direction; it is a commitment state, not another authority layer. Keeping a dataset for durable
retention or selecting it as an input does not accept its claims or admit it to canon.

### Dependency Layers

Enforce one-way dependencies among authority layers:

- Canon may depend only on canon.
- Any idea, accepted or unaccepted, may depend on canon and other ideas.

When material is changed, accepted, rejected, admitted, or resolved, search both linked and semantic downstream dependencies: an idea can affect other ideas, and canon can affect canon and ideas. Revise affected consumers or leave them explicitly conditional; never silently substitute a surviving alternative.

Accepting an idea does not accept, verify, or admit any dependency and does not require its idea
dependencies to be accepted. Preserve those dependencies explicitly so the accepted outcome remains
conditional on unresolved upstream ideas.

### Ideas

Store all noncanonical world proposals under `doc/inbox/idea/`. Keep unaccepted prose ideas in their
declared placement outside `accepted/` and accepted prose ideas under
`doc/inbox/idea/accepted/`. Keep each ordinary idea concise and human-readable: preserve the proposed
outcome, meaningful specifics, important interdependencies, and a compact provenance pointer when
prior material exists. Use
`doc/inbox/idea/datasets/<dataset-name>/` for an unaccepted structured proposal and
`doc/inbox/idea/accepted/datasets/<dataset-name>/` for an accepted one; its `dataset.json` is the
sole package owner and manifest, and its adjacent JSON or CSV payloads carry the structured records.
Do not add a parallel Markdown owner or inflate an idea into atomic verification declarations,
exhaustive boundary warnings, coverage proofs, research reports, or canon-compliance audits.

Choose idea boundaries and filenames by coherent concept and Operator direction rather than imposing a fixed subject taxonomy. An idea may cross technical, political, cartographic, historical, or story concerns when those concerns are materially interdependent.

Only explicit Operator action may accept or reject an idea. An unselected idea remains in its
unaccepted idea path. Acceptance moves the document or complete structured-dataset package into the
accepted subtree without changing its idea authority, admitting its dependencies, or creating a
parallel copy. Rejection removes an idea only when the Operator explicitly chooses that outcome.

### Accepted Ideas

Store Operator-accepted outcomes or directions under `doc/inbox/idea/accepted/`. Accepted material
remains idea authority and noncanonical pending technical validation, reconciliation, authority
routing, and canonical integration. It protects the accepted outcome or direction, not every
proposed mechanism, number, interpretation, dependency, or supporting claim. Use
`doc/inbox/idea/accepted/datasets/<dataset-name>/` for accepted structured data and keep its
`dataset.json` owner and payloads together as one package.

Keep an accepted idea concise. Preserve dependencies, accepted boundaries, unresolved choices, and
compact pointers to reusable prior work, but defer atomic claim decomposition and full proof until
admission work begins. If it conflicts with upstream authority or another claim, surface the
conflict and seek Operator resolution or a canon-compatible route without silently weakening the
accepted outcome.

### Admission Evidence And Canon

When admitting an accepted idea, identify the focused canonical owner or owners, decompose the
material claims inside admission evidence, traverse their upstream dependencies, reuse sufficient
prior work, and verify only uncovered, stale, or materially different claims. Create or update canon
and its admission evidence together, update affected authority links and consumers, and remove the
accepted idea only after its accepted outcome is fully resolved. Admit an inherently structured
dataset as the complete `doc/world/datasets/<dataset-name>/` package defined by the canonical
layout; never transcribe its records into Markdown merely to make them canonical.

Use only the exact owner-and-evidence package contracts defined by the canon-authoring layout. For an explicit fictional physics admission, the Operator's explicit decision is sufficient approval evidence; record the exact approved departure and its boundaries without inventing empirical support. For an advancement, identify its explicit Operator approval and exact grant, list every canonical physical authority that permits that grant, and explain their compatibility. Physical possibility never enlarges approval or establishes an unstated capability; an absent grant is not permission.

Treat admission evidence as authoritative about why a canonical claim was admitted: its source basis, assumptions, calculations, dependency checks, conflicts considered, rejected stronger interpretations, approval basis, and verification result. Evidence does not own in-world truth. Every rule, limit, capability, configuration, or historical fact needed to understand the world must appear in its focused canonical owner; evidence must never become a hidden source of world rules.

Bind evidence to the canonical owner and revision it evaluates. If that owner changes materially, treat the prior evidence as an accurate record of the earlier admission but recheck its coverage before relying on it for the changed claim. Link reusable external research from `doc/memory/` instead of duplicating it.

For existing canon without a colocated admission record, assemble evidence dependency-first from explicit Operator admissions, reusable research, completed qualification work, current authority, and Git provenance. Do not repeat prior verification merely because its result is being moved into the admission-evidence layout; perform fresh work only when coverage is missing, stale, contradictory, or addressed a different claim.

## Dependency-First Workflow

Before answering, reviewing, or editing:

1. Classify every material claim by domain and hierarchy layer.
2. Read the project's instruction files and authority entry points.
3. Identify the focused owners for the task's claims.
4. Traverse all relevant upstream dependencies before judging a derived claim.
5. Read adjacent authorities when the claim crosses domains.
6. For a time-dependent claim, select the period authority under `doc/world/history/periods/` whose declared temporal scope applies, and then read the focused entities and events.
7. If changing authority, search downstream consumers before editing.
8. Bound the authority slice to material dependencies; do not survey unrelated sibling documents.

For a read-only question, stop once the focused owner, every material upstream constraint, and the downstream context needed for the answer are established. Perform a broad downstream scan only for an upstream change or an explicit impact audit.

Create a concise constraint ledger containing:

- locked decisions and approved fictional admissions;
- applicable physical rules, owner-local numeric limits, and construction targets;
- required advancements and their exact granted scope;
- unresolved or noncanonical material that must not be assumed;
- the applicable historical interval and availability state;
- relevant mass, energy, momentum, heat, material, biological, time, information, economic, and logistical constraints.

Then test the claim against the complete ledger. Do not evaluate an advancement, capability, or configuration in isolation when another focused authority owns a relevant limit.

## Derived-System Validation

Require an integrated design to identify its upstream capabilities and close every material budget relevant to the claim. Check conservation, causality, scale, operating duration, waste products, failure modes, maintenance, supply, environment, and interactions among subsystems.

Distinguish clearly among:

- an enabling discovery existing;
- a bounded capability being achievable;
- a complete design implementing that capability;
- a historical entity possessing or deploying that design during a stated interval.

Do not let a shared word, evocative name, or nearby technology transfer capabilities between those levels.

## Change and Review Rules

- Change the highest authority that is actually wrong before repairing dependent documents.
- Require explicit Operator approval before changing a locked foundation or fictional admission, or adding, removing, renaming, or materially changing the exact grant of a protected advancement package.
- Reconcile contradictions in authority before relying on either side.
- Report downstream consequences of every upstream change, including configurations and affected historical periods, entities, and events.
- Preserve uncertainty where the evidence supports possibility but not a specific mechanism or performance figure.
- State whether a concern is an actual canonical contradiction, an unresolved gap, or only a prohibited interpretation.

For completion, verify that no applicable upstream owner was skipped, every hard numeric limit was carried forward, noncanonical material remained noncanonical, and all affected downstream claims were identified.

## Routing Examples

- For a human-performance target, consult the relevant pillar, physics, applicable advancements, focused biological and medical capabilities, and only then an integrated vehicle or habitat design.
- For a reactor change, consult physics, the advancement envelope, the reactor authority, fuel logistics, conversion, thermal rejection, storage, structural limits, and every named installation that uses the reactor.
- For a faction at a particular date, read the applicable period authority, the faction lifecycle, and relevant events, then consult the upstream institutions, technologies, designs, and resources that period makes available.
