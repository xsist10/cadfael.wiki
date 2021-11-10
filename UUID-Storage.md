## Issue Type

Design

## Problem

UUID values should be stored in `BINARY(16)` fields to avoid wasted space.

## Remediation

1. Create a new column to store the UUID value in:

```sql
ALTER TABLE t1 ADD COLUMN new_uuid_field BINARY(16);
```

2. Set the value using the original field:

```sql
UPDATE TABLE t1 SET new_uuid_field = UUID_TO_BIN(old_uuid_field);
```

3. Rename / drop the the original field and swap in the new field one all code changes are made:

```sql
ALTER TABLE t1 DROP COLUMN old_uuid_field;
ALTER TABLE t1 RENAME COLUMN new_uuid_field old_uuid_field;
```

You can still select the value from the database in string form using the `BIN_TO_UUID` function:

```sql
SELECT BIN_TO_UUID(uuid_field) FROM t1;
```

## Considerations

## External Resources

* [Store UUID in Optimized Way](https://www.percona.com/blog/2014/12/19/store-uuid-optimized-way/)
* [MySQL 8.0 UUID Support](https://mysqlserverteam.com/mysql-8-0-uuid-support/)
* [MySQL 8.0 UUID_TO_BIN and BIN_TO_UUID functions](https://dev.mysql.com/doc/refman/8.0/en/miscellaneous-functions.html)