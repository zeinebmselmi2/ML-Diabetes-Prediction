# 🩺 Prédiction du Diabète — Pima Indians Diabetes

## 📌 Description du projet
Projet Machine Learning End-to-End réalisé dans le cadre du module ML/DL.
Objectif : prédire si une patiente est diabétique (1) ou non (0) à partir
de mesures médicales, en utilisant le dataset Pima Indians Diabetes (UCI/Kaggle).

---

## 📊 Dataset
- **Source** : UCI Machine Learning Repository / Kaggle
- **Lien** : https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database
- **Taille** : 768 lignes × 9 colonnes
- **Variable cible** : `Outcome` (0 = non diabétique, 1 = diabétique)
- **Features** : Pregnancies, Glucose, BloodPressure, SkinThickness,
  Insulin, BMI, DiabetesPedigreeFunction, Age

---

## 🔬 Démarche ML

### 1. Analyse Exploratoire (EDA)
- Statistiques descriptives (.describe, .head)
- Distribution de chaque variable (histogrammes)
- Matrice de corrélation avec la variable cible

### 2. Prétraitement
- Remplacement des 0 biologiquement impossibles par NaN
- **Traitement des outliers** : méthode IQR (Interquartile Range Capping)
- **Imputation des valeurs manquantes** : KNN Imputer
  - Choix du K optimal par courbes R² et MSE (K de 1 à 20)
- Visualisation avant/après chaque traitement

### 3. Modélisation
- Split 80% Train / 20% Test (stratifié)
- Normalisation : StandardScaler
- Comparaison automatique avec **LazyPredict** (+30 modèles)
- Sélection des 3 meilleurs modèles

### 4. Évaluation
| Métrique | Type |
|---|---|
| Accuracy, Precision, Recall, F1-Score | Classification |
| RMSE, MAE, R² | Régression |
| Matrice de confusion | Visualisation |

---

## 🏆 Résultats

| Modèle | Accuracy | F1-Score |
|---|---|---|
| **Random Forest** | **0.7987** | **0.7216** |
| Gradient Boosting | 0.7792 | 0.7001 |
| Logistic Regression | 0.7532 | 0.6677 |

✅ **Meilleur modèle : Random Forest**

---

## 📁 Structure du dépôt
