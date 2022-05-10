## Issue Type

Operational

## Problem

A query where an column that is an INDEX and used in the WHERE statement but is first modified by a function cannot use the INDEX.

This applies to most modifiers like `DATE`, `TIME`, `CONCAT`, `+/- INTERVAL`.

Example:
```sql
# Assume joined is an INDEX
# This query checks if the user joined in the last month
SELECT * FROM users WHERE joined + INTERVAL 1 MONTH > NOW()
```

Because the `joined` field is modified before comparison, we cannot use the INDEX range functions for quick look-ups.

## Remediation

The best approach it to try move the function to the other side of the equation.

Example:
```sql
SELECT * FROM users WHERE joined > NOW() - INTERVAL 1 MONTH
```

## External Resources
