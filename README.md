# 📂 Power BI Projects Portfolio
Welcome! This repository showcases my Power BI projects portfolio. It includes end-to-end business intelligence projects that demonstrate my ability to transform raw data into interactive dashboards and actionable insights.
Each project reflects real-world analytical scenarios, highlighting my expertise in data modeling, DAX, and dashboard design using Power BI.

## Projects Included

### 1️⃣ HR Analytics Dashboard
**Description:**
An end-to-end HR analytics project focused on workforce demographics and performance analysis. The dashboard combines employee data with performance metrics to provide a comprehensive view of workforce behavior and organizational insights.

**Key Features:**
* Workforce distribution and demographic analysis
* Turnover rate and employee trends
* Performance, satisfaction, and engagement analysis
* Career growth and productivity insights
* Interactive dashboard with dynamic filters and KPIs

**Skills Used:**
Power BI, DAX, Data Modeling, Power Query, Data Visualization

**Purpose:**
Demonstrates the ability to analyze HR data and support data-driven workforce decisions.

**🔗 Live Dashboard:** [HR Project Dashboard](https://app.powerbi.com/view?r=eyJrIjoiNTA4M2Y3MzQtNWMyYi00NGY1LTlkNjYtYzY0Yjk5ODgwNjQ0IiwidCI6ImY0ZTg5MTY4LTU4NGUtNGE3MS04MDAxLWE1OWRlMmQ1MThjYiJ9)

---

### 2️⃣ E-Commerce Sales Analytics Dashboard
**Description:**
An end-to-end e-commerce analytics project built on the Northwind dataset. The report spans 3 interactive pages - Sales Dashboard, Customer Dashboard, and an Insights page - covering revenue performance, geographic distribution, product rankings, and customer behavior analysis across 21 countries and 69 cities.

**Key Features:**
* Revenue tracking: Net Sales ($1.27M), Gross Revenue ($1.35M), and Discount impact ($89K)
* Sales trends by month, year, city, and country with drill-down capability
* Top 5 products and 8 category breakdown by net sales
* Customer analysis: top 10 companies, order distribution by country and contact role
* 3-page navigable report with consistent slicers (Year, Cities, Month) and cross-filtering
* Dedicated Insights page summarising 8 key business findings

**Skills Used:**
Power BI, DAX, Data Modeling (Snowflake Schema), Power Query, Data Visualization

**Purpose:**
Demonstrates the ability to model transactional e-commerce data, build multi-page reports, and extract actionable business insights from sales and customer data.

**🔗 Live Dashboard:** [E-Commerce Project Dashboard](https://app.powerbi.com/view?r=eyJrIjoiZmMxMTcwOTctNTc4Zi00Y2FiLTkyY2ItZDk0OThkODYwY2MzIiwidCI6ImY0ZTg5MTY4LTU4NGUtNGE3MS04MDAxLWE1OWRlMmQ1MThjYiJ9)

---

### 3️⃣ PO Tracking Dashboard - Procurement Control & Data Quality Audit
**Description:**
An end-to-end procurement analytics project for a construction company. It turns raw purchase-order exports (1,428 POs and 12,839 PO lines) into a decision-ready control dashboard that answers four management questions: where the money is, who approves fast or slow, which orders carry risk, and what is aging.
The dataset is fully anonymized (fictitious company, project, supplier and buyer names; amounts and quantities perturbed) while keeping every business rule intact.

**Key Features:**
* 5-page report: Executive Overview, Procurement & Supplier Performance, Risk & Data Quality, Operations & Cash Exposure, and an Insights page
* Star schema: Fact_PO + Fact_POLines + Dim_Date, with an active (Creation Date) and an inactive (Approved Date) relationship handled via USERELATIONSHIP
* Data-quality engine: 5 automatic rules (over-delivery, amount-vs-quantity gap, status mismatch, negative amounts, missing location) flagging 266 POs (18.6%)
* PO aging analysis (0-15 / 16-30 / 31-60 / +60 days) with a critical-delay KPI, plus cash exposure by payment terms (39 free-text terms classified into 4 groups with DAX)
* Over-delivery tolerance parameter to separate normal bulk-material variance from real exceptions
* Report-page Tooltip and Drill-through to PO line items and receipt details
* Dynamic Insights page: 8 text measures that rewrite themselves with every filter
* Custom navigation sidebar, bookmark-based reset button and a dark navy theme

**Skills Used:**
Power BI, DAX, Data Modeling (Star Schema), Power Query, Python (data anonymization), Data Storytelling

**Purpose:**
Demonstrates the ability to clean messy operational exports, model them correctly, build data-quality controls, and communicate findings to management.

**📄 Dashboard Preview:** [PO Tracking 2026 (PDF)](PO-Tracking-2026/PO_Tracking_2026_Vanguard.pdf)
**📊 Dataset (anonymized):** [PO_Tracking_2026_Portfolio_Data.xlsx](PO-Tracking-2026/PO_Tracking_2026_Portfolio_Data.xlsx)

| Executive Overview | Risk & Data Quality |
|---|---|
| ![Executive Overview](PO-Tracking-2026/screenshots/01-overview.png) | ![Risk & Data Quality](PO-Tracking-2026/screenshots/03-risk-dq.png) |

---

## 🛠 Skills Demonstrated
* Data Modeling (Star Schema, Snowflake Schema, Relationships)
* DAX Calculations & KPIs
* Power Query (Data Cleaning & Transformation)
* Interactive Dashboard Design
* Data Storytelling & Business Insights
* Data Quality Rules & Anomaly Flagging
* Python Automation (data anonymization)

---

## Summary
This portfolio reflects my ability to build complete business intelligence solutions using Power BI - from raw data to decision-ready dashboards.

---

## 👤 Author
**Mahmoud Shamoun**
Data Analyst Specialist