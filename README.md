# Vendor Performance Analysis

An end-to-end data analytics project that uses Python, SQL, SQLite, and Power BI to analyze vendor performance, purchasing patterns, sales contribution, and profitability.
<img width="1600" height="900" alt="WhatsApp Image 2026-12-26 at 11 36 15 PM" src="https://github.com/user-attachments/assets/6f4f5d9f-4bd2-48f9-a0e5-e1a2621c6505" />

## Project Overview

This project explores vendor and inventory data to understand purchasing and sales performance and identify opportunities for better vendor management and cost optimization.

The project uses SQL queries to combine information from multiple database tables, Python and Pandas to process and calculate business metrics, and Power BI to present the results through an interactive dashboard.

## Business Objectives

- Analyze purchasing and sales performance across vendors and brands.
- Identify vendors contributing significantly to overall purchasing and sales.
- Calculate gross profit and profit margin to understand profitability.
- Examine stock turnover and sales-to-purchase ratios.
- Build an interactive dashboard to support data-driven business decisions.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data processing and analysis |
| Pandas | Data manipulation and transformation |
| SQL | Data extraction, joins and aggregations |
| SQLite | Relational database storage |
| SQLAlchemy | Database engine and DataFrame ingestion |
| Jupyter Notebook | Exploratory data analysis |
| Power BI | Interactive dashboards and visualizations |
| Git and GitHub | Version control and project documentation |

## Project Architecture

The project follows a database-to-dashboard workflow:

1. **Data storage:** Source data is maintained in an SQLite database.
2. **Data extraction:** SQL queries combine purchasing, sales, vendor invoice and purchase-price information.
3. **Data transformation:** Python and Pandas clean the extracted data and calculate additional metrics.
4. **Database ingestion:** The processed vendor summary is stored as a database table.
5. **Data export:** The summary table is exported to CSV.
6. **Visualization:** Power BI imports the CSV to create interactive reports.

<img width="1246" height="806" alt="WhatsApp Image 2026-12-26 at 11 36 15 PM (1)" src="https://github.com/user-attachments/assets/7ed1309b-6613-48b6-840e-fcce302850e6" />


## Key Performance Indicators

The vendor summary includes the following metrics:

- Total Sales Dollars
- Total Purchase Dollars
- Gross Profit
- Profit Margin
- Stock Turnover
- Sales-to-Purchase Ratio
- Total Sales Quantity
- Total Purchase Quantity
- Freight Cost

**Metric definitions and assumptions:**

- Gross Profit = Total Sales Dollars − Total Purchase Dollars.
- Profit Margin = Gross Profit / Total Sales Dollars × 100.
- Stock Turnover in this project = Total Sales Quantity / Total Purchase Quantity.
- Sales-to-Purchase Ratio = Total Sales Dollars / Total Purchase Dollars.

Gross Profit is calculated before deducting freight costs. Stock Turnover is a project-specific sales-to-purchase quantity ratio, not the conventional inventory turnover calculation based on average inventory.

## Power BI Dashboard

The Power BI dashboard presents vendor and brand performance through visualizations and key business metrics.

<img width="1600" height="900" alt="WhatsApp Image 2026-12-26 at 11 36 15 PM" src="https://github.com/user-attachments/assets/0eb9794c-d13d-4271-b16c-99b132c00584" />


## Repository Contents

- `ingestion_db.py` – Database engine configuration and DataFrame ingestion functionality.
- `get_vendor_summary.py` – SQL-based vendor summary generation and Python data transformation.
- `Exploratory Data Analysis.ipynb` – Exploratory data analysis.
- `Vendor Performance Analysis.ipynb` – Vendor performance analysis.
- `requirements.txt` – Python dependencies.
- `README.md` – Project documentation.

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/sumedhaparashar/Vendor-Performance-Analysis.git
cd Vendor-Performance-Analysis
```

### 2. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 3. Obtain the source database

The SQLite database is not included in this repository because of its large file size.

Obtain the database from the source dataset:

[Download Inventory Database](https://drive.google.com/file/d/1ujXK1Kt-bujQ5NSNOKaQkCZ9RrcnjB8V/view?usp=sharing)

Place `inventory.db` in the project root directory.

### 4. Generate the vendor summary

```bash
python get_vendor_summary.py
```

This generates or replaces the `vendor_sales_summary` table in the SQLite database.

### 5. Export the summary for Power BI

The generated summary table can be exported using Pandas:

```python
import sqlite3
import pandas as pd

conn = sqlite3.connect("inventory.db")

df = pd.read_sql_query(
    "SELECT * FROM vendor_sales_summary",
    conn
)

df.to_csv("exports/vendor_sales_summary.csv", index=False)

conn.close()
```

### 6. Open the dashboard

Import `exports/vendor_sales_summary.csv` into Power BI to explore the vendor performance analysis.

## Future Improvements

- Automate data ingestion and dashboard refresh.
- Improve data validation and error handling.
- Expand vendor-level profitability analysis by accounting for freight allocation.
- Add vendor risk and inventory performance indicators.
- Develop a web-based application to make the analysis accessible online.

## Acknowledgements

This project was initially developed by following an external educational tutorial. Subsequent local changes include improvements to data processing, division-by-zero handling, dependency documentation, Git configuration, and project execution.

The original tutorial and dataset sources should be credited here.

## Author

**Sumedha Parashar**

[GitHub Profile](https://github.com/sumedhaparashar)
