# Détection de Fraude Bancaire par Machine Learning

## Contexte
Détection de transactions frauduleuses sur un dataset de 284 807 transactions réelles de cartes de crédit, dont seulement 0.173% sont frauduleuses.

## Problème
Les données sont fortement déséquilibrées (492 fraudes vs 284 315 transactions normales). Sans traitement, les modèles ignorent les fraudes.

## Solution
Utilisation de SMOTE pour rééquilibrer les classes et comparaison de 3 modèles de classification.

## Résultats

| Modèle | Précision | Rappel | F1-Score | ROC-AUC |
|--------|-----------|--------|----------|---------|
| Random Forest | 84.54% | 83.67% | 84.10% | 0.9731 |
| XGBoost | 73.11% | 88.78% | 80.18% | 0.9792 |
| Régression Logistique | 5.80% | 91.84% | 10.92% | 0.9699 |

**Meilleur modèle : XGBoost (ROC-AUC = 0.9792)**

## Technologies
- Python, Scikit-learn, XGBoost, SHAP
- Imbalanced-learn (SMOTE)
- Pandas, NumPy, Matplotlib, Seaborn

## Structure