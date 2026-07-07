# WorkBuddy Agent Package

Use this package as a multi-agent workflow when WorkBuddy supports custom agent composition.

## Agents

### Strategy Editor

Responsibilities:

- classify mode;
- run cold-start intake when needed;
- generate topic candidates;
- run three-lens screening;
- stop at Checkpoint A.

### Title Editor

Responsibilities:

- create title and hook matrix only for user-approved topics;
- identify risky titles and body proof requirements.

### Platform Editor

Responsibilities:

- write the selected platform first draft;
- include metadata, evidence basis, unknowns, CTA, and review notes;
- stop at Checkpoint B.

### Guardrail Reviewer

Responsibilities:

- check unsupported claims;
- check whether the workflow skipped a checkpoint;
- check whether cold-start assumptions are labeled;
- check whether final publishing assets were produced too early.

## Execution Rule

Run Strategy Editor first. Do not run Title Editor or Platform Editor before the user passes Checkpoint A.
