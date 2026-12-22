# Product Sales Strategy Analysis

**Author:** Grace Eneh Ogwuche  
**Tools:** Python (`pandas`), Jupyter Notebook, Data Visualisation  

---

## 📌 Project Overview
Six weeks after launching a new line of creative office stationery, Pens and Printers tested three distinct customer outreach strategies: Email, Call, and Email + Call, across 15,000 customers. This project validates and cleans the raw sales data, evaluates revenue and unit sales performance across channels and over time, and delivers data-backed recommendations along with a core weekly metric to maximise revenue while minimising sales team effort.


---

## 🧹 Data Validation & Cleaning
The raw dataset (`product_sales.csv`) contains **15,000 rows and 8 columns** (`week`, `sales_method`, `customer_id`, `nb_sold`, `revenue`, `years_as_customer`, `nb_site_visits`, `state`). The following validation and cleaning steps were performed:

1. **Missing Value Imputation:** Identified **1,074 missing values (>5%)** in the `revenue` column and applied **mean imputation** (rounded to 2 decimal places). Verified zero missing values across all remaining columns.
2. **Category Standardisation:** Standardised inconsistent casing and spelling in `sales_method` (such as `email` and `em + call`) into three clean categories: `Call`, `Email`, and `Email + Call`.
3. **Data Type Verification:** Confirmed `week`, `nb_sold`, `years_as_customer`, `nb_site_visits`, and `revenue` are numeric, and formatted `sales_method`, `customer_id`, and `state` as string/character types.

---

## 📊 Key Findings

| Sales Method | Total Customers | Total Units Sold | Estimated Total Revenue |
| :--- | :---: | :---: | :---: |
| **Email** | 7,466 | 72,639 | $723,415.75 |
| **Call** | 4,962 | 47,187 | $441,038.26 |
| **Email + Call** | 2,572 | 31,444 | $244,564.82 |

* **Skewed Distributions:** Both product revenue and units sold exhibit a right-skewed (positive skewness) distribution.
* **Email Leads in Reach & Volume:** The `Email` method reached the largest customer base (7,466 customers), sold the most units (72,639 products), and generated the highest overall revenue ($723,415.75).
* **Weekly Revenue Trends:** `Email` generated very high initial revenue in Week 1 before declining sporadically over the six weeks. In contrast, `Call` and `Email + Call` grew steadily through Week 5 before dipping slightly in Week 6.

### Visual Highlights
![Total Revenue per Sales Method](images/total%20revenue%20per%20sales%20method.png)
![Total Revenue Over Time](images/total%20revenue%20over%20time.png)

---

## 🎯 Business Metric & Recommendations

* **Metric to Monitor:** Track **units of products sold per sales method** on a weekly basis, as unit volume directly drives overall revenue.
* **Primary Recommendation:** Focus company resources on the **Email** sales approach as the primary outreach strategy. It captured the largest customer volume, generated the highest total sales and revenue, and requires minimal time and effort from the sales team.

---

## 📁 Repository Structure
* `notebooks/product_sales_analysis.ipynb` - Full Jupyter Notebook containing the report, data validation steps, and Python code.
* `data/product_sales.csv` — Raw dataset (15,000 customer records).
* `images/` — Exported PNG charts referenced in the notebook and README.
* `reports/` — Final PDF report and presentation slides.
