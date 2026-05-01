# Project-README.MD
Retail Insights: Customer Segmentation & Analytics Pipeline

> End-to-end data solution transforming 125,000+ raw retail transactions into an actionable customer intelligence report.

---

## Project Overview

This project covers the full analytics lifecycle — from raw CSV ingestion to a structured MySQL database, through Python-driven EDA, to a final RFM segmentation model with business-ready outputs. The goal: identify high-value customers, understand churn signals, and surface peak revenue periods.

---

## Technical Workflow

### 1. Data Engineering (MySQL)

- Designed a relational schema in MySQL to handle large-scale transaction and customer response data
- Automated data ingestion using `LOAD DATA INFILE` for high-speed bulk loading
- Validated query performance using `EXPLAIN` to ensure correct indexing

### 2. Data Cleaning & Preprocessing (Python / Pandas)

- Merged transaction and response files on `customer_id` using a left join to preserve all records
- Audited join integrity with `.isnull().sum()` — achieved a fully null-free dataset
- Converted date columns and boolean flags to optimized dtypes for downstream processing
- Applied **Z-Score outlier detection** (threshold = 3 standard deviations) to isolate extreme spending patterns

### 3. Business Intelligence & Segmentation (EDA)

- Built a custom **RFM (Recency, Frequency, Monetary) scoring model** to tier customers
- Defined segmentation logic in a reusable `segment_customer()` Python function for maintainability
- Analyzed 6-month sales intervals to identify seasonal peaks and trend patterns
- Visualized top-customer behavior over time to support targeted retention planning

---

## Segmentation Model

| Tier | Recency | Frequency | Monetary | Label |
|---|---|---|---|---|
| **P0** | ≥ 2012 | ≥ 15 visits | ≥ $1,000 spend | VIP / Platinum |
| **P1** | Moderate | Mid-range | Mid-range | Loyal / Gold |
| **P2** | Older | Low | Low | Occasional |

---

## Key Findings

| Metric | Insight |
|---|---|
| **Top 5 Customers** | Contributed the highest cumulative revenue and order volume across the dataset |
| **Peak Revenue Months** | Three months identified with significantly higher transaction volumes — useful for seasonal planning |
| **Churn Signal** | Response data visualized to measure customer re-engagement rates |

---

## Project Files

| File | Description |
|---|---|
| `iStudio Python Analysis Project_02.py` | Core analytics script: data cleaning, Z-Score analysis, RFM model, and visualizations |
| `MYSQL Project iStudio.sql` | Database schema setup and bulk data import |
| `maindata.csv` | Final cleaned dataset, ready for any BI tool |
| `addanlys.csv` | RFM output with customer tier assignments |

---

## Setup & Replication

### Prerequisites

- Python 3.x
- MySQL Server 8.0+
- Python libraries: `pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`

### Database Setup

1. Open MySQL Workbench and run `MYSQL Project iStudio.sql`
2. Update the `LOAD DATA INFILE` file path to match your local `Retail_Data_Transactions.csv` location
3. Verify the import with `EXPLAIN SELECT *`

### Python Environment

1. Download `iStudio Python Analysis Project_02.py`
2. Update the `pd.read_csv()` paths to your local CSV files
3. Run the script — it will generate:
   - `maindata.csv` — cleaned transaction data
   - `addanlys.csv` — RFM customer segment assignments

---

## Technical Challenges & Solutions

| Challenge | Solution |
|---|---|
| Joining large files without data loss | Used Pandas `left merge` on `customer_id`; audited nulls post-join |
| Outliers skewing average spend | Implemented Z-Score method (threshold = 3) to isolate extreme values |
| Multi-condition segmentation logic | Encapsulated all If/Else rules in a single reusable `segment_customer()` function |
| Bulk data import at scale | Used `LOAD DATA INFILE` and verified performance with `EXPLAIN` |

---

## Let's Connect

- 📧 [rohitmane12@outlook.com](mailto:rohitmane12@outlook.com)
- 💼 [linkedin.com/in/rohitrajarammane](https://www.linkedin.com/in/rohitrajarammane/)
- 🗂️ [GitHub Portfolio](https://github.com/rmane1-a11y/About-Data-Driven-Skill-README-/issues/1#issue-3914503237)
