# 02 - SQL from plain English

## Weak prompt

> Write a SQL query for monthly revenue by product.

## Why it falls short

- The model does not know your table or column names, so it invents them.
- It does not know the database engine (date functions differ between SQLite, Postgres and others).
- "Revenue" is ambiguous: before or after discounts and returns?

## Improved prompt (template)

````text
You write SQL for [ENGINE: SQLite / PostgreSQL / BigQuery]. Use only the tables and columns below. If something I ask for is not possible with them, say so instead of inventing a column.

Schema:
```sql
CREATE TABLE orders (order_id INT, customer_id INT, order_date DATE, status TEXT);
CREATE TABLE order_items (order_id INT, product_id INT, quantity INT, unit_price REAL, discount REAL);
CREATE TABLE products (product_id INT, name TEXT, category TEXT);
```

Definitions:
- Revenue = quantity * unit_price * (1 - discount), excluding orders with status = 'returned'.
- A month is the calendar month of order_date.

Task: [PLAIN-ENGLISH REQUEST, e.g. "Monthly revenue by product category for 2025, with month-over-month % change."]

Respond with:
1. The query, formatted, using CTEs where it helps readability.
2. One sentence per CTE explaining what it does.
3. Two edge cases that could make the result wrong (for example duplicate rows from a join, or months with no sales).
4. A tiny test: 4-6 made-up rows I can insert, and the exact result you expect from them.
````

## What to check in the answer

- Run the "tiny test" yourself. If the result differs from what the model predicted, the query or the explanation is wrong.
- Compare one total against a simple query you trust (for example SUM over a single month).
- Check every join for fan-out: does the row count grow unexpectedly?
- Check that months with no sales are handled the way you want.
