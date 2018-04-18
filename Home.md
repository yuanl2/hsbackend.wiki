Welcome to the hsbackend wiki!

1. Environment build

* install jdk 
[JDK 1.8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
and set path and JAVA_HOME Environment 

* install maven
[Maven 3.3.9](https://archive.apache.org/dist/maven/maven-3/3.3.9/)
and set MAVEN_HOMT and path

* install mysql
[mysql](https://dev.mysql.com/downloads/mysql/)
you can choose exe or zip.All is ok. After installation, you need to set path and configure and set user and password.

2. create database hsdata on mysql


3. maven build

cmd shell

`mvn -pl service\server -P remote -am clean package` will build war package
you can deploy the war package in the tomcat webapps dir

`mvn -pl service\server -P local -am clean package` will build jar package
you can start spring app by execute `java -jar ***.jar`

4. remote debug

On windows, start tomcat by "catalina jpda start"
the default parameters for jpda as "-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=8000"
you can modify the address value,eg. 18000
In eclipse/intellij, Run --> Edit configurations --> new Remote --> Configuration --> Settings --> modify Host and port
eg. port = 18000

Now you can debug in the eclipse/intellij.