# Project Methodology

Kartify was developed using Power BI to transform synthetic e-commerce data into an interactive business analysis dashboard.

## 1. Data Preparation

- Imported the source dataset into Power BI.
- Used Power Query to clean and transform the data.
- Prepared separate customer, product, order, order-item and session tables.
- Created supporting date and month-offset tables.
- Applied appropriate data types and prepared the tables for analysis.

## 2. Data Modelling

- Organised the data into fact and dimension tables.
- Established one-to-many relationships between related tables.
- Used a shared date dimension for time-based analysis.
- Maintained inactive relationships for alternative analytical requirements.

## 3. DAX & Business Analysis

Created DAX measures and calculated columns to analyse:

- Revenue, orders and average order value.
- Product and category performance.
- Customer segmentation using RFM analysis.
- Conversion and cart abandonment.
- Repeat purchases and customer retention.

## 4. Dashboard Development

Developed five interactive report pages:

| Page | Analytical Focus |
|---|---|
| Executive Overview | Overall business performance |
| Funnel & Abandonment | Customer journey and conversion |
| Product Performance | Product and category contribution |
| Customer Analytics | Customer value and segmentation |
| Retention & Recommendations | Repeat purchases and business actions |

## 5. Reporting & Visualisation

Used appropriate charts, KPI cards, tables and slicers to present business metrics, identify performance patterns and support data-driven decisions.