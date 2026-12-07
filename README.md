[supply_chain_readme.md](https://github.com/user-attachments/files/36003366/supply_chain_readme.md)
# Supply Chain & Retail OTIF Analytics: Lead-Time Variance & SLA Margin-at-Risk

An end-to-end Supply Chain & Retail Vendor Data Analyst case study analyzing **180,519 global retail orders** (`384,079` units, `$36.78M` sales) from the [DataCo Smart Supply Chain Dataset](https://data.mendeley.com/datasets/8gx2fvg2k6/3), modeling an **indexed 3-table SQLite Star Schema**, and building a formula-driven **Excel OTIF & Margin-at-Risk** workbook.

## Star-Schema Architecture

```mermaid
erDiagram
    dim_products ||--o{ fact_shipments : "product_id"
    dim_geography ||--o{ fact_shipments : "geo_id"
    dim_products {
        int product_id PK
        string product_name
        string category_name
        string department_name
        float unit_price
    }
    dim_geography {
        int geo_id PK
        string order_region
        string market
        string order_country
    }
    fact_shipments {
        int order_item_id PK
        int order_id
        int product_id FK
        int geo_id FK
        string shipping_mode
        int actual_days
        int scheduled_days
        int lead_time_var_days
        float sales_usd
        float profit_usd
        int is_otif
        int is_canceled
    }
```

## Key Supply Chain & OTIF Findings

* **Systemic SLA Exposure:** Overall **OTIF (On-Time In-Full)** is **`40.9%`** (`54.8%` late-delivered vs. `4.3%` canceled), putting **`$21.70M` (`59.0%`) of Revenue at Risk** and **`$2.30M` of Profit at Risk**.
* **Shipping Mode—Not Geography—Drives Failure:** Regional OTIF is nearly identical worldwide (`40.5%–41.4%`), whereas shipping-mode performance splits sharply:
  * **First Class (`27,814` orders):** **`0.0%` OTIF** (`1.0d` scheduled vs. `2.00d` actual), putting **`$5.67M` (100%)** at risk.
  * **Second Class (`35,216` orders):** **`19.4%` OTIF** (`2.0d` scheduled vs. `3.99d` actual), putting **`$5.76M` (80.6%)** at risk.
  * **Standard Class (`107,752` orders):** **`57.7%` OTIF** (`4.0d` scheduled vs. `4.00d` actual, beating SLA on average).
* **Core Category Concentration & Uplift:** **Fan Shop (`$10.10M`)**, **Apparel (`$4.71M`)**, and **Golf (`$2.72M`)** account for **`80.8%`** of all Revenue at Risk. Recalibrating First & Second Class SLAs to match Standard Class (`57.7%` OTIF) lifts overall network OTIF from **`40.9%` to `57.2%` (`+16.4pp`)** and recovers **`$6.03M`** in at-risk revenue.
* **Scope & OTIF Proxy Note:** Operational OTIF is defined as `actual_days <= scheduled_days`, non-canceled status, and `qty > 0`; profit reflects DataCo `Benefit per order`.

## Repository Files

* [supply\_chain\_otif\_etl.ipynb](https://www.google.com/search?q=supply_chain_otif_etl.ipynb) — DataCo ingestion, OTIF/variance engineering, indexed 3-table SQLite Star Schema, and SQL segment scoring.
* [supply\_chain\_otif\_scored.csv](https://www.google.com/search?q=supply_chain_otif_scored.csv) — 152-segment scored SQL output across shipping modes, markets, and departments.
* [supply\_chain\_otif\_model.xlsx](https://www.google.com/search?q=supply_chain_otif_model.xlsx) — 2-sheet formula-driven Excel OTIF & Margin-at-Risk workbook.
* [supply\_chain\_otif\_case\_study.pdf](https://www.google.com/search?q=supply_chain_otif_case_study.pdf) — 6-slide executive Supply Chain & Retail OTIF deck.
