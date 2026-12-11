# Mwangaza OLAP Analysis

## Project Overview

This project demonstrates the practical application of Online Analytical Processing (OLAP) operations using Python, pandas, and SQL.

Using a simulated sales dataset representing different counties, regions, product categories, and months, the project explores how multidimensional data can be analyzed to identify sales patterns, compare regional performance, and detect unusual changes in revenue.

The exercise implements OLAP operations in Python and SQL, with SQLite used for database storage and querying.

## Objectives

- Understand and implement fundamental OLAP operations.
- Analyze sales performance across geographical and time dimensions.
- Compare aggregated results at different levels of detail.
- Calculate quarter-on-quarter sales growth.
- Identify counties experiencing negative sales growth.
- Calculate gross margin percentages across regions.
- Implement equivalent analytical queries using SQL.

## Dataset Description

The dataset is programmatically generated using Python and contains **90 fact records**.

| Dimension | Description |
|---|---|
| Time | Month and quarter |
| Geography | Region and county |
| Product | Product category |
| Measure | Sales |

**Regions:** Nairobi, Coast, Western

**Counties:** Nairobi, Mombasa, Kilifi, Kakamega, Bungoma

**Product categories:** Dairy, Beverages, Bakery

The dataset includes an intentionally introduced sales anomaly affecting Kilifi's beverage sales during Q2.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- SQLite
- SQL
- Git and GitHub

## OLAP Operations Implemented

| Operation | Implementation |
|---|---|
| Roll-up | Aggregating sales by region and quarter |
| Drill-down | Examining county-level sales within Coast region |
| Slice | Filtering sales for a specific county |
| Dice | Filtering multiple dimensions simultaneously |
| Pivot | Comparing product categories across regions |
| Ranking | Identifying top-performing county-category combinations |

## Additional Analytical Tasks

1. **Quarter-on-quarter growth:** Calculate sales growth for each county and identify negative growth.
2. **Dimension reduction:** Aggregate total sales by product category and verify the overall sales total.
3. **Gross margin analysis:** Calculate regional gross margin percentages using category-specific cost assumptions.
4. **SQL implementation:** Reproduce the OLAP operations using SQLite queries.

## Repository Structure

```text
mwangaza-olap-analysis/
│
├── README.md
│
└── notebooks/
    ├── mwangaza_olap.ipynb
    └── mwangaza_olap_sql.ipynb
```

## Key Learning Outcomes

Through this exercise, the project demonstrates how OLAP techniques support multidimensional analysis, data aggregation, regional comparisons, performance monitoring, and business decision-making.

It also illustrates how Python-based analysis can be complemented by relational database queries to achieve similar analytical results.

## How to Run

1. Clone this repository.
2. Open either notebook using Google Colab or Jupyter Notebook.
3. Run the cells sequentially.
4. The main notebook generates the sales dataset, while the SQL notebook demonstrates database-based analysis.

## Project Status

Completed as a practical exercise in Business Data Mining and Warehousing. 

