## Issue Type

Operational

## Problem

An expensive column (like strings, `blob` or `json`) with very [low cardinality](Low-Cardinality) means that you're spending a lot of storage space on fields that are only a few potential options.

An example of this is the following `user` table:

```sql
CREATE TABLE user (
    id INT NOT NULL AUTO_INCREMENT,
    username VARCHAR(255) NOT NULL,
    type VARCHAR(14) NOT NULL,
    status VARCHAR(12) NOT NULL,
    UNIQUE KEY (username),
    PRIMARY KEY (id)
);
```

| id | username | type               | status      |
|----|----------|--------------------|-------------|
|  1 | Alice    | Administrator      | Active      |
|  2 | Bob      | Paid Tier Customer | Active      |
|  3 | Charlie  | Free Tier Customer | Deactivated |
|  4 | Dan      | Paid Tier Customer | Active      |
|  5 | Eve      | Free Tier Customer | Active      |
|  6 | Frank    | Free Tier Customer | Deactivated |

You can see that there are only a few options for both `type` and `status` but each of these entries takes anything between 19 and 9 bytes each.

While this won't matter too much while your table is small, as the table grows this can add up to GB of extra storage space (as this affects both the size of the record as well as the size of any index this column is added to).

## Remediation

### Enum

You can change these fields to be an `enum` type to reduce the storage cost to [just 1 (or 2 bytes)](https://dev.mysql.com/doc/refman/8.0/en/storage-requirements.html) per row.


```sql
CREATE TABLE user (
    id INT NOT NULL AUTO_INCREMENT,
    username VARCHAR(255) NOT NULL,
    type ENUM('Administrator', 'Free Tier Customer', 'Paid Tier Customer') NOT NULL,
    status ENUM('Active', 'Deactivated') NOT NULL,
    UNIQUE KEY (username),
    PRIMARY KEY (id)
);
```

This can be done in place without losing data or refactoring of code although you will need to alter the table to add new options as you need them.

Additionally this constraint can help with data quality by preventing typos or other non-valid types entering your table.

When adding new `enum` options, you can avoid table rebuilds (and any downtime) by always ensuring the order of the `enum` and always appending the new option at the end of the list like this:

```sql
ALTER TABLE user MODIFY COLUMN type ENUM('Administrator', 'Free Tier Customer', 'Paid Tier Customer', '<new value here>');
```

### Normalization

You can [normalize](https://en.wikipedia.org/wiki/Database_normalization#Satisfying_3NF) the various options into their own table and use a reference key to reference them.

To do this we create a reference table for both the `type` and `status` field and then reference the PRIMARY KEY of that reference entry.

| id | username | type_id | status_id |
|----|----------|---------|-----------|
|  1 | Alice    |       1 |         1 |
|  2 | Bob      |       2 |         1 |
|  3 | Charlie  |       3 |         2 |
|  4 | Dan      |       2 |         1 |
|  5 | Eve      |       3 |         1 |
|  6 | Frank    |       3 |         2 |


| id | type               |
|----|--------------------|
|  1 | Administrator      |
|  2 | Paid Tier Customer |
|  3 | Free Tier Customer |


| id | status      |
|----|-------------|
|  1 | Active      |
|  2 | Deactivated |

The downside here is that you will need to manage more tables and any times you need to get the text value rather than the numeric one, you will need to perform a `JOIN` operation.

## External Resources

* https://dev.mysql.com/doc/refman/8.0/en/storage-requirements.html
* https://en.wikipedia.org/wiki/Database_normalization