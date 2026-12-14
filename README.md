# TP1_MachineLearning

TP 1 de Machine Learning — **Régression : prédire le prix d'un logement**.

## Contenu

- [`TP1_Regression_prix_immobilier.ipynb`](TP1_Regression_prix_immobilier.ipynb) : le notebook du TP.
  - Exploration du jeu de données *California Housing* (scikit-learn)
  - Séparation train / test, descente de gradient codée à la main
  - Métriques de régression (MAE, RMSE, R²) et baseline
  - Normalisation et pipelines, régression linéaire / Ridge
  - Arbres de décision, forêt aléatoire, sur-apprentissage, validation croisée
  - Mini-projet : prévision de la demande de vélos en libre-service (*Bike Sharing*, UCI)

## Installation

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook TP1_Regression_prix_immobilier.ipynb
```

Les jeux de données sont téléchargés automatiquement au premier lancement et mis en cache dans `data/` (dossier ignoré par git).
