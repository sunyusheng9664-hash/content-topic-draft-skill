# Protocol

## Goal

Turn available user context into a content topic, title matrix, and first draft without depending on any specific file system, agent product, or private workspace.

## Input Classes

Use the richest class available:

1. `asset-backed`: past posts, drafts, topic pools, analytics, customer calls, product docs, notes, transcripts, comments, or research.
2. `single-input`: one idea, observation, article, product, or rough note.
3. `cold-start`: no meaningful content history.

If the class is unclear, infer conservatively from the provided material. Ask only when choosing incorrectly would materially change the result.

## Source Rules

- Treat user-provided files and notes as primary evidence.
- Treat platform trends and public claims as secondary evidence that require verification.
- Treat model/tool capability claims as unstable unless verified or supplied by the user.
- Keep source limitations visible.
- Do not require a full content library; partial context is valid.

## Topic Generation

Generate 10 to 20 candidates when enough context exists. Generate 5 to 8 candidates for thin or cold-start context.

Each candidate must include:

```text
Topic:
Core angle:
Evidence or input source:
Target reader:
Why they would care:
Best first platform:
Reusable asset:
Risk or unknown:
```

Reject candidates that:

- only restate a broad category;
- depend on proof the user does not have;
- copy a trend without adding a specific user benefit;
- promise growth, revenue, virality, or performance without evidence;
- cannot produce a useful reader action.

## Three-Lens Selection

Score candidates with:

```text
Editorial edge: specificity, contrast, fresh angle, weak-claim risk.
Audience value: click reason, save value, comment/share potential, concrete task relevance.
Strategic fit: positioning fit, repeatability, asset value, future series potential.
```

Do not average scores mechanically. Prefer topics that are useful, defensible, and repeatable over topics that are merely attention-grabbing.

## Checkpoints

Checkpoint A happens after topic selection:

```text
Stop after recommending up to 3 topics.
Ask the user to choose, reject, or revise.
Do not generate titles or drafts unless the user explicitly asks to continue.
```

Checkpoint B happens after first draft:

```text
Stop after first draft delivery.
Ask the user to mark usable, revise, or discard.
Do not generate final publishing assets unless the user approves.
```

## Drafting Rules

After Checkpoint A approval, produce titles before drafting. Then write the first draft for the chosen platform.

If no platform is specified:

1. Use short-form social validation for early or uncertain ideas.
2. Use long-form only when there are enough examples, proof, or a reusable framework.
3. Offer cross-platform reuse as a later step, not as mandatory full production.

First drafts should include:

- target reader;
- pain or scene;
- core claim;
- proof or source limitation;
- practical method, list, template, or decision rule;
- reader action;
- review notes for the user.

## Evidence Labels

Use these labels when needed:

```text
Confirmed: directly supplied by the user or verified.
Reasonable inference: derived from supplied context but not directly stated.
Unknown: missing or unverifiable in the current run.
```
