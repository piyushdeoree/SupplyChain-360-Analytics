# SupplyChain 360 — End-to-End Supply Chain & Logistics Analytics

## Project Overview

SupplyChain 360 is an end-to-end Data Analytics project focused on analyzing supply chain operations, sales performance, profitability, and logistics efficiency.

The project uses Python, MySQL, and Tableau to transform raw supply chain data into meaningful business insights and interactive dashboards that support data-driven decision-making.

The analysis aims to identify sales trends, evaluate product and regional performance, understand profitability, and assess delivery efficiency.

## Business Objectives

- Analyze overall sales, revenue, and profitability.
- Identify top-performing and underperforming products and categories.
- Evaluate sales performance across regions and markets.
- Analyze customer segments and purchasing patterns.
- Measure shipping and delivery performance.
- Identify late deliveries and compare actual versus scheduled shipping durations.
- Develop interactive dashboards to communicate business insights.

## Dataset

**Dataset:** DataCo Smart Supply Chain Dataset

**Source:**
- [Mendeley Data](https://data.mendeley.com/datasets/8gx2fvg2k6/5)
- [Kaggle](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis)

**Dataset characteristics:**
- Original records: Approximately 180,519
- Original columns: 53
- Cleaned records: 180,519
- Cleaned columns: 43

The dataset contains historical supply chain transaction information, including orders, customers, products, sales, profits, shipping, delivery, and geographic attributes.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning and exploratory data analysis |
| Pandas | Data manipulation and transformation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| MySQL | Data storage and SQL analysis |
| Tableau | Interactive dashboards |
| VS Code | Development environment |
| Git & GitHub | Version control and project documentation |

## Project Workflow

### 1. Data Understanding
- Imported and examined the raw dataset.
- Reviewed dataset dimensions, column names, and data types.
- Examined descriptive statistics.
- Identified missing values and potential data-quality issues.

### 2. Data Cleaning (Python)
- Removed unnecessary personal and irrelevant columns.
- Converted order and shipping dates into datetime format.
- Identified and removed constant and redundant columns.
- Checked missing values and retained records with missing customer zip codes.
- Checked duplicate records and unique identifiers.
- Validated delivery classifications.
- Created a new feature: `Shipping_Days_Difference`.

### 3. Exploratory Data Analysis (EDA)
Planned analysis includes:
- Sales and profit trends.
- Product and category performance.
- Regional and market performance.
- Customer segment analysis.
- Shipping duration and delivery performance.
- Late delivery analysis.

### 4. SQL Analysis (MySQL)
SQL will be used to perform business-oriented analysis using:
- SELECT, WHERE, ORDER BY
- GROUP BY and aggregate functions
- JOIN operations
- CASE statements
- Subqueries and Common Table Expressions (CTEs)
- Window functions
- Date functions

### 5. Tableau Dashboards

Three interactive dashboards are planned:

**Dashboard 1: Business Performance Overview**
- Total sales and profit
- Order volume
- Profit margin
- Sales and profit trends
- Category and regional performance

**Dashboard 2: Logistics & Delivery Performance**
- Actual versus scheduled shipping duration
- Late delivery analysis
- Delivery status distribution
- Shipping mode performance
- Shipping duration differences

**Dashboard 3: Product & Regional Analysis**
- Top and bottom-performing products
- Product category profitability
- Regional sales performance
- Market-level comparisons
- Customer segment analysis

## Project Structure

```text
SupplyChain-360-Analytics/
│
├── dataset/
│   ├── raw/
│   └── processed/
│       └── DataCoSupplyChain_Cleaned.csv
│
├── python/
│   └── 01_data_understanding.ipynb
│
├── sql/
│
├── tableau/
│
├── reports/
│
├── requirements.txt
├── .gitignore
└── README.md
```

## Key Data Cleaning Findings

- Original dataset contained 180,519 records and 53 columns.
- Eight unnecessary columns were initially removed.
- `Product Status` was removed because it contained only one unique value.
- `Benefit per order` was removed because it was identical to `Order Profit Per Order`.
- `Order Customer Id` was removed because it was identical to `Customer Id`.
- Three missing values were identified in `Customer Zipcode` and retained.
- No duplicate records were found.
- No duplicate `Order Item Id` values were found.
- Order and shipping dates were successfully converted to datetime.
- No shipping dates occurred before order dates.
- Delivery classifications were validated against calculated shipping duration differences for non-canceled shipments.

## Current Project Status

| Phase | Status |
|---|---|
| Project setup | Completed |
| Dataset acquisition | Completed |
| Data understanding | Completed |
| Initial data cleaning | Completed |
| Data-quality validation | Completed |
| Cleaned dataset export | Pending |
| Exploratory Data Analysis | Pending |
| MySQL analysis | Pending |
| Tableau dashboards | Pending |
| Final report | Pending |

## Expected Outcomes

The completed project will provide:
- A cleaned and structured supply chain dataset.
- Reproducible Python data-cleaning and EDA workflows.
- SQL-based business analysis.
- Three interactive Tableau dashboards.
- Business insights and actionable recommendations.
- A documented end-to-end analytics portfolio project.

## Disclaimer

This project uses a publicly available historical dataset for educational and portfolio purposes. The analysis reflects the information contained in the dataset and should not be interpreted as independently verified operational performance or current supply chain conditions.


    