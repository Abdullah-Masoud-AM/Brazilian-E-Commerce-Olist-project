# Brazilian E-Commerce (Olist) Performance Analysis

An end-to-end business intelligence project analyzing the **Olist Brazilian E-Commerce dataset** using **SQL Server** and **Microsoft Power BI**. This solution explores **~16M BRL** in total sales across **99.44K customers**, **99.441K orders**, **32.951K products**, and **3,095 sellers** across **27 states** and **4,119 cities**.

## Tech Stack

* **SQL Server**: Data cleaning, city name standardization, transformation, and business-question querying.
* **Data Modeling**: Star schema design connecting fact and dimension tables for efficient cross-filtering.
* **Microsoft Power BI**: Interactive multi-page reporting with dynamic slicers, KPI cards, navigation buttons, and a "Clear all slicers" reset control.

## Key Insights Uncovered

* **Revenue & Volume**: ~16M BRL in total payment value (15.84M BRL in order items) across 99.441K orders and 112.650K order items.
* **Geographic Dominance**: São Paulo (`SP`) leads the customer base (41.7K / ~42%), seller base (1,849 sellers), and total sales (5.9M BRL customer sales / 10.236M BRL seller sales).
* **Top Product Category**: `beleza_saude` (Health & Beauty) generates the highest sales (1.4M BRL), followed by `relogios_presentes` (1.3M BRL).
* **Customer Satisfaction**: 57.3K (~58%) of the 99.224K reviews are 5-star ratings, with 40.969K reviews containing written comments—highlighting both strong satisfaction and opportunities to improve delivery (e.g., 11.4K 1-star reviews).
* **Payment Preferences**: Credit cards dominate with 76.8K transactions (73.92%) totaling 12.5M BRL, followed by *boleto* (19.8K / 19.04% / 2.9M BRL).

## Dashboards Included

1. **Customers Analysis Dashboard**
   * Tracks **99.44K customers** by state, city, and individual sales amount.
   * Highlights São Paulo (`SP`: 41.7K), Rio de Janeiro (`RJ`: 12.9K), and Minas Gerais (`MG`: 11.6K) as the top states, with slicers for Cities, States, and Zip code.

2. **Geolocation Analysis Dashboard**
   * Covers **4,119 cities** across **27 states**, comparing total sales and average sales amount by city and state.
   * Shows high-volume hubs (São Paulo at 2.2M, Rio de Janeiro at 1.2M) alongside smaller cities with higher average order values.

3. **Orders Analysis Dashboard**
   * Summarizes **99.441K orders**, **112.650K order items**, **32.951K products**, and exception tracking (75 canceled orders shipped; 6 canceled orders that reached customers).
   * Visualizes order status distribution (96.5K delivered), top 10 orders and products by total and average sales, monthly sales trends, and yearly growth (2016–2018).

4. **Order Reviews Analysis Dashboard**
   * Analyzes **99.224K total reviews** and **40.969K comments** segmented by review score (1–5) with interactive score filtering.

5. **Payment Method Analysis Dashboard**
   * Breaks down **16M BRL** across **5 payment methods**: `credit_card` (12.5M), `boleto` (2.9M), `voucher` (0.4M), `debit_card` (0.2M), and `not_defined` (0.0M).

6. **Products Analysis Dashboard**
   * Profiles **32.951K products** and **15.844M BRL** in total sales across product categories.
   * Compares top revenue-generating categories (`beleza_saude`, `relogios_presentes`, `cama_mesa_banho`) against catalog size by category.

7. **Sellers Analysis Dashboard**
   * Monitors **3,095 sellers** generating **15.84M BRL** in total sales, broken down by seller, city, and state.

## Business Questions Answered

* Who are the top customers and sellers by revenue?
* Which product categories generate the most sales vs. contain the most listings?
* How do total and average sales vary across Brazilian states and cities?
* How do review scores and comment volume distribute across customer orders?

## Repository Structure

```text
├── screenshots/
│   ├── Customers analysis dashboard.png
│   ├── Geolocation analysis dashboard.png
│   ├── Order analysis dashboard.png
│   ├── Order reviews analysis dashboard.png
│   ├── Payment method analysis dashboard.png
│   ├── Products analysis dashboard.png
│   └── Sellers analysis dashboard.png
├── README.md
└── olist_ecommerce_analysis.pbix
