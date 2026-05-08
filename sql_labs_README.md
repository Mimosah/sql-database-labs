# SQL Database Labs 🗄️

> A collection of SQL lab exercises covering SELECT queries, aggregate functions, joins, subqueries, string/date functions, window functions, stored procedures, and transaction management — using the Accounts Payable (AP) database in MySQL.

---

## Academic Context

| | |
|---|---|
| **Institution** | George Washington University |
| **Author** | Mimosa Chapananga |
| **Database** | Accounts Payable (AP) — MySQL |
| **Tools Used** | MySQL Workbench |

---

## Lab Overview

| Lab | File | Topics Covered |
|---|---|---|
| Lab 1 | `LAB_1.sql` | SELECT, WHERE, ORDER BY, calculated columns, NULL handling, DATE_FORMAT |
| Lab 3 | `Label_3.sql` | GROUP BY, HAVING, JOINs, subqueries, EXISTS, aggregate functions |
| Lab 4 | `Lab_4.sql` | Data type conversion (CAST, CONVERT), numeric functions, date functions, string functions |
| Lab 5 | `Lab_5.sql` | Window functions, PARTITION BY, RANK, CTEs (WITH clause), rolling averages |
| Lab 6 | `LAB_6.sql` | Stored procedures, IF/ELSE logic, transactions, COMMIT, ROLLBACK, error handling |

---

## Lab Details

### Lab 1 — Basic SELECT Queries
- Selecting and ordering vendor contact information
- Concatenating fields with `CONCAT()`
- Calculated columns (percentages, totals)
- Filtering with `WHERE`, `AND`, `OR`, `IS NULL`
- `DATE_FORMAT()` and arithmetic expressions

### Lab 3 — Aggregation, Joins & Subqueries
- `GROUP BY` with `SUM()`, `COUNT()`
- Multi-table `JOIN` across vendors, invoices, and line items
- `HAVING` clause to filter groups
- `GROUP BY WITH ROLLUP` for subtotals
- Correlated subqueries with `IN`, `NOT EXISTS`
- Subqueries in `WHERE` clause using `AVG()`

### Lab 4 — Functions: Data Types, Numbers, Dates & Strings
- Type conversion with `CAST()`, `CONVERT()`, `FORMAT()`
- Numeric functions: `ROUND()`, `TRUNCATE()`
- Date functions: `DATE_FORMAT()`, `DATE_ADD()`, `DATEDIFF()`, `MONTH()`, `YEAR()`
- String functions: `UPPER()`, `SUBSTRING()`, `REPLACE()`, `LOCATE()`

### Lab 5 — Window Functions & CTEs
- `SUM() OVER()` for running totals
- `PARTITION BY` for vendor-level aggregation
- `RANGE BETWEEN` for rolling averages
- `RANK() OVER()` for ranking results
- CTEs using `WITH` clause
- Subqueries vs CTEs comparison

### Lab 6 — Stored Procedures & Transactions
- Creating and calling stored procedures with `CREATE PROCEDURE`
- Declaring variables with `DECLARE`
- Conditional logic with `IF/ELSE`
- Transaction management: `START TRANSACTION`, `COMMIT`, `ROLLBACK`
- Error handling with `DECLARE CONTINUE HANDLER FOR SQLEXCEPTION`
- Safe multi-step DELETE operations with rollback protection

---

## Database Schema (AP)

The Accounts Payable (AP) database includes the following key tables:

```
vendors            — supplier/vendor information
invoices           — invoice records per vendor
invoice_line_items — individual line items per invoice
general_ledger_accounts — chart of accounts
```

---

## Repository Structure

```
sql-database-labs/
├── LAB_1.sql
├── Label_3.sql
├── Lab_4.sql
├── Lab_5.sql
├── LAB_6.sql
└── README.md
```

---

## How to Run

1. Install [MySQL Workbench](https://www.mysql.com/products/workbench/)
2. Set up the **AP (Accounts Payable)** database
3. Open any `.sql` file in MySQL Workbench
4. Execute queries individually or run the full script

---

## Acknowledgements

Labs completed as part of database coursework at George Washington University.
