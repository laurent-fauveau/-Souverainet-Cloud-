# Souveraineté Cloud — Gouvernance et Conformité des Environnements Cloud

Dépôt Git du projet **Souveraineté Cloud** (La Plateforme) portant sur la gouvernance, la conformité réglementaire et l'arbitrage architectural des environnements cloud sur deux études de cas aux contraintes distinctes[cite: 1, 8].

---

## Objectif du projet et du devoir

Ce projet place l'équipe dans le rôle d'un **consultant en gouvernance numérique** intervenant sur deux missions[cite: 1] :

1. **Cas 1 — Migration vers un cloud souverain (Administration publique)** : auditer les contrats AWS et accords de traitement des données (DPA) existants, cartographier les flux et localisations des données, classifier les données selon leur sensibilité, évaluer les offres souveraines (qualification **SecNumCloud** de l'ANSSI et doctrine **« Cloud au centre »** de la DINUM), chiffrer l'analyse coût / bénéfice / risque pour plus de **50 applications critiques** (calcul fiscal, bases citoyens, paiement en ligne) avec **99,9 % de disponibilité**, pics déclaratifs et zéro coupure, puis concevoir le plan de migration par phases, l'accompagnement des équipes techniques et les KPIs post-bascule[cite: 1, 4, 5, 10].
2. **Cas 2 — Gouvernance multi-cloud (EuroTech Corporation)** : structurer la gouvernance d'un équipementier automobile européen présent dans **15 pays** sur **4 fournisseurs cloud** (données de R&D stratégiques, informations clients, données de production industrielle) en cartographiant les exigences par pays et par type de données, en définissant une politique harmonisée, un audit continu, un tableau de bord direction, les outils/coûts associés et, en option valorisée, des contrôles automatisés **Policy-as-Code** avec **Open Policy Agent (OPA)** et **Conftest** (langage **Rego**)[cite: 3, 5, 6, 8, 9, 11].

### Points d'attention méthodologiques (ce qui fait la différence)
* **Trancher et assumer le coût** de la recommandation plutôt que de conclure que « tout dépend du contexte »[cite: 10].
* **Éviter le dogmatisme** (ni rejet absolu ni dépendance aveugle au cloud américain) et appuyer chaque choix sur une démonstration[cite: 10].
* **Chiffrer chaque recommandation** (coût, délai, responsable et hypothèses d'estimation)[cite: 10].
* **Travail léger et sans conteneur** : exécutable sur tout poste (8 Go de RAM inclus) avec tableur, traitement de texte, navigateur et binaires légers OPA/Conftest pour la partie optionnelle[cite: 3].

---

## Arborescence du dépôt (`souverainete-cloud`)

```text
souverainete-cloud/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── 00-note-cadrage.md                  # Note de cadrage (2 pages, fin J1 : périmètre, méthode, équipe, jalons)
│   ├── 01-cas1-rapport-analyse.md           # Rapport d'analyse Cas 1 (audit AWS/DPA, risques, chiffrage, plan)
│   ├── 02-cas1-cahier-charges.md            # Cahier des charges technique Cas 1 (6-8 pages : specs, RGPD, PSH/RGAA)
│   ├── 03-cas1-impact-env.md                # Note d'impact environnemental Cas 1 (2 pages)
│   ├── 04-cas2-rapport-gouvernance.md       # Rapport de gouvernance multi-cloud Cas 2 (15 pays, audit, KPIs)
│   └── 05-procedure-execution.md            # Procédure d'exécution & contrôles OPA/Conftest
├── matrices/
│   ├── cartographie-flux-cas1.csv           # Cartographie des données et flux (localisation physique & logique)
│   ├── grille-audit-contrats-cas1.csv       # Grille d'audit des contrats / DPA et évaluations
│   ├── matrice-souverainete-cas2.csv        # Exigences de souveraineté par pays (15 pays) et type de données
│   └── dashboard-kpi-pilotage.csv           # Indicateurs de pilotage et modes de calcul
└── policy-as-code/                          # Partie optionnelle (OPA + Conftest)
    ├── policies/
    │   └── sovereignty.rego
    └── tests/
        ├── infra_conforme.json
        └── infra_non_conforme.json
