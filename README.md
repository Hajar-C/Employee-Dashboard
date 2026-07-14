# Employee Attrition and Retention Dashboard

Mini-projet Power BI Desktop réalisé dans le cadre du Master **IGOV** (Informatique, Gouvernance et Transformation Digitale) — Faculté des Sciences de Rabat, Université Mohammed V.

![Aperçu du dashboard](assets/dashboard-cover.png)

## Contexte

Ce projet analyse l'attrition (départs) des employés d'une entreprise afin d'identifier les facteurs qui poussent les collaborateurs à quitter l'organisation, et d'aider les RH à mettre en place des actions de rétention ciblées.

- **Encadré par :** Pr. Lamyae Sardi
- **Réalisé par :** Yassir Abidy, Nirmine Hiani, Soufiane Moussa, Hajar Chahbi, Othman Hrimate

## Contenu du dépôt

| Fichier | Description |
|---|---|
| `GROUPE2_Employee_Attrition_Dashboard.pbix` | Le fichier Power BI Desktop contenant le modèle de données, les mesures DAX et les 5 pages du rapport |
| `assets/` | Image de couverture / aperçu du dashboard |

## Pages du rapport

1. **Page de garde** — présentation du projet, de l'équipe et navigation vers les autres pages
2. **Overview Dashboard** — vue d'ensemble : KPI cards (nombre de départs, taux d'attrition, départs volontaires/involontaires, satisfaction moyenne), évolution des départs dans le temps, répartition par département, par genre et par type de sortie
3. **Attrition Analysis** — analyse des causes de départ (raisons de départ, ancienneté), tableau croisé par poste avec taux de préavis respecté
4. **Segment Deep Dive** — analyse croisée par département / poste / ancienneté / risque d'attrition, avec un nuage de points satisfaction vs. ancienneté
5. **Forecast View** — tendance des départs dans le temps et éléments de projection

Chaque page dispose de filtres (slicers) sur le département, le poste, l'année, le type de sortie, etc.

## Indicateurs clés (KPIs)

- Attrition Count (nombre de départs)
- Attrition Rate (taux d'attrition)
- Voluntary / Involuntary Exits (départs volontaires / involontaires)
- Avg Satisfaction (satisfaction moyenne des sortants)
- % Served Notice / % Notice Not Served (respect du préavis)

## Principales dimensions du modèle de données

`EmployeeID`, `DepartmentName`, `JobRoleName`, `Gender`, `ExitDate`, `ExitType`, `ReasonForLeaving`, `TenureMonths`, `TenureRange`, `ExitSatisfactionScore`, `AttritionRisk`, `Year`

## Prérequis

- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (dernière version recommandée)

## Utilisation

1. Cloner ou télécharger ce dépôt
2. Ouvrir `GROUPE2_Employee_Attrition_Dashboard.pbix` avec Power BI Desktop
3. Naviguer entre les pages via les boutons en bas de la page de garde ou l'onglet des pages

---

Année universitaire 2024 - 2025
