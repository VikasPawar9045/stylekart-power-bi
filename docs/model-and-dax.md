# StyleKart India | Data model and DAX

[Dashboard walkthrough](../README.md) · [Power BI file](../StyleKart-Dashboard.pbix) · [Category comparison](fit-returns.dax)

I used one shared model across all three pages. Each order has a unique order ID and one product ID. Its quantity can exceed one, which is why unit counts and order counts differ.

## Relationships

All five relationships are active. Filters flow from the **one** side to the **many** side. Geography reaches orders through customers.

| One | Many | Matching column on each side |
|:--|:--|:--|
| Geography · 48 locations | Customers · 9,000 customers | `Geography Key` → `Geography Key` |
| Customers · 9,000 customers | Orders · 50,000 orders | `Customer_ID` → `Customer_ID` |
| Products · 200 products | Orders · 50,000 orders | `Product_ID` → `Product_ID` |
| Date · 943 days | Orders · 50,000 orders | `Date` → `Order_Date` |
| Orders · 50,000 orders | Returns · 4,798 returns | `Order_ID` → `Order_ID` |

Power Query loads all six tables from data embedded in the report. The date slicer follows **order date**, including when I count returns. A January return for an order placed in December therefore belongs to December in this analysis.

## Checks with all filters cleared

| Check | Reconciliation |
|:--|:--|
| Order volume | 40,010 delivered + 4,798 returned + 3,449 cancelled + 910 failed deliveries + 533 shipped + 300 processing = **50,000** |
| Sales base | 50,000 orders − 3,449 cancellations = **46,551** |
| Average order value | ₹84,458,107.50 ÷ 46,551 = **₹1,814.31** |
| Active customers | 1,354 new + 4,823 returning = **6,177** customers with a non-cancelled order |
| Overall return rate | 4,798 returns ÷ 44,808 delivered or returned orders = **10.71%** |
| Fit return rate | 1,542 fit returns ÷ 44,808 delivered or returned orders = **3.44%** |
| Share of returns due to fit | 1,542 fit returns ÷ 4,798 returns = **32.14%** |

## Reproduce the sizing analysis

Open the [DAX query](fit-returns.dax), copy it into DAX query view in the [report](../StyleKart-Dashboard.pbix) and choose **Run**. It returns eight rows, one per category. The two measures defined inside the query apply only to that query. The 18 measures below are stored in the report.

## Sales and orders

Sales exclude cancellations and include returned and failed-delivery orders. I use the same order population for sales and average order value. `KEEPFILTERS` preserves any narrower status selection on the report.

```dax
Total Orders =
COUNTROWS ( Orders )
```

```dax
Valid Orders =
CALCULATE (
    [Total Orders],
    KEEPFILTERS ( Orders[Order_Status] <> "Cancelled" )
)
```

```dax
Total Sales =
CALCULATE (
    SUM ( Orders[Sales_Amount] ),
    KEEPFILTERS ( Orders[Order_Status] <> "Cancelled" )
)
```

```dax
Total Quantity =
CALCULATE (
    SUM ( Orders[Quantity] ),
    KEEPFILTERS ( Orders[Order_Status] <> "Cancelled" )
)
```

```dax
Average Order Value =
DIVIDE ( [Total Sales], [Valid Orders] )
```

## Customer segments

The customer table holds lifetime segment labels. I count active customers from the orders table to respect the date and product selections. The returning customer card groups the Returning, Regular and High-Value segments together. The sales chart shows all four segments separately.

```dax
Total Customers =
CALCULATE (
    DISTINCTCOUNT ( Orders[Customer_ID] ),
    KEEPFILTERS ( Orders[Order_Status] <> "Cancelled" )
)
```

```dax
New Customers =
CALCULATE (
    [Total Customers],
    KEEPFILTERS ( Customers[Customer_Segment] = "New" )
)
```

```dax
Returning Customers =
CALCULATE (
    [Total Customers],
    KEEPFILTERS ( Customers[Customer_Segment] <> "New" )
)
```

## Returns and delivery

I use order status to count returns. Only delivered or returned orders enter the rate calculation. Both delivery measures skip missing durations.

```dax
Total Returns =
CALCULATE (
    [Total Orders],
    KEEPFILTERS ( Orders[Order_Status] = "Returned" )
)
```

```dax
Return Rate % =
DIVIDE (
    [Total Returns],
    CALCULATE (
        [Total Orders],
        KEEPFILTERS ( Orders[Order_Status] IN { "Delivered", "Returned" } )
    )
)
```

```dax
Average Delivery Days =
AVERAGE ( Orders[Delivery_Days] )
```

```dax
Delivery Orders =
COUNT ( Orders[Delivery_Days] )
```

## Monthly trends

The month on the chart sets the filter context for sales. Growth compares that month with the previous calendar month. `DIVIDE` returns a blank when the previous month has no sales.

```dax
Monthly Sales =
[Total Sales]
```

```dax
Sales Growth % =
VAR CurrentSales = [Total Sales]
VAR PreviousSales =
    CALCULATE ( [Total Sales], PREVIOUSMONTH ( 'Date'[Date] ) )
RETURN
    DIVIDE ( CurrentSales - PreviousSales, PreviousSales )
```

## Display units and card label

The model stores sales in rupees. One lakh is ₹100,000 and one crore is ₹10,000,000. I use the numeric return rate for comparisons and a separate text label on the overview card.

```dax
Sales in Crore =
DIVIDE ( [Total Sales], 10000000 )
```

```dax
Sales in Lakh =
DIVIDE ( [Total Sales], 100000 )
```

```dax
Monthly Sales in Lakh =
DIVIDE ( [Monthly Sales], 100000 )
```

```dax
Return Rate Label =
IF (
    NOT ISBLANK ( [Return Rate %] ),
    FORMAT ( [Return Rate %], "0.00%" ) & " return rate"
)
```

[Back to the dashboard](../README.md) · [Vikas Pawar](https://github.com/VikasPawar9045)
