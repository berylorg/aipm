---
name: system-design-docs
description: Preserve enduring architectural constraints and rationale across features or packages when code and tests cannot reliably convey the intent.
---

# System design docs

Apply [contract placement](../project-doc-authority/SKILL.md#contract-placement).
Use `doc/systems/<system>/design.md` only for consequential intent that outlives the work,
has no single package owner and cannot reliably be recovered from implementation, tests or
other authority. Keep product requirements in feature docs. Keep implementation plans in
backlog item notes. A system can exist without a document.

State what future changes must preserve, when it applies and why a plausible alternative is
excluded if that affects future decisions. For example, an intentional prohibition on a second
writer may matter even when the code has only one writer. Omit call graphs, inventories,
algorithms and history that add no lasting constraint. Use only useful headings.

Check affected features, existing implementation, package contracts and declared project rules.
Resolve effective rigor with `engineering-rigor`. Declare distinct shared guarantees here when
needed. Publish a decision once another workstream depends on it. Link consumers without
duplicating rules. Update any required catalog and apply the
[design change rule](../project-doc-authority/SKILL.md#design-changes).

Apply [authority decomposition](../project-doc-authority/SKILL.md#authority-decomposition)
before pruning or redistributing existing contracts.
Preserve routing to normative supplements and remove obsolete links when retiring a document.
