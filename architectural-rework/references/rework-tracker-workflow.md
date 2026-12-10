# Rework Workflow

## Cutover Record

In `doc/rework/<name>/REWORK.md`, keep:

- `# Target Docs` — controlling target design links.
- `# Cutover Boundary` — permitted live dependencies, intentional gaps, and any shims
  with their removal conditions.
- `# Work` — link to the replacement work in `doc/backlog.md`.

Add `# Reference Snapshot` for archived references or `# Forbidden Local APIs` when needed.
Keep design decisions in their owning docs, work status in the backlog, and detailed
verification in its evidence record.

When updating an existing record with an inline checklist, move the items, statuses, and
dependencies to the backlog and replace the checklist with its link.

## Creating And Executing A Rework

1. Choose a short lowercase name, settle the relevant target design, and record the
   cutover boundary before removing live material.
2. Use `backlog` to record the full replacement sequence and its acceptance gates. Include
   removal, replacement, gap closure, and final verification. Translate cutover constraints
   into dependencies or explicit requirements on the affected items.
3. Move obsolete docs and source under `old-doc/` and `old-code/` in the rework directory.
   Remove obsolete source from live project membership. Keep surviving work within the
   recorded cutover boundary, even during a build or runtime gap.
4. Implement against target-state contracts in live paths. Archived code is reference
   material. Rewrite any reusable leaf behavior against the new boundary.
5. Update the backlog at acceptance, blocker, or handoff. Update the cutover record only
   when a cutover constraint, archive reference, or target authority changes.

## Closing A Rework

Close a rework by replacing `doc/rework/<name>/` with `doc/rework/<name>.zip` in one closure commit. The ZIP is
an inert sealed artifact intended to keep completed rework contents out of casual file and content
search. The changed live repository is the rework's result.

Before archiving:

1. Confirm every assigned work item is complete, the cutover boundary and normal verification gates pass,
   and no target-state decision remains only inside the rework.
2. Find every live reference to the rework and identify any fact or evidence
   that still needs a durable owner. Prepare the required edits, but do not detach live authority
   before the temporary archive passes verification.
3. Resolve the exact source and destination under `doc/rework/`; refuse closure if the source or any
   contained entry is a reparse point, the destination already exists, ownership overlaps another
   task, or either path is outside that directory.

Create a complete source manifest containing every file and directory's normalized relative path and
entry type, plus each file's byte length and SHA-256 hash; include hidden entries. Create the ZIP at a
temporary sibling path, never over the source. Use available built-in or system ZIP tooling that
preserves hidden entries and empty directories; do not install software for closure. If no available
tool can satisfy the preservation and validation requirements, stop and ask the Operator.

Before extraction, inspect the ZIP central directory. Normalize each entry path; require every entry
to remain under the single `<name>/` root; and reject rooted, drive-qualified, traversing, corrupt, or
normalized-duplicate entries. Test-extract only a passing archive into a fresh, non-reparse,
task-owned temporary directory. Build the same complete manifest from the extraction and require
exact path, type, length, and SHA-256 parity with the source.

Only after archive verification succeeds, move any still-needed durable fact or evidence
into its proper owner and remove live references to the cutover record and archive;
no consumer may cite the directory, ZIP, or closure commit. Recompute the complete source manifest
immediately before deletion, after re-resolving the source under `doc/rework/` and rechecking all
reparse-point exclusions; abort if it differs from the verified manifest.

Move the temporary ZIP to `doc/rework/<name>.zip`, verify that its SHA-256 matches the verified
temporary archive and that its central directory remains readable, remove the exact source directory,
and verify that the ZIP exists, the source no longer exists, and live searches do not reference the
removed directory. Commit the durable-owner edits, reference removals,
source removal, and ZIP addition together using exact owned paths under the applicable
multi-agent VCS policy. If any step fails, preserve the last verified source or archive, report the
exact partial state, and do not improvise cleanup.

Closed ZIPs are not authority, evidence, provenance, or reusable history. Do not link, index, search,
extract, inspect, or edit them during ordinary work. Only explicit Operator direction may authorize
forensic access; new replacement work starts from live authority under a new rework rather than
reopening the closed one.

## Verification

At each affected acceptance boundary, verify that live paths have no references to archived
source or forbidden APIs, obsolete design has left authoritative locations, and any shim
still in use satisfies its recorded constraint and removal condition. Confirm accepted
outcomes and remaining work in the backlog before closing.
