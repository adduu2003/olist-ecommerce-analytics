# Olist E-Commerce Analytics

I used PostgreSQL and pandas to analyze sales, repeat buying, and delivery performance in Olist’s Brazilian marketplace. I built and validated a nine-table schema, identified repeat buyers across orders, and used RFM segmentation and monthly cohorts to explore customer behavior.

## What the analysis shows

At the item level, product price and freight value had a Pearson correlation of **0.41** in the saved analysis. Break the relationship down by category or shipping route before drawing conclusions about what drives freight costs.

![Item price versus freight value](assets/item-price-vs-freight.png)

## Explore the work

| Question | Where to look |
| --- | --- |
| How did monthly delivered sales change, including months with no sales? | [SQL Q1](SQL/03_business_analysis.sql#L1) builds a calendar and uses `LAG()`. Sales are item prices in BRL, excluding freight. |
| How many buyers returned? | [SQL Q6](SQL/03_business_analysis.sql#L245) counts buyers with two or more distinct delivered orders, divided by buyers with at least one. The [Python notebook](Python/02_business_analysis.ipynb) adds RFM and delivered-order cohorts. |
| How do delivery and freight relate to customer outcomes? | [SQL Q13–Q14](SQL/03_business_analysis.sql#L586) and the [Python notebook](Python/02_business_analysis.ipynb) compare actual and estimated calendar dates. Review analysis averages reviews per order. Freight bands use one record per eligible order with item data and positive item value. |
| How was the data checked? | [SQL validation](SQL/02_validation.sql), [Python preparation](Python/01_data_preparation_EDA.ipynb), and the [data-quality report](Data_Quality_Report.md). |

The cohort heatmap shows observed inactive months as zero and future months as blank. The freight chart reports canceled orders divided by eligible orders in each band. The comparison is descriptive and covers orders with usable item and freight data.


## Run locally

Create a fresh PostgreSQL project database. From the repository root, install Python dependencies with `python -m pip install -r requirements.txt`. Put the CSV files next to the notebooks in `Python/`, then launch JupyterLab from that directory and run the notebooks in numbered order.

1. Download the nine CSVs from the [Olist dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).
2. Run [schema setup](SQL/01_setup.sql) in the fresh database. The setup drops existing project tables with `CASCADE`.
3. Import the headered CSVs in this order: customers, sellers, products, geolocation, category translation, orders, order items, order payments, and order reviews. In pgAdmin, use CSV format, a comma delimiter, and Header. Match source headers to table columns explicitly where names differ.
4. Run [validation](SQL/02_validation.sql), then [business analysis](SQL/03_business_analysis.sql).

**Adeeb Muzaffar** · [GitHub](https://github.com/adduu2003) · [LeetCode](https://leetcode.com/u/adduu_2003/)

See the dataset source for licensing and attribution terms.
