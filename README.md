# E-commerce Sales Analysis (Python + Power BI)

In this project I analyse sales data from an online shop in Bangladesh: 1 million sales lines from 2014 to 2021. I cleaned and analysed the data in Python (pandas, matplotlib, seaborn), then built a 3-page Power BI dashboard from the cleaned data.

**In short:**
- Revenue is 105.4M and flat at about 15M a year. Every store earns about the same (about 145K), and an ANOVA test says the small gaps between divisions are just luck (p = 0.31). So the shop grows only by opening stores.
- 1,130 customers have gone quiet for 45-90 days. They spent 11.4K each, about the same as the average customer, so they are worth a reminder.
- The data itself looks generated, not real. All 9,191 customers bought in every year from 2014 to 2020, and nobody new joined after 2014. I say this up front so nobody reads the time charts as real shopping habits.

![Power BI dashboard](images/powerbi_dashboard.png)

## What I wanted to find out
1. Which products, categories and customers bring in the most money?
2. Where in the country and at what time do people buy?
3. How do customers pay?
4. Which customers are loyal, and which ones are we losing?

## The data
The data is the ["ECommerce Data Analysis" dataset on Kaggle](https://www.kaggle.com/datasets/mmohaiminulislam/ecommerce-data-analysis) by Mohaiminul Islam. The data comes as 6 CSV files. The main one is a sales table with one row per product sold. The other 5 are lookup tables for customers, items, stores, dates and payment types.

Before joining the tables I checked that they fit together. There were no duplicate keys, every sale matched a customer, item, store, date and payment type, and quantity × price always equalled the total.

## What I found
- The shop made **105.4M in revenue**.
- **Energy/protein drinks (10.7M) and healthy food (10.4M)** are the two biggest sub-categories. In the dashboard I group the 29 sub-categories into 6 broad categories, and there Beverages lead (36.6M).
- **Dhaka brings in 38.7%** of all revenue, but only because it has the most stores. Every division earns about the same per store (about 145K). I checked this with an ANOVA test, and the p-value was 0.31, which means the small differences are just luck.
- **Most people pay by card (89.7%).** Mobile payments make up 7.7% and cash only 2.6%.
- I split customers into groups based on how recently, how often and how much they buy (RFM). Out of 9,191 customers, **1,612 are top customers**, **1,130 have not bought for 45-90 days** and only **184 have stopped** (over 90 days).
- **Nobody new joined after August 2014, and nobody ever left.** All 9,191 customers first bought in Jan-Aug 2014, and every one of them bought again in every year up to 2020. A real shop always gains and loses people, so I think this is how the dataset was made, not how the shop is doing. (The 184 "stopped" customers above have only been quiet for the last 90 days.)
- **People buy one product per trip.** 99.9% of shopping trips have a single product, so I could not do a "bought together" analysis.

![Top sub-categories](images/top_10_categories_by_revenue.png)
![Revenue by division](images/revenue_by_division.png)
![Customer segments](images/customer_segments.png)
![New customers by month](images/new_customers_by_month.png)

## What I would recommend
1. Send a reminder or small discount to the 1,130 customers who have gone quiet, before they stop for good. They spent 11.4K each, the same as a normal customer, so losing them would hurt.
2. Reward the best customers with loyalty points or early access so they don't drift away too.
3. Keep energy drinks and healthy food well stocked and put them in promotions.
4. Grow by opening stores. Every store earns about the same, so places with few stores (Sylhet has 38) are where new stores would add the most.
5. Make mobile payment easier for people who don't have a card.
6. Check the customer data with whoever owns it. If the real shop also shows no new customers after 2014, it most likely means new sign-ups aren't being saved, and that should be fixed before anyone plans a campaign around it.

## Power BI dashboard
I also built a 3-page dashboard in Power BI from the cleaned data. Every number and insight changes when you pick a year, division or category. How it is built and how to open it is in [powerbi/README.md](powerbi/README.md).

**Dashboard** (picture at the top): the main numbers, revenue by year, category and division, customer segments and payment methods.

**Products:** the top 10 products by revenue and by units, and the top 10 sub-categories.
![Power BI products page](images/powerbi_products.png)

**Customers:** the RFM segments, plus a table of every customer that you can filter by segment.
![Power BI customers page](images/powerbi_customers.png)

## Things I learned
- **Group by ID, not by name.** My first "top customer" was "pooja" with 2.1M in sales. That turned out to be lots of different people who share the name. The real top customer spent 17.1K.
- **Clean the text, not only the numbers.** One product's sub-category was written as `"Beverage - Energy/Protein "` with a space at the end. Pandas saw it as a different sub-category, so at first my notebook said healthy food was the top one. Power BI ignores the space, so the dashboard said energy drinks. I found it because the two disagreed. Now I remove extra spaces with `.str.strip()` before grouping.
- **Watch out for incomplete years.** 2021 only has 3 weeks of data, so on a chart it looked like sales had crashed. I left it out of the time charts.
- **Question the data itself.** Revenue is almost the same every year, every quarter and every hour of the day. Every customer also buys in every year and only one product at a time, and no new customer has joined since 2014. Real shops don't look like that, so this dataset is most likely randomly generated. I treated the time results as "no clear pattern" rather than real customer behaviour.

## How to run it
```
pip install -r requirements.txt
```
The raw CSV files are in `data/raw/`. Open `notebooks/main.ipynb` and run all cells. Charts are saved to `images/`, and the cleaned tables for Power BI are saved to `data/processed/`.
