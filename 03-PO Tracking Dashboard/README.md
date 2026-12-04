# PO Tracking 2026 | Procurement Control & Data Quality Audit Dashboard | Power BI Project

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-40%2B%20Measures%20%26%20Calculated%20Columns-0078D4?style=flat)
![Power Query](https://img.shields.io/badge/Power%20Query-M%20Transformations-217346?style=flat)
![Python](https://img.shields.io/badge/Python-Data%20Anonymization-3776AB?style=flat&logo=python&logoColor=white)
![Model](https://img.shields.io/badge/Data%20Model-Star%20Schema-5046E5?style=flat)
![Pages](https://img.shields.io/badge/Report%20Pages-5%20%2B%202%20Hidden-informational?style=flat)
![Dataset](https://img.shields.io/badge/Dataset-Anonymized%20Procurement%20Data-blueviolet?style=flat)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat)

---

**📄 Dashboard Preview:** [Download the full report as PDF](https://github.com/MahmoudShamoun/Power-BI-Projects-Data-Analytics/blob/main/03-PO%20Tracking%20Dashboard/Docs/PO%20Tracking%202026%20Vanguard.pdf)

> The report is not published to the web. The PDF and the screenshots below show every page, including the Tooltip and the Drill-through page.

---

## 👤 Author

**Mahmoud Shamoun** | Data Analyst Specialist
[LinkedIn](https://www.linkedin.com/in/mahmoud-shamoun)

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Project at a Glance](#-project-at-a-glance)
- [Objectives](#-objectives)
- [Dataset Description](#-dataset-description)
- [Tools & Technologies](#-tools--technologies)
- [Data Cleaning & Preparation](#-data-cleaning--preparation)
- [Data Modeling](#-data-modeling)
- [KPIs & Metrics](#-kpis--metrics)
- [Data Quality Engine](#-data-quality-engine)
- [Dashboard Pages & Features](#-dashboard-pages--features)
- [Key Insights](#-key-insights)
- [Challenges & Solutions](#-challenges--solutions)
- [Data Privacy & Anonymization](#-data-privacy--anonymization)
- [How to Use](#-how-to-use)
- [Repository Structure](#-repository-structure)
- [Limitations & Future Improvements](#-limitations--future-improvements)

---

## 📌 Overview

This project is an end-to-end **Procurement Control & Data Quality Dashboard** built in **Microsoft Power BI Desktop**. It transforms raw purchase-order exports - PO headers and PO line items - into a 5-page interactive report (plus a Tooltip page and a Drill-through page) that lets management see where procurement money is, how fast orders are approved, which orders carry risk, and what is aging.

**Business Problem Solved:**
Purchase-order data usually lives in flat exports: free-text payment terms, header and line files that do not fully match, delivery statuses typed by hand, and no automatic way to spot an order that was delivered at 125% of its quantity or one whose delivered value does not follow its delivered quantity. This dashboard replaces manual follow-up with a single control layer - it measures delivery and cash exposure, ages every open order, flags suspicious records automatically, and writes its own executive summary.

---

## ⚡ Project at a Glance

| Item | Value |
|---|---|
| **Total PO Value** | EGP 1.49B across 1,428 purchase orders |
| **Delivered / Completion** | EGP 1.22B delivered - **81.7%** completion |
| **Open Exposure** | 173 open POs holding EGP 174.8M |
| **Critical Delays** | EGP 98.9M older than 60 days (57% of open value) |
| **Flagged Orders** | 266 POs (18.6%) carrying data-quality flags |
| **Model** | Star schema - 2 fact tables + date dimension + parameter table |
| **Report** | 5 pages + Tooltip + Drill-through, 40+ DAX measures |

![Executive Overview](Images/01_overview.png)

---

## 🎯 Objectives

- Monitor headline procurement KPIs - PO value, delivered value, remaining value, completion rate, and approval speed - across Category and Location filters.
- Show the monthly trend of PO value against completion rate and the split of orders by delivery status.
- Compare buyers by **approval lead time versus PO value** and rank suppliers by volume, completion, and number of flagged orders.
- Detect data-quality exceptions automatically: over-delivery, amount-versus-quantity gaps, status mismatches, negative amounts, and missing locations.
- Age every open PO into buckets and quantify the cash locked in critical (+60 days) orders and in advance / cash payment terms.
- Let users trace any order from the dashboard to its line items and receipt dates in two clicks.
- Generate an executive Insights page whose sentences update with every filter.

---

## 📂 Dataset Description

**Source:** Anonymized purchase-order export (Excel workbook, 5 sheets). The company, projects, suppliers, buyers, and PO numbers are fictitious, and amounts and quantities are randomly perturbed per PO - see [Data Privacy & Anonymization](#-data-privacy--anonymization).

**PO Creation Date Range:** 4 Jan 2026 – 8 Nov 2026 &nbsp;|&nbsp; **Snapshot Date:** 10 Nov 2026 &nbsp;|&nbsp; **Calendar Table:** 1 Jan 2021 – 31 Dec 2026

| Entity | Count |
|---|---|
| Purchase Orders (Header rows) | 1,428 |
| PO Line Items | 12,839 |
| Lines matched to a header | 3,303 |
| Lines without a header (outside the header extract) | 9,536 |
| Distinct PO numbers in the lines table | 5,360 |
| Buyers | 12 |
| Suppliers | 146 |
| Locations / Projects | 58 |
| Material Categories | 18 |
| Raw Payment-Term texts | 39 |
| Calendar Days | 2,191 |

### Tables & Key Fields

**`tbl_Fact_PO`** *(Fact Table - grain: one purchase order)*

| Column | Type | Description |
|---|---|---|
| `PO Number` | Text | Primary key, shared with the lines table |
| `Buyer` / `Supplier` / `Location` / `Category` | Text | Who bought, from whom, for which project, which material |
| `Payment Term` | Text | Free-text contractual payment terms (39 variants) |
| `Status` | Text | `OPEN` / `CLOSED` |
| `Delivery Status` | Text | Fully / Partially / Not Delivered |
| `Creation Date` / `Approved Date` | Date | Order creation and approval dates |
| `Approval Days` | Integer | `Approved Date − Creation Date` |
| `Ordered Qty` / `Received Qty` / `Remaining Qty` | Decimal | Quantities with their `UOM` |
| `Delivery %` | Decimal | `Received Qty ÷ Ordered Qty` (over 100% = over-delivery) |
| `PO Amount` / `Delivered Amount` | Currency | Order value and value recorded as delivered (EGP) |
| `DQ Flags` | Text | Data-quality flags raised on the order (can hold several, separated by `;`) |
| `PO Age Days` / `PO Aging Bucket` / `PO Aging Sort` | Calculated | Aging logic, see [KPIs & Metrics](#-kpis--metrics) |
| `Payment Term Group` / `Payment Term Sort` | Calculated | Payment-term classification |

**`tbl_Fact_POLines`** *(Fact Table - grain: one PO line)*

| Column | Type | Description |
|---|---|---|
| `Line Key` | Text | `PO Number` + `-` + `Line Number`, a unique line identifier |
| `PO Number` | Text | Foreign key → `tbl_Fact_PO` |
| `Line Number` | Integer | Line position inside the order |
| `In PO Header` | Text | `Yes` / `No` - whether the order exists in the header table |
| `Item Number` / `Item Description` | Text | Material code and description |
| `Ordered Qty` / `Received Qty` / `Remaining Qty` | Decimal | Line-level quantities |
| `Ship To Location` / `Supplier` / `Buyer` | Text | Line attributes |
| `Last Receipt Date` | Date | Most recent receipt on the line |

**`tbl_Dim_Date`** *(Dimension - generated in Power Query, 2021-2026)*

| Column | Type | Description |
|---|---|---|
| `Date` | Date | Primary key |
| `Year` / `Quarter` / `Month No` / `Month Name` / `Month Short` | Mixed | Calendar attributes |
| `Year-Month` + `Year-Month Sort` | Text / Integer | Month label and its chronological sort key |
| `Week of Year` / `Day Name` / `Day of Week No` | Mixed | Week and weekday attributes |
| `Is Weekend` | Text | Friday and Saturday are treated as the weekend |

**`tbl_Tolerance_Param`** *(Parameter table - `GENERATESERIES(0, 0.15, 0.01)`)*
Drives the over-delivery tolerance what-if (default 5%).

---

## 🛠 Tools & Technologies

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Data modeling, report authoring, and dashboard design |
| **Power Query (M)** | Data ingestion, type enforcement, cleaning, and calendar generation |
| **DAX** | Calculated columns, measures, time intelligence, and text measures |
| **Excel** | Source data (5-sheet workbook) |
| **Python (openpyxl)** | Consistent anonymization of the dataset with zero schema changes |

---

## 🔄 Data Cleaning & Preparation

All transformations were performed in **Power Query** before model load:

- **Type enforcement** - `PO Number` as text; dates as `Date`; `PO Amount` and `Delivered Amount` as Currency; `Delivery %` as Decimal; `Line Number` as Integer.
- **Whitespace cleaning** - Column names and text values were trimmed (supplier names carried stray spaces in the source).
- **Removed the source "Total" row** - It would have doubled every `SUM` in the model.
- **Line Key** - Built from `PO Number` and `Line Number` and checked for uniqueness.
- **Approval Days** - Recalculated as the day difference between `Approved Date` and `Creation Date`, with null protection.
- **Calendar table** - `Dim_Date` generated dynamically (2021-01-01 to 2026-12-31) with sort keys for months and weekdays and a Friday / Saturday weekend flag.
- **Blank-row removal** - Completely empty rows were dropped from the lines table.
- **Payment-term classification** - 39 free-text variants grouped into 4 payment-term groups with a rule-based DAX column (see below).

---

## 🗂 Data Modeling

The model follows a **Star Schema** - a date dimension and a header fact table, with the lines fact table hanging off the header through `PO Number`.

### Schema Diagram

![Model Schema](Images/08_model_schema.png)

### Relationships

| From Table | From Column | To Table | To Column | Cardinality | Filter Direction | State |
|---|---|---|---|---|---|---|
| `tbl_Dim_Date` | `Date` | `tbl_Fact_PO` | `Creation Date` | One → Many | Single | **Active** |
| `tbl_Dim_Date` | `Date` | `tbl_Fact_PO` | `Approved Date` | One → Many | Single | Inactive (used with `USERELATIONSHIP`) |
| `tbl_Fact_PO` | `PO Number` | `tbl_Fact_POLines` | `PO Number` | One → Many | Single | **Active** |

**Role-playing date:** the same calendar serves two roles - creation date (default) and approval date (activated inside `Approved PO Count`). All relationships use **single-direction cross-filtering** for predictable, fast aggregation.

---

## 📊 KPIs & Metrics

The model contains **40+ measures** organised in display folders: Core Financials, Delivery Status, Time & Approvals, POLines & Audit, PO Aging, Over-Delivery Tolerance, and Insights.

### Core DAX Measures

| Measure | Expression | Purpose |
|---|---|---|
| `Total PO Amount` | `COALESCE ( SUM ( tbl_Fact_PO[PO Amount] ), 0 )` | Total order value |
| `Total Delivered Amount` | `COALESCE ( SUM ( tbl_Fact_PO[Delivered Amount] ), 0 )` | Value recorded as delivered |
| `Total Remaining Amount` | `[Total PO Amount] - [Total Delivered Amount]` | Net undelivered value |
| `Overall Completion Rate %` | `DIVIDE ( [Total Delivered Amount], [Total PO Amount] )` | Value-based completion |
| `Fully Delivered Count` | `CALCULATE ( COUNTROWS ( tbl_Fact_PO ), tbl_Fact_PO[Delivery Status] = "Fully Delivered" )` | Orders delivered in full (same pattern for Partially / Not Delivered) |
| `Approved PO Count` | `CALCULATE ( COUNTROWS ( tbl_Fact_PO ), tbl_Fact_PO[Approved Date] <> BLANK (), USERELATIONSHIP ( tbl_Dim_Date[Date], tbl_Fact_PO[Approved Date] ) )` | Orders by approval date (inactive relationship) |
| `PO Amount SPLY` | `CALCULATE ( [Total PO Amount], SAMEPERIODLASTYEAR ( tbl_Dim_Date[Date] ) )` | Same period last year |
| `Open Remaining Amount` | `CALCULATE ( [Total Remaining Amount], tbl_Fact_PO[Status] = "OPEN" )` | Cash still due on open orders |
| `Critical Delayed Amount (>60d)` | `CALCULATE ( [Total Remaining Amount], tbl_Fact_PO[PO Aging Bucket] = "+60 Days (Critical)" )` | Open value older than 60 days |
| `Tolerance Over-Delivered Count` | `CALCULATE ( COUNTROWS ( tbl_Fact_PO ), FILTER ( tbl_Fact_PO, tbl_Fact_PO[Delivery %] > ( 1 + [Selected Tolerance %] ) ) )` | Over-deliveries above the chosen tolerance |
| `Flagged PO Count` | `COUNTROWS ( FILTER ( tbl_Fact_PO, LEN ( tbl_Fact_PO[DQ Flags] ) > 0 ) )` | Orders with at least one flag |

All amount and count measures use `COALESCE`, and every ratio uses `DIVIDE`, so empty selections never show errors.

### Calculated Columns

| Column | Table | Logic |
|---|---|---|
| `PO Age Days` | `tbl_Fact_PO` | Days between `Creation Date` and the latest creation date in the data |
| `PO Aging Bucket` | `tbl_Fact_PO` | `Closed` for closed orders, otherwise `0-15` / `16-30` / `31-60` / `+60 Days (Critical)` |
| `PO Aging Sort` | `tbl_Fact_PO` | 1 to 5, used as the sort-by column of the bucket |
| `Payment Term Group` | `tbl_Fact_PO` | Advance / Cash · Short (≤30) · Medium (31-60) · Long (>60) · Other |
| `Payment Term Sort` | `tbl_Fact_PO` | 1 to 5, drives the group order |

<details>
<summary><b>Payment-term classification logic (DAX)</b></summary>

The group is decided by the **longest credit period** found in the text. Terms with no period but an advance / cash / COD / immediate keyword fall into *Advance / Cash*.

```dax
Payment Term Sort =
VAR _t = TRIM ( tbl_Fact_PO[Payment Term] )
VAR _MaxDays =
    MAXX (
        FILTER ( GENERATESERIES ( 1, 365, 1 ), SEARCH ( [Value] & " day", _t, 1, 0 ) > 0 ),
        [Value]
    )
VAR _HasAdvanceOrCash =
    SEARCH ( "advance", _t, 1, 0 ) > 0
        || SEARCH ( "cash", _t, 1, 0 ) > 0
        || SEARCH ( "COD", _t, 1, 0 ) > 0
        || SEARCH ( "immediate", _t, 1, 0 ) > 0
RETURN
    SWITCH (
        TRUE (),
        _t = "", 5,
        _MaxDays > 60, 4,
        _MaxDays > 30, 3,
        _MaxDays > 0, 2,
        _HasAdvanceOrCash, 1,
        5
    )
```

`Payment Term Group` then translates the 1-5 value into the readable label, so the sort column does not depend on the label column.
</details>

### Business KPIs (From the Anonymized Dataset)

| KPI | Value |
|---|---|
| **Total PO Amount** | EGP 1,493,483,981 |
| **Total Delivered Amount** | EGP 1,220,601,574 |
| **Total Remaining Amount (net)** | EGP 272,882,407 |
| **Overall Completion Rate** | 81.7% |
| **PO Count** | 1,428 |
| **Avg Approval Days** | 6.5 |
| **Open POs / Open Remaining** | 173 / EGP 174,824,254 |
| **Delayed POs (>30 days)** | 107 |
| **Critical Delayed Amount (>60 days)** | EGP 98,862,287 |
| **Flagged POs / Flagged Amount** | 266 / EGP 349,868,236 |

---

## 🛡 Data Quality Engine

Every order is tested against five rules, and the result is stored in `DQ Flags`. A PO can carry more than one flag.

| Rule | Logic | Orders |
|---|---|---|
| **Over-delivered (>100%)** | `Delivery %` is above 100% | 139 |
| **Amount vs qty gap (>5 pts)** | `Delivered Amount ÷ PO Amount` differs from `Delivery %` by more than 5 percentage points | 124 |
| **Delivery status vs qty** | The text status disagrees with the received quantity (for example *Partially Delivered* with 100% received) | 31 |
| **Negative delivered amount** | `Delivered Amount` is below zero | 3 |
| **Location missing** | `Location` equals *Unknown* | 1 |

Flagged orders are listed in the **Detailed Audit Table** with conditional formatting (red for over-delivery, orange for gaps) and can be drilled into line items.

---

## 📋 Dashboard Pages & Features

The report contains **5 visible pages** plus **2 hidden pages** (Tooltip and Drill-through), a navigation sidebar, and two global slicers (**Category** and **Location**) that stay in sync across pages.

---

### Page 1 - 📈 Executive Overview

**KPI Cards:** Total PO Amount · Total Delivered Amount · Total Remaining Amount · Overall Completion Rate % · PO Count · Avg Approval Days

| Visual | Chart Type | Key Finding |
|---|---|---|
| Monthly PO Amount & Completion Rate Trend | Combo (column + line) | April is the peak month; completion dips in February (~69%) and collapses in November because it is a partial month of fresh orders |
| PO Breakdown by Delivery Status | Donut | Fully Delivered 57.14% · Partially Delivered 35.29% · Not Delivered 7.56% |
| Top 10 Locations by PO Amount | Clustered Column | Horizon Business Park (EGP 137M) · Aura North Coast (EGP 94M) · Cedar Heights (EGP 89M); Verve Commercial Mall shows the widest gap between ordered and delivered |

---

### Page 2 - 🧑‍💼 Procurement & Supplier Performance

| Visual | Chart Type | Key Finding |
|---|---|---|
| Buyer Performance: Approval Lead Time vs PO Amount | Bubble / Scatter (size = PO count) with average lines | Average approval time ranges from about 3.6 to 14.4 days across the 12 buyers |
| Supplier Performance Matrix | Matrix with data bars | PO count, value, delivered value, completion %, average approval days, and flagged orders per supplier |

---

### Page 3 - 🚨 Risk & Data Quality Audit

**KPI Cards:** Flagged PO Count · Over-Delivered Count · Negative Amount Count · Amount-Qty Gap Count · Status Mismatch Count · Total Flagged Amount

| Visual | Chart Type | Key Finding |
|---|---|---|
| Detailed Audit Table | Table with conditional formatting | Every flagged PO with supplier, buyer, location, quantities, delivery %, amounts, remaining amount, and its DQ flags |
| **View PO Lines** button | Drill-through | Opens the line items of the selected order |

---

### Page 4 - ⏳ Operations, Aging & Cash Exposure

**KPI Cards:** Open PO Count · Open Remaining Amount · Delayed POs (>30 Days) · Critical Delayed Amount (>60d)

| Visual | Chart Type | Key Finding |
|---|---|---|
| Open Remaining Amount by PO Aging | Column (red for critical) | EGP 99M of EGP 175M open value sits in orders older than 60 days |
| Cash Exposure by Payment Terms | Clustered Bar | Long-term terms carry the largest order value (EGP 830M); advance / cash terms hold EGP 53M of open value on only EGP 104M of orders |
| Spend & Completion Rate (Top 12 Material Categories) | Combo | Rebar and Cement lead spend with high completion; Ceramic, Hardware, and Varity have the lowest completion |

---

### Page 5 - 💡 Executive Insights & Strategic Recommendations

Eight text measures that write themselves from the model and respond to the Category and Location slicers (volume and completion, open versus closed balance, aging, payment terms, top gap location, top open category, top flagged supplier, and data-quality summary). The sentences use whole-number amounts for fast executive reading.

---

### Hidden Pages

| Page | Purpose |
|---|---|
| **TT_Detail** (Tooltip) | Hover over a bar, bubble, or donut slice to see PO amount, completion, PO count, approval days, flagged count, and the delivery-status split for that selection |
| **PO_Lines_Detail** (Drill-through) | Right-click an order → Drill through to see its supplier, line count, totals, and every line with item description, quantities, ship-to location, and last receipt date |

---

### Global Features (All Pages)

- **Navigation sidebar** - one-click switching between the five pages, with hover and selected states.
- **RESET button** - a bookmark that clears all slicers and cross-filters on the current page.
- **Consistent slicers** - Category and Location apply to every page.
- **Cross-filtering** - selecting any chart element filters the rest of the page.
- **Consistent design theme** - clean light canvas with indigo for ordered value, emerald for delivered value, and red / amber reserved for risk and warnings.

| Procurement | Risk & Data Quality |
|---|---|
| ![Procurement](Images/02_procurement.png) | ![Risk and Data Quality](Images/03_risk_dq.png) |

| Operations & Cash | Insights |
|---|---|
| ![Operations and Cash](Images/04_operations_cash.png) | ![Insights](Images/05_insights.png) |

| Tooltip (TT_Detail) | Drill-through (PO_Lines_Detail) |
|---|---|
| ![Tooltip](Images/06_tooltip.png) | ![PO Lines Detail](Images/07_po_lines_detail.png) |

---

## 💡 Key Insights

1. **Completion is healthy but exposure is concentrated** - 81.7% of EGP 1.49B has been delivered, leaving a net undelivered balance of EGP 272.9M. It breaks down as EGP 174.8M on 173 open POs and EGP 100.3M on 441 POs closed with partial or no delivery, less EGP 2.2M of over-delivery credits.

2. **More than half of the open value is already critical** - 107 of 173 open POs are older than 30 days, and orders older than 60 days hold EGP 98.9M, or 57% of the open remaining value. These orders should lead every follow-up meeting.

3. **Payment terms shape the cash risk** - Advance / Cash terms account for 30% of the open remaining value (EGP 53.2M) and long-term terms (>60 days) for 31% (EGP 54.2M). Advance exposure is the one to verify against actual payments, because money may already have left for goods not yet received.

4. **A project that looks late can be a data problem** - Verve Commercial Mall shows the largest delivery gap (EGP 34.8M, 37.0% completion). Part of it comes from a very recent open order, and part from PO 713899, where 100% of the quantity was received but only 1.2% of its value is recorded as delivered. The first is timing; the second is a recording error to fix at the source.

5. **Ceramic is the weakest material line** - It carries the largest open undelivered value (EGP 42.8M) at only 44.5% completion, while Rebar and Cement deliver at 87% and 95%.

6. **Over-delivery is mostly normal bulk-material variance** - 139 orders exceed 100% received, but the average is around 104% and the flagged excess is a small fraction of total order value. Bricks, Cement, and Rebar make up most of them, which supports a tolerance policy (for example ±5%) with approval only above it.

7. **One supplier dominates the flags, and it looks systemic** - Al-Riyada Architectural Fittings Factory Co. has 55 of its 67 POs flagged (82%), all of them amount-versus-quantity gaps. A pattern this uniform points to a pricing or ERP mapping issue rather than supplier behaviour.

8. **Approval speed varies four-fold between buyers** - Average approval time spans about 3.6 to 14.4 days against a 6.5-day average. The fastest buyers also handle the largest order volumes, so the slower tail is a process question, not a workload one.

---

## 🧩 Challenges & Solutions

| Challenge | Solution |
|---|---|
| **74% of the line items (9,536 of 12,839) belong to POs that are not in the header export** | A dedicated `In PO Header` flag and separate measures (`PO Lines Count`, `PO Lines Unmatched Count`) keep financial KPIs on headers only and make the gap visible instead of hiding it. |
| **39 free-text payment terms** | A rule-based DAX classifier that reads the longest credit period, with advance / cash keywords as a fallback, and a separate sort column so the group order never depends on the label. |
| **Net remaining balance did not add up on the Insights page** | The remaining amount is net of over-delivery credits, so open + closed-short exceeded the total. Insight 02 now shows the credit explicitly so every figure reconciles. |
| **Row-level quality rules had to survive anonymization** | Amount and quantity were scaled by a single factor per PO, so every ratio-based rule (over-delivery, gaps, status) returns the same flags before and after. |
| **Right-to-left supplier names broke punctuation inside English sentences** | Text measures wrap the name with Unicode directional isolates so brackets render in the correct order. |

---

## 🔐 Data Privacy & Anonymization

The dataset was **fully anonymized with a Python script** before the report was built:

- Company, project, supplier, buyer, and PO identifiers are replaced by **consistent fictitious values** (the same source value always gets the same new value in both tables).
- `PO Amount` and `Delivered Amount` are multiplied by **one random factor per PO** (between 0.62 and 1.38); quantities get their own factor per PO. Totals and rankings therefore differ from the source, while completion percentages and delivery statuses stay logically consistent.
- **Zero schema changes** - sheet names, column names, data types, table names, and date formats are untouched, so the model refreshes without errors.
- The data-quality rules were re-run on the new numbers and reproduce the original flags exactly.

> Names in this repository are fictitious. Any resemblance to real companies is coincidental.

---

## 🚀 How to Use

1. **Clone or download** this repository to your local machine.
2. **Open Power BI Desktop** (a recent version is recommended).
3. Open `PO Tracking 2026.pbix` from the repository root.
4. If Power BI cannot find the data, point it to the workbook in the `data` folder via:
   `Home → Transform Data → Data Source Settings → Change Source`
5. Click **Refresh** to reload the data, or explore the pre-loaded model directly.
6. Use the **Category** and **Location** slicers (sidebar) to filter every page.
7. **Click any chart element** to cross-filter the page; press **RESET** to clear everything.
8. On **Risk & DQ**, right-click any PO number → **Drill through → PO_Lines_Detail** to read its line items.
9. **Hover** over bars, bubbles, and slices to open the **TT_Detail** tooltip.
10. Read the **Insights** page for the executive summary.

---

## 📁 Repository Structure

```
├── PO Tracking 2026.pbix                      # Power BI Desktop report file
├── README.md                                  # Project documentation (this file)
├── Data/
│   └── PO_Tracking_2026_Portfolio_Data.xlsx   # Anonymized source data (5 sheets)
├── Docs/
│   └── PO_Tracking_2026_Vanguard.pdf          # Full report export (all pages)
└── Images/
    ├── 01_overview.png                        # Screenshot - Executive Overview
    ├── 02_procurement.png                     # Screenshot - Procurement & Supplier Performance
    ├── 03_risk_dq.png                         # Screenshot - Risk & Data Quality Audit
    ├── 04_operations_cash.png                 # Screenshot - Operations, Aging & Cash Exposure
    ├── 05_insights.png                        # Screenshot - Insights
    ├── 06_tooltip.png                         # Screenshot - Tooltip (TT_Detail)
    ├── 07_po_lines_detail.png                 # Screenshot - Drill-through (PO_Lines_Detail)
    └── 08_model_schema.png                    # Model view - star schema
```

---

## ⚠ Limitations & Future Improvements

**Limitations**
- The header export covers about a quarter of the PO numbers that appear in the lines table, so line-level analysis is partial.
- The model has no payment-status field, so advance / cash exposure is an indicator, not a confirmed cash outflow.
- Aging is measured from the latest PO creation date in the data, not from today's date.

**Future improvements**
- Add a supplier-level scorecard (on-time delivery and flag rate trend).
- Publish a Power BI Service version with scheduled refresh and row-level security by project.
- Surface the over-delivery tolerance as a what-if slicer on the Risk page.
- Add a payment-status source to turn advance exposure into a verified figure.

---

*PO Tracking 2026 - Procurement Control & Data Quality Dashboard - Mahmoud Shamoun, Data Analyst Specialist*

---

## 🎯 Final Note

This dashboard was built as part of my data analytics portfolio to demonstrate real-world skills in data modeling, DAX, Power Query, data-quality engineering, and business intelligence reporting using Power BI Desktop.
The dataset is anonymized and modelled on the structure of real procurement exports; all names are fictitious and all amounts are perturbed.
If you found this project useful or insightful, feel free to ⭐ star the repository - it helps others discover it.
Feedback, suggestions, and contributions are always welcome.

"Data is only valuable when it tells a story. This dashboard is that story."
