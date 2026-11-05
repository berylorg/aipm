# Model and Reasoning Routing

Use this reference for task-based starting routes, supported reasoning values, and spawn mechanics. The parent skill owns delegation, escalation, authorization, ownership, review, and effort-control policy.

## Orchestrator

Recommended pre-session configuration: `gpt-6-astra` with `medium` reasoning for the persistent main orchestrator. A loaded skill cannot change an already-started main profile.

## Task Routes

These are local starting defaults to evaluate, not official prescriptions for each engineering activity. Identify the deliverable and its difficulty before selecting a route.

Default implementation worker under settled requirements: `gpt-6.1-sol` / `medium`.

- Find facts in code, extract references, or summarize logs: `gpt-6-luna` / `low`; use `medium` when evidence spans several files.
- Make a mechanical change with explicit rules: `gpt-6-luna` / `low`.
- Write test code against a clear contract: `gpt-6.1-sol` / `medium`; use `gpt-6-luna` / `medium` for straightforward cases with established fixtures and patterns.
- Design a focused test strategy: `gpt-6.1-sol` / `high`; use `gpt-6-astra` / `high` when unresolved cross-system invariants require architectural judgment.
- Implement a bounded feature, fix or multi-file refactoring under settled requirements: `gpt-6.1-sol` / `medium`; use `high` when implementation requires substantial reasoning.
- Investigate code across several interacting modules: `gpt-6.1-sol` / `medium`; use Luna for straightforward extraction and Astra when the question requires resolving ambiguous architecture.
- Plan a task with clear requirements: `gpt-6.1-sol` / `medium`; use `gpt-6-astra` / `high` when planning requires resolving ambiguity, architectural tradeoffs, or conflicting requirements.
- Debug a hard problem: `gpt-6.1-sol` / `high` when reproduction and evidence narrow the problem; use `gpt-6-astra` / `high` when the cause remains ambiguous across subsystem boundaries.
- Review code against explicit requirements: `gpt-6.1-sol` / `high`; use `gpt-6-astra` / `high` for architectural correctness or consequential concurrency/persistence questions that tests cannot adequately establish.
- Integrate work and resolve conflicting findings: `gpt-6-astra` / `medium`; use `high` when reconciliation is difficult. Authority and final integration remain with the root as required by the parent skill.

## Effort and Availability

GPT-6.1 Sol supports `low`, `medium`, `high`, `xhigh`, and `max`; it does not support `none` or
`minimal` in the official API guidance. Do not inherit GPT-6 Sol's `none` support for the newer
model. The routes above use `low`, `medium` and `high`; verify the live tool supports the exact
model/effort pair. Do not use `ultra`, even if exposed by the tool. Select model and effort
independently; changing one does not require changing the other.

The Quality-First exception is `gpt-6-astra` / `max`; do not use `max` outside that exception.
Apply the parent skill's escalation, `xhigh`, and current-task authorization rules.

Check the live spawn tool's supported models and efforts before routing. API availability does not establish availability in the running orchestration environment, and tool visibility alone does not prove successful execution. Do not invent model IDs or silently substitute an older Sol model. If a route is unavailable, follow the parent skill's direct-work or blocked-route policy.

When evaluating a model change, preserve the current effective effort for the first comparison, then tune effort separately. Compare accepted results, retries, root correction work, elapsed time, and cost across representative tasks.

Official basis, checked 2026-11-05: [model selection](https://developers.openai.com/api/docs/guides/model-selection)
positions GPT-6.1 Sol for complex work where cost matters, Astra for demanding ambiguous work,
and Luna for scoped tasks and triage; [GPT-6.1 Sol](https://developers.openai.com/api/docs/models/gpt-6.1-sol)
documents its supported reasoning settings. The task routes here are local recommendations to
evaluate against accepted results, not a claim of measured project performance.

## Cost Controls

Standard API input/output token prices on the [Sol](https://developers.openai.com/api/docs/models/gpt-6.1-sol)
and [Astra](https://developers.openai.com/api/docs/models/gpt-6-astra) model pages are five times
lower for GPT-6.1 Sol than Astra as checked above, but token counts, cache use,
processing tier and context length affect actual cost; this is not a promised task-cost reduction.

Use existing verification and normal usage evidence to assess total cost per accepted outcome,
including supervision, retries, corrections, and review. Do not duplicate every task on both models
or create a benchmark project merely to choose a route. Follow the parent skill's focused-packet,
evidence-validation, and escalation rules.

## Spawn Mechanics

Use `fork_turns="none"` by default so the task packet supplies complete context. If recent
conversation is required, use a bounded fork only when the live tool supports it. When only
`"none"` and `"all"` are supported, prefer a complete packet with `"none"`; use `"all"` only when
the task requires inherited history, without model or reasoning overrides. Apply the parent
skill's root-only spawn and explicit-routing rules; tool restrictions take precedence.
