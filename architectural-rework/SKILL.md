---
name: architectural-rework
description: Replace an existing architecture, choose a transition strategy, govern temporary coexistence or gaps, and verify complete cutover. Use when changing a live architectural boundary.
---

# Architectural rework

Optimize for a clean final architecture and the least total work to reach it.
Check existing code, tests, feature requirements and enduring constraints under
`project-doc-authority`. Use `failure-logging` to look for earlier attempts. The proposed
replacement architecture may live entirely in backlog item notes. Identify obsolete responsibilities, surviving consumers
and required continuity, including persisted state. Preserve useful implementation
that already fits. Obsolete tests and interfaces need no preservation merely
because they exist. Apply the [design change rule](../project-doc-authority/SKILL.md#design-changes)
to target revisions, including transfers and retirements of responsibilities.

## Choose a strategy

Choose by coupling, cost, required availability and the ability to qualify the
replacement independently. Different boundaries may justify different choices.

- Remove first when keeping old abstractions would distort the replacement.
  Accept an explicit build or runtime gap where permitted.
- Build independently when the current product must keep working or the new
  capability can be exercised separately. Switch consumers when ready and
  remove the obsolete path.
- Replace in place when existing code fits the target and direct changes to
  ownership, interfaces or dataflow are cheaper.

Avoid adapters, temporary APIs, dual writes, fallback routing or extra tests
whose sole purpose is keeping intermediate states working. Do not invent a
continuity requirement. Honor actual compatibility obligations. Require explicit
authorization for exceptional temporary bridging and define its removal condition.

## Manage the transition

Keep a single temporary `doc/rework/<name>.md` while a transition needs coordination.
Include only the applicable design references, replacement boundary, chosen strategy,
allowed dependencies or gaps, cutover constraints and removal conditions. Update it
when those constraints change. Keep the target design clean.

Delegate sequencing, implementation, review and acceptance to `implementation-planning`.
Supply the record as a temporary constraint on affected work. Keep no separate work
list, status tracker or acceptance history here. Read the applicable transition
constraints before changing affected code.

Use version control to recover superseded material. Record a baseline revision if
useful. Confirm recoverability before removing material and preserve unrelated or
uncommitted work. Explicitly handle anything requiring retention outside version
control. Routine reworks need no source snapshots or archive packaging.

## Close

Verify the intended consumers use the replacement, required continuity holds,
gaps are resolved and obsolete paths, temporary bridges and superseded authority
are gone. Check for lingering references and move any lasting decisions to their
owners. Remove the transition record and its live links when cutover is accepted.
