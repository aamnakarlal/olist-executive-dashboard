# Olist Executive Dashboard

This project transforms Olist's raw relational e-commerce data into a single flat analytical table via SQL, then visualizes it in Tableau as a polished, single-page dashboard, and finally draws some usable insights from the dashboard.

## Tools Used
SQL (data querying and aggregation)
Tableau (visualisation)

## Dataset
E-commerce dataset containing revenue, delivery, customer ratings data across several geographical regions and product categories. (https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## Data Preparation

Raw Olist tables (`orders`, `order_items`, `customers`, `order_payments`, `reviews`, `products`, `translation`) are joined and aggregated into a single `master_table`, at order-level grain, including:
- Order revenue, freight cost, and item count
- Customer city/state
- Product category, grouped into 13 higher-level category groups
- Delivery performance: actual vs. estimated delivery date, and a derived
  `delivery_status` (Early / On Time / Late)
- Dominant payment method per order
- Average review score per order

A separate `seller_summary` table aggregates order-item-level data to seller-level revenue, order count, and average review score.

See `/sql` for the full table build scripts.

## Dashboard
<img width="992" height="791" alt="Tableau Dashboard E-commerce" src="https://github.com/user-attachments/assets/13bf5def-18d0-469a-8c62-3b60556b4d61" />
Interactivity: detailed tooltips, global date range filter
  
*The final quarter of data (Q3 2018) is incomplete and excluded from quarter-over-quarter comparisons to avoid misleading trend readings.

## Key Findings
(to be added in consulting format)
