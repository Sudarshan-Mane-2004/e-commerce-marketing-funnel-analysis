# 🛒 E-Commerce Marketing Funnel & Conversion Analysis

### End-to-End Data Analytics Project | MySQL | Advanced Excel | Power BI | DAX

---

# 1. Project Overview

This project focuses on analyzing e-commerce customer behaviour, marketing performance and conversion funnel activities.

The objective is to identify customer drop-off points, understand purchasing behaviour, evaluate marketing channel effectiveness and investigate how shipping fees relate to checkout completion.

The project follows an end-to-end data analytics workflow using MySQL, Advanced Excel and Power BI.

### Business Domain
E-Commerce / Retail Analytics

### Tools & Technologies

| Technology | Purpose |
|---|---|
| MySQL | Database management and SQL analysis |
| Advanced Excel | Data cleaning, formulas and Pivot Tables |
| Power BI | Interactive dashboard development |
| Power Query | Data transformation |
| DAX | KPI calculations and business metrics |
| GitHub | Project documentation and version control |

---

# 2. Business Problem

The e-commerce business wants to understand:

1. Why are customers abandoning their shopping carts?
2. At which stage are customers dropping out of the purchasing journey?
3. Which device generates the highest conversion rate?
4. Which marketing channels generate the highest revenue?
5. How do shipping fees relate to checkout completion?
6. Which product categories contribute the most revenue?
7. How can the business improve its overall conversion rate?

---

# 3. Project Objectives

- Analyze 100,000+ clickstream and session records.
- Understand customer purchasing behaviour.
- Analyze product views, add-to-cart and checkout activities.
- Calculate conversion rates across funnel stages.
- Identify cart and checkout abandonment.
- Compare mobile, desktop and tablet performance.
- Analyze revenue by marketing channel.
- Investigate shipping fee patterns.
- Build interactive Power BI dashboards.
- Generate actionable business recommendations.

---

# 4. Dataset Description

The project contains five datasets.

| Dataset | Description |
|---|---|
| Customers | Customer information |
| Sessions | Website sessions and traffic information |
| Events | Customer clickstream activities |
| Orders | Purchase transactions and shipping information |
| Products | Product and category information |

### Customers Table

- customer_id
- customer_name
- email
- city
- state
- registration_date

### Sessions Table

- session_id
- customer_id
- session_date
- device_type
- traffic_source
- campaign

### Events Table

- event_id
- session_id
- product_id
- event_name
- event_timestamp

### Orders Table

- order_id
- customer_id
- session_id
- product_id
- product_price
- quantity
- shipping_fee
- discount
- order_amount
- order_date
- payment_status

### Products Table

- product_id
- product_name
- category
- sub_category
- price

*Note: Column names should be checked against the actual source files.*

---

# 5. MySQL Database Development

## Step 1: Create Database

```sql
CREATE DATABASE ecommerce_analysis;

USE ecommerce_analysis;
```

## Step 2: Check Available Tables

```sql
SHOW TABLES;
```

## Step 3: Check Table Structure

```sql
DESCRIBE customers;

DESCRIBE sessions;

DESCRIBE events;

DESCRIBE orders;

DESCRIBE products;
```

---

# 6. SQL Data Exploration

## Query 1: Count Total Records

```sql
SELECT 'Customers' AS Table_Name, COUNT(*) AS Total_Records
FROM customers

UNION ALL

SELECT 'Sessions', COUNT(*)
FROM sessions

UNION ALL

SELECT 'Events', COUNT(*)
FROM events

UNION ALL

SELECT 'Orders', COUNT(*)
FROM orders

UNION ALL

SELECT 'Products', COUNT(*)
FROM products;
```

## Query 2: Display Customer Records

```sql
SELECT *
FROM customers
LIMIT 10;
```

## Query 3: Total Unique Customers

```sql
SELECT COUNT(DISTINCT customer_id) AS Total_Customers
FROM customers;
```

## Query 4: Total Unique Sessions

```sql
SELECT COUNT(DISTINCT session_id) AS Total_Sessions
FROM sessions;
```

## Query 5: Event Distribution

```sql
SELECT
    event_name,
    COUNT(*) AS Total_Events,
    COUNT(DISTINCT session_id) AS Unique_Sessions
FROM events
GROUP BY event_name
ORDER BY Total_Events DESC;
```

## Query 6: Payment Status Analysis

```sql
SELECT
    payment_status,
    COUNT(*) AS Total_Orders
FROM orders
GROUP BY payment_status;
```

## Query 7: Device Distribution

```sql
SELECT
    device_type,
    COUNT(DISTINCT session_id) AS Total_Sessions
FROM sessions
GROUP BY device_type;
```

## Query 8: Traffic Source Analysis

```sql
SELECT
    traffic_source,
    COUNT(DISTINCT session_id) AS Total_Sessions
FROM sessions
GROUP BY traffic_source
ORDER BY Total_Sessions DESC;
```

---

# 7. SQL Data Cleaning

## Query 9: Check Duplicate Customers

```sql
SELECT
    customer_id,
    COUNT(*) AS Duplicate_Count
FROM customers
GROUP BY customer_id
HAVING COUNT(*) > 1;
```

## Query 10: Check Duplicate Orders

```sql
SELECT
    order_id,
    COUNT(*) AS Duplicate_Count
FROM orders
GROUP BY order_id
HAVING COUNT(*) > 1;
```

## Query 11: Check Missing Customer IDs

```sql
SELECT *
FROM sessions
WHERE customer_id IS NULL;
```

## Query 12: Check Missing Product IDs

```sql
SELECT *
FROM orders
WHERE product_id IS NULL;
```

## Query 13: Check Invalid Order Amounts

```sql
SELECT *
FROM orders
WHERE order_amount < 0;
```

## Query 14: Check Invalid Quantities

```sql
SELECT *
FROM orders
WHERE quantity <= 0;
```

## Query 15: Check Unmatched Customer Records

```sql
SELECT s.*
FROM sessions s
LEFT JOIN customers c
    ON s.customer_id = c.customer_id
WHERE c.customer_id IS NULL;
```

## Query 16: Check Unmatched Product Records

```sql
SELECT o.*
FROM orders o
LEFT JOIN products p
    ON o.product_id = p.product_id
WHERE p.product_id IS NULL;
```

---

# 8. SQL Joins

## Query 17: Customer and Session Details

```sql
SELECT
    c.customer_id,
    c.customer_name,
    s.session_id,
    s.device_type,
    s.traffic_source
FROM customers c
INNER JOIN sessions s
    ON c.customer_id = s.customer_id;
```

## Query 18: Product and Order Details

```sql
SELECT
    p.product_name,
    p.category,
    o.order_id,
    o.quantity,
    o.order_amount
FROM products p
INNER JOIN orders o
    ON p.product_id = o.product_id;
```

## Query 19: Customer Purchase Details

```sql
SELECT
    c.customer_id,
    c.customer_name,
    o.order_id,
    o.order_amount,
    o.payment_status
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id;
```

## Query 20: Session Activity Details

```sql
SELECT
    s.session_id,
    s.device_type,
    s.traffic_source,
    e.event_name,
    e.event_timestamp
FROM sessions s
LEFT JOIN events e
    ON s.session_id = e.session_id;
```

---

# 9. Advanced SQL Analysis

## Query 21: Total Revenue

```sql
SELECT
    SUM(order_amount) AS Total_Revenue
FROM orders
WHERE payment_status = 'Success';
```

## Query 22: Revenue by Product Category

```sql
SELECT
    p.category,
    SUM(o.order_amount) AS Total_Revenue
FROM orders o
INNER JOIN products p
    ON o.product_id = p.product_id
WHERE o.payment_status = 'Success'
GROUP BY p.category
ORDER BY Total_Revenue DESC;
```

## Query 23: Revenue by Marketing Channel

```sql
SELECT
    s.traffic_source,
    SUM(o.order_amount) AS Total_Revenue
FROM orders o
INNER JOIN sessions s
    ON o.session_id = s.session_id
WHERE o.payment_status = 'Success'
GROUP BY s.traffic_source
ORDER BY Total_Revenue DESC;
```

## Query 24: Revenue by Device Type

```sql
SELECT
    s.device_type,
    SUM(o.order_amount) AS Total_Revenue
FROM orders o
INNER JOIN sessions s
    ON o.session_id = s.session_id
WHERE o.payment_status = 'Success'
GROUP BY s.device_type
ORDER BY Total_Revenue DESC;
```

## Query 25: Monthly Revenue

```sql
SELECT
    YEAR(order_date) AS Year,
    MONTH(order_date) AS Month,
    SUM(order_amount) AS Monthly_Revenue
FROM orders
WHERE payment_status = 'Success'
GROUP BY
    YEAR(order_date),
    MONTH(order_date)
ORDER BY Year, Month;
```

## Query 26: Top 10 Products by Revenue

```sql
SELECT
    p.product_name,
    SUM(o.quantity) AS Total_Quantity,
    SUM(o.order_amount) AS Total_Revenue
FROM orders o
INNER JOIN products p
    ON o.product_id = p.product_id
WHERE o.payment_status = 'Success'
GROUP BY
    p.product_id,
    p.product_name
ORDER BY Total_Revenue DESC
LIMIT 10;
```

## Query 27: Average Order Value

```sql
SELECT
    SUM(order_amount) /
    NULLIF(COUNT(DISTINCT order_id), 0) AS Average_Order_Value
FROM orders
WHERE payment_status = 'Success';
```

## Query 28: Customer Purchase Frequency

```sql
SELECT
    customer_id,
    COUNT(DISTINCT order_id) AS Purchase_Count,
    SUM(order_amount) AS Total_Spending
FROM orders
WHERE payment_status = 'Success'
GROUP BY customer_id
ORDER BY Purchase_Count DESC;
```

## Query 29: Customer Revenue Using CTE

```sql
WITH CustomerRevenue AS
(
    SELECT
        customer_id,
        SUM(order_amount) AS Revenue
    FROM orders
    WHERE payment_status = 'Success'
    GROUP BY customer_id
)

SELECT *
FROM CustomerRevenue
WHERE Revenue > 5000
ORDER BY Revenue DESC;
```

## Query 30: Rank Customers by Revenue

```sql
SELECT
    customer_id,
    SUM(order_amount) AS Revenue,

    RANK() OVER(
        ORDER BY SUM(order_amount) DESC
    ) AS Revenue_Rank

FROM orders
WHERE payment_status = 'Success'
GROUP BY customer_id;
```

## Query 31: Running Monthly Revenue

```sql
WITH MonthlyRevenue AS
(
    SELECT
        DATE_FORMAT(order_date, '%Y-%m') AS Month,
        SUM(order_amount) AS Revenue
    FROM orders
    WHERE payment_status = 'Success'
    GROUP BY DATE_FORMAT(order_date, '%Y-%m')
)

SELECT
    Month,
    Revenue,

    SUM(Revenue) OVER(
        ORDER BY Month
    ) AS Running_Revenue

FROM MonthlyRevenue;
```

---

# 10. E-Commerce Marketing Funnel Analysis

The customer journey consists of four stages:

1. Product View
2. Add to Cart
3. Begin Checkout
4. Purchase

## Query 32: Funnel Event Analysis

```sql
SELECT
    event_name,
    COUNT(*) AS Total_Events,
    COUNT(DISTINCT session_id) AS Unique_Sessions
FROM events
GROUP BY event_name
ORDER BY Total_Events DESC;
```

## Query 33: Overall Funnel Conversion Analysis

```sql
WITH Funnel AS
(
    SELECT

        COUNT(DISTINCT CASE
            WHEN event_name = 'product_view'
            THEN session_id
        END) AS Product_Views,

        COUNT(DISTINCT CASE
            WHEN event_name = 'add_to_cart'
            THEN session_id
        END) AS Add_To_Cart,

        COUNT(DISTINCT CASE
            WHEN event_name = 'begin_checkout'
            THEN session_id
        END) AS Checkout,

        COUNT(DISTINCT CASE
            WHEN event_name = 'purchase'
            THEN session_id
        END) AS Purchases

    FROM events
)

SELECT
    Product_Views,
    Add_To_Cart,
    Checkout,
    Purchases,

    ROUND(
        Add_To_Cart * 100.0 /
        NULLIF(Product_Views, 0), 2
    ) AS View_To_Cart_Rate,

    ROUND(
        Checkout * 100.0 /
        NULLIF(Add_To_Cart, 0), 2
    ) AS Cart_To_Checkout_Rate,

    ROUND(
        Purchases * 100.0 /
        NULLIF(Checkout, 0), 2
    ) AS Checkout_To_Purchase_Rate

FROM Funnel;
```

## Query 34: Funnel Analysis by Device

```sql
SELECT
    s.device_type,

    COUNT(DISTINCT CASE
        WHEN e.event_name = 'product_view'
        THEN e.session_id
    END) AS Product_Views,

    COUNT(DISTINCT CASE
        WHEN e.event_name = 'add_to_cart'
        THEN e.session_id
    END) AS Add_To_Cart,

    COUNT(DISTINCT CASE
        WHEN e.event_name = 'begin_checkout'
        THEN e.session_id
    END) AS Checkout,

    COUNT(DISTINCT CASE
        WHEN e.event_name = 'purchase'
        THEN e.session_id
    END) AS Purchases

FROM sessions s

LEFT JOIN events e
    ON s.session_id = e.session_id

GROUP BY s.device_type;
```

## Query 35: Funnel Analysis by Traffic Source

```sql
SELECT
    s.traffic_source,

    COUNT(DISTINCT CASE
        WHEN e.event_name = 'product_view'
        THEN e.session_id
    END) AS Product_Views,

    COUNT(DISTINCT CASE
        WHEN e.event_name = 'add_to_cart'
        THEN e.session_id
    END) AS Add_To_Cart,

    COUNT(DISTINCT CASE
        WHEN e.event_name = 'begin_checkout'
        THEN e.session_id
    END) AS Checkout,

    COUNT(DISTINCT CASE
        WHEN e.event_name = 'purchase'
        THEN e.session_id
    END) AS Purchases

FROM sessions s

LEFT JOIN events e
    ON s.session_id = e.session_id

GROUP BY s.traffic_source;
```

## Query 36: Shipping Fee Analysis

```sql
SELECT

    CASE
        WHEN shipping_fee = 0 THEN 'Free Shipping'
        WHEN shipping_fee <= 50 THEN 'Low Shipping Fee'
        ELSE 'High Shipping Fee'
    END AS Shipping_Category,

    COUNT(DISTINCT order_id) AS Total_Orders,

    SUM(order_amount) AS Total_Revenue,

    AVG(order_amount) AS Average_Order_Value

FROM orders

WHERE payment_status = 'Success'

GROUP BY Shipping_Category;
```

---

# 11. Advanced Excel Analysis

The following Excel functions were used or considered for data analysis.

| Formula | Purpose |
|---|---|
| SUM | Calculate total revenue |
| SUMIF | Conditional revenue |
| SUMIFS | Multiple-condition revenue |
| COUNTIF | Conditional counting |
| COUNTIFS | Multiple-condition counting |
| IF | Conditional classification |
| Nested IF | Multiple classifications |
| AND | Multiple conditions |
| OR | Alternative conditions |
| IFERROR | Error handling |
| XLOOKUP | Data lookup |
| VLOOKUP | Vertical lookup |
| INDEX + MATCH | Flexible lookup |
| LEFT | Extract left characters |
| RIGHT | Extract right characters |
| MID | Extract middle characters |
| TRIM | Remove extra spaces |
| SUBSTITUTE | Replace text |
| CONCAT | Combine text |
| MAXIFS | Conditional maximum |
| MINIFS | Conditional minimum |
| AVERAGEIFS | Conditional average |

### Example Excel Formulas

**Total Revenue**

```excel
=SUM(Orders[order_amount])
```

**Successful Order Revenue**

```excel
=SUMIFS(Orders[order_amount],Orders[payment_status],"Success")
```

**Successful Order Count**

```excel
=COUNTIF(Orders[payment_status],"Success")
```

**Order Classification**

```excel
=IF(A2>=1000,"High Value","Low Value")
```

**Customer Lookup**

```excel
=XLOOKUP(A2,Customers[customer_id],Customers[customer_name],"Not Found")
```

**Remove Extra Spaces**

```excel
=TRIM(A2)
```

**Maximum Successful Order**

```excel
=MAXIFS(Orders[order_amount],Orders[payment_status],"Success")
```

### Pivot Table Analysis

1. Revenue by Category.
2. Revenue by Traffic Source.
3. Orders by Payment Status.
4. Sessions by Device.
5. Monthly Revenue.
6. Top 10 Products.
7. Customer Purchase Frequency.

---

# 12. Power BI Development

## Step 1: Import Datasets

Imported the following datasets:

- Customers
- Sessions
- Events
- Orders
- Products

## Step 2: Power Query Data Cleaning

Performed these transformations:

1. Promoted first row as headers.
2. Changed column data types.
3. Removed duplicate records where appropriate.
4. Checked null values.
5. Cleaned text columns.
6. Validated customer IDs.
7. Validated product IDs.
8. Checked date columns.
9. Merged Orders with Sessions using session_id.
10. Used Left Outer Join.
11. Expanded device_type.
12. Expanded traffic_source.
13. Expanded campaign.
14. Checked errors.
15. Clicked Close & Apply.

### Important Merge Settings

| Setting | Value |
|---|---|
| First Table | Orders |
| Second Table | Sessions |
| Matching Column | session_id |
| Join Kind | Left Outer |
| Fuzzy Matching | Off |

---

# 13. Power BI Data Modelling

## Tables

1. Customers
2. Sessions
3. Events
4. Orders
5. Products
6. DateTable
7. Measures

## Relationships

| No. | From Table | To Table | Cardinality |
|---|---|---|---|
| 1 | customers[customer_id] | sessions[customer_id] | 1:* |
| 2 | customers[customer_id] | orders[customer_id] | 1:* |
| 3 | sessions[session_id] | events[session_id] | 1:* |
| 4 | products[product_id] | events[product_id] | 1:* |
| 5 | products[product_id] | orders[product_id] | 1:* |
| 6 | DateTable[Date] | orders[Order Date] | 1:* |

### Relationship Settings

- Cardinality: One-to-many.
- Cross-filter direction: Single.
- Relationships: Active.
- No many-to-many relationships.

The Sessions-to-Orders relationship is not created separately because session attributes were merged into Orders in Power Query.

## Date Table DAX

```dax
DateTable =
ADDCOLUMNS(
    CALENDAR(
        DATE(2025,1,1),
        DATE(2025,12,31)
    ),
    "Year", YEAR([Date]),
    "Month Number", MONTH([Date]),
    "Month", FORMAT([Date],"MMMM"),
    "Month Year", FORMAT([Date],"MMM YYYY"),
    "Quarter", "Q" & FORMAT([Date],"Q"),
    "Day", DAY([Date]),
    "Day Name", FORMAT([Date],"dddd")
)
```

### Month Sorting Column

```dax
YearMonthSort =
YEAR(DateTable[Date]) * 100 +
MONTH(DateTable[Date])
```

Sort Month Year using YearMonthSort.

Mark DateTable as the Date Table using its Date column.

---

# 14. Power BI DAX Measures

## A. Basic KPI Measures

### 1. Total Customers

```dax
Total Customers =
DISTINCTCOUNT(customers[customer_id])
```

### 2. Total Sessions

```dax
Total Sessions =
DISTINCTCOUNT(sessions[session_id])
```

### 3. Total Events

```dax
Total Events =
COUNTROWS(events)
```

### 4. Total Orders

```dax
Total Orders =
DISTINCTCOUNT(orders[order_id])
```

### 5. Total Revenue

```dax
Total Revenue =
CALCULATE(
    SUM(orders[order_amount]),
    orders[payment_status] = "Success"
)
```

### 6. Total Purchases

```dax
Total Purchases =
CALCULATE(
    DISTINCTCOUNT(events[session_id]),
    events[event_name] = "purchase"
)
```

### 7. Average Order Value

```dax
Average Order Value =
DIVIDE(
    [Total Revenue],
    [Successful Orders],
    0
)
```

### 8. Successful Orders

```dax
Successful Orders =
CALCULATE(
    DISTINCTCOUNT(orders[order_id]),
    orders[payment_status] = "Success"
)
```

---

## B. Funnel Analysis Measures

### 9. Product Views

```dax
Product Views =
CALCULATE(
    DISTINCTCOUNT(events[session_id]),
    events[event_name] = "product_view"
)
```

### 10. Add to Cart

```dax
Add to Cart =
CALCULATE(
    DISTINCTCOUNT(events[session_id]),
    events[event_name] = "add_to_cart"
)
```

### 11. Checkout Sessions

```dax
Checkout Sessions =
CALCULATE(
    DISTINCTCOUNT(events[session_id]),
    events[event_name] = "begin_checkout"
)
```

### 12. Product View Conversion

```dax
Product View Conversion =
DIVIDE(
    [Product Views],
    [Total Sessions],
    0
)
```

### 13. Add to Cart Conversion

```dax
Add to Cart Conversion =
DIVIDE(
    [Add to Cart],
    [Product Views],
    0
)
```

### 14. Checkout Conversion

```dax
Checkout Conversion =
DIVIDE(
    [Checkout Sessions],
    [Add to Cart],
    0
)
```

### 15. Purchase Conversion

```dax
Purchase Conversion =
DIVIDE(
    [Total Purchases],
    [Checkout Sessions],
    0
)
```

### 16. Overall Conversion Rate

```dax
Conversion Rate =
DIVIDE(
    [Total Purchases],
    [Total Sessions],
    0
)
```

---

## C. Abandonment Measures

### 17. Cart Abandonment Rate

```dax
Cart Abandonment Rate =
VAR CartSessions =
    CALCULATETABLE(
        VALUES(events[session_id]),
        events[event_name] = "add_to_cart"
    )

VAR PurchaseSessions =
    CALCULATETABLE(
        VALUES(events[session_id]),
        events[event_name] = "purchase"
    )

VAR AbandonedSessions =
    EXCEPT(
        CartSessions,
        PurchaseSessions
    )

RETURN
    DIVIDE(
        COUNTROWS(AbandonedSessions),
        COUNTROWS(CartSessions),
        0
    )
```

### 18. Checkout Abandonment Rate

```dax
Checkout Abandonment Rate =
VAR CheckoutSessions =
    CALCULATETABLE(
        VALUES(events[session_id]),
        events[event_name] = "begin_checkout"
    )

VAR PurchaseSessions =
    CALCULATETABLE(
        VALUES(events[session_id]),
        events[event_name] = "purchase"
    )

VAR AbandonedSessions =
    EXCEPT(
        CheckoutSessions,
        PurchaseSessions
    )

RETURN
    DIVIDE(
        COUNTROWS(AbandonedSessions),
        COUNTROWS(CheckoutSessions),
        0
    )
```

---

## D. Device Analysis Measures

### 19. Mobile Conversion Rate

```dax
Mobile Conversion Rate =
VAR MobileSessions =
    CALCULATE(
        DISTINCTCOUNT(sessions[session_id]),
        sessions[device_type] = "Mobile"
    )

VAR MobilePurchases =
    CALCULATE(
        DISTINCTCOUNT(events[session_id]),
        events[event_name] = "purchase",
        sessions[device_type] = "Mobile"
    )

RETURN
    DIVIDE(
        MobilePurchases,
        MobileSessions,
        0
    )
```

### 20. Desktop Conversion Rate

```dax
Desktop Conversion Rate =
VAR DesktopSessions =
    CALCULATE(
        DISTINCTCOUNT(sessions[session_id]),
        sessions[device_type] = "Desktop"
    )

VAR DesktopPurchases =
    CALCULATE(
        DISTINCTCOUNT(events[session_id]),
        events[event_name] = "purchase",
        sessions[device_type] = "Desktop"
    )

RETURN
    DIVIDE(
        DesktopPurchases,
        DesktopSessions,
        0
    )
```

---

## E. Shipping and Payment Analysis Measures

### 21. Total Shipping Fees

```dax
Total Shipping Fees =
SUM(orders[shipping_fee])
```

### 22. Average Shipping Fee

```dax
Average Shipping Fee =
AVERAGE(orders[shipping_fee])
```

### 23. Payment Failure Orders

```dax
Payment Failure Orders =
CALCULATE(
    DISTINCTCOUNT(orders[order_id]),
    orders[payment_status] <> "Success"
)
```

### 24. Payment Success Rate

```dax
Payment Success Rate =
DIVIDE(
    [Successful Orders],
    [Total Orders],
    0
)
```

### 25. Revenue per Customer

```dax
Revenue per Customer =
DIVIDE(
    [Total Revenue],
    [Total Customers],
    0
)
```

---

# 15. Power BI Dashboard Development

Four interactive dashboard pages were planned.

## Dashboard 1: Executive Overview

### KPI Cards

- Total Sessions
- Total Revenue
- Total Purchases
- Total Customers
- Conversion Rate
- Average Order Value

### Charts

| Visual | Fields |
|---|---|
| Monthly Revenue Trend | Month Year, Total Revenue |
| Revenue by Marketing Channel | Traffic Source, Total Revenue |
| Website Traffic by Device | Device Type, Total Sessions |
| Revenue by Product Category | Category, Total Revenue |

### Slicers

- Date
- Device Type
- Traffic Source
- Product Category

## Dashboard 2: Marketing Funnel Analysis

### KPI Cards

- Product Views
- Add to Cart
- Checkout Sessions
- Total Purchases
- Conversion Rate
- Cart Abandonment Rate

### Charts

- E-Commerce Funnel
- Conversion by Device
- Conversion by Traffic Source
- Funnel Drop-off Analysis
- Monthly Conversion Trend

## Dashboard 3: Marketing Performance

### KPI Cards

- Total Sessions
- Total Purchases
- Total Revenue
- Average Order Value

### Charts

- Revenue by Traffic Source
- Sessions by Campaign
- Purchases by Campaign
- Device-wise Revenue
- Conversion Rate by Channel

## Dashboard 4: Checkout & Abandonment Analysis

### KPI Cards

- Add to Cart
- Checkout Sessions
- Total Purchases
- Cart Abandonment Rate
- Checkout Abandonment Rate
- Payment Success Rate

### Charts

- Checkout Funnel
- Abandonment by Device
- Shipping Fee Analysis
- Payment Status Breakdown
- Checkout Conversion Trend

---

# 16. Dashboard Design and Formatting

### Canvas Settings

| Property | Value |
|---|---|
| Width | 1600 |
| Height | 900 |
| Aspect Ratio | 16:9 |
| Background | #F4F7FC |

### Color Palette

| Element | Hex Code |
|---|---|
| Header | #101D3A |
| Background | #F4F7FC |
| Cards | #FFFFFF |
| Primary Blue | #1685F8 |
| Purple | #7651E8 |
| Teal | #14B8A6 |
| Orange | #F59E0B |
| Main Text | #18243A |
| Border | #DCE5F2 |

### Visual Formatting

- Professional navy-blue header.
- White KPI cards.
- Rounded corners.
- Subtle shadows.
- Consistent fonts.
- Interactive slicers.
- Proper chart titles.
- Consistent currency formatting.
- Percentage formatting for conversion measures.

---

# 17. Business Insights and Recommendations

The project investigates the following business questions:

| Business Question | Analysis |
|---|---|
| Which device generates better conversion? | Device-wise conversion analysis |
| Which channel generates the highest revenue? | Marketing channel analysis |
| Where do customers abandon the funnel? | Funnel analysis |
| How do shipping fees relate to abandonment? | Shipping and checkout analysis |
| Which categories generate the most revenue? | Category analysis |
| Which campaigns perform best? | Campaign analysis |

### Business Recommendations

1. Improve the mobile checkout experience.
2. Review shipping fee policies.
3. Optimize marketing campaigns using conversion performance.
4. Reduce unnecessary checkout steps.
5. Monitor payment failures separately.
6. Improve the customer purchasing journey.

### Key Finding Validation

The project investigates a potential 28% mobile checkout drop-off associated with shipping fees on orders below ₹499.

This finding must be validated using actual checkout-session and shipping-quote data before being presented as a confirmed business result.

---

# 18. Project Development Workflow

| Phase | Development Activity |
|---|---|
| 1 | Business requirement understanding |
| 2 | Dataset collection |
| 3 | MySQL database creation |
| 4 | Data exploration |
| 5 | Data cleaning |
| 6 | SQL joins |
| 7 | Advanced SQL analysis |
| 8 | Funnel analysis |
| 9 | Advanced Excel analysis |
| 10 | Power Query transformation |
| 11 | Power BI data modelling |
| 12 | DAX measure development |
| 13 | Executive dashboard |
| 14 | Marketing funnel dashboard |
| 15 | Marketing performance dashboard |
| 16 | Checkout analysis dashboard |
| 17 | Business insights |
| 18 | GitHub documentation |

---

# 19. Final Project Deliverables

| Deliverable | Description |
|---|---|
| MySQL Database | Five main data tables |
| SQL Queries | Data exploration, cleaning and analysis |
| Advanced Excel | Formulas and Pivot Tables |
| Power Query | Data transformation |
| Power BI Data Model | Relationships between tables |
| DAX Measures | Business KPIs and funnel calculations |
| Dashboard 1 | Executive Overview |
| Dashboard 2 | Marketing Funnel |
| Dashboard 3 | Marketing Performance |
| Dashboard 4 | Checkout Analysis |
| GitHub | Complete project documentation |

---

# 20. Conclusion

This project demonstrates an end-to-end data analytics workflow using MySQL, Advanced Excel and Power BI.

MySQL was used for data exploration, cleaning, joins, CTEs, window functions and business analysis.

Advanced Excel was used for lookup functions, conditional formulas, data validation and Pivot Table analysis.

Power BI was used for data transformation, data modelling, DAX calculations and interactive dashboard development.

The project focuses on understanding customer purchasing behaviour, marketing channel performance, conversion funnel efficiency and checkout abandonment.

It demonstrates practical skills in SQL, Excel, Power Query, DAX, data modelling, dashboard development and business analysis.

---

# 21. Author

**Sudarshan Mane**

GitHub: Sudarshan-Mane-2004

Project: E-Commerce Marketing Funnel & Conversion Analysis

**Skills:** MySQL | Advanced Excel | Power BI | DAX | Power Query | Data Analytics
