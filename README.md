# 📊 Power BI Project — Layoffs / Business Analytics Dashboard

This Power BI project provides an interactive dashboard built to analyze layoffs, workforce trends, and company activity over time. It converts raw data into meaningful business insights using data modeling, DAX, and visual analytics.

---

# 📁 Project Files

| File                      | Description                                   |
| ------------------------- | --------------------------------------------- |
| **power bi project.pbix** | Main Power BI dashboard file                  |
| **Data Source**           | Kaggle dataset / CSV / SQL table (user input) |
| **README.md**             | Documentation for GitHub repository           |

Upload your dataset file(s) and update this section if needed.

---

# 🧠 Project Overview

The goal of this Power BI project is to:

✔ Clean and transform raw data
✔ Build a star-schema model
✔ Create interactive visuals
✔ Analyze layoffs/business trends over time
✔ Allow user-driven insights using filters and slicers

The dashboard is ideal for exploring:

* Company layoffs
* Industry trends
* Monthly/yearly patterns
* Country-level analysis
* Funding raised vs layoffs
* Stage-wise layoffs (Startup, Series A/B/C, etc.)

---

# 🛠 Tools & Technologies

* **Power BI Desktop**
* **Power Query**
* **DAX (Data Analysis Expressions)**
* **Data Modeling**
* **Interactive Data Visualization**
* **CSV / SQL / Excel Data Sources**

---

# 🔧 Data Cleaning & Transformations

Data transformation includes:

### ✔ Handling missing values

* Replaced blanks with NULL
* Standardized inconsistent industry/country names

### ✔ Creating calculated columns

Example (if used in report):

* *Year* = `YEAR([date])`
* *Month Name*
* *Layoff Rate Category*
* *Country Grouping*

### ✔ Creating DAX measures

Commonly used measures:

* **Total Laid Off**
* **Total Companies Affected**
* **Average Layoff %**
* **Max Layoffs by Company**
* **Total Funding Raised**

### ✔ Date table (if present)

Created full date table for accurate time-series:

```
CALENDAR(MIN('Table'[date]), MAX('Table'[date]))
```

---

# 📈 Dashboard Features

Your Power BI report likely includes multiple pages (standard BI format).
Below are common sections (replace with exact names if needed):

---

## **1️⃣ Overview Dashboard**

Provides high-level KPIs:

* Total layoffs
* Total companies
* Affected industries
* Total funding raised
* Trend charts for layoffs by year/month
* Slicer: country, industry, stage, year

---

## **2️⃣ Company-Level Analysis**

Visuals may include:

* Top companies by layoffs
* Company ranking tables
* Funding vs layoffs comparison
* Tooltip with company details

---

## **3️⃣ Industry Analysis**

Breakdown of layoffs across industries:

* IT / Tech
* Retail
* Crypto
* Consumer Goods
* Finance
* Healthcare

Charts used:

* Bar charts
* Treemap
* Donut charts

---

## **4️⃣ Country & Geography**

World map showing layoffs by:

* Country
* Region
* City

Useful for understanding global workforce impacts.

---

## **5️⃣ Time Series Page**

Trends over time:

* Monthly layoffs
* Year-over-year comparisons
* Rolling averages
* Seasonality patterns

---

# 📊 Data Model

A clean Power BI data model includes:

* Fact Table: **Layoffs Fact**
* Dimension Tables:

  * **Date**
  * **Company**
  * **Country**
  * **Industry**
  * **Stage**

Relationships follow **Star Schema** for better performance.

---

# 🚀 How to Use This Project

1. Clone or download this repository
2. Open `power bi project.pbix` using **Power BI Desktop**
3. Connect to your dataset (if needed)
4. Refresh the report
5. Explore interactive visualizations

---

# 📜 Future Improvements

* Add forecasting using Power BI Analytics tools
* Create What-If Analysis
* Improve drill-through pages
* Add company-level KPI cards
* Publish to Power BI Service

---

# 👤 Author

**yubraj shrestha**
Aspiring Data Analyst • SQL • Power BI • Python

---

Would you like a **short GitHub version** or a **long detailed documentation version**?
