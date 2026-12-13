# Backlog

Keep the project's known work in `doc/backlog.md`. A backlog entry records intent.
It implies no completed design, planning, architectural approval or readiness.

```markdown
# Backlog

## Sequenced

### Standalone qualification

- [x] 11.8 JavaScript memory budget
- [ ] 11.9 Autosave and final save

## Unsequenced

- [ ] Remote execution
```

- Use short descriptive group headings as needed. Each row is exactly one checkbox,
  an ID where applicable and a short title. No supporting paragraphs, instructions,
  dependencies, acceptance criteria, test counts, review history or evidence links.
- Document order within Sequenced is the current delivery order. Express dependencies
  through ordering wherever possible. Preserve assigned IDs when reordering. Give
  each sequenced item a unique stable filename-safe ID. Never reuse an ID.
- Put ideas awaiting prioritization under Unsequenced. Assign an ID when needed for
  notes or references. Preserve it when promoted. Never autonomously start or promote
  unsequenced work. Readiness is assessed separately. An explicit assignment authorizes
  work on that item without authorizing the rest of the section.
- Keep a blocked item open. Preserve actionable details in its optional working note.
  Follow the assignment when selecting independent work around a blocker.
- On acceptance normally change only the checkbox. During grooming move any still-needed
  details to their owners before shortening entries. Preserve ordering, completion
  state and outstanding obligations.
