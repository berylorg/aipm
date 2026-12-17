---
name: implementation-planning
description: Organize known work, prioritize backlog items, and plan, resume, verify or complete implementation. Use for backlog grooming, dependencies, scope changes, acceptance and handoffs.
---

# Implementation planning

A backlog item is the unit of acceptance. Group related work that can be
tested, reviewed and accepted together. Optional unnumbered steps
show progress within a backlog item.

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
4. Check the inventory entry. If a note exists, follow the
   [history protocol](references/backlog-item.md#preserve-history) for its separate deletion.
   Report completion for each backlog item and stay within the Operator's continuation scope.
