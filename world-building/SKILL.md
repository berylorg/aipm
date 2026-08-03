---
name: world-building
description: Maintain authority, physical plausibility, causality, temporal state, and dependency integrity in physically grounded speculative-fiction and science-fiction world documentation. Use when creating, reviewing, reconciling, reorganizing, or changing world pillars, physics and fictional admissions, advancement tiers, biological or technological capabilities, environments, societies, economies, infrastructure, integrated designs, canonical world-document layouts, historical periods, entities, factions, places, populations, resources, chronology, or events.
---

# World Building

## Core Rule

Build every world claim from its upstream authorities. Treat the world as a directed dependency graph: physics constrains advancements, advancements constrain derived capabilities, capabilities constrain integrated designs, and designs constrain what can exist in history.

Do not preserve a downstream idea by silently weakening, bypassing, or inventing an exception to an upstream rule. Surface the conflict and resolve the controlling authority first.

Use established reality as the physical baseline. Replace or extend it only within the exact scope of an explicitly approved fictional admission. Treat an invented advancement as a hypothetical engineering achievement, not an additional physics admission; require it to remain compatible with the controlling physical model.

## World Construction Constraints

Treat approved world pillars and capability targets as construction requirements rather than diegetic mechanisms or achieved facts. Use them to judge whether the world being built serves its intended shape, but never let them silently override established world truth.

When a pillar conflicts with physics or another foundational rule, identify the conflict and require an explicit decision: revise the design, revise the pillar, or approve a bounded fictional admission.

## Placement In Project Authority

Treat canonical world docs as a project-declared domain authority for in-world truth. Project
instructions and explicit operator decisions still control process and protected changes. Feature
docs own user-visible behavior and presentation, system docs own implementation architecture, and
package docs own local public boundaries; those consumers must satisfy world canon without
redefining it.

When a product goal or implementation contract conflicts with world canon, resolve the controlling
world authority first or obtain an explicit decision to change it. When a world claim concerns only
how users encounter or manipulate canon, route that behavior to the owning feature doc and keep the
world doc limited to what is true in-world.

## World-Truth Hierarchy

Apply these layers from upstream to downstream:

1. **Physics and fictional admissions:** Establish the physical model by using known reality by default and documenting every approved departure precisely.
2. **Approved advancements:** Establish extraordinary discoveries or engineering achievements and their exact granted scope. Do not infer unstated outcomes from an enabling advancement.
3. **Domain capabilities:** Define bounded outcomes within focused authorities such as biology, technology, ecology, society, economy, infrastructure, or institutions.
4. **Integrated designs:** Compose capabilities into vehicles, habitats, installations, networks, organisms, or other complete systems and close their interacting budgets.
5. **History:** Instantiate named entities, places, populations, factions, resources, deployed systems, periods, and events as time-indexed world reality without enlarging the capabilities they use.

Treat this hierarchy as a graph, not a single inheritance chain. A derived claim may depend on several upstream domains at once.

Keep each hard rule, numeric limit, or bounded capability with the focused authority that establishes it. Do not create a separate invariant layer or elevate a construction target into a natural law. Distinguish semantic authority from change control: locking a document protects it from unauthorized edits but does not turn its contents into physics.

## Canonical Filesystem

Keep durable canonical world truth under `doc/world/` and organize it by authority layer before subject:

```text
doc/world/
  index.md
  pillars.md
  foundations/
    index.md
    physics/
      index.md
      <physical-fact-or-admission>.md
    advancements/
      index.md
      tiers.md
      catalog.md
      <advancement>.md
  domains/
    index.md
    <domain>/
      index.md
      <capability-or-rule>.md
  designs/
    index.md
    <design-kind>/
      index.md
      <design>.md
  history/
    index.md
    periods/
      index.md
      <period>/
        index.md
        <period-subject>.md
    entities/
      index.md
      <entity-kind>/
        index.md
        <entity>.md
    events/
      index.md
      <event>.md
```

Use `pillars.md` for construction requirements and capability targets. Use `foundations/physics/` for the physical baseline and explicit fictional admissions. Use `foundations/advancements/` for tier meanings, the approved advancement catalog, and focused advancement definitions. Use `domains/` for reusable derived rules and capabilities. Use `designs/` for complete configurations. Use `history/` for every named or deployed realization and its temporal state.

Let `foundations/physics/index.md` own the default that established reality applies except where a linked admission says otherwise. Do not create a general restatement of known physics or a separate baseline document; create focused physics files only for explicit admissions or world-specific physical facts that require their own authority.

Create an optional layer document such as `tiers.md` only when that concept exists, but never invent an alternative path for it. Omit unused registry branches instead of creating empty directories; when a category gains its first authority, use the canonical path. Add domain, design-kind, and entity-kind directories as needed without renaming the fixed authority layers.

Apply these filesystem rules:

- Give every canonical directory an `index.md` that owns scope and routes to focused authorities.
- Keep indexes compact. Repeat only discovery metadata such as titles, dates, and links; do not duplicate substantive explanations.
- Give each substantive claim one focused owner and link to it from consumers.
- Use lowercase kebab-case names. Do not create `misc`, `unsorted`, or other authority-ambiguous buckets.
- Keep canonical files free of authoring candidates, unresolved proposals, research notes, and archived alternatives. Store those outside `doc/world/` in project-declared noncanonical locations.
- Use one document per substantial authority, not one document per noun. Promote a subject to its own file when it recurs, owns several independent facts, has meaningful dependencies or a lifecycle, or will be changed independently.
- Keep a simple subject as a section in its owning document. Turn a complex subject into a directory only when focused child documents need distinct ownership; use its `index.md` to route those owners.

## Document Contracts

Give `doc/world/index.md` the sections `## Canon Boundary`, `## Authority Order`, `## Protected Authorities`, and `## Authorities`. Use it to establish the canonical root, dependency order, explicitly locked documents, and links to each layer without repeating world facts.

Give every other index the sections `## Scope` and `## Authorities`. Add temporal routing sections to history indexes as specified below. Move a domain-wide substantive rule into a focused document and link it rather than hiding it in an index.

Give `pillars.md` the sections `## Construction Requirements`, `## Capability Targets`, and `## Boundaries`. Keep desired outcomes distinct from physical mechanisms and already-achieved capabilities.

Begin every substantive document with one top-level title followed by an `## Authority` section that states:

- **Owns:** one precise sentence naming the document's exclusive authority.
- **Depends on:** direct links to every upstream authority needed to interpret or validate its claims, or `None` for a physical root.

Then use sections appropriate to the authority type:

- For physics or fictional admissions, cover the rule, scope, observable consequences, conservation behavior, and exact boundaries of the admission.
- For advancements and domain capabilities, cover the granted capability, operating envelope, inputs and costs, limits and non-capabilities, and failure conditions.
- For integrated designs, cover purpose, dependencies, configuration, relevant budgets and constraints, operating envelope, and failure or degraded states.
- For historical periods, entities, and events, include `## Temporal Scope` and the applicable identity, lifecycle, state, relationships, preconditions, event, and consequences sections.

State unknowns as unknown without inventing values. Distinguish an in-world uncertainty from an unresolved authoring proposal; only the former belongs in canonical world truth.

## Temporal History

Treat history as the complete time-indexed realization of the world, including the latest documented period. Do not create a separate present-state authority and do not use unqualified terms such as `current` or `present` when the intended date or period can be named.

Use `doc/world/history/index.md` as the mandatory temporal entry point. Keep it useful for discovery by recording:

- the total documented temporal range;
- periods in order with their boundaries and links;
- major transitions when needed for orientation;
- links to period, entity, and event registries.

Give the history index the sections `## Scope`, `## Temporal Coverage`, `## Periods`, optional `## Major Transitions`, and `## Authorities`. Give each period index `## Scope`, `## Temporal Scope`, `## Active Entities`, `## Local Timeline`, and `## Authorities`.

Do not make a second exhaustive chronology by default. Let each period `index.md` provide its local timeline and links to active entities, deployed designs, available capabilities, and relevant events. Split the root history index only when necessary, while preserving it as the stable compact entry point.

Apply temporal scope according to the subject:

- A period document states its exact interval or explicit relative bounds and the spatial or civilizational scope to which its claims apply.
- An event document states its date or bounded interval and links to the containing period. Keep a minor event inside a period document; create a focused event document only when it has substantial causes, consequences, or reuse.
- An entity document states its lifecycle rather than pretending to cover one period. Link its formation, transformations, phases, and dissolution to the owning periods or events. Keep a minor entity inside its period authority until it merits independent ownership.
- A period index lists active entities and links to focused relationships for discovery. If a period has only a few cross-sectional facts, its index may own them under an `## Authority` section; otherwise focused period-subject documents own that state. Entity documents continue to own identity and continuity, and event documents own dated changes.
- A capability or design document defines what is possible independent of a particular deployment date. History owns when, where, and by whom that capability or design was discovered, available, built, deployed, altered, or lost.

If a claim changes during a period, qualify it with a narrower interval or divide the period. Do not imply that a condition held throughout an interval merely because it appears in that period's document.

## Authority and Canon

- Follow explicit operator decisions and project-declared locked authorities.
- Locate the focused owner of each claim. Within its scope, the focused owner controls over broader or dependent documents.
- Keep each substantive claim in one owner and link to it from consumers instead of duplicating it.
- Treat approved canonical content separately from candidates, authoring questions, research, and archives.
- Use research as evidence. It may justify changing authority but never changes world truth by itself.
- Treat an absent mechanism, missing number, or unresolved outcome as unresolved rather than approved or impossible.

## Dependency-First Workflow

Before answering, reviewing, or editing:

1. Classify every material claim by domain and hierarchy layer.
2. Read the project's instruction files and authority entry points.
3. Identify the focused owners for the task's claims.
4. Traverse all relevant upstream dependencies before judging a derived claim.
5. Read adjacent authorities when the claim crosses domains.
6. For a time-dependent claim, enter through `history/index.md`, select the applicable period, and then read the focused entities and events.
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

Do not let a shared word, evocative name, tier label, or nearby technology transfer capabilities between those levels.

## Change and Review Rules

- Change the highest authority that is actually wrong before repairing dependent documents.
- Require explicit approval before changing a locked foundation, fictional admission, or protected advancement catalog.
- Reconcile contradictions in authority before relying on either side.
- Report downstream consequences of every upstream change, including configurations and affected historical periods, entities, and events.
- Preserve uncertainty where the evidence supports possibility but not a specific mechanism or performance figure.
- State whether a concern is an actual canonical contradiction, an unresolved gap, or only a prohibited interpretation.

For completion, verify that no applicable upstream owner was skipped, every hard numeric limit was carried forward, noncanonical material remained noncanonical, and all affected downstream claims were identified.

## Routing Examples

- For a human-performance target, consult the relevant pillar, physics, applicable advancements, focused biological and medical capabilities, and only then an integrated vehicle or habitat design.
- For a reactor change, consult physics, the advancement envelope, the reactor authority, fuel logistics, conversion, thermal rejection, storage, structural limits, and every named installation that uses the reactor.
- For a faction at a particular date, enter through the history index, read the containing period, the faction lifecycle, and relevant events, then consult the upstream institutions, technologies, designs, and resources that period makes available.
