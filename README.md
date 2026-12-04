# Prévision des ventes d'un supermarché

Prévoir, pour chaque produit et chaque magasin, les quantités vendues jour par jour. Bien estimer la demande permet de commander juste : moins de ruptures, moins de gaspillage sur les produits frais.

Projet réalisé en Python (Pandas, Scikit-learn, Matplotlib) sur Google Colab.

## Données

Compétition Kaggle [Corporación Favorita Grocery Sales Forecasting](https://www.kaggle.com/c/favorita-grocery-sales-forecasting) : ventes journalières d'une chaîne de supermarchés en Équateur (125 millions de lignes), avec les caractéristiques des produits et des magasins, les promotions, les jours fériés et le prix du pétrole.

Les fichiers CSV ne sont pas inclus dans ce dépôt (plusieurs Go) : ils se téléchargent sur la page Kaggle.

Périmètre retenu : magasins 1 et 2 (Quito), année 2017. Le fichier de ventes est lu par blocs d'un million de lignes et filtré à la lecture pour tenir dans la mémoire de Colab.

## Démarche

1. **Exploration** de chaque table et des valeurs manquantes.
2. **Fusion** des tables et **nettoyage** : retours produits (ventes négatives) ramenés à 0, prix du pétrole complété par la dernière valeur connue.
3. **Variables de calendrier** : mois, jour, jour de la semaine, week-end, jour férié.
4. **Variables de retard** par produit et par magasin : ventes à J-7 et J-14, moyenne des 7 jours précédents.
   Le fichier source ne contient pas les jours sans vente, donc un `shift()` aurait reculé de 7 lignes au lieu de 7 jours. Les retards sont calculés par jointure sur la date décalée.
5. **Variable écartée** : le nombre de transactions du jour, qui n'est pas connu au moment de la prévision (fuite de données).
6. **Découpage temporel** : apprentissage du 2 janvier au 18 juillet 2017, test sur les 28 derniers jours (19 juillet au 15 août).
7. **Deux références sans apprentissage**, puis un **Random Forest** entraîné sur `log(1 + ventes)`.

## Résultats

Période de test : 115 700 lignes produit × magasin × jour. Erreurs en unités vendues par ligne.

| Modèle | MAE | RMSE |
|---|---|---|
| Référence : ventes J-7 | 3,47 | 7,79 |
| Référence : moyenne 7 jours | 2,81 | 7,20 |
| **Random Forest** | **2,52** | **6,39** |

Le Random Forest réduit l'erreur moyenne d'environ 10 % et la RMSE d'environ 11 % par rapport à la meilleure référence.

![Ventes réelles et prévues par jour](figures/reel_vs_predit.png)

La moyenne des 7 derniers jours porte l'essentiel de l'information (environ 86 % de l'importance totale), devant les ventes à J-14 et J-7, la sous-catégorie du produit et le jour de la semaine.

![Importance des variables](figures/importance_variables.png)

## Limites

- Le modèle **sous-estime le volume total d'environ 12 %** sur la période de test (les références de 6 à 8 %). L'apprentissage sur le logarithme tire les prédictions vers les valeurs médianes, et les jours sans vente sont absents du fichier source. Ce biais devrait être corrigé avant tout usage pour des commandes.
- Deux magasins et une seule année : les résultats ne se généralisent pas directement aux 54 magasins.

## Pistes d'amélioration

- Reconstruire la grille complète produit × magasin × jour avec des zéros.
- Tester LightGBM avec une perte Poisson ou Tweedie, adaptée aux données de ventes.
- Régler les hyperparamètres par validation croisée temporelle.
- Étendre à tous les magasins.

## Lancer le notebook

1. Télécharger les CSV depuis Kaggle et les placer dans un dossier Google Drive.
2. Ouvrir `Analyse_predictive_ventes.ipynb` dans Google Colab et adapter la variable `base_path`.
3. Exécuter les cellules dans l'ordre. La lecture du fichier de ventes prend quelques minutes, l'entraînement du Random Forest environ 4 minutes.

## Autrice

Delphine Toviegbe, ingénieure Data Science. [LinkedIn](https://www.linkedin.com/in/delphine-toviegbe)
