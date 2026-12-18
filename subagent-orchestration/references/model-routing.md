# Model and Reasoning Routing

Apply the [delegation gate](../SKILL.md#direct-work-or-delegation) first.
These are AIPM starting points to evaluate against accepted results. Choose one
route for a coherent assignment. A list of activities does not imply separate spawns.

## Choose a route

1. Identify the activity, deliverable and required evidence. Consider what a
   reviewer can verify directly and where the worker must exercise judgment.
2. Select a model for the most demanding judgment or interaction in the assignment.
   The short names below always refer to these exact models.
   - GPT-6 Luna (`gpt-6-luna`) for explicit rules and objectively checkable results.
   - GPT-6.1 Terra (`gpt-6.1-terra`) for visual interpretation, desktop interaction
     and focused fixes that can be checked directly.
   - GPT-6.2 Sol (`gpt-6.2-sol`) for substantive engineering under settled requirements.
   - GPT-6.3 Astra (`gpt-6.3-astra`) for architectural judgment, ambiguity and synthesis.
3. Choose effort within the [model limits](#effort-and-availability).
   On Luna and Sol, use `low` for straightforward execution, `medium` for ordinary
   planning or implementation, `high` for substantial analysis and `xhigh`
   for deep reasoning or repeated experiments and revision. File count
   alone does not establish depth. Apply the [escalation rules](../SKILL.md#model-and-reasoning-routing).

Recommend Astra `medium` for the persistent root before starting a session.
A skill cannot change a running main profile. The default implementation worker
under settled requirements is Sol `medium`.

## Activity routes

### Exploration and historical evidence

Use Luna `low` to locate references or extract log fields. Use Luna `high` to
trace known dependencies or reconstruct earlier attempts from code, logs and
Git history. Use Luna `xhigh` for exhaustive checks with interacting explicit
criteria. Choose Sol `medium` to explain behavior across modules and Astra
`medium` to reconcile conflicting evidence about architecture.

### Design, authority and engineering rigor

Use Luna `high` to inventory decisions, declarations and missing references.
Use Sol `medium` to draft settled requirements and Sol `high` to analyze
overlapping ownership, inherited guarantees and bounded design changes.
Use Astra `medium` for responsibility boundaries, tradeoffs and conflicting
contracts across systems. The root resolves authority and refers unresolved material
choices to the Operator.

### Planning and delivery reconciliation

Use Luna `low` to check semantic IDs, formatting and note paths. Use Luna
`high` to find duplicate entries and stale links, or `xhigh` to trace complex
sets of explicit obligations through delivery records. Use Sol `medium` to
plan work and dependencies, Sol `high` to compare current requirements with
implementation, verification and prior acceptance, and Astra `medium`
for conflicting plans or architectural dependencies. Preserve scope
and authorization under [delivery reconciliation](../../implementation-planning/SKILL.md#reconcile-delivery).

### Implementation and refactoring

Use Luna `low` for mechanical edits, `high` for straightforward changes
following established patterns and `xhigh` for intricate deterministic
transformations with objective checks. Use Sol `medium` for ordinary features,
fixes and multi-file refactoring, `high` for complex algorithms or interacting
state machines and `xhigh` for difficult implementation requiring repeated
testing and revision. Choose Astra `medium` for cross-system judgment
within approved design. Escalate unresolved requirements to the root.

### Architectural rework

Use Luna `high` to inventory obsolete components and consumers, or `xhigh`
to check detailed migration coverage against explicit replacement rules.
Use Sol `medium` for bounded replacements, `high` for difficult migrations
and `xhigh` for iterative cutover work. Use Astra `medium` to assess target
architecture, responsibility transfers and competing cutover strategies.

### GUI work and demos

Use Luna `high` to check widget inventories and explicit style references.
Use Terra `medium` to compare screenshots, exercise desktop workflows, verify
visible states and make focused, visually checkable fixes when the required
tools are available. Use Sol `medium` for widgets and demo harnesses, `high`
or `xhigh` for difficult layout, virtualization and focus behavior, and Astra
`medium` for cross-feature interaction design. Only the Operator
can grant required [demo acceptance](../../demo/SKILL.md).

### Test strategy and verification

Use Luna `low` to classify results, `high` for conventional tests with established
fixtures and `xhigh` for systematic cases derived from intricate explicit rules.
Use Sol `medium` for integration tests, `high` for test strategy and edge cases,
and `xhigh` for difficult failures requiring iterative reproduction. Choose
Astra `medium` to assess whether evidence establishes cross-system guarantees.

### Debugging

Use Luna `high` to correlate logs and `xhigh` for constrained investigations
with explicit expected outcomes. Choose Sol `high` for a narrowed reproducible
defect and `xhigh` for repeated experiments to isolate its cause. Use Astra
`medium` for ambiguous ownership, competing explanations or interacting
failures across subsystems.

### Independent review

Use Luna `high` for directly checkable requirements and `xhigh` for systematic
coverage audits. Use Sol `medium` for ordinary correctness, `high` for subtle
interactions or failure handling and `xhigh` for extensive correctness analysis.
Use Astra `medium` for architectural, concurrency, persistence or
recovery guarantees that objective checks cannot adequately establish.

Select a reviewer capable of assessing the complete assigned acceptance boundary.
A checklist alone cannot satisfy a broader review obligation. Follow the
[review rules](../SKILL.md#review-and-parallelism) regardless of model.

### AIPM self-healing

When explicitly invoked, use Luna `high` for inventories and `xhigh` for
systematic coverage and chronology checks. Use Sol `medium` to repair
established documentation defects within scope and `high` for semantic
duplication, stale contracts and implementation discrepancies. Use Astra
`medium` for ownership analysis and historical contradictions. Respect
audit-only requests throughout.

### Integration and final decisions

The root retains integration, conflict resolution and final judgment on the
configured main profile. For supporting analysis, use Astra `medium` to
combine findings and reconcile disagreements. The root validates the evidence
and required acceptance.

## Effort and availability

Check the live spawn tool for the exact model and effort before routing.
API support does not establish local availability. A listed route can still
fail at execution. Never invent IDs or silently substitute another model.
Apply the [direct-work or blocked-route policy](../SKILL.md#model-and-reasoning-routing).

- Default Astra to `medium` for all activities. Its absolute ceiling is `high`.
  Reserve Astra `high` for exceptional cases where a specific critical risk
  remains unresolved and deeper judgment could change the decision. For example,
  a reviewer may need to determine whether concurrent recovery can lose
  acknowledged writes despite passing tests. Complexity, a rigor profile or
  a requirement for independent review alone never triggers this exception.
- Only Luna and Sol may use `xhigh`. Do not use `max` on any model.
- Do not use `ultra`. The root controls parallelism and delegation.
- Keep `persistent` outside worker routing. Treat it as a separate main-session
  mode subject to the same supervision and acceptance requirements.

## Cost controls

Evaluate total cost per accepted outcome, including supervision, retries,
corrections, verification, review and elapsed time. Use existing evidence and
normal work. Avoid duplicating every assignment or creating a benchmark project.
When comparing models, hold effort constant where both routes permit it,
then tune effort separately. Account for tokens, caching, context length and processing tier.

For routing updates, consult the [Codex model guide](https://learn.chatgpt.com/docs/models)
and [OpenAI model selection guide](https://developers.openai.com/api/docs/guides/model-selection).
Use [Codex usage rates](https://learn.chatgpt.com/docs/pricing) or
[API pricing](https://developers.openai.com/api/docs/pricing) as applicable.

## Spawn Mechanics

Default to a complete packet with `fork_turns="none"`. Use bounded history only when needed
and supported. If only full inheritance is available, use `"all"` only when essential and
omit model and reasoning overrides. Follow the parent skill's root-only routing rules and
the live tool's restrictions.
