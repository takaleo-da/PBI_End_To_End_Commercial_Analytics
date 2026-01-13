# 📊 Projet Power BI – Pilotage de la Performance Commerciale (Retail B2B)

---

## 1. Contexte du projet

Ce projet s’inscrit dans le cadre d’une **entreprise B2B spécialisée dans le retail de matériaux de construction**, disposant de plusieurs agences régionales et d’une force commerciale terrain.

L’entreprise dispose de données de ventes mais manque de :
- visibilité consolidée,
- fiabilité des indicateurs,
- pilotage clair de la performance commerciale par agence, par commercial et dans le temps.

L’objectif est de mettre en place un **reporting Power BI fiable, sécurisé et orienté métiers**, à destination de différents profils utilisateurs.

Ce projet a été réalisé avec **Power BI Desktop et Power BI Service**, dans une logique **end-to-end**, proche d’un contexte ESN / grands comptes.

---

## 2. Objectifs du projet

- Centraliser et structurer les données de ventes
- Mettre en place un **modèle décisionnel robuste**
- Construire des KPI fiables et actionnables
- Fournir des tableaux de bord adaptés à chaque métier :
  - Direction
  - Manager
  - Commercial
- Implémenter une **sécurité dynamique (RLS)** par utilisateur
- Déployer le rapport dans **Power BI Service**

---

## 3. Étapes de conception du projet

### a. Cadrage & compréhension du besoin (Bloc 1)

- Analyse du contexte métier
- Reformulation de la problématique
- Identification des utilisateurs cibles
- Définition des indicateurs clés de performance (CA, volumes, évolution, panier moyen, etc.)

---

### b. Jeu de données (Bloc 2)

- Génération d’un jeu de données réaliste
- Plus de **8 000 lignes** de ventes
- Historique couvrant **plus de 3 années**
- Tables utilisées :
  - **F_Ventes** (table de faits)
  - **D_Date**
  - **D_Agence**
  - **D_Produit**
  - **D_Commercial**

---

### c. Modélisation des données (Bloc 3)

- Modèle en étoile
- Relations 1 → *
- Table de dates dédiée marquée comme table de référence
- Granularité maîtrisée
- Sens de filtre optimisé pour la performance

---

### d. Création des KPI & mesures DAX (Bloc 4)

#### Mesures de base
- Chiffre d’affaires (CA)
- Quantité
- Nombre de ventes

#### Indicateurs de performance
- Panier moyen
- Prix moyen

#### Time Intelligence
- CA YTD
- CA N-1
- Variations en valeur et en pourcentage

#### Classements
- Rang des agences
- Rang des commerciaux

Les mesures sont regroupées dans une table dédiée **_Measures** (bonne pratique Power BI).

---

### e. Conception des tableaux de bord (Bloc 5)

#### Vue Direction
- KPI globaux
- Tendances temporelles
- Analyse par région et catégorie
- Identification des zones de croissance et de baisse

#### Vue Manager
- Top / Flop commerciaux
- Analyse par produit et catégorie
- Scatter plot volume vs valeur
- Table d’actions pour le coaching managérial

#### Vue Commercial
- Suivi individuel
- Produits performants
- Détail des ventes
- Indicateur de rang

---

### f. Qualité & contrôles (Bloc 6)

- Vérification de la cohérence des agrégations
- Alignement strict entre KPI et données sources
- Contrôles de lisibilité et d’ergonomie
- Validation fonctionnelle des indicateurs

---

### g. Sécurité des données – RLS dynamique (Bloc 7)

- Mise en place d’un **Row-Level Security dynamique**
- Basé sur l’identité utilisateur (`USERPRINCIPALNAME()`)
- Filtrage automatique des données par commercial
- Sécurité appliquée au niveau du **modèle sémantique**

---

### h. Publication Power BI Service (Bloc 8)

- Publication du rapport et du modèle sémantique
- Attribution des rôles RLS
- Tests en conditions réelles avec des comptes Viewer
- Gestion des accès via Power BI Service

> ⚠️ Le rafraîchissement planifié n’est pas activé car les sources sont des fichiers CSV locaux.  
> La solution cible consiste à migrer les sources vers un stockage cloud (OneDrive, SharePoint, Azure Blob) ou à utiliser une gateway.

---

### i. Présentation & posture consultant (Bloc 9)

- Préparation d’un pitch projet (2 minutes)
- Mise en valeur des choix techniques et métiers
- Capacité à expliquer les décisions prises
- Projet prêt à être présenté en entretien ou en mission client

---

## 4. Résultats & insights clés

- Vision claire et consolidée de la performance commerciale
- Identification rapide des top / flop agences et commerciaux
- Meilleure compréhension des leviers de performance
- Reporting sécurisé et adapté aux usages métiers

---

## 5. Structure du projet

├── Projet_Retail_Construction.pbix
├── data/
│ └── jeux_de_donnees.csv
├── screenshots/
│ └── dashboards.png
├── README.md


---

## 6. Perspectives d’évolution

- Ajout d’une dimension Client
- Intégration d’indicateurs de marge
- Mise en place d’un rafraîchissement incrémental
- Connexion à une source de données cloud

---

## 🛠️ Outils & technologies

- Power BI Desktop
- Power BI Service (Microsoft Fabric)
- Power Query
- DAX
- Modélisation décisionnelle
- Row-Level Security (RLS)

---

📌 **Ce projet s’inscrit dans une démarche de montée en compétences avancée en Business Intelligence et reporting décisionnel, avec une forte orientation métier et consultant.**
