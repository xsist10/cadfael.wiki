## Issue Type

Operational

## Problem

> Passwords that use the pre-4.1 hashing method (`mysql_old_password`) are less secure than passwords that use the native password hashing method and should be avoided. Pre-4.1 passwords are deprecated and support for them (including the `mysql_old_password` plugin) was removed in MySQL 5.7.5.

[MySQL 5.7 Old Native Pluggable Authentication](https://dev.mysql.com/doc/refman/5.7/en/old-native-pluggable-authentication.html)

## Remediation

There are a number of suggested ways to address this but the most secure option is to set a new password for the user and manually communicate it to the user.

```sql
ALTER USER 'user'@'localhost' IDENTIFIED WITH mysql_native_password BY 'new_password';
```

You can also ensure they set a new password on first time authentication by passing in `PASSWORD EXPIRE` as well (this requires them to set a new password on the first time they authenticate.

```sql
ALTER USER 'user'@'localhost' IDENTIFIED WITH mysql_native_password BY 'new_temporary_password' PASSWORD EXPIRE;
```

## External Resources

* [Updating Old Authentication Protocol Passwords](https://dev.mysql.com/doc/workbench/en/wb-mysql-connections-secure-auth.html)
* [Account Upgrades](https://dev.mysql.com/doc/refman/5.7/en/account-upgrades.html)
* [System Variables: secure auth](https://dev.mysql.com/doc/refman/5.7/en/server-system-variables.html#sysvar_secure_auth)
* [`caching_sha2_pluggable` for MySQL 8.0+](https://dev.mysql.com/doc/refman/8.0/en/caching-sha2-pluggable-authentication.html)
