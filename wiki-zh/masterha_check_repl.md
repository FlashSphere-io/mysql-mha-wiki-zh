## 用 masterha_check_repl 检查 MySQL 复制健康

示例:

```
    manager_host$ masterha_check_repl --conf=/etc/app1.cnf
    ...
    MySQL Replication Health is OK.
```

`masterha_check_repl` 连接到配置文件中定义的所有 MySQL 服务器,然后检查复制是否正常工作。

这个命令与 `masterha_manager` 不冲突。你可以在 `masterha_manager` 运行(监控当前主库)的同时跑这个命令。如果你希望定期检查复制配置,这个命令很有用。在 `masterha_manager` 监控 MySQL 主库后,它只检查主库服务器的可用性。定期跑 `masterha_check_repl` 并在出错时告警(比如 SQL 线程停止),你就能快速修复复制问题。

`masterha_check_repl` 在检测到任何复制失败时返回错误。复制失败包括以下情况:

* 所有 MHA 不能监控/故障切换的复制失败(复制过滤规则不一致、SQL 线程因错误停止、有两台或多台主库等)
* IO 线程停止
* SQL 线程正常停止
* 复制延迟超过 N 秒

`masterha_check_repl` 接受以下参数(除了 `--conf` 之外)。

* `--seconds_behind_master=(秒数)`

  `masterha_check_repl` 检查所有从库的 `Seconds_Behind_Master`,如果超过阈值就返回错误。默认是 30(秒)。

* `--skip_check_ssh`

  默认情况下,`masterha_check_repl` 执行与 `masterha_check_ssh` 相同的检查脚本。如果你确定不需要 SSH 连接检查,可以用这个选项。
