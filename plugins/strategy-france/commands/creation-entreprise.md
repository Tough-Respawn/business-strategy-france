---
description: "Business creation — business plan, market research, legal status, public funding"
argument-hint: "<your business creation question>"
allowed-tools: [Read, Grep, Glob, WebSearch, WebFetch]
---

Invoke the `strategy-france` skill to answer the user's question.

## Workflow

1. Skip domain routing — read `references/creation.md` + `references/frameworks-index.md` directly
2. Apply the response template based on detected user role (see SKILL.md §9 Response Protocol)
3. If embedded references are insufficient, use WebSearch to query BPI France, CCI, Service-Public
4. Cite all sources precisely (framework authors, institutional references)
5. End with the mandatory disclaimer
