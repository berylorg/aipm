# AIPM

AIPM is a set of Codex skills for keeping AI-assisted project work aligned with durable intent,
authority, architecture, boundaries, plans, and safe workflow execution.

It is for projects where local code edits are not enough. The goal is to make the important intent explicit in files, so an agent can reason from the project instead of from conversation history.

## Problems AIPM Solves

AI agents are good at small local changes. They are much weaker at preserving whole-project consistency unless the project gives them explicit authority to follow.

AIPM helps keep the codebase, documentation, and architecture aligned:

- Product features, system architecture, workspace-project boundaries, and code should not contradict each other.
- Each workspace project, such as a library, service, app, or plugin, should have a well-defined public boundary and should not leak responsibilities into its neighbors.
- System architecture should serve product features, and package-level decisions should serve the system architecture.
- Architectural intent should be explicit enough to review automatically in merge requests or CI/CD gates.
- Refactoring should be less painful because the higher-level intent survives outside the current code shape.
- Large architectural rework should not be forced through incremental compatibility changes just because that is the default AI tendency.
- Expensive investigations, failed approaches, and work in progress should be preserved so later sessions do not repeat the same cost.

## How AIPM Works

![AIPM workflow](aipm-workflow.svg)

AIPM treats documentation as an authority chain.

`feature-design-docs` establishes feature specs for user-visible product behavior. Feature docs describe workflows, visible states, errors, and acceptance rules. They do not descend into technical architecture.

`system-design-docs` establishes system specs for cross-feature and cross-package architecture. System docs explain how workspace projects fit together in service of the feature docs, without owning the private implementation of each package.

`workspace-package-policy` establishes package-level specs for each workspace project. These docs define the package's public contract, non-negotiable decisions, responsibilities, and boundaries.

`project-doc-authority` keeps those layers ordered. It tells the agent where a decision belongs and forces contradictions to be resolved in the right authority layer before implementation depends on them.

`engineering-rigor` establishes proportionate engineering requirements in authoritative
`design.md` files. Its profile, modifiers, and any scope-specific guarantees define the effective
contract for defensive behavior, failure handling, verification, and review. Implementation plans
translate that contract into concrete work without becoming a second rigor authority.
Review covers the complete affected acceptance boundary. Prior evidence may be reused when its
relevant inputs and assumptions remain valid; corrections receive focused review without skipping
required combined acceptance checks.

The remaining skills protect the workflow around that authority chain:

- `implementation-planning` keeps active work in `doc/plan.md` as a compact execution window with
  one meaningful behavioral or architectural acceptance boundary per phase, including bounded
  supporting work. It tracks the intended consumer and observable completion condition, derives
  work and evidence from design authority, and reviews every phase under the effective contract.
- `backlog` keeps the full delivery sequence in `doc/backlog.md` and selects ready work for the
  active implementation plan.
- `demo` plans focused demonstrations and records explicit operator acceptance.
- `architectural-rework` owns the replacement boundary, obsolete-material archive, and cutover
  rules in `REWORK.md`. It puts delivery work in the backlog.
- `exploration-memory` caches third-party source, documentation, paper, and research investigations under `doc/memory/`.
- `failure-logging` records durable root failures under `doc/failures/` without accumulating attempt diaries.
- `subagent-orchestration` chooses direct work or bounded delegation by total team effort, while
  keeping authority, lifecycle cleanup, final judgment, and integration with the main agent.
  It defaults settled implementation work to GPT-6.2 Sol at medium effort when delegation is useful,
  batches independent tool calls, and routes review from consequence and verifiability.
- `multi-agent-vcs` protects disjoint ownership and exact-path Git commits when multiple agents
  share one working tree, excluding unrelated staged and unstaged work.
- `agent-environment-health` protects workflows by bounding and safely reclaiming agent-owned
  temporary data, processes, listeners, locks, and session changes. Temporary execution artifacts
  default to `.aipm/tasks/<name>/`, with run inputs and results retained until their last consumer
  finishes, then cleaned up or preserved in a durable location. It applies equally to
  non-software work such as research, media, documents, data, and design tasks.

An optional retrieval layer is also available:

- `rag-rat-project-docs` configures a pinned, Node-free rag-rat MCP integration over project
  Markdown. It uses semantic search to narrow discovery and reconciles coherent batches of
  Markdown changes before semantic use or documentation handoff. A failed reconciliation blocks
  dependent semantic retrieval; direct reads and unrelated work may continue in explicit degraded
  mode, with stale-index disclosure at handoff. The filesystem remains authoritative.

AIPM also includes focused authority and ecosystem skills:

- `gui` defines project GUI integration docs, feature mounts, reusable widget contracts, baseline
  terminology, and bundled widget specifications without taking product behavior away from feature
  docs.
- `cargo-projects` adds strict Cargo workspace dependency, API documentation, integration-test, and
  dependency-investigation rules on top of the generic workspace package policy.
- `rust-first-automation` selects Rust for complex, stateful, resumable, or multi-process project
  automation when the project already uses or explicitly permits Rust, while retaining shell for
  transparent one-shot commands and thin launchers.
- `world-building` defines a dependency-first canon authority for physically grounded speculative
  fiction, including foundations, capabilities, integrated designs, and time-indexed history. It
  separates acceptance of an idea from canon admission and uses explicit manifests for structured
  dataset authority, payload membership, and provenance.

## Real Workflows

### New Feature Without Architectural Rework

1. Design the feature with the AI.
2. Ask the AI to update the architecture. This usually means system design docs and affected package docs.
3. Declare the applicable engineering-rigor contract in the affected authoritative design docs.
4. Review the docs.
5. For longer work, sequence it in `doc/backlog.md`. Plan the current phase in `doc/plan.md`.
6. Ask the AI to start implementation.

Each phase still receives completion review. Independent or adversarial review is required only
when the effective rigor contract, another authority, or the phase acceptance plan requires it,
or when material consequences and gaps in objective evidence justify it. Weak verification alone
does not require independent review of low-consequence work, and failures explicitly permitted
by the contract do not block completion.

By default, AIPM-style work stops after each planned phase for review, thread compaction, or both. Automated compaction between phases needs agent support; [Beryl](https://github.com/berylorg/beryl/) supports this model, though it is not 1.0 yet.

### Architectural Rework

1. Define what is being replaced.
2. Ask the AI to plan the rework.
3. Review the cutover record in `doc/rework/<name>/REWORK.md` and the target design.
4. Select ready work from `doc/backlog.md` and plan the current phase in `doc/plan.md`.
5. Ask the AI to start implementation.

The rework skill pushes the agent away from quietly adapting old code. Obsolete docs and source are archived, target-state docs stay authoritative, and incomplete cutover gaps remain visible.

### Onboarding An Existing Project

1. Install the skills into `<project_repo>/.agents/skills/`.
2. Ask the AI to reverse-engineer the codebase into feature, system, and workspace-project docs.
3. Review and clean up the generated docs.

The generated structure is usually close, but `Non-goals` often need human cleanup because they encode product and architecture judgment.

## Use AIPM as a pinned Codex plugin

AIPM exposes its existing skill directories through one Codex plugin. To pin it for a
project, add this entry to that project's `.agents/plugins/marketplace.json`. Merge it
into `plugins` if the project already has a marketplace.

```json
{
  "name": "project-tools",
  "plugins": [
    {
      "name": "aipm",
      "source": {
        "source": "url",
        "url": "https://github.com/berylorg/aipm.git",
        "sha": "<full-AIPM-commit-SHA>"
      },
      "policy": {
        "installation": "AVAILABLE",
        "authentication": "ON_INSTALL"
      },
      "category": "Productivity"
    }
  ]
}
```

Choose a published commit that contains the plugin manifest. From the consuming project
root, register its marketplace with `codex plugin marketplace add .` if it is not already
registered. Then run `codex plugin add aipm@project-tools`, using the actual marketplace
name, and start a new session. To adopt a different revision, change `sha` and refresh
the plugin from the updated marketplace.

To disable individual skills, add entries like these to the consuming project's trusted
`.codex/config.toml` and restart Codex. Each rule matches every skill with that exact name.

```toml
[[skills.config]]
name = "rust-first-automation"
enabled = false

[[skills.config]]
name = "world-building"
enabled = false
```

## License

Apache License 2.0. See [`LICENSE`](LICENSE).
