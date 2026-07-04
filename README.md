# Vendor Performance &amp; Inventory Analytics

An end-to-end data analytics project that turns raw retail purchase, sales, and freight records into procurement and inventory decisions. The workflow spans SQL-based data preparation, exploratory analysis and statistical testing in Python, and an interactive Power BI dashboard for business stakeholders.

📊 **[View the Power BI dashboard file](vendor_performance.pbix)** &nbsp;·&nbsp; 📄 **[Read the full analysis report](Vendor%20Performance%20Report.pdf)**

---

## Overview

Inventory and vendor management directly drive profitability in retail and wholesale. This project analyzes ~10.7K vendor–brand records to answer five business questions:

- Which brands have low sales but high margins and could benefit from targeted promotions or pricing?
- Which vendors contribute most to purchases and gross profit, and where does dependency risk lie?
- How much does bulk purchasing reduce unit cost?
- Which vendors carry slow-moving inventory that ties up capital?
- Is the profit-margin difference between top and low-performing vendors statistically significant?

---

## Key Findings

| Insight | Result |
| --- | --- |
| Total sales analyzed | **$441.4M** |
| Total purchases | **$307.3M** |
| Gross profit | **$134.1M** |
| Unsold inventory capital | **$2.71M** |
| Vendor concentration (top 10) | **65.7%** of total purchases |
| Bulk-purchase unit-cost saving | **~72%** (large vs. small orders) |
| Low-sales / high-margin brands | **198** flagged for pricing action |

**Statistical validation.** A two-sample hypothesis test on profit margins rejected the null hypothesis, confirming that top-selling and low-performing vendors operate under distinctly different profitability models (top vendors mean margin ≈ 31.2%, low-performing ≈ 41.6%, 95% confidence intervals non-overlapping). Low-performing vendors hold higher margins but struggle on volume — pointing to pricing or market-reach issues rather than cost problems.

---

## Approach

1. **Data ingestion** — raw purchase, sales, invoice, and price CSVs are loaded into a **SQLite** database using SQLAlchemy (`ingestion_db.py`), with logging for reproducibility.
2. **Summarization &amp; feature engineering** — a SQL layer joins the purchase, sales, and freight tables into a single vendor-level summary and derives analytical columns: `GrossProfit`, `ProfitMargin`, `StockTurnover`, and `SalesToPurchaseRatio`. The prepared dataset is provided as `vendor_sales_summary.csv`.
3. **Data cleaning** — records with non-positive gross profit or profit margin, and zero-sales rows, are removed to keep the analysis focused on meaningful, profitable transactions.
4. **Exploratory data analysis** — distributions, outliers, and a correlation study in Python/pandas (`Exploratory Data Analysis.ipynb`).
5. **Business analysis &amp; hypothesis testing** — vendor concentration, bulk-purchase impact, inventory turnover, and the profit-margin significance test (`Vendor Performance Analysis.ipynb`).
6. **Dashboarding** — findings consolidated into an interactive **Power BI** report (`vendor_performance.pbix`) with KPI cards, purchase-contribution breakdown, top vendors/brands, and low-performer views.

---

## Tech Stack

**Languages &amp; querying:** Python, SQL (SQLite, SQLAlchemy)
**Analysis:** pandas, NumPy, SciPy, Matplotlib, Seaborn
**Business intelligence:** Power BI, DAX
**Environment:** Jupyter Notebook

---

## Repository Structure

```
vendor-performance/
├── ingestion_db.py                    # Load raw CSVs into a SQLite database
├── Exploratory Data Analysis.ipynb    # EDA: distributions, outliers, correlations
├── Vendor Performance Analysis.ipynb  # Business analysis + hypothesis testing
├── vendor_sales_summary.csv           # Cleaned, feature-engineered dataset
├── vendor_performance.pbix            # Power BI dashboard
└── Vendor Performance Report.pdf      # Full written analysis and recommendations
```

---

## Getting Started

```bash
# clone the repository
git clone https://github.com/Ankit4112004/vendor-performance.git
cd vendor-performance

# install dependencies
pip install pandas numpy scipy matplotlib seaborn sqlalchemy jupyter

# launch the notebooks
jupyter notebook
```

The notebooks run against `vendor_sales_summary.csv`, so the analysis reproduces without needing the raw source tables. To open the dashboard, load `vendor_performance.pbix` in Power BI Desktop.

---

## Recommendations

- Re-evaluate pricing for low-sales, high-margin brands to grow volume without sacrificing margin.
- Diversify vendor partnerships to reduce dependency on the top 10 suppliers and mitigate supply-chain risk.
- Leverage bulk-purchase economics where demand supports it, balancing unit-cost savings against holding costs.
- Address slow-moving inventory through clearance, revised purchase quantities, or adjusted storage strategy.
- Strengthen marketing and distribution for low-performing vendors to lift volume while protecting margins.
