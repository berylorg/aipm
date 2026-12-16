# Checkpoint working memory

Use `doc/checkpoints/<id>.md` only when it adds information needed to plan, implement,
verify, accept or resume that checkpoint. Create the directory on demand. A simple
checkpoint may never need a file. A future one may already have findings worth saving.
Keep notes in version control while needed. There is no required template.

Write the smallest useful account of what remains true across the whole checkpoint.
For example, retain a dependency invisible from delivery order, a difficult decision
still awaiting input, a shared demo agreement, or which interactions still need tests.
Keep progress checkboxes in the backlog. Use the checkpoint's single optional
note for context shared across work items, blockers, the next action and
enough verification context to avoid repeating costly work. Preserve
essential earlier progress when compacting. Reference authoritative details directly.

A note owns only its checkpoint's working context. For a dependency, state the
local consequence and point to the owner. Check status and order in the backlog.
Put actions in the responsible checkpoint and requirements in design. Never copy
another checkpoint's status or assign it work here. Keep shared instructions in
one place as described below.

Consider identity and ownership across copies and restores, precedence, concurrency,
cancellation, partial failure, cleanup and externally supplied data where relevant.
Select cases that affect acceptance. Avoid boilerplate lists, duplicate specifications,
chronological logs, raw output and mandatory numbered subdivisions.

Update the note as facts change, especially before handing off unfinished work.
Keep shared acceptance instructions with the first unchecked checkpoint in the group.
When that changes, transfer the instructions and update links from related notes.
Leave checkpoint-specific progress with its original ID.
Remove superseded material. Transfer outstanding findings and durable knowledge
before deleting the note on completion. Never append its contents to the backlog.
