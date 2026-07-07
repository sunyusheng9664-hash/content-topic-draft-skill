# Platform Adapters

This skill is platform-neutral. Adapt the same protocol to each agent product without changing the core workflow.

## Codex

Use `SKILL.md` as the skill entrypoint and keep detailed procedures in `references/`.

Recommended install shape:

```text
content-topic-draft/
  SKILL.md
  agents/openai.yaml
  references/
```

Do not hardcode the creator's private file paths. If the user supplies a workspace, read only task-relevant files.

## Trae

Use the main `SKILL.md` as the skill instruction file. Keep `references/` available as separate documents if the product supports attached files or workspace context.

Recommended split:

- Skill description: when to invoke the workflow.
- Main body: routing, checkpoints, non-negotiables.
- References: protocol, cold-start, output contracts.

Avoid turning the whole package into one very long prompt. Trae skill behavior depends on clear, executable instruction, not a pasted knowledge dump.

## Coze

Map the package into three parts:

1. Agent instructions: copy the overview, routing, fixed workflow, and non-negotiables from `SKILL.md`.
2. Knowledge base: upload user-specific content assets, not this whole package as the only knowledge source.
3. Workflow nodes:
   - intake and mode detection;
   - evidence-backed or cold-start topic generation;
   - three-lens screening;
   - Checkpoint A user choice;
   - title matrix;
   - first draft;
   - Checkpoint B review.

Coze is strongest when the checkpoints are explicit workflow nodes instead of soft instructions inside a single chat prompt.

## WorkBuddy

Use a multi-agent task shape when available:

- Strategy editor: intake, candidates, three-lens screening.
- Title editor: titles, hooks, risks, recommended title.
- Platform editor: first draft for selected platform.
- Guardrail reviewer: evidence labels, unsupported claims, checkpoint compliance.

Run the agents sequentially when user approval is required. Do not allow the title or draft agent to run before Checkpoint A.

## Generic Agent Products

If the platform only supports one custom prompt, include:

1. Routing.
2. Fixed workflow.
3. Non-negotiables.
4. Checkpoints.
5. Output contracts.

Leave cold-start details as a linked or attached reference when possible.
