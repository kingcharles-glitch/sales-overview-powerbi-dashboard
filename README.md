# Sales Overview Dashboard: Power BI

An interactive Power BI dashboard that analyzes revenue, profit and customers across countries, years, months, products and customer groups.

![Sales Overview](dashboard-overview.png)

![Sales detail](dashboard-detail.png)

## Project goal

Give a quick, filterable view of business performance: how much the company earns, how profitable it is, where sales come from, and which products and customer groups drive results.

## Tools

- **Power BI Desktop**: data model, measures and dashboard
- **DAX**: calculated measures
- **Excel**: source workbook

## Data

The source is one Excel workbook with six sheets. The customer emails use the `adventure-works.com` domain, so this appears to be Microsoft's AdventureWorks sample data.

| Sheet | Rows | Role |
|---|---|---|
| `SalesTable` | 58,798 order lines (26,863 orders) | Fact table: quantities, prices, costs, dates, keys |
| `Product` | 606 | Product names, colors, sizes, prices |
| `Customer` | 18,384 | Gender, marital status, occupation, education, income |
| `Territory` | 11 | Sales regions and countries |
| `Geography` | 655 | Cities, states and countries |
| `Date` | 2,191 | Calendar table (2005 to 2010) |

Orders in the sales table run from **1 July 2005 to 31 July 2008**. 2005 therefore covers July to December only, and 2008 covers January to July only.

## Data model

A star-style model: the sales table sits in the center and connects through key columns (`ProductKey`, `CustomerKey`, `SalesTerritoryKey`, `OrderDateKey`) to the product, customer, territory and date tables. Customers connect to geography through `GeographyKey`.

## Dashboard contents

**Page 1: Sales Overview**

- KPI cards: Revenue, Profit, COGS, Sales
- Sales and customers by country
- Yearly revenue
- Revenue by marital status
- Monthly sales
- Profit by customer name
- Slicers: Gender, Occupation, Education

**Page 2: Detail**

- Month-by-country table with revenue, sales count and profit
- Profit by product

## Headline numbers

| KPI | Value | How it is calculated |
|---|---|---|
| Revenue | 297.30M | Order quantity multiplied by unit price |
| COGS | 174.90M | Order quantity multiplied by product cost |
| Profit | 122.40M | Revenue minus COGS (about 41.2% margin) |
| Sales | 59K | Number of order lines (58,798) |

## Key insights

1. **Healthy margin:** profit is 122.40M on 297.30M of revenue, a margin of about 41%.
2. **Strong growth, with a caveat on the dates:** revenue rose from 29.9M in 2005 (July to December only) to 66.8M in 2006 and 99.8M in 2007. 2008 reached 100.7M in just seven months (January to July), already above full-year 2007.
3. **Two markets lead:** Australia (31.4% of revenue) and the United States (31.0%) together produce about 62% of revenue. The United States has the most order lines (20.7K) and customers (about 7.5K), while Australia earns slightly more revenue (93.5M against 92.1M), so Australian order lines are larger on average.
4. **Revenue is spread evenly across customer demographics:** married customers account for 51.5% of revenue and single customers for 48.5%. Female and male customers are almost level at 50.4% and 49.6%.
5. **Professionals are the biggest occupation group**, at about 34% of revenue (100.7M).
6. **Mountain-200 bikes lead profit.** The top product, Mountain-200 Black (size 46), earns about 6.6M in profit. By product-name family, Road models produce about 46% of profit, Mountain about 38% and Touring about 12%. The top five products make up about a quarter of all profit across the 130 products that were sold.
7. **No single customer dominates:** the highest-profit customer contributes 81K, around 0.07% of total profit.

## Reading the monthly chart correctly

The Monthly Sales chart adds up the same calendar month across all years. Because the data starts in July 2005 and ends in July 2008, not every month has the same number of years behind it. The drop between June and July is therefore partly a result of which years exist in the data, not necessarily a seasonal slump. A year slicer or a month-by-year view would give a fairer comparison.

## Data notes

- **Two ways to measure revenue.** In this workbook the `SalesAmount` column equals the price of one unit on every line, regardless of `OrderQuantity`, and it totals 28.41M. The dashboard calculates revenue as quantity multiplied by unit price, which gives 297.30M. Compare figures against the dashboard's definition, not against `SalesAmount`.
- **Product table:** only 130 of the 606 products appear in the sales data. The rest are mostly components with no price.
- **Empty columns:** `CarrierTrackingNumber` and `CustomerPONumber` are blank on every sales line.
- **No missing customers:** every customer in the sales table is found in the customer table.

## What I would do next

- Add a year slicer and a month-by-year view so partial years do not distort comparisons
- Add profit margin by product, country and customer group
- Add a product category view and a top-10 products table
- Add a customer income band analysis
- Confirm the revenue definition (quantity times price against `SalesAmount`) with the data owner

## How to use

1. Open the `.pbix` file in Power BI Desktop.
2. Use the Gender, Occupation and Education slicers to filter every visual.
3. Click a country, year or month to cross-filter the other charts.
