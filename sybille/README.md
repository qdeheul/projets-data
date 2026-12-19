# Projet SYBILLE : base de données d'une boutique en ligne

Projet réalisé dans le cadre du parcours « DATA S2 » (Open Certif).

## Objectif
Concevoir et créer la base de données d'une boutique en ligne (employés, clients, produits, commandes), puis l'interroger en SQL pour en tirer des enseignements.

## Ce que montre ce projet
- **Modélisation** : tables, clés primaires et étrangères, cardinalités.
- **Intégrité des données** : contraintes `NOT NULL`, `UNIQUE` et `CHECK` (prix positif, stock jamais négatif, date valide).
- **SQL** : création des tables, insertion des données, requêtes avec jointures, agrégations et tris.
- **Analyse** : interprétation des résultats et limites du modèle.

## Outils
SQLite, piloté depuis Python (`sqlite3`) dans Google Colab ; résultats affichés avec pandas.

## Fichier
- [`sybille.ipynb`](sybille.ipynb) : le notebook complet (conception, code, résultats et analyse).
