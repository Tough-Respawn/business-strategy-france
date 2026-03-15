---
description: "Business model & pricing — revenue models, unit economics, profitability, pricing strategies"
argument-hint: "<your business model question>"
allowed-tools: [Read, Grep, Glob, WebSearch, WebFetch]
---

Invoke the `strategy-france` skill to answer the user's question.

## Workflow

1. Skip domain routing — read `references/modele-economique.md` + `references/frameworks-index.md` directly
2. Apply the response template based on detected user role (see SKILL.md §9 Response Protocol)
3. If embedded references are insufficient, use WebSearch to query BPI France, INSEE
4. Cite all sources precisely (framework authors, institutional references)
5. End with the mandatory disclaimer
