# DataProfiling Studio

Plateforme d'exploration préliminaire des données et d'évaluation comparative de modèles de Machine Learning.

> **Statut : en cours de cadrage (cahier des charges v1.0, non validé).**

## Principe directeur

La plateforme ne remplace pas le Data Scientist : elle présente les données, oriente le choix du modèle et de ses (hyper)paramètres, et laisse la décision finale à l'utilisateur. Elle ne sélectionne pas automatiquement le meilleur modèle et n'optimise pas automatiquement les hyperparamètres.

## Fonctionnalités prévues

Parcours guidé : Import → Profil → Exploration statistique → Cible → Exploration par modèle → Évaluation comparative → Influence des paramètres → Diagnostic → Export.

- Import CSV / Excel, détection des types
- Qualité et structure des données (manquants, doublons, alertes)
- Distributions, corrélations, valeurs aberrantes
- Analyse de la variable cible (déséquilibre, association, fuites)
- Quatre modèles intégrés : régression linéaire, régression polynomiale, KNN, arbre de décision
- Validation croisée sans fuite de données (Pipeline) et modèle de référence (baseline)
- Courbes de validation et d'apprentissage, cartes de chaleur 2D
- Diagnostic : points d'attention explicables, issus de règles paramétrables
- Export du rapport PDF, des graphiques et des statistiques

## Stack technique

Python · Streamlit · pandas · NumPy · SciPy · statsmodels · scikit-learn · Plotly · Pydantic · joblib · pytest · ruff · mypy

## Installation

```bash
git clone https://github.com/<votre-compte>/dataprofiling_studio.git
cd dataprofiling_studio

python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate

pip install -r requirements.txt
pip install -e .
```

## Lancement

```bash
streamlit run src/dataprofiling_studio/app/main.py
```

## Tests et qualité du code

```bash
pytest --cov
ruff check .
mypy src
```

## Structure du projet

```
src/dataprofiling_studio/
    core/        ingestion, typage, profilage, statistiques, cible, diagnostics
    models/      registre de modèles, pipelines, évaluation, hyperparamètres
    viz/         graphiques Plotly / Matplotlib
    reporting/   rapport PDF et exports
    services/    cache, sessions, tâches asynchrones, journal des essais
    schemas/     contrats d'échange (Pydantic)
    i18n/        traductions FR / EN
    app/         interface Streamlit (pages, composants, état)
config/          paramètres et règles de diagnostic
tests/           unitaires, intégration, non-fuite, performance
docs/            documentation
```

La couche de traitement (`core/`, `models/`, `viz/`) est indépendante de l'interface, afin de pouvoir migrer ultérieurement vers FastAPI + front dédié.

## Workflow Git

- `main` : version stable, uniquement des versions livrées
- `develop` : branche d'intégration
- `feature/<nom>` : une branche par fonctionnalité, créée depuis `develop` et fusionnée via pull request

## Feuille de route

| Jalon | Contenu |
|-------|---------|
| J1 | Cahier des charges validé, choix techniques arrêtés |
| J2 | MVP : import, profilage, exploration statistique et cible |
| J3 | Exploration par modèle et évaluation comparative |
| J4 | Influence des paramètres, diagnostic et export (bêta) |
| J5 | Recette, version 1.0 |

## Licence

À définir.