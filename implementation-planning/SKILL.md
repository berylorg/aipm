---
name: implementation-planning
description: Maintain authoritative implementation plans before any implementation work, including single-package changes. Use for architecture readiness, acceptance phases, scope changes, blockers, completion review, and compact resumable checkpoints in doc/plan.md.
---

# Implementation Planning

## Core Rule

Before implementation anywhere in a workspace, capture it in root `doc/plan.md` unless the project
declares another plan authority. Plans derive from design docs and own sequencing; code derives
from the plan. Reflect constraints from other active authorities without redefining their formats or workflows.

## Plan File State

- Missing: no implementation work has ever been planned for the workspace.
- Non-empty: active or pending work exists. Require `# Scope` and phase headings exactly of the
  form `# Phase N: <description> (pending|wip|finished)`.
- Empty: all previously planned phases are complete.

## Sliding Execution Window

Keep readiness and the latest resumable milestone, not a historical ledger:

- Detail the active `wip` phase enough to execute and verify. As its milestone changes, retain the
  current objective, implementation state, remaining work, unresolved decisions/findings, blockers,
  applicable authority, and latest verification; remove superseded diagnostic narrative.
- Keep every known future acceptance boundary `pending`; detail only near-term phases and give
  later phases a heading and concise boundary summary.
- Retain at most the immediately preceding `finished` phase as a short outcome.
- Before pruning material investigation or invalidated approaches, preserve lasting findings under
  the applicable memory or failure authority. Keep needed run inputs/outputs through
  `agent-environment-health`'s artifact lifecycle. Link instead of duplicating history, and update
  active run references before cleanup deletes their targets.

## Planning Workflow

1. Read controlling authority. Reuse unchanged readings; on continuation inspect the active plan,
   relevant tracker slice, changed requirements, and unresolved questions. Reread exact source
   when retained context is insufficient for a consequential decision.
2. Stop on a contradiction with design; otherwise apply the architecture-readiness gate below.
3. Split ready work using the phase-sizing rules. Mark the active phase `wip` and future phases
   `pending`; include tasks, relevant edge cases, verification, and a resumable milestone.
4. Record blockers in their phase before stopping.

For plan creation, scope/phase authoring, or authoring review, read applicable sections of
[Plan Authoring Template and Edge-Case Prompts](references/plan-authoring.md) on first use or when
rules change; reuse unchanged readings. Status updates, blocker recording, compaction, and clearing
need only this file.

## Architecture-Readiness Gate

Apply `project-doc-authority`'s architecture-readiness review before authoring implementation scope
or phases, and when diagnosis, review, or growth reveals a material choice. Authoritative decisions
must determine ownership, boundaries, state/lifecycle, dataflow, failure/recovery, supported limits,
and acceptance evidence wherever relevant. The plan translates these into work; it cannot choose
the architecture. Private choices may remain open only when all allowed answers preserve the same
contract, phase boundaries, and completion evidence.

For missing or contradictory choices, stop planning that slice and update the owning design
authority first. Phases, rework items, tests, and source experiments cannot substitute for that
decision. A bounded research/diagnosis phase may gather evidence only when evidence is its
acceptance boundary and it does not authorize production implementation.

Before splitting phases, resolve the effective `engineering-rigor` contract across applicable
design scopes, using its inheritance and missing-declaration rules. An unambiguous contract needs
no paperwork stop; unknown profiles, conflicting guarantees, and choices materially affecting
implementation or acceptance require resolution in owning authority. Translate the operating
envelope, defenses, failures, verification, and review into work without copying profile/modifier
or catalog declarations into the plan.

Hacks, migration adapters, and untracked workarounds require explicit operator approval before
entering plan or code. An explicit constrained allowance from another active authority takes
priority; retain its constraints, verification, and completion condition.

## Phase Sizing

Each phase delivers one observable behavior or necessary architectural capability with one primary
acceptance boundary. Supporting helpers, refactorings, code paths, test strategies, verification,
and intermediate commits may share it. Independent implementability, testability, reviewability,
or resumability alone does not justify another phase.

Separate distinct outcomes, unresolved material architectural decisions, and materially different
risks needing separate acceptance. Shared feature/package ownership does not justify combining
unrelated work. Task lists must not conceal distinct boundaries; integration phases may include
bounded supporting changes under the readiness and scope-growth rules. Respect planning-window
limits from other active authorities.

State the active milestone's production entry point or intended consumer, observable completion
condition, and blockers. Explain why any prerequisite phase is necessary. Reassess decomposition
before adding repeated component-only phases: callable helpers alone do not prove integration.

## Scope Growth

Pause and replan when new work has a distinct outcome, unresolved material architecture, or a
materially different risk requiring another acceptance boundary. Resolve missing design first,
then add a separate phase and re-establish order before continuing; do not broaden the active
boundary. Supporting helpers, tests, or commits necessary to its accepted behavior stay within it.

## Execution Rules

- Keep plan status current and apply scope-growth rules before implementing new work.
- If a step cannot technically work, stop and notify the operator rather than invent a workaround.
- If a phase cannot complete, record its blocker before stopping.
- Finish review and compaction below before beginning or expanding another phase. Follow the
  project's continuation policy; absent more specific instructions, stop after one finished phase.
- Before declaring the plan complete, satisfy continuation rules from other active authorities.

## Completion Review

Review every phase, including documentation-only, verification-only, integration, and no-change
outcomes, against its complete acceptance boundary and effective rigor contract before marking it
`finished`. Review the behavior, not each intermediate helper/commit. Use focused development checks
and required combined acceptance verification; apply `engineering-rigor` for reuse and corrections.

Use an independent reviewer when rigor, other authority, or the acceptance plan requires it, or
material consequences and objective-evidence gaps justify it. Weak verification alone does not
require independence for low-consequence work. Otherwise objective verification, worker self-review,
and targeted root validation may suffice. Preserve explicit versioned requirements.

Block only for an unmet applicable guarantee or demonstrated harm beyond permitted failures;
allowed invocation failures, retries, and rebuilds are not defects. Keep speculative hardening
non-blocking. Escalate material undeclared exposure/consequence to owning design authority; replan
only if its correction creates another hard task or boundary. For blocking findings within the
current boundary, retain `wip`, record and complete corrections, then repeat review.

On successful review, mark `finished` and immediately replace detailed tasks, edge cases, logs,
investigation, incremental test results, and diary content with the heading and a few-line outcome
containing verification or a durable evidence link. Remove any older finished outcome. Preserve
findings and live artifact references according to the sliding-window rules before further work.

When all phases are complete and no authority requires continuation, leave the plan empty unless
the project declares another archival convention. Completed history belongs in version control
or required evidence records, not an expanding plan or handoff ledger.
