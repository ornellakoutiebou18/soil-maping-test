Test de niveau : cartographie des sols par IA géospatiale

Travail réalisé par : Koutiebou Ornella

«Important : Les données fournies avec ce test sont synthétiques. Les résultats obtenus n'ont donc aucune valeur scientifique et servent uniquement à démontrer la maîtrise des méthodes et des outils de traitement géospatial.»

---

1. Présentation du test

Ce test de niveau porte sur la cartographie des sols à l'aide de méthodes d'analyse de données et d'outils d'intelligence artificielle géospatiale.

Il est organisé en trois grandes parties :

- Partie A : préparation, nettoyage et traitement des données, analyse géospatiale et correction d'un script Google Earth Engine.
- Partie B : exercices 3, 4 et 5.
- Partie C : exercices 7 et 8.

L'objectif est de mettre en pratique différentes méthodes de traitement des données, d'analyse spatiale et de manipulation de données géographiques.

2. État d'avancement

Partie A : Préparation et traitement des données

Exercice 1 – Nettoyage des données

Statut : TERMINÉ (exercices 1.1 à 1.6).

Le travail réalisé comprend les différentes étapes de préparation et de nettoyage des données, notamment :

- l'exploration des données ;
- l'identification des problèmes de qualité ;
- le traitement des valeurs manquantes et aberrantes ;
- l'harmonisation des formats de dates ;
- la préparation du jeu de données nettoyé.

Notebook : "Koutiebou_ex1.ipynb"

Exercice 2 – Données géospatiales et rasters

Statut : TERMINÉ (exercices 2.1 à 2.6).

Le travail réalisé porte sur :

- la manipulation des données géographiques ;
- l'analyse des coordonnées et des systèmes de référence spatiale ;
- la création et la manipulation de données géospatiales ;
- la lecture et l'analyse des rasters ;
- les traitements et analyses spatiales demandés dans l'exercice.

Notebook : "Koutiebou_ex2.ipynb"

Exercice 6 : Script Google Earth Engine

Statut: À FAIRE.

Partie B : Exercices 3, 4 et 5

Statut : À FAIRE.


Partie C : Exercices 7 et 8

Statut : À FAIRE.


3. Organisation du projet

Le projet est organisé en dossiers distincts afin de séparer les exercices, les notebooks, les données brutes, les données nettoyées et les résultats des traitements.

Structure actuelle du projet

soil-maping-test/
│
├── .gitignore
├── README.md
│
└── partie_A/
    │
    ├── ex1_nettoyage/
    │   ├── Koutiebou_ex1.ipynb
    │   │
    │   ├── data_raw/
    │   │   └── soil_points_raw.csv
    │   │
    │   └── data_clean/
    │       └── Koutiebou_ex1_clean.csv
    │
    └── ex2_geospatial/
        ├── Koutiebou_ex2.ipynb
        │
        ├── data/
        │   ├── soil_points_clean.csv
        │   │
        │   └── raster/
        │       ├── zoneA_stack.tif
        │       └── zoneB_stack.tif
        │
        └── resultats/
            └── Koutiebou_ex2_BSI_zoneA.tif

Travaux à venir

Les autres exercices seront ajoutés progressivement au projet :

- Partie A : finalisation de l'exercice 6.2 (correction du script Google Earth Engine).
- Partie B : exercices 3 (Random Forest), 4 (validation spatiale) et 5 (CNN).
- Partie C : exercices 7 et 8.



4. Environnement et dépendances

Les notebooks ont été réalisés en Python.

Pour les exécuter, il est recommandé d'utiliser Python 3.10 ou une version plus récente.

Les bibliothèques nécessaires sont :

- "pandas" : manipulation et analyse des tableaux de données ;
- "numpy" : calcul numérique ;
- "geopandas" : manipulation des données géographiques ;
- "rasterio" : lecture et traitement des données raster ;
- "matplotlib" : visualisation graphique.

5. Instructions pour relancer les notebooks

Étape 1 : Créer un environnement virtuel

Depuis le dossier principal du projet, exécuter :

python -m venv .venv

Étape 2 : Activer l'environnement virtuel

Sous Windows :

.venv\Scripts\activate

Sous Linux ou macOS :

source .venv/bin/activate

Étape 3 : Installer les bibliothèques nécessaires

pip install pandas numpy geopandas rasterio matplotlib

Étape 4 : Vérifier l'emplacement des données

Avant de lancer les notebooks, vérifier que les fichiers fournis sont placés dans les dossiers attendus.

Pour l'exercice 1 :

partie_A/ex1_nettoyage/data_raw/soil_points_raw.csv

Pour l'exercice 2 :

partie_A/ex2_geospatial/data/soil_points_clean.csv
partie_A/ex2_geospatial/data/raster/

Le fichier "soil_points_clean.csv" correspond au jeu de données nettoyé utilisé pour les traitements géospatiaux.

Le dossier "raster/" contient les données raster nécessaires à l'exercice 2.

Étape 5 : Lancer les notebooks

Ouvrir le notebook souhaité dans Jupyter Notebook ou JupyterLab.

- Pour l'exercice 1 : "partie_A/ex1_nettoyage/Koutiebou_ex1.ipynb"
- Pour l'exercice 2 : "partie_A/ex2_geospatial/Koutiebou_ex2.ipynb"

Exécuter les cellules dans l'ordre, de haut en bas, afin de reproduire les traitements et les résultats.

6. Hypothèses et choix méthodologiques

Exercice 2 : indices BSI et SI

L'énoncé ne précise pas explicitement les formules à utiliser pour les indices BSI (Bare Soil Index) et SI (Salinity Index).

En l'absence de formules imposées, des définitions couramment utilisées ont été retenues pour réaliser les calculs.



7. Remarques importantes

- Les données utilisées sont synthétiques et ne représentent pas nécessairement des observations réelles des sols.
- Les résultats produits dans le cadre de ce test sont uniquement destinés à illustrer les méthodes de traitement et d'analyse.
- Les chemins d'accès aux fichiers doivent être respectés pour permettre une exécution correcte des notebooks.
- Les bibliothèques Python nécessaires doivent être installées avant l'exécution.


8. Bilan général

La partie A est déjà bien avancée :

- Exercice 1 : entièrement terminé.
- Exercice 2 : entièrement terminé.
 
- 


Auteur : Koutiebou Ornella

Projet : Test de niveau – Cartographie des sols par IA géospatiale
