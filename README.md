# Financial Performance Dashboard (Power BI)

An interactive Power BI dashboard that analyses sales and profit across segments, countries, products and discount bands, and shows where the business makes and loses money.

## Business Problem
A finance or sales manager needs to know which segments, products and markets drive profit, and where discounting or pricing is hurting results. This project turns 700 sales transactions into a dashboard that answers those questions.

## Dataset
- **Source:** Financial Sample dataset (Microsoft Power BI sample data) <!-- confirm the source before publishing -->
- **Size:** 700 transactions, 16 columns
- **Period:** September 2013 to December 2014
- **Coverage:** 5 segments, 5 countries, 6 products, 3 discount bands
- **Cleaning:** The cleaned data is in `Financial_Sample_Cleaned.xlsx`. Date fields were split into Month Number, Month Name and Year. Transactions with no discount have a blank Discount Band.

## Tools Used
Power BI (6-page report, slicers, page navigation), DAX, Excel

## Key Measures (DAX)
| Measure | DAX |
|---------|-----|
| Total Sales | `SUM('Sales Data'[Sales])` |
| Total Profit | `SUM('Sales Data'[Profit])` |
| Profit Margin % | `DIVIDE([Total Profit],[Total Sales])` |
| Total Units Sold | `SUM('Sales Data'[Units Sold])` |
| Transaction Count | `COUNTROWS(Sales)` |

The dashboard also includes month-over-month sales %, sales month-to-date and year-to-date, and a profitable / loss-making flag for each segment.

## Key Findings
- **Total sales of $118.7M and total profit of $16.9M**, an overall margin of 14.2%.
- **Enterprise is the only loss-making segment.** It sold $19.6M but lost $0.6M, a margin of -3.1%. All 58 loss-making transactions in the data belong to Enterprise, and every one carries a Medium or High discount.
- **Discounting is costly.** High-discount sales earn a 9.1% margin, against 17.9% for Low-discount sales.
- **Channel Partners is the most efficient segment.** It has a 73.1% margin, but only $1.8M in sales, so it is small.
- **Government and Small Business drive revenue.** Together they bring in $94.9M, about 80% of total sales.
- **Paseo is the top product.** It accounts for about 28% of total sales ($33.0M).
- **Sales and profit rank countries differently.** The USA has the highest sales ($25.0M), but France earns the most profit ($3.8M).
- **Sales are volatile.** Sales rose from $26.4M in 2013 (September to December) to $92.3M in 2014, and more than doubled from November to December 2014.

## Recommendations
- Review Enterprise pricing and discount rules. A High or Medium discount on this segment turns sales into losses.
- Set a cap on High-band discounts, since they earn roughly half the margin of Low-band discounts.
- Look at growing Channel Partners, since each dollar sold there is far more profitable.

## Dashboard Pages
The report has 6 pages with navigation buttons and slicers (segment, product, country, year).

**1. Executive Summary:** headline KPIs, sales and profit trend, and sales by segment, product and country.
![Executive Summary](Screenshot%202026-09-17%20161015.png)

**2. Segment & Profitability:** sales, profit and margin by segment, with a profitable / loss-making flag.
![Segment and Profitability](Screenshot%202026-09-17%20161030.png)

**3. Product Performance:** sales, margin and sales rank for each of the 6 products.
![Product Performance](Screenshot%202026-09-17%20161048.png)

**4. Geography:** sales and profit by country.
![Geography](Screenshot%202026-09-17%20161106.png)

**5. Discounting & Pricing Analysis:** discount rate by band, and discount against profit for each segment.
![Discounting and Pricing Analysis](Screenshot%202026-09-17%20161205.png)

**6. Time Trends:** month-over-month sales, plus month-to-date and year-to-date sales.
![Time Trends](Screenshot%202026-09-17%20161221.png)

## Files in this repository
| File | Description |
|------|-------------|
| `Financial Analysis Project.pbix` | Power BI dashboard (open with Power BI Desktop) |
| `Financial_Sample_Cleaned.xlsx` | Cleaned dataset used in the dashboard |

## Author
Asbiya Banu Iqbal Hussain | M.Sc. Computer Science
[LinkedIn](https://www.linkedin.com/in/asbiya-banu) | [GitHub](https://github.com/AsbiyaBanu)
