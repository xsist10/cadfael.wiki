## Issue Type

Housekeeping

## Problem

Accounts can be locked to prevent use. This might be done for a number of reasons but it's always a good idea to check to see if they need to be removed or unlocked.

## Remediation

### Unlock

You can unlock an account by running the following command:

```sql
ALTER USER [account] ACCOUNT UNLOCK;
```

### Remove

You can remove an account by running the following command:

```sql
DROP USER [account];
```

## External Resources

* [MySQL ALTER USER](https://dev.mysql.com/doc/refman/8.0/en/alter-user.html)
* [MySQL DROP USER](https://dev.mysql.com/doc/refman/8.0/en/drop-user.html)