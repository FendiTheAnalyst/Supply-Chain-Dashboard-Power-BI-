# Supply Chain Dashboard (Power BI)

A one-page Power BI dashboard built from a practice supply chain dataset. I wrote the business questions myself, chose the chart for each one, and wrote the DAX measures.

![Dashboard](images/Dashboard.png)

## Dataset

- **Source:** "Kaggle
- **Licence:** CC0 (public domain)
- **Size:** 100 rows, one row per SKU
- **Columns used:** Product type, SKU, Price, Availability, Number of products sold, Revenue generated, Customer gender, Stock levels, Lead times, Order quantities
- **Product types:** skincare, haircare, cosmetics

## Dashboard contents

- Total revenue, average price, total units sold, top 10 share, at-risk SKUs
- Revenue and units sold by product type
- Average lead time by product type
- Revenue by customer gender
- Orders vs stock by product type
- Orders vs stock by SKU
- Price vs units sold
- Low stocks, high sales
- Lead time vs availability

## DAX measures

![DAX measures](images/Measures.png)

```DAX
Total Revenue = SUM(supply_chain_data[Revenue generated])

Top 10 Revenue =
SUMX(
    TOPN(10, ALL(supply_chain_data), supply_chain_data[Revenue generated]),
    supply_chain_data[Revenue generated]
)

Top 10 Share = DIVIDE([Top 10 Revenue], [Total Revenue])

At Risk SKUs =
CALCULATE(
    DISTINCTCOUNT(supply_chain_data[SKU]),
    supply_chain_data[Stock levels] <= 50,
    supply_chain_data[Number of products sold] > 700
)
```

## Key findings

- **13 best-selling products are running low on stock.** I defined "low stock" as 50 units or below and "high sales" as more than 700 units sold. The scatter plot and the `At Risk SKUs` measure both give 13.
- **Three of them are the most urgent:** SKU78 (stock 5, 946 sold), SKU47 (stock 4, 910 sold) and SKU4 (stock 5, 871 sold). SKU78 comes first because, with equal stock, it sells faster than SKU4.
- **Top 10 SKUs make up 16.56% of total revenue** (95,674.83 of 577,605), so revenue is fairly spread out and not dependent on a few products.
- **Skincare is the only product type where average order quantity is higher than average stock**, but the SKU-level scatter plot shows its products are split roughly half and half. So no product type is *consistently* higher.

## How I read the data

- Stock and sales cut-offs were chosen by looking at the spread of the data, not by default values.
- Averages were checked against individual products before drawing conclusions.
- Rankings use a tie-breaker: when stock is equal, the faster-selling product goes first.

## Tools

- Power BI Desktop (Power Query for loading, DAX for measures)

## Files

```
├── README.md
├── data/
│   └── supply_chain_data.csv
├── dashboard/
│   └── Supply_chain_dashboard.pbix
└── images/
    ├── Dashboard.png
    └── Measures.png
```

## Author
##Moka Victoria

Dataset by harshsingh2209 on Kaggle, released under CC0.
