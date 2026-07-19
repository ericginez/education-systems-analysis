# Analyse des données de systèmes éducatifs

Analyse exploratoire des données **EdStats** afin d’identifier des pays
susceptibles de présenter un potentiel pour le développement international
d’une offre de formation en ligne.

Ce projet a été réalisé dans le cadre de la formation **Data Engineer
d’OpenClassrooms**.

## Contexte

Une entreprise de formation en ligne souhaite étudier les possibilités de
développement à l’international.

L’objectif est d’exploiter des données éducatives, économiques, démographiques
et numériques afin de produire une première sélection de pays pertinents.

L’analyse constitue un outil exploratoire d’aide à la décision. Elle ne
remplace pas une étude de marché complète.

## Présentation

- [Consulter la présentation de soutenance au format PDF](presentation/projet-02-analyse-systemes-educatifs.pdf)

## Objectifs

Le projet consiste à :

- explorer plusieurs jeux de données EdStats ;
- évaluer leur qualité et leur exploitabilité ;
- supprimer les colonnes inutiles et les agrégats ne représentant pas des pays ;
- sélectionner des indicateurs selon des critères métier ;
- réduire les redondances statistiques ;
- analyser les distributions des indicateurs ;
- construire un classement exploratoire des pays.

## Données analysées

Les données sources comprennent cinq fichiers :

| Fichier | Contenu |
|---|---|
| `EdStatsCountry.csv` | Référentiel des pays et territoires |
| `EdStatsCountry-Series.csv` | Métadonnées par pays et indicateur |
| `EdStatsData.csv` | Valeurs historiques et projections |
| `EdStatsFootNote.csv` | Notes associées aux observations |
| `EdStatsSeries.csv` | Dictionnaire des indicateurs |

Le fichier principal contient initialement :

| Mesure | Valeur |
|---|---:|
| Observations | 886 930 |
| Colonnes | 70 |
| Pays et agrégats | 241 |
| Indicateurs disponibles | 3 665 |
| Période disponible | 1970 à 2100 |

Les fichiers sources et les fichiers intermédiaires volumineux sont conservés
localement et exclus du dépôt Git.

## Démarche

```text
Sources EdStats
      │
      ▼
Exploration et diagnostic
      │
      ▼
Nettoyage des colonnes inutiles
      │
      ▼
Exclusion des agrégats géographiques
      │
      ▼
Sélection métier des indicateurs
      │
      ▼
Réduction de la période d’analyse
      │
      ▼
Matrice de corrélation de Pearson
      │
      ▼
Sélection de neuf indicateurs
      │
      ▼
Classement des pays par indicateur
```

## Période retenue

Les années analysées sont espacées de cinq ans :

```text
1970, 1975, 1980, 1985, 1990, 1995, 2000,
2005, 2010, 2015, 2020, 2025, 2030 et 2035
```

Cette période combine des observations historiques et des projections.

## Indicateurs finaux

Après la sélection métier et l’analyse des corrélations, neuf indicateurs sont
conservés :

| Code |
|---|
| `IT.NET.USER.P2` |
| `NY.GNP.PCAP.CD` |
| `BAR.SEC.ICMP.1519.ZS` |
| `BAR.SEC.ICMP.2024.ZS` |
| `BAR.SEC.SCHL.2024` |
| `BAR.TER.ICMP.1519.ZS` |
| `BAR.TER.ICMP.2024.ZS` |
| `PRJ.POP.1519.3.MF` |
| `PRJ.POP.1519.4.MF` |

Ils couvrent notamment :

- l’utilisation d’Internet ;
- le niveau économique ;
- le parcours scolaire secondaire ;
- le parcours dans l’enseignement supérieur ;
- les projections démographiques des populations visées.

## Construction du classement

Pour chaque indicateur :

1. la valeur maximale disponible est calculée pour chaque pays ;
2. les pays sont classés par ordre décroissant ;
3. les cinq premiers pays sont retenus ;
4. leur fréquence d’apparition dans les neuf classements est calculée.

Le classement synthétique comporte :

| Mesure | Valeur |
|---|---:|
| Indicateurs | 9 |
| Pays retenus par indicateur | 5 |
| Lignes de classement | 45 |

## Résultats

La **Slovénie** apparaît dans trois classements, soit la fréquence la plus
élevée.

Les pays suivants apparaissent deux fois :

- Australie ;
- Bermudes ;
- Botswana ;
- Chine ;
- Corée du Sud ;
- Cuba ;
- Inde ;
- Islande ;
- Norvège ;
- République tchèque.

Ces résultats constituent une présélection. Les territoires de petite taille,
comme les Bermudes, doivent être interprétés avec prudence dans une perspective
commerciale.

## Limites

L’approche présente plusieurs limites :

- la valeur maximale est calculée sur l’ensemble de la période ;
- les observations historiques et les projections sont combinées ;
- les indicateurs ne sont pas normalisés dans un score global ;
- tous les indicateurs ont implicitement le même poids ;
- les données manquantes peuvent influencer les classements ;
- les critères linguistiques, concurrentiels et réglementaires ne sont pas
  intégrés ;
- la taille réelle du marché et le pouvoir d’achat ne sont pas évalués
  directement.

## Organisation du dépôt

```text
.
├── data/
│   └── processed/
│       ├── classement-pays.csv
│       ├── correlation-pearson.csv
│       ├── donnees-analyse.csv
│       ├── frequence-pays.csv
│       ├── indicateurs-selectionnes.csv
│       └── top-5-pays-par-indicateur.csv
├── docs/
│   └── methodologie.md
├── presentation/
│   └── projet-02-analyse-systemes-educatifs.pdf
├── analyse-systemes-educatifs.ipynb
├── poetry.lock
├── pyproject.toml
├── .gitattributes
├── .gitignore
└── README.md
```

## Fichiers principaux

- [`analyse-systemes-educatifs.ipynb`](analyse-systemes-educatifs.ipynb) :
  analyse complète et visualisations ;
- [`docs/methodologie.md`](docs/methodologie.md) :
  description détaillée de la méthodologie ;
- [`data/processed/top-5-pays-par-indicateur.csv`](data/processed/top-5-pays-par-indicateur.csv) :
  cinq premiers pays par indicateur ;
- [`data/processed/frequence-pays.csv`](data/processed/frequence-pays.csv) :
  nombre d’apparitions de chaque pays ;
- [`data/processed/correlation-pearson.csv`](data/processed/correlation-pearson.csv) :
  matrice de corrélation.

## Installation

Le projet utilise **Poetry**.

```powershell
poetry install
```

Lancer ensuite Jupyter Lab :

```powershell
poetry run jupyter lab
```

Puis ouvrir :

```text
analyse-systemes-educatifs.ipynb
```

Le notebook publié contient les résultats et les visualisations enregistrés.

Sa réexécution complète nécessite les données EdStats brutes conservées
localement dans `local_data/`.

## Technologies

- Python ;
- pandas ;
- NumPy ;
- Matplotlib ;
- Seaborn ;
- Jupyter Notebook ;
- Poetry ;
- Git ;
- GitHub.
