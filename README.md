# Business Strategy France

Plugin Claude Code pour la **stratégie d'entreprise en France** — de la création au maintien, en passant par la croissance. 11 domaines, 9 templates de réponse, adaptation automatique au profil utilisateur.

*A Claude Code plugin for French business strategy — from creation to growth and maintenance.*

---

## Installation

```bash
# Clone the repository
git clone https://github.com/Tough-Respawn/business-strategy-france.git

# Enable the plugin in Claude Code
claude plugin add ./business-strategy-france
```

Or add to your `.claude/settings.json`:

```json
{
  "enabledPlugins": {
    "business-strategy-france@strategy-france": true
  }
}
```

---

## Commands

| Commande | Description |
|----------|-------------|
| `/strategie` | Auto-routeur — détecte le domaine automatiquement |
| `/creation-entreprise` | Création d'entreprise — business plan, statuts, étude de marché |
| `/positionnement` | Stratégie & positionnement — SWOT, PESTEL, Porter, analyse concurrentielle |
| `/modele-economique` | Modèle économique & pricing — revenus, unit economics, rentabilité |
| `/croissance` | Croissance & développement — commercial, go-to-market, M&A, international |
| `/pilotage` | Pilotage & performance — KPIs, OKRs, balanced scorecard |
| `/innovation` | Innovation & transformation — lean startup, design thinking, disruption |
| `/organisation` | Organisation & leadership — gouvernance, changement, culture |
| `/financement` | Financement & levée de fonds — pitch, valorisation, investisseurs |
| `/risques` | Gestion des risques & crise — matrice de risques, PCA/PRA, scénarios |
| `/rse` | RSE & stratégie durable — ESG, CSRD, loi PACTE, bilan carbone |
| `/strategie-digitale` | Stratégie digitale & data — transformation digitale, data strategy, IA |

---

## Domains (11)

1. **Création d'entreprise** — Business plan, statuts juridiques, aides publiques
2. **Stratégie & positionnement** — SWOT, PESTEL, Porter, océan bleu
3. **Modèle économique & pricing** — Modèles de revenus, unit economics
4. **Croissance & développement** — Go-to-market, stratégie commerciale, M&A
5. **Pilotage & performance** — KPIs, OKRs, balanced scorecard
6. **Innovation & transformation** — Lean startup, design thinking, disruption
7. **Organisation & leadership** — Gouvernance, conduite du changement
8. **Financement & levée de fonds** — Pitch deck, valorisation, subventions
9. **Gestion des risques & crise** — Matrice de risques, PCA/PRA
10. **RSE & stratégie durable** — ESG, CSRD, économie circulaire
11. **Stratégie digitale & data** — Transformation digitale, IA, plateformisation

---

## User Roles

Le plugin adapte automatiquement le ton et le format de réponse selon le profil détecté :

| Rôle | Template par défaut |
|------|---------------------|
| Entrepreneur / créateur | Business plan structuré |
| Dirigeant / C-level | Note de recommandation |
| Consultant en stratégie | Diagnostic stratégique |
| Étudiant | Diagnostic pédagogique |
| Agent IA | Sortie structurée JSON |

---

## Architecture

```
.claude-plugin/marketplace.json
plugins/strategy-france/
  .claude-plugin/plugin.json
  commands/                          # 12 slash commands
  skills/strategy-france/
    SKILL.md                         # Main skill definition (13 sections)
    methodology.md                   # 9 response templates
    references/                      # 14 embedded reference files (~350 KB)
```

Pure markdown, no build step, no code dependencies.

---

## Complementary Plugins

Ce plugin opère au niveau **stratégique et analytique**. Pour l'exécution marketing opérationnelle, utilisez les skills `marketing-skills` de superpowers (`/copywriting`, `/paid-ads`, `/launch-strategy`, etc.).

---

## Contributing

1. Fork the repository
2. Add or update reference files in `plugins/strategy-france/skills/strategy-france/references/`
3. Follow the existing file format (Header → Cadre de référence → Content → Mots-clés → Renvois)
4. Submit a pull request

---

## License

MIT License — Amine Harrak, 2026
