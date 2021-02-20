有的时候，我们可能会将代码部署在内网中（此时不能直接访问到钉钉的API，只能通过代理访问钉钉），或者是其他的需要借助代理的情况。

那么我们在配置`DtConfigStorage`时配置代理信息，代理有两种代理方式：
反向代理
```java
// 反向代理
configStorage.setHttpProxyType(HttpProxyType.REVERSE.getCode());
configStorage.setHttpProxyServer();
```
正向代理
```java
configStorage.setHttpProxyType(HttpProxyType.FORWARD.getCode());
configStorage.setHttpProxyHost();
configStorage.setHttpProxyPort();
configStorage.setHttpProxyUsername();
configStorage.setHttpProxyPassword();
```
不论是哪种代理，只要配置了代理，那么请求都会经过代理服务。
