# Retail Sales & Profit Performance | Tableau Dashboard

## Project Overview

This Tableau project analyzes retail business performance across product categories, customers, sales channels, states, and cities. The objective is to determine whether the company is performing well by examining sales growth, profitability, customer purchasing behavior, discounts, and achievement of yearly sales targets.

The project includes an interactive performance scorecard and a Tableau Story that brings individual visualizations together to support a business performance assessment.

## Dashboard Preview

![California performance scorecard showing six retail performance visualizations](images/dashboard-overview.png)

## Business Questions

- How are sales and profit changing over time?
- Which product categories, customers, states, and cities contribute most to business performance?
- Which sales channels generate the highest sales?
- How do discounts and order quantities relate to sales performance?
- Is the company meeting its yearly sales goals?

## Visualizations & Key Findings

### 1. Category Sales vs. Yearly Sales Goals

Compares sales across product categories against annual goals, helping identify gaps between actual performance and business targets.

![Category sales and yearly goals](images/category-sales-targets.png)

### 2. Sales Performance by Channel

Uses clustering to compare sales channels and identify stronger and weaker contributors. The story highlights in-store sales as a strong contributor.

![Sales channel clustering](images/sales-channels.png)

### 3. Order Quantity Distribution

A histogram shows the distribution of order quantities. The displayed order counts are relatively consistent across the plotted groups.

![Order quantity histogram](images/order-quantity-distribution.png)

### 4. Sales Targets and Discounts

A bullet chart compares sales performance with targets and uses color to represent applied discounts. It highlights the gap between actual sales and targets and allows exploration of the relationship between sales and discounts.

![Sales targets and discount analysis](images/sales-target-discounts.png)

### 5. Top-Performing Customers

A bar chart compares customer sales and profit against an average-sales reference line. Approximately half of the displayed customers exceed the sales average, highlighting differences in customer contribution.

![Top-performing customers](images/customer-performance.png)

### 6. Top 10 Product Categories by Profit

A treemap highlights the most profitable product categories. Tech Accessories leads the displayed categories with approximately 901.94K in profit, followed by Desktop Computers (796.04K) and Phones (786.28K).

![Top ten product categories by profit](images/category-profit.png)

### 7. Profit Distribution by State

A box-and-whisker plot compares state-level profit distributions. California stands out as a strong performer, while profitability varies considerably across the selected states.

![State profit distribution](images/state-profit-distribution.png)

### 8. Sales vs. Profit by City

A scatter plot identifies cities with stronger or weaker sales and profit performance, including high-performing outliers.

![Sales versus profit by city](images/city-sales-profit.png)

### 9. Sales Performance by State and City

A stacked bar chart compares state-level sales and city-level contributions. California has the largest sales total among the states displayed.

![State and city sales breakdown](images/state-city-sales.png)

### 10. Monthly Running Sales and Profit

A dual-axis line chart tracks cumulative sales and profit over time using trend lines and reference lines. In the displayed California view, cumulative sales reach approximately 3.66M and cumulative profit reaches 1.54M.

![Monthly running sales and profit](images/monthly-sales-profit.png)

## Overall Conclusion

The company demonstrates growth in sales and profit, with particularly strong performance in California, selected product categories, and in-store sales. However, the project identifies a gap between actual sales and yearly targets. Growth alone does not establish that the company is meeting its business objectives.

The analysis points to opportunities to review sales targets, investigate underperforming regions and channels, strengthen customer engagement, and assess whether discount strategies improve profitability.

## Tableau Techniques Used

- Calculated fields for sales, profit, profit margin, and goal achievement
- Table calculations for running totals
- Level of Detail (LOD) calculations for state-level analysis
- Filters and parameters for state selection and profit thresholds
- Reference lines, trend lines, and clustering
- Interactive dashboards and Tableau Story

## Repository Structure

```text
retail-sales-tableau-dashboard/
├── README.md
├── retail-sales-dashboard.twbx
└── images/
    ├── dashboard-overview.png
    ├── category-sales-targets.png
    ├── sales-channels.png
    ├── order-quantity-distribution.png
    ├── sales-target-discounts.png
    ├── customer-performance.png
    ├── category-profit.png
    ├── state-profit-distribution.png
    ├── city-sales-profit.png
    ├── state-city-sales.png
    └── monthly-sales-profit.png
```

## How to Explore the Project

1. Download the packaged Tableau workbook: [retail-sales-dashboard.twbx](retail-sales-dashboard.twbx).
2. Open it in a compatible version of Tableau Desktop or Tableau Reader.
3. Explore the scorecard and the Tableau Story.
4. Use available filters and parameters to examine performance across different segments.

## Tools

- Tableau
- Data visualization and business performance analysis

The screenshots show the exported views; use the packaged Tableau workbook to explore the interactive project.
