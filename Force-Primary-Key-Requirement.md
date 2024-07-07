## Issue Type

Operational

## Problem

You are running MySQL 8.0.13+ ([changelog](https://dev.mysql.com/doc/mysqld-version-reference/en/optvar-changes-8-0.html)) without the `sql_require_primary_key` variable enabled.

Every table [[must have a Primary Key|Must Have Primary Key]], so it's better to enforce this at the database level.

## Remediation

You can either change the variable at runtime

```mysql
SET GLOBAL sql_require_primary_key=ON
```

Or you can change the variable at startup by modifying your `my.cnf` configuration

```
[mysqld]
sql_require_primary_key=ON
```

## External Resources

* [MySQL Variables](https://dev.mysql.com/doc/mysqld-version-reference/en/options-variables.html)
* [Option files](https://dev.mysql.com/doc/refman/8.0/en/option-files.html)
* [Using system variables](https://dev.mysql.com/doc/refman/8.0/en/using-system-variables.html)
* [Why Tables need a Primary Key in MariaDB and MySQL](https://vettabase.com/blog/why-tables-need-a-primary-key-in-mariadb-and-mysql/)