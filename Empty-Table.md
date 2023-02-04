
## Issue Type

Housekeeping

## Problem

You have some empty tables. Maybe you should drop them?

## Remediation

```sql
# It is always a good idea to rename a table first, before dropping it.
# This way you can quickly rename it back if anything relied on it. 
RENAME TABLE t1 TO t1_to_be_dropped

# Wait a little while and then drop the table
DROP TABLE t1_to_be_dropped;
```

## Considerations

This check takes extra steps to identify if the table has been used before.
* Checks the auto increment offset is greater than the expected starting point.
* Checks if there is available free space (`DATA_FREE`) in the table (which means that this table has had rows added and deleted). 

Signs of usage could indicate that the tables is being used as a truncated queue.

## External Resources

* [MySQL 8.0 RENAME TABLE Statement](https://dev.mysql.com/doc/refman/8.0/en/rename-table.html)
* [MySQL 8.0 DROP TABLE Statement](https://dev.mysql.com/doc/refman/8.0/en/drop-table.html)
* [MySQL 8.0 INFORMATION_SCHEMA.TABLES.DATA_FREE](https://dev.mysql.com/doc/refman/8.0/en/information-schema-tables-table.html)