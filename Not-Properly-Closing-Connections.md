## Issue Type

Operational

## Problem

Sometimes applications don't properly close their connections to the database which could lead to the pool of available connections being exhausted even when not all of them are being actively used. This could lead to random applications that depend on your database failing.

## Remediation

Identify which applications are using the user accounts that are identified and reach out to the maintainers to address this issued.

The following query is a quick way to collect this information if you need to run it manually:
```sql
SELECT
    ess.user,
    ess.host
FROM performance_schema.events_statements_summary_by_account_by_event_name ess
JOIN performance_schema.accounts a ON (ess.user = a.user AND ess.host = a.host)
WHERE ess.event_name = 'statement/com/quit'
    AND (a.total_connections - a.current_connections) > ess.count_star
```

If the maintainers are unable to fix this problem, then an alternative option is to increase the [maximum connection system variable](https://dev.mysql.com/doc/refman/8.0/en/server-system-variables.html#sysvar_max_connections) to account for the additional dead connections.

## External Resources

* [MySQL System Variables - Max Connections](https://dev.mysql.com/doc/refman/8.0/en/server-system-variables.html#sysvar_max_connections)
* [MySQL Reference: Too Many Connections](https://dev.mysql.com/doc/refman/8.0/en/too-many-connections.html)