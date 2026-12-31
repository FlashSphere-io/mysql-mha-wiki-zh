# 监控多个应用

你可能想从单台 Manager 服务器监控多对(主库 + 从库)。这很简单。只需要为应用 2 创建新的配置文件,然后通过设置 `--conf=(另一个配置文件)` 启动 `masterha_manager` 即可。

```
    # masterha_manager --conf=/etc/conf/masterha/app1.cnf
    # masterha_manager --conf=/etc/conf/masterha/app2.cnf
```

如果 app1 和 app2 之间有一些相同的参数,推荐在全局配置文件里设置这些参数。详见 [Configuration](Configuration.md) 一节。
