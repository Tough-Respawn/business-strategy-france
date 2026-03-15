---
description: "Ask any question about business strategy — routes to the right domain automatically"
argument-hint: "<your strategy question>"
allowed-tools: [Read, Grep, Glob, WebSearch, WebFetch]
---

Invoke the `strategy-france` skill to answer the user's question.

## Workflow

1. **Detect domain** — Read `SKILL.md` §4 (Domain Routing). Match keywords in the user's question against the routing table. If multiple domains match, activate the Complex Case Protocol (§8).
2. **Detect user role** — Read `SKILL.md` §2 (User Role Detection). Identify the user's role from contextual signals.
3. **Load references** — Read `references/frameworks-index.md` (always loaded) + the domain-specific reference file(s) identified in step 1.
4. **Select template** — Read `methodology.md`. Apply template selection priority: command > role > request nature (§9).
5. **Draft response** — Apply the selected template. Include framework citations, data points, and actionable recommendations.
6. **Web verification** — If embedded references are insufficient or data may be outdated, use WebSearch to query BPI France, INSEE, DGE, or CCI. Cross-reference findings.
7. **Finalize** — Add citation standards (§10). End with the mandatory disclaimer (§12).
