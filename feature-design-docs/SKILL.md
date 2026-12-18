---
name: feature-design-docs
description: Maintain authoritative feature docs for user-visible workflows, UI interactions and states (including disabled and error states), rigor, supplements, and mockups. Keep implementation plans in backlog item notes.
---

# Feature Design Docs

## Core Rule

Use `doc/features/<feature>/design.md` as the entry point for one coherent feature.
Define what users can observe and under which conditions, including interactions,
visible state, disabled actions and failures.

Product behavior belongs here even when a single package implements it.
Apply the [design structure](../project-doc-authority/SKILL.md#design-structure)
and [feature authority rules](../project-doc-authority/SKILL.md#feature-docs). Follow its
[design change rule](../project-doc-authority/SKILL.md#design-changes)
for feature contracts and normative supplements.

In `# Engineering Rigor`, select the feature scope's versioned rigor profile and modifiers using
the `engineering-rigor` skill. Put user-visible consequence, recovery, trust, and exposure
requirements here when they cannot be expressed by catalog identifiers. Do not duplicate generic
profile definitions or package-local implementation constraints.

## Feature Scope

Before writing or updating a feature doc:

1. Read project instructions and any project-declared documentation authority.
2. Read relevant system and package docs when implementation ownership affects feature wording.
3. Identify the feature's user-visible workflows and non-goals.
4. Identify UI surfaces, commands, visible states, disabled states, recovery states, and user-facing failure behavior.
5. Separate feature-owned behavior from system architecture and package-owned reusable boundaries.

## Design Content

Capture the user-visible contracts implementation must satisfy:

- User workflows, visible outcomes, and disabled/error states.
- UI surfaces, interaction states, empty states, and recovery states.
- User-facing commands, menus, actions, and permissions.
- Visible ordering, identity, provenance, and user-intent preservation.
- User-visible async, cancellation, retry, rollback, and partial-failure behavior.
- Accessibility, localization, and visible performance expectations.
- Systems and packages that implement the feature, named without defining their internal contracts.

Keep implementation proposals in backlog item notes. Route only lasting intent that code cannot
convey to optional system or package docs according to ownership.

## Supplemental Files

Use supplements when they improve review or retrieval. Before redistributing contracts,
apply the [decomposition workflow](../project-doc-authority/SKILL.md#authority-decomposition).
Purely illustrative additions need no decomposition review.

- Link it from `doc/features/<feature>/design.md`.
- State whether it is normative, illustrative, or historical.
- Keep normative decisions consistent with the feature entry point and higher authority.
- Keep normative rigor details consistent with the profile and modifiers named in the feature entry
  point.
- Do not let mockups override written behavior unless the feature entry point explicitly says they do.
