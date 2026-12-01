# Analyse du marché de l'emploi dans la tech

**Groupe 24 — Marché de l'emploi tech**  
**Réalisé par : Haytham Boukbir et Mehdi Bouregba**

## Présentation

Ce projet analyse les salaires dans les métiers de la Data Science et de la tech à partir du jeu de données **Data Science Job Salaries**. L'objectif est d'étudier les différences de rémunération selon le niveau d'expérience, le poste, le pays de résidence et le mode de travail, puis de formuler des recommandations utiles à la négociation salariale.

## Questions étudiées

1. Comment le salaire évolue-t-il selon le niveau d'expérience ?
2. Quels sont les postes les mieux rémunérés ?
3. Comment les salaires varient-ils selon le pays et le mode de travail ?
4. Quelles recommandations peut-on proposer à un candidat qui négocie son salaire ?

## Structure du dépôt

```text
analyse-emploi-tech/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md
├── notebooks/
│   └── analyse_emploi_tech.ipynb
├── figures/
│   └── .gitkeep
└── reports/
    └── .gitkeep
```

- `notebooks/` : notebook Jupyter contenant l'analyse complète.
- `data/` : emplacement du fichier CSV source (non inclus dans ce dépôt).
- `figures/` : graphiques générés lors de l'exécution du notebook.
- `reports/` : emplacement prévu pour le rapport final PDF.

## Installation

Cloner le dépôt, puis installer les dépendances :

```bash
git clone <URL_DU_DEPOT>
cd analyse-emploi-tech
python -m venv .venv
```

Activer l'environnement virtuel :

```bash
# Windows PowerShell
.venv\\Scripts\\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

Installer les bibliothèques :

```bash
pip install -r requirements.txt
```

## Données

Télécharger le fichier `ds_salaries.csv` depuis Kaggle :

https://www.kaggle.com/datasets/ruchi798/data-science-job-salaries

Placer le fichier dans le dossier `data/`. Le notebook recherche le fichier dans `data/ds_salaries.csv` ou à la racine du projet.

## Exécution

Lancer Jupyter depuis la racine du projet :

```bash
jupyter notebook
```

Ouvrir `notebooks/analyse_emploi_tech.ipynb`, puis choisir **Kernel → Restart & Run All**.

Le notebook génère automatiquement les graphiques dans `figures/` ainsi que le fichier `resultats.json` à la racine du projet.

## Méthodes utilisées

- Exploration et contrôle de la qualité des données.
- Nettoyage des colonnes et traitement des doublons selon les choix méthodologiques documentés dans le notebook.
- Statistiques descriptives : moyenne, médiane, quartiles et dispersion.
- Détection exploratoire des valeurs extrêmes avec la règle de l'IQR.
- Tests statistiques non paramétriques de Kruskal-Wallis lorsque SciPy est disponible.
- Visualisations avec Matplotlib et Seaborn.

## Limites

Les résultats dépendent du jeu de données Kaggle utilisé. Les salaires sont comparés en USD, sans ajustement du coût de la vie ni des impôts. Les différences observées ne démontrent pas une relation de causalité.
