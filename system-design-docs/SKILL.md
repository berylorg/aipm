---
name: system-design-docs
description: Create and maintain system design docs for internal architecture and rigor shared across features or packages. Use doc/systems for ownership, lifecycle, dataflow, storage, integration, and shared technical guarantees; use feature docs for product behavior.
---

# System Design Docs

## Core Rule

Use `doc/systems/<system>/design.md` for internal cross-feature or cross-package architecture that
neither user-visible feature behavior nor one package owns. Follow `project-doc-authority`'s
taxonomy and reconcile any project-declared alternative before treating this default as authority.

Systems own shared responsibilities, concepts/identities, state/lifecycle/consistency, storage,
projections/caches/invalidation, event ingestion/streaming, retry/cancellation/recovery/partial
failure, backend/provider/tool/protocol integration, and security/privacy/resource/performance
guarantees. Feature docs own visible product contracts. Package docs own local public boundaries
and private mechanics.

System docs satisfy feature-owned behavior and project-declared authority. They outrank package
docs for shared technical invariants. Package docs govern private details that preserve shared contracts.
Move misplaced product behavior to feature docs and shared architecture out of feature/package
docs, or ask the operator to confirm a documentation-policy change. Consumers may name/link the
system contract without duplicating its action matrices, schemas, dataflow, or lifecycle policy.

## Required Structure

Require `# Goals`, optional `## Non-goals`, `# Decisions`, then `# Engineering Rigor`.
Goals state the internal problem and architectural outcome. Keep temporary plans, migration steps
and status, and implementation diaries out of system docs. Decisions contain target state only.

Use `engineering-rigor` to select the system's versioned profile/modifiers. Add shared technical
trust boundaries, operating envelopes, blast radii, and consequences only where catalog identifiers
are insufficient; do not duplicate profile definitions or participating packages' local declarations.

## Architecture Readiness

Before scheduling a system slice, apply `project-doc-authority`'s architecture-readiness review.
Resolve material choices about ownership, participant responsibilities, observable behavior, state
transitions, lifecycle, dataflow, consistency, failure and recovery, operating limits, and observable
acceptance evidence in the owning feature, system, or package docs. Do not defer them to work
records, tests, or source. Private mechanics may stay open when they preserve the boundary and evidence.

## Placement

Use lowercase hyphenated names for stable internal boundaries, such as `conversation-history` or
`backend-runtime`. Keep supplements under the system directory only when they reduce entry-point
size or improve review. Link each from `design.md` as normative, illustrative, or historical.

Before editing to redistribute normative contracts or decompose existing authority, apply
`project-doc-authority`'s authority-decomposition workflow for review signals, contract preservation,
co-reading, routing, and selective-read validation. Purely illustrative additions do not require it.

## Workflow

1. Read project instructions and declared root/parent authority, relevant feature contracts,
   participating package `doc/design.md` files, and applicable project constraints.
2. Place each fact in its owning layer. Define the boundary and non-goals first. Name participating
   packages without specifying private internals, state testable invariants, and identify the
   lower-level docs that must obey them.
3. After writing, update a required documentation catalog for a new entry point; related feature
   docs receive visible consequences and links, and package docs receive local responsibilities
   and consumed contracts. Schedule implementation only after the slice passes architecture readiness.
