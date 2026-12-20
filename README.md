# Retail Business Insights

A Power BI report exploring retail sales and product profitability across regions and years.

## Report pages
- **Sales overview:** KPIs, profit by product category, and sales by year and region.
- **Product profitability:** Profit by product, with region, product category and year slicers.
- **Insights and actions:** A static, unfiltered 2020–2024 snapshot and recommended actions.

## Unfiltered snapshot
- Total sales: 264.27M; orders: 4K; total profit: 49.52M; profit margin: 18.74%.
- Electronics was the highest-profit category at 19.11M.
- South sales fell from 28.42M in 2023 to 12.65M in 2024; North fell from 12.35M to 7.29M. Check period coverage before comparing years.
- No product losses were shown at the aggregate level; Flour was lowest at 10,872. Use slicers to check narrower segments.
- Churn drivers are not established by this model. Defining churn and adding customer history and relevant experience data are needed.

## Getting started
Download `Retail Business Insights.pbix` and open it in Power BI Desktop. Navigate the report pages and use the slicers to explore segments.

## Data model
The model includes `fact_sales`, `Dim_Customer`, `Dim_Date`, `Dim_Product`, `Dim_Region` and `Retail_Sales`.

## DAX measures
```dax
Total Sales = SUM(Fact_Sales[sales_amount])
Total Orders = DISTINCTCOUNT(fact_sales[order_id])
Total Profit = SUM(fact_sales[profit])
Profit Margin = DIVIDE([Total Profit],[Total Sales],0)
```

### Additional examples
These examples use the same model but are not included in the current report. Add them as measures in Power BI if needed.

```dax
Sales (all regions) = CALCULATE([Total Sales], ALL(Dim_Region))
Sales share of all regions = DIVIDE([Total Sales], [Sales (all regions)], 0)
Orders with a profitable row = CALCULATE(DISTINCTCOUNT(fact_sales[order_id]), FILTER(fact_sales, fact_sales[profit] > 0))
Average row profit = AVERAGEX(fact_sales, fact_sales[profit])
```

The region measures remove filters from Dim_Region only. Orders with a profitable row counts distinct orders with at least one positive-profit fact row; average row profit is the mean across fact rows.
