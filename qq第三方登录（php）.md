### 官方文档列表
```
connect2.1              根目录
├─API                   API目录(核心目录)
├─doc                   文档说明
├─example               官方示例
├─install               官方一个简单的方便的应用配置文件
├─index.php             网页访问可进行相关配置
```
### SDK核心类和重要方法

1. 登录授权相关的三个主要类(Connect2.1/API/class/*.class.php)
    * Recorder.class.php[配置读写与session存取]
    * URL.class.php[基于CURL库的个get和post请求]
    * Oauth.class.php[OAuth相关URL动态拼接与token操作]
