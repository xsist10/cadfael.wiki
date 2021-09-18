## Issue Type

Design

## Problem

In InnoDB tables, the PRIMARY KEY is appended to other indexes. If the PRIMARY KEY is big, other indexes will use more space.

For example, setting in the following table, the INDEX `idx_country` will not only need to store information about the `country` column, but also the `email` column.

```sql
CREATE TABLE tab1 (
    email VARCHAR(200),
    password CHAR(72),
    is_active BIT,
    country CHAR(2),
    INDEX idx_country (country),
    PRIMARY KEY (email)
);
```


## Remediation

Maybe turn your PRIMARY KEY into UNIQUE and add an auto_increment PRIMARY KEY.

```sql
ALTER TABLE `tab1`
    ADD COLUMN `id` INT NOT NULL AUTO_INCREMENT;
    MODIFY COLUMN `email` VARCHAR(200) UNIQUE
    DROP PRIMARY KEY,
    ADD PRIMARY KEY (id);
```

## Considerations

* Altering a large table can result in it locking up for an extended period of time.
  If you're unable to take the table offline to perform this operation, consider using a tool like [Online Schema Change](https://github.com/facebookincubator/OnlineSchemaChange/) to avoid downtime.

## External Resources

* [InnoDB Index Types](https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html)
* [Online Schema Change](https://github.com/facebookincubator/OnlineSchemaChange/)