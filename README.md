#  Sales Performance Analytics (Looker Studio)

End-to-end Retail Sales & Geographic Analytics project using **SQL**, **Excel**, and **Looker Studio** to analyze sales operations, order revenues, costs, regional distribution across Egypt, and footwear product performance.

> **Interactive Report:** [View Dashboard (View-Only)]([https://datastudio.google.com/s/m5ocpDRo9S0](https://datastudio.google.com/reporting/3d9c0396-d9e0-4df9-b228-b930a1070f53)) · **PDF Export:** [`Sales_Performance_Looker_Studio.pdf`](./Sales_Performance_Looker_Studio.pdf)

---

## Dashboard Preview

<!-- ضع هنا رابط/مسار الصورة النهائية للداشبورد (مثال: ./Sales%20Performance%20Overview.png) -->
![Sales Performance Overview](./Sales%20Performance%20Overview.png)

---

## Architecture & Workflow

```text
Raw Sales Dataset (7,827 records)
        │
        ▼
Excel Preprocessing & Localization (Mapping table, Paste Values, schema audit)
        │
        ▼
SQL Validation & Transformation Layer (Type checks, deduplication, aggregations)
        │
        ▼
Looker Studio Semantic Layer (Calculated metrics, filters, dark-mode theme)
        │
        ▼
Governed Delivery (Unlisted View-Only link, copy/download disabled, PDF export)
```

---

## Data Transformation (SQL & Excel)

### Excel Preparation & Geo-Localization
* Mapped legacy Indian location records across **7,827 rows** onto **29 Egyptian governorates** (`State`) using a structured lookup/mapping table, then converted formula outputs to static values (**Paste Values**) to prevent recalculation drift.
* Standardized `City` and `State` naming conventions, audited `Order Date`, `Order Number`, `Category`, and `Order Type`, and removed redundant/unused sources before reconnecting Looker Studio.
* Kept raw source artifacts organized under [`Data Source/`](./Data%20Source) while keeping external sharing strictly governed.

### SQL Transformation & Quality Checks
* Enforced relational integrity and data-type hygiene (numeric precision for revenue/cost/unit prices, ISO-consistent dates, trimmed text keys).
* Validated grain uniqueness at the order/line level and reconciled row counts and totals against dashboard aggregates.
* Prepared repeatable aggregation logic for regional rollups (`State` / `City`), category mix (`Casual`, `Formal`, `Semi-Casual`), and monthly revenue trajectories.

---

## Key Performance Indicators (KPIs)

| KPI | Business Meaning | Analytical Role |
| :--- | :--- | :--- |
| **Sales Amount** | Total gross/order revenue generated | Tracks top-line commercial scale and campaign/channel impact |
| **Cost** | Total product/operational cost associated with orders | Benchmarks cost pressure against revenue expansion |
| **Quantity** | Total footwear units sold | Separates volume-driven growth from price/mix shifts |
| **Order Number** | Distinct order count / transaction volume | Measures order frequency and fulfillment demand |
| **Selling Price / Unit** | Average realized price per unit by governorate/product | Highlights pricing power and regional margin variance |

---

## Analytical Breakdown & Visual Modules

* **Executive KPI Strip & Header:** High-contrast summary cards paired with interactive filters (`Category`, `State`, `Order Type`, `City`, and `Customer Name` search).
* **Egypt Geographic Map:** Dark-styled Google Maps layer plotting regional concentration and category overlays across Egyptian governorates.
* **Quantity by Category (Bar Chart):** Compares unit volume across `Casual`, `Formal`, and `Semi-Casual` segments.
* **Product Mix (Donut Chart):** Breaks down revenue/share across footwear lines (`Single Monk`, `Sneakers`, `Loafers`, `Derby Shoes`, `Brogues`, `Oxford Shoes`).
* **Sales Amount Trend (Line Chart):** Tracks revenue progression across months to surface seasonality and peaks.
* **Regional Performance Table:** Ranks governorates (`Cairo`, `Alexandria`, `Giza`, `Dakahlia`, `Gharbia`, etc.) with `Selling Price/Unit` for quick drill-downs.

---

## Design System & Governance

* **Dark-Mode Palette:** Canvas `#0B101B`, cards/containers `#121926`, borders `#243044`, and teal/amber accents (`#14B8A6`, `#F59E0B`), exported to PDF with custom background colors preserved.
* **Access Controls:** Shared as **Unlisted / Viewer** with copying, downloading, printing, alerts, and advanced filter exposure disabled to protect report integrity.

---

## Repository Contents

* [`Sales Performance Overview.png`](./Sales%20Performance%20Overview.png) — Final dark-mode dashboard snapshot.
* [`Sales_Performance_Looker_Studio.pdf`](./Sales_Performance_Looker_Studio.pdf) — Full PDF export preserving dark-mode styling.
* [`Data Source/`](./Data%20Source) — Supporting dataset/mapping files.

---

## Contact & Links

*Developed 💡 by [Mamdooh](https://github.com/Mamdo0uh) | Connect with me on [LinkedIn](https://www.linkedin.com/flagship-web/in/mohammed-mamdouh-986976224/)*

