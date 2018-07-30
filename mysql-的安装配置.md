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