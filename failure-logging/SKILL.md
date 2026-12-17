---
name: failure-logging
description: Retrieve relevant prior attempts from Git and preserve consequential failures and corrections in backlog item history.
---

# Failure logging

## Before choosing an approach

Use targeted history searches for architectural replacements, alternatives to established
choices, unexpected limitations, recurring failures and consequential dependency behavior.
Search by subsystem, API, diagnostic and synonyms. Include former failure paths for migrated projects.

```sh
git log -i -G 'Fjall|atomic write batch' -- doc/backlog/ doc/checkpoints/ doc/failures/
git log --follow -p -- "doc/backlog/<id>.md"
git show "<deletion-commit>^:doc/backlog/<id>.md"
```

Read the relevant revision, including earlier edits if necessary. Check findings against
current code, versions, tests and requirements. Missing matches prove nothing. History is evidence.

## When an approach fails

Stop relying on the invalid assumption. Surface blockers through `implementation-planning`.
For a consequential correction, create or update the affected backlog item note. For work
without a backlog item, use the planning workflow to assign one when history is worth retaining.
Record searchable identifiers, the rejected approach, decisive evidence, cause or uncertainty,
correction and remaining risk. Compact repeated symptoms. Skip routine errors and raw logs.
Keep sensitive data out of history.

Prefer preventing recurrence through types or boundaries, then detecting it with tests.
Promote an enduring constraint to its owner when implementation cannot convey the intent.
Use exploration memory only for independently expensive investigations. Preserve historical
reasoning through the commit and deletion protocol for backlog item notes. Create no standing failure log.
