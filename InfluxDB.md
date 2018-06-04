1. influxd -config -influxdb.conf

1. authentication_and_authorization

https://docs.influxdata.com/influxdb/v1.5/query_language/authentication_and_authorization/#set-up-authentication

1. user-types-and-privileges

Database management:
* CREATE DATABASE, and DROP DATABASE
* DROP SERIES and DROP MEASUREMENT
* CREATE RETENTION POLICY, ALTER RETENTION POLICY, and DROP RETENTION POLICY
* CREATE CONTINUOUS QUERY and DROP CONTINUOUS QUERY

User management:
* Admin user management:
        CREATE USER, GRANT ALL PRIVILEGES, REVOKE ALL PRIVILEGES, and SHOW USERS
* Non-admin user management:
        CREATE USER, GRANT [READ,WRITE,ALL], REVOKE [READ,WRITE,ALL], and SHOW GRANTS
* General user management:
        SET PASSWORD and DROP USER

* READ, WRITE, and ALL privileges are controlled per user per database. A new non-admin user has no access to any database until they are specifically granted privileges to a database by an admin user. Non-admin users can SHOW the databases on which they have READ and/or WRITE permissions

* Admin user management
1. CREATE USER admin WITH PASSWORD 'password' WITH ALL PRIVILEGES
1. SHOW USERS
1. GRANT ALL PRIVILEGES TO <username>
1. REVOKE ALL PRIVILEGES FROM <username>

* Non-admin user management
1. CREATE USER <username> WITH PASSWORD 'password'
1. GRANT [READ,WRITE,ALL] ON <database_name> TO <username>
1. REVOKE [READ,WRITE,ALL] ON <database_name> FROM <username>
1. SHOW GRANTS FOR <user_name>

* SET PASSWORD FOR <username> = 'password'
