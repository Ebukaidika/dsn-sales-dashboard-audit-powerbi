# DSN Retail Sales Dashboard Audit (Power BI)

A data auditing and dashboard reconstruction project completed for the **DSN (Data Science Nigeria) Data Analytics track** selection process. The objective was to audit an existing retail management dashboard, uncover data integrity issues, clean the underlying dataset in **Power Query**, and deliver accurate, decision-ready insights.

---
## 📊 Dashboard Preview (Before vs. After Audit)

### 1. Original Management Dashboard (Provided for Audit)
![Original Management Dashboard](<DSN Original dasboard.jpg>)

**Key issues uncovered in the original report:**
- **Inflated headline metrics:** Reported **₦47.50M** revenue and **₦16.62M** profit due to duplicates, missing unit costs, and flawed calculations.
- **Inconsistent state & category labels:** Split entries across casing/naming variants (`Lagos`, `Lagos `, `LAGOS` and `Accessories`, `accessories`, `Accessory`), distorting totals.
- **Misleading Management Summary:** Claimed *"Abuja is the most profitable market"*, *"Higher discounting is improving profitability"*, and *"Online has the lowest return risk"*.

---

### 2. Audited & Rebuilt Dashboard (Power BI)
![Audited DSN Sales Dashboard](<DSN Sales Dashboard_2.jpg>)

**What changed after Power Query cleaning & validation:**
- **Accurate financials:** **₦46.68M** revenue, **₦14.59M** profit, **₦32.09M** COGS, **420** orders, **179** customers, and **8.57%** overall return rate.
- **Corrected regional leader:** **Lagos** is the #1 market (**₦4.6M** profit), ahead of Kano (₦3.2M), Ibadan (₦2.7M), Port Harcourt (₦2.3M), and Abuja (₦1.7M).
- **Verified category & channel truth:** **Electronics** drives **61.59%** of profit (led by **Smartphones at ₦5.4M**), and **In-store** has the lowest return risk (**6.44%** vs. Online **9.70%** and WhatsApp **11.90%**).
---

## 🧹 Data Cleaning & Validation
Before rebuilding any visuals, the raw dataset was audited and cleaned using **Power Query**:
- **Resolved Missing Values:** Identified and filled blank entries in the `Unit Cost` column using product-specific pricing references.
- **Removed Duplicates:** Purged duplicate rows to eliminate inflated order and revenue counts.
- **Corrected Revenue Calculation:** Replaced the original inaccurate reported revenue logic with a validated calculation.

---

## 📈 Key Findings & Corrected Insights

| Metric / Area | Validated Result | Audit Correction / Insight |
| :--- | :--- | :--- |
| **Total Revenue** | **₦46.68M** | Rebuilt on deduplicated, validated records |
| **Total Profit** | **₦14.59M** | With **₦32.09M COGS** across **420 orders** & **179 customers** |
| **Top Profitable State** | **Lagos (~₦4.6M)** | Corrected prior misconception about Abuja (**₦1.7M**); followed by Kano (₦3.2M), Ibadan (₦2.7M), and Port Harcourt (₦2.3M) |
| **Top Product Category** | **Electronics (61.59% of profit)** | Outperformed Home (25.18%) and Accessories (13.23%) |
| **Top 5 Products by Profit** | **Smartphone (₦5.4M)** | Followed by Power Bank (₦1.9M), Earbuds (₦1.7M), Standing Fan (₦1.7M), and Blender (₦1.3M) |
| **Discount Impact** | **0% discount = ~₦5.64M profit** | Debunked the claim that higher discounting improves profitability |
| **Return Rate by Channel** | **In-store: 6.44%** | Lowest return risk vs. **Online (9.70%)** and **WhatsApp (11.90%)**; overall return rate **8.57%** |
| **Monthly Peak / Dip** | **May (₦7.01M rev) / Aug (₦3.17M rev)** | Profit peaked in January (**₦2.13M**) and dipped in August (**₦1.01M**) |

---

## 🛠️ Tools Used
- **Microsoft Power BI** (Data modeling & dashboard design)
- **Power Query** (Data auditing, cleaning, deduplication, and transformation)

---

## 👤 Author
**Chukwuebuka Isaac Idika**  
Mechanical Engineer & Data Analyst  
- Challenge: DSN (Data Science Nigeria) Data Analytics Track Selection
