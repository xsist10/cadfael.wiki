
## Issue Type

Operational

## Problem

While the account identified exists on the server, it has not been used to access the database since the last time the server was restarted.

If that was a while ago, it is very likely that the account is no longer in use or is only used manually for very specific, non-frequent purposes.

## Remediation

Following the [principle of least privilege](https://en.wikipedia.org/wiki/Principle_of_least_privilege), the best solution in most cases is to remove the user account.

```sql
DROP USER IF EXISTS `<username>`@`<host>`;
```

## Considerations

This only takes into consideration accounts that have connected since the server restarted. If your server has only been running for a few days it might cover accounts that only do weekly or monthly queries.

Depending on the user case for the database, user accounts can accrue over time. It's generally a good idea to purge old users frequently (like when someone leaves the organisation).

It's also a good idea to keep track of accounts that are infrequently used but are still required (like administrative access, back-up & recovery and ad-hoc queries) to avoid accidentally purging those.

## External Resources

* [DROP USER](https://dev.mysql.com/doc/refman/8.0/en/drop-user.html)