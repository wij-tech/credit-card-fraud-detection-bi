# Évaluation du modèle de détection de fraude

## 1. Présentation

Cette documentation décrit la démarche d'évaluation du modèle de Machine Learning développé dans le cadre du projet Credit Card Fraud Detection & BI Dashboard.

L'objectif est d'évaluer la capacité du modèle K-Nearest Neighbors (KNN) à distinguer les transactions normales des transactions frauduleuses.

## 2. Problématique

Le dataset contient 284 807 transactions, dont seulement 492 sont frauduleuses.

Cette distribution présente un fort déséquilibre entre les deux classes :

- Classe 0 : transactions normales.
- Classe 1 : transactions frauduleuses.

Dans ce contexte, l'Accuracy seule ne constitue pas un indicateur suffisant pour mesurer la qualité du modèle.

## 3. Algorithme utilisé : K-Nearest Neighbors

Le projet utilise l'algorithme K-Nearest Neighbors (KNN), une méthode de classification supervisée.

Le principe consiste à déterminer la classe d'une transaction en fonction des classes de ses plus proches voisins dans l'espace des caractéristiques.

Le paramètre `n_neighbors` définit le nombre de voisins pris en compte dans la classification.

La valeur initiale étudiée dans le notebook est :

- `n_neighbors = 5`
- `algorithm = ball_tree`

D'autres valeurs de K sont également explorées dans le notebook : 3, 5 et 7.

## 4. Préparation des données

La démarche de préparation comprend :

1. Exploration et compréhension du dataset.
2. Séparation des variables explicatives et de la variable cible `Class`.
3. Séparation des données d'entraînement et de test.
4. Normalisation des variables avec `StandardScaler`.
5. Traitement du déséquilibre des classes avec SMOTE sur les données d'entraînement.

La normalisation est particulièrement importante pour KNN, car cet algorithme repose sur des mesures de distance.

SMOTE permet de générer des exemples synthétiques de la classe minoritaire afin de réduire le déséquilibre dans les données d'entraînement.

**Précaution méthodologique :** la séparation Train/Test doit être réalisée avant la normalisation et SMOTE. Les paramètres du scaler doivent être appris uniquement sur Train, et SMOTE ne doit jamais être appliqué aux données de test.

## 5. Indicateurs d'évaluation

Les indicateurs suivants sont retenus :

### Accuracy

Mesure la proportion globale de prédictions correctes.

### Precision

Mesure la proportion de transactions réellement frauduleuses parmi celles prédites comme frauduleuses.

### Recall

Mesure la proportion de fraudes réellement détectées par le modèle.

### F1-score

Combine Precision et Recall dans une mesure unique.

### Matrice de confusion

Permet d'analyser :

- True Positives : fraudes correctement détectées.
- True Negatives : transactions normales correctement identifiées.
- False Positives : transactions normales signalées à tort comme frauduleuses.
- False Negatives : fraudes non détectées.

## 6. Comparaison des modèles

Plusieurs valeurs du paramètre K peuvent être étudiées afin d'observer leur influence sur les performances du modèle.

Les valeurs initialement explorées sont :

| Paramètre K | Accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|
| 3 | À mesurer | À mesurer | À mesurer | À mesurer |
| 5 | À mesurer | À mesurer | À mesurer | À mesurer |
| 7 | À mesurer | À mesurer | À mesurer | À mesurer |

Les résultats définitifs seront renseignés après validation expérimentale.

## 7. Limites de l'approche

- Le fort déséquilibre des classes rend la classification difficile.
- KNN peut devenir coûteux en calcul sur des volumes importants.
- Le choix de K influence les résultats.
- Les faux positifs et les faux négatifs représentent des risques différents dans un contexte bancaire.
- Une bonne Accuracy ne garantit pas une bonne détection des fraudes.

## 8. Perspectives d'amélioration

- Optimiser les hyperparamètres avec une validation croisée.
- Comparer KNN avec Random Forest et Logistic Regression.
- Étudier d'autres méthodes de gestion du déséquilibre.
- Comparer Precision, Recall et F1-score pour la classe frauduleuse.
- Évaluer le coût métier des erreurs de classification.

## 9. État de l'évaluation

Les résultats définitifs ne sont pas encore validés. Cette documentation présente la méthodologie d'évaluation prévue et
