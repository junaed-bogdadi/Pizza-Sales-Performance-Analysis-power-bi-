<div align="center">

# Pizza Sales Performance Analytics

### Restaurant Business Intelligence | Sales & Demand Analysis

An interactive Power BI analytics project focused on
revenue performance, customer purchasing patterns,
product demand, and operational decision-making.

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-14213D?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power_Query-217346?style=for-the-badge)
![Business Intelligence](https://img.shields.io/badge/Business_Intelligence-DC2626?style=for-the-badge)

[Dashboard](#dashboard-preview) •
[Key Insights](#key-business-insights) •
[DAX](#dax-measure-library) •
[Download Project](#download-project)

</div>

---

## Executive Summary

This project transforms transactional pizza sales data
into an interactive business intelligence reporting
solution using Microsoft Power BI.

The analytical framework focuses on sales performance,
customer purchasing patterns, product popularity,
revenue contribution, and demand fluctuations.

The objective is to support evidence-based decisions
in restaurant operations, inventory management,
menu optimization, and promotional planning.

---

## Key Performance Indicators

<div align="center">

| Total Revenue | Total Orders | Total Pizzas Sold |
|:-------------:|:------------:|:-----------------:|
| **$817.86K** | **21.35K** | **49.57K** |

| Average Order Value | Average Pizzas per Order |
|:-------------------:|:------------------------:|
| **$38.31** | **2.32** |

</div>

> All figures represent rounded values displayed
> in the published dashboard screenshots.

---

## Dashboard Preview

### 01. Executive Sales Overview

<div align="center">

<img src="./screenshort%201.jpeg" alt="Pizza Sales Executive Dashboard" width="100%">

</div>

**Analytical Coverage**

- Revenue and order performance
- Average order value
- Monthly sales fluctuations
- Weekday demand patterns
- Category-wise revenue contribution
- Size-wise sales distribution
- Interactive category, size, and month filters

---

### 02. Best & Worst Product Performance

<div align="center">

<img src="./screenshort%202.jpeg" alt="Pizza Product Performance Dashboard" width="100%">

</div>

**Analytical Coverage**

- Top five products by revenue
- Bottom five products by revenue
- Product-level sales volume
- Comparative product rankings
- Interactive product performance analysis

---

## Business Objectives

The project addresses the following business questions:

- How much revenue does the pizza business generate?
- What is the average customer order value?
- Which weekdays experience the highest demand?
- Which pizza categories contribute most to sales?
- Which pizza sizes generate the highest revenue?
- Which products demonstrate stronger or weaker performance?
- How can sales insights support operational planning?

---

## Dataset Overview

The report references a transactional table
named `pizza_sales`.

| Field | Description |
|:------|:------------|
| pizza_id | Sales record identifier |
| order_id | Unique order identifier |
| pizza_name_id | Pizza product code |
| quantity | Number of pizzas purchased |
| order_date | Transaction date |
| order_time | Transaction time |
| unit_price | Price per pizza |
| total_price | Transaction-line revenue |
| pizza_size | Pizza size |
| pizza_category | Product category |
| pizza_ingredients | Product ingredients |
| pizza_name | Product name |

### Data Granularity

Each record represents a pizza sales transaction line.

A single order may contain multiple transaction lines.
Therefore, total orders must be calculated using
a distinct count of order identifiers.

---

## Analytical Workflow

```mermaid
flowchart LR
    A[Excel Source] --> B[Power Query]
    B --> C[Data Transformation]
    C --> D[Power BI Model]
    D --> E[DAX Measures]
    E --> F[Dashboard]
    F --> G[Business Insights]
    G --> H[Recommendations]
```

---

## Data Preparation

The documented transformation process includes:

- Importing the Excel source worksheet.
- Promoting column headers.
- Assigning appropriate data types.
- Standardizing pizza size labels.
- Preparing transaction fields for analysis.
- Creating calculated sales measures.
- Developing interactive dashboard filters.

---

## DAX Measure Library

The following examples use the documented table
and field names.

Ratio measures are presented with the recommended
`DIVIDE()` implementation for safer calculations.

### Total Revenue

```dax
Total Revenue =
SUM(pizza_sales[total_price])
```

### Total Orders

```dax
Total Orders =
DISTINCTCOUNT(pizza_sales[order_id])
```

### Total Pizzas Sold

```dax
Total Pizzas Sold =
SUM(pizza_sales[quantity])
```

### Average Order Value

```dax
Average Order Value =
DIVIDE(
    [Total Revenue],
    [Total Orders],
    0
)
```

### Average Pizzas per Order

```dax
Average Pizzas per Order =
DIVIDE(
    [Total Pizzas Sold],
    [Total Orders],
    0
)
```

> These examples include proposed DAX improvements.
> The existing Power BI template has not been modified.

---

## KPI Definitions

| KPI | Calculation |
|:----|:------------|
| Total Revenue | Sum of total transaction prices |
| Total Orders | Distinct count of order IDs |
| Total Pizzas Sold | Sum of pizza quantities |
| Average Order Value | Total Revenue / Total Orders |
| Average Pizzas per Order | Total Pizzas Sold / Total Orders |

---

## Key Business Insights

### 01 — Weekday Demand Intelligence

Friday records the highest displayed sales volume,
approximately **8.2K pizzas**.

Sunday records the lowest volume,
approximately **6.0K pizzas**.

| Weekday | Approximate Pizzas Sold |
|:--------|-----------------------:|
| Friday | 8.2K |
| Saturday | 7.5K |
| Thursday | 7.5K |
| Tuesday | 6.9K |
| Wednesday | 6.9K |
| Monday | 6.5K |
| Sunday | 6.0K |

**Business Implication:** Align staffing schedules
and ingredient preparation with observed demand patterns.

---

### 02 — Category-wise Revenue Performance

| Pizza Category | Revenue Contribution |
|:---------------|---------------------:|
| Classic | 26.91% |
| Supreme | 25.46% |
| Chicken | 23.96% |
| Veggie | 23.68% |

Classic pizzas generate the largest individual
revenue contribution and the highest displayed
category sales volume.

**Business Implication:** Maintain appropriate
inventory availability for high-demand categories.

---

### 03 — Pizza Size Performance

| Pizza Size | Revenue Contribution |
|:-----------|---------------------:|
| Large | 45.89% |
| Medium | 30.49% |
| Small | 21.77% |

Large pizzas contribute approximately 46%
of the total displayed revenue.

Other sizes account for the remaining share.

**Business Implication:** Evaluate size-based
menu pricing and promotional opportunities
alongside ingredient costs.

---

### 04 — Monthly Sales Patterns

Monthly pizza sales generally range between
approximately 3.9K and 4.4K units.

September, October, and December appear near
the lower end of the displayed sales range.

**Business Implication:** Investigate seasonal demand
patterns before introducing targeted promotions.

---

### 05 — Product Performance

The product ranking dashboard shows a substantial
variation in revenue between leading and lower-ranked
pizza products.

- Leading products generate approximately $43K in revenue.
- The lowest-ranked displayed product generates
  approximately $12K in revenue.

**Business Implication:** Review product pricing,
customer demand, ingredient costs, and menu positioning.

Revenue rankings alone do not establish profitability.

---

## Strategic Business Recommendations

| Business Area | Recommended Action |
|:--------------|:-------------------|
| Workforce Planning | Align staffing with higher-demand weekdays |
| Inventory Management | Prioritize ingredients for popular products |
| Menu Optimization | Evaluate low-performing pizza products |
| Revenue Growth | Explore size-based promotional strategies |
| Marketing | Investigate lower-volume periods |
| Profitability | Introduce ingredient cost and margin analysis |
| Operations | Develop hourly demand analysis |

---

## Tools & Technologies

| Technology | Application |
|:-----------|:------------|
| Microsoft Power BI | Business intelligence reporting |
| Power Query | Data import and transformation |
| DAX | KPI and analytical measure development |
| Microsoft Excel | Referenced source data format |
| Interactive Slicers | Dynamic report filtering |

---

## Repository Structure

```text
Pizza-Sales-Performance-Analysis-power-bi-/
│
├── pizza sales analysis  .pbit
├── screenshort 1.jpeg
├── screenshort 2.jpeg
└── README.md
```

---

## Download Project

<div align="center">

[![Download Power BI Template](https://img.shields.io/badge/Download_Power_BI_Template-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](./pizza%20sales%20analysis%20%20.pbit)

[![View Repository](https://img.shields.io/badge/View_GitHub_Repository-181717?style=for-the-badge&logo=github)](https://github.com/junaed-bogdadi/Pizza-Sales-Performance-Analysis-power-bi-)

</div>

---

## How to Open the Project

1. Download the Power BI template.
2. Open the `.pbit` file in Microsoft Power BI Desktop.
3. Provide a compatible Excel source workbook.
4. Open Power Query Editor if the source path needs updating.
5. Modify the Source step to reference the local workbook.
6. Ensure the workbook contains the expected
   `pizza_sales` worksheet and required fields.
7. Apply changes and refresh the report.
8. Explore the dashboard using interactive filters.

> **Important:** The source dataset is not included
> in this repository. The `.pbit` template requires
> a compatible data source to refresh and display results.

---

## Analytical Limitations

- Dashboard KPI values are rounded.
- The source dataset is not publicly included.
- Calculations have not been independently reproduced.
- Product names are truncated in the screenshots.
- Pizza Sold and Pizza Qty chart definitions
  require further clarification.
- Revenue contribution does not represent profit margin.
- Observed sales patterns do not establish causation.

---

## Future Enhancements

- Parameterized data source connections
- Standardized pizza size labels
- Consistent KPI and chart naming
- Automated data quality validation
- Hourly demand and rush-hour analysis
- Ingredient-level inventory analysis
- Product profitability and contribution margin
- Sales forecasting
- Improved dashboard accessibility and readability

---

## About the Author

<div align="center">

### Junaed Bogdadi

**Data Analytics & Business Intelligence Portfolio**

Power BI · Microsoft Excel · Data Visualization

[![GitHub](https://img.shields.io/badge/GitHub-Junaed_Bogdadi-181717?style=for-the-badge&logo=github)](https://github.com/junaed-bogdadi)

---

**Turning Transactional Data into Actionable Business Intelligence**

</div>
