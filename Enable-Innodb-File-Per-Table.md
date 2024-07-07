## Issue Type

Operational

## Problem

You are running MySQL 8.0.13+ ([changelog](https://dev.mysql.com/doc/mysqld-version-reference/en/optvar-changes-8-0.html)) without the `innodb_file_per_table` variable enabled.

Not setting this can mean, especially for larger databases, that you could end up with a tables file exceeding what the operating system can manage. A file per table can also allow you to split it across devices if storage constraints become an issue. Additionally there are various write performance related disadvantaged of using a single file (depending on operating system/configurations).

There are a number of documented [advantages and disadvantages](https://dev.mysql.com/doc/refman/8.4/en/innodb-file-per-table-tablespaces.html) for enabling this feature.

The recommendation is to enable it.

## Remediation

You can either change the variable at runtime

```mysql
SET innodb_file_per_table=ON
```

Or you can change the variable at startup by modifying your `my.cnf` configuration

```
[mysqld]
innodb_file_per_table=ON
```

## External Resources

* [File-Per-Table Tablespaces](https://dev.mysql.com/doc/refman/8.4/en/innodb-file-per-table-tablespaces.html)
* [MySQL Variables](https://dev.mysql.com/doc/mysqld-version-reference/en/options-variables.html)
* [Option files](https://dev.mysql.com/doc/refman/8.0/en/option-files.html)
* [Using system variables](https://dev.mysql.com/doc/refman/8.0/en/using-system-variables.html)
