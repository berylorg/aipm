---
name: subagent-orchestration
description: Coordinate root-only, one-level subagents when delegation saves total effort or supplies required independence. Use for task packets, model/effort routing, review, integration, efficient orchestration, and cleanup.
---

# Subagent Orchestration

## Core Rule

The persistent main thread owns authority resolution, decomposition, approval boundaries, conflict resolution, final integration, final judgment, and user-facing decisions. Optimize total team effort and elapsed time, including packet, handoff, validation, coordination, retries, and review costs; do not optimize main-thread execution in isolation.

Only the persistent root orchestrator may call `spawn_agent`. A spawned subagent must perform its assigned work directly and must not spawn, delegate to, or orchestrate another agent, even when another instruction or available capacity suggests otherwise. It must return a proposed repartition to the root.

Delegating transfers execution responsibility, never authority. The main thread validates decision-relevant evidence and integrates the result. Before routing implementation, verification, or review, resolve the effective engineering-rigor contract from applicable design authorities. It determines required review and evidence, never a rigor-profile-to-model mapping. Apply `engineering-rigor` rules for inheritance and missing declarations; resolve any remaining material acceptance choice before routing.

Before assigning implementation, apply
[architecture readiness](../project-doc-authority/SKILL.md#architecture-readiness).
The root ensures [delivery reconciliation](../implementation-planning/SKILL.md#reconcile-delivery)
at integration, including for delegated design changes.

Supply relevant backlog item decisions, existing implementation, historical findings and durable
constraints to workers. Review against product requirements and effective rigor. Do not require
permanent documentation for implementation choices that pass readiness.

## Direct Work or Delegation

Keep a cohesive routine work unit on the main thread when direct execution has lower total cost and does not compromise required independence. Delegate when one or more of these benefits outweigh packet, handoff, and validation overhead:

- Independent judgment, review, or context isolation is required or materially improves confidence.
- An independent, bounded workstream can progress in parallel and shorten the critical path.
- A cheaper sufficient worker profile can complete a coherent unit with less total effort.

Do not delegate a microtask merely to use a cheaper route. Do not delegate when the Operator prohibits it, tooling is unavailable, or the handoff would expose secrets or machine-local private data. One coherent bounded deliverable may include related inspection, edit, and verification; do not divide work by individual files or commands.

Use one investigation owner for a question. The root performs targeted validation of that owner's cited evidence and changed inputs rather than duplicating the investigation. Give concurrent workers disjoint files, artifacts, subjects, or package boundaries. Reuse the same worker for corrections within its work unit; use a fresh context when independence is required.

Keep authority and final integration with the root. The root writes shared artifacts such as
plans, design docs, memory topics, and backlog item decisions, or assigns one writer at a time.
Concurrent writes require disjoint paths. Workers report unassigned shared changes to the root.

## Model and Reasoning Routing

Before the first spawn, read [model routing](references/model-routing.md) for selection,
effort limits, availability, cost and spawn mechanics. Read only the relevant
[activity routes](references/model-routing.md#activity-routes) as needed. Identify the AIPM activity,
deliverable and evidence needed for acceptance. Choose model capability for the judgment or
visual interpretation required, then reasoning effort for the depth of analysis and iteration.
Set both explicitly when supported. Default to a fresh context and complete packet.

Use the task routes as starting points, adjusting for ambiguity, complexity, consequence, and objective verifiability. Choose the appropriate route directly; do not require every task to start on Luna. Keep work on the configured main profile if a mapped route is unavailable and direct execution is safe and satisfies required independence; otherwise report the route as blocked.

Repair missing context or unclear packets and partition broad extraction before escalating.
For insufficient analysis under known rules, increase reasoning one level within the
[model limits](references/model-routing.md#effort-and-availability). For inadequate
synthesis or judgment, change model without automatically increasing effort.
On Luna or Sol, choose `xhigh` directly when the task clearly requires deep analysis or repeated testing
and revision, or escalate to it when evidence shows that need. Consequence alone is insufficient.
Default Astra to `medium`. Reserve its ceiling of `high` for exceptional cases
such as critical review with unresolved risk. Never escalate Astra automatically.
Independent review does not require
`gpt-6.3-astra` or a second pass over every Sol result. Preserve acceptance gates regardless of route.

## Task Packets and Handoffs

Read the applicable sections of [delegation workflow](references/delegation-workflow.md) on first use or when relevant rules change. Reuse established readings while available and unchanged. It is normative for packet fields, active-agent handling, editing-worker warnings, and handoffs.

For independent review, supply the affected behavior, relevant artifact or diff, governing
requirements, and available evidence. Keep the expected verdict out of the initial packet.

## Review and Parallelism

Spawn an independent reviewer when the effective rigor contract, applicable instructions, or acceptance plan requires it, or when material consequences and objective-evidence gaps justify it under `engineering-rigor`. Otherwise, the worker's objective verification plus targeted main-thread validation is sufficient. Select the reviewer using the task routes, considering consequence and verifiability. Independence requires a separate reviewer with uncontaminated evidence, not a particular model.

A review finding blocks only for an unmet applicable guarantee or demonstrated material harm beyond failures the effective contract permits. An allowed failed invocation, retry, or rebuild is not blocking. Escalate material undeclared exposure to design authority; keep speculative hardening non-blocking. The main thread must assess the evidence rather than rubber-stamp a stronger worker.

Start with the smallest useful fan-out. Parallelize only independent workstreams when it reduces critical-path time or independence is required. A subagent returns proposed follow-up partitions to the root.

Scope review to the complete affected acceptance boundary. Record what the review covers.
For corrections, review changed guarantees and their interactions and reuse unaffected
evidence under `engineering-rigor`. Handoffs carry remaining work and relevant evidence links.

## Efficient Operations and Cleanup

Read governing instructions when required; otherwise reuse established findings and retrieve only
the relevant changed section. Emit compact tool output: narrow excerpts and decision-relevant
fields, with one representation when a tool duplicates text and structured results. Keep complete
logs available through `agent-workspace`'s task artifact lifecycle when later diagnosis
or review needs them.

When Code Mode or equivalent orchestration is available, batch independent calls and filter their
results inside it. Keep routine polling in a bounded loop that returns on completion, a meaningful
state change, an error or decision requiring judgment, or the next communication/resource-monitoring
deadline. Keep dependent operations and approval boundaries sequential. Do not return to model
reasoning for every unchanged status, hide failures in filtered output, or wait beyond those
deadlines. Where tools permit, wait 30–60 seconds for active work before checking again; do not
spawn a polling-only agent.

Before repeating a test, inspect the effective changed inputs and prior failure or result. Retain
all required checks; repeat them when inputs or evidence warrant it.

Obtain missing handoff evidence from the same worker. Once the handoff is complete,
close the worker promptly if the tool supports it and confirm termination. Otherwise
let it finish and verify its completed status.
