## 1) mysql install on Mac
    https://dev.mysql.com/doc/refman/5.7/en/osx-installation.html
     

    A temporary password is generated for root@localhost: k:ds=ay;76sH If you lose this password, please consult the section How to Reset the Root Password in the MySQL reference manual.
    安装完成之后，需要重置root的密码
    alter user 'root'@'localhost' identified by '<password>';

## 2) mysql 5.7.17 winx64的安装配置

1. 下载mysql-5.7.17-winx64解压版本：http://dev.mysql.com/downloads/mysql/
解压到安装目录，如：D:\mysql-5.7.17-winx64

1. https://dev.mysql.com/downloads/workbench/

1. 设置环境变量
操作如下：
1）我的电脑->属性->高级系统设置->环境变量
点击系统变量下的新建按钮
输入变量名：MYSQL_HOME 输入变量值：D:\mysql-5.7.17-winx64
2）选择系统变量中的Path
点击编辑按钮
在变量值中添加变量值：%MYSQL_HOME%\bin;

1. 复制my-default.ini，重命名为my.ini,放到bin目录下，修改my.ini文件
[client]
port=3306
default-character-set=utf8
[mysqld]
port=3306
character_set_server=utf8
basedir=%MYSQL_HOME%
datadir=%MYSQL_HOME%\data
[WinMySQLAdmin]
%MYSQL_HOME%\bin\mysqld.exe
1. 将mysql注册为windows系统服务
1）以管理员身份运行cmd,从控制台进入到MySQL解压目录下的 bin 目录下：
2）输入服务安装命令：
mysqld.exe -install
安装成功后会提示服务安装成功。

1. 新建data文件夹
MySQL数据库在升级到5.7版本后，和之前的版本有些不一样，没有data文件夹。
安装好MySQL5.7后，打开cmd命令窗口，并且进入到MySQL安装目录中的bin目录，
输入如下命令回车即可： mysqld --initialize-insecure --user=mysql
执行完上面命令后，MySQL会自建一个data文件夹，并且建好默认数据库。

1. 启动mysql服务
运行cmd,从控制台进入到mysql解压目录下的 bin 目录下：
输入：net start mysql

1. 修改 root 账号的密码
刚安装完成时root账号默认密码为空，此时可以将密码修改为指定的密码。如：111222
D:\mysql-5.7.17-winx64\bin>mysql –u root -p
mysql>show databases;
mysql>use mysql;
mysql>update user set authentication_string =password("111222") where user="root";
mysql>flush privileges;
mysql>quit

1. 修改my.ini文件，在[mysqld]下加入如下命令：skip-grant-tables，然后重启mysql服务

1. 编辑my.ini文件删掉skip-grant-tables 这一行，然后重启mysql，否则mysql仍能免密码登录

1. create database and user grant PRIVILEGES 
* create database hsdata；
* CREATE USER 'hsbackend'@'localhost' IDENTIFIED BY '*********';
* GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,DROP ON hsdata.* TO 'hsbackend'@'localhost';

* ALL PRIVILEGES- as we saw previously, this would allow a MySQL user full access to a designated database (or if no database is selected, global access across the system)
* CREATE- allows them to create new tables or databases
* DROP- allows them to them to delete tables or databases
* DELETE- allows them to delete rows from tables
* INSERT- allows them to insert rows into tables
* SELECT- allows them to use the SELECT command to read through databases
* UPDATE- allow them to update table rows
* GRANT OPTION- allows them to grant or remove other users' privileges

* mysql> CREATE USER 'custom'@'localhost' IDENTIFIED BY 'password';
* mysql> GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,DROP ON bankaccount.* TO 'custom'@'localhost';
* mysql> CREATE USER 'custom'@'host47.example.com' IDENTIFIED BY 'password';
* mysql> GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,DROP ON expenses.* TO 'custom'@'host47.example.com';
* mysql> CREATE USER 'custom'@'%.example.com' IDENTIFIED BY 'password';
* mysql> GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,DROP ON customer.* TO 'custom'@'%.example.com';

## 3) mysql 5.7.17 winx64的log配置
mysql 日志包括：错误日志，二进制日志，通用查询日志，慢日志等
一：通用查询日志：
记录建立的客户端连接和执行的语句
1）show variables like '%verision%'; 显示数据库版本号，存储引擎等信息
mysql> show variables like '%version%';
+-------------------------+------------------------------+
| Variable_name | Value |
+-------------------------+------------------------------+
| innodb_version | 5.7.18 |
| protocol_version | 10 |
| slave_type_conversions | |
| tls_version | TLSv1,TLSv1.1 |
| version | 5.7.18-log |
| version_comment | MySQL Community Server (GPL) |
| version_compile_machine | x86_64 |
| version_compile_os | Win64 |
+-------------------------+------------------------------+
8 rows in set, 1 warning (0.04 sec)

2)查看当前的通用日志是否开启
show variables like '%general%';
mysql> show variables like '%general%';
+------------------+--------------------+
| Variable_name | Value |
+------------------+--------------------+
| general_log | OFF |
| general_log_file | PC201608171713.log |
+------------------+--------------------+
2 rows in set, 1 warning (0.00 sec)
开启通用日志查询： set global general_log = on;
关闭通用日志查询：set global general_log = off;

3)查看当前慢文件的格式
show variables like '%log_output%';
mysql> show variables like 'log_output';
+---------------+-------+
| Variable_name | Value |
+---------------+-------+
| log_output | FILE |
+---------------+-------+
1 row in set, 1 warning (0.00 sec)
当前慢文件格式为file ，存储在数据库的数据文件中的hostname.log
可以是table格式，存储在数据库的数据文件中的mysql.general_log
设置通用日志输出为表方式：
set global log_output = 'file';
设置通用日志输出为表和文件方式：
set global log_output = 'file,table';

二：慢查询日志：
记录所有执行时间超过long_query_time秒的所有查询或者不适用索引的查询
默认情况下，MySQL不开启慢查询日志，long_query_time的默认值为10，即运行时间超过10s的语句是慢查询语句。
一般来说，慢查询发生在大表中，且查询的字段没有建立索引，此时，要匹配查询的字段会对全表进行扫描，耗时查long_query_time表
查看当前慢查询日志的开启情况：
show variables like '%query%';
mysql> show variables like '%quer%';
+----------------------------------------+-------------------------+
| Variable_name | Value |
+----------------------------------------+-------------------------+
| binlog_rows_query_log_events | OFF |
| ft_query_expansion_limit | 20 |
| have_query_cache | YES |
| log_queries_not_using_indexes | OFF |
| log_throttle_queries_not_using_indexes | 0 |
| long_query_time | 10.000000 |
| query_alloc_block_size | 8192 |
| query_cache_limit | 1048576 |
| query_cache_min_res_unit | 4096 |
| query_cache_size | 0 |
| query_cache_type | OFF |
| query_cache_wlock_invalidate | OFF |
| query_prealloc_size | 8192 |
| slow_query_log | ON |
| slow_query_log_file | PC201608171713-slow.log |
+----------------------------------------+-------------------------+
15 rows in set, 1 warning (0.00 sec)

其中：
1）slow_query_log 的值为ON 为开启慢查询日志，off表示关闭慢查询日志
2） slow_query_log_file 的值是记录的慢查询日志到文件中（默认为主机 名.log）
3）long_query_time 指定了慢查询的阈值，即执行语句的时间若超过这个值则为慢查询语句
4）log_queries_not_using_indexes 如果该值是ON，则会记录所有没有利用索引来进行查询的语句，前提是slow_query_log 的值也是ON,否则，不会奏效
查询当前慢查询的语句个数：
show global status like '%slow%';
可以通过查询语句查看慢查询的语句：
select * from mysql.slow_log;
三：错误日志
    一：通用查询日志：
    记录建立的客户端连接和执行的语句
    1）show variables like '%verision%'; 显示数据库版本号，存储引擎等信息
    mysql> show variables like '%version%';
    +-------------------------+------------------------------+
    | Variable_name | Value |
    +-------------------------+------------------------------+
    | innodb_version | 5.7.18 |
    | protocol_version | 10 |
    | slave_type_conversions | |
    | tls_version | TLSv1,TLSv1.1 |
    | version | 5.7.18-log |
    | version_comment | MySQL Community Server (GPL) |
    | version_compile_machine | x86_64 |
    | version_compile_os | Win64 |
    +-------------------------+------------------------------+
    8 rows in set, 1 warning (0.04 sec)
    
    2)查看当前的通用日志是否开启
    show variables like '%general%';
    mysql> show variables like '%general%';
    +------------------+--------------------+
    | Variable_name | Value |
    +------------------+--------------------+
    | general_log | OFF |
    | general_log_file | PC201608171713.log |
    +------------------+--------------------+
    2 rows in set, 1 warning (0.00 sec)
    开启通用日志查询： set global general_log = on;
    关闭通用日志查询：set global general_log = off;
    
    3)查看当前慢文件的格式
    show variables like '%log_output%';
    mysql> show variables like 'log_output';
    +---------------+-------+
    | Variable_name | Value |
    +---------------+-------+
    | log_output | FILE |
    +---------------+-------+
    1 row in set, 1 warning (0.00 sec)
    当前慢文件格式为file ，存储在数据库的数据文件中的hostname.log
    可以是table格式，存储在数据库的数据文件中的mysql.general_log
    设置通用日志输出为表方式：
    set global log_output = 'file';
    设置通用日志输出为表和文件方式：
    set global log_output = 'file,table';
    
    二：慢查询日志：
    记录所有执行时间超过long_query_time秒的所有查询或者不适用索引的查询
    默认情况下，MySQL不开启慢查询日志，long_query_time的默认值为10，即运行时间超过10s的语句是慢查询语句。
    一般来说，慢查询发生在大表中，且查询的字段没有建立索引，此时，要匹配查询的字段会对全表进行扫描，耗时查long_query_time表
    查看当前慢查询日志的开启情况：
    show variables like '%query%';
    mysql> show variables like '%quer%';
    +----------------------------------------+-------------------------+
    | Variable_name | Value |
    +----------------------------------------+-------------------------+
    | binlog_rows_query_log_events | OFF |
    | ft_query_expansion_limit | 20 |
    | have_query_cache | YES |
    | log_queries_not_using_indexes | OFF |
    | log_throttle_queries_not_using_indexes | 0 |
    | long_query_time | 10.000000 |
    | query_alloc_block_size | 8192 |
    | query_cache_limit | 1048576 |
    | query_cache_min_res_unit | 4096 |
    | query_cache_size | 0 |
    | query_cache_type | OFF |
    | query_cache_wlock_invalidate | OFF |
    | query_prealloc_size | 8192 |
    | slow_query_log | ON |
    | slow_query_log_file | PC201608171713-slow.log |
    +----------------------------------------+-------------------------+
    15 rows in set, 1 warning (0.00 sec)
    
    其中：
    1）slow_query_log 的值为ON 为开启慢查询日志，off表示关闭慢查询日志
    2） slow_query_log_file 的值是记录的慢查询日志到文件中（默认为主机 名.log）
    3）long_query_time 指定了慢查询的阈值，即执行语句的时间若超过这个值则为慢查询语句
    4）log_queries_not_using_indexes 如果该值是ON，则会记录所有没有利用索引来进行查询的语句，前提是slow_query_log 的值也是ON,否则，不会奏效
    查询当前慢查询的语句个数：
    show global status like '%slow%';
    可以通过查询语句查看慢查询的语句：
    select * from mysql.slow_log;
    三：错误日志
    MySQL错误日志世纪路MySQL运行过程中较为严重的警告和错误信息，以及MySQL每次启动和关闭的详细信息。错误日志的命名通常为服务器主机名.err
    查看错误日志的详细信息：
    show variables like '%log_err%';
    mysql> show variables like '%log_error%';
    +---------------------+----------------------+
    | Variable_name | Value |
    +---------------------+----------------------+
    | binlog_error_action | ABORT_SERVER |
    | log_error | .\PC201608171713.err |
    | log_error_verbosity | 3 |
    +---------------------+----------------------+
    3 rows in set, 1 warning (0.00 sec)
    错误日志归档，备份错误日志
    shell>mv host_name.err host_name.err-old
    shell> mysqladmin -u root -p flush-logs
    ahell>mv host_name.err-old back-directory
    
    四：二进制日志
    包含了所有更新了的数据或者潜在更新了的数据，
    包含关于每个更新数据库的语句的执行时间信息
    目的：
    尽可能将数据库恢复到是巨酷故障点，因为二进制日志包含备份后进行的所有更新，用于在主复制服务器上记录所有将发生送给从服务器的语句
    删除所有二进制文件：
    reset master
    删除部分二进制文件：
    purge master logs
    查看是否启用二进制日志：
    show variables like '%log_bin%';
    查看所有的二进制参数
    show variables like '%binlog%';
    查看文件的位置
    show variables like '%datadir%';

