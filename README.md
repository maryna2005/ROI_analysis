# Retail Performance Analysis: GMROI and Profitability Study
## 📌 Project Overview
This project provides a comprehensive data analysis tool designed for retail inventory management. By processing sales, cost of goods sold (COGS), and stock level data, the script calculates key performance indicators (KPIs), specifically **GMROI (Gross Margin Return on Investment)**.

The goal is to identify which products (SKUs) are the most efficient at turning inventory investments into gross profit, helping businesses optimize their procurement and warehouse strategies.

## 📊 Key Metrics Explained
* **Gross Profit:** Calculated as `Sales - COGS`. This represents the immediate earnings from sales before other expenses.
* **Average Stock:** The average inventory level over time, representing the capital tied up in the product.
* **GMROI (Gross Margin Return on Investment):** This is the core metric. It shows how many dollars of profit are generated for every dollar invested in inventory.
    * *Formula:* `GMROI = Gross Profit / Average Stock Level`



## 🛠️ Technology Stack
- **Language:** Python 3.x
- **Library:** Pandas (for high-performance data manipulation)
- **Environment:** Jupyter Notebook / VS Code

## 📁 Dataset Description
The analysis relies on three core datasets (CSV format):
1.  **Sales Data:** Contains transaction records with SKU identifiers and revenue.
2.  **COGS Data:** Provides the cost of goods sold for each SKU.
3.  **Stock Data:** Tracks inventory levels over various time periods.

## 🚀 How the Script Works
The Python script performs the following automated steps:
1.  **Data Ingestion:** Automatically detects files in the directory even with complex naming conventions.
2.  **Preprocessing:** Cleans European numeric formats (replaces commas with dots) and handles missing values.
3.  **Aggregation:** Groups daily sales and stock levels to provide a per-SKU summary.
4.  **Calculation:** Merges datasets and computes Profit and GMROI metrics.
5.  **Export:** Generates a refined, Excel-compatible CSV report (`ROI_Final_Report.csv`) with European localized formatting (semicolon separators and comma decimals).



## 📈 Interpretation of Results
When reviewing the generated `ROI_Final_Report.csv`:
* **High GMROI (> 3.0):** Top-performing items. High efficiency; consider increasing stock or marketing spend.
* **Moderate GMROI (1.0 - 2.0):** Stable items. They pay for themselves but have room for optimization.
* **Low GMROI (< 1.0):** Underperforming items. Capital is trapped in stock with low returns. Consider liquidation or price adjustments.

---
**Author:** [Your Name]
**Course:** [Your Course Name/Instructor Name]