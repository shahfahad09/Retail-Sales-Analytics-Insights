# 📊 Retail Sales Analytics & Insights
### End-to-End Sales Performance Analysis using Python, SQL & Excel

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![SQL](https://img.shields.io/badge/SQL-Query%20Analysis-red)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 🔗 Links
| Platform | Link |
|---|---|
| 📓 Notebook Preview | [nbviewer](https://nbviewer.org/github/shahfahad09/Sales-Performance---Data-Analyst/blob/main/Code/Sales%20Performance%20Dashboard%20%26%20Analysis.ipynb) |
| 🏆 Kaggle | [kaggle.com/mdshahfahadkhan/retail-sales-analytics-insights](https://www.kaggle.com/code/mdshahfahadkhan/retail-sales-analytics-insights) |
| 💻 GitHub | [Sales-Performance---Data-Analyst](https://github.com/shahfahad09/Sales-Performance---Data-Analyst) |

---

## 📌 Project Overview

This project performs a complete end-to-end analysis of a retail superstore's sales data containing **9,994 records** across 4 years. The goal is to identify revenue trends, loss-making areas, discount impact, and regional performance — and present findings through visualizations and SQL-style queries.

---

## 🎯 Business Questions Answered

- Which product category generates the most revenue and profit?
- Which region is the most and least profitable?
- Does giving higher discounts increase or decrease profit?
- Which sub-categories are causing losses?
- Who are the most valuable customer segments?
- Which states and months have peak sales?

---

## 🗂️ Project Structure

```
Sales-Performance---Data-Analyst/
│
├── data/
│   ├── Sample_Superstore.csv            ← Raw Dataset
│   └── superstore_clean.csv             ← Cleaned Dataset
│
└── Code/
    └── Sales Performance Dashboard & Analysis.ipynb  ← Main Notebook
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| **Python** | Core programming language |
| **Pandas** | Data loading, cleaning, analysis |
| **Matplotlib** | Charts and visualizations |
| **Seaborn** | Statistical visualizations |
| **SQL (Pandas-based)** | Business queries |
| **Microsoft Excel** | Output reporting |

---

## 📋 Steps Performed

### 🧹 Step 1 — Data Loading & Cleaning
- Loaded 9,994 rows × 21 columns
- Checked for duplicates (0 found) and missing values (0 found)
- Converted Order Date and Ship Date to datetime format
- Created new derived columns:
  - `Year`, `Month`, `Month_Name` — for time-based analysis
  - `Ship Days` — days taken from order to delivery
  - `Profit Margin` — (Profit / Sales) × 100
- Dropped irrelevant columns: Row ID, Postal Code, Country, Product ID

### 📊 Step 2 — Exploratory Data Analysis (EDA)
- KPI Summary — Total Sales, Profit, Orders, Avg Margin
- Category-wise Sales & Profit comparison
- Region-wise performance ranking
- Discount band vs Profit analysis
- Loss-making sub-category identification

### 📈 Step 3 — Visualizations (8 Charts)
| # | Chart | Insight |
|---|---|---|
| 1 | Monthly Sales Trend | Peak sales in November every year |
| 2 | Category Sales & Profit | Technology leads in both |
| 3 | Region-wise Sales | West region highest sales |
| 4 | Top 10 Sub-Categories | Tables = loss-making (red) |
| 5 | Customer Segment Pie | Consumer = 51% of sales |
| 6 | Top 10 States | California #1 state |
| 7 | Discount vs Profit | 20%+ discount = losses |
| 8 | Ship Mode Distribution | Standard Class most used |

### 🗄️ Step 4 — SQL-Style Queries
- Q1: Top 10 Products by Revenue
- Q2: Region-wise Profit Ranking
- Q3: Month-over-Month Sales Growth
- Q4: Customer Segment Revenue & Profit
- Q5: Loss-Making Sub-Categories

---

## 💡 Key Business Insights

| # | Insight | Recommendation |
|---|---|---|
| 1 | Technology = highest profit ($145K) | Increase marketing for Technology |
| 2 | West region = best margin (14.94%) | Replicate West strategy in Central |
| 3 | Discounts above 20% = consistent losses | Cap all discounts at max 20% |
| 4 | Tables sub-category lost -$17,725 | Review pricing or discontinue |
| 5 | Consumer segment = most orders (51%) | Focus campaigns on Consumer segment |
| 6 | November = peak sales every year | Increase inventory in Oct-Nov |

---

## 📁 Dataset

**Source:** [Superstore Sales Dataset — Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

| Detail | Value |
|---|---|
| Rows | 9,994 |
| Columns | 21 |
| Time Period | 2014 – 2017 |
| Categories | Furniture, Office Supplies, Technology |
| Regions | East, West, Central, South |

---

## 👤 Author

**Md Shahfahad Khan**  
Aspiring Data Analyst | Delhi, India  
📧 khannishu522@gmail.com  
🔗 [LinkedIn](https://linkedin.com) | [GitHub](https://github.com/shahfahad09) | [Kaggle](https://www.kaggle.com/mdshahfahadkhan)
