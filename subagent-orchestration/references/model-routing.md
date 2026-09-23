# Model and Reasoning Routing

Use this reference for task-based starting routes, supported reasoning values, and spawn mechanics. The parent skill owns delegation, escalation, authorization, ownership, review, and effort-control policy.

## Orchestrator

Recommended pre-session configuration: `gpt-6-astra` with `medium` reasoning for the persistent main orchestrator. A loaded skill cannot change an already-started main profile.

## Task Routes

These are local starting defaults to evaluate, not official prescriptions for each engineering activity. Identify the deliverable and its difficulty before selecting a route.

- Find facts in code, extract references, or summarize logs: `gpt-6-luna` / `low`; use `medium` when evidence spans several files.
- Make a mechanical change with explicit rules: `gpt-6-luna` / `low`.
- Write test code against a clear contract: `gpt-6-sol` / `medium`; use `gpt-6-luna` / `medium` for straightforward cases with established fixtures and patterns.
- Decide what needs testing: `gpt-6-sol` / `medium`; use `gpt-6-astra` / `high` when correctness depends on subtle invariants or interactions.
- Implement a bounded feature or fix: `gpt-6-sol` / `medium`; use `high` when implementation requires substantial reasoning.
- Plan a task with clear requirements: `gpt-6-sol` / `medium`; use `gpt-6-astra` / `high` when planning requires resolving ambiguity, architectural tradeoffs, or conflicting requirements.
- Debug a hard problem: `gpt-6-sol` / `high` when reproduction and evidence narrow the problem; use `gpt-6-astra` / `high` when the cause remains ambiguous across subsystem boundaries.
- Review code against explicit requirements: `gpt-6-sol` / `high`; use `gpt-6-astra` / `high` for architectural correctness, concurrency, or consequential behavior that tests cannot adequately establish.
- Integrate work and resolve conflicting findings: `gpt-6-astra` / `medium`; use `high` when reconciliation is difficult. Authority and final integration remain with the root as required by the parent skill.

## Effort and Availability

All three models support `low`, `medium`, `high`, `xhigh`, and `max`. Sol and Luna also support `none`, but the task routes above retain reasoning for engineering work. Do not use `ultra`. Select model and effort independently; changing one does not require changing the other.

Use `xhigh` only where deeper reasoning has demonstrated value. The Quality-First exception is `gpt-6-astra` / `max` and requires explicit current-task Operator authorization; do not use `max` outside that exception.

Check the live spawn tool's supported models and efforts before routing. API availability does not establish availability in the running orchestration environment. Do not invent `gpt-6-terra` or silently substitute an older model. If a route is unavailable, follow the parent skill's direct-work or blocked-route policy.

When evaluating a model change, preserve the current effective effort for the first comparison, then tune effort separately. Compare accepted results, retries, root correction work, elapsed time, and cost across representative tasks.

Official basis, checked 2026-09-23: [model selection](https://developers.openai.com/api/docs/guides/model-selection), [reasoning effort](https://developers.openai.com/api/docs/guides/reasoning), and [GPT-6 migration guidance](https://developers.openai.com/api/docs/guides/latest-model). Supported values: [Sol](https://developers.openai.com/api/docs/models/gpt-6-sol), [Luna](https://developers.openai.com/api/docs/models/gpt-6-luna), and the GPT-6 guidance for Astra.

## Spawn Mechanics

Set `model` and `reasoning_effort` explicitly for every routed subagent. Only the root may spawn. Use `fork_turns="none"` by default so the task packet supplies complete context. Use a bounded positive string such as `"3"` only when recent conversational context is genuinely required; do not combine a full-history fork with a model or reasoning override.
