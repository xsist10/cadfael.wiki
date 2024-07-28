## Issue Type

Operational

## Problem

A query where an column that is an INDEX and used in the WHERE statement but is first modified by a function cannot use the INDEX.

This applies to most modifiers like `DATE`, `TIME`, `CONCAT`, `+/- INTERVAL`.

Example:
```sql
# Assuming that the column `joined` is an INDEX (`idx_joined`)

# This query checks if the user joined in the last month
DESCRIBE SELECT * FROM users WHERE joined + INTERVAL 1 MONTH > NOW();

+-------------+-------+-------+---------------+------------+------+------+--------------------------+
| select_type | table | type  | possible_keys | key        | ref  | rows | Extra                    |
+-------------+---------------+---------------+------------+------+------+--------------------------+
| SIMPLE      | users | index | NULL          | NULL       | NULL | 1244 | Using where; Using index |
+-------------+-------+-------+---------------+------------+------+------+--------------------------+
```

Because the `joined` field is modified before comparison, we cannot use the INDEX range functions for quick look-ups. Notice how the `possible_keys` is `NULL` even though we are querying on an index field.

## Remediation

The best approach it to try move the function to the other side of the equation, specify a more explicit range or pre-compute the calculation in another column if you really need it.

Example:
```sql
DESCRIBE SELECT * FROM users WHERE joined > NOW() - INTERVAL 1 MONTH;

+-------------+-------+-------+---------------+------------+------+------+--------------------------+
| select_type | table | type  | possible_keys | key        | ref  | rows | Extra                    |
+-------------+---------------+---------------+------------+------+------+--------------------------+
| SIMPLE      | users | index | idx_created   | idx_joined | NULL |  150 | Using where; Using index |
+-------------+-------+-------+---------------+------------+------+------+--------------------------+
```

## External Resources
