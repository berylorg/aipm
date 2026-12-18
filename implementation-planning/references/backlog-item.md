# Backlog item notes

Use `doc/backlog/<id>.md` when needed to plan, implement, verify, accept or resume
work, or to preserve consequential decisions and failed approaches. Create the directory
on demand. A future backlog item may already need a note. Simple work may never need one.
Keep notes in version control. There is no required template.

Use the [backlog item ID](backlog.md) as the filename stem. For example,
`edit-autosave` uses `doc/backlog/edit-autosave.md`. Keep all step details
in that same note.

A note can hold the entire proposed implementation architecture, responsibility split,
alternatives and reasons. Revise it as the implementation evolves. Use `failure-logging`
for consequential corrections. Promote enduring constraints as soon as independently needed.
Existing requirements govern the plan. Do not copy the final implementation into design.

Write the smallest useful account of what remains true across the whole backlog item.
For example, retain a dependency invisible from delivery order, a difficult decision
still awaiting input, a shared demo agreement, or which interactions still need tests.
Keep progress checkboxes in the backlog. Use the backlog item's single optional
note for context shared across steps, blockers, the next action and
enough verification context to avoid repeating costly work. Preserve
essential earlier progress when compacting. Reference authoritative details directly.

A note owns only its backlog item's working context. For a dependency, state the
local consequence and point to the owner. Check status and order in the backlog.
Put actions in the responsible backlog item and requirements in design. Never copy
another backlog item's status or assign it work here. Keep shared instructions in
one place as described below.

Consider identity and ownership across copies and restores, precedence, concurrency,
cancellation, partial failure, cleanup and externally supplied data where relevant.
Select cases that affect acceptance. Avoid boilerplate lists, duplicate specifications,
chronological logs, raw output and mandatory numbered subdivisions.

Update the note as facts change, especially before handing off unfinished work.
Keep shared acceptance instructions with the first unchecked backlog item in the group.
When that changes, transfer the instructions and update links from related notes.
Leave progress for each item with its original ID.
Compact stale working details while retaining significant rejected approaches, evidence
and reasons. Never append note contents to the backlog.

## Preserve history

Before any deletion, including cancellation or consolidation, transfer outstanding work
and review the final meaningful contents. Commit that version to Git if needed. Verify
from the repository root that all three checks pass for the actual note path.

```sh
git cat-file -e "HEAD:doc/backlog/<id>.md"
git diff --quiet HEAD -- "doc/backlog/<id>.md"
git diff --cached --quiet HEAD -- "doc/backlog/<id>.md"
```

If any check fails, keep the note and reconcile the difference within your ownership.
If a required commit is unavailable or unauthorized, keep the note and report pending cleanup.
Once all checks pass, delete the unchanged note in a subsequent commit, normally with the
backlog update. Follow `multi-agent-vcs` for scoped commits. Never automatically squash
history. No note means no archival commit.
