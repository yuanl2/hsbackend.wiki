1. 关闭正在运行的MySQL服务。
1. 打开DOS窗口，转到mysql\bin目录。
1. 输入mysqld --skip-grant-tables 回车。 --skip-grant-tables 的意思是启动MySQL服务的时候跳过权限表认证。
1. 再开一个DOS窗口（因为刚才那个DOS窗口已经不能动了），输入mysql回车，如果成功，将出现MySQL提示符 >。
1. 连接权限数据库： use mysql; 。
1. 改密码：update user set authentication_string=password('root') where user='root';（别忘了最后加分号） 。
1. 刷新权限（必须步骤）：flush privileges;　
1. 退出  quit。
1. 重启mysql服务，使用用户名root和刚才设置的新密码root登录就ok了；