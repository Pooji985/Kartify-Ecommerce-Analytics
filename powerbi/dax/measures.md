# DAX Measures

This document contains the DAX measures used in the Kartify dashboard, grouped by their respective model tables.

## 1. Dim_Product

| Measure | Purpose |
|---|---|
| Stars Count | Counts products classified as Stars. |
| Products Listed | Counts distinct products. |

**Stars Count**
```dax
CALCULATE(
    DISTINCTCOUNT(Dim_Product[product_id]),
    Dim_Product[Quadrant] = "Stars"
)
```

**Products Listed**
```dax
DISTINCTCOUNT(Dim_Product[product_id])
```

## 2. Dim_Customer

| Measure | Purpose |
|---|---|
| Repeat Purchase Rate | Percentage of customers who purchased again within 90 days. |
| Avg Customer Value | Average customer revenue. |
| At-Risk Customers | Counts customers in the At Risk RFM segment. |
| Customer Count | Counts customer records. |

**Repeat Purchase Rate**
```dax
DIVIDE(
    CALCULATE(
        COUNTROWS(Dim_Customer),
        Dim_Customer[repeated_within_90_days] = 1
    ),
    COUNTROWS(Dim_Customer)
)
```

**Avg Customer Value**
```dax
AVERAGEX(
    Dim_Customer,
    Dim_Customer[Monetary (Revenue)]
)
```

**At-Risk Customers**
```dax
CALCULATE(
    COUNTROWS(Dim_Customer),
    Dim_Customer[RFM Segment] = "At Risk"
)
```

**Customer Count**
```dax
COUNTROWS(Dim_Customer)
```

## 3. Fact_Orders

| Measure | Purpose |
|---|---|
| Revenue | Revenue from completed orders. |
| Orders | Distinct completed orders. |
| Customers | Distinct customers with completed orders. |
| AOV | Average order value. |
| Overall Conversion Rate | Completed orders relative to sessions. |
| Revenue MoM Growth % | Month-over-month revenue growth. |
| Session Count | Distinct session count. |

**Revenue**
```dax
CALCULATE(
    SUM(Fact_Orders[net_revenue]),
    Fact_Orders[order_status] = "Completed"
)
```

**Orders**
```dax
CALCULATE(
    DISTINCTCOUNT(Fact_Orders[order_id]),
    Fact_Orders[order_status] = "Completed"
)
```

**Customers**
```dax
CALCULATE(
    DISTINCTCOUNT(Fact_Orders[customer_id]),
    Fact_Orders[order_status] = "Completed"
)
```

**AOV**
```dax
DIVIDE([Revenue], [Orders])
```

**Overall Conversion Rate**
```dax
DIVIDE([Orders], [Total Sessions])
```

**Revenue MoM Growth %**
```dax
VAR CurrRevenue = [Revenue]
VAR PrevRevenue =
    CALCULATE(
        [Revenue],
        DATEADD(Dim_Date[Date], -1, MONTH)
    )
RETURN
    DIVIDE(CurrRevenue - PrevRevenue, PrevRevenue)
```

**Session Count**
```dax
DISTINCTCOUNT(Fact_Session_Events[session_id])
```

## 4. Fact_Order_Items

| Measure | Purpose |
|---|---|
| Line Revenue | Calculates revenue at order-item level after discounts. |
| Revenue Contribution % | Calculates category revenue contribution. |
| Avg Discount % | Calculates the overall discount percentage. |
| Units Returned | Counts units from returned orders. |
| Units Sold | Counts units excluding cancelled orders. |
| Return Rate | Ratio of returned units to units sold. |

**Line Revenue**
```dax
SUMX(
    Fact_Order_Items,
    Fact_Order_Items[quantity] * Fact_Order_Items[unit_price]
        - Fact_Order_Items[line_discount_amount]
)
```

**Revenue Contribution %**
```dax
DIVIDE(
    [Line Revenue],
    CALCULATE(
        [Line Revenue],
        ALL(Dim_Product[category])
    )
)
```

**Avg Discount %**
```dax
DIVIDE(
    SUM(Fact_Order_Items[line_discount_amount]),
    SUMX(
        Fact_Order_Items,
        Fact_Order_Items[quantity] * Fact_Order_Items[unit_price]
    )
)
```

**Units Returned**
```dax
SUMX(
    FILTER(
        Fact_Order_Items,
        RELATED(Fact_Orders[order_status]) = "Returned"
    ),
    Fact_Order_Items[quantity]
)
```

**Units Sold**
```dax
SUMX(
    FILTER(
        Fact_Order_Items,
        RELATED(Fact_Orders[order_status]) <> "Cancelled"
    ),
    Fact_Order_Items[quantity]
)
```

**Return Rate**
```dax
DIVIDE([Units Returned], [Units Sold])
```

## 5. Fact_Session_Events

| Measure | Purpose |
|---|---|
| Total Sessions | Counts distinct sessions. |
| View to Cart Rate | Measures progression from product viewing to cart. |
| Cart to Checkout Rate | Measures progression from cart to checkout. |
| Checkout to Purchase Rate | Measures progression from checkout to purchase. |
| Cart Abandonment Rate | Measures carts that did not reach purchase. |
| Product Views | Counts distinct sessions. |
| Product Purchases | Counts sessions reaching the purchase stage. |
| Product Conversion Rate | Ratio of product purchases to product views. |
| New vs Returning Conversion Rate | Calculates completed-order conversion by customer type. |

**Total Sessions**
```dax
DISTINCTCOUNT(Fact_Session_Events[session_id])
```

**View to Cart Rate**
```dax
DIVIDE(
    CALCULATE(
        DISTINCTCOUNT(Fact_Session_Events[session_id]),
        Fact_Session_Events[funnel_stage_order] >= 3
    ),
    CALCULATE(
        DISTINCTCOUNT(Fact_Session_Events[session_id]),
        Fact_Session_Events[funnel_stage_order] >= 2
    )
)
```

**Cart to Checkout Rate**
```dax
DIVIDE(
    CALCULATE(
        DISTINCTCOUNT(Fact_Session_Events[session_id]),
        Fact_Session_Events[funnel_stage_order] >= 4
    ),
    CALCULATE(
        DISTINCTCOUNT(Fact_Session_Events[session_id]),
        Fact_Session_Events[funnel_stage_order] >= 3
    )
)
```

**Checkout to Purchase Rate**
```dax
DIVIDE(
    CALCULATE(
        DISTINCTCOUNT(Fact_Session_Events[session_id]),
        Fact_Session_Events[funnel_stage_order] = 5
    ),
    CALCULATE(
        DISTINCTCOUNT(Fact_Session_Events[session_id]),
        Fact_Session_Events[funnel_stage_order] >= 4
    )
)
```

**Cart Abandonment Rate**
```dax
VAR CartsCreated =
    CALCULATE(
        DISTINCTCOUNT(Fact_Session_Events[session_id]),
        Fact_Session_Events[funnel_stage_order] >= 3
    )
VAR OrdersCompleted =
    CALCULATE(
        DISTINCTCOUNT(Fact_Session_Events[session_id]),
        Fact_Session_Events[funnel_stage_order] = 5
    )
RETURN
    DIVIDE(
        CartsCreated - OrdersCompleted,
        CartsCreated
    )
```

**Product Views**
```dax
DISTINCTCOUNT(Fact_Session_Events[session_id])
```

**Product Purchases**
```dax
CALCULATE(
    DISTINCTCOUNT(Fact_Session_Events[session_id]),
    Fact_Session_Events[funnel_stage_order] = 5
)
```

**Product Conversion Rate**
```dax
DIVIDE([Product Purchases], [Product Views])
```

**New vs Returning Conversion Rate**
```dax
VAR OrdersFromType =
    CALCULATE(
        DISTINCTCOUNT(Fact_Orders[order_id]),
        USERELATIONSHIP(
            Fact_Session_Events[order_id],
            Fact_Orders[order_id]
        ),
        Fact_Orders[order_status] = "Completed"
    )
RETURN
    DIVIDE(OrdersFromType, [Total Sessions])
```

## 6. Month Offset

| Measure | Purpose |
|---|---|
| Cohort Repeat-Purchase Rate | Calculates repeat-purchase rate for the selected cohort month and offset. |
| Cohort Repeat-Purchase Rate M1 | Calculates average repeat-purchase rate one month after cohort month. |
| Cohort Repeat-Purchase Rate M3 | Calculates average repeat-purchase rate three months after cohort month. |
| avg_days_to_second_purchase | Calculates average days between first and second purchases. |

**Cohort Repeat-Purchase Rate**
```dax
VAR SelectedOffset =
    SELECTEDVALUE('Month Offset'[Offset Number])
VAR CohortMonthStart =
    SELECTEDVALUE(Dim_Customer[cohort_month])
VAR DatasetMaxDate =
    CALCULATE(
        MAX(Fact_Orders[order_date]),
        ALL(Fact_Orders)
    )
VAR TargetMonthStart =
    EDATE(CohortMonthStart, SelectedOffset)
VAR TargetMonthEnd =
    EOMONTH(TargetMonthStart, 0)
VAR CohortSize =
    COUNTROWS(Dim_Customer)
VAR RepeatCustomers =
    CALCULATE(
        DISTINCTCOUNT(Fact_Orders[customer_id]),
        Fact_Orders[order_status] = "Completed",
        Fact_Orders[order_date] >= TargetMonthStart,
        Fact_Orders[order_date] <= TargetMonthEnd
    )
RETURN
    IF(
        ISBLANK(SelectedOffset)
            || ISBLANK(CohortMonthStart)
            || TargetMonthStart > DatasetMaxDate,
        BLANK(),
        DIVIDE(RepeatCustomers, CohortSize)
    )
```

**Cohort Repeat-Purchase Rate M1**
```dax
VAR DatasetMaxDate =
    CALCULATE(
        MAX(Fact_Orders[order_date]),
        ALL(Fact_Orders)
    )
RETURN
    AVERAGEX(
        VALUES(Dim_Customer[cohort_month]),
        VAR ThisCohortMonth = Dim_Customer[cohort_month]
        VAR TargetMonthStart = EDATE(ThisCohortMonth, 1)
        VAR TargetMonthEnd = EOMONTH(TargetMonthStart, 0)
        VAR CohortSize =
            CALCULATE(
                COUNTROWS(Dim_Customer),
                Dim_Customer[cohort_month] = ThisCohortMonth
            )
        VAR RepeatCustomers =
            CALCULATE(
                DISTINCTCOUNT(Fact_Orders[customer_id]),
                Fact_Orders[order_status] = "Completed",
                Fact_Orders[order_date] >= TargetMonthStart,
                Fact_Orders[order_date] <= TargetMonthEnd
            )
        RETURN
            IF(
                TargetMonthStart > DatasetMaxDate,
                BLANK(),
                DIVIDE(RepeatCustomers, CohortSize)
            )
    )
```

**Cohort Repeat-Purchase Rate M3**
```dax
VAR DatasetMaxDate =
    CALCULATE(
        MAX(Fact_Orders[order_date]),
        ALL(Fact_Orders)
    )
RETURN
    AVERAGEX(
        VALUES(Dim_Customer[cohort_month]),
        VAR ThisCohortMonth = Dim_Customer[cohort_month]
        VAR TargetMonthStart = EDATE(ThisCohortMonth, 3)
        VAR TargetMonthEnd = EOMONTH(TargetMonthStart, 0)
        VAR CohortSize =
            CALCULATE(
                COUNTROWS(Dim_Customer),
                Dim_Customer[cohort_month] = ThisCohortMonth
            )
        VAR RepeatCustomers =
            CALCULATE(
                DISTINCTCOUNT(Fact_Orders[customer_id]),
                Fact_Orders[order_status] = "Completed",
                Fact_Orders[order_date] >= TargetMonthStart,
                Fact_Orders[order_date] <= TargetMonthEnd
            )
        RETURN
            IF(
                TargetMonthStart > DatasetMaxDate,
                BLANK(),
                DIVIDE(RepeatCustomers, CohortSize)
            )
    )
```

**avg_days_to_second_purchase**
```dax
AVERAGEX(
    FILTER(
        Dim_Customer,
        NOT ISBLANK(Dim_Customer[days_to_second_purchase])
    ),
    Dim_Customer[days_to_second_purchase]
)
```