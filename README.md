# Superstore Sales & Returns Dashboard

A two-page Power BI dashboard that looks at where a retailer makes and loses money, and which regions have a returns problem.

![Sales overview](images/sales_overview.png)
![Returns analysis](images/returns_analysis.png)

*The images are previews drawn from the same data and layout. Power BI's own rendering may look slightly different.*

## Key findings

- **Returns are a regional problem.** The West has an 11.7% return rate, against about 3% in every other region. It accounts for 64% of returned orders, and its rate rose every year, from 9.6% in 2014 to 13.2% in 2017.
- **Heavy discounts lose money.** Sales discounted by more than 20% have a -37.3% profit margin, against 29.5% with no discount.
- **Tables lose the most.** They lost about $17.7K in total, despite about $207K in sales.

## Suggested actions

1. Investigate West returns by product, supplier and delivery, starting with California, which has the most returned orders.
2. Require approval for discounts above 20%.
3. Review pricing and discounts on Tables.

## Data

Tableau's public Sample Superstore dataset, about a fictional US retailer: 9,994 order lines (2014 to 2017) and 296 returned orders. It doesn't include return reasons, so the dashboard shows where returns are high, not why.

## How it works

- **Power Query:** sets data types and removes one duplicate order line
- **Model:** Orders linked to Returns and to a Date table
- **DAX:** see [DAX_Measures.md](DAX_Measures.md)
- **Return flag:** bars turn red when a return rate is more than 1.5 times the overall rate

## Open it

1. Download this repository.
2. Open `Superstore_Sales_Returns_Dashboard.pbit` in Power BI Desktop (Windows).
3. When asked for `DataFilePath`, enter the full path to `data/Superstore_Sales_Returns_Data.xlsx` on your computer, then click Load.

## Tools

Power BI, Power Query, DAX, Excel.
