# Credit Card Fraud Detection & BI Dashboard

Projet d'analyse de données et de détection des transactions bancaires frauduleuses combinant Machine Learning avec Python et Business Intelligence avec Power BI.

## Présentation du projet

La fraude bancaire représente un enjeu important pour les établissements financiers. L'identification des transactions suspectes nécessite l'analyse de volumes importants de données et la capacité à détecter des comportements inhabituels.

Ce projet vise à explorer les données de transactions bancaires, à développer un modèle de classification basé sur l'algorithme **K-Nearest Neighbors (KNN)** et à exploiter les données à travers un tableau de bord Power BI.

## Objectifs

- Explorer et analyser un jeu de données de transactions bancaires.
- Identifier les caractéristiques associées aux transactions frauduleuses.
- Étudier le déséquilibre entre les transactions normales et frauduleuses.
- Développer un modèle de détection basé sur KNN.
- Appliquer des techniques de prétraitement et de rééquilibrage des données.
- Évaluer les performances du modèle.
- Concevoir un tableau de bord décisionnel avec Power BI.

## Jeu de données

Le projet utilise le fichier `creditcard.csv`.

**Caractéristiques du dataset :**

| Indicateur | Valeur |
|---|---:|
| Nombre de transactions | 284 807 |
| Nombre de variables | 31 |
| Transactions normales | 284 315 |
| Transactions frauduleuses | 492 |
| Taux de fraude | 0,173 % |
| Valeurs manquantes | 0 |

La variable cible est `Class` :

- `0` : transaction normale.
- `1` : transaction frauduleuse.

Le dataset présente un fort déséquilibre entre les deux classes, ce qui constitue l'un des principaux défis du projet.

Le fichier de données n'est pas inclus dans ce dépôt GitHub en raison de sa taille. Sa source et ses conditions de réutilisation devront être précisées dans la documentation.

## Technologies utilisées

| Domaine | Technologies |
|---|---|
| Langage | Python |
| Manipulation des données | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Classification | K-Nearest Neighbors (KNN) |
| Rééquilibrage | SMOTE |
| Normalisation | StandardScaler |
| Visualisation Python | Matplotlib, Seaborn |
| Business Intelligence | Microsoft Power BI |
| Environnement | Jupyter Notebook |

## Méthodologie

Le projet s'articule autour des étapes suivantes :

1. **Exploration des données :** analyse de la structure du dataset, des variables et de la distribution des classes.
2. **Préparation des données :** séparation des variables explicatives et de la variable cible.
3. **Prétraitement :** normalisation des variables numériques.
4. **Gestion du déséquilibre :** utilisation de SMOTE sur les données d'entraînement.
5. **Modélisation :** développement d'un modèle K-Nearest Neighbors.
6. **Évaluation :** analyse des performances à l'aide de la matrice de confusion, de la précision, du rappel et du F1-score.
7. **Visualisation décisionnelle :** exploitation des données dans Power BI.

*La méthodologie et les résultats définitifs seront documentés après validation du notebook.*

## Tableau de bord Power BI

Un rapport Power BI accompagne le travail de Machine Learning afin de proposer une approche complémentaire orientée analyse et visualisation des données.

Le fichier `.pbix` n'est pas actuellement hébergé dans ce dépôt. Des captures d'écran du tableau de bord seront ajoutées dans le dossier `screenshots/`.

## Structure du projet

```text
credit-card-fraud-detection-bi/
│
├── notebooks/
│   └── fraud_detection_knn.ipynb
│
├── powerbi/
│   └── README.md
│
├── screenshots/
│
├── docs/
│
├── .gitignore
├── README.md
└── requirements.txt
```

## Installation et utilisation

### 1. Cloner le dépôt

```bash
git clone https://github.com/wij-tech/credit-card-fraud-detection-bi.git
cd credit-card-fraud-detection-bi
```

### 2. Créer un environnement virtuel

```bash
python -m venv .venv
```

Activation sous Windows :

```bash
.venv\Scripts\activate
```

### 3. Installer les dépendances

```bash
pip install -r requirements.txt
```

### 4. Préparer les données

Placer le fichier `creditcard.csv` dans le dossier local `local-data/`.

Ce fichier n'est pas versionné sur GitHub.

### 5. Lancer le notebook

```bash
jupyter notebook
```

Ouvrir ensuite `notebooks/fraud_detection_knn.ipynb`.

## Limites et perspectives

- Améliorer la détection des transactions frauduleuses.
- Comparer KNN avec d'autres algorithmes de classification.
- Optimiser les hyperparamètres du modèle.
- Évaluer les performances sur des données fortement déséquilibrées.
- Améliorer les indicateurs du tableau de bord Power BI.
- Documenter les résultats et les limites du modèle.

## Contexte du projet

Projet académique réalisé dans le domaine de la Data Analysis, du Machine Learning et de la Business Intelligence.

**Axes de compétences :** Data Analytics · Machine Learning · Classification · Business Intelligence · Decision Support Systems.
