# Power BI Dashboard

A 3-page dashboard built from the clean files that `notebooks/main.ipynb` saves in `data/processed/`.

![Dashboard page](../images/powerbi_dashboard.png)

## How to open it

1. Run `notebooks/main.ipynb` first. Its last cell writes the 7 CSV files in `data/processed/`.
2. Open `ecommerce_dashboard.pbip` in **Power BI Desktop**.
3. Click **Home → Refresh** so it loads the newest CSV files.

All 7 CSV files are read from one folder, saved in a parameter called **DataFolder**. If you download the project, change it once to your own `data\processed\` folder: **Transform data → Edit parameters → DataFolder**, then click **Refresh**. Keep the `\` at the end.

> **Why .pbip and not only .pbix?** A `.pbip` file saves the report as normal text files (in `ecommerce_dashboard.Report` and `ecommerce_dashboard.SemanticModel`), so you can see every change on GitHub. The `.pbix` file is the same dashboard packed into one file.

## The pages

| Page | What it shows |
|---|---|
| **Dashboard** | 5 main numbers (revenue, sales lines, revenue per customer per year, average line value, units). Each one is compared with the year before. Also: revenue by year, revenue by category, revenue per store by division, spend per customer segment, share of revenue by product rank, top 5 sub-categories, payment methods, and 5 key insights. |
| **Products** | Top 10 products by revenue and by units sold, the top 10 sub-categories, and 5 product insights. |
| **Customers** | Customers in each RFM segment, spend per customer in each segment, a table of all customers, and 5 customer insights. |

Use the **Year**, **Division** and **Category** filters at the top, or the **Segment** filter on the Customers page. All the charts, the numbers and the insight sentences change with them.

## How the data is connected

`sales` is in the middle and holds one row per product sold. The lookup tables are joined to it by their key column. This layout is called a **star schema**.

| From (many side) | To (one side) | Column |
|---|---|---|
| `sales` | `customer` | `coustomer_key` |
| `sales` | `item` | `item_key` |
| `sales` | `store` | `store_key` |
| `sales` | `time` | `time_key` |
| `sales` | `payment` | `payment_key` |
| `rfm` | `customer` | `coustomer_key` (one-to-one) |

## The main measures

A measure is a small formula that Power BI works out again every time you click a filter. These are the basic ones:

```DAX
Total Revenue = SUM(sales[total_price])
Units Sold = SUM(sales[quantity])
Sales Lines = COUNTROWS(sales)
Customers = DISTINCTCOUNT(sales[coustomer_key])
Average Line Value = DIVIDE([Total Revenue], [Sales Lines])
Revenue per Store = DIVIDE([Total Revenue], [Stores])
```

The other measures build on these: year-to-year change, share of revenue, and the insight sentences. They are all in the `sales` table in **Model view**.

## Things to know when reading it

- **The data is most likely made up.** Revenue is almost the same every year, quarter and hour. Changes under 1% are noise, not trends.
- **2021 has only 3 weeks of data**, so the yearly charts stop at 2020. The "last full year" numbers compare 2020 with 2019.
- **Segments are "as of Jan 2021"**, the last date in the data. A customer is At Risk if they have not bought anything for 45-90 days, and Lost after 90 days.
- **"Purchases" (Frequency) counts sales lines.** The data has no order id, but 99.9% of shopping trips have only one product, so sales lines and trips are almost the same.
- **"No change"** on a card means the change from the year before rounds to 0.0%.
- **Dhaka has the most revenue only because it has the most stores.** Revenue per store is about 145K in every division.

## Numbers to check against the notebook

If these match, the dashboard is correct:

| Check | Value |
|---|---|
| Total Revenue | **105,401,436** |
| Sales Lines | **1,000,000** |
| Customers | **9,191** |
| Dhaka division revenue | **40,764,620** |
| Champion / At Risk / Lost Customer | **1,612 / 1,130 / 184** |
| Average days since last purchase | **23** |
| Products Sold | **259** |
