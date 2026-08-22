# Reason For Investigation

Determine whether an open-source, Node-free MCP server can provide semantic retrieval over more
than two megabytes of AIPM project Markdown while synchronously converging additions, edits,
renames, and deletions across concurrent agents.

# Outcome

rag-rat 0.23.0 satisfies the integration without a fork when AIPM supplies the orchestration
contract:

- `[[target]]` supports Markdown, repo-relative include/exclude globs, `docs` target kind, and
  heading-section chunking.
- `semantic_search` combines lexical and vector retrieval; search and `read_chunk` validate stored
  chunk anchors against current source before returning context.
- One watcher per worktree and one writer per index are coordinated with file locks on native
  filesystems. The documented lock contract is unreliable on NFS and WSL2 `/mnt` mounts.
- MCP `heal_index` repairs already-indexed files but does not discover new files. The strict
  post-write barrier must therefore run foreground `index --discover` followed by `reconcile
  --changed-first --until-clean`.
- Reconciliation represents `Blocked`, `Failed`, and `Partial` as structured report statuses and
  can return them through a successful command invocation. AIPM must parse the JSON report and
  accept only `Current`, not rely on process exit status alone.
- `BAAI/bge-small-en-v1.5` is the stronger general-retrieval local model in this release. Its
  documented 512-token context corresponds to roughly 2,048 characters, so the AIPM baseline caps
  embedding input at 2,000 characters.
- Official release archives exist for Windows x64, Apple Silicon macOS, and glibc Linux x64/ARM64;
  Cargo can build the exact crate version. Neither route requires Node or npm.

The resulting implementation is `rag-rat-project-docs`. Requalify this contract before changing
the pinned rag-rat version.

# Sources

- Repository: <https://github.com/cq27-dev/rag-rat>
- Requested ref: `v0.23.0`
- Resolved commit: `81bf9d1891c2a94a52d6edb69d4a09688ca9116b`
- Accessed: 2026-08-31
- Inspected documentation: `README.md`, `docs/mcp-tools.md`, `docs/config.md`,
  `docs/config/targets.md`, `docs/config/freshness.md`, and `docs/config/embedding.md`.
- Inspected implementation: `crates/rag-rat-cli/src/cli.rs`,
  `crates/rag-rat-cli/src/commands/index_ops.rs`,
  `crates/rag-rat-core/src/index/ai/reconcile/embed_loop.rs`, and
  `crates/rag-rat-base/src/embedding_models.rs`.
- Release and checksums: <https://github.com/cq27-dev/rag-rat/releases/tag/v0.23.0>
- Source inspection used a shallow Git checkout at the resolved commit plus `rg`, `git show`, and
  focused file reads. No rag-rat executable or model was installed.
