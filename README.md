# 📊 Sales Dashboard — Excel / BI Portfolio Project

Professional **Sales Performance Dashboard** built on a retail transactional dataset (Kaggle Superstore style).

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Excel](https://img.shields.io/badge/Excel-Dashboard-green)
![Tableau](https://img.shields.io/badge/Tableau-Public-ready-orange)

---

## 🎯 Goal

Show skills that recruiters look for in a **Data Analyst**:
- KPI design & storytelling with data
- Data modelling (clean fact table)
- Visualisation (charts, heatmaps, rankings)
- Ability to move the same analysis into **Power BI / Tableau Public**

---

## 📁 Project structure

```
sales-dashboard/
├── README.md
├── requirements.txt
├── Sales_Dashboard.xlsx          ← main deliverable (open in Excel)
├── data/
│   └── sales_data.csv            ← 3 500 rows, ready for Tableau / Power BI
├── images/                       ← screenshots (add your own)
└── notebooks/
    └── (optional analysis)
```

---

## 📈 What’s inside the Excel dashboard

| Sheet        | Content |
|--------------|---------|
| **Dashboard** | 6 KPI cards + 5 charts (Region, Category, Monthly trend, Segment, Top Sub-Categories) + yearly & region tables + insights |
| **Data**      | Full transactional table (Excel Table) — Order ID, dates, region, category, sales, profit… |
| **Analysis**  | Category × Region matrix, margins, Top-15 products, loss-making products |
| **About**     | Project description |

**KPIs shown:**
- Total Sales
- Total Profit
- Profit Margin %
- Number of Orders
- Average Order Value
- Units Sold

---

## 🚀 How to use

### Option A — Excel (ready out of the box)
1. Download `Sales_Dashboard.xlsx`
2. Open in Microsoft Excel / Google Sheets / LibreOffice
3. Go to the **Dashboard** sheet

### Option B — Tableau Public (recommended for portfolio)
1. Download Tableau Public (free): https://public.tableau.com
2. Connect to `data/sales_data.csv`
3. Recreate the same views (or improve them):
   - KPI cards (SUM Sales, SUM Profit, Profit Margin, COUNTD Order ID…)
   - Bar: Sales by Region
   - Pie / Treemap: Sales by Category
   - Line: Monthly Sales & Profit
   - Horizontal bar: Sales by Segment / Top Sub-Categories
4. Publish → copy the public link
5. Add screenshots + the Tableau Public link into this README

### Option C — Power BI
Same process: import the CSV → build the dashboard → publish to Power BI Service (or just keep .pbix in the repo).

---

## 📊 Dataset overview

| Field            | Description                    |
|------------------|--------------------------------|
| Order ID         | Unique order identifier        |
| Order Date       | 2022-01-01 → 2025-12-31        |
| Ship Mode        | Standard / Second / First / Same Day |
| Segment          | Consumer / Corporate / Home Office |
| Region / State   | US regions                     |
| Category         | Furniture / Office Supplies / Technology |
| Sub-Category     | Chairs, Phones, Binders…       |
| Sales / Quantity / Discount / Profit | Measures |

- **3 500** transactions  
- Total Sales ≈ **$1.39 M**  
- Overall Profit Margin ≈ **17.4 %**

---

## 🛠 Tech stack

- **Python** (pandas, openpyxl) — data generation & Excel dashboard
- **Excel** — interactive dashboard with charts
- **Tableau Public / Power BI** — optional next step for the portfolio

```bash
pip install -r requirements.txt
```

---

## ✨ Ideas to extend the project

- [ ] Add interactive filters / slicers (Excel or Power BI)
- [ ] YoY growth & seasonality analysis
- [ ] Customer RFM segmentation
- [ ] Forecast next 3 months (simple moving average or Prophet)
- [ ] Publish Tableau Public version and embed the link here

---

## 📌 How to present on an interview

1. Open the Excel Dashboard and walk through the KPIs and charts
2. Explain one insight (e.g. “Technology drives the highest sales, but we should check margin by sub-category…”)
3. Show the raw Data sheet → prove you understand the grain of the table
4. Mention that the same model can be built in Tableau/Power BI in < 1 hour

---

**Author:** Data Analyst Portfolio Project  
If this helped you — give the repo a ⭐
""")
