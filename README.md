# Iris Cloud

Projet IRIS : prédiction des catégories de fleurs.

TP 2 du cours « Cloud Computing, Docker et Déploiement » (L3 Data Science) : mise en place de l'arborescence d'un projet Data Science reproductible.

## Prérequis

- Python 3.12
- Poetry

## Installation

```bash
poetry install
```

## Arborescence

| Dossier / fichier | Rôle |
|---|---|
| data/raw | données originales, non modifiées |
| data/processed | données dérivées, régénérables |
| notebooks | exploration |
| src | code réutilisable |
| models | artefacts générés |
| tests | contrôles automatiques |
| reports | graphiques et synthèses |
| pyproject.toml | dépendances du projet |
| poetry.lock | versions exactes des dépendances |
| .gitignore | fichiers ignorés par Git |

## Données

Le jeu de données Iris est chargé depuis `sklearn.datasets.load_iris`.

## État du projet

Arborescence et environnement Poetry en place. Les scripts d'entraînement et de prédiction seront ajoutés dans `src/` lors de la suite du TP.