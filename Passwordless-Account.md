## Issue Type

Operational

## Problem

Accounts can be created without passwords. Whether a legacy issue or lax practices, it's always a good idea to ensure that access to your database is tightly controlled in most circumstances. This is especially bad when the account can used from outside of localhost.

## Remediation

Ideally you should set a password on any account missing on.

```sql
ALTER USER [account] IDENTIFIED BY '[new password]';
```

In practice you might need to first identify what the account is being used for to avoid system breakages. The [[Not Connecting]] check can help you identify if the account is actually being used at all.

## External Resources

* [MySQL ALTER USER](https://dev.mysql.com/doc/refman/8.0/en/alter-user.html)
* [Detect passwordless Accounts](https://github.com/xsist10/cadfael/issues/84)