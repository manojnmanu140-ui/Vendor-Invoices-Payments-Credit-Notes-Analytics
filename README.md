<div align="center">

# 💸 Vendor Invoices, Payments & Credit Notes Analytics

### An end-to-end Power BI + SQL project on accounts-payable performance

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-217346?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-23E0AA?style=for-the-badge)

**[📖 Introduction](#-introduction) · [🛠 Tools Used](#-tools-used) · [🗂 Data Model](#-data-model) · [🔍 SQL EDA](#-sql-exploratory-data-analysis) · [📊 Dashboard](#-dashboard-walkthrough) · [💡 Findings](#-key-findings) · [✅ Conclusion](#-conclusion)**

</div>

---

## 📖 Introduction

Every company that buys from suppliers runs the same cycle: **vendors send invoices → the company pays them → sometimes a credit note adjusts or refunds the bill.** If that cycle is slow or messy, cash flow suffers and vendor relationships get strained.

This project analyses that cycle using a synthetic fintech-style billing dataset. I first explored the data with **SQL** (joins and aggregations), then built a **two-page interactive Power BI dashboard** to answer questions such as:

- 💰 How much have vendors billed, how much has been paid, and how much is still pending or overdue?
- 🏢 Which vendors account for the most billing?
- 💳 Which payment methods do people actually use?
- 📈 How do invoice and credit-note amounts move over time?
- 🔁 Why are credit notes issued, and how much do they reduce what is owed?

> **Dataset:** [Vendor invoices, payments and credit notes](https://databasesample.com/datasets/billing-insights) from databasesample.com. The dataset is **synthetic**, so insights illustrate the analysis approach and are not real business results.

### 🎯 Project Objectives
| # | Objective |
|---|-----------|
| 1 | Clean and understand 5 related tables using SQL |
| 2 | Join the tables and aggregate them to surface payment and vendor insights |
| 3 | Model the data in Power BI and write DAX measures for KPIs |
| 4 | Build an interactive dashboard that a finance team could actually use |

---

## 🛠 Tools Used

| Tool | Purpose |
|------|---------|
| ![SQL](https://img.shields.io/badge/-SQL-4479A1?logo=postgresql&logoColor=white) | Exploratory data analysis: `JOIN`s, `GROUP BY`, aggregate functions |
| ![Power BI](https://img.shields.io/badge/-Power%20BI%20Desktop-F2C811?logo=powerbi&logoColor=black) | Data modelling, DAX measures, interactive visuals |
| **Power Query** | Loading and shaping the five tables |
| **DAX** | KPI measures (see [below](#-dax-measures)) |
| **Date table** | Calendar table used for monthly trend analysis |
| ![GitHub](https://img.shields.io/badge/-GitHub-181717?logo=github) | Version control and portfolio hosting |

---

## 🗂 Data Model

The dataset has **5 tables**, and I added a **`dates`** calendar table for time analysis.

| Table | What it holds |
|-------|---------------|
| `vendors` | The suppliers who send invoices |
| `invoices` | Payment requests from vendors (linked to `vendors`) |
| `payments` | Payments made against invoices (linked to `invoices`) |
| `payment_methods` | How each payment was made, e.g. `credit_card` (linked to `payments`) |
| `credit_notes` | Adjustments or refunds against invoices (linked to `invoices`) |
| `dates` | Calendar table for month-level trends |

```mermaid
erDiagram
    VENDORS ||--o{ INVOICES : "sends"
    INVOICES ||--o{ PAYMENTS : "settled by"
    INVOICES ||--o{ CREDIT_NOTES : "adjusted by"
    PAYMENT_METHODS ||--o{ PAYMENTS : "used in"
    DATES ||--o{ INVOICES : "invoice date"
    DATES ||--o{ CREDIT_NOTES : "credit date"
```

> 📸 *Add a screenshot of your Power BI Model view here:* `![Data model](images/data-model.png)`

---

## 🔍 SQL Exploratory Data Analysis

Before building visuals, I used SQL to understand the data and test my questions. The work focused on **joins** across the five tables and **aggregations** to summarise them.

<details>
<summary><b>👉 Click to see the types of queries I ran</b></summary>

> ⚠️ *These are representative examples. Column names marked with a comment may differ in your schema, so replace them with your actual queries before publishing.*

**1. Total billed per vendor (JOIN + aggregation)**
```sql
SELECT v.name AS vendor,
       COUNT(i.id)   AS invoice_count,
       SUM(i.amount) AS total_billed
FROM vendors v
JOIN invoices i ON i.vendor_id = v.id          -- vendor_id: check column name
GROUP BY v.name
ORDER BY total_billed DESC;
```

**2. Payment status breakdown**
```sql
SELECT payment_status,
       COUNT(*) AS payments
FROM payments
GROUP BY payment_status
ORDER BY payments DESC;
```

**3. Most-used payment methods**
```sql
SELECT pm.method_name,
       COUNT(p.id) AS payment_count
FROM payments p
JOIN payment_methods pm ON pm.id = p.payment_method_id   -- check column name
GROUP BY pm.method_name
ORDER BY payment_count DESC;
```

**4. Credit notes by reason**
```sql
SELECT reason,
       COUNT(id)    AS credit_notes,
       SUM(amount)  AS total_credit
FROM credit_notes
GROUP BY reason
ORDER BY total_credit DESC;
```

**5. Outstanding balance per vendor (multi-table JOIN)**
```sql
SELECT v.name AS vendor,
       SUM(i.amount) - COALESCE(SUM(p.amount), 0) AS pending_balance
FROM vendors v
JOIN invoices i      ON i.vendor_id = v.id
LEFT JOIN payments p ON p.invoice_id = i.id    -- check column names
GROUP BY v.name
ORDER BY pending_balance DESC;
```
</details>

**SQL skills demonstrated:** `INNER JOIN` · `LEFT JOIN` · `GROUP BY` · `SUM / COUNT / AVG` · `COALESCE` · sorting and filtering

---

## 📊 Dashboard Walkthrough

The report has **two pages**, both in a consistent mint-green theme with KPI cards at the top.

> 📸 *Add screenshots here:*
> `![Page 1](images/page1-invoice-payment-performance.png)`
> `![Page 2](images/page2-credit-note-analytics.png)`

### 📄 Page 1: Invoice & Payment Performance

| Visual | Type | What it shows |
|--------|------|---------------|
| **Total Invoice Amount** | KPI card | Total value billed by vendors |
| **Total Invoice** | KPI card | Number of invoices |
| **Amount Paid** | KPI card | Value already settled |
| **Pending Amt** | KPI card | Value billed but not yet paid |
| **Overdue Amt** | KPI card | Pending value past its due date |
| **Avg Amount** | KPI card | Average invoice value |
| **Payment Status** | Pie chart | Share of payments by status |
| **Payment Type** | Column chart | Number of payments per payment method |
| **Invoice Amount by Month** | Line chart | Monthly billing trend |
| **Vendors** | Slicer | Filter the entire page by vendor |

### 📄 Page 2: Credit Note & Adjustment Analytics

| Visual | Type | What it shows |
|--------|------|---------------|
| **Credit Count** | KPI card | Number of credit notes issued |
| **Credit Amount** | KPI card | Total value of credit notes |
| **Refund Amt** | KPI card | Credit notes issued as refunds |
| **Discount Amt** | KPI card | Credit notes issued as discounts |
| **Adjustment Amt** | KPI card | Credit notes issued as adjustments |
| **Total Amount By Vendors** | Bar chart | Vendors ranked by invoiced amount |
| **Pending Amount** | Table | Pending amount per vendor |
| **Credit Notes by Reasons** | Donut chart | Why credit notes are issued |
| **Credit Amount over Time** | Line chart | Monthly credit-note trend |

### 🧮 DAX Measures

These are the measures built in the model:

| Table | Measures |
|-------|----------|
| `invoices` | `Total Invoice Amount` · `total_invoice` · `Total Amount Paid` · `Pending Balance` · `Overdue Balance` · `Average Invoice Amount` |
| `payments` | `Pending Amount` |
| `credit_notes` | `Total Credit Notes` · `Total Credit Note Amount` · `Refund Amount` · `Discount Amount` · `Adjustment Amount` |

<details>
<summary><b>👉 Example DAX (replace with your exact formulas)</b></summary>

```DAX
Total Invoice Amount = SUM ( invoices[amount] )

Average Invoice Amount = AVERAGE ( invoices[amount] )

Pending Balance = [Total Invoice Amount] - [Total Amount Paid]
```
</details>

### 🖱 How to Use the Dashboard
1. **Pick a vendor** in the Vendors slicer on Page 1. Every card and chart updates.
2. **Click a slice** in the pie or donut chart to cross-filter the other visuals.
3. **Click a column** in the Payment Type chart to see how that method affects the numbers.
4. **Switch pages** using the page tabs at the bottom of Power BI.

---

## 💡 Key Findings

> 📝 **Fill-in note:** insights below are structured around what each visual answers. Replace the `___` blanks with the actual numbers from your dashboard before publishing. Specific numbers make a README far more convincing to recruiters.

### 1️⃣ Billing & Cash Flow
- Vendors billed a total of **`___`** across **`___`** invoices, with an average invoice of **`___`**.
- **`___`** has been paid, leaving **`___`** pending, of which **`___`** is already **overdue**.
- 👉 *So what?* Overdue balances are the first thing a finance team should chase to protect vendor relationships.

### 2️⃣ Vendor Concentration
- The top vendor, **`___`**, accounts for **`___%`** of total billing.
- The top 3 vendors together make up **`___%`**.
- 👉 *So what?* Heavy reliance on a few suppliers is a dependency risk worth monitoring.

### 3️⃣ Payment Behaviour
- The most-used payment method is **`___`** (**`___`** payments), followed by **`___`**.
- **`___%`** of payments are `___` (paid / pending / failed), as shown in the payment status pie chart.
- 👉 *So what?* Preferred methods help decide where to invest in payment processing.

### 4️⃣ Time Trends
- Invoice amounts peaked in **`___`** and were lowest in **`___`**.
- Credit-note activity peaked in **`___`**.
- 👉 *So what?* Seasonal peaks help forecast cash needs.

### 5️⃣ Credit Notes & Adjustments
- **`___`** credit notes worth **`___`** were issued, split into refunds (**`___`**), discounts (**`___`**) and adjustments (**`___`**).
- The most common reason for a credit note is **`___`**.
- 👉 *So what?* Frequent credit notes for the same reason point to a fixable root cause, such as billing errors or returns.

---

## ✅ Conclusion

This project took raw billing data from five tables to a decision-ready dashboard. SQL joins and aggregations helped me understand how vendors, invoices, payments and credit notes connect. Power BI then turned that into a clear view of **what has been billed, what has been paid, what is still owed, and how credit notes change the picture.**

**Recommendations a finance team could take from this analysis:**
1. 🎯 Prioritise overdue invoices, starting with the largest vendors.
2. 🤝 Review dependency on top vendors and diversify if concentration is high.
3. 💳 Standardise on the most-used payment methods to simplify reconciliation.
4. 🔎 Investigate the top credit-note reason to cut avoidable adjustments.

**Possible next steps:** add payment-delay (days-to-pay) analysis, a vendor reliability score, and a page for DPO (days payable outstanding).

---

## 📁 Repository Structure

```
📦 vendor-invoice-analytics
 ┣ 📂 images/                 # dashboard & model screenshots
 ┣ 📂 sql/                    # SQL EDA scripts
 ┣ 📜 Vendor_invoices__payments_and_credit_notes_dataset.pbix
 ┗ 📜 README.md
```

### ▶️ Run it Yourself
1. Download the `.pbix` file from this repo.
2. Open it in **[Power BI Desktop](https://powerbi.microsoft.com/desktop/)** (free, Windows).
3. Explore both pages and use the slicers and cross-filtering.

---

## 👤 About Me

**`Your Name`**: aspiring Data / BI Analyst

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/your-profile)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/your-username)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:your.email@example.com)
[![Resume](https://img.shields.io/badge/Resume-23E0AA?style=for-the-badge&logo=readme&logoColor=black)](link-to-your-resume)

<div align="center">

⭐ *If you found this project useful, please give it a star!* ⭐

</div>
