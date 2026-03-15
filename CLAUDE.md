# Business Strategy France — Claude Code Plugin

## Project Overview

A pure-markdown Claude Code plugin providing French business strategy expertise. No build step — all content is markdown with YAML frontmatter.

- **11 domains:** création, positionnement, modèle économique, croissance, pilotage, innovation, organisation, financement, risques, RSE, stratégie digitale
- **12 commands:** 1 auto-router (`/strategie`) + 11 domain-specific commands
- **9 response templates** in `methodology.md`
- **14 reference files** (~350-400 KB embedded knowledge)
- **5 user roles:** entrepreneur, dirigeant/C-level, consultant, étudiant, agent IA

## Architecture

```
.claude-plugin/marketplace.json          → Plugin registry (root level)
plugins/strategy-france/
  .claude-plugin/plugin.json             → Plugin metadata
  commands/*.md                          → Slash commands (YAML frontmatter)
  skills/strategy-france/SKILL.md        → Main skill definition (13 sections)
  skills/strategy-france/methodology.md  → 9 response templates
  skills/strategy-france/references/*.md → Embedded domain knowledge
```

## Reference Model

This plugin follows the exact same pattern as `legal-france` (v2.0.0) and `accounting-finance` (v1.0.0).

## Key Design Decisions

1. **Conditional loading** — Only reference files relevant to the detected domain are loaded (~80-150 KB per query)
2. **frameworks-index.md always loaded** — Strategic frameworks are cross-domain
3. **glossaire.md and sources.md loaded on demand** — When user requests definitions or source references
4. **Role-adaptive templates** — Same query, different output format based on detected user role
5. **Marketing plugin referral** — Strategic level here; operational marketing execution via superpowers marketing-skills
6. **Web verification** — Embedded data cross-checked against BPI France, INSEE, DGE when needed
7. **Mandatory disclaimer** — Every response ends with a strategic advice disclaimer

## Validation Checklist

- [ ] All 12 command files have valid YAML frontmatter with `description`, `argument-hint`, `allowed-tools`
- [ ] All command files invoke the `strategy-france` skill
- [ ] SKILL.md has all 13 sections
- [ ] methodology.md has all 9 templates
- [ ] All 14 reference files exist and follow the standard format
- [ ] marketplace.json and plugin.json are valid JSON
- [ ] Domain routing keywords cover all 11 domains without ambiguity
