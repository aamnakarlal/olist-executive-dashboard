# Olist E-commerce Executive Dashboard

A single-page Tableau dashboard built from Olist's relational e-commerce data. It summarises revenue, orders, ratings, and delivery performance for online sales from September 2016 to August 2018, and shows how late deliveries affect customer ratings.

![Overview dashboard](images/overview_dashboard.png)

## Business Problem

An executive needs one page that answers:

1. Is revenue growing, and where does it come from: which states, product categories, and sellers?
2. How do customers pay?
3. Are deliveries on time, are customers satisfied, and does delivery performance affect satisfaction?

## Dataset

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle). Orders, order items, customers, payments, reviews, products, and sellers across Brazilian states and product categories.

## Tools Used

- **SQL:** joins, aggregation, and derived fields
- **Tableau:** dashboard design, KPI cards, date filtering, and tooltips

## Data Preparation

The raw Olist tables (orders, order_items, customers, order_payments, reviews, products, translation) were joined and aggregated into a single `master_table` at order-level grain, including:

- Order revenue, freight cost, and item count
- Customer city and state
- Product category, grouped into 13 higher-level category groups
- Delivery performance: actual against estimated delivery date, and a derived `delivery_status` (Early / On Time / Late / Not Delivered)
- The dominant payment method per order
- The average review score 

A separate `seller_summary` table aggregates order-item data to seller level: revenue, order count, average review score.

See `/sql` for the full table build scripts.

## Dashboard

**KPI row:** sales with change against the previous quarter, orders with new customers this quarter, average rating with the share of 4-star-or-higher reviews, and the delivery split.

**Charts:** revenue by state (map), revenue by category group, revenue by top 10 sellers, late deliveries by category group (with a 10% target line), average rating by delivery time, and orders by payment method.

**Interactivity:** a global date-range filter and detailed tooltips on every chart.

**Design decisions:**

- One blue palette, with the darkest shade marking the highest value.
- Direct labels on bars instead of axes.
- Q3 2018 is incomplete in the source data, so it is excluded from quarter-over-quarter comparisons to avoid misleading trend readings.

## Key Findings

**1. Late deliveries are the clearest driver of low ratings, and they are not tied to any product category.**
- Late orders average 2.3 stars against 4.3 for early orders and 4.1 for on-time orders. Only 6.8% of orders (6,534) are late.
- If late orders were rated like early ones, the average rating would rise by about 0.1, from 4.2 to about 4.3.
- The late share is similar across category groups (5.0% to 7.3%), which points to a systemic cause such as carrier or region and not product mix.
- *So what:* fixing late deliveries is the most direct route to higher ratings. The next step is to break the late rate down by state and seller to find where it concentrates.

**2. Revenue is concentrated in São Paulo state.**
- São Paulo contributes R$5M, or 38% of revenue, the largest share of any state by a wide margin.
- *So what:* most revenue is exposed to one region, so a logistics disruption in São Paulo would affect the whole business.

**3. Two category groups drive about 39% of revenue.**
- Home & Furniture (R$2.87M) and Electronics & Technology (R$2.26M) lead. Books & Stationery (R$0.32M) and Business & Services (R$0.28M) sit at the bottom of the ten largest groups.
- *So what:* prioritise inventory and promotion for the top two groups, and review the smallest groups for growth or pruning.

**4. The seller base is well diversified.**
- The top 10 sellers account for about R$1.80M, or about 14% of revenue, and the largest seller about 1.7%.
- *So what:* there is no single-seller dependency, so losing one seller would have only a small effect on revenue.

**5. Payments are concentrated in two methods.**
- Credit card is 75.3% of orders, and boleto is 20.3%, together about 96%. Vouchers (2.9%) and debit cards (1.5%) are marginal.
- *So what:* checkout must keep supporting boleto, and any new payment option would reach only a small share of orders.

**6. Sales are growing.**
- Sales are up 3.8% on the previous quarter, and the trend lines on the sales and orders KPI cards rise across the period.
- *So what:* growth is healthy. Q3 2018 is excluded as incomplete, so the final months should not be read as a trend.

## Data Quality & Limitations

- **Incomplete final quarter:** Q3 2018 is partial and excluded from quarter-over-quarter comparisons.
- **Delivery estimates:** because 90.4% of orders arrive early, "on time" and "late" reflect how conservative the estimates are as well as real delivery speed.
- **Rating by delivery time:** the association between lateness and low ratings is strong, but this analysis does not prove cause. Eight orders with status "Not Delivered" are too few to interpret.
- **Payment method:** the master table keeps only the dominant payment method per order, so split payments are not visible.
- **Category groups:** the 13 groups are my own grouping of the original product categories.
- **Period:** about two years of data, so seasonality cannot be confirmed.

## How This Was Built

I designed the table structure and validated the results myself. The SQL was drafted with AI assistance, then reviewed and tested by me, and AI also gave guidance on chart design. Results were checked against the source tables: row counts, totals and the delivery-status logic.

## Repository Structure

```
olist-executive-dashboard/
├── sql/          table build scripts (master_table, seller_summary)
├── images/       dashboard screenshots
├── tableau/      workbook (.twbx)
└── README.md
```
