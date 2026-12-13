---
name: implementation-planning
description: Organize known work, prioritize checkpoints, and plan, resume, verify or complete implementation. Use for backlog grooming, dependencies, scope changes, acceptance and handoffs.
---

# Implementation planning

A checkpoint is one independently verifiable piece of product behavior or internal
functionality. It is the boundary for integrated testing, review, polishing and any
Operator acceptance. Size it around what can be accepted together. Session length,
helper functions and commits do not determine the boundary.

## Select work

Use [backlog conventions](references/backlog.md) when selecting or changing work.
Honor the Operator's assignment first. On continuation, resume the assigned work
before selecting new work. Otherwise take the first open sequenced item. Check
for [working notes](references/checkpoint.md) for that ID, including findings
left before implementation began. Check related notes for shared acceptance or dependencies
when selecting one item out of order. A missing note says nothing about readiness.

## Establish readiness

Read the relevant design authority and any temporary constraints supplied by the
originating workflow. Apply the architecture-readiness review in `project-doc-authority`
and resolve the effective `engineering-rigor` contract. Identify the actual consumer,
observable outcome and acceptance requirements. Determine whether an observable
change merits a demonstration under `demo`. Respect tests-only assignments.

Resolve material choices about ownership, dataflow, interfaces, failure, recovery
and limits in the owning design before implementing the affected behavior.
Investigations may establish facts without authorizing a design. Private choices
are fine when all alternatives preserve the contract. If a required step cannot
work, report the issue and a proposed correction. Honor applicable allowances
for adjustments. Never introduce an unapproved workaround.

## Implement and resume

Decompose only as useful. Keep supporting work inside the checkpoint. Split out
independently acceptable new outcomes and confirm ordering if intent is unclear.
Use focused checks during development. Do not require a separate acceptance cycle
or a working intermediate product for each task. Reassess readiness when findings
change the design or scope.

Maintain optional working notes only when they help another session act correctly.
For temporary execution files follow `agent-workspace`. Prefer the checkpoint ID
as the task name when practical and unambiguous. Keep concurrent work distinct.

## Accept and close

1. Exercise the complete outcome through its intended consumer. Cover interactions,
   edge cases and failure behavior under the applicable rigor contract. Reuse valid
   evidence. Obtain independent or adversarial review wherever required. Address
   material findings and recheck affected guarantees. Do not block on optional hardening.
2. Complete required demos and obtain explicit acceptance. Keep every item covered
   by a shared walkthrough open until its acceptance. Preserve unresolved blockers
   in working notes before a handoff.
3. Put lasting decisions in their owning design documents. Preserve required evidence,
   reusable findings and still-needed artifacts under their respective owners.
   Transfer only actionable outstanding information to the work it concerns.
4. Check the inventory entry and delete its temporary note. Report completion at
   checkpoint level. Follow the Operator's continuation scope. A completed assignment
   does not authorize unrelated work.
