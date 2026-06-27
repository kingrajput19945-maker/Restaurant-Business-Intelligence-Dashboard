# 🍕 Kings Pizza — Restaurant Business Intelligence Dashboard

> A full-stack analytics portfolio project simulating a real-world Business Intelligence dashboard for a 630-store pizza chain across India.

---

## 📌 Project Overview

This project is a **single-page, interactive analytics dashboard** built entirely in vanilla HTML, CSS, and JavaScript — no backend, no build tools, no dependencies beyond Chart.js. It demonstrates end-to-end data analyst skills: KPI design, visualization, and business storytelling.

The dashboard covers **3 years of simulated operational data** (2022–2024) across 630 stores, 50,000+ orders, and multiple Indian cities — structured to mirror the kind of dataset a data analyst would encounter at a real QSR (Quick Service Restaurant) chain.

---

## 🚀 Live Demo

> Open `KingsPizza_Analytics_Portfolio.html` directly in any browser — no server required.

---

## 📊 Dashboard Sections

| Section | What It Shows |
|---|---|
| **Overview** | KPI scorecards, monthly revenue trend (2022–2024), sales by channel, top 10 cities, payment method breakdown |
| **Revenue Analytics** | 3-year revenue vs profit, channel split, AOV trend, top 15 stores by revenue & margin |
| **Sales Analytics** | City-wise revenue (top 15), channel revenue share, top 10 products, YoY comparison by city |
| **Customer Analytics** | Loyalty tier distribution, repeat rate trend, customer LTV by city, demographic breakdown |
| **Store Operations** | Store achievement %, delivery time analysis, cancellation rates, rating distribution |
| **Marketing Campaigns** | ROAS by campaign, budget vs revenue attributed, cost per conversion, channel ROI |
| **Inventory** | Category-level stock analysis, waste %, low-stock alerts, supplier performance |
| **Data Schema** | Full ERD-style table documentation with column definitions and relationships |
| **SQL Interview Q&A** | 50+ curated questions covering SQL, Business Intelligence, Statistics, and Behavioral topics |

---

## 🗃️ Data Model

The dashboard is built on a simulated **star schema** with the following logical tables:

```
stores          — 630 locations (city, tier, region, active status)
cities          — City metadata (tier, region)
customers       — Customer demographics, loyalty tier, LTV
sales           — Order-level transactions (channel, payment, product)
revenue         — Monthly/yearly aggregated revenue & profit
marketing       — Campaign spend, revenue attributed, ROAS
inventory       — SKU-level stock, waste, reorder flags
store_kpi       — Achievement %, delivery time, cancellations, ratings
```

---

## 📈 Key Metrics Tracked

- **Revenue:** Total, YoY Growth %, Profit Margin, AOV (Average Order Value)
- **Operations:** Target Achievement %, Avg Delivery Time, Cancellation Rate, Store Rating
- **Customers:** Total Customers, Repeat Rate, CLV by Tier, New vs Returning
- **Marketing:** ROAS, Budget Spent, Revenue Attributed, Cost per Conversion
- **Inventory:** Waste %, Low Stock Alerts, Category-wise Stock Health

---

## 🛠️ Tech Stack

| Tool | Usage |
|---|---|
| **HTML5 / CSS3** | Layout, dark-theme styling, responsive grid |
| **Vanilla JavaScript** | Data rendering, chart initialization, page routing |
| **Chart.js v4.4** | Bar, line, doughnut, and horizontal bar charts |
| **No framework, no backend** | Fully self-contained, runs offline |

---

## 💡 Skills Demonstrated

- **SQL Thinking:** Window functions, CTEs, aggregations, JOINs — all Q&A answers use real query patterns from this dataset
- **KPI Design:** Chose and defined the right metrics for each business function
- **Data Storytelling:** Each section leads with insight, not just charts
- **Business Acumen:** Tier 2 city loyalty insights, seasonal demand patterns, campaign ROAS analysis
- **Dashboard UX:** Dark theme, card-based layout, minimal clutter, clear visual hierarchy

---

## 📁 Project Structure

```
Restaurant-Business-Intelligence-Dashboard/
│
├── KingsPizza_Analytics_Portfolio.html   # Main dashboard (self-contained)
└── README.md                             # This file
```

---

## 🧠 Sample Insights From the Data

- **Tier 2 cities show higher repeat customer rates than Tier 1** — fewer dining alternatives drive stronger brand loyalty, making loyalty programs more cost-effective outside metros.
- **Diwali (Oct–Nov) and IPL season (Mar–Apr)** are peak revenue windows — inventory pre-loading and targeted campaigns in these periods yield outsized returns.
- **Top 20% of stores generate ~80% of revenue** — classic Pareto distribution, suggesting resource concentration strategy.
- **Platinum loyalty tier customers** have 3–4x higher LTV than Bronze, validating the tiered rewards program.

---

## 📚 Interview Q&A Coverage

The **50+ Q&A section** covers:

- **SQL** — Window functions, CTEs, deduplication, indexing, rolling averages, pivoting
- **Business Intelligence** — ROAS, CLV, AOV, churn, Pareto principle, BigQuery optimization
- **Statistics** — Mean vs median, A/B testing, standard deviation, correlation, percentiles
- **Behavioral** — Data quality processes, stakeholder communication, EDA approach, debugging queries

---

## 🙋 About This Project

Built as a **portfolio project** to demonstrate data analyst skills for roles involving SQL, BI tools (Power BI, Looker Studio, Tableau), and business analytics in the F&B / retail domain.

The dashboard was built using AI as a development assistant. Every data logic, metric definition, chart decision, and business insight was conceptualized and directed by me — AI handled the implementation.

The dataset is **fully simulated** and does not represent any real company's data.

---

## 📬 Connect

**GitHub:** [kingrajput19945-maker](https://github.com/kingrajput19945-maker)  
**Repository:** [Restaurant-Business-Intelligence-Dashboard](https://github.com/kingrajput19945-maker/Restaurant-Business-Intelligence-Dashboard)
