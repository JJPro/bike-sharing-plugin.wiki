## Deployment Note
1. `SET GLOBAL local_infile = ON;` with root in mysql/mariadb
2. enable `mysqli.allow_local_infile` from php.ini file located in `/etc/php/.../cli/php.ini` and `/etc/php/.../fpm/php.ini`