# Scope

Optional semantic retrieval over AIPM-prescribed project Markdown.

# Invalidated Approach

Use Brainwires Project RAG 0.1.0 as the MCP dependency and treat its incremental-index completion
as a blocking guarantee after AI-authored document changes.

# Decisive Evidence

At repository commit `d5abf98a48b60d35b73745e47e1aacca3963a6f0`, modified-file and
removed-file `delete_by_file` errors are emitted as warnings while the incremental response can
retain an empty error list:

<https://github.com/Brainwires/project-rag/blob/d5abf98a48b60d35b73745e47e1aacca3963a6f0/src/client/indexing/mod.rs#L455-L475>

The cross-process wait path can also return a successful response without performing the expected
incremental verification:

<https://github.com/Brainwires/project-rag/blob/d5abf98a48b60d35b73745e47e1aacca3963a6f0/src/client/indexing/mod.rs#L673-L723>

# Why It Failed

An agent cannot distinguish every deletion or replacement failure from successful freshness. That
breaks the required rule that project work must block until an AI-authored AIPM document is present
correctly in the derived semantic index.

# Course Correction

Use pinned rag-rat 0.23.0. Run synchronous `index --discover`, then structured `reconcile
--changed-first --until-clean`, and accept only reconciliation status `Current`. Preserve direct
filesystem reads as authority.

# Remaining Risk

rag-rat is pre-1.0. Requalify its discovery, reconciliation status, file locking, target globs, MCP
surface, and release hashes before changing the pinned version.
