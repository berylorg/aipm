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

`system-design-docs` preserves enduring shared constraints and rationale that implementation cannot convey.

`workspace-package-policy` applies the same test to local boundary contracts. Both document types are optional. Code and tests describe the implemented architecture.

`project-doc-authority` keeps those layers ordered. It tells the agent where a decision belongs and forces contradictions to be resolved in the right authority layer before implementation depends on them.

`engineering-rigor` establishes proportionate engineering requirements in authoritative
`design.md` files. Its profile, modifiers, and any scope-specific guarantees define the effective
contract for defensive behavior, failure handling, verification, and review. Implementation plans
translate that contract into concrete work without becoming a second rigor authority.
Review covers the complete affected acceptance boundary. Prior evidence may be reused when its
relevant inputs and assumptions remain valid; corrections receive focused review without skipping
required combined acceptance checks.

The remaining skills protect the workflow around that authority chain:

- `implementation-planning` owns the backlog in `doc/backlog.md`.
  After substantive design changes, even during documentation-only work,
  check affected requirements against current behavior, evidence and open
  and completed items. Track remaining work without changing past acceptance.
  Give each item a stable semantic ID such as `edit-autosave` in either section.
  Each backlog item is accepted as a unit. Optional unnumbered steps
  under it show progress.
  Sequenced work follows document order. Unsequenced ideas await prioritization.
  Use `doc/backlog/<id>.md` only for working context worth saving, then remove
  it after acceptance in a separate commit. Verify the final note is committed first. Never squash automatically.
- Invoke `$aipm-selfhealing` explicitly to audit the workspace for gaps between
  design, implementation, verification and delivery records. By default it
  repairs established documentation defects. Request an audit only for a
  read-only report, or specify a narrower scope.
- `demo` plans focused demonstrations and records explicit operator acceptance.
- `architectural-rework` governs replacement and cutover in `doc/rework/<name>.md`.
  It hands work management to `implementation-planning`.
- `exploration-memory` preserves reusable findings from costly project investigations and external research under `doc/memory/`.
- `failure-logging` searches historical attempts and records consequential corrections in backlog item notes.
- `subagent-orchestration` chooses direct work or bounded delegation by total team effort, while
  keeping authority, lifecycle cleanup, final judgment, and integration with the main agent.
  It defaults settled implementation work to GPT-6.2 Sol at medium effort when delegation is useful,
  batches independent tool calls, and routes review from consequence and verifiability.
- `multi-agent-vcs` protects disjoint ownership and exact-path Git commits when multiple agents
  share one working tree, excluding unrelated staged and unstaged work.
- `agent-workspace` protects workflows by bounding and safely reclaiming agent-owned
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
2. Inspect code and relevant history. Plan the architecture in backlog item notes when useful.
3. Resolve rigor and record only durable constraints that future work cannot recover.
4. Review the docs.
5. Update existing backlog items or add uncovered work with a stable ID and short title.
   Sequence it when delivery order is known.
6. Implement and verify the outcome under its effective rigor contract. Obtain any
   required review and demonstration acceptance before checking the item.

### Architectural Rework

1. Define the replacement boundary and review the target design.
2. Choose removal first, independent construction or direct changes in place.
3. Record temporary constraints in `doc/rework/<name>.md`. Use the ordinary delivery workflow.
4. Verify cutover and remove the record. Version control preserves superseded material.

### Onboarding An Existing Project

1. Install the skills into `<project_repo>/.agents/skills/`.
2. Ask the AI to identify product requirements, inspect code and surface gaps in enduring intent.
3. Review and clean up the generated docs.

Confirm deliberate exclusions with the Operator before treating an absence as a requirement.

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

## License

Apache License 2.0. See [`LICENSE`](LICENSE).
