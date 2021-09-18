
## Issue Type

Operational

## Problem

By examining the `performance_schema.table_io_waits_summary_by_index_usage` table, we can determine if a table has been used since the last server restart.

## Remediation

```sql
# It is always a good idea to rename a table first, before dropping it.
# This way you can quickly rename it back if anything relied on it. 
RENAME TABLE t1 TO t1_to_be_dropped

# Wait a little while and then drop the table
DROP TABLE t1_to_be_dropped;
```

## Considerations

* This check only looks at the usage of a table since the database server was last run. If you ran this on a non-production environment, then you can probably ignore this check.

## External Resources

* [MySQL Reference: performance_schema.table_io_waits_summary_by_index_usage](https://dev.mysql.com/doc/mysql-perfschema-excerpt/8.0/en/performance-schema-table-io-waits-summary-by-index-usage-table.html)
* [MySQL 8.0 RENAME TABLE Statement](https://dev.mysql.com/doc/refman/8.0/en/rename-table.html)
* [MySQL 8.0 DROP TABLE Statement](https://dev.mysql.com/doc/refman/8.0/en/drop-table.html)