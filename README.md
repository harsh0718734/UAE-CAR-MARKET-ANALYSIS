# UAE Automotive Market & Pricing Analysis

![UAE Automotive Market PivotTable & Chart](PIVOT%20TABLE.png)

## 📌 Project Overview
This data analytics project focuses on the end-to-end processing, cleaning, and multidimensional analysis of a real-world **UAE automotive market dataset** sourced from DriveArabia. The primary objective was to transform a high-volume, noisy raw CSV payload (`9.96 MB`) into an executive-ready business intelligence matrix using **Microsoft Excel**, **Power Query**, and **Microsoft Copilot AI**.

By combining AI-assisted Power Query M-code transformations with hierarchical PivotTable modeling, this project isolates key automotive market indicators to benchmark vehicle model availability, compare global manufacturing hubs, and evaluate average pricing structures (`AED`) across the UAE market.

---

## 🛠️ Data Cleansing, Transformation & AI Engineering
Raw automotive portal scrapes contain messy price-range text strings, trailing punctuation, inconsistent casing, and redundant metadata columns that block numerical aggregation. Before building any analytical visuals, the following data-engineering workflow was executed:

- **AI-Assisted Power Query M-Code (`Copilot`):** Generated custom M formulas (`Table.Skip`, `Text.Split`, and `Number.From`) via Microsoft Copilot to trim the initial 2,500 raw records and parse complex text price ranges (`"AED 41,200 - 44,500 (2WD GLX)"`) into a clean, whole-number **`PRICE_AED`** column.
- **Schema Optimization & Column Pruning:** Stripped out 8 redundant descriptive and URL columns (`Link`, `Gear box`, `Body Type`, etc.), isolating a high-signal **11-column analytical core** across **2,684 UAE vehicle listings**.
- **Text Standardization & Punctuation Deduplication:** Standardized all headers and categorical fields (`ORIGIN COUNTRY`, `SALE COUNTRY`, `MANUFACTURER`, and `BRAND`) to uniform uppercase and resolved trailing punctuation anomalies (`"UNITED STATES."` → `"UNITED STATES"`), eliminating duplicate country groupings.
- **Non-Priced Record Filtering:** Applied dual-level numerical value filters (`> 0 AED`) across both Country and Manufacturer hierarchies to exclude `"Not Sold in UAE"` and `"Coming Soon"` entries, locking in **2,187 actively priced vehicle models**.

---

## 📊 Relational Matrix Architecture & KPI Formulation
To extract actionable market insights, the cleaned dataset was structured inside a collapsible, multi-level Excel PivotTable hierarchy:

### 1. Hierarchical Row Layout
- **Primary Level (`ORIGIN COUNTRY`):** Aggregates vehicle supply and pricing benchmarks across **33 global manufacturing nations** (`filtered to the Top 10 volume leaders`).
- **Secondary Level (`MANUFACTURER`):** Expands dynamically within each origin country to compare individual automakers (`e.g., Mercedes-Benz, BMW, Toyota, Bugatti`) on model volume and average AED price.

### 2. Multi-Variable Value Matrix (`KPI Blocks`)
Side-by-side analytical columns measure market performance across two core dimensions on a unified line:
- **`TOTAL MODELS BY COUNTRY` (`Count of BRAND`):** Tracks total model availability across the UAE automotive market (`2,187 priced models across Top 10 nations`).
- **`AVG OF PRICE_AED` (`Average of PRICE_AED`):** Calculates exact mean vehicle pricing formatted in **AED currency** (`overall Top-10 benchmark: AED 1,43,229.12`).

---

## 🎛️ Interactive Filters & Visual Enhancements
To convert the matrix into a clean executive reporting view, dynamic controls and visual formatting were integrated:

- **`MODEL YEAR` Master Filter:** Placed in cell `B1` to allow instant slicing of vehicle supply and pricing trends by manufacturing year.
- **Top-10 Origin Countries Clustered Bar Chart:** Built a dark-themed companion horizontal bar chart with field buttons hidden to compare average AED pricing and model volume across the top 10 car-producing nations at a glance.

---

## 📈 Strategic Business Insights Uncovered
- **Mass-Market Volume Leaders vs. Luxury Pricing Hubs:** **Germany (`482 models`)**, **Japan (`431 models`)**, and the **United States (`403 models`)** dominate UAE vehicle availability, whereas **Italy (`AED 4,50,693.02` avg)**, the **United Kingdom (`AED 3,80,271.91` avg)**, and **France (`AED 3,18,366.67` avg)** command the highest average price points driven by luxury and hypercar brands (`Ferrari, Lamborghini, Bentley, McLaren, Bugatti`).
- **Mid-Market Price Efficiency:** Asian manufacturing hubs—led by **Japan (`AED 57,809.89` avg)**, **South Korea (`AED 36,164.49` avg)**, **China (`AED 33,729.08` avg)**, and **Thailand (`AED 31,106.56` avg)**—anchor the high-volume, budget-to-mid-range commuter and SUV segments in the UAE.
