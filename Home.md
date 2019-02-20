Welcome to the disconf-web wiki!

##安装依赖软件###
安装Mysql
安装Tomcat
安装 zookeeeper 
安装 Redis 

修改的disconf-web项目不依赖nginx，没有前后端分离。maven项目可直接运行在tomcat上。

新建数据库，运行sql文件夹下的0-init_table.sql，1-init_data.sql文件。

修改配置文件包括：

	- jdbc-mysql.properties (数据库配置)
	- redis-config.properties (Redis配置)
	- zoo.properties (Zookeeper配置)
	- application.properties (应用配置）

都换成自己实际搭建对外开放的地址。