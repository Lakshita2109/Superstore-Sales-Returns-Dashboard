# DAX measures

All measures are in the `Orders` table.

```dax
Total Sales =
SUM(Orders[Sales])

Total Profit =
SUM(Orders[Profit])

Profit Margin =
DIVIDE([Total Profit], [Total Sales])

Total Orders =
DISTINCTCOUNT(Orders[Order ID])

Returned Orders =
CALCULATE([Total Orders], Returns[Returned] = "Yes")

Return Rate =
DIVIDE([Returned Orders], [Total Orders])

Overall Return Rate =
CALCULATE([Return Rate], ALL(Orders))

Returned Sales =
CALCULATE([Total Sales], Returns[Returned] = "Yes")

Return Rate (50+ orders) =
IF([Total Orders] >= 50, [Return Rate])

West Return Rate =
CALCULATE([Return Rate], Orders[Region] = "West")

West Share of Returns =
DIVIDE(CALCULATE([Returned Orders], Orders[Region] = "West"), CALCULATE([Returned Orders], REMOVEFILTERS(Orders[Region])))

Sales Last Year =
CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))

Sales Growth =
DIVIDE([Total Sales] - [Sales Last Year], [Sales Last Year])

Return Colour =
IF([Return Rate] > 1.5 * [Overall Return Rate], "#DC3C3D", "#C2C2C2")

Profit Colour =
IF([Total Profit] < 0, "#DC3C3D", "#257DE0")
```

## Calculated columns

```dax
Discount Order =
SWITCH(TRUE(), Orders[Discount] = 0, 1, Orders[Discount] <= 0.2, 2, 3)

Discount Band =
SWITCH(TRUE(), Orders[Discount] = 0, "No discount", Orders[Discount] <= 0.2, "1-20%", "Over 20%")
```
