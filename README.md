# 📱 Mobile Sales Analysis Dashboard | Power BI

## 📌 Project Overview

This project presents an interactive **Mobile Sales Analysis Dashboard** developed using Microsoft Power BI. The dashboard provides insights into mobile sales performance, revenue generation, customer purchasing behavior, product performance, and sales trends.

The objective is to transform raw sales data into meaningful business insights that can help stakeholders monitor performance and make data-driven decisions.

## 🎯 Project Objectives

- Analyze overall mobile sales performance.
- Track total sales and units sold.
- Identify top-performing mobile brands and models.
- Understand customer purchasing patterns.
- Analyze sales across different cities.
- Evaluate payment method preferences.
- Compare Month-to-Date (MTD) sales performance.
- Compare sales with the same period in the previous year.

## 🛠️ Tools & Technologies

- **Microsoft Power BI** – Dashboard development and visualization.
- **Power Query** – Data transformation and preparation.
- **DAX** – Calculated measures and time-based analysis.
- **Data Modeling** – Organizing data for interactive analysis.

## 📊 Dashboard Pages

### 1. Main Dashboard
Provides an overview of mobile sales performance and business metrics.

### 2. MTD Analysis
Focuses on Month-to-Date sales performance and helps monitor sales within the current month.

### 3. Same Period Last Year
Provides a comparison of sales with the corresponding period in the previous year to understand performance changes.

## 📈 Key KPIs & DAX Measures

The project includes the following measures:

| KPI | Description |
|---|---|
| Total Sales | Total revenue generated from mobile sales |
| Total Quantity | Total units sold |
| Total Transactions | Total number of transactions |
| Average Price | Average price per mobile unit |
| Total MTD | Month-to-Date sales |
| Same Period Last Year | Sales for the corresponding previous-year period |

### Sample DAX Formulas

**Total Sales**
```dax
total sales =
SUMX(
    'Mobile sales data',
    'Mobile sales data'[Units Sold] *
    'Mobile sales data'[Price Per Unit]
)
```

**Total Quantity**
```dax
Total_Quantity =
SUM('Mobile sales data'[Units Sold])
```

**Total Transactions**
```dax
total transaction =
COUNTROWS('Mobile sales data')
```

**Average Price**
```dax
average price =
AVERAGE('Mobile sales data'[Price Per Unit])
```

## 🔍 Business Analysis

The dashboard supports analysis of:

- Brand-wise and mobile model-wise sales.
- City-wise sales distribution.
- Customer age and purchasing patterns.
- Payment method distribution.
- Customer ratings and rating status.
- Sales performance over time.

## 📂 Repository Structure

```text
Mobile-Sales-PowerBI-Dashboard/
│
├── README.md
│
├── Mobile sales.pbix
│
└── Screenshots/
    ├── dashboard_overview.png
    ├── mtd_analysis.png
    └── previous_year_comparison.png
```

## 🚀 How to Use

1. Clone or download this repository.
2. Install Microsoft Power BI Desktop.
3. Open `Mobile sales.pbix`.
4. Explore the different dashboard pages.
5. Use available filters and visualizations to analyze sales performance.

**Note:** The original dataset is not included in this repository. If Power BI requests the data source, update the source location to the appropriate dataset before refreshing.

## 💡 Skills Demonstrated

- Power BI Dashboard Development
- Data Visualization
- Power Query
- DAX Measures
- Business Intelligence
- Sales Performance Analysis
- Time Intelligence
- Data-Driven Decision Making

## 👩‍💻 Author

Created as a Data Analytics and Business Intelligence portfolio project.

**Tools:** Microsoft Power BI | Power Query | DAX

---

⭐ If you find this project useful, consider giving this repository a star!