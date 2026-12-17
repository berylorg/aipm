# Backlog

Keep the project's known work in `doc/backlog.md`. A backlog item records intent.
It implies no completed design, planning, architectural approval or readiness.

```markdown
# Backlog

## Sequenced

### Standalone qualification

- [x] 11.8 JavaScript memory budget
- [ ] 11.9 Autosave and final save
  - [x] Save edits after a pause
  - [ ] Flush pending edits on exit

## Unsequenced

- [ ] Remote execution
```

- Use short descriptive group headings as needed. Each row is exactly one checkbox,
  an ID where applicable and a short title. No supporting paragraphs, instructions,
  dependencies, acceptance criteria, test counts, review history or evidence links.
- Document order within Sequenced is the current delivery order. Express dependencies
  through ordering wherever possible. Preserve assigned IDs when reordering. Give
  each sequenced backlog item a unique stable filename-safe ID. Never reuse an ID.
- A backlog item may have one level of indented steps. Each has only a
  checkbox and short title. Steps have no IDs, files or separate acceptance.
  Check each when implemented and verified. Keep the backlog item open until
  its own acceptance requirements are met.
- Put ideas awaiting prioritization under Unsequenced. Assign an ID when needed for
  notes or references. Preserve it when promoted. Never autonomously start or promote
  unsequenced work. Readiness is assessed separately. An explicit assignment authorizes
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
