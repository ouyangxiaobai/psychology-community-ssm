# 心理服务系统

[99源码网首页](https://ym.maptoface.com/) · [GitHub](https://github.com/ouyangxiaobai/psychology-community-ssm) · [Gitee](https://gitee.com/asdfasdasdfe/psychology-community-ssm)

平台提供心理知识阅读、交流版块和在线答题。门户和管理端分别位于 WebRoot/e 与 WebRoot/admin，使用同一个 MySQL 数据源。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 服务门户

![服务门户](docs/1.png)

### 文章阅读

![文章阅读](docs/2.png)

### 内容分类浏览

![内容分类浏览](docs/3.png)

### 后台登录

![后台登录](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 24 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE psycommun CHARACTER SET utf8mb4;
USE psycommun;
SOURCE schema.sql;
~~~

## 部署应用

在 [数据库属性](conf/db.properties) 填写本地账号。将 src 和 conf 加入类路径，WebRoot 设为 Web 根目录。管理端从 `/psychological/admin/login.jsp` 进入。 新增教师账号使用随机初始口令，需在本地重设后才能登录。

建议使用隔离的 JDK 8、Tomcat 8.5 和 MySQL 5.7 环境。按文末清单补齐有权使用的依赖，将业务依赖放入 WEB-INF/lib。Servlet 和 JSP API 由容器提供。

若 Tomcat 使用 8080 端口，部署上下文设为 `/psychological`，访问 `http://localhost:8080/psychological/`。请勿将本机数据库口令提交到仓库。

## 功能检查

使用虚构账号发布一篇测试文章，核对门户分类和文章详情。答题模块可检查 ceshiti、dajuan、dajuanitem 之间的关联。请勿输入真实咨询记录。

## 原工程依赖清单

下列文件名从原工程提取，仅用于定位依赖，不包含二进制文件。旧工程可能同时保留同一组件的多个版本，部署前请核对兼容性。

~~~text
c3p0-0.9.5.2.jar
com.springsource.net.sf.cglib-2.2.0.jar
com.springsource.org.aopalliance-1.0.0.jar
com.springsource.org.aspectj.weaver-1.6.8.RELEASE.jar
commons-dbcp2-2.4.0.jar
commons-dbutils-1.7.jar
commons-fileupload-1.2.1.jar
commons-io-1.3.2.jar
commons-logging-1.1.3.jar
commons-pool2-2.4.3.jar
jcommon-1.0.13.jar
jfreechart-1.0.10.jar
json-lib-2.2.1-jdk15.jar
json_simple-1.1.jar
jsqlparser-0.9.5.jar
junit-4.9.jar
log4j-1.2.17.jar
mchange-commons-java-0.2.12.jar
mybatis-3.4.6.jar
mybatis-spring-1.3.2.jar
mysql-connector-java-5.1.37-bin.jar
pagehelper-5.1.7.jar
persistence-api-1.0.jar
simple-dev1.01.jar
spring-aop-4.0.0.RELEASE.jar
spring-aspects-4.0.0.RELEASE.jar
spring-beans-4.0.0.RELEASE.jar
spring-context-4.0.0.RELEASE.jar
spring-core-4.0.0.RELEASE.jar
spring-expression-4.0.0.RELEASE.jar
spring-jdbc-4.0.0.RELEASE.jar
spring-orm-4.0.0.RELEASE.jar
spring-tx-4.0.0.RELEASE.jar
spring-web-4.0.0.RELEASE.jar
spring-webmvc-4.0.0.RELEASE.jar
taglibs-standard-impl-1.2.1.jar
taglibs-standard-spec-1.2.1.jar
~~~

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
