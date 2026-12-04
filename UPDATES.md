#### 29 Octobre
- Importation des données DPE dans databricks. Création table BRONZE et GOLD pour EXISTANT et NEUF.
- Création de la connexion Databricks -> PowerBi et importation des données.

#### 1er Décembre
- Documentation du modèle médaillon mis en place sur Databricks
- Ajout du champ "score_enveloppe" permettant d'évaluer par DEP l'évolution du score de déperdition. De 0 à 100. Basé sur le score du logement entier en m2.

#### 2 Décembre
- 1er Maquette & mise en place de la chartre graphique
- Premiers visuel avec powerbi

#### 4 Décembre
- Ajout de la table RLS au modèle sémantique PowerBI (création de table dans databricks + connection à PowerBI)
- Création de la page Maison pour comprendre la ou se concentre les déperditions.
  - Ajout des 7 champs de déperditions en %




#### A faire
- Créer un champ type_déperdition : qui prends les 5 champs pour qu'on puisse créer le visuel maison sur powerbi
