---
name: architectural-rework
description: Manage architectural replacement, archival of obsolete material, cutover gaps, and closure. Use when replacing a live architecture.
---

# Architectural Rework

## Core Rule

Treat an architectural rework as a removal-first clean replacement with explicit authority, archive, and cutover boundaries.

Do not migrate by keeping obsolete implementation alive behind adapters, compatibility layers, bridges, or transitional flows unless the operator explicitly approves that workaround.

- Stop and ask the operator if the durable plan requires a step that cannot technically work without a migration adapter or untracked workaround.

During an active rework, do not preserve obsolete live behavior by naming it legacy, transitional, compatibility, or compile-only surface. If existing docs describe an obsolete behavior that way, reconcile the docs to the target architecture before implementing. Treat obsolete APIs, tests, protocol probes, and call paths as removal candidates unless the operator has explicitly approved a bounded exception.

After target authority and the cutover record exist, remove obsolete docs and source from
authoritative locations and live project membership. A documented cutover gap may temporarily
break build or runtime behavior.

The operator may authorize isolated qualification before cutover. Keep that work independent
of the live execution path and record when production removal starts.

Record the gap in the cutover boundary and track its resolution as a work item.

Iterative work during a rework means iteratively adding the new target implementation after the obsolete implementation has been removed. It does not mean iteratively reshaping old code toward the target design.

## Removal Gap And Cutover Shims

The intentional gap is the mechanism that prevents defaulting to incremental migration. Once
obsolete code is archived, the surviving outer code may have jagged edges where dependencies used
to exist. Authorize and briefly explain each gap in `# Cutover Boundary`. When an active durable-plan
phase touches a gap, reflect that gap in the phase; do not copy unrelated gap history into the plan.

Temporary cutover shims are allowed only after the obsolete implementation has been removed. They may connect surviving outer code to the new replacement boundary as that boundary is built.

An allowed cutover shim must be:

- Minimal: only enough surface to connect a surviving edge to target-state replacement code.
- Forward-facing: its design points at the target docs and replacement boundary, not the archived implementation.
- Tracked: authorized in `# Cutover Boundary` with its short reason and removal condition.
  Track removal as a work item.
- Isolated: it does not import, wrap, call, extend, or preserve archived code.

Do not create a shim that keeps obsolete models authoritative, routes new code through old shapes, or gradually migrates old implementation internals toward the target design. That is a migration adapter, not a cutover shim.

## Authority Model

Target-state design stays in the normal authoritative locations:

- User-visible feature behavior stays in authoritative feature docs.
- Cross-feature or cross-package technical architecture stays in authoritative system docs.
- Local package, subproject, or artifact boundary contracts stay in their authoritative package docs.
- Project-declared root or parent authority docs are used only when the project assigns them a target-state role.

New source code stays in final live source locations.

Obsolete material moves under the rework archive:

- Obsolete docs: `doc/rework/<name>/old-doc/...`.
- Obsolete source snapshots: `doc/rework/<name>/old-code/...`.

The cutover record is `doc/rework/<name>/REWORK.md`. It links to the work sequence in
`doc/backlog.md`. Use `backlog` to record checkpoints, work items, dependencies, and
completion gates. Express cutover constraints as ordinary work requirements and keep their
authority in the cutover record.

A closed rework is sealed as `doc/rework/<name>.zip`; no live sibling `doc/rework/<name>/` directory remains. The ZIP is inert and nonreferable: the changed live repository is the result, and only explicit Operator-directed forensics may inspect the archive.

Before handing off work, resolve material target-design gaps in the owning docs using
`project-doc-authority`. Record a blocker on the affected work item until resolved. If
`demo` is available, plan demos for observable replacement outcomes and include explicit
operator acceptance in the corresponding work items. Reuse the same acceptance result
when a phase and a replacement outcome share a demo.

Before source edits, read the current work, the relevant backlog slice, and the applicable
cutover and target-design sections. Reuse unchanged readings.

## Required Workflow Reference

Follow [the rework workflow](references/rework-tracker-workflow.md) for the cutover record,
archival, and closure. Read the complete closure procedure before closing a rework.
