## 用 masterha_check_status 检查 Manager 状态

MHA Manager 提供了一个命令行客户端 `masterha_check_status`,用来检查 Manager 是否正确监控了 MySQL 主库。示例:

```
    $ masterha_check_status --conf=/path/to/app1.cnf
    app1 (pid:8368) is running(0:PING_OK), master:host1
    $ echo $?
    0
```

当 MHA Manager 成功监控 MySQL 主库时,应该像上面那样返回状态码(退出码) 0。

所有状态码及说明如下:

| **状态码(退出码)** | **状态字符串** | **说明** |
|:---|:---|:---|
| 0 | PING_OK | 主库在运行,MHA Manager 在监控。主库状态:存活。 |
| 1 | --- | 发生了意外错误。例如,配置文件不存在。如果发生这个错误,检查参数是否有效。 |
| 2 | NOT_RUNNING | MHA Manager 没在运行。主库状态:未知。 |
| 3 | PARTIALLY_RUNNING | MHA Manager 主进程没在运行,但子进程在运行。这不应该发生,需要排查。主库状态:未知。 |
| 10 | INITIALIZING_MONITOR | MHA Manager 刚启动,正在初始化。等一会儿看状态如何变化。主库状态:未知。 |
| 20 | PING_FAILING | MHA Manager 检测到对主库的 ping 失败。主库状态:可能已宕。 |
| 21 | PING_FAILED | MHA Manager 检测到 a) 对主库 ping 连续失败三次,或 b) 准备开始主库故障切换。主库状态:可能已宕。 |
| 30 | RETRYING_MONITOR | MHA Manager 内部健康检查程序检测到 Manager 不可达主库,但再次检查后 MHA Manager 确认主库是存活的,目前正在等待重试。主库状态:很可能存活。 |
| 31 | CONFIG_ERROR | 存在一些配置问题,MHA Manager 无法监控目标主库。看日志获取详细信息。主库状态:未知。 |
| 32 | TIMESTAMP_OLD | MHA Manager 检测到对主库的 ping 正常,但状态文件很久没更新。检查 MHA Manager 自己是否挂住。主库状态:未知。 |
| 50 | FAILOVER_RUNNING | MHA Manager 确认主库宕机,正在执行故障切换。主库状态:已死。 |
| 51 | FAILOVER_ERROR | MHA Manager 确认主库宕机,正在执行故障切换,但在故障切换过程中失败。主库状态:已死。 |
