## 1) install influxdb on mac

    brew update
    brew install influxdb
    ln -sfv /usr/local/opt/influxdb/*.plist ~/Library/LaunchAgents

    #配置文件在/etc/influxdb/influxdb.conf ，如果没有就将/usr/local/etc/influxdb.conf 拷一个过去
    配置缓存：cache-max-memory-size

    #启动服务
    launchctl load ~/Library/LaunchAgents/homebrew.mxcl.influxdb.plist

    #停止服务
    launchctl unload ~/Library/LaunchAgents/homebrew.mxcl.influxdb.plist

    #前台启动
    influxd -config /usr/local/etc/influxdb.conf

    查看influxdb运行配置
    influxd config

## 2) authentication_and_authorization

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

## 3) config database and user

    create database metrics
    
    CREATE USER admin WITH PASSWORD 'GB5vesBts' WITH ALL PRIVILEGES
  
    influx -precision rfc3339 -username admin -password <password>

    CREATE USER hsuser WITH PASSWORD 'qazwssx123'

    GRANT ALL ON metrics TO hsuser
    
    SHOW GRANTS FOR hsuser