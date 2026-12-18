---
name: aipm-selfhealing
description: "Audit AIPM documentation, implementation coverage and delivery records across the workspace. Repair documentation drift, duplication, conflicts, ownership violations and missing contracts."
---

# AIPM Self-Healing

A bare invocation audits the whole workspace, repairs established defects
and verifies the result. Determine historical coverage automatically.
Honor explicit scope limits. In audit-only mode, make no edits and report
proposed repairs. Read affected authorities outside an editing boundary
without changing them.

## Authority and scope

Apply current project instructions and applicable AIPM skills. Start with
[authority decomposition](../project-doc-authority/SKILL.md#authority-decomposition).
Use the existing
feature, system, GUI, engineering rigor, planning, rework and package rules
for their respective decisions.

Repair documentation only. Preserve concurrent and unrelated changes.
Leave implementation, tests, configuration and agent instructions alone
unless separately authorized. Preserve historical evidence and unfinished
work. Keep working inventories disposable.

## Establish coverage

Treat optional system and package docs as necessary only for otherwise unrecoverable
enduring intent. Check effective rigor even without a local declaration. Keep proposed
implementation in backlog item notes and apply the
[history protocol](../implementation-planning/references/backlog-item.md#preserve-history)
before deleting any note.

Discover design entry points directly from the filesystem and compare
them with any declared inventory. Include normative supplements, declared
authorities, GUI specifications, active rework, backlog and item notes.

For full reconciliation, read every in-scope `design.md` directly and completely.
Account for all decisions in normative supplements. Semantic retrieval
cannot establish coverage. If context is limited, process coherent groups
and carry forward a task-local inventory of coverage, decisions, owners,
consumers, evidence and unresolved findings. Revisit exact sources before
consequential edits.

## Establish chronology

Build one shared inventory of repository changes covering the histories
of the documents under review. Include additions, modifications, deletions,
renames, staged and unstaged changes and relevant untracked files.

For each decision, screen subsequent repository changes for effects on its
assumptions, ownership and dependencies, including across package boundaries.
Inspect relevant diffs and reuse evidence across findings. Follow removed
code and tests to their replacements before classifying a capability as missing.

Start with document history. Use blame, historical diffs, rename tracking
and Git ancestry to date individual decisions when later edits obscure
their origin. Account for formatting, relocation and unrelated changes.
Recency alone cannot establish authority. Record material gaps in history.

## Audit decisions

Compare requirements by meaning across documents and within each document.
Identify each decision's owner, consumers, conditions, exceptions and
guarantees. Look for:

- Equivalent rules expressed in different vocabulary or perspectives.
- Decisions made outside a document's authority, including between peers.
- Explicit conflicts and requirements that cannot hold simultaneously.
- Superseded identities, terminology, mechanisms and implicit dependencies
  that survived architectural replacement.
- Established decisions missing from their proper authority.
- Misplaced private mechanics, progress, transition rules, verification
  procedures, historical evidence and process instructions.
- Missing entry points, orphaned supplements, broken routing, unsuitable
  decomposition, structural violations and inconsistent rigor declarations.

Distinguish competing definitions from useful local context, consumer
obligations and independently meaningful guarantees at different layers.

## Reconcile architecture and implementation

Trace affected contracts in both directions between design, active execution
paths, public interfaces, behavioral test assertions and delivery records.
Check whether code and tests still participate in the current workflow.
Identify fixtures, prototypes, experiments and retired paths.

Separate the intended architecture, current implementation and temporary
cutover constraints. During a rework, trace transferred responsibilities
through every consumer. Check the replacement against approved contracts
even where neither implementation covers them yet.

Distinguish stale documentation from implementation defects, obsolete tests,
planned capabilities and temporary gaps. Preserve approved future behavior.
Never weaken a requirement solely to match code or restore obsolete
architecture solely to satisfy stale text.

## Audit delivery in both directions

Apply [delivery reconciliation](../implementation-planning/SKILL.md#reconcile-delivery)
across the audit scope, including unchanged authorities and historical changes.

- From design, trace current and changed obligations to implementation,
  verification evidence and remaining work. Find design changes missing from
  delivery records, including changes affecting only backlog item details.
- From implementation, check active behavior and boundaries for missing
  governing design or rigor under
  [architecture readiness](../project-doc-authority/SKILL.md#architecture-readiness).
  Report unsupported choices without promoting observed behavior to policy.
- From the backlog and notes, check open work for stale, duplicated, conflicting
  or superseded obligations and misplaced detail. Allow ideas awaiting design.
  Recheck completed work against current requirements and evidence, including
  gaps that appeared after acceptance. A checked row alone proves no coverage.

Repeat these checks after repairing authority. Reuse matching coverage and
repair only remaining discrepancies within scope.

## Repair

When repairs are in scope, resolve established documentation defects
using governing authority. Correct the owner first, then reconcile consumers.
Before moving or removing a rule, account for each distinct condition,
exception, failure case and guarantee. Preserve its strength and
discoverability. Replace competing definitions with precise references
and the local obligations readers need.

Remove demonstrably obsolete normative material from active design.
Keep durable decisions in design and temporary concerns in their authorized
planning or rework records. Check incoming references before removing or
renaming sections. Avoid cosmetic rewrites and new documentation categories.

For unresolved material choices, group questions for the Operator. Explain
the evidence, practical consequences and recommendation in product terms.
Continue independent repairs where permitted. Apply answers throughout
the affected authority chain.

## Verify and report

Review the resulting contracts afresh, including unchanged consumers.
Check ownership, consistency, preservation of guarantees and agreement
with approved architecture, implemented behavior and outstanding plans.
Inspect the diff for semantic loss, scope expansion and unrelated edits.

Repeat affected reconciliation until only unresolved decisions remain
or no further substantive repairs are needed. An immediate second run
against unchanged sources should produce no substantive edits.

Check structure, rigor declarations, routing, links, anchors and formatting.
Run applicable project validation and reconcile required documentation
indexes after the final edits.

Report coverage and limitations, findings by category, significant repairs,
unresolved decisions, remaining implementation discrepancies and verification
results. Distinguish source inspection from tests actually executed.
