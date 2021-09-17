
## Issue Type

Operational

## Problem

The cardinality of an index has a large impact of whether it gets used or not in a query and it's effectiveness.

If you have a large table with a column that contains only 2 possible values, creating an index on that column isn't going to be particularly effective and may be little better than a full table scan.

You can check the cardinality of a column with:

```sql
SELECT CARDINALITY FROM INFORMATION_SCHEMA.STATISTICS WHERE TABLE_SCHEMA="<schema>" AND TABLE_NAME="<table>" AND COLUMN_NAME="<column>";
```

## Remediation

There are a number of remediation you can try depending on how you're using the table.

Create compound indexes that put high cardinality columns first (if you often query on multiple columns):

```sql
ALTER TABLE tab1 DROP INDEX low_cardinality_index;
ALTER TABLE tab1 ADD INDEX high_cardinalityr_index (high_cardinality_column, low_cardinality_column);
```

## External Resources

* [MySQL SHOW INDEX Documentation](https://dev.mysql.com/doc/refman/8.0/en/show-index.html)
* [MySQL INFORMATION_SCHEMA.STATISTICS table](https://dev.mysql.com/doc/mysql-infoschema-excerpt/5.6/en/information-schema-statistics-table.html)