# Olist Marketplace Analytics

**How often did buyers return, how reliably were orders delivered, and what can freight data tell us about cancellations?**

I built and validated a **nine-table PostgreSQL database** from Olist’s Brazilian marketplace data. I used SQL to measure sales, repeat purchases, and delivery performance, then used pandas to explore RFM segments, customer cohorts, reviews, and freight.

[Business SQL](SQL/03_business_analysis.sql) · [Python analysis](Python/02_business_analysis.ipynb) · [Data-quality report](Data_Quality_Report.md) · [Run locally](#run-locally)

## What I found

**Item price and freight value had a Pearson correlation of 0.41** in the saved item-level analysis. A follow-up would break this down by product category and shipping route to see where the relationship is strongest.

![Scatter plot showing product price versus freight value across Olist item records](assets/item-price-vs-freight.png)

*Each point is an item record. This comparison is separate from the order-level cancellation analysis.*

## What I built

| Component | Work and evidence |
| --- | --- |
| PostgreSQL database | Set up nine tables for orders, customers, items, products, sellers, payments, reviews, geolocation, and category translations. Added keys, constraints, and indexes. [Schema](SQL/01_setup.sql) |
| Validation and EDA | Checked types, missing values, duplicates, references, and business rules. Documented why raw review IDs are kept as supplied. [SQL checks](SQL/02_validation.sql) · [EDA notebook](Python/01_data_preparation_EDA.ipynb) |
| SQL business analysis | Wrote 15 queries across sales, customers and geography, products, payment behavior, and operations. Used a calendar and `LAG()` for monthly sales changes. [Business queries](SQL/03_business_analysis.sql) |
| Python business analysis | Built four modules covering RFM, customer cohorts and order value, delivery and reviews, and price and freight. [Analysis notebook](Python/02_business_analysis.ipynb) |

## How I defined the metrics

| Question | Analytical decision |
| --- | --- |
| **Did buyers return?** | Link orders through `customer_id`, then group by `customer_unique_id` to recognize the same buyer across orders. A repeat buyer has at least two distinct delivered orders. [SQL Q6](SQL/03_business_analysis.sql#L245) |
| **When did buyers return?** | Start cohorts at a buyer’s first delivered order month. Show zero for observed months with no repeat activity and leave future months blank. [Python cohort analysis](Python/02_business_analysis.ipynb) |
| **Were deliveries late?** | Compare the actual and estimated calendar dates for delivered orders with the required timestamps. Average reviews at the order level before comparing scores. [SQL Q13–Q14](SQL/03_business_analysis.sql#L586) |
| **How did cancellations vary by freight burden?** | Aggregate freight and item price to one row per order, then show canceled orders and eligible orders in each freight-to-item-value band. The analysis covers orders with usable item data and positive item value. [Python freight analysis](Python/02_business_analysis.ipynb) |

Monthly delivered sales sum item prices in BRL and exclude freight. The revised cohort, delivery, and freight cancellation calculations still need a full run on the original data.

## Run locally

Create a fresh PostgreSQL project database. From the repository root, install Python dependencies with `python -m pip install -r requirements.txt`. Put the CSV files next to the notebooks in `Python/`, then launch JupyterLab from that directory and run the notebooks in numbered order.

1. Download the nine CSVs from the [Olist dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).
2. Run [schema setup](SQL/01_setup.sql) in the fresh database. The setup drops existing project tables with `CASCADE`.
3. Import the headered CSVs in this order: customers, sellers, products, geolocation, category translation, orders, order items, order payments, and order reviews. In pgAdmin, use CSV format, a comma delimiter, and Header. Match source headers to table columns explicitly where names differ.
4. Run [validation](SQL/02_validation.sql), then [business analysis](SQL/03_business_analysis.sql).

**Adeeb Muzaffar** · [GitHub](https://github.com/adduu2003) · [LeetCode](https://leetcode.com/u/adduu_2003/)
