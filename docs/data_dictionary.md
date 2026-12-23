# Data Dictionary

## 1. Dataset Overview

Kartify uses a synthetic e-commerce dataset to analyse sales performance, customer behaviour, product performance, conversion funnels and customer retention.

The Power BI model consists of seven tables, organised into dimension, fact and supporting tables.

| Table | Type | Purpose |
|---|---|---|
| Dim_Customer | Dimension | Customer attributes and calculated RFM metrics |
| Dim_Product | Dimension | Product, category and brand information |
| Dim_Date | Dimension | Calendar attributes for time-based analysis |
| Fact_Orders | Fact | Order-level transactions and revenue |
| Fact_Order_Items | Fact | Product-level order details |
| Fact_Session_Events | Fact | Customer sessions and funnel behaviour |
| Month Offset | Helper | Relative month selection |

## 2. Dimension Tables

### Dim_Customer

**Grain:** One row per customer.

Contains customer information and calculated attributes used for segmentation, purchase behaviour and retention analysis.

**Source columns:**
- `customer_id`
- `signup_date`
- `first_purchase_date`
- `acquisition_source`
- `city`
- `state`
- `is_guest`

**Calculated columns:**
- `last_order_date`
- `Recency (Days)`
- `Frequency (Orders)`
- `Monetary (Revenue)`
- `RFM Segment`
- `repeated_within_90_days`
- `is_at_risk`
- `ever_used_discount`
- `used_mobile`
- `Monetary (Revenue) (bins)`
- `cohort_month`
- `second_order_date`
- `days_to_second_purchase`

**Analytical role:** Customer segmentation, customer value analysis, repeat purchase behaviour and churn-risk identification.

### Dim_Product

**Grain:** One row per product.

Contains product-level descriptive information.

**Columns:**
- `product_id`
- `product_name`
- `category`
- `sub_category`
- `brand`
- `price`
- `inventory_status`
- `Quadrant` (calculated)

**Analytical role:** Product performance, category contribution, brand comparison and conversion-based product classification.

### Dim_Date

**Grain:** One row per calendar date.

Provides date attributes for consistent time-based reporting.

**Columns:**
- `Date`
- `Year`
- `Month Number`
- `Month`
- `Month Name`
- `Quarter`
- `Quarter Number`
- `Year Month`
- `Week Number`
- `Day`
- `Day Name`
- `Day Number`

**Analytical role:** Monthly revenue trends, date filtering and time-based comparisons.

## 3. Fact Tables

### Fact_Orders

**Grain:** One row per order.

Stores order transactions, payment details and revenue information.

**Columns:**
- `order_id`
- `customer_id`
- `order_date`
- `order_platform`
- `payment_method`
- `discount_applied`
- `discount_pct`
- `gross_amount`
- `discount_amount`
- `net_revenue`
- `shipping_cost`
- `order_status`

**Analytical role:** Revenue, order volume, average order value and sales performance analysis.

### Fact_Order_Items

**Grain:** One row per order item.

Stores individual product details associated with each order.

**Columns:**
- `order_item_id`
- `order_id`
- `product_id`
- `quantity`
- `unit_price`
- `line_discount_amount`

**Analytical role:** Product-level revenue, quantity sold and product performance analysis.

### Fact_Session_Events

**Grain:** One row per recorded session/event record.

Captures customer browsing activity, device information and purchase funnel behaviour.

**Columns:**
- `session_id`
- `session_date`
- `customer_id`
- `visitor_type`
- `device`
- `browser`
- `traffic_source`
- `pages_viewed`
- `session_duration_sec`
- `funnel_stage_reached`
- `product_id`
- `cart_value`
- `discount_code_applied`
- `shipping_cost_shown`
- `payment_method_selected`
- `order_id`
- `funnel_stage_order`
- `cart_value_band`
- `customer_type` (calculated)

**Analytical role:** Customer conversion, cart abandonment, device performance and browsing behaviour analysis.

## 4. Supporting Table

### Month Offset

A helper table used for relative month selection in time-based analysis.

| Column | Purpose |
|---|---|
| `Offset Number` | Numeric month offset |
| `Offset Label` | Display label for month selection |

This table is intentionally disconnected from the main relationship model.

## 5. Data Model Relationships

The model uses predominantly one-to-many relationships, with dimension tables filtering related fact tables.

| One-side table | Many-side table | Relationship | Status |
|---|---|---|---|
| Dim_Customer | Fact_Orders | customer_id | Active |
| Dim_Customer | Fact_Session_Events | customer_id | Active |
| Dim_Product | Fact_Order_Items | product_id | Active |
| Dim_Product | Fact_Session_Events | product_id | Active |
| Fact_Orders | Fact_Order_Items | order_id | Active |
| Dim_Date | Fact_Orders | Date / order_date | Active |
| Dim_Date | Fact_Session_Events | Date / session_date | Active |
| Fact_Orders | Fact_Session_Events | order_id | Inactive |
| Dim_Date | Dim_Customer | Date / first_purchase_date | Inactive |

**Relationship notes:**
- Active relationships support the primary filtering paths.
- Inactive relationships provide alternative date and order-level filtering paths.
- `USERELATIONSHIP()` can activate an inactive relationship within a DAX calculation when required.
- Month Offset remains disconnected and serves as a supporting selection table.

## 6. Modelling Approach

The model combines customer, product and date dimensions with order, order-item and session fact tables.

Calculated columns support customer segmentation, purchase behaviour and product classification, while DAX measures are used for aggregations and KPI calculations.

The structure supports five reporting areas:

1. Executive Overview
2. Funnel & Abandonment
3. Product Performance
4. Customer Analytics
5. Retention & Recommendations
