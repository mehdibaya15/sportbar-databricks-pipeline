# Pipeline Spark sur Databricks — des données brutes au dashboard

J’ai construit un pipeline avec Apache Spark sur Databricks pour stocker
des données brutes, les transformer et les rendre exploitables dans des
tableaux de bord.

## Résultat
<img width="2922" height="1600" alt="image" src="https://github.com/user-attachments/assets/afcfc342-ecd6-4856-bfa4-3c18f7f82cb1" />
<img width="2922" height="1600" alt="image" src="https://github.com/user-attachments/assets/bf44ec6a-94cc-4a41-95d4-dbe22d81faa8" />

J’ai créé des tableaux de bord à partir des données préparées dans la couche
Gold pour visualiser les résultats du traitement.
Ces tables de bord permetttent de suivre le chiffre d’affaires et les
volumes vendus sur 2024–2025.


## Architecture du pipeline

Données sources → Volume Databricks → Bronze → Silver → Gold → Dashboards

| Couche | Ce que j’ai fait |
| --- | --- |
| Bronze | Conservé les données brutes après leur ingestion. |
| Silver | Transformé les données et rapproché les tables avec des jointures|
| Gold | Préparé les données finales utilisées dans les tableaux de bord. |
