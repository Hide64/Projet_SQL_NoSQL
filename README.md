# Projet_SQL_NoSQL

## Description
Ce projet vise à **collecter, nettoyer, stocker et analyser** des données ouvertes sur la délinquance et les valeurs foncières en France par département.
Les données de délinquance, de par leur structure, seront stockées dans une base PostgreSQL. Quant aux données de valeurs foncières, moins structurées, on utilisera une base MongoDB.

## Prérequis
- Docker et Docker Compose installés
- le fichier .env en rachine du projet

## Initialisation
1. Cloner ce dépôt.
2. Déposer les fichiers suivant dans work/data:
  - *donnee-data.gouv-2024-geographie2025-produit-le2025-06-04.csv* : https://www.data.gouv.fr/api/1/datasets/r/93438d99-b493-499c-b39f-7de46fa58669
  - *ValeursFoncieres-2025-S1.txt* : https://www.data.gouv.fr/api/1/datasets/r/4d741143-8331-4b59-95c2-3b24a7bdbe3c 
3. Créer un fichier `.env` à partir du template (voir `.env.example`).
4. Lancer les conteneurs : `docker-compose up -d`.

Toutes les données couvrant l’ensemble du territoire français sont à télécharger depuis le site data.gouv.fr et à placer dans le répertoire work/data.
Elles sont ensuite importées, nettoyées et traitées à l’aide des notebooks correspondants situés dans work/notebooks :
- `Criminalité → PostgreSQL.ipynb` : importation des données relatives à la criminalité dans PostgreSQL
- `DVF → MongoDB.ipynb` : importation des données immobilières dans MongoDB
- `Jointure → analyse.ipynb` : analyse croisée des données et production d’un rapport sur les relations entre délinquance et immobilier

## Accès aux services
- Jupyter Lab : [http://localhost:8888](http://localhost:8888) (token dans `.env`)
- PostgreSQL : `localhost:5432` (utilisateur/mot de passe dans `.env`)
- MongoDB : `localhost:27017` (utilisateur/mot de passe dans `.env`)
- Mongo Express : `localhost:8081` (utilisateur/mot de passe dans `.env`)
- Spark UI : [http://localhost:8080](http://localhost:8080)

## Structure des dossiers
- `work/data/` : Données partagées (brutes et traitées).
- `work/notebooks/` : Notebooks Jupyter.

## Sécurité
- Les ports sont exposés uniquement sur `localhost`.
- Les volumes des bases de données sont gérés par Docker.
- Ne pas partager `.env`.

## Données du projet

### Délinquance
- **Source** : [data.gouv.fr - SSMSI](https://www.data.gouv.fr/datasets/bases-statistiques-communale-departementale-et-regionale-de-la-delinquance-enregistree-par-la-police-et-la-gendarmerie-nationales/)
- **Licence** : Licence Ouverte 2.0
- **Fichiers** :
  - `work/data/donnee-data.gouv-2024-geographie2025-produit-le2025-06-04.csv` : Données brutes téléchargées le [date].

### Valeurs foncières (DVF)
- **Source** : [data.gouv.fr - DGFiP](https://www.data.gouv.fr/datasets/demandes-de-valeurs-foncieres/)
- **Licence** : Licence Ouverte 2.0
- **Fichiers** :
  - `work/data/ValeursFoncieres-2025-S1.txt` : Données brutes.