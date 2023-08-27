## Issue Type

Housekeeping

## Problem

Generally you want to avoid having user accounts with [super privileges](https://dev.mysql.com/doc/refman/8.0/en/privileges-provided.html#priv_super). These should be restricted to a small handful of carefully managed and rarely used accounts for administrative maintenance. 

There are some [reserved accounts](https://dev.mysql.com/doc/mysql-security-excerpt/8.0/en/reserved-accounts.html) which have the super privilege by default and are excluded from the check.

## Remediation

### Migrate

Most operations can be done by user accounts without super permission. Identify which privileges an account actually needs and add those while removing the super privilege. There is a [handy guide](https://dev.mysql.com/doc/refman/8.0/en/privileges-provided.html#dynamic-privileges-migration-from-super) on the MySQL website for this.

## External Resources

* [MySQL ALTER USER](https://dev.mysql.com/doc/refman/8.0/en/alter-user.html)
* [MySQL Reserved Accounts](https://dev.mysql.com/doc/mysql-security-excerpt/8.0/en/reserved-accounts.html)
* [Dynamic Privileges Migration from Super Guide](https://dev.mysql.com/doc/refman/8.0/en/privileges-provided.html#dynamic-privileges-migration-from-super)