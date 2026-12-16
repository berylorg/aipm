---
name: exploration-memory
description: Preserve reusable findings from costly internal and external investigations under doc/memory. Use for project experiments, benchmarks, source analysis, dependencies, standards, research, UX evidence, or legal and regulatory sources.
---

# Exploration Memory

## Core Rule

Use `doc/memory/` when a reusable finding would spare future agents costly investigation
of the project itself, external sources or both. Preserve the reasoning and its limits.
Skip trivial lookups, routine verification results and acceptance logs. Memory has no
authority over project design, policy or plans.

If an outcome changes target state, update the controlling design or plan document instead of leaving the decision only in memory.

## Conditional Authoring Reference

Before creating, editing, or refreshing a memory note, or reviewing or validating its authoring conformance, read [references/note-authoring.md](references/note-authoring.md) completely. It defines the normative path identity grammar, authority-specific path shapes, filename rules, note format, and source fields.

A read-only investigation that only locates and consumes existing memory notes does not need the authoring reference. Search or list `doc/memory/` and relevant sibling files directly.

Do not require or default to `index.md`. If an index file exists, treat it as optional navigation only, never as authoritative or complete. List or search sibling files before deciding which investigation file to read or create.

If no existing path fits an external source, use its narrowest stable public authority. Ask the operator before creating a new top-level authority when the source identity is ambiguous.

## Source Stability

Before reusing a finding, check that its source identity and conditions still apply.
Account for relevant local changes since the recorded revision.

## Investigation Workflow

Before a broad investigation:

1. State the question the investigation must answer.
2. If the task may create or refresh a note, read the authoring reference and determine the source authority, memory scope directory, and focused investigation filename. For read-only use, search or list `doc/memory/` to locate relevant scopes instead.
3. Identify the exact source revision, build or version and the conditions relevant to the question.
4. List or search sibling files in the memory scope and consult any relevant existing investigation files.
5. Search local use sites, wrappers, adapters, re-exports, tests, plans, and design docs before opening broad upstream sources.
6. Inspect only the papers, docs, source files, symbols, modules, callbacks, lifecycle paths, options, or behavior needed for the current task.
7. Create or refresh a focused investigation file when the matching note is missing, stale, or insufficient.

For broad or source-heavy exploration, prefer a read-only subagent to create or refresh the memory note, then continue from the note.

## Refresh Rules

Create a new scope when a version or commit in the memory path changes. For topic notes, keep the same scope across project revisions.

Refresh an existing note when:

- Enabled options, feature flags, target platforms, or build variants change.
- The current task needs sources or symbols not covered by the note.
- New measurements, source, docs, tests or local use contradict the note.
- Local integration changes enough that the prior outcome no longer describes the relevant use.

Create a new sibling investigation file when the task asks a distinct question within the same memory scope.

Keep notes short, high-signal, and limited to the investigation actually performed.

## Exclusions

Memory notes must not include:

- Workspace design decisions owned by design docs.
- Work sequencing and progress managed by `implementation-planning`.
- Environment-specific facts that belong in `ENV.md`.
- Secrets, tokens, private operator data, or machine-local paths outside the workspace.
- Broad summaries of unused parts of a dependency, repository, paper, or topic.
