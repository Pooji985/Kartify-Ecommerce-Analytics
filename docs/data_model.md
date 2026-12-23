# Data Model

## 1. Overview

Kartify uses a relational data model designed to support e-commerce sales, customer behaviour, product performance, funnel and retention analysis.

The model consists of three dimension tables, three fact tables and one supporting table.

## 2. Schema Design

The model follows a **multi-fact dimensional modelling approach with a star-schema-oriented structure**.

- **Dimension tables:** Provide descriptive attributes for analysing business activities.
- **Fact tables:** Store transactional and behavioural records.
- **Shared dimensions:** Connect customer, product and date information across business processes.
- **Supporting table:** A disconnected table used for cohort and retention calculations.

The model uses one-to-many relationships with single-direction filtering.

## 3. Table Structure

| Table | Classification | Purpose |
|---|---|---|
| Dim_Customer | Dimension | Customer profiles, acquisition details and RFM attributes |
| Dim_Product | Dimension | Product, brand, category and inventory information |
| Dim_Date | Dimension | Calendar attributes for time-based analysis |
| Fact_Orders | Fact | Order transactions, revenue, discounts and payment details |
| Fact_Order_Items | Fact | Product-level quantities, prices and discounts |
| Fact_Session_Events | Fact | Customer browsing, cart and checkout interactions |
| Month Offset | Supporting | Disconnected table for cohort and retention calculations |

## 4. Relationships

The model contains nine relationships.

| From Table (Column) | To Table (Column) | Cardinality | Status |
|---|---|---|---|
| Fact_Order_Items[order_id] | Fact_Orders[order_id] | Many-to-One | Active |
| Fact_Order_Items[product_id] | Dim_Product[product_id] | Many-to-One | Active |
| Fact_Orders[customer_id] | Dim_Customer[customer_id] | Many-to-One | Active |
| Fact_Orders[order_date] | Dim_Date[Date] | Many-to-One | Active |
| Fact_Session_Events[customer_id] | Dim_Customer[customer_id] | Many-to-One | Active |
| Fact_Session_Events[order_id] | Fact_Orders[order_id] | Many-to-One | Inactive |
| Fact_Session_Events[product_id] | Dim_Product[product_id] | Many-to-One | Active |
| Fact_Session_Events[session_date] | Dim_Date[Date] | Many-to-One | Active |
| Dim_Customer[first_purchase_date] | Dim_Date[Date] | Many-to-One | Inactive |

**Relationship configuration:**
- Cardinality: One-to-Many (1:*) from the dimension/lookup side to the many side.
- Cross-filter direction: Single.
- Active relationships: 7.
- Inactive relationships: 2.

## 5. Modelling Considerations

- Shared dimensions enable analysis across multiple business processes.
- Separate fact tables preserve the distinction between orders, order items and customer sessions.
- Inactive relationships provide alternative paths for specific analytical calculations.
- The disconnected Month Offset table supports cohort-based calculations without directly filtering the transactional tables.

## 6. Analytical Coverage

The data model supports the following five dashboard sections:

1. **Executive Overview** – Revenue, orders, customers and sales performance.
2. **Funnel & Abandonment** – Customer journey, conversion and cart abandonment.
3. **Product Performance** – Product revenue, conversion, discounts and returns.
4. **Customer Analytics** – RFM segmentation, customer value and risk identification.
5. **Retention & Recommendations** – Repeat purchases, cohort retention and customer retention opportunities.