# 📊 Power BI Dashboard – Sales & HR Insights

Rapport Power BI en deux pages : analyse des performances commerciales et suivi des indicateurs RH.

![Analyse des ventes](https://raw.githubusercontent.com/ERIJNJAIMI/PowerBI-Sales-HR-Dashboard/main/assets/screenshots/01-sales-overview.png)

*Page ICX Overview — 55,39 M de chiffre d'affaires et 35,59 M de profit sur 15 000 commandes, pour un panier moyen de 3,69 K. Le canal Store concentre à lui seul 57 % des ventes, et la courbe annuelle montre un pic en 2012-2013 suivi d'un repli en 2014.*

![Dashboard RH](https://raw.githubusercontent.com/ERIJNJAIMI/PowerBI-Sales-HR-Dashboard/main/assets/screenshots/02-hr.png)

*Page HR Dashboard — 50 employés, 3,05 K de salaire moyen et 12,4 ans d'ancienneté moyenne. La Production est à la fois le premier effectif et la première masse salariale ; les femmes représentent 42 % des effectifs et 41 % des années de service cumulées.*

---

## 🎯 Objectif

Concevoir un rapport décisionnel unique permettant de suivre à la fois la performance commerciale (ventes, marge, produits, pays, canaux) et les indicateurs RH (effectifs, salaires, ancienneté), pour éviter de multiplier les extractions manuelles.

## 🧩 Données & outils

- **Source :** `SalesData.xlsx`
- **Outil :** Microsoft Power BI Desktop
- **Préparation :** Power Query
- **Mesures :** DAX (Total Sales, Total Profit, Total Orders, Profit Margin, AOV, salaire moyen, ancienneté moyenne)

## 📈 Structure du rapport

### Page 1 — ICX Overview (performance commerciale)

**Indicateurs clés :** Total Sales (55,39 M), Total Profit (35,59 M), Total Orders (15 K), Profit Margin, AOV (3,69 K).

**Visualisations :** top 5 produits par profit, top produits par quantité vendue, répartition des ventes par canal, évolution annuelle des ventes et du profit, commandes par pays (treemap), carte des ventes par région, tableau croisé profit par produit et par pays, et cartes de synthèse (produit le plus vendu, catégorie la plus performante, marque dominante).

### Page 2 — HR Dashboard (analyse des employés)

**Indicateurs clés :** 50 employés, salaire moyen de 3,05 K, ancienneté moyenne de 12,4 ans.

**Visualisations :** effectifs par département, salaire par département, masse salariale par département empilée par genre, répartition hommes/femmes (29 / 21), années de service par genre.

## 🔍 Ce que le rapport met en évidence

- **Le canal Store porte l'activité :** 31,7 M sur 55,4 M, soit 57 % des ventes. Les trois autres canaux réunis pèsent moins que lui seul.
- **La croissance s'est retournée en 2014.** Après une forte progression entre 2011 et 2012 et un palier en 2013, ventes et profit reculent sur le dernier exercice — c'est le point à investiguer en priorité.
- **Le volume de commandes est très concentré sur les États-Unis**, loin devant la Chine et l'Allemagne. Cette dépendance à un marché unique constitue le principal risque commercial du portefeuille.
- **Côté RH, la Production cumule le premier effectif et la première masse salariale**, tandis que la part féminine de la masse salariale varie fortement d'un département à l'autre.

## 🛠️ Compétences mises en œuvre

Modélisation sous Power Query, écriture de mesures DAX, conception d'un rapport multi-pages interactif, et restitution visuelle orientée lecture métier.

## 📂 Contenu du dépôt

```
PowerBI-Sales-HR-Dashboard/
├─ Sales-HR-Dashboard.pbix
├─ SalesData.xlsx
├─ README.md
└─ assets/screenshots/
```

<details>
<summary>🇬🇧 English version</summary>

## Project overview

A two-page Power BI report combining sales performance analysis and HR metrics.

**Page 1 — ICX Overview:** 55.39M in sales, 35.59M in profit across 15K orders, with a 3.69K average order value. The Store channel alone accounts for 57% of revenue. Sales peaked in 2012-2013 before declining in 2014. Includes top products by profit and quantity, sales by channel, yearly trend, orders by country, sales map, and best-selling product, category and brand.

**Page 2 — HR Dashboard:** 50 employees, 3.05K average salary, 12.4 years average tenure. Production leads on both headcount and payroll. Women make up 42% of headcount and 41% of cumulative years of service.

**Tools:** Microsoft Power BI Desktop, Power Query, DAX.

</details>

## 👩‍💻 Auteur

**Arij NJAIMI** — élève-ingénieure en Ingénierie des Données et Systèmes Décisionnels (ENET'Com)
[LinkedIn](https://linkedin.com/in/arij-njaimi) · [GitHub](https://github.com/ERIJNJAIMI)
