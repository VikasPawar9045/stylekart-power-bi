![StyleKart India by Vikas Pawar. Monthly sales peaked at ₹40.82 lakh in December 2025.](images/monthly-sales.png)

**[Power BI report](StyleKart-Dashboard.pbix)**  ·  [Data model and 18 DAX measures](docs/model-and-dax.md)  ·  [Sizing analysis query](docs/fit-returns.dax)

I built this three-page Power BI report to see which products drive sales, who buys them and why customers send them back. I used **50,000 synthetic orders** from StyleKart India, a fictional fashion retailer, covering January 2024 to July 2026.

## Where would I test a better size guide?

Size or fit was the most common reason for a return, accounting for **1,542 of 4,798 returns (32.14%)**. I compared the number of fit returns with the share of orders that came back for that reason.

| Category | Delivered or returned orders | Fit returns | Fit return rate |
|:--|--:|--:|--:|
| Women Ethnic Wear | 9,065 | **322** | 3.55% |
| Winter Wear | 2,552 | 106 | **4.15%** |
| All eight categories | 44,808 | 1,542 | 3.44% |

**I’d start with Women Ethnic Wear.** Winter Wear had the highest rate, but Women Ethnic Wear had three times as many fit returns. I’d test a more detailed size guide against the current one and compare fit returns per 100 eligible orders after the same return window.

## Dashboard walkthrough

### 01 · Sales overview

Sales reached **₹8.45 crore** across 46,551 non-cancelled orders. Women Ethnic Wear led with ₹2.57 crore, or 30.43% of sales. The **Order status** button shows how the 50,000 orders break down.

![Sales overview with monthly trends, top products and sales by region and category](images/01-sales-overview.png)

### 02 · Customers and products

The **High-Value** segment accounted for 1,884 of 6,177 active customers and **73.63% of sales**. I used lifetime purchase history to group customers, so changing the date range leaves their segment labels in place.

![Customer and product analysis with customer segments, age groups, payment methods and product rankings](images/02-customers-and-products.png)

### 03 · Regions and returns

Delivery averaged **8.85 days in the North-East** and **5.19 days in the North**. The North-East also had the lowest regional return rate at 9.70%. I’d compare promised and actual delivery dates before attributing returns to shipping delays.

![Regional results showing state sales, delivery time, return rates by category and the reasons for returns](images/03-regions-and-returns.png)

## Explore the report

1. Open [StyleKart-Dashboard.pbix](StyleKart-Dashboard.pbix) on GitHub, choose **Download raw file** and open it in Power BI Desktop. The data is embedded in the file.
2. On **Sales Overview**, choose **Women Ethnic Wear** under Category to see its 10,090 orders. Clear the selection to return to all categories.
3. Use **Ctrl + click** on the upper-right buttons in Power BI Desktop to see order status, customer rankings and the state map. Each page has its own slicers.

**How I count sales and returns**  
Sales add up order values after discounts and exclude cancellations. Returned orders still contribute to that figure, so it measures order value before refunds. The overall return rate is **4,798 ÷ (40,010 delivered + 4,798 returned) = 10.71%**.

[View the calculations](docs/model-and-dax.md) · [Get the category comparison query](docs/fit-returns.dax)

---

**[Vikas Pawar](https://github.com/VikasPawar9045)** · Data Analyst
