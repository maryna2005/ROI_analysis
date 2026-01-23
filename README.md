# 📈 ROI & Sales Analytics Tool

This Python-based tool automates financial data processing to calculate **ROI (Gross Margin Return on Investment)**. It intelligently merges sales, cost, and inventory data to help identify the most profitable products in a portfolio.

## ✨ Key Features

* **Smart File Discovery:** Automatically scans the working directory for CSV files using keywords (`Sales`, `COGS`, `Stock`).
* **Robust Data Cleaning:**
    * Handles European numeric formats (converts `,` to `.`).
    * Sanitizes column names and SKU strings (removes trailing spaces).
    * Automatic delimiter detection for various CSV formats.
* **Automated Insights:** Instantly identifies and displays the **Top 10 High-Performance SKUs** based on ROI.
* **Excel-Ready Export:** Generates a final report (`ROI_Final_Report.csv`) using semicolon separators and `utf-8-sig` encoding for seamless integration with Microsoft Excel.

## 📊 Methodology & Formulas

The script processes data using the following logic:

1. **Profit Calculation:** $$Profit = Sales - COGS$$
2. **ROI Calculation:** $$ROI = \frac{Profit}{Stock + 0.1}$$  
   *(A constant of 0.1 is added to the stock denominator to prevent "Division by Zero" errors).*

## 🚀 Usage

1. **Prepare Files:** Place your CSV data files in the same folder as the script (filenames must contain `Sales`, `COGS`, or `Stock`).
2. **Run Analysis:** Execute the `smart_load()` function.
3. **Review Results:** * The **Top 10 SKU Ranking** will be displayed in your notebook.
    * The full analysis will be saved to `ROI_Final_Report.csv`.

## 🛠 Tech Stack

* **Language:** Python 3.x
* **Libraries:** * `Pandas`: High-performance data manipulation.
    * `OS`: File system management.