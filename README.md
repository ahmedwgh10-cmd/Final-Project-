# 📊 Pharmacy Sales & Inventory Analytics

Understanding sales patterns, stock levels and expiry risk across a 16-branch pharmacy chain, and supporting data-driven inventory decisions.

[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com)
[![DAX](https://img.shields.io/badge/DAX-1E6FD9?style=for-the-badge&logoColor=white)](#)
[![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](#)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](#)
[![Star Schema](https://img.shields.io/badge/Star_Schema-0B2D5B?style=for-the-badge)](#)
[![Status](https://img.shields.io/badge/Status-Completed-2E7D32?style=for-the-badge)](#)

---

## 📌 Project Overview

Pharmacies lose money on both sides of the shelf: stock that sits too long expires, and stock that runs out sends the customer to another branch. This project uses **Power BI** to analyse 24 months of sales and inventory data from the **MedPlus** chain, 16 branches and 173 products, and to show where the money is stuck.

The project follows a practical Data Analytics workflow: data preparation and cleaning, a star-schema model, SQL checks on the source tables, DAX measures, a nine-page interactive report, and business recommendations.

The dataset holds **200,150 sales records** from January 2024 to December 2025, covering **$5.74M revenue** and **$1.96M profit**.

## 🎯 Business Objectives

- Measure total revenue, profit and profit margin across the chain.
- Compare branch performance and identify the branches that carry the chain.
- Track stock status for every product: in stock, low stock, overstock, out of stock.
- Measure how much stock is expired or close to expiry.
- Rank products by revenue, profit, margin and units sold.
- Investigate data quality issues: duplicate rows, negative or zero quantities, and dates that do not make sense.
- Present actionable recommendations based on the analysis.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Power BI | Interactive dashboard and data visualization |
| Power Query | Data preparation and transformation |
| DAX | 61 measures and KPI calculations |
| SQL (SQLite) | 21 validation queries on the source tables |
| Data Modeling | Star schema with 12 relationships |
| Excel / CSV | Raw data handling and cleaned output |
| GitHub | Project versioning and documentation |

## 📈 Dashboard Preview

The dashboard presents an overview of sales, profit, stock and expiry, and the drill-through views behind each number. The infographic below summarises the whole project on one page.

![Project infographic](Infographic.jpeg)

| Page | What it shows |
|---|---|
| Home | Project introduction and navigation |
| Sales Overview | Revenue, profit, margin and the monthly trend |
| Product Analysis | Product ranking by revenue, profit and units sold |
| Branch | Branch comparison and each branch's share of revenue |
| Inventory | Stock status for every product |
| Expiration | Expired and near-expiry batches |
| Suppliers | Supplier coverage and product counts |
| Drug Search | Search a drug and read its sales history |
| Product 360 | Drill-through page for a single product |

## 🔍 Key Findings

The analysis highlights several patterns worth investigating:

- **Revenue and margin:** The chain recorded $5.74M revenue and $1.96M profit, a 34.20% margin.
- **Stock status:** 16.1% of sales records are written against an overstocked product, 11.2% against a low-stock product, and 4.1% against a product that is out of stock.
- **Expiry:** 9.1% of records are expired and 6.0% are inside the critical window at about 7 days. 390 batches have passed their expiry date.
- **Branches:** The three largest branches carry about 31% of revenue, while the profit margin stays near 34% in every branch, so size drives profit more than pricing.
- **Stock-outs:** Stock-outs cluster in a few branches (Cicero 8.4%, Naperville 7.7%, Skokie 6.6%) rather than spreading evenly across the chain.
- **Data quality:** 150 duplicate rows worth $4,036.85 (0.07% of revenue) were found and removed, and duplicate product names split the ranking of a single drug.

> These findings describe observed patterns in the dataset. They should not be interpreted as proof that any single factor causes lost sales or expiry.

## 💡 Business Recommendations

Based on the observed patterns, the chain could consider:

1. Reordering the 146 low-stock products before they run out.
2. Clearing the 156 expired products and the 390 expired batches.
3. Alerting on any batch inside the 7-day critical window.
4. Cutting overstock on the 162 overstocked products.
5. Reviewing stock-outs weekly in Cicero and Naperville.
6. Merging duplicate product names so rankings stop splitting one drug.

These recommendations should be evaluated alongside additional business context before implementation.

## 📂 Project Structure

Everything sits in the repository root:

- `README.md` — this file
- `Final Dashboard.pbix` — the Power BI report (9 pages, 61 measures, star schema)
- `Pharmacy_Analytics_Presentation.pdf` / `.pptx` — the project presentation
- `Infographic.jpeg` / `.pdf` and the editable `.pptx` — the one-slide project infographic
- `Pharmacy_Analytics_SQL.sql` — the 21 validation queries, clean and runnable
- `Project_Booklet.pdf` — the project documentation booklet
- `Technical_Documentation.pdf` — the technical documentation
- `Video.mp4` — the project video
- `Pharmacy_Sales_Inventory_Cleaned.zip` — the cleaned table the model is built on (200,150 rows)
- `Pharmacy_Sales_Inventory_Raw.zip` — the original data file, untouched

Both data files are stored zipped so they stay within GitHub's per-file upload limit. The raw file is the original as received and is never edited. The cleaned table is what the model is built on: 200,150 rows after removing 150 duplicate rows. The two hold the same records at two stages of the workflow, not two different datasets.

## 👥 Team
- **Arsany Hany** — SQL queries and data validation (21 queries)
- **Sandra Hany** — DAX measures (61 measures)
- **Haneen Tarek** — dashboard build: first half of the report pages, navigation and filters
- **Ahmed Samy** — dashboard build: second half of the pages, review and consistency checks
- **Alzahraa Hassan** — project video, infographic and documentation

Supervised by **Mohamed Kharboush** — DEPI, Data Analysis track, 2026/2027.
### Report Pages

The report has nine pages. Screenshots of all nine are in the `screenshots` folder inside the project folder.
