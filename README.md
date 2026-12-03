# Pipeline Spark sur Databricks — des données brutes au dashboard

J’ai construit un pipeline avec Apache Spark sur Databricks pour stocker
des données brutes, les transformer et les rendre exploitables dans des
tableaux de bord.

## Résultat

J’ai créé des tableaux de bord à partir des données préparées dans la couche
Gold pour visualiser les résultats du traitement.

## Architecture du pipeline

Données sources → Volume Databricks → Bronze → Silver → Gold → Dashboards

| Couche | Ce que j’ai fait |
| --- | --- |
| Bronze | Conservé les données brutes après leur ingestion. |
| Silver | Transformé les données et rapproché les tables avec des jointures|
| Gold | Préparé les données finales utilisées dans les tableaux de bord. |
