# Méthodologie

## Objectif

Cette analyse vise à identifier des pays susceptibles de présenter un potentiel
pour le développement international d’une offre de formation en ligne.

Elle exploite les données EdStats relatives aux systèmes éducatifs, à la
démographie, au niveau économique et à l’accès à Internet.

## Sources

Les cinq fichiers sources sont :

- `EdStatsCountry.csv` : référentiel des pays et territoires ;
- `EdStatsCountry-Series.csv` : métadonnées par pays et indicateur ;
- `EdStatsData.csv` : valeurs historiques et projections ;
- `EdStatsFootNote.csv` : notes associées aux observations ;
- `EdStatsSeries.csv` : dictionnaire des indicateurs.

Le fichier principal contient initialement :

| Mesure | Valeur |
|---|---:|
| Lignes | 886 930 |
| Colonnes | 70 |
| Pays et agrégats | 241 |
| Indicateurs disponibles | 3 665 |

## 1. Exploration des données

Chaque source est analysée afin d’identifier :

- sa structure ;
- ses dimensions ;
- ses types de données ;
- ses valeurs manquantes ;
- ses colonnes vides ;
- ses doublons ;
- la nature de ses identifiants.

## 2. Nettoyage initial

Les colonnes entièrement vides sont supprimées.

Les agrégats géographiques, économiques ou régionaux qui ne représentent pas
des pays sont également exclus du périmètre.

Le fichier principal passe ainsi de :

| Étape | Nombre de lignes |
|---|---:|
| Données initiales | 886 930 |
| Après exclusion des agrégats | 795 305 |

## 3. Sélection métier des indicateurs

Les indicateurs sont sélectionnés selon leur pertinence pour une offre de
formation en ligne.

Les principales dimensions étudiées sont :

- l’accès et l’utilisation d’Internet ;
- le niveau économique ;
- la scolarisation secondaire ;
- la scolarisation supérieure ;
- le niveau d’instruction ;
- les projections démographiques des classes d’âge visées.

## 4. Réduction temporelle

Les années retenues sont espacées de cinq ans :

- 1970 ;
- 1975 ;
- 1980 ;
- 1985 ;
- 1990 ;
- 1995 ;
- 2000 ;
- 2005 ;
- 2010 ;
- 2015 ;
- 2020 ;
- 2025 ;
- 2030 ;
- 2035.

Cette sélection combine des données historiques et des projections.

## 5. Analyse des corrélations

Une matrice de corrélation de Pearson est calculée afin d’identifier les
indicateurs fortement redondants.

La matrice initiale porte sur seize indicateurs.

Après analyse des corrélations et application des critères métier, neuf
indicateurs sont conservés :

| Code | Dimension |
|---|---|
| `IT.NET.USER.P2` | Utilisateurs d’Internet |
| `NY.GNP.PCAP.CD` | Revenu national brut par habitant |
| `BAR.SEC.ICMP.1519.ZS` | Secondaire incomplet, 15–19 ans |
| `BAR.SEC.ICMP.2024.ZS` | Secondaire incomplet, 20–24 ans |
| `BAR.SEC.SCHL.2024` | Durée de scolarisation secondaire |
| `BAR.TER.ICMP.1519.ZS` | Supérieur incomplet, 15–19 ans |
| `BAR.TER.ICMP.2024.ZS` | Supérieur incomplet, 20–24 ans |
| `PRJ.POP.1519.3.MF` | Projection démographique, 15–19 ans |
| `PRJ.POP.1519.4.MF` | Projection démographique, 15–19 ans |

## 6. Construction du classement

Pour chaque couple pays-indicateur, la méthode calcule la valeur maximale
observée parmi les années sélectionnées.

Les étapes sont les suivantes :

1. calcul de la valeur maximale par pays et par indicateur ;
2. classement décroissant des pays ;
3. sélection des cinq premières positions ;
4. regroupement des neuf classements ;
5. comptage du nombre d’apparitions de chaque pays.

Le résultat contient :

| Mesure | Valeur |
|---|---:|
| Indicateurs | 9 |
| Pays retenus par indicateur | 5 |
| Lignes du classement | 45 |

## 7. Résultats

La Slovénie présente la fréquence d’apparition la plus élevée :

| Pays | Nombre d’apparitions |
|---|---:|
| Slovénie | 3 |
| Australie | 2 |
| Bermudes | 2 |
| Botswana | 2 |
| Chine | 2 |
| Corée du Sud | 2 |
| Cuba | 2 |
| Inde | 2 |
| Islande | 2 |
| Norvège | 2 |
| République tchèque | 2 |

Les autres pays apparaissent une seule fois dans les différents classements.

Ces résultats constituent une présélection exploratoire et non une décision
définitive d’implantation.

## 8. Fichiers produits

Le dossier `data/processed` contient :

| Fichier | Contenu |
|---|---|
| `indicateurs-selectionnes.csv` | Liste initiale des indicateurs sélectionnés |
| `correlation-pearson.csv` | Matrice de corrélation de Pearson |
| `donnees-analyse.csv` | Données des neuf indicateurs retenus |
| `classement-pays.csv` | Données enrichies avec la valeur maximale |
| `top-5-pays-par-indicateur.csv` | Cinq premiers pays de chaque indicateur |
| `frequence-pays.csv` | Nombre d’apparitions par pays |

## 9. Limites

La méthode présente plusieurs limites :

- la valeur maximale est calculée sur l’ensemble de la période ;
- les années historiques et les projections sont utilisées conjointement ;
- les indicateurs ne sont pas normalisés dans un score unique ;
- tous les indicateurs ont implicitement le même poids ;
- les données manquantes peuvent affecter certains classements ;
- les territoires de petite taille ne sont pas exclus ;
- les dimensions linguistiques, réglementaires et concurrentielles ne sont pas
  intégrées ;
- le potentiel commercial réel n’est pas évalué.

Une étude complémentaire devrait intégrer :

- la taille réelle du marché ;
- le pouvoir d’achat ;
- la couverture numérique récente ;
- les langues utilisées ;
- la concurrence locale ;
- la réglementation de la formation ;
- le coût d’acquisition des apprenants ;
- les habitudes de paiement en ligne.
