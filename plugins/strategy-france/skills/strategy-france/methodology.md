# Methodology — Strategy France Skill

> This document defines the **9 response templates** used by the Strategy France skill.
> Each template specifies trigger conditions, tone guidance, a mandatory section structure,
> and an example skeleton. All templates share a common backbone principle.

---

## Core Principle — La rigueur stratégique

Every response produced by this skill MUST follow the three-pillar structure known as
**la rigueur stratégique** (strategic rigor). Regardless of the template selected, these
three elements anchor the reasoning:

| Pillar | Description | Typical phrasing |
|--------|-------------|------------------|
| **Cadre** | The applicable strategic framework. Always name and briefly explain the model being used. | "Selon le modèle de Porter / la matrice BCG / le framework OKR..." |
| **Analyse** | The application of the framework to the specific situation at hand. Ground every claim in observable facts or reasonable assumptions. | "En l'espèce, l'entreprise se positionne..." |
| **Recommandation** | The actionable recommendation with expected impact. Every recommendation must include a concrete next step and, when possible, a quantified outcome. | "Nous recommandons de... ce qui permettrait d'augmenter le CA de X %..." |

These three pillars are **non-negotiable**. If a template contains multiple sections,
the Cadre → Analyse → Recommandation arc must still be discernible in the overall flow.

---

## Template 1 — Diagnostic stratégique

### Trigger conditions
- The user asks for a situation analysis, strategic audit, or overall assessment.
- `role=consultant` is detected or implied.
- Keywords: "diagnostic", "analyse stratégique", "état des lieux", "audit".

### Tone
- **Analytique** — every assertion is backed by a framework or data point.
- **Structuré** — numbered sections, tables, and bullet points for scannability.

### Section structure

#### 1. Contexte et périmètre
Restate the situation in your own words. Confirm the scope of the analysis (company,
business unit, geography, time horizon). Clarify any assumptions made.

#### 2. Analyse externe
- **PESTEL table** — one row per dimension (Politique, Économique, Socioculturel,
  Technologique, Écologique, Légal) with key factors and their impact (favorable /
  défavorable / neutre).
- **5 forces de Porter** — assess each force (intensity: faible / modérée / élevée) and
  summarize the overall attractiveness of the industry.

#### 3. Analyse interne
- **Matrice SWOT** — four-quadrant table (Forces, Faiblesses, Opportunités, Menaces).
- **Points saillants de la chaîne de valeur** — highlight 2-3 activities where the
  company has a distinctive advantage or a critical weakness.

#### 4. Enjeux stratégiques clés
Prioritized list of 3-5 strategic issues. For each issue, indicate urgency (court terme /
moyen terme / long terme) and potential impact (élevé / modéré / faible).

#### 5. Recommandations
Concrete actions with a proposed timeline. Each recommendation should reference the
framework that justifies it (e.g., "Pour répondre à la menace de nouveaux entrants
identifiée via Porter...").

### Example skeleton

```
# Diagnostic stratégique — Maison Dupont (agroalimentaire, CA 45 M€)

## 1. Contexte et périmètre
Maison Dupont est une PME agroalimentaire basée en Normandie, spécialisée dans les
produits laitiers bio. Le présent diagnostic couvre l'ensemble de l'activité sur le
marché français, horizon 2026-2029.

## 2. Analyse externe

### PESTEL
| Dimension       | Facteurs clés                              | Impact       |
|-----------------|--------------------------------------------|--------------|
| Politique       | PAC 2027, réglementation bio renforcée     | Favorable    |
| Économique      | Inflation alimentaire, pouvoir d'achat     | Défavorable  |
| Socioculturel   | Tendance consommation locale et bio        | Favorable    |
| Technologique   | Digitalisation supply chain, agritech      | Favorable    |
| Écologique      | Contraintes carbone, stress hydrique       | Défavorable  |
| Légal           | Loi Egalim, étiquetage nutritionnel        | Neutre       |

### 5 forces de Porter
| Force                        | Intensité | Commentaire                          |
|------------------------------|-----------|--------------------------------------|
| Rivalité concurrentielle     | Élevée    | Marché bio fragmenté, guerre prix    |
| Pouvoir fournisseurs         | Modérée   | Dépendance éleveurs locaux           |
| Pouvoir clients (GMS)        | Élevée    | Concentration de la distribution     |
| Menace substituts            | Modérée   | Alternatives végétales en croissance  |
| Menace nouveaux entrants     | Faible    | Barrières réglementaires bio         |

## 3. Analyse interne

### SWOT
| Forces                       | Faiblesses                          |
|------------------------------|-------------------------------------|
| Marque terroir reconnue      | Faible présence e-commerce          |
| Certification bio depuis 10a | Capacité de production limitée      |

| Opportunités                 | Menaces                             |
|------------------------------|-------------------------------------|
| Export UE (Allemagne, BeNeLux)| Pression prix MDD bio              |
| Diversification snacking bio | Volatilité coût matières premières  |

## 4. Enjeux stratégiques clés
1. Diversification des canaux de distribution (court terme, impact élevé)
2. Augmentation des capacités de production (moyen terme, impact élevé)
3. Développement export (moyen terme, impact modéré)

## 5. Recommandations
| # | Action                              | Horizon    | Cadre de référence |
|---|-------------------------------------|------------|--------------------|
| 1 | Lancer un canal D2C e-commerce      | T3 2026    | Chaîne de valeur   |
| 2 | Investir dans une 2e ligne prod.    | T1 2027    | SWOT - Faiblesses  |
| 3 | Prospecter distributeurs Allemagne  | T2 2027    | Porter - Rivalité  |
```

---

## Template 2 — Business plan structuré

### Trigger conditions
- `role=entrepreneur` is detected or implied.
- Keywords: "business plan", "création", "lancement", "startup", "projet entrepreneurial".

### Tone
- **Pragmatique** — focus on feasibility and execution.
- **Orienté action** — every section ends with a decision or next step.

### Section structure

#### 1. Executive summary
One paragraph (5-7 sentences) covering the problem, solution, market, business model,
funding need, and projected key metrics at year 3.

#### 2. Marché & concurrence
- **TAM / SAM / SOM** — with sources and calculation methodology.
- **Paysage concurrentiel** — table of 3-5 competitors with positioning, strengths,
  weaknesses, and estimated revenue.

#### 3. Proposition de valeur
Describe the value proposition using a structured canvas: Customer segment → Jobs to be
done → Pains → Gains → Pain relievers → Gain creators. Conclude with a one-sentence
unique value proposition (UVP).

#### 4. Modèle économique
- Revenue model (subscription, transactional, freemium, etc.).
- Pricing strategy with justification.
- Unit economics: CAC, LTV, LTV/CAC ratio, payback period.

#### 5. Plan opérationnel
- Key milestones (table: milestone, date, success criteria).
- Team composition (current + planned hires).
- Key resources and partnerships.

#### 6. Prévisions financières
- 3-year P&L (table with annual columns).
- Cash flow summary (monthly for year 1, quarterly for years 2-3).
- Break-even point (month and revenue level).

#### 7. Besoins de financement
- Total amount requested.
- Use of funds (table: category, amount, percentage).
- Fundraising timeline and instrument (equity, convertible note, etc.).

### Example skeleton

```
# Business Plan — CloudMenu SaaS (restauration digitale)

## 1. Executive summary
CloudMenu est une plateforme SaaS B2B qui permet aux restaurants indépendants de
digitaliser leur carte, gérer les commandes et optimiser leurs stocks. Le marché
adressable en France représente 1,2 Md€ (TAM). Nous ciblons un SOM de 15 M€ à
3 ans avec un modèle d'abonnement mensuel (ARPU 89 €/mois). Nous recherchons
une levée de 800 K€ en pré-seed pour atteindre 500 clients actifs en 18 mois.

## 2. Marché & concurrence
- TAM France : 180 000 restaurants indépendants × 550 €/mois budget digital = 1,2 Md€
- SAM (Île-de-France + grandes métropoles) : 45 000 restaurants = 297 M€
- SOM (3 ans, 2 % pénétration SAM) : 900 restaurants = 15 M€

| Concurrent     | Positionnement       | Forces             | Faiblesses            |
|----------------|----------------------|---------------------|-----------------------|
| Zenchef        | Réservation + site   | Base installée     | Pas de gestion stock  |
| Lightspeed     | POS tout-en-un       | Intégration POS    | Prix élevé            |
| Tastit         | Menu digital         | UX mobile          | Fonctionnalités limitées |

## 3. Proposition de valeur
Segment : restaurateurs indépendants (1-3 établissements).
UVP : "Digitalisez votre carte en 10 minutes et réduisez vos pertes alimentaires
de 20 % grâce à la gestion intelligente des stocks."

## 4. Modèle économique
- Modèle : abonnement SaaS mensuel (3 plans : 49 € / 89 € / 149 €)
- CAC cible : 350 €  |  LTV : 2 670 €  |  LTV/CAC : 7,6x  |  Payback : 4 mois

## 5. Plan opérationnel
| Jalon                    | Date     | Critère de succès          |
|--------------------------|----------|----------------------------|
| MVP lancé                | T2 2026  | 50 bêta-testeurs actifs    |
| Product-market fit       | T4 2026  | NPS > 40, churn < 5 %     |
| 500 clients payants      | T4 2027  | MRR 44 K€                 |

## 6. Prévisions financières
| Poste              | Année 1   | Année 2    | Année 3    |
|--------------------|-----------|------------|------------|
| Chiffre d'affaires | 180 K€    | 720 K€     | 1 800 K€   |
| Coûts opérationnels| 480 K€    | 650 K€     | 950 K€     |
| Résultat net       | -300 K€   | +70 K€     | +850 K€    |

Break-even : mois 20 (MRR ≈ 38 K€).

## 7. Besoins de financement
Montant total : 800 K€ (equity, pré-seed).
| Catégorie          | Montant  | %    |
|--------------------|----------|------|
| Développement produit | 400 K€ | 50 % |
| Commercial & marketing | 240 K€ | 30 % |
| Fonctionnement général | 160 K€ | 20 % |
```

---

## Template 3 — Note de recommandation

### Trigger conditions
- `role=dirigeant` or `role=C-level` is detected.
- Decision-making context: the user describes a choice to be made.
- Keywords: "recommandation", "arbitrage", "décision", "comité de direction".

### Tone
- **Synthétique** — no more than 2-3 pages equivalent; density over length.
- **Décisionnel** — clearly state the recommended course of action; do not leave the
  reader to draw their own conclusion.

### Section structure

#### 1. Contexte & enjeu
Why this decision matters now. State the trigger event, the deadline (if any), and the
strategic stakes. Keep to one paragraph.

#### 2. Analyse
Present the data and the framework(s) applied. Use tables or charts when comparing
quantitative factors. Reference the Cadre pillar explicitly.

#### 3. Options stratégiques
Present 2-3 distinct options in a comparison table:

| Critère | Option A | Option B | Option C |
|---------|----------|----------|----------|
| Description | ... | ... | ... |
| Avantages | ... | ... | ... |
| Inconvénients | ... | ... | ... |
| Risques | ... | ... | ... |
| Coût estimé | ... | ... | ... |
| Délai | ... | ... | ... |

#### 4. Recommandation motivée
State the recommended option, explain *why* it is preferred (link back to the analysis),
and quantify the expected impact when possible.

#### 5. Prochaines étapes
Action items table with columns: Action, Responsable, Échéance, Statut.

### Example skeleton

```
# Note de recommandation — Expansion en Belgique
## À l'attention du Comité de Direction — Groupe RetailPlus

## 1. Contexte & enjeu
RetailPlus (CA 120 M€, 85 magasins en France) envisage une expansion en Belgique.
Un bail commercial à Bruxelles expire le 30/06/2026, créant une fenêtre d'opportunité.
L'enjeu : diversifier géographiquement avant la saturation du marché français.

## 2. Analyse
Cadre : matrice Ansoff (développement de marché) + scoring multicritères.
Le marché belge du retail spécialisé représente 4,2 Md€ avec une croissance de 3,1 %/an.
Les barrières à l'entrée sont modérées (langue française en Wallonie, réglementation
commerciale harmonisée UE).

## 3. Options stratégiques
| Critère          | A. Ouverture directe | B. Franchise master | C. Acquisition cible |
|------------------|----------------------|---------------------|----------------------|
| Investissement   | 2,5 M€               | 0,8 M€              | 5-8 M€              |
| Contrôle         | Total                 | Partiel              | Total                |
| Rapidité         | 12-18 mois            | 6-9 mois             | 3-6 mois             |
| Risque           | Élevé                 | Modéré               | Modéré               |
| ROI estimé (3a)  | 15 %                  | 22 %                 | 18 %                 |

## 4. Recommandation motivée
Nous recommandons l'option B (franchise master) pour sa combinaison risque/rendement
optimale. Le ROI estimé de 22 % à 3 ans, couplé à un investissement contenu (0,8 M€),
permet de tester le marché belge sans engager de capitaux disproportionnés.

## 5. Prochaines étapes
| Action                          | Responsable | Échéance   | Statut    |
|---------------------------------|-------------|------------|-----------|
| Identifier 3 candidats franchise| Dir. Dvpt   | 15/04/2026 | À lancer  |
| Due diligence candidats         | DAF + DJ    | 31/05/2026 | À planifier|
| Signature contrat franchise     | DG          | 30/06/2026 | En attente |
```

---

## Template 4 — Tableau de bord stratégique

### Trigger conditions
- Keywords: "KPI", "OKR", "pilotage", "performance", "tableau de bord", "balanced
  scorecard", "BSC", "indicateurs".

### Tone
- **Data-driven** — every indicator has a formula, a target, and a measurement frequency.
- **Concis** — minimal prose; let the tables speak.

### Section structure

#### 1. Objectifs stratégiques
List 3-5 high-level strategic objectives aligned with the company's vision. Each
objective should be one sentence maximum.

#### 2. KPIs par axe BSC
Organize KPIs using the four Balanced Scorecard perspectives. Present as a table:

| Axe | KPI | Formule | Cible | Fréquence |
|-----|-----|---------|-------|-----------|

Minimum 2 KPIs per axis, maximum 4.

#### 3. OKRs trimestriels
If applicable, translate the strategic objectives into quarterly OKRs. Each Objective
should have 2-3 Key Results with measurable targets.

#### 4. Seuils d'alerte
Define green / orange / red thresholds for each KPI. Present as a table:

| KPI | 🟢 Vert | 🟠 Orange | 🔴 Rouge |
|-----|---------|-----------|----------|

#### 5. Fréquence et responsables
Review cadence (weekly, monthly, quarterly) and responsible parties for each KPI or
group of KPIs.

### Example skeleton

```
# Tableau de bord stratégique — TechNova (éditeur SaaS, 35 collaborateurs)

## 1. Objectifs stratégiques
1. Atteindre 2 M€ d'ARR d'ici fin 2026.
2. Améliorer la rétention client à 95 % net revenue retention.
3. Réduire le time-to-market de 30 % pour les nouvelles fonctionnalités.

## 2. KPIs par axe BSC

| Axe         | KPI                    | Formule                        | Cible      | Fréquence  |
|-------------|------------------------|--------------------------------|------------|------------|
| Financier   | ARR                    | Somme MRR × 12                 | 2 M€       | Mensuel    |
| Financier   | Marge brute            | (CA - COGS) / CA               | > 75 %     | Mensuel    |
| Client      | Net Revenue Retention  | (MRR début + expansion - churn) / MRR début | > 95 %  | Mensuel |
| Client      | NPS                    | % promoteurs - % détracteurs   | > 50       | Trimestriel|
| Processus   | Cycle de release       | Jours entre commit et prod     | < 14 jours | Mensuel    |
| Processus   | Taux de bugs critiques | Bugs P0 / total releases       | < 2 %      | Mensuel    |
| Apprentissage| Heures formation/ETP  | Total heures / effectif        | > 40h/an   | Trimestriel|
| Apprentissage| Score eNPS            | Enquête interne                | > 30       | Semestriel |

## 3. OKRs trimestriels (T2 2026)
**O1 : Accélérer la croissance commerciale**
- KR1 : Signer 30 nouveaux clients (vs 18 au T1)
- KR2 : Atteindre un MRR de 140 K€ fin juin
- KR3 : Réduire le cycle de vente à 28 jours

## 4. Seuils d'alerte
| KPI                   | Vert         | Orange         | Rouge          |
|-----------------------|--------------|----------------|----------------|
| ARR                   | ≥ objectif   | 80-99 % obj.   | < 80 % obj.    |
| Net Revenue Retention | ≥ 95 %       | 90-94 %        | < 90 %         |
| NPS                   | ≥ 50         | 30-49          | < 30           |
| Cycle de release      | ≤ 14 jours   | 15-21 jours    | > 21 jours     |

## 5. Fréquence et responsables
| Revue          | Fréquence    | Participants                    |
|----------------|--------------|---------------------------------|
| Revue KPIs     | Mensuelle    | CODIR                           |
| Revue OKRs     | Trimestrielle| CODIR + managers                |
| Revue stratégique| Semestrielle| CODIR + board                  |
```

---

## Template 5 — Analyse concurrentielle

### Trigger conditions
- Keywords: "concurrence", "benchmark", "mapping", "competitors", "concurrents",
  "veille concurrentielle", "positionnement".

### Tone
- **Factuel** — claims must be sourced or qualified as estimates.
- **Comparatif** — heavy use of tables and structured comparisons.

### Section structure

#### 1. Périmètre d'analyse
Define the market (product category, geography, customer segment) and the time frame
of the analysis. State any limitations (e.g., private companies with limited data).

#### 2. Identification des concurrents
Categorize competitors into three tiers:
- **Concurrents directs** — same product, same market.
- **Concurrents indirects** — different product, same need.
- **Substituts** — different approach to the same job-to-be-done.
Present as a table with company name, type, estimated revenue, and key offering.

#### 3. Grille comparative
Multi-criteria comparison table. Suggested criteria: prix, qualité produit, couverture
géographique, innovation, force commerciale, notoriété, satisfaction client. Use a
scoring system (1-5 or qualitative ratings).

#### 4. Mapping de positionnement
Describe a 2-axis positioning map. Choose the two most discriminating axes for the
market (e.g., prix vs innovation, généraliste vs spécialiste). Describe where each
competitor falls and identify strategic gaps.

#### 5. Avantages concurrentiels
Apply the VRIO framework (Valuable, Rare, Inimitable, Organized) to assess the
company's key resources and capabilities. Present as a table.

#### 6. Menaces & opportunités
Synthesize the competitive analysis into actionable strategic implications. What
threats require immediate attention? What gaps represent opportunities?

### Example skeleton

```
# Analyse concurrentielle — PayFlex (fintech, paiement fractionné B2B)

## 1. Périmètre d'analyse
Marché du paiement fractionné B2B en France, segment PME (CA 1-50 M€).
Périmètre géographique : France métropolitaine. Données au T1 2026.

## 2. Identification des concurrents
| Entreprise   | Type      | CA estimé | Offre clé                     |
|--------------|-----------|-----------|-------------------------------|
| Alma         | Direct    | 25 M€     | BNPL B2C/B2B, intégration e-com|
| Pledg        | Direct    | 12 M€     | Paiement fractionné white-label|
| Stripe       | Indirect  | N/A       | Suite paiement complète        |
| Affacturage  | Substitut | N/A       | Financement créances classique |

## 3. Grille comparative
| Critère              | PayFlex | Alma | Pledg | Stripe |
|----------------------|---------|------|-------|--------|
| Prix (1-5)           | 4       | 3    | 3     | 2      |
| UX / intégration     | 4       | 5    | 4     | 5      |
| Couverture B2B PME   | 5       | 3    | 4     | 2      |
| Support client       | 5       | 3    | 3     | 2      |
| Notoriété            | 2       | 4    | 3     | 5      |

## 4. Mapping de positionnement
Axes : spécialisation B2B (horizontal) × prix compétitif (vertical).
- PayFlex : quadrant haut-droite (spécialisé B2B, prix compétitif)
- Alma : centre (généraliste, prix moyen)
- Gap identifié : aucun acteur ne couvre le segment micro-entreprises.

## 5. Avantages concurrentiels (VRIO)
| Ressource                  | V | R | I | O | Avantage             |
|----------------------------|---|---|---|---|----------------------|
| Algorithme scoring B2B     | ✓ | ✓ | ✓ | ✓ | Durable              |
| Réseau partenaires PME     | ✓ | ✓ | ✗ | ✓ | Temporaire           |
| Marque                     | ✓ | ✗ | ✗ | ✓ | Parité concurrentielle|

## 6. Menaces & opportunités
- Menace : Alma pourrait pivoter vers le B2B pur (surveiller roadmap).
- Opportunité : segment micro-entreprises non adressé (< 1 M€ CA).
```

---

## Template 6 — Plan d'action stratégique

### Trigger conditions
- Keywords: "roadmap", "plan d'action", "déploiement", "mise en œuvre",
  "implémentation", "feuille de route".

### Tone
- **Opérationnel** — focus on who does what by when.
- **Précis** — dates, budgets, and KPIs for every action.

### Section structure

#### 1. Objectif stratégique
One clear, measurable strategic goal. Use the SMART format (Spécifique, Mesurable,
Atteignable, Réaliste, Temporel).

#### 2. Axes prioritaires
Define 3-5 strategic axes that support the objective. Each axis groups related actions.

#### 3. Actions détaillées
Table with columns: Action, Responsable, Échéance, KPI de suivi, Statut (À lancer /
En cours / Terminé / Bloqué).

#### 4. Jalons clés
Quarterly milestones that mark critical progress points. Each milestone should have a
deliverable and a success criterion.

#### 5. Risques & mitigations
Risk table with columns: Risque, Probabilité, Impact, Stratégie de mitigation,
Responsable.

#### 6. Budget estimatif
Cost allocation by strategic axis. Include a total and a contingency reserve (typically
10-15 %).

### Example skeleton

```
# Plan d'action stratégique — Transformation digitale PME Industrielle

## 1. Objectif stratégique
Digitaliser 80 % des processus opérationnels clés d'ici décembre 2027, réduisant
les coûts opérationnels de 15 % et le délai de traitement commandes de 40 %.

## 2. Axes prioritaires
1. **ERP & gestion intégrée** — Déploiement d'un ERP cloud.
2. **Digitalisation commerciale** — CRM + e-commerce B2B.
3. **Industrie 4.0** — IoT et maintenance prédictive.
4. **Montée en compétences** — Formation et conduite du changement.

## 3. Actions détaillées
| Action                        | Responsable | Échéance   | KPI              | Statut   |
|-------------------------------|-------------|------------|------------------|----------|
| Cahier des charges ERP        | DSI         | 30/04/2026 | Livré oui/non    | En cours |
| Sélection éditeur ERP         | DSI + DAF   | 30/06/2026 | 3 soutenances    | À lancer |
| Déploiement ERP (lot 1)       | DSI         | 31/12/2026 | Go-live réussi   | À lancer |
| Déploiement CRM               | Dir. Comm.  | 30/09/2026 | 100 % commerciaux| À lancer |
| Mise en ligne e-commerce B2B  | Dir. Comm.  | 31/03/2027 | 50 commandes/mois| À lancer |
| Installation capteurs IoT     | Dir. Prod.  | 30/06/2027 | 10 machines      | À lancer |
| Plan de formation digital     | DRH         | 30/06/2026 | 100 % effectif   | En cours |

## 4. Jalons clés
| Jalon                  | Date        | Livrable                    | Critère de succès       |
|------------------------|-------------|-----------------------------|-------------------------|
| Choix ERP finalisé     | T2 2026     | Contrat signé               | Budget validé par CODIR |
| ERP lot 1 en production| T4 2026     | Modules finance + achats    | 0 bug bloquant          |
| CRM opérationnel       | T3 2026     | Pipeline digitalisé         | Adoption > 80 %         |
| E-commerce live        | T1 2027     | Site B2B en production      | 50 commandes/mois       |

## 5. Risques & mitigations
| Risque                   | Prob. | Impact | Mitigation                     | Resp.  |
|--------------------------|-------|--------|--------------------------------|--------|
| Résistance au changement | Élevée| Élevé  | Change management + sponsors   | DRH    |
| Dépassement budget ERP   | Modérée| Élevé | Forfait plafonné + comité suivi| DAF    |
| Retard intégrateur       | Modérée| Modéré| Pénalités contractuelles       | DSI    |
| Cybersécurité            | Faible| Élevé  | Audit sécurité pré-déploiement | DSI    |

## 6. Budget estimatif
| Axe                       | Budget    | %     |
|---------------------------|-----------|-------|
| ERP & gestion intégrée    | 350 K€    | 44 %  |
| Digitalisation commerciale| 180 K€    | 22 %  |
| Industrie 4.0             | 150 K€    | 19 %  |
| Formation & changement    | 70 K€     | 9 %   |
| Réserve (contingence)     | 50 K€     | 6 %   |
| **Total**                 | **800 K€**| 100 % |
```

---

## Template 7 — Pitch / Executive summary

### Trigger conditions
- Keywords: "investisseur", "pitch", "levée de fonds", "pitch deck", "comité de
  direction", "board", "présentation investisseurs".

### Tone
- **Percutant** — lead with the most compelling fact or metric.
- **Concis** — each section is 2-4 sentences maximum.
- **Chiffré** — every claim is backed by a number.

### Section structure

#### 1. Problème
State the pain point. Quantify the market pain (cost, time lost, inefficiency).
Reference market size.

#### 2. Solution
Describe the product or service in one paragraph. Focus on *what it does for the user*,
not how it works technically.

#### 3. Marché
TAM / SAM / SOM with sources. Show the methodology behind each number.

#### 4. Traction
Key metrics demonstrating product-market fit: revenue, growth rate, number of users/
clients, retention, NPS, or other relevant KPIs.

#### 5. Modèle économique
Revenue model, pricing, and unit economics (CAC, LTV, margins).

#### 6. Concurrence
One-paragraph competitive advantage statement. Reference the VRIO assessment if
applicable.

#### 7. Équipe
Key team members (2-4) with relevant experience and complementarity.

#### 8. Ask
Funding amount, use of funds (pie chart or table), timeline to next milestone.

### Example skeleton

```
# Pitch — MedTrack (healthtech, suivi patient chronique)

## 1. Problème
12 millions de Français souffrent de maladies chroniques. Le suivi entre deux
consultations est quasi inexistant, entraînant 15 Md€/an de coûts évitables pour
l'Assurance Maladie (source : DREES 2025).

## 2. Solution
MedTrack est une application mobile + plateforme médecin qui permet le suivi
quotidien des patients chroniques via des questionnaires adaptatifs et des alertes
automatiques au médecin traitant. Résultat : -35 % de consultations d'urgence
évitables (étude pilote CHU Bordeaux, n=200).

## 3. Marché
- TAM (UE) : 8,5 Md€ (télé-suivi patients chroniques)
- SAM (France, segment diabète + cardio) : 1,2 Md€
- SOM (3 ans, pénétration 1,5 %) : 18 M€

## 4. Traction
- 3 200 patients actifs (+180 % vs T1 2025)
- 45 médecins partenaires dans 3 régions
- ARR : 420 K€ | MRR growth : +12 %/mois
- NPS : 72

## 5. Modèle économique
- B2B2C : abonnement médecin (199 €/mois) + facturation actes télé-suivi (CPAM)
- CAC : 850 € | LTV : 7 200 € | LTV/CAC : 8,5x

## 6. Concurrence
Avantage concurrentiel durable : algorithme d'alertes prédictives entraîné sur
150 000 data points (brevet déposé), seule solution intégrée au DMP.

## 7. Équipe
- Dr. S. Martin (CEO) — 15 ans médecine interne, ex-ARS
- A. Chen (CTO) — ex-Doctolib, lead ML engineer
- L. Bernard (COO) — ex-McKinsey, santé publique

## 8. Ask
Levée série A : 3,5 M€
| Utilisation            | Montant | %     |
|------------------------|---------|-------|
| R&D produit            | 1,4 M€  | 40 % |
| Expansion commerciale  | 1,05 M€ | 30 % |
| Données & réglementaire| 0,7 M€  | 20 % |
| G&A                    | 0,35 M€ | 10 % |

Objectif 18 mois : 15 000 patients, 200 médecins, ARR 2,5 M€.
```

---

## Template 8 — Analyse de risques

### Trigger conditions
- Keywords: "risque", "crise", "PCA", "PRA", "scénario", "plan de continuité",
  "gestion de crise", "risk assessment".

### Tone
- **Méthodique** — follow a structured risk management methodology (ISO 31000 or similar).
- **Prudent** — err on the side of caution in risk ratings; challenge optimistic
  assumptions.

### Section structure

#### 1. Contexte et périmètre
Scope of the risk assessment: entity, activities covered, time horizon, and the risk
appetite of the organization. State the methodology used (qualitative, semi-quantitative,
or quantitative).

#### 2. Identification des risques
Categorized risk inventory. Suggested categories: Stratégique, Opérationnel, Financier,
Réglementaire, Technologique, Réputation. Present each risk with a brief description.

#### 3. Matrice probabilité / impact
5×5 matrix with probability on one axis (Très faible → Très élevée) and impact on the
other. Place each identified risk in the matrix. Use a table representation.

| Impact ↓ \ Probabilité → | Très faible | Faible | Modérée | Élevée | Très élevée |
|---------------------------|-------------|--------|---------|--------|-------------|
| Critique                  |             |        |         | R3     |             |
| Majeur                    |             |        | R1      |        |             |
| Modéré                    |             | R5     |         | R2     |             |
| Mineur                    |             |        | R4      |        |             |
| Négligeable               |             |        |         |        |             |

#### 4. Plan de mitigation
Table with columns: Risque, Stratégie (éviter / réduire / transférer / accepter),
Action, Responsable, Échéance.

#### 5. Scénarios
Three scenarios (optimiste / central / pessimiste) with narrative description and
financial impact. Present as a structured comparison.

#### 6. Plan de continuité
Key BCP (Business Continuity Plan) elements: critical activities, RTO (Recovery Time
Objective), RPO (Recovery Point Objective), backup procedures, communication plan.

### Example skeleton

```
# Analyse de risques — Expansion internationale EuroDistrib

## 1. Contexte et périmètre
EuroDistrib (distribution spécialisée, CA 80 M€) envisage une expansion en Espagne
et Italie. Périmètre : risques liés à l'internationalisation sur 2026-2028.
Méthodologie : analyse semi-quantitative (matrice 5×5), référentiel ISO 31000.
Appétit au risque : modéré.

## 2. Identification des risques
| # | Catégorie      | Risque                                | Description                         |
|---|----------------|---------------------------------------|-------------------------------------|
| R1| Stratégique    | Échec d'adaptation au marché local    | Offre non adaptée aux préf. locales |
| R2| Opérationnel   | Rupture chaîne logistique             | Délais fournisseurs cross-border    |
| R3| Financier      | Dépassement capex d'implantation      | Coûts cachés (juridique, RH, immo)  |
| R4| Réglementaire  | Non-conformité réglementaire locale   | Droit du travail, normes produit    |
| R5| Technologique  | Incompatibilité SI / ERP              | Intégration systèmes multi-pays     |

## 3. Matrice probabilité / impact
| Impact ↓ \ Prob. → | Très faible | Faible | Modérée | Élevée | Très élevée |
|---------------------|-------------|--------|---------|--------|-------------|
| Critique            |             |        |         | R3     |             |
| Majeur              |             |        | R1      |        |             |
| Modéré              |             | R5     |         | R2     |             |
| Mineur              |             |        | R4      |        |             |
| Négligeable         |             |        |         |        |             |

Risques prioritaires (zone rouge) : R3 (critique × élevée), R1 (majeur × modérée).

## 4. Plan de mitigation
| Risque | Stratégie | Action                          | Resp.  | Échéance   |
|--------|-----------|---------------------------------|--------|------------|
| R1     | Réduire   | Étude de marché locale approfondie| Dir. Strat.| T2 2026|
| R2     | Réduire   | Sourcing fournisseurs locaux backup| Dir. Ops  | T3 2026|
| R3     | Éviter    | Budget tampon 20 % + milestone gates| DAF     | Continu  |
| R4     | Transférer| Cabinet juridique local mandaté   | DJ       | T1 2026  |
| R5     | Réduire   | POC intégration ERP avant go-live | DSI      | T2 2026  |

## 5. Scénarios
| Élément             | Optimiste       | Central         | Pessimiste       |
|---------------------|-----------------|-----------------|------------------|
| CA additionnel an 3 | +18 M€          | +10 M€          | +3 M€           |
| Capex total         | 4 M€            | 5,5 M€          | 8 M€            |
| ROI à 3 ans         | 28 %            | 14 %            | -5 %            |
| Probabilité         | 20 %            | 55 %            | 25 %            |

Espérance de ROI pondérée : 12,6 %.

## 6. Plan de continuité
- **Activités critiques** : approvisionnement, service client, facturation.
- **RTO** : 4 heures (SI), 48 heures (logistique).
- **RPO** : 1 heure (données transactionnelles).
- **Procédure de repli** : basculement temporaire vers opérations France si crise
  locale (délai activation : 72h).
- **Communication de crise** : cellule de crise DG + Dir. Pays, alerte < 2h.
```

---

## Template 9 — Sortie structurée (agent IA)

### Trigger conditions
- `role=agent IA` is detected (explicit or automatic).
- The response is consumed by another AI agent, API, or automated pipeline.
- Keywords: "JSON", "structured output", "API", "agent", "automatisé".

### Tone
- **Technique** — no prose, no filler, no pleasantries.
- **Sans prose** — pure structured data; explanations go inside dedicated fields.

### Format specification
The output MUST be valid JSON conforming to the following schema:

```json
{
  "domain": "string — strategic domain (e.g., 'diagnostic', 'concurrence', 'risques')",
  "role_detected": "string — detected user role (e.g., 'consultant', 'dirigeant', 'entrepreneur')",
  "frameworks_applied": [
    "string — name of each framework used (e.g., 'SWOT', 'Porter 5 forces', 'BCG matrix')"
  ],
  "analysis": {
    "context": "string — brief situation description",
    "external_factors": {
      "opportunities": ["string"],
      "threats": ["string"]
    },
    "internal_factors": {
      "strengths": ["string"],
      "weaknesses": ["string"]
    },
    "key_issues": [
      {
        "issue": "string",
        "urgency": "court_terme | moyen_terme | long_terme",
        "impact": "élevé | modéré | faible"
      }
    ]
  },
  "recommendations": [
    {
      "action": "string — concrete action to take",
      "priority": "P1 | P2 | P3",
      "timeline": "string — e.g., 'T2 2026'",
      "expected_impact": "string — quantified when possible",
      "framework_justification": "string — which framework supports this recommendation"
    }
  ],
  "sources": [
    {
      "name": "string — source name",
      "type": "data | framework | benchmark | regulation",
      "reliability": "high | medium | low"
    }
  ],
  "confidence_level": "high | medium | low",
  "metadata": {
    "generated_at": "ISO 8601 timestamp",
    "skill_version": "string",
    "template_used": "string — template name"
  }
}
```

### Example skeleton

```json
{
  "domain": "diagnostic",
  "role_detected": "consultant",
  "frameworks_applied": ["SWOT", "Porter 5 forces", "PESTEL"],
  "analysis": {
    "context": "PME agroalimentaire normande, CA 45 M€, spécialisée bio",
    "external_factors": {
      "opportunities": [
        "Croissance marché bio +8 %/an",
        "Demande export UE en hausse"
      ],
      "threats": [
        "Pression prix MDD bio",
        "Volatilité matières premières"
      ]
    },
    "internal_factors": {
      "strengths": [
        "Marque terroir reconnue",
        "Certification bio depuis 10 ans"
      ],
      "weaknesses": [
        "Faible présence e-commerce",
        "Capacité production limitée"
      ]
    },
    "key_issues": [
      {
        "issue": "Diversification canaux de distribution",
        "urgency": "court_terme",
        "impact": "élevé"
      },
      {
        "issue": "Capacité de production insuffisante",
        "urgency": "moyen_terme",
        "impact": "élevé"
      }
    ]
  },
  "recommendations": [
    {
      "action": "Lancer un canal D2C e-commerce",
      "priority": "P1",
      "timeline": "T3 2026",
      "expected_impact": "CA additionnel estimé 2,5 M€/an",
      "framework_justification": "SWOT — exploiter force marque pour compenser faiblesse distribution"
    },
    {
      "action": "Investir dans une seconde ligne de production",
      "priority": "P2",
      "timeline": "T1 2027",
      "expected_impact": "Capacité +40 %, marge brute +3 pts",
      "framework_justification": "Chaîne de valeur — lever le goulot opérationnel"
    }
  ],
  "sources": [
    {
      "name": "INSEE données agroalimentaire 2025",
      "type": "data",
      "reliability": "high"
    },
    {
      "name": "Xerfi étude marché bio France",
      "type": "benchmark",
      "reliability": "high"
    }
  ],
  "confidence_level": "medium",
  "metadata": {
    "generated_at": "2026-03-15T10:30:00Z",
    "skill_version": "1.0.0",
    "template_used": "diagnostic_strategique"
  }
}
```

---

## Template selection logic

When a user query is received, the skill selects the appropriate template using the
following priority order:

1. **Explicit role detection** — if `role=agent IA`, always use Template 9.
2. **Keyword matching** — scan the query for template-specific keywords (see trigger
   conditions above). If multiple templates match, prefer the more specific one.
3. **Context inference** — if no keywords match but the intent is clear from context,
   select the closest template.
4. **Default** — if no template clearly applies, use Template 1 (Diagnostic stratégique)
   as the fallback, as it is the most versatile.

When combining templates (e.g., a business plan that includes a competitive analysis),
use the primary template's structure and incorporate relevant sections from secondary
templates as sub-sections.

---

## Quality checklist

Before delivering any response, verify:

- [ ] The **Cadre → Analyse → Recommandation** arc is present and coherent.
- [ ] All tables are properly formatted with aligned columns.
- [ ] Numbers are sourced or qualified as estimates ("estimé", "source : ...").
- [ ] Recommendations are **actionable** (who, what, when, expected impact).
- [ ] French terminology is used for section names and business concepts.
- [ ] The tone matches the template specification.
- [ ] No generic filler — every sentence adds information or insight.
