---
name: failure-logging
description: Retrieve relevant prior attempts from Git and preserve consequential failures and corrections in checkpoint history.
---

# Failure logging

## Before choosing an approach

Use targeted history searches for architectural replacements, alternatives to established
choices, unexpected limitations, recurring failures and consequential dependency behavior.
Search by subsystem, API, diagnostic and synonyms. Include former failure paths for migrated projects.

```sh
git log -i -G 'Fjall|atomic write batch' -- doc/checkpoints/ doc/failures/
git log -p -- "doc/checkpoints/<id>.md"
git show "<deletion-commit>^:doc/checkpoints/<id>.md"
```

Read the relevant revision, including earlier edits if necessary. Check findings against
current code, versions, tests and requirements. Missing matches prove nothing. History is evidence.

## When an approach fails

Stop relying on the invalid assumption. Surface blockers through `implementation-planning`.
For a consequential correction, create or update the affected checkpoint note. For work
without a checkpoint, use the planning workflow to assign one when history is worth retaining.
Record searchable identifiers, the rejected approach, decisive evidence, cause or uncertainty,
correction and remaining risk. Compact repeated symptoms. Skip routine errors and raw logs.
Keep sensitive data out of history.

Prefer preventing recurrence through types or boundaries, then detecting it with tests.
Promote an enduring constraint to its owner when implementation cannot convey the intent.
Use exploration memory only for independently expensive investigations. Preserve historical
reasoning through the checkpoint commit and deletion protocol. Create no standing failure log.
