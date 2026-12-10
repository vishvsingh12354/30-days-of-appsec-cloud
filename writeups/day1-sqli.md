# Day 1: SQL Injection in WHERE Clause (PortSwigger Lab)

## 1. Vulnerable Backend Query
The application dynamically concatenates user input from the `category` URL parameter directly into the SQL query:
`SELECT * FROM products WHERE category = 'Gifts' AND released = 1;`

## 2. Why `' OR 1=1--` Broke Out
- The single quote (`'`) closes the `'Gifts'` string literal early.
- `OR 1=1` injects an always-true boolean condition into the `WHERE` clause.
- `--` comments out the rest of the original query (`AND released = 1;`), causing the database to return all rows including unreleased products.

## 3. Remediation (Parameterized Queries)
Use Prepared Statements so user input is treated strictly as data, never executable SQL syntax:
```python
cursor.execute("SELECT * FROM products WHERE category = %s AND released = 1", (category,))
