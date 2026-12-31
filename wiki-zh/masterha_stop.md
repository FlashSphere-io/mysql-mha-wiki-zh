## 用 masterha_stop 停止 Manager

可以用 `masterha_stop` 命令停止 MHA Manager。

```
    manager_host$ masterha_stop --conf=/etc/app1.cnf
    Stopped app1 successfully.
```

`masterha_stop` **不**会停止 MySQL 服务器,只是停止监控。

如果停不下来(比如挂住了),加 `--abort` 参数。这时会向进程及其所有子进程发送 SIGKILL(-9)。

当当前 Manager 状态是 `FAILOVER_RUNNING`(正在执行故障切换操作)时,脚本会直接退出而不停止 Manager 进程(`--abort` 也会被忽略)。这是出于安全考虑。在故障切换中途停止会导致复制配置不一致,应当避免。

如果你手工 kill Manager 进程(从 shell 发送 kill),进程会停止,但请确保当前不在故障切换阶段。
