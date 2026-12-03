<div align="center">

📂 **Project Link:** [https://drive.google.com/file/d/1HnvepfnEhPus0dl2ipXaa_zcaAA1haZO/view](https://drive.google.com/file/d/1HnvepfnEhPus0dl2ipXaa_zcaAA1haZO/view)

</div>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=240&color=14238C&text=HDFC%20Bank&fontSize=62&fontColor=ffffff&fontAlignY=36&desc=Banking%20Performance%20Dashboard%20%E2%80%A2%20Power%20BI%20Main%20Project&descSize=20&descAlignY=58&animation=fadeIn" alt="HDFC Bank Banking Performance Dashboard banner" width="100%">

### 🔷 Deposits vs Targets · Loan Portfolio · Branch Performance

**Data Modeling · DAX Measures · Drill-Down · Slicers · Maps · Scorecards**

<br>

Created with 💙 by **✨ Vaidehi Vyas ✨**

<br>

![Power BI](https://img.shields.io/badge/Power_BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Pages](https://img.shields.io/badge/Report_Pages-3-14238C?style=for-the-badge)
![Tables](https://img.shields.io/badge/Model_Tables-7-004C8F?style=for-the-badge)
![Visuals](https://img.shields.io/badge/Data_Visuals-51-E31837?style=for-the-badge)

![Status](https://img.shields.io/badge/Status-Completed-16A34A?style=flat-square)
![Made in](https://img.shields.io/badge/Made_in-India-F97316?style=flat-square)
![Author](https://img.shields.io/badge/Author-Vaidehi_Vyas-0F172A?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-EAB308?style=flat-square)

<br>

[![View Project File](https://img.shields.io/badge/📂_View_Project_File-Google_Drive-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1HnvepfnEhPus0dl2ipXaa_zcaAA1haZO/view?usp=sharing)

<br>

> 💬 *A bank's health shows up when deposits, loans, and branch results sit side by side against their targets.*

</div>

<br>

<div align="center">

### 🧭 Quick Navigation

[📌 Overview](#overview) · [✨ Features](#key-features) · [🧮 Data Model](#part-a--data-model--measures) · [📊 Dashboard Pages](#dashboard-pages) · [🎨 Theme](#part-e--theme-navigation--layout) · [💡 Insights](#results--insights) · [🐞 Quirks](#known-quirks--fixes) · [👩‍💻 Author](#author)

</div>

<br>

<div align="center">

| 📄 **3** | 🗂️ **7** | 🎛️ **19** | 📈 **51** | 🧮 **24** |
|:-:|:-:|:-:|:-:|:-:|
| Report pages | Model tables | Slicers | Data visuals | Measures used |

</div>

<br>

### ⚡ At a Glance

<div align="center">

| 🎯 Deposit Achievement | 💵 Above Target By | 🏦 Total Loan Book | 📉 Loan Book YoY | ⚠️ NPA vs Last Year |
|:-:|:-:|:-:|:-:|:-:|
| **109.4%**<br>of target | **₹20.43 Cr**<br>deposits over target | **₹12,391 Cr**<br>vs ₹12,580 Cr | **−1.51%**<br>year over year | **+0.05%**<br>overall NPA % |

</div>

> [!NOTE]
> The figures above come from the **Key Insights** text written on the Deposits and Loan Portfolio pages. Those lines are typed text, not live measures, so they do not change when a slicer is used. See [Known Quirks & Fixes](#known-quirks--fixes).

---

## 📚 Table of Contents

<table>
<tr>
<td valign="top">

1. [📌 Overview](#overview)
2. [🎯 Problem Statement](#problem-statement)
3. [✨ Key Features](#key-features)
4. [🗂️ Project Structure](#project-structure)
5. [🔄 Project Workflow](#project-workflow)
6. [🧮 Part A — Data Model & Measures](#part-a--data-model--measures)
7. [📊 Dashboard Pages](#dashboard-pages)

</td>
<td valign="top">

8. [🎨 Part E — Theme, Navigation & Layout](#part-e--theme-navigation--layout)
9. [🛠️ Tech Stack](#tech-stack)
10. [💡 Results & Insights](#results--insights)
11. [🐞 Known Quirks & Fixes](#known-quirks--fixes)
12. [🚀 Advantages](#advantages)
13. [📜 License](#license)
14. [👩‍💻 Author](#author)
15. [🙏 Acknowledgements](#acknowledgements)

</td>
</tr>
</table>

---

## 📌 Overview

**HDFC Bank – Banking Performance Dashboard** is a hands-on **Microsoft Power BI** report (`p3_hdfc.pbix`) built around one idea: banking data becomes useful when **deposits, loans, and branch results can be compared against targets and filtered with one click**.

Across three report pages, the file turns a star-schema banking model into KPI cards, drill-down charts, geographic maps, and branch scorecards.

> [!TIP]
> New here? Start with **Deposits vs Targets** for the headline numbers, then use the left navigation rail to open **Loan Portfolio** and **Branch Performance**.

### 🎯 This project is designed to

| | Goal |
|:-:|------|
| 🧱 | Model banking data as a **star schema** with 4 dimension tables and 3 fact tables |
| 🎯 | Compare **actual deposits against targets** with Achievement %, Variance, and YoY Growth % |
| 🏦 | Break the **loan portfolio** down by product, status, region, zone, and branch, with NPA % and EMI collection |
| 🏢 | Rank **branches** by deposits, loan book, achievement, and transactions |
| 🔍 | Provide **drill-down** from Year to Quarter to Month, and from Region to Zone to City to Branch |
| 🗺️ | Map **deposits, loan exposure, and branch network performance** across India |
| 🏆 | Highlight the **best performing branch** with its zone and achievement on the branch page |
| 🎨 | Apply a consistent **HDFC navy-blue and red** look with a left navigation rail on every page |

---

## 🎯 Problem Statement

> **Objective:** Given a bank's accounts, branches, products, loan repayments, transactions, and deposit targets, use Power BI to model the data, measure performance against targets, and present the findings on an interactive, multi-page dashboard.

The raw data looks like everyday banking records: who deposited what, which loans are being repaid, and how each branch is doing. The task is to let Power BI turn those records into answers for bank managers.

<div align="center">

| 🔷 Page | Type | What it holds |
|:--------|:----:|:--------------|
| `Deposits vs Targets` | Dashboard | 4 KPI cards, 7 slicers, 4 charts, a map, a branch table, and a Key Insights box |
| `Loan Portfolio` | Dashboard | 4 KPI cards, 6 slicers, 5 charts, a map, a drill-down matrix, and 4 insight lines |
| `Branch Performance` | Dashboard | 4 KPI cards, 6 slicers, 5 charts, a map, a scorecard, and a Best Performing Branch card |

</div>

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 📑 **Three Themed Pages** | Deposits, Loans, and Branches, each with its own header banner |
| 🧭 **Page Navigator** | A left-hand navigator switches between the three pages |
| 🔢 **Live KPI Cards** | Deposits, target, achievement, YoY growth, loan book, EMI, NPA, and branch KPIs update with every filter |
| 🎯 **Target Tracking** | `Deposit Target`, `Achievement %`, and `Variance` sit beside actual deposits |
| 🔍 **Drill-Down** | Trends drill Year › Quarter › Month; matrices and bar charts drill Region › Zone › City › Branch |
| 🎚️ **Slicers** | Financial Year, Quarter, Month, Region, Zone, City, Branch, Branch Type, and Product |
| 🧹 **Clear Filters Button** | One button resets every slicer on the Deposits and Loan pages |
| 🗺️ **Maps** | Each page has a map (deposits by city, loan exposure by state, branch network by state) |
| 🏆 **Branch Ranking** | `Branch Rank` and `Best Branch` measures power the scorecard and the highlight card |
| 💡 **Insight Text** | Key findings are written on the Deposits and Loan Portfolio pages |
| 🖼️ **Branded Look** | HDFC logo banner, navy header bars, and icon set for each KPI |

---

## 🗂️ Project Structure

```
hdfc-bank-dashboard/
│
├── 📊 p3_hdfc.pbix                   Main Power BI report (3 pages)
│   ├── 💰 Deposits vs Targets        KPI cards, 7 slicers, charts, map, branch table
│   ├── 🏦 Loan Portfolio             Loan KPIs, treemap, matrix, EMI trend, map
│   ├── 🏢 Branch Performance         Branch KPIs, hierarchy chart, scorecard, map
│   └── 🧮 Data model                 7 tables (4 dimensions, 3 facts)
│
└── 📝 README.md                      Project documentation
```

---

## 🔄 Project Workflow

```mermaid
flowchart TD
    A[📥 Banking source data] --> B[🧹 Power Query: load and clean tables]
    B --> C[🧱 Star-schema data model: 7 tables]
    C --> D[🧮 DAX measures: 24 measures]
    D --> E[💰 Deposits vs Targets]
    D --> F[🏦 Loan Portfolio]
    D --> G[🏢 Branch Performance]
    E --> H[💡 Insights & Recommendations]
    F --> H
    G --> H

    style A fill:#DDE3F0,stroke:#14238C,color:#14238C
    style B fill:#DDE3F0,stroke:#14238C,color:#14238C
    style C fill:#004C8F,stroke:#14238C,color:#FFFFFF
    style D fill:#004C8F,stroke:#14238C,color:#FFFFFF
    style E fill:#14238C,stroke:#0B1560,color:#FFFFFF
    style F fill:#14238C,stroke:#0B1560,color:#FFFFFF
    style G fill:#14238C,stroke:#0B1560,color:#FFFFFF
    style H fill:#E31837,stroke:#9C0F25,color:#FFFFFF
```

---

## 🧮 Part A — Data Model & Measures

The model is a **star schema**: fact tables hold the events (loan repayments, transactions, deposit targets) and dimension tables describe who, where, what, and when.

### 📋 Tables

| Type | Table | Used for |
|:----:|-------|----------|
| 🔷 Dimension | `DimDate` | Financial Year, FY Quarter, Month Label, Month-Year; also holds almost all measures |
| 🔷 Dimension | `DimBranch` | Branch name, City, State, Region, Zone, Branch Type, Deposit Band, NPA Band |
| 🔷 Dimension | `DimProduct` | Product name (Savings, Business Loan, and other products) |
| 🔷 Dimension | `DimAccount` | Account details |
| 🟣 Fact | `FactLoanRepayments` | Loan repayments and `LoanStatus` |
| 🟣 Fact | `FactTransactions` | Transactions and `TransactionType` |
| 🟣 Fact | `BranchDepositTargets` | Branch-level deposit targets; also holds the `TOTAL BRANCHES` measure |

<details>
<summary><b>🧮 Click to expand — Measures used by the visuals</b></summary>

<br>

| Group | Measures |
|-------|----------|
| 💰 **Deposits** | `Total Deposits`, `Total Deposits Card`, `Deposit Target`, `Deposit Target Card`, `Achievement %`, `Variance`, `YoY Growth %` |
| 🏦 **Loans** | `Loan Book (Cr)`, `Loan Book Card`, `Outstanding (Cr)`, `Active Loans`, `NPA %` |
| 💳 **EMI** | `EMI Collection (Cr)`, `EMI Card` |
| 🔁 **Transactions** | `Total Transactions`, `Txn KPI`, `Avg Txn KPI`, `Share Text`, `Type Label` |
| 🏆 **Branch Ranking** | `Branch Rank`, `Best Branch`, `Best Branch Zone`, `Best Branch Ach Text`, `TOTAL BRANCHES` |

> [!NOTE]
> Almost every measure lives in the `DimDate` table; only `TOTAL BRANCHES` sits in `BranchDepositTargets`. The list above is grouped by purpose rather than by table.

</details>

---

## 📊 Dashboard Pages

> 👇 Each page below is collapsible — click a title to open it.

<details>
<summary><b>💰 Page 1 — Deposits vs Targets</b> &nbsp;·&nbsp; <i>are we ahead of the deposit target, and where?</i></summary>

<br>

A **1280 × 854** canvas with a navy header and left navigation rail.

#### 🔢 KPI Cards

| KPI | Measure |
|-----|---------|
| Total Deposits | `Total Deposits Card` |
| Deposit Target | `Deposit Target Card` |
| Achievement | `Achievement %` |
| YoY Growth | `YoY Growth %` |

#### 📈 Charts & Table

| Visual | Fields | Type |
|--------|--------|:----:|
| Actual Deposits vs Target (Monthly) | `MonthLabel` × `Total Deposits`, `Deposit Target` | Clustered column |
| Deposit Trend | Financial Year › FY Quarter › Month × `Total Deposits` | Line (drill-down) |
| Deposits by Product Type | `ProductName` × `Total Deposits` | Donut |
| Geographic Deposit Distribution (₹ Cr) | `City` × `Total Deposits` | Map |
| Branch table | Branch, City, Region, Zone × `Total Deposits`, `Deposit Target`, `Variance`, `Achievement %` | Table |
| Key Insights | Four written findings | Text box |

#### 🎚️ Slicers

`Financial Year` · `Quarter` · `Month` · `Region` · `Zone` · `Branch` · `Product`

#### 🧱 Page Layout

```
┌────────┬─────────────────────────────────────────────────────────┐
│        │       HDFC Bank - Deposits Vs Target Dashboard          │
│  NAV   ├─────────────────────────────────────────────────────────┤
│  RAIL  │ Year │ Qtr │ Month │ Region │ Zone │ Branch │ Product ⟲ │
│        ├──────────┬──────────┬──────────┬────────────────────────┤
│ 3 page │ Total    │ Deposit  │ Achieve- │ YoY Growth %           │
│ links  │ Deposits │ Target   │ ment %   │                        │
│        ├──────────┴────┬─────┴──────┬───┴────────┬───────────────┤
│        │ Monthly       │ Deposit    │ Deposits   │ Geographic    │
│        │ actual vs     │ trend      │ by product │ map           │
│        │ target        │ (drill)    │ (donut)    │               │
│        ├───────────────┴────────────┴────────────┤               │
│        │ Branch table (deposit, target, variance)├───────────────┤
│        │                                         │ Key Insights  │
└────────┴─────────────────────────────────────────┴───────────────┘
```

</details>

<details>
<summary><b>🏦 Page 2 — Loan Portfolio</b> &nbsp;·&nbsp; <i>how big is the loan book, and how healthy is it?</i></summary>

<br>

A **1920 × 1300** page titled **HDFC Bank – Loan Portfolio Breakdown**.

#### 🔢 KPI Cards

| Card | Measure |
|------|---------|
| TOTAL LOAN BOOK | `Loan Book Card` |
| ACTIVE LOANS | `Active Loans` |
| EMI COLLECTION | `EMI Card` |
| NPA % | `NPA %` |

#### 📈 Charts & Matrix

| Visual | Fields | Type |
|--------|--------|:----:|
| Loan Portfolio by Product (₹ Cr) | `ProductName` × `Loan Book (Cr)` | Treemap |
| Outstanding Loan Amount by Product (₹ Cr) | `ProductName` × `Outstanding (Cr)` | Clustered bar |
| EMI Collection Trend | Financial Year › FY Quarter × `EMI Collection (Cr)` | Line (drill-down) |
| Loan Exposure by Geography (₹ Cr) | `State`, `NPA Band` × `Loan Book (Cr)` | Map |
| Loan Status Distribution | `LoanStatus` × `Loan Book (Cr)` | Donut |
| Loan Portfolio Matrix | Region › Zone › Branch × `Loan Book (Cr)`, `Outstanding (Cr)`, `EMI Collection (Cr)`, `NPA %` | Matrix (drill-down) |

#### 🎚️ Slicers

`Financial Year` · `Quarter` · `Region` · `Zone` · `Branch` · `Product`, plus a **Clear Filters** button

#### 💡 Insights written on the page

| 💙 Insight |
|-----------|
| **Business Loan** contributes the highest share of the portfolio at **20.3%** |
| **West Region** has the highest loan exposure at **₹5,918 Cr** |
| Total Loan Book **declined by 1.51%** year over year (**₹12,391 Cr** vs **₹12,580 Cr**) |
| Overall NPA % **increased by 0.05%** versus the previous year |

</details>

<details>
<summary><b>🏢 Page 3 — Branch Performance</b> &nbsp;·&nbsp; <i>which branches perform best, and why?</i></summary>

<br>

A **1920 × 1280** page titled **HDFC Bank – Branch Performance Dashboard**. It is also the page the report was **saved on**.

#### 🔢 KPI Cards

| Card | Measure |
|------|---------|
| TOTAL BRANCHES | `TOTAL BRANCHES` |
| Transactions | `Txn KPI` |
| Average Transactions | `Avg Txn KPI` |
| 🏆 BEST PERFORMING BRANCH | `Best Branch`, `Best Branch Zone`, `Best Branch Ach Text` |

#### 📈 Charts & Scorecard

| Visual | Fields | Type |
|--------|--------|:----:|
| Branch Network Performance (Total Deposits ₹ Cr) | `State`, `Deposit Band` × `Total Deposits` | Map |
| Revenue by Branch Hierarchy | Region › Zone › City › Branch × `Total Deposits` | Clustered bar (drill-down) |
| Transactions Trend | `MonthYear` × `Total Transactions` | Line (drill-down) |
| Transaction Type Distribution | `TransactionType` × count of `TransactionID` | Donut |
| Transaction share table | `TransactionType` × `Share Text`, `Type Label` | Table |
| Branch Type Performance (₹ Cr) | `Branch Type` × `Total Deposits`, `Loan Book (Cr)` | Clustered column |
| Branch Performance Scorecard | Region › Zone › City › Branch × `Total Deposits`, `Loan Book (Cr)`, `Achievement %`, `Branch Rank` | Matrix (drill-down) |

#### 🎚️ Slicers

`Financial Year` · `Quarter` · `Region` · `Zone` · `City` · `Branch Type`

#### 🧱 Page Layout

```
┌────────┬─────────────────────────────────────────────────────────┐
│        │         HDFC Bank – Branch Performance Dashboard        │
│  NAV   ├─────────────────────────────────────────────────────────┤
│  RAIL  │ Year │ Qtr │ Region │ Zone │ City │ Branch Type         │
│        ├────────┬──────────┬───────────┬─────────────────────────┤
│ 3 page │ Total  │ Txn KPI  │ Avg Txn   │ 🏆 Best performing      │
│ links  │ Branch │          │ KPI       │ branch (zone, achieve.) │
│        ├────────┴──┬───────┴───────────┴─────┬───────────────────┤
│        │ Branch    │ Revenue by branch       │ Transactions      │
│        │ network   │ hierarchy (drill-down)  │ trend (drill)     │
│        │ map       ├────────────┬────────────┼───────────────────┤
│        │           │ Txn type   │ Share      │ Branch type       │
│        │           │ donut      │ table      │ performance       │
│        ├───────────┴────────────┴────────────┴───────────────────┤
│        │ Branch Performance Scorecard (Region › Zone › City ›…)  │
└────────┴─────────────────────────────────────────────────────────┘
```

</details>

---

## 🎨 Part E — Theme, Navigation & Layout

<div align="center">

![14238C](https://img.shields.io/badge/-%2314238C-14238C?style=for-the-badge)
![004C8F](https://img.shields.io/badge/-%23004C8F-004C8F?style=for-the-badge)
![1E2A8A](https://img.shields.io/badge/-%231E2A8A-1E2A8A?style=for-the-badge)
![E31837](https://img.shields.io/badge/-%23E31837-E31837?style=for-the-badge)
![FFC000](https://img.shields.io/badge/-%23FFC000-FFC000?style=for-the-badge)
![DDE3F0](https://img.shields.io/badge/-%23DDE3F0-DDE3F0?style=for-the-badge)

</div>

| Setting | Value |
|---------|-------|
| 🎨 Base theme | Fluent 2 (`Fluent2-CY26SU10`) |
| 🔷 Navy | `#14238C` for header bars, left rail, and navigator |
| 🌊 Blue | `#004C8F` for visual accents |
| ❤️ Red | `#E31837` for highlights |
| ✍️ Insights heading | `#2D3FE0` |
| 📐 Page sizes | 1280 × 854 (Deposits) · 1920 × 1300 (Loan) · 1920 × 1280 (Branch) |
| 🔠 Title font | Bold white, 18 pt on Deposits · 32 pt on the other two pages |
| 🧭 Navigation | Left rail with a page navigator and a *Clear Filters* button |
| 🖼️ Assets | HDFC Bank logo banner, *Data as on 30 Apr 2025* banner, Key Insights banner, and KPI / navigation icons |

---

## 🛠️ Tech Stack

<div align="center">

![Power BI](https://img.shields.io/badge/Power_BI-Desktop-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-14238C?style=flat-square)
![Star Schema](https://img.shields.io/badge/Data_Model-Star_Schema-004C8F?style=flat-square)
![Theme](https://img.shields.io/badge/Theme-HDFC_Navy-E31837?style=flat-square)

</div>

| Tool | Purpose |
|------|---------|
| **Microsoft Power BI Desktop** | Report and dashboard authoring |
| **Data Modeling** | Star schema with 4 dimensions and 3 facts |
| **DAX** | Measures for deposits, targets, achievement, loans, NPA, EMI, transactions, and branch ranking |
| **Visuals** | Card, Slicer, Clustered column / bar, Line, Donut, Treemap, Map, Table, Matrix, Page navigator, Action button, Text box |
| **Interactions** | Drill-down, cross-filtering, Clear Filters button, page navigation |

---

## 💡 Results & Insights

*(Figures are the ones written into the report's insight text.)*

| | Insight |
|:-:|---------|
| 🎯 | Total deposits **exceeded the target by ₹20.43 Cr**, an achievement of **109.4%** |
| 💰 | **Savings Accounts** contribute the highest share of deposits at **25.27%** |
| 🧭 | **West** and **South** are the top regions for deposit mobilisation |
| 🏙️ | **Branch 17 (Mumbai)** has the highest deposit amount among all branches |
| 🏦 | **Business Loan** is the largest part of the loan portfolio at **20.3%** |
| 📍 | **West Region** has the highest loan exposure at **₹5,918 Cr** |
| 📉 | The Total Loan Book **declined by 1.51%** year over year, from **₹12,580 Cr** to **₹12,391 Cr** |
| ⚠️ | Overall **NPA % rose by 0.05%** versus the previous year |

> [!TIP]
> Pick a Financial Year and Region on one page, then switch pages to see how the same slice looks for deposits, loans, and branches.

---

## 🐞 Known Quirks & Fixes

> [!WARNING]
> A few spots in the report behave unexpectedly. They are documented here as fixes or learning exercises.

<details>
<summary><b>🔧 Click to expand the full list (8 items)</b></summary>

<br>

| Area | Item | Issue | Suggested Fix |
|------|------|-------|---------------|
| Insight text | Deposits and Loan pages | The insight lines (109.4%, ₹20.43 Cr, −1.51%, and others) are typed text, so they do not update with slicers | Replace them with measure-driven text or card visuals |
| Chart title | *Revenue by Branch Hierarchy* | The chart plots `Total Deposits`, not revenue | Rename it *Deposits by Branch Hierarchy* |
| Column names | `Region` vs `Region 5` | Page 1 slicers use `DimBranch[Region]`, while pages 2 and 3 use a column called `Region 5` | Keep one region column and rename it `Region` |
| Titles | Spacing and typos | The Deposits title has double spaces, a Loan chart title starts with a hidden tab, and the Transactions Trend title has no closing bracket | Retype those titles |
| Page sizes | Canvas | Deposits is **1280 × 854**, while the other pages are **1920 wide** | Resize all pages to the same canvas |
| Data model | Measure home | Almost every measure sits in `DimDate`, and `TOTAL BRANCHES` sits in `BranchDepositTargets` | Create one `Measure` table and move all measures there |
| Page order | Saved page | The report was saved on **Branch Performance**, so it opens on the last page | Select **Deposits vs Targets** and save again |
| Theme | No custom theme file | Navy, blue, and red are set visual by visual on top of Fluent 2 | Save the palette as a JSON theme so new visuals match |

</details>

---

## 🚀 Advantages

<div align="center">

| 🔗 End-to-End | ⚡ Interactive | 🎯 Target Focused | 🧭 Easy Navigation |
|:-:|:-:|:-:|:-:|
| Source tables to star schema to dashboard | Slicers, drill-down, and a Clear Filters button | Achievement %, Variance, and YoY Growth beside actuals | A left rail links all three pages |

| 🗺️ Location Aware | 🏆 Branch Ranking | 🧮 Reusable Logic | 🧱 Extensible |
|:-:|:-:|:-:|:-:|
| Maps for deposits, loans, and branches | Best branch and rank in one place | Measures live in the model, so every page shares one definition | Easy to add customer, risk, or forecasting pages |

</div>

---

## 📜 License

This project is licensed under the **MIT License**.

```
MIT License — Free to use, modify, and distribute with attribution.
```

---

## 👩‍💻 Author

<div align="center">

### **Vaidehi Vyas**

*Power BI & Data Analytics Learner · India* 🇮🇳

[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github)](https://github.com/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/)
[![Project File](https://img.shields.io/badge/Project_File-Google_Drive-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1HnvepfnEhPus0dl2ipXaa_zcaAA1haZO/view?usp=sharing)

**Skills:** Power BI · Data Modeling · DAX · Dashboards · Slicers · Banking Analytics

</div>

---

## 🙏 Acknowledgements

- [Microsoft Power BI Documentation](https://learn.microsoft.com/power-bi/) — Official reference
- [DAX Guide](https://dax.guide/) — Function reference
- [SQLBI](https://www.sqlbi.com/) — Data modeling and DAX tutorials
- [HDFC Bank](https://www.hdfcbank.com/) — Brand inspiration for the navy-and-red look
- [Stack Overflow](https://stackoverflow.com/) — Problem-solving support

<br>

<div align="center">

### ⭐ Thank you for visiting! ⭐

*Made with 💙 by **Vaidehi Vyas** — If this project helped you, consider giving it a star*

*Last updated: 30 November 2026*

<img src="https://capsule-render.vercel.app/api?type=waving&height=140&color=14238C&section=footer" alt="footer wave" width="100%">

</div>

---

<div align="center">

📂 **Project Link:** [https://drive.google.com/file/d/1HnvepfnEhPus0dl2ipXaa_zcaAA1haZO/view](https://drive.google.com/file/d/1HnvepfnEhPus0dl2ipXaa_zcaAA1haZO/view)

</div>
