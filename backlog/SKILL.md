---
name: backlog
description: Maintain the full delivery sequence in doc/backlog.md and select ready work for the active implementation plan. Use for multi-phase projects, dependencies, and progress across execution windows.
---

# Backlog

`doc/backlog.md` holds the full delivery sequence. Group related outcomes under descriptive
headings. Give each work item a stable reference, an observable outcome, its dependencies
or blocker, and any required acceptance gate. Include links to owning design or evidence
when useful. Keep implementation details in the active plan.

1. Read the relevant section and its dependencies. Use headings or item references to avoid
   loading unrelated work.
2. Select the next ready item or explicitly authorized set of independent items. Supply the
   outcome, scope, constraints, and acceptance conditions to `implementation-planning` as
   ordinary work input. Track which item the selected work advances here and leave the
   active plan independent of this file.
3. Record completion only after the required acceptance gates pass. Keep the outcome and
   useful evidence link, then select the next ready item under the applicable continuation
   policy. Record unresolved blockers without representing their work as complete.

Other workflows may contribute ordinary work items. They own their specialized rules.
The backlog owns sequencing and status. Owning design documents control the behavior.
