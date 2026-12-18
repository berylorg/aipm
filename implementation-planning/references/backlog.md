# Backlog

Use `doc/backlog.md` as the compact index of known work. Keep detail in
[backlog item notes](backlog-item.md) and [reconcile both](../SKILL.md#reconcile-delivery).
A backlog item records intent.
It implies no completed design, planning, architectural approval or readiness.

```markdown
# Backlog

## Sequenced

### Standalone qualification

- [x] `javascript-memory` JavaScript memory budget
- [ ] `edit-autosave` Autosave and final save
  - [x] Save edits after a pause
  - [ ] Flush pending edits on exit

## Unsequenced

- [ ] `proxy-remote` Remote execution
```

- Use short descriptive group headings as needed. Each backlog item has one checkbox,
  an ID and a short title. No supporting paragraphs, instructions,
  dependencies, acceptance criteria, test counts, review history or evidence links.
- Format each backlog item ID as inline code immediately after the
  checkbox in both sections. Wrap only the ID in backticks.
- Give each backlog item a stable semantic ID. Use
  lowercase ASCII words separated by single hyphens. Prefer two to four words
  naming the domain and capability, with a shared domain prefix for related work.
  Omit numbers, order, priority and status. Keep IDs unique across project history.
  Preserve them through title changes, reordering and promotion. When splitting
  work, assign each new backlog item its own semantic ID.
- Document order within Sequenced is the current delivery order. Express dependencies
  through ordering wherever possible.
- Only a backlog item may have a working note. Indent steps one level. Each step has only a
  checkbox and short title. Steps have no IDs, files or separate acceptance.
  Check each when implemented and verified. Keep the backlog item open until
  its own acceptance requirements are met.
- Put ideas and outstanding obligations awaiting prioritization under Unsequenced.
  Never autonomously start or promote unsequenced work. Readiness is assessed
  separately. An explicit assignment authorizes
  work on that item without authorizing the rest of the section.
- Keep blocked items unchecked. Move dependent work behind its prerequisites and
  externally blocked work behind actionable items. Preserve priority among
  independent actionable items. Reassess placement when a blocker clears.
  Apply the same ordering within a backlog item. If no remaining work there
  can proceed, move the backlog item with its steps. Record the blocker
  and what would clear it in the backlog item's working note.
- Keep backlog items sharing a walkthrough together, with the next actionable
  member first. Move members waiting only for that walkthrough behind those
  with work remaining. Once the group is ready, the walkthrough itself is
  the next action. If the whole group is blocked, move it together.
- On acceptance normally change only the checkbox. During grooming move any still-needed
  details to their owners before shortening entries. Preserve ordering, completion
  state and outstanding obligations.
