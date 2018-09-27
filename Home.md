# oauth2-authentication-server使用说明
本项目采用spring boot，需要环境为jdk1.8以上版本才可运行。
项目需要数据库mysql、redis，请先安装。

项目可配置多环境，对应不同环境只需要新建不同的application-dev.yml，application-qa.yml，application-prod.yml
文件即可，每个文件里的配置自行修改不同的环境。
在部署的时候通过maven指定运行参数：-Pdev、-Pqa、-Pprod即可，开发环境为默认运行环境。

## 1. 安装环境
### 1.1 安装jdk1.8
自行安装

### 1.2 克隆代码

git clone https://github.com/qianhongtang/oauth2-authentication-server.git

### 1.3 修改配置
开发环境配置文件:application-dev.yml
修改mysql和redis的连接配置

### 1.3 执行数据库
进入数据库
在项目的src/main/resource/db有两个sql文件。
* 第一步执行：schema.sql
* 第二步执行: data.sql

## 2. 启动
### 2.1 IDE环境启动
运行spring boot启动文件即可
> 文件路径：src/main/java/com/wisdontech/oauth/OauthAuthorizeServerApplication.java

### 2.2 Maven部署启动
#### 2.2.1 编译打包
* 进入项目文件夹
* mvn clean package -Dmaven.test.skip=true -Pdev
#### 2.2.2 启动系统
* 方式一：java -jar target/oauth2-authentication-server-0.0.1-SNAPSHOT.jar
* 方式二：target/oauth2-authentication-server-0.0.1-SNAPSHOT.jar start
> -P参数自行设定

还可将项目注册为Linux服务运行：
* sudo ln -s jar包路径 /etc/init.d/服务名
* sudo service 服务名 start|stop

### 2.3 Maven Spring Boot项目方式启动
mvn spring-boot:run

## 3. 访问系统
### 3.1 Session方式访问
* 登陆：http://localhost:8080/login
* 访问资源：http://localhost:8080/swagger-ui.html
访问接口可以直接通过swagger进行开发测试。

说明：该方式主要是用户自己授权三方系统时使用较多

### 3.2 Token访问

如果是内部系统，且有用户名密码的情况下，使用用户名密码的方式获取token
如果是内部系统，且没有用户名密码的情况下，通过客户端模式获取token

#### 3.2.1 客户端模式
GET请求获取Token：
http://localhost:8080/oauth/token?grant_type=client_credentials&scope=select&client_id=client&client_secret=123456

#### 3.2.2 密码模式
GET请求获取Token：
http://localhost:8080/oauth/token?username=admin&password=123456&grant_type=password&scope=select&client_id=client&client_secret=123456

#### 3.2.3 授权码模式
* 第一步获取code：
http://localhost:8080/oauth/authorize?client_id=client&response_type=code&redirect_uri=http://localhost:8080/swagger-ui.html

* 第二步获取POST请求获取Token：
url：http://client:123456@localhost:8080/oauth/token
body：{
    grant_type: authorization_code,
    code:   jbcY40,
    redirect_uri: http://localhost:8080/swagger-ui.html
}
> code的值为上面获取的值

> redirect_uri为获取token后跳转的路径。

#### 3.2.4 访问系统
通过上面的步骤获取到token后，携带token就可访问系统：
* 通过用户名查询：http://localhost:8080/user/admin?access_token=9890c74f-93d8-44dc-a04b-655b7929b7a6
