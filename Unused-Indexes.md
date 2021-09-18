
## Issue Type

Operational

## Problem

By examining the `performance_schema.table_io_waits_summary_by_index_usage` table, we can determine if an index has been used since the last server restart.

## Remediation

Drop the unused index.

```sql
ALTER TABLE `tab1` DROP INDEX `idx_unused_index`;
```

## Considerations

* This check only looks at the usage of a index since the database server was last run. If you ran this on a non-production environment, then you can probably ignore this check.
* Altering a large table can result in it locking up for an extended period of time.
  If you're unable to take the table offline to perform this operation, consider using a tool like [Online Schema Change](https://github.com/facebookincubator/OnlineSchemaChange/) to avoid downtime.

## External Resources

* [MySQL Reference: performance_schema.table_io_waits_summary_by_index_usage](https://dev.mysql.com/doc/mysql-perfschema-excerpt/8.0/en/performance-schema-table-io-waits-summary-by-index-usage-table.html)
* [Online Schema Change](https://github.com/facebookincubator/OnlineSchemaChange/)