# masterha_manager:运行 MHA Manager 的命令

执行 `masterha_manager` 命令即可启动 MHA Manager。

```
    # masterha_manager --conf=/etc/conf/masterha/app1.cnf
```

`masterha_manager` 接受以下参数。

## 公共参数

* `--conf=(配置文件路径)`

  应用作用域和本地作用域的配置文件。此参数必填。

* `--global_conf=(全局配置文件路径)`

  全局范围的配置文件。默认是 `/etc/masterha_default.cnf`。

* `--manager_workdir`,`--workdir`

  同 [manager_workdir](Parameters.md#manager_workdir) 参数。

* `--manager_log`,`--log_output`

  同 [manager_log](Parameters.md#manager_log) 参数。

## 监控相关参数

* `--wait_on_monitor_error=(秒数)`

  如果监控过程中发生错误,`masterha_manager` 会休眠 `wait_on_monitor_error` 秒然后退出。默认是 0(不休眠)。这个功能主要是为了从守护进程脚本做自动主库监控和故障切换而引入的。在错误后等待一段时间再重启监控,这样比较合理。

* `--ignore_fail_on_start`

  默认情况下,如果有一台或多台从库宕机,主库监控(不是故障切换)进程会停止,不管 "ignore_fail" 参数如何设置。设置 `--ignore_fail_on_start` 后,即使打了 `ignore_fail` 标记的从库宕机,主库监控也不会停止。

## 故障切换相关参数

* `--last_failover_minute=(分钟)`

  如果上一次故障切换完成得太近(默认 8 小时),MHA Manager 不会做故障切换,因为很可能问题没法只靠再切一次解决。这个参数的目的是避免 ping-pong 故障切换。可以通过修改这个参数来改变时间阈值。默认是 480(8 小时)。

  如果设置了 `--ignore_last_failover`,此步骤被忽略。

* `--ignore_last_failover`

  如果上一次故障切换失败了,MHA 不会启动故障切换,因为同样的问题可能再次发生。正常启动故障切换的步骤是手动移除在 `(manager_workdir)/(app_name).failover.error` 下创建的故障切换错误文件。

  设置 `--ignore_last_failover` 后,MHA 不管上次故障切换的状态如何,都会继续故障切换。

* `--wait_on_failover_error=(秒数)`

  如果故障切换过程中发生错误,MHA Manager 会休眠 `wait_on_failover_error` 秒然后退出。默认是 0(不休眠)。这个功能主要是为了从守护进程脚本做自动主库监控和故障切换而引入的。在错误后等待一段时间再重启监控,这样比较合理。

* `--remove_dead_master_conf`

  设置该选项后,如果故障切换成功完成,MHA Manager 会自动从配置文件中移除已死主库对应的段。例如,如果已死主库的主机名是 host1,它属于 server1 段,那么 server1 整段会从配置文件中移除。

  默认情况下,配置文件完全不会被修改。MHA 完成故障切换后,已死主库对应的段仍然存在。如果立刻重新启动 `masterha_manager`(包括任何守护进程程序的自动重启),`masterha_manager` 会因"存在已死从库"(之前的已死主库)错误而停止。如果你希望 MHA 持续自动监控和故障切换主库,可能想改变这个行为,这种情况下 `--remove_dead_master_conf` 参数就很有用。
