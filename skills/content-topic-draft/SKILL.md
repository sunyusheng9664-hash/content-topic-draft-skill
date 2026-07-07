---
name: content-topic-draft
description: Use when a user wants to turn content positioning, notes, past posts, audience signals, product knowledge, or a cold-start creator brief into evidence-backed topic candidates, a title/hook matrix, and a platform-specific first draft. Supports users with or without an existing topic library, stops at human checkpoints before drafting and before finalization, and avoids unsupported claims or generic trend brainstorming.
---

# Content Topic Draft

## Overview

Run a portable content workflow from positioning and source material to publishable first draft. Keep the workflow platform-neutral: use the user's available context when it exists, run a cold-start intake when it does not, and preserve explicit human checkpoints.

## Routing

1. If the user has past content, notes, topic pools, analytics, customer research, or product docs, read [protocol.md](references/protocol.md) and use evidence-backed mode.
2. If the user has no topic library or past content, read [cold-start.md](references/cold-start.md) and run cold-start mode before generating topics.
3. For exact output shapes, read [output-contracts.md](references/output-contracts.md).
4. When adapting the skill to Coze, Trae, WorkBuddy, or another agent product, read [platform-adapters.md](references/platform-adapters.md).

## Fixed Workflow

1. Clarify the user stage from the available context:
   - `asset-backed`: user has historical posts, topic notes, audience notes, analytics, customer research, or product docs.
   - `cold-start`: user has no meaningful content history.
   - `single-input`: user provides one idea, article, product, or observation to turn into a draft.
2. Build the source set. Prefer user-provided evidence over web trends. Do not require a complete knowledge base.
3. Generate topic candidates only from the source set or cold-start intake. Do not invent credentials, results, audience data, case studies, or platform performance.
4. Score candidates with three lenses:
   - Editorial edge: novelty, specificity, non-generic angle, weak-claim risk.
   - Audience value: why the target user would click, save, comment, or share.
   - Strategic fit: fit with positioning, repeatability, asset value, and next-step potential.
5. Stop at Checkpoint A after recommending up to 3 topics. Ask the user to choose, reject, or revise before creating titles or drafts.
6. After Checkpoint A approval, produce a title/hook matrix for selected topics only.
7. Produce a first draft for the selected platform. If the user does not choose a platform, default to the smallest validation surface: short-form post for social validation, then long-form only when enough material exists.
8. Stop at Checkpoint B after the first draft. Ask for `usable`, `revise`, or `discard` before final polish or publishing assets.

## Non-Negotiables

- Do not skip Checkpoint A unless the user explicitly asks for a draft from a provided topic.
- Do not write a final publishing package before Checkpoint B approval.
- Do not pretend the user has historical data when they do not.
- Do not present platform growth claims, model/tool claims, or case outcomes as facts unless the user supplied evidence or they were verified.
- Keep unknowns visible. Label them as assumptions, missing inputs, or claims needing verification.
- Prefer concrete scenes, user pains, examples, templates, checklists, and decision tables over broad opinion pieces.
- If browsing or external research is unavailable, state that the output is based only on provided/local material.

## Completion Standard

- The user can see why the recommended topics were chosen.
- Drafts are based on visible inputs, not generic best practices alone.
- Cold-start users receive a usable first positioning baseline and first topic set without needing a pre-existing content library.
- The output is portable across agent platforms because it depends on text contracts, not a local folder layout.
