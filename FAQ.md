Well, here was the most tiring things in this project that I collected into the FAQ. (Or 花Q?)

## 1. 微信大坑

### 1.1 框架集成问题

FastBootWeiXin框架初步使用，一开始不知道怎么下手……

集成FastBootWeiXin的Web应用可单独使用SpringMVC注释写自己的Controller，不使用到WxController就不会影响到微信端的控制器，避免使用/wx和后面的OAuth2.0网页授权冲突就行

### 1.2 测试号配置问题

一开始完全不知道怎么下手，求[HikariShine](https://github.com/HikariShine)手把手教的配置……现在整理了[配置教程](https://github.com/LauItachi/WeChatPlatformApplication/wiki/How-to-use#%E5%BE%AE%E4%BF%A1%E5%8F%B7%E9%85%8D%E7%BD%AE%E6%B5%8B%E8%AF%95%E5%8F%B7)，把测试号管理页面和Web项目.properties配置文件对应好就可以

### 1.3 认证问题

不认证不能通过接口配置微信菜单

不认证不认可外链安全性(易出现不给用POST请求等大坑)

不认证不显示通过手机端微信打开的微信页面input元素

淦！平均一个问题耗两天人生……

#### 1.3.1 订阅号配置

### 1.4 安全性验证问题

POST请求会被微信服务器自动转换成GET请求；不使用域名会有安全性验证

## 2. 前端大坑

### 2.1 微信公众平台界面

### 2.2 微信页面

### 2.3 与后端交互

期初使用Form提交表单，实现功能

后期改用Ajax提交表单并接受反馈

## 3. 后端大坑

### 3.1 框架集成

#### 3.1.1 SpringSecurity巨坑

##### 3.1.1.1 资源拦截

##### 3.1.1.2 package重构

#### 3.1.2 Dao VS Repository

#### 3.1.3 分页实现

### 3.2 实现逻辑重构

学号绑定功能由于不能通过动态修改微信菜单，则只能通过页面重定向完成

### 3.3 报错被吞

## 4. 服务器大坑

### 安全组配置

### 远程连接

### 环境搭建

### 部署运行

### 远程调试

### 域名备案……心态炸裂

## 5. 查错

出现问题了？就得开始查错，查错入手角度刁钻，可能会有很多入口，下面展示本次项目开发过程中用到的一些方法

### 5.1 学会看日志

### 5.2 代码管理

### 5.3 学会调试

### 5.4 善用浏览器的开发者工具

### 5.5 实在不行说不定还得抓包

