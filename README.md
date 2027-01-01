# dataanalysisforecomerce
# E-Commerce Sales and Profitability Analysis

Sales and profit analysis of e-commerce orders (2011–2014) using Excel, SQL and Power BI, done as part of the Data Analysis Internship Program at Primeor Solutions.

## Objective
Find how much the business sells and earns, which products and markets perform well, and where money is being lost.

## Dataset
About 51,000 order lines with 21 columns: order, customer, location, product, sales, quantity, discount, profit and shipping cost. It covers 7 markets and 147 countries.

## Files
| File | Content |
|---|---|
| `ECOMMERCE.csv` | Source data |
| `Excel_Work.xlsx` | Cleaning, calculations and pivot charts |
| `SQL_TASKS.sql` | SQL queries |
| `SQL_Insights.pdf` | Business insights |
| `Power_BI.pbix` | Interactive dashboard |
| `Project_Work_Explanation.pdf` | Project report |

## Process
1. **Excel:** removed a duplicate line, fixed date formats and extra spaces, filled missing customer names and flagged missing dates.
2. **SQL:** ranked products and customers, compared regions, markets and categories, and checked discounts, losses, monthly sales and shipping modes.
3. **Power BI:** built three pages (Overview, Sales Analysis, Customer Analysis) with KPI cards and charts.

## Key Results
- **Total sales:** 12.64M; **profit:** 1.47M (11.6% margin); **orders:** 25,029.
- **Technology** is the most profitable category (663K); **Furniture** earns the least (286K).
- **APAC** is the largest market (3.58M), followed by EU (2.94M) and US (2.30M).
- **Discounts** above 20% are linked to losses. The Tables sub-category lost about 64K.
- **Losses:** 6,119 orders (24.4%) ended with a net loss.

## Limitations
- About 61% of order dates are missing, so monthly trends use only the rows with a date.
- The dataset does not state the currency.
- Customers are identified by name because there is no customer ID.
