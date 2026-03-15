# Pilotage & performance — Tableaux de bord et indicateurs stratégiques

Dernière mise à jour : mars 2026

---

## Cadre de référence

Le pilotage stratégique repose sur un corpus théorique solide développé au cours des dernières décennies. Les trois cadres fondateurs qui structurent la discipline sont :

- **Kaplan & Norton (1992)** — Balanced Scorecard (tableau de bord prospectif). Robert S. Kaplan et David P. Norton ont révolutionné la mesure de la performance en proposant un cadre qui dépasse la seule dimension financière. Leur article fondateur dans la Harvard Business Review, "The Balanced Scorecard — Measures That Drive Performance", puis leurs ouvrages successifs (1996, 2001, 2004, 2006) ont établi un standard mondial pour le pilotage stratégique.

- **Drucker, Peter (1954, 1964, 1973)** — Management par objectifs (MBO). Peter Drucker est le premier à formaliser l'idée que la performance d'une organisation doit être pilotée par des objectifs clairs, mesurables et déclinés à tous les niveaux. Son concept de MBO (Management by Objectives) a posé les bases de tous les systèmes de pilotage modernes, y compris les OKRs.

- **Doerr, John (2018)** — Measure What Matters: OKRs. John Doerr, investisseur emblématique de la Silicon Valley, a popularisé le framework OKR (Objectives and Key Results) initialement développé par Andy Grove chez Intel dans les années 1970. Son ouvrage de 2018 a démocratisé les OKRs bien au-delà du secteur tech.

Ces trois approches sont complémentaires : Drucker fournit la philosophie (piloter par les objectifs), Kaplan & Norton proposent un cadre multi-dimensionnel (les 4 axes), et Doerr offre une méthodologie agile d'exécution (les OKRs).

---

## 1. KPIs — Indicateurs clés de performance

### 1.1 Définition

Un KPI (Key Performance Indicator), ou indicateur clé de performance, est une mesure quantifiable utilisée pour évaluer le succès d'une organisation, d'un département, d'un projet ou d'un individu dans l'atteinte de ses objectifs. Le terme "clé" est fondamental : il ne s'agit pas de tout mesurer, mais de sélectionner les quelques indicateurs qui reflètent véritablement la santé et la trajectoire de l'activité.

Un bon KPI répond à la question : "Comment savons-nous si nous progressons vers notre objectif ?"

### 1.2 Typologie des KPIs

#### Indicateurs avancés (leading) vs retardés (lagging)

| Type | Définition | Exemples | Rôle |
|------|-----------|----------|------|
| **Leading (avancé)** | Mesure une action ou un état qui prédit un résultat futur | Nombre de prospects qualifiés, heures de formation, taux de complétion des sprints | Permettent d'anticiper et d'agir avant que le résultat ne se matérialise |
| **Lagging (retardé)** | Mesure un résultat qui s'est déjà produit | Chiffre d'affaires, marge nette, taux de rétention annuel | Confirment si les objectifs ont été atteints, mais trop tard pour agir |

Un système de pilotage performant combine toujours des indicateurs leading et lagging. Les indicateurs lagging confirment la direction ; les indicateurs leading permettent de corriger la trajectoire.

#### Indicateurs quantitatifs vs qualitatifs

- **Quantitatifs** : exprimés en valeur numérique (montant, pourcentage, ratio, durée). Exemples : CA mensuel (€), taux de conversion (%), délai moyen de livraison (jours).
- **Qualitatifs** : expriment une appréciation ou un niveau de satisfaction, souvent issus d'enquêtes ou d'évaluations. Exemples : NPS (Net Promoter Score), eNPS (Employee Net Promoter Score), score de satisfaction client (CSAT).

Même les indicateurs qualitatifs doivent être quantifiés (échelle de Likert, score numérique) pour permettre le suivi dans le temps.

#### Indicateurs d'efficacité vs d'efficience

- **Efficacité** : mesure l'atteinte du résultat souhaité (faire les bonnes choses). Exemple : taux de conversion des leads en clients.
- **Efficience** : mesure l'optimisation des ressources utilisées pour atteindre le résultat (bien faire les choses). Exemple : coût d'acquisition client (CAC).

### 1.3 KPIs par fonction — Détail complet

#### Commercial

| KPI | Formule / Définition | Fréquence | Benchmark France PME | Benchmark France ETI/GE |
|-----|----------------------|-----------|----------------------|------------------------|
| **Chiffre d'affaires (CA)** | Somme des ventes HT sur la période | Mensuel | Variable selon secteur | Variable selon secteur |
| **Nombre de clients actifs** | Clients ayant acheté au moins une fois sur la période | Mensuel | — | — |
| **Panier moyen** | CA / Nombre de transactions | Mensuel | Secteur-dépendant | Secteur-dépendant |
| **Taux de conversion** | Nombre de ventes / Nombre d'opportunités × 100 | Mensuel | 15-25% (B2B) ; 1-3% (e-commerce B2C) | 20-30% (B2B) |
| **Coût d'acquisition client (CAC)** | Dépenses marketing + commerciales / Nombre de nouveaux clients | Mensuel | Secteur-dépendant | Secteur-dépendant |
| **Lifetime Value (LTV)** | Panier moyen × Fréquence d'achat × Durée de vie client | Trimestriel | LTV/CAC > 3 = bon | LTV/CAC > 3 = bon |
| **Ratio LTV/CAC** | LTV / CAC | Trimestriel | > 3 | > 3 |
| **Taux de rétention client** | (Clients fin de période - Nouveaux clients) / Clients début de période × 100 | Mensuel | > 80% (B2B SaaS) ; > 30% (e-commerce) | > 90% (B2B SaaS) |
| **Taux de churn** | 1 - Taux de rétention | Mensuel | < 5% mensuel (SaaS) | < 2% mensuel (SaaS) |
| **Net Revenue Retention (NRR)** | (MRR début + expansion - contraction - churn) / MRR début × 100 | Mensuel | > 100% = bon ; > 120% = excellent | > 110% |
| **Pipeline commercial** | Valeur totale des opportunités en cours, pondérée par probabilité | Hebdomadaire | 3-4× objectif de CA = pipeline sain | 3× objectif |
| **Durée du cycle de vente** | Nombre moyen de jours entre premier contact et signature | Mensuel | 30-90 jours (B2B PME) | 90-180 jours (B2B GE) |
| **Taux de closing** | Nombre de deals gagnés / Nombre total de deals × 100 | Mensuel | 20-30% | 15-25% |
| **Revenu récurrent mensuel (MRR)** | Somme des abonnements mensuels actifs | Mensuel | Modèles SaaS | Modèles SaaS |
| **Revenu récurrent annuel (ARR)** | MRR × 12 | Trimestriel | Modèles SaaS | Modèles SaaS |

#### Marketing

| KPI | Formule / Définition | Fréquence | Benchmark |
|-----|----------------------|-----------|-----------|
| **Trafic web** | Nombre de visiteurs uniques sur le site | Mensuel | Secteur-dépendant |
| **Trafic par canal** | Répartition : organique, payant, social, referral, direct, email | Mensuel | Organique > 40% = bonne maturité SEO |
| **Nombre de leads** | Contacts qualifiés générés sur la période | Mensuel | — |
| **MQL (Marketing Qualified Leads)** | Leads ayant atteint un score de qualification marketing | Mensuel | Taux de conversion lead → MQL : 20-30% |
| **SQL (Sales Qualified Leads)** | Leads acceptés et qualifiés par l'équipe commerciale | Mensuel | Taux MQL → SQL : 30-50% |
| **Coût par lead (CPL)** | Dépenses marketing / Nombre de leads | Mensuel | 20-200€ (B2B France) |
| **Coût par MQL** | Dépenses marketing / Nombre de MQL | Mensuel | 50-500€ (B2B France) |
| **ROI marketing** | (Revenu attribué au marketing - Coût marketing) / Coût marketing × 100 | Trimestriel | > 500% = excellent |
| **Taux de conversion par canal** | Conversions / Visiteurs par canal × 100 | Mensuel | — |
| **Taux d'engagement social media** | (Likes + commentaires + partages) / Impressions × 100 | Mensuel | > 3% = bon (LinkedIn) |
| **Taux d'ouverture emailing** | Emails ouverts / Emails envoyés × 100 | Par campagne | 20-30% (B2B France) |
| **Taux de clic emailing** | Clics / Emails envoyés × 100 | Par campagne | 2-5% (B2B France) |
| **Score de notoriété (brand awareness)** | Mesure par enquête ou social listening | Trimestriel | — |

#### Finance

| KPI | Formule / Définition | Fréquence | Commentaire |
|-----|----------------------|-----------|-------------|
| **Chiffre d'affaires HT** | Total des ventes hors taxes | Mensuel | Indicateur de base |
| **Marge brute** | (CA - Coût des ventes) / CA × 100 | Mensuel | > 50% pour services ; > 30% pour industrie |
| **Marge nette** | Résultat net / CA × 100 | Mensuel | > 10% = bonne santé |
| **EBITDA** | Résultat d'exploitation + dotations aux amortissements et provisions | Mensuel | Proxy de la capacité bénéficiaire opérationnelle |
| **Marge d'EBITDA** | EBITDA / CA × 100 | Mensuel | 15-25% = médiane pour PME rentable |
| **BFR (Besoin en Fonds de Roulement)** | Stocks + Créances clients - Dettes fournisseurs | Mensuel | BFR < 0 = modèle vertueux |
| **Variation de BFR** | BFR(t) - BFR(t-1) | Mensuel | Augmentation = consomme du cash |
| **Trésorerie nette** | Disponibilités - Dettes financières court terme | Hebdomadaire | Toujours positive |
| **DSO (Days Sales Outstanding)** | (Créances clients / CA) × 365 | Mensuel | 40-60 jours en France (LME: max 60j) |
| **DPO (Days Payable Outstanding)** | (Dettes fournisseurs / Achats) × 365 | Mensuel | 45-60 jours en France |
| **DIO (Days Inventory Outstanding)** | (Stocks / Coût des ventes) × 365 | Mensuel | Secteur-dépendant |
| **Cash conversion cycle** | DSO + DIO - DPO | Mensuel | Plus court = mieux |
| **Free cash flow** | Cash flow opérationnel - CAPEX | Mensuel | Positif = capacité d'investissement |
| **Burn rate** | Dépenses mensuelles nettes de trésorerie | Mensuel | Startups : runway > 18 mois = confort |
| **Runway** | Trésorerie / Burn rate mensuel | Mensuel | > 12 mois = acceptable ; > 18 mois = confortable |
| **ROE (Return on Equity)** | Résultat net / Capitaux propres × 100 | Annuel | > 15% = bon |
| **ROA (Return on Assets)** | Résultat net / Total actifs × 100 | Annuel | Secteur-dépendant |
| **Ratio d'endettement** | Dettes financières / Capitaux propres | Annuel | < 1 = sain |

#### Ressources humaines

| KPI | Formule / Définition | Fréquence | Benchmark France |
|-----|----------------------|-----------|-----------------|
| **Turnover (taux de rotation)** | Nombre de départs / Effectif moyen × 100 | Annuel | 10-15% (moyenne France 2025) |
| **Turnover volontaire** | Démissions / Effectif moyen × 100 | Annuel | < 10% = bon |
| **Taux d'absentéisme** | Jours d'absence / Jours travaillés théoriques × 100 | Mensuel | 5-6% (moyenne France) |
| **eNPS (Employee Net Promoter Score)** | % Promoteurs (9-10) - % Détracteurs (0-6) | Trimestriel | > 20 = bon ; > 40 = excellent |
| **Score d'engagement** | Mesuré par enquête (Gallup Q12, par exemple) | Semestriel | 33% engagés (moyenne mondiale Gallup) |
| **Coût par embauche** | Coûts de recrutement / Nombre de recrutements | Par recrutement | 3-8K€ (PME France) ; 10-20K€ (cadres) |
| **Time-to-hire** | Jours entre ouverture du poste et acceptation de l'offre | Par recrutement | 30-45 jours (PME) ; 45-90 jours (cadres) |
| **Taux d'acceptation des offres** | Offres acceptées / Offres émises × 100 | Par recrutement | > 80% = bon |
| **Taux de rétention à 1 an** | Collaborateurs encore présents 12 mois après embauche / Total embauchés × 100 | Annuel | > 80% = bon |
| **Ratio formation** | Heures de formation / Effectif | Annuel | Obligation légale : 1% masse salariale |
| **Masse salariale / CA** | Masse salariale totale (chargée) / CA × 100 | Mensuel | 20-40% selon secteur |
| **Taux de mobilité interne** | Mobilités internes / Postes pourvus × 100 | Annuel | > 20% = bon |
| **Diversité** | % femmes dans le management, index d'égalité professionnelle | Annuel | Index Pénicaud ≥ 75/100 obligatoire |

#### Opérations

| KPI | Formule / Définition | Fréquence | Benchmark |
|-----|----------------------|-----------|-----------|
| **Taux de service** | Commandes livrées conformes et à temps / Total commandes × 100 | Mensuel | > 95% = bon ; > 98% = excellent |
| **Délai de livraison moyen** | Somme des délais / Nombre de livraisons | Mensuel | Secteur-dépendant |
| **OTIF (On Time In Full)** | Livraisons complètes et à l'heure / Total livraisons × 100 | Mensuel | > 95% |
| **Taux de non-conformité** | Produits non conformes / Total produits × 100 | Mensuel | < 1% = bon |
| **Taux de retour** | Retours / Expéditions × 100 | Mensuel | < 5% (e-commerce) |
| **OEE (Overall Equipment Effectiveness)** | Disponibilité × Performance × Qualité | Journalier (industrie) | > 85% = world class |
| **Lead time de production** | Durée entre réception de la commande et livraison | Mensuel | — |
| **Coût unitaire de production** | Coûts de production / Unités produites | Mensuel | — |
| **Taux de satisfaction client (CSAT)** | Score moyen de satisfaction (échelle 1-5 ou 1-10) | Mensuel | > 4/5 ou > 8/10 = bon |
| **NPS (Net Promoter Score)** | % Promoteurs - % Détracteurs | Trimestriel | > 30 = bon ; > 50 = excellent |
| **Temps de résolution moyen (support)** | Temps moyen de résolution des tickets | Hebdomadaire | < 24h = bon (B2B) |
| **First Contact Resolution** | Tickets résolus au premier contact / Total tickets × 100 | Mensuel | > 70% = bon |

### 1.4 Règles de conception d'un bon KPI — Méthode SMART

Chaque KPI doit satisfaire les cinq critères SMART, initialement formalisés par George T. Doran en 1981 dans son article "There's a S.M.A.R.T. Way to Write Management's Goals and Objectives" :

| Critère | Signification | Question à se poser | Exemple mauvais | Exemple bon |
|---------|--------------|---------------------|-----------------|-------------|
| **S — Specific (Spécifique)** | L'indicateur est clairement défini, sans ambiguïté | Que mesure-t-on exactement ? | "Améliorer les ventes" | "Augmenter le MRR de 15%" |
| **M — Measurable (Mesurable)** | L'indicateur est quantifiable et la méthode de calcul est définie | Comment le mesure-t-on ? Quelle source de données ? | "Meilleure satisfaction" | "Atteindre un NPS de 45" |
| **A — Achievable (Atteignable)** | L'objectif est ambitieux mais réaliste compte tenu des ressources et du contexte | Est-ce réaliste avec nos moyens actuels ? | "Tripler le CA en 1 mois" | "Croître de 30% sur l'année" |
| **R — Relevant (Pertinent)** | L'indicateur est aligné avec les objectifs stratégiques | Pourquoi cet indicateur est-il important ? | "Nombre de likes sur Facebook" (si B2B industriel) | "Nombre de SQL générés" |
| **T — Time-bound (Temporel)** | L'indicateur est associé à une échéance ou une périodicité | Quand voulons-nous atteindre cet objectif ? | "Un jour" | "D'ici fin Q2 2026" |

#### Bonnes pratiques supplémentaires pour la conception de KPIs

1. **Limiter le nombre** : 5 à 7 KPIs par niveau (direction, département, équipe). Au-delà, l'attention se dilue et aucun indicateur n'est réellement suivi.

2. **Définir le propriétaire** : chaque KPI doit avoir un responsable identifié qui est redevable de sa trajectoire (accountable).

3. **Documenter la fiche KPI** : pour chaque indicateur, rédiger une fiche contenant : nom, définition précise, formule de calcul, source de données, fréquence de mesure, responsable, cible, seuils d'alerte.

4. **Distinguer KPIs de diagnostic et KPIs de pilotage** : les KPIs de pilotage sont suivis activement et déclenchent des actions. Les KPIs de diagnostic sont disponibles pour investigation en cas de déviation.

5. **Réviser périodiquement** : les KPIs doivent évoluer avec la stratégie. Une revue annuelle des indicateurs est indispensable.

---

## 2. OKRs (Objectives & Key Results)

### 2.1 Origine et principe

Le framework OKR a été créé par Andy Grove (CEO d'Intel) dans les années 1970 sous le nom d'iMBO (Intel Management by Objectives). John Doerr, alors jeune ingénieur chez Intel, a appris la méthode de Grove et l'a ensuite introduite chez Google en 1999. Il a formalisé l'approche dans son ouvrage de référence "Measure What Matters" (2018).

Le principe est simple : chaque objectif est composé de :
- **1 Objectif (O)** : qualitatif, inspirant, ambitieux, limité dans le temps
- **3 à 5 Key Results (KR)** : quantitatifs, mesurables, vérifiables, qui permettent de savoir si l'objectif est atteint

### 2.2 Structure détaillée

#### L'Objectif (O)

Un bon objectif OKR est :
- **Qualitatif** : il ne contient pas de chiffres (les chiffres sont dans les KR)
- **Inspirant** : il donne envie de se lever le matin
- **Ambitieux** : il pousse l'organisation hors de sa zone de confort (stretch goals)
- **Actionnable** : l'équipe a les moyens d'agir dessus
- **Limité dans le temps** : généralement un trimestre

Exemples de bons objectifs :
- "Devenir la référence incontournable sur le marché français des PME"
- "Transformer radicalement l'expérience d'onboarding de nos clients"
- "Bâtir une culture d'excellence commerciale"

Exemples de mauvais objectifs :
- "Augmenter le CA de 20%" (c'est un KR, pas un O)
- "Continuer à bien travailler" (pas ambitieux, pas actionnable)
- "Devenir le leader mondial" (trop vaste, pas réaliste sur un trimestre)

#### Les Key Results (KR)

Un bon Key Result est :
- **Quantitatif** : il contient un chiffre précis
- **Mesurable** : on peut le vérifier objectivement (pas d'ambiguïté)
- **Ambitieux mais pas impossible** : un KR atteint à 0.6-0.7 signifie qu'il était bien calibré
- **Spécifique** : il décrit un résultat, pas une activité (pas de "lancer X", mais "atteindre Y")
- **Limité à 3-5 par objectif** : au-delà, la focalisation se perd

### 2.3 Scoring (0.0 – 1.0)

Le système de scoring OKR utilise une échelle de 0.0 à 1.0 :

| Score | Interprétation | Code couleur |
|-------|---------------|--------------|
| 0.0 – 0.3 | Échec significatif — le KR n'a quasiment pas progressé | Rouge |
| 0.4 – 0.6 | Progrès réels mais insuffisants — des obstacles n'ont pas été surmontés | Orange |
| **0.6 – 0.7** | **Sweet spot — l'objectif était bien calibré (ambitieux et atteint en grande partie)** | **Vert** |
| 0.8 – 1.0 | Objectif atteint ou dépassé — mais était-il assez ambitieux ? | Vert (ou bleu) |

Le score moyen d'un Objectif est la moyenne des scores de ses Key Results. Un score moyen de 0.6-0.7 sur l'ensemble des OKRs est le signe d'une organisation qui se fixe des objectifs suffisamment ambitieux (stretch goals) tout en progressant significativement.

### 2.4 Cadence trimestrielle

La cadence standard des OKRs est trimestrielle, alignée sur le rythme naturel des entreprises :

| Moment | Action | Durée |
|--------|--------|-------|
| **Semaine -2 à -1 (avant le trimestre)** | Définition des OKRs : brainstorming, alignement, finalisation | 1-2 semaines |
| **Semaine 1** | Kick-off trimestriel : présentation des OKRs à toute l'organisation | 1 demi-journée |
| **Semaines 1-13** | Exécution : check-ins hebdomadaires, mise à jour des KR | Continu |
| **Semaine 6-7 (mi-trimestre)** | Mid-quarter review : évaluation à mi-parcours, ajustements si nécessaire | 1-2 heures |
| **Semaine 13** | Scoring : évaluation finale de chaque KR (0.0-1.0) | 1 heure |
| **Semaine 13** | Rétrospective : qu'avons-nous appris ? Qu'allons-nous changer ? | 1-2 heures |

### 2.5 Alignement (Company → Team → Individual)

L'alignement des OKRs se fait en cascade, mais pas de manière strictement top-down :

- **OKRs d'entreprise (Company OKRs)** : 3-5 objectifs définis par la direction, validés en COMEX. Ce sont les priorités stratégiques du trimestre.
- **OKRs d'équipe (Team OKRs)** : chaque équipe définit 2-4 objectifs qui contribuent aux OKRs d'entreprise. Environ 60% sont alignés top-down, 40% sont bottom-up (initiatives propres).
- **OKRs individuels (Individual OKRs)** : optionnels et controversés. Google les utilise ; d'autres organisations préfèrent rester au niveau équipe pour favoriser la collaboration.

### 2.6 Exemples par fonction

#### Direction générale
**Objectif** : Accélérer notre conquête du marché français des PME
- KR1 : Passer de 120 à 200 clients PME actifs
- KR2 : Atteindre un ARR de 2,5M€ (vs 1,8M€ actuel)
- KR3 : Obtenir un NPS clients PME > 50

#### Équipe commerciale
**Objectif** : Construire une machine commerciale scalable et prédictible
- KR1 : Atteindre un taux de conversion pipeline → client de 25%
- KR2 : Réduire le cycle de vente moyen de 60 à 40 jours
- KR3 : Chaque commercial génère au minimum 30K€ de nouveau MRR par mois
- KR4 : Mettre en place un playbook commercial utilisé par 100% de l'équipe

#### Équipe produit
**Objectif** : Livrer une expérience produit qui fidélise dès la première utilisation
- KR1 : Atteindre un taux d'activation (setup complet) de 80% sous 48h
- KR2 : Réduire le taux de churn produit de 8% à 4% par mois
- KR3 : Score de satisfaction produit (CSAT) > 4.5/5

### 2.7 Erreurs fréquentes

1. **Confondre OKRs et KPIs** : les KPIs mesurent la santé courante (health metrics) ; les OKRs fixent les priorités de changement. Un KPI devient un OKR uniquement s'il est en dessous de sa cible et qu'une action spécifique est nécessaire.

2. **Trop d'OKRs** : au-delà de 3-5 objectifs par niveau, il n'y a plus de priorisation. Le but est de forcer des choix.

3. **KRs binaires** : "Lancer la nouvelle fonctionnalité" est un livrable (output), pas un résultat (outcome). Un bon KR mesure l'impact : "La nouvelle fonctionnalité est utilisée par 40% des clients actifs".

4. **Pas de stretch** : si tous les OKRs sont atteints à 1.0, les objectifs n'étaient pas assez ambitieux. L'organisation ne se dépasse pas.

5. **Lier les OKRs à la rémunération** : cela tue l'ambition. Les collaborateurs fixeront des objectifs faciles pour garantir leur bonus. Google et la plupart des praticiens recommandent explicitement de ne pas lier OKRs et rémunération variable.

6. **Set & forget** : définir les OKRs puis ne plus les regarder jusqu'à la fin du trimestre. Les check-ins hebdomadaires sont essentiels.

7. **Confondre alignement et cascade** : l'alignement ne signifie pas que les OKRs d'équipe sont simplement la décomposition des OKRs d'entreprise. Les équipes doivent avoir la latitude de proposer leurs propres objectifs (bottom-up).

---

## 3. Balanced Scorecard (Kaplan & Norton, 1992)

### 3.1 Principe fondateur

Le Balanced Scorecard (BSC), ou tableau de bord prospectif en français, a été introduit par Robert S. Kaplan (professeur à Harvard Business School) et David P. Norton (consultant) dans un article de la Harvard Business Review en 1992. Leur constat de départ : les entreprises pilotent exclusivement par les indicateurs financiers, qui sont des indicateurs retardés (lagging). Cette vision dans le rétroviseur ne permet pas d'anticiper la performance future.

Le BSC propose de compléter les indicateurs financiers par trois autres axes qui sont les déterminants (drivers) de la performance financière future.

### 3.2 Les 4 axes détaillés

#### Axe 1 — Financier : "Que devons-nous apporter à nos actionnaires ?"

Cet axe mesure la performance économique et financière de l'entreprise. Il reste l'aboutissement des trois autres axes.

Indicateurs typiques :
- **Rentabilité** : ROE, ROA, ROCE (Return on Capital Employed), marge nette, marge d'EBITDA
- **Croissance du CA** : taux de croissance YoY, CA par segment/produit/géographie
- **Productivité** : CA par employé, coût unitaire de production, ratio charges/CA
- **Création de valeur** : EVA (Economic Value Added), free cash flow, valeur boursière (pour les cotées)
- **Gestion du risque** : ratio d'endettement, couverture des intérêts, liquidité

#### Axe 2 — Client : "Que devons-nous apporter à nos clients ?"

Cet axe mesure la capacité de l'entreprise à satisfaire et fidéliser ses clients, qui est le moteur de la performance financière.

Indicateurs typiques :
- **Satisfaction** : CSAT, NPS, taux de réclamation
- **Fidélisation** : taux de rétention, taux de churn, durée de vie client
- **Acquisition** : nombre de nouveaux clients, part de marché, taux de pénétration
- **Rentabilité client** : LTV, LTV/CAC, profitabilité par segment
- **Proposition de valeur** : prix relatif, délai de livraison, qualité perçue, image de marque

#### Axe 3 — Processus internes : "Dans quels processus devons-nous exceller ?"

Cet axe identifie les processus critiques dans lesquels l'entreprise doit exceller pour satisfaire ses clients et ses actionnaires.

Quatre familles de processus (Kaplan & Norton, 2004) :
- **Processus de gestion des opérations** : production, livraison, service après-vente (efficacité, coût, qualité, délai)
- **Processus de gestion des clients** : sélection, acquisition, rétention, développement de la relation
- **Processus d'innovation** : identification des opportunités, R&D, design, lancement (time-to-market, taux de succès des lancements)
- **Processus réglementaires et sociaux** : environnement, santé/sécurité, emploi, communauté (conformité, empreinte carbone)

#### Axe 4 — Apprentissage et croissance : "Comment maintenir notre capacité à changer et à nous améliorer ?"

Cet axe est le fondement de toute la stratégie. Il mesure la capacité de l'organisation à évoluer.

Trois catégories de capital immatériel :
- **Capital humain** : compétences, formation, engagement, rétention des talents clés
- **Capital informationnel** : systèmes d'information, bases de données, infrastructures technologiques, qualité des données
- **Capital organisationnel** : culture, leadership, alignement, travail en équipe, gestion du changement

### 3.3 Carte stratégique (Strategy Map)

La carte stratégique est l'innovation majeure apportée par Kaplan & Norton dans leur ouvrage de 2004 "Strategy Maps". Elle représente visuellement les relations cause-effet entre les objectifs des 4 axes.

Principe : lire la carte de bas en haut
1. L'**apprentissage et la croissance** (compétences, technologies, culture) permettent d'améliorer...
2. Les **processus internes** (opérations, innovation, relation client), qui permettent de créer de la valeur pour...
3. Les **clients** (satisfaction, fidélisation, acquisition), ce qui se traduit par...
4. Des **résultats financiers** supérieurs (rentabilité, croissance, productivité)

Chaque objectif stratégique est positionné sur la carte et relié aux objectifs dont il dépend ou qu'il influence. La carte stratégique est un outil de communication puissant : elle montre à chaque collaborateur comment sa contribution s'inscrit dans la stratégie globale.

### 3.4 Cascade d'objectifs

Le BSC se décline à chaque niveau de l'organisation :
- **BSC d'entreprise** : 15-20 objectifs stratégiques, validé par le COMEX
- **BSC de division/département** : 10-15 objectifs, alignés avec le BSC d'entreprise
- **BSC d'équipe** : 8-10 objectifs, contribution spécifique de l'équipe
- **Objectifs individuels** : 3-5 objectifs alignés avec le BSC d'équipe

---

## 4. Tableaux de bord stratégiques

### 4.1 Types de tableaux de bord

#### Tableau de bord stratégique (direction générale)

- **Audience** : COMEX, conseil d'administration, actionnaires
- **Fréquence** : mensuelle (données), trimestrielle (revue approfondie)
- **Contenu** : KPIs stratégiques (5-10 indicateurs maximum), tendances, comparaison vs objectifs, comparaison vs N-1, alertes
- **Format** : synthèse sur 1-2 pages, graphiques d'évolution, codes couleur (vert/orange/rouge)

#### Tableau de bord opérationnel (managers)

- **Audience** : directeurs de département, managers d'équipe
- **Fréquence** : hebdomadaire ou quotidienne
- **Contenu** : KPIs opérationnels de la fonction (10-15 indicateurs), suivi des actions, pipeline, productivité
- **Format** : dashboard interactif, possibilité de drill-down

#### Tableau de bord projet (chef de projet)

- **Audience** : chef de projet, sponsors, parties prenantes
- **Fréquence** : selon les jalons (hebdomadaire en phase active)
- **Contenu** : avancement (% complétion, respect du planning), budget (consommé vs prévisionnel), risques (matrice probabilité × impact), décisions à prendre
- **Format** : rapport de 1-2 pages, diagramme de Gantt simplifié, feux tricolores

### 4.2 Conception d'un tableau de bord

#### Étape 1 : Définir l'objectif et l'audience

Avant tout indicateur, répondre à : "Qui va lire ce tableau de bord, et quelle décision doit-il pouvoir prendre ?" Un tableau de bord n'est pas un rapport — c'est un outil de décision.

#### Étape 2 : Sélectionner les indicateurs

Règle des 5-7 : un tableau de bord ne doit contenir que 5 à 7 indicateurs clés. Si un indicateur n'influence aucune décision, il ne doit pas figurer sur le tableau de bord (mais peut rester disponible en drill-down).

#### Étape 3 : Définir les seuils d'alerte

| Couleur | Signification | Critère type |
|---------|--------------|--------------|
| **Vert** | Performance conforme ou supérieure à l'objectif | KPI ≥ 90% de la cible |
| **Orange** | Alerte — déviation modérée nécessitant attention | KPI entre 70% et 90% de la cible |
| **Rouge** | Critique — déviation significative nécessitant action immédiate | KPI < 70% de la cible |

Les seuils doivent être définis pour chaque indicateur et validés avec le responsable.

#### Étape 4 : Choisir la visualisation appropriée

| Type de donnée | Visualisation recommandée |
|---------------|--------------------------|
| Évolution dans le temps | Graphique en courbe (line chart) |
| Comparaison entre catégories | Graphique en barres (bar chart) |
| Répartition / composition | Graphique en camembert ou barres empilées |
| Progression vers un objectif | Jauge ou barre de progression |
| État (bon/alerte/critique) | Feu tricolore ou icône |
| Données géographiques | Carte (map) |
| Corrélation entre 2 variables | Nuage de points (scatter plot) |

#### Étape 5 : Automatiser la collecte

La valeur d'un tableau de bord est inversement proportionnelle au temps nécessaire pour le mettre à jour. L'idéal est une mise à jour automatique depuis les systèmes sources (CRM, ERP, SIRH, outils de facturation).

### 4.3 Template type — Tableau de bord stratégique mensuel

Structure recommandée pour un tableau de bord de direction :

1. **En-tête** : période, date de production, responsable
2. **Synthèse exécutive** : 3-5 lignes résumant la situation et les points d'attention
3. **Vue d'ensemble** : les 5-7 KPIs stratégiques avec valeur actuelle, cible, tendance et feu tricolore
4. **Détail par axe** (si BSC) ou par priorité stratégique :
   - Graphique d'évolution sur 12 mois glissants
   - Commentaire du responsable (2-3 lignes max)
   - Actions correctives si feu orange ou rouge
5. **Points de décision** : questions soumises au COMEX
6. **Prochaines échéances** : jalons clés du mois suivant

---

## 5. Revue stratégique

### 5.1 Types de revues

#### Revue mensuelle — Suivi des KPIs

- **Durée** : 1-2 heures
- **Participants** : COMEX + directeurs de département
- **Objectif** : valider la trajectoire, identifier les alertes, décider des actions correctives
- **Ordre du jour type** :
  1. Revue des KPIs stratégiques (15 min) — le DAF ou le responsable du pilotage présente la synthèse
  2. Focus sur les indicateurs en alerte (orange/rouge) (30 min) — chaque responsable explique la déviation et propose un plan d'action
  3. Points d'arbitrage (15 min) — décisions nécessitant le COMEX
  4. Tour de table rapide (10 min) — signaux faibles, préoccupations
  5. Actions et prochaines étapes (5 min)

#### Revue trimestrielle — OKRs et ajustements stratégiques

- **Durée** : demi-journée (3-4 heures)
- **Participants** : COMEX élargi (+ N-1 si nécessaire)
- **Objectif** : évaluer les OKRs du trimestre écoulé, définir les OKRs du trimestre suivant, ajuster la stratégie si nécessaire
- **Ordre du jour type** :
  1. Rétrospective du trimestre (30 min) : scoring des OKRs, analyse des succès et échecs
  2. Analyse de l'environnement (20 min) : marché, concurrence, réglementation
  3. Revue des initiatives stratégiques (45 min) : avancement des projets structurants
  4. Définition des OKRs Q+1 (60 min) : brainstorming, priorisation, alignement
  5. Arbitrages budgétaires (30 min) : réallocation de ressources si nécessaire
  6. Plan de communication interne (15 min)

#### Revue annuelle — Plan stratégique

- **Durée** : 1-2 jours (souvent en séminaire)
- **Participants** : COMEX + conseil d'administration (le cas échéant)
- **Objectif** : bilan de l'année, actualisation de la vision et du plan stratégique à 3-5 ans, budget prévisionnel N+1
- **Ordre du jour type** :
  1. Bilan de l'année : performance financière, OKRs, réalisations majeures
  2. Analyse stratégique : PESTEL, forces concurrentielles, tendances de marché
  3. Actualisation de la vision et des axes stratégiques
  4. Plan d'action N+1 : priorités, projets structurants, OKRs annuels
  5. Budget prévisionnel : revenus, charges, investissements, cash flow
  6. Plan de développement des compétences et de l'organisation

### 5.2 Bonnes pratiques pour les revues stratégiques

1. **Préparer en amont** : les données doivent être disponibles 48h avant la réunion. Pas de découverte en séance.
2. **Focaliser sur les écarts** : ne pas passer 80% du temps sur les indicateurs au vert. Le temps de discussion doit être proportionnel au niveau d'alerte.
3. **Décider et attribuer** : chaque point de discussion doit déboucher sur une décision ou une action, avec un responsable et une échéance.
4. **Documenter** : compte-rendu diffusé sous 24h avec décisions, actions, responsables et échéances.
5. **Rythme régulier** : la discipline de la revue est aussi importante que son contenu. Les revues annulées ou reportées envoient un signal négatif sur l'importance du pilotage.

---

## 6. Outils de pilotage

### 6.1 Catégories d'outils

Le choix de l'outil de pilotage dépend de la taille de l'organisation, de sa maturité digitale et de ses besoins spécifiques.

#### Tableurs (Excel, Google Sheets)

- **Pour qui** : TPE, startups early-stage, équipes de moins de 10 personnes
- **Avantages** : gratuit ou quasi-gratuit, flexible, pas de courbe d'apprentissage, formules personnalisables
- **Limites** : pas de temps réel, risque d'erreurs (formules cassées, données obsolètes), pas de collaboration simultanée efficace (sauf Google Sheets), pas de contrôle d'accès granulaire
- **Usage recommandé** : prototypage de tableaux de bord, modèles financiers, analyses ad hoc

#### Outils de gestion de projets et OKRs (Notion, Monday, Asana, Trello, ClickUp)

- **Pour qui** : startups, PME, équipes agiles
- **Avantages** : collaboration en temps réel, templates disponibles, intégrations (Slack, email, CRM), accessibilité mobile
- **Limites** : visualisation BI limitée, nécessitent un effort de structuration initial, coût par utilisateur
- **Usage recommandé** : suivi des OKRs, gestion de projets, tableaux de bord opérationnels

#### Outils de Business Intelligence (Power BI, Tableau, Looker, Metabase)

- **Pour qui** : PME matures, ETI, grandes entreprises
- **Avantages** : connexion aux sources de données (BDD, ERP, CRM), visualisations avancées, drill-down, temps réel, partage de dashboards
- **Limites** : courbe d'apprentissage, coût de licence (sauf Metabase open-source), nécessitent des données structurées
- **Usage recommandé** : tableaux de bord stratégiques et opérationnels, reporting automatisé, analyse de données

#### ERP (SAP, Oracle, Sage, Cegid)

- **Pour qui** : ETI, grandes entreprises, entreprises industrielles
- **Avantages** : source unique de vérité (single source of truth), données intégrées (finance, production, RH, achats), conformité réglementaire
- **Limites** : coût élevé, mise en œuvre longue (6-24 mois), rigidité, nécessitent des ressources IT dédiées
- **Usage recommandé** : pilotage financier et opérationnel intégré, conformité

### 6.2 Critères de choix selon la taille de l'entreprise

| Taille | Outil principal | Outil secondaire | Budget annuel indicatif |
|--------|----------------|-----------------|------------------------|
| **TPE (< 10 personnes)** | Google Sheets / Excel | Notion ou Trello | 0 – 500€ |
| **Startup (10-50 personnes)** | Notion / Monday + Sheets | Power BI / Metabase | 2 000 – 10 000€ |
| **PME (50-250 personnes)** | Power BI / Tableau + ERP léger | Notion / Monday pour OKRs | 10 000 – 50 000€ |
| **ETI (250-5 000 personnes)** | ERP (Sage, Cegid, SAP) + BI | Outils OKR dédiés | 50 000 – 500 000€ |
| **Grande entreprise (> 5 000)** | SAP / Oracle + Tableau / Power BI | Solutions sur mesure | > 500 000€ |

### 6.3 Recommandations pour le choix d'outil

1. **Commencer simple** : un bon tableau de bord sur Google Sheets vaut mieux qu'un outil BI sophistiqué que personne n'utilise.
2. **Adopter progressivement** : monter en gamme quand le tableur devient un frein (trop de données, trop d'utilisateurs, besoin de temps réel).
3. **Privilégier l'adoption** : l'outil le plus performant est celui que les équipes utilisent réellement. L'ergonomie et la facilité d'utilisation sont des critères majeurs.
4. **Intégrer les sources** : un bon outil de pilotage se connecte directement aux systèmes opérationnels (CRM, facturation, SIRH) pour éviter la saisie manuelle.
5. **Séparer données et visualisation** : idéalement, les données sont centralisées dans un data warehouse et les outils de BI se connectent à cette source unique.

---

## Mots-clés

KPI, indicateur clé de performance, OKR, objectives and key results, balanced scorecard, tableau de bord prospectif, tableau de bord stratégique, tableau de bord opérationnel, pilotage, performance, leading indicator, lagging indicator, SMART, carte stratégique, strategy map, revue stratégique, Kaplan Norton, Doerr, Drucker, management par objectifs, MBO, stretch goal, scoring OKR, cascade d'objectifs, dashboard, feu tricolore, seuil d'alerte, business intelligence, Power BI, Tableau, Looker, ERP, marge brute, EBITDA, BFR, DSO, DPO, CAC, LTV, NPS, eNPS, taux de conversion, churn, MRR, ARR, burn rate, runway, ROE, ROA, OTIF, taux de service, turnover, absentéisme, time-to-hire.

---

## Renvois

- → `analyse-strategique.md` : pour les cadres d'analyse (SWOT, PESTEL, Porter) qui alimentent la définition des objectifs stratégiques
- → `business-model.md` : pour la modélisation économique (Business Model Canvas, Lean Canvas) dont les KPIs mesurent l'exécution
- → `financement.md` : pour les indicateurs financiers spécifiques aux startups (burn rate, runway, unit economics) et les métriques attendues par les investisseurs à chaque stade
- → `innovation.md` : pour les métriques d'innovation (innovation accounting, vanity metrics vs actionable metrics) et le lien avec les OKRs d'innovation
- → `organisation.md` : pour les structures de gouvernance (COMEX, CODIR) qui portent les revues stratégiques et la conduite du changement nécessaire à l'adoption des OKRs
- → `frameworks-index.md` : pour la vue d'ensemble de tous les cadres stratégiques référencés
