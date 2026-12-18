# Day 17 — Subqueries, UNION & CTEs

## Learning Objective

Understand advanced SQL concepts used to write complex queries, combine datasets, retrieve data through nested queries, and organise business analysis into multiple logical steps.

Learn how Subqueries, UNION, UNION ALL, and CTEs help Data Analysts solve real-world business problems efficiently.

---

## 1. UNION

### What is UNION?

UNION is used to combine the results of two or more SELECT statements into a single result set.

It removes duplicate rows automatically.

### Syntax

```sql
SELECT column_name FROM table1
UNION
SELECT column_name FROM table2;
```

### Example

Suppose a company stores current and previous customers in separate tables.

```sql
SELECT customer_name
FROM current_customers

UNION

SELECT customer_name
FROM old_customers;
```

### Explanation

This query combines customer names from both tables and removes duplicate results.

### Important Rules
- Both SELECT statements must return the same number of columns.
- Corresponding columns must have compatible data types.
- Column names in the result are generally taken from the first SELECT statement.

### Business Use
- Combining customer records from different sources.
- Merging sales data from different branches.
- Combining current and historical records.

---

## 2. UNION ALL

### What is UNION ALL?

UNION ALL combines the results of multiple SELECT statements but keeps duplicate records.

Unlike UNION, it does not perform duplicate removal.

### Syntax

```sql
SELECT column_name FROM table1
UNION ALL
SELECT column_name FROM table2;
```

### Example

```sql
SELECT customer_name
FROM current_customers

UNION ALL

SELECT customer_name
FROM old_customers;
```

### Explanation

This query combines all customer names from both tables, including repeated names.

### Difference Between UNION and UNION ALL

| UNION | UNION ALL |
|---|---|
| Removes duplicate rows | Keeps duplicate rows |
| Performs duplicate elimination | Does not eliminate duplicates |
| Can require more processing | Often faster |
| Useful for unique results | Useful when all records are required |

### Business Use
- Combining transaction records.
- Merging sales reports.
- Consolidating datasets where duplicate records must be preserved.

---

## 3. Subqueries

### What is a Subquery?

A Subquery is a SQL query written inside another SQL query.

It is also known as a nested query.

The inner query provides results that the outer query uses to perform further analysis.

### Syntax

```sql
SELECT column_name
FROM table_name
WHERE column_name = (
    SELECT column_name
    FROM another_table
);
```

### Example: Find Orders Above Average Amount

```sql
SELECT *
FROM orders
WHERE total_amount > (
    SELECT AVG(total_amount)
    FROM orders
);
```

### Explanation

1. The inner query calculates the average order amount.
2. The outer query retrieves orders whose amount is greater than that average.

### Business Use
- Find high-value orders.
- Identify products priced above average.
- Find customers spending more than the average customer.
- Compare business performance against overall averages.

---

## 4. Types of Subqueries

### Single-Row Subquery

Returns one row or one value.

```sql
SELECT *
FROM products
WHERE price > (
    SELECT AVG(price)
    FROM products
);
```

### Multiple-Row Subquery

Returns multiple rows. Operators such as IN, ANY, and ALL can be used where appropriate.

```sql
SELECT *
FROM customers
WHERE customer_id IN (
    SELECT customer_id
    FROM orders
);
```

### Explanation

This query identifies customers who have placed at least one order.

### Business Use

Identify customers based on their purchase history or other business conditions.

---

## 5. Correlated Subquery

### What is a Correlated Subquery?

A Correlated Subquery is a nested query that references a column from the outer query.

Unlike a simple independent subquery, it depends on the current row being evaluated by the outer query.

### Example

Find customers who have placed at least one order.

```sql
SELECT
    c.customer_id,
    c.customer_name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

### Explanation

1. The outer query checks each customer.
2. The inner query searches for matching orders.
3. EXISTS returns TRUE if at least one matching order exists.
4. Only customers with matching orders are returned.

### Business Use
- Identify customers with transactions.
- Find products that have been ordered.
- Check whether related business records exist.
- Identify customers who meet specific purchasing conditions.

---

## 6. EXISTS Operator

### What is EXISTS?

EXISTS checks whether a subquery returns at least one row.

It returns TRUE when matching records exist and FALSE otherwise.

### Example

```sql
SELECT *
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

### NOT EXISTS

NOT EXISTS identifies records for which no matching row exists.

```sql
SELECT *
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

### Business Use

Find customers who have never placed an order.

---

## 7. CTE (Common Table Expression)

### What is a CTE?

A Common Table Expression (CTE) is a temporary named result set created using the WITH keyword.

It exists only during the execution of the SQL statement.

CTEs make complex queries easier to read, understand, and maintain.

### Syntax

```sql
WITH cte_name AS (
    SELECT column_name
    FROM table_name
)
SELECT *
FROM cte_name;
```

### Example: Total Revenue by Customer

```sql
WITH customer_revenue AS (
    SELECT
        customer_id,
        SUM(total_amount) AS total_revenue
    FROM orders
    GROUP BY customer_id
)
SELECT *
FROM customer_revenue;
```

### Explanation

1. The CTE calculates total revenue for each customer.
2. The main query retrieves the calculated result.
3. The result can be used for further analysis.

### Business Use
- Customer revenue analysis.
- Sales reporting.
- Data transformation.
- Simplifying complex business queries.

---

## 8. Multiple CTEs

### What are Multiple CTEs?

Multiple CTEs allow analysts to create several temporary result sets within a single SQL statement.

Each CTE can use the results of an earlier CTE.

### Example: Identify High-Value Customers

```sql
WITH customer_revenue AS (
    SELECT
        customer_id,
        SUM(total_amount) AS revenue
    FROM orders
    GROUP BY customer_id
),

high_value_customers AS (
    SELECT
        customer_id,
        revenue
    FROM customer_revenue
    WHERE revenue > 10000
)

SELECT *
FROM high_value_customers;
```

### Explanation

**Step 1:** customer_revenue calculates the total revenue generated by each customer.

**Step 2:** high_value_customers filters customers whose revenue exceeds 10,000.

**Step 3:** The final SELECT displays the high-value customers.

### Business Use
- Customer segmentation.
- Identifying profitable customers.
- Sales performance analysis.
- Creating multi-step reporting queries.

---

## 9. Subquery vs CTE

| Subquery | CTE |
|---|---|
| Query nested inside another query | Named temporary result set |
| Can be difficult to read when deeply nested | Often easier to organise |
| Can be used in different query clauses | Defined using WITH |
| Useful for focused nested calculations | Useful for multi-step analysis |

Both approaches can solve many of the same problems. Performance depends on the database system and query execution plan.

---

## 10. Business Analysis Examples

### Find Products Above Average Price

```sql
SELECT *
FROM products
WHERE price > (
    SELECT AVG(price)
    FROM products
);
```

**Interpretation:** Identifies products priced above the average product price.

### Find Customers Without Orders

```sql
SELECT *
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

**Interpretation:** Identifies customers who have not made any purchases.

### Calculate Customer Lifetime Revenue

```sql
WITH customer_lifetime_value AS (
    SELECT
        customer_id,
        SUM(total_amount) AS lifetime_revenue
    FROM orders
    GROUP BY customer_id
)
SELECT
    customer_id,
    lifetime_revenue
FROM customer_lifetime_value
ORDER BY lifetime_revenue DESC;
```

**Interpretation:** Ranks customers based on their total historical order revenue.

---

## 11. Practical Business Analysis Tasks

1. Combine customer records from two tables using UNION.
2. Combine transaction records using UNION ALL.
3. Find orders whose value is greater than the average order value.
4. Find customers who have placed orders using IN.
5. Identify customers who have never placed an order using NOT EXISTS.
6. Find products priced above the average product price.
7. Create a CTE to calculate total revenue per customer.
8. Create multiple CTEs to identify high-value customers.
9. Rank customers according to their lifetime revenue.
10. Solve a business problem using both a subquery and a CTE.

---

## 12. Key Learnings

- Understood UNION and UNION ALL.
- Learned how to combine multiple datasets.
- Understood subqueries and nested SQL statements.
- Practised single-row and multiple-row subqueries.
- Learned correlated subqueries.
- Understood EXISTS and NOT EXISTS.
- Learned Common Table Expressions using WITH.
- Practised creating multiple CTEs.
- Applied advanced SQL concepts to real-world business problems.
- Developed the ability to write structured and readable analytical queries.

## Tools & Technologies

- SQL
- MySQL / PostgreSQL / SQLite
- Relational Databases

**Focus:** Advanced SQL, Data Retrieval, Query Optimisation Awareness, and Business Analysis.
