# Analyse Boston Housing

**Maryem Belouaar** · Science des données II · Institut Grasset  
Enseignant : Fernando Ribeiro Trovão

## Objectif

Explorer les données de quartiers de Boston, décrire la cible `medv`, étudier les corrélations et visualiser la régression entre `rm` et `medv`.

## Contenu

- `tp_boston.ipynb` : analyse en six cellules de code.
- `BostonHousing.csv` : données utilisées pour les sorties enregistrées.
- `requirements.txt` : dépendances Python.
- `resultats/` : graphiques issus du notebook.
- `SOURCES.md` : provenance des données et références.

## Données et provenance

Le fichier `BostonHousing.csv` provient du dossier `Python/` de l’archive `Python.zip` du cours. Il contient 506 observations et 14 colonnes. Il a été comparé octet par octet au CSV utilisé pour exécuter le notebook : les deux fichiers sont identiques. Les résultats enregistrés correspondent donc au fichier du cours. Les références sont détaillées dans `SOURCES.md`.

## Installation et exécution sous Windows

Installer Python 3, VS Code et les extensions Microsoft Python et Jupyter. Extraire le dossier, l’ouvrir dans VS Code et exécuter dans son terminal :

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Ouvrir `tp_boston.ipynb`, sélectionner `.venv` comme noyau, puis exécuter les cellules dans l’ordre. Le CSV doit se trouver dans le même dossier que le notebook. Python 3.12 a été utilisé pour les vérifications.

## Organisation du notebook

| Cellule | Traitement | Ce qu’il faut montrer |
| --- | --- | --- |
| 1 | Importer les bibliothèques ; afficher les graphiques dans le notebook | NumPy calcul numérique, pandas données, matplotlib et seaborn graphiques |
| 2 | `pd.read_csv()` puis `head()` | Lire le CSV dans `boston` et afficher les cinq premières lignes |
| 3 | `isnull().sum()` | Compter les valeurs manquantes de chaque colonne |
| 4 | `boston['medv'].describe()` | Décrire uniquement la cible : effectif, moyenne, écart type, minimum, quartiles, maximum |
| 5 | `corr().round(2)` puis `heatmap()` | Matrice des corrélations linéaires de Pearson, arrondies à deux décimales pour l’affichage |
| 6 | Sous-ensemble `rm`, `medv`, puis `lmplot()` | Nuage de points, droite ajustée et intervalle de confiance |

`np` est importé conformément à l’énoncé mais n’est pas directement utilisé dans les cinq cellules suivantes. `plt.show()` affiche le graphique et `tight_layout()` ajuste les marges. Le notebook ne demande ni séparation apprentissage/test ni mesure de performance d’un modèle prédictif.

## Résultats de la copie incluse

- **506 lignes et 14 colonnes**, aucune valeur manquante détectée.
- Une ligne correspond à un quartier/secteur statistique, une colonne à une variable.
- `rm` : nombre moyen de pièces par logement dans le quartier.
- `medv` : valeur médiane des logements occupés par leur propriétaire, en **milliers de dollars historiques**, cible étudiée.

| Statistique de `medv` | Valeur |
| --- | ---: |
| Effectif | 506 |
| Moyenne | 22,533 |
| Écart type | 9,197 |
| Minimum | 5 |
| Premier quartile (25 %) | 17,025 |
| Médiane (50 %) | 21,2 |
| Troisième quartile (75 %) | 25 |
| Maximum | 50 |

Une moyenne de 22,533 correspond à environ 22 533 dollars dans les unités historiques du jeu de données. Ce sont des statistiques des valeurs médianes des quartiers, pas des prix individuels ni des estimations actuelles.

### Corrélations

Une corrélation est comprise entre −1 et +1 : son signe indique le sens de l’association linéaire ; sa valeur absolue indique son intensité. Une valeur proche de zéro signifie peu de relation **linéaire**, sans exclure toute autre relation.

Dans la ligne/colonne `medv`, en excluant la diagonale :

- plus forte corrélation positive : **`rm` ≈ +0,70** ;
- plus forte corrélation négative : **`lstat` ≈ −0,74**.

La diagonale vaut 1 car chaque variable est corrélée avec elle-même. Avec `coolwarm`, les valeurs élevées sont vers le rouge et les faibles vers le bleu. Lire les nombres et la barre de couleur : le code ne centre pas explicitement l’échelle sur zéro. Une corrélation n’établit pas une causalité.

![Matrice obtenue](resultats/heatmap_notebook.png)

### Régression `rm` → `medv`

Chaque point représente un quartier : `rm` en abscisse et `medv` en ordonnée. La droite a une pente positive : les quartiers ayant davantage de pièces en moyenne tendent à avoir une valeur médiane plus élevée. Les points restent dispersés ; `rm` seul n’explique pas toutes les différences.

La zone ombrée est l’**intervalle de confiance à 95 % de la relation moyenne estimée**, selon les paramètres par défaut de seaborn. Ce n’est pas une zone contenant 95 % des logements. Elle peut légèrement varier entre exécutions, car son estimation utilise un rééchantillonnage aléatoire ; le code imposé ne fixe pas de graine.

![Régression obtenue](resultats/regression_notebook.png)


## Vérification

Les six cellules ont été exécutées sans erreur dans un noyau IPython en mémoire ; les deux graphiques ont été produits. L’interface VS Code n’a pas été testée dans cet environnement.

## Limites des données

Le support de cours souligne deux limites : `medv` est plafonnée à 50 (50 000 dollars historiques), ce qui crée un alignement de points en haut du graphique ; la variable `b` repose sur un indice démographique historique à biais racial. La matrice conserve les colonnes du TP ; la régression demandée utilise seulement `rm` et `medv`, sans `b`.
