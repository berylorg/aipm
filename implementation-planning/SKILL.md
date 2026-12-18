---
name: implementation-planning
description: Use for substantive design changes including docs-only work, backlog grooming, and any implementation from direct requests through verification, acceptance and handoff. Reconcile design, implementation and delivery coverage.
---

# Implementation planning

A backlog item is the unit of acceptance. Group related work that can be
tested, reviewed and accepted together. Optional unnumbered steps
show progress within a backlog item.

## Reconcile delivery

Treat the [backlog](references/backlog.md) and [backlog item notes](references/backlog-item.md)
as one delivery inventory. Apply this process on the
[design change trigger](../project-doc-authority/SKILL.md#design-changes),
as work or evidence changes, before handoff and before closure. Make the
necessary inventory edits within scope. Only proceed to work selection
and implementation when the assignment authorizes them.

1. Trace affected governing requirements through their consumers. Compare
   current implementation and valid verification evidence with open and
   completed rows and relevant notes. Match outcomes by meaning across
   backlog items. One change may affect several backlog items and one backlog item
   may cover many requirements.
2. Credit behavior already verified under the current contract. Leave adequate
   coverage alone. Update existing work first, even if only a note's checks,
   dependencies or acceptance instructions change. Consolidate duplicates,
   resolve conflicting plans and retire obsolete or superseded work without
   marking it delivered. Preserve surviving obligations, IDs and references.
   Follow the [history protocol](references/backlog-item.md#preserve-history)
   before deleting a note.
3. Capture uncovered implementation or verification, including gaps in
   previously accepted work. Preserve past acceptance and track the remaining
   work in open backlog items. Add a backlog item only where existing work cannot
   cover it, normally under Unsequenced. Distinguish missing evidence from
   missing behavior. Record unresolved design dependencies without guessing
   the solution.
4. Recheck coverage and consistency after edits. Preserve authorized scope,
   priorities and sequencing. Reconciliation grants no permission to start
   implementation, promote ideas or expand an assignment. Respect explicit
   file and task limits. In audit-only work make no edits. Report unresolved
   or out-of-scope gaps, their owners and the changes needed.

## Select work

Use [backlog conventions](references/backlog.md) when selecting or changing work.
Honor the Operator's assignment first. On continuation, resume the assigned work
before selecting new work. Otherwise start with the first unchecked backlog item under
Sequenced. Read its [working notes](references/backlog-item.md) and any related
notes for dependencies or shared acceptance. A missing note says nothing about
readiness.

Within a backlog item with steps, resume the first unchecked step.
When all are checked, resume verification and acceptance of the item.
Keep the first unchecked row at each level actionable. Correct stale ordering when selecting
work, whenever blockers or acceptance arrangements change, and before handoff.
If all remaining sequenced work is blocked, report what would unblock it.
Reordering never expands the assignment.

## Establish readiness

Before coding each logical piece of work, including work discovered within a backlog item,
identify the consumer and the behavior being introduced, changed, reused or replaced.
Respect tests-only assignments and temporary constraints from the originating workflow.

1. Use `project-doc-authority` to identify requirements and inspect the implementation.
   Apply `gui` to graphical work and resolve `engineering-rigor`. Use `failure-logging`
   for targeted history lookup when earlier attempts matter.
2. Derive verification from the requirements before choosing an approach. Use `demo`
   for outcomes that warrant a walkthrough. Check the proposed approach against
   [architecture readiness](../project-doc-authority/SKILL.md#architecture-readiness).
3. Check each material requirement against the proposed work, verified existing
   behavior or explicitly planned work. Resolve gaps before coding. Deferring work
   never permits a conflicting implementation.

If a required step cannot work, report the issue and a proposed correction.
Honor applicable allowances for adjustments. Never introduce an unapproved workaround.

## Implement and resume

When a single row hides meaningful progress, add steps under the item in the
backlog. Maintain them as work emerges, is verified or changes order. Sync
them before handoff. Keep routine implementation steps off the list.
Create a separate backlog item when an outcome needs independent scheduling
or acceptance. Confirm ordering if intent is unclear.
Use focused checks during development. Do not require a separate acceptance cycle
or a working intermediate product for each task. Recheck the affected requirements
when responsibilities, scope or the proposed approach change.

Verification plans are temporary. Keep scenarios, edge cases, instrumentation needs
and manual checks in the optional backlog item note when useful across steps
or sessions. Preserve repeatable checks in test or benchmark code.
For temporary execution files follow `agent-workspace`. Prefer the backlog item ID
as the task name when practical and unambiguous. Keep concurrent work distinct.

## Accept and close

1. Check the delivered outcome against the governing specifications. Look for omissions
   and substitutions even where the plan and tests agree. Exercise the intended consumer,
   interactions, edge cases and failures. Reuse valid evidence. Obtain required independent
   or adversarial review and ask reviewers to identify missed requirements directly from
   the specifications. Resolve material findings and recheck affected guarantees. Keep
   optional hardening separate.
2. Complete required demos and obtain explicit acceptance. Keep every backlog item covered
   by a shared walkthrough open until its acceptance. Preserve unresolved blockers
   in working notes before a handoff.
3. Review any note against the delivered outcome. Transfer enduring requirements, evidence,
   qualifying costly investigations and outstanding work to their owners.
4. Reconcile against current authority once more. Keep the backlog item open for
   any unmet obligation within its acceptance boundary. Otherwise check the
   inventory entry. If a note exists, follow the
   [history protocol](references/backlog-item.md#preserve-history) for its separate deletion.
   Report completion for each backlog item and stay within the Operator's continuation scope.
