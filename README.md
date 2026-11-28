# Polish Housing Market Analysis (2026): Notarial Deeds vs. Developer Offers

## 📌 Project Overview
This end-to-end Business Intelligence project analyzes the Polish residential real estate market in 2026 across 16 major cities. Using a real-world dataset from Kaggle (*Poland Housing Prices from Notarial Deeds*), the report compares actual transaction prices from notarial deeds against primary market asking prices from developers, while tracking active listing trends over time.

## 🎯 Business Problem & Key Insights
Real estate buyers and analysts often struggle to see the real gap between what developers ask for and what buyers actually pay. This dashboard answers three key questions:
* **Price Reality:** Across Poland, the median transaction price is **10.05k PLN/m²**, with a **13.15% price gap** compared to developer asking prices.
* **Regional Leaders:** While **Warsaw** leads in nominal prices (exceeding 15k PLN/m²), cities like **Gdańsk**, **Białystok**, and **Toruń** show the highest percentage gap between developer asking prices and actual notarial deeds.
* **Market Supply:** Active developer listings remained relatively stable around **111.14k offers**, peaking at the end of October before stabilizing in November.

## 📊 Dashboard Preview
![Dashboard](dashboard.png)

## 🛠️ Technical Workflow (End-to-End)

### 1. Data Cleaning & ETL (Power Query)
* Imported raw CSV files (`cities.csv` and `cities_history.csv`) enforcing **UTF-8 (65001)** encoding to preserve Polish diacritical marks (e.g., *Kraków, Łódzkie, Śląskie*).
* Built a clean dimension table (`Dim_Cities`) by removing duplicates, standardizing text casing, and selecting key attributes (`county_teryt`, `city`, `voivodeship`).
* Prepared the fact table (`Fact_MarketSnapshots`) by fixing decimal formatting via US locale settings and intentionally preserving `null` values to avoid skewing median calculations.

![Power Query Step 1](Q1.png)
![Power Query Step 2](Q2.png)

### 2. Data Modeling (Star Schema)
* Generated a dynamic calendar table (`Dim_Date`) in DAX and marked it as the official date table.
* Connected tables in a **Star Schema** architecture using one-to-many (`1:*`) single-directional relationships:
  * `Dim_Cities[county_teryt]` ➔ `Fact_MarketSnapshots[county_teryt]`
  * `Dim_Date[Date]` ➔ `Fact_MarketSnapshots[snapshot_date]`

![Star Schema Data Model](StarSchema.png)

### 3. Advanced DAX & Semi-Additive Measures
* Created a dedicated `_Measures` table.
* Solved the **semi-additive measure** challenge: because the dataset consists of periodic weekly snapshots, standard `SUM` or `AVERAGE` functions would double-count listings across dates. Using `VAR`, `CALCULATE`, and `MAX`, the measures dynamically retrieve the latest available market snapshot for any selected timeframe.
