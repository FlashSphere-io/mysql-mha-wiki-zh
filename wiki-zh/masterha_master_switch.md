# masterha_master_switch #

[masterha_manager](masterha_manager.md) 是一个同时监控主库和执行故障切换的程序。`masterha_master_switch` 不监控主库,可用于主库故障切换,也可用于在线主库切换。

## 手动故障切换

有时候你可能想手动做故障切换。`masterha_master_switch` 命令可以用于执行手动故障切换。下面是示例。

```
    $ masterha_master_switch --master_state=dead --conf=/etc/app1.cnf --dead_master_host=host1
```

[masterha_manager](masterha_manager.md) 命令监控主库并自动执行故障切换,`masterha_master_switch` 则用于你想做手动故障切换的场景。`masterha_master_switch` 接受以下参数。

* `--master_state=dead`

  必填参数。`--master_state` 取值为 "dead" 或 "alive"。如果设为 "alive",`masterha_master_switch` 启动在线主库切换操作,这种情况下原主库必须存活。

* `--dead_master_host=(主机名)`

  已死主库的主机名。必填参数。`--dead_master_ip` 和 `--dead_master_port` 也可以选填。如果不设,`--dead_master_ip` 默认为 `gethostbyname(dead_master_host)` 的结果,`--dead_master_port` 默认为 3306。

* `--new_master_host=(主机名)`

  新主库的主机名。选填。当你想显式指定新主库(即不让 MHA 自动决定新主库)时,这个参数很有用。如果不设 `new_master_host`,MHA 按与自动故障切换相同的规则决定新主库(检查 [candidate_master 参数](Parameters.md#candidate_master) 等)。如果设置了 `new_master_host`,MHA 就把这个主机作为新主库。如果该主机不能作为新主库(比如没启用 log-bin),MHA 会中止。

* `--new_master_port=(端口号)`

  新主库上 mysql 实例的监听端口。选填。当目标主库端口不是默认 3306 时,与 `--new_master_host` 一起使用。

* `--interactive=(0|1)`

  如果要做下面介绍的非交互式故障切换,设 `--interactive=0`。默认是 1(交互式)。

* `--ssh_reachable=(0|1|2)`

  指定主库是否可以通过 SSH 访问。不可达设为 0,可达设为 1,未知设为 2。默认是 2。如果设为 2,命令内部会检查主库是否可以通过 SSH 访问,并把内部 SSH 状态更新为 0 或 1。
  如果主库通过 SSH 可达,且设置了 [master_ip_failover_script](Parameters.md#master_ip_failover_script) 或 [shutdown_script](Parameters.md#shutdown_script),命令会传 `"--command=stopssh"`。否则 `masterha_master_switch` 传 `"--command=stop"`。另外,如果崩溃的主库通过 SSH 可达,故障切换脚本会尝试从崩溃主库复制未发送的 binlog。

* `--skip_change_master`

  在主库故障切换时设置此参数,MHA 在应用完差异中继日志后退出,跳过 CHANGE MASTER 和 START SLAVE。所以从库不会指向新主库。当你需要手工再确认从库恢复是否成功时,这可能会有帮助。

* `--skip_disable_read_only`

  设置此参数后,MHA 跳过在新主库上执行 `SET GLOBAL read_only=0`。当你需要手工禁用只读模式时,这可能会有用。

* `--last_failover_minute=(分钟)`

  同 [masterha_manager](masterha_manager.md)。

* `--ignore_last_failover`

  同 [masterha_manager](masterha_manager.md)。

* `--wait_on_failover_error=(秒数)`

  同 [masterha_manager](masterha_manager.md)。

  注意,这个参数只对自动/非交互式故障切换生效,对交互式故障切换不生效。也就是说,如果没设 `--interactive=0`,`wait_on_failover_error` 会被忽略,在错误时也不会休眠。

* `--remove_dead_master_conf`

  同 [masterha_manager](masterha_manager.md)。

  默认情况下,`masterha_master_switch` 跑交互式故障切换。你需要在键盘上输入 "yes",像下面这样:

  ```
    ...
    Starting master switch from host1(192.168.0.1:3306) to host2(192.168.0.2:3306)? (yes/NO): yes
    ...
  ```

  如果没设 `--new_master_host`,新主库按与自动故障切换相同的规则决定。当你跑手动故障切换时,可以选择显式指定新主库。下面是示例。

  ```
    Starting master switch from host1(192.168.0.1:3306) to host2(192.168.0.2:3306)? (yes/NO): no
    Continue? (yes/NO): yes
    Enter new master host name: host5
    Master switch to gd1305(10.17.1.238:3306). OK? (yes/NO): yes
    ...
  ```

  在这种情况下,只要启用了 binlog 且大版本不高于其他从库,host5 就成为新主库。

  下面的命令与上面效果相同。

  ```
    $ masterha_master_switch --master_state=dead --conf=/etc/app1.cnf --dead_master_host=host1 --        new_master_host=host5
  ```

* `--wait_until_gtid_in_sync(0|1)`

  > 此选项从 0.56 起可用。

  做基于 GTID 的故障切换时,如果设置 `wait_until_gtid_in_sync=1`,MHA 会等待从库追上新主库的 GTID。如果设为 0,MHA 不等待从库追上。默认是 1。

* `--skip_change_master`

  > 此选项从 0.56 起可用。

  设置该选项后,MHA 跳过执行 CHANGE MASTER。

* `--skip_disable_read_only`

  > 此选项从 0.56 起可用。

  设置该选项后,MHA 跳过在新主库上执行 `SET GLOBAL read_only=0`。

* `--ignore_binlog_server_error`

  > 此选项从 0.56 起可用。

  设置该选项后,MHA 在故障切换过程中忽略 binlog server 抛出的任何错误。

## 非交互式故障切换

如果在 `masterha_master_switch` 中设 `"--interactive=0"`,它会自动(非交互式)执行故障切换。

```
    $ masterha_master_switch --master_state=dead --conf=/etc/conf/masterha/app1.cnf --dead_master_host=host1 --new_master_host=host2 --interactive=0
```

这其实和 `masterha_manager` 内部做的事情一样。如果你已经确认主库已死,但想尽快做故障切换,这种非交互式故障切换很有用。

如果你用其他主库监控软件,想从那个软件调用非交互式故障切换命令,这种非交互式故障切换也很有用。典型例子是从 Pacemaker 等集群软件调用 `masterha_master_switch`。

## 计划(在线)主库切换

有时候你想做计划内主库切换,即使当前主库还在运行。典型例子是替换部分损坏的硬件或升级主库服务器。不停机就没法替换 RAID 控制器或加内存。这种情况下,需要安排计划维护时间,把主库迁移到另一台服务器。

`masterha_master_switch` 命令可以用于执行计划内主库切换。

```
    $ masterha_master_switch --master_state=alive --conf=/etc/app1.cnf --new_master_host=host2
```

`--master_state=alive` 必须设置。

计划内主库切换的程序流程与主库故障切换略有不同。比如,你不需要关掉主库服务器,但要确保没有写查询在主库上执行。

通过设置 [master_ip_online_change_script](Parameters.md#master_ip_online_change_script),你可以控制在执行 `FLUSH TABLES WITH READ LOCK` 之前如何禁止对当前主库的写流量(比如删除可写用户、设置 read_only=1 等),以及如何允许新主库上的写流量。

只有当以下所有条件都满足时,在线主库切换才会开始。

* 所有从库上的 IO 线程都在运行
* 所有从库上的 SQL 线程都在运行
* 所有从库的 `Seconds_Behind_Master` 都小于或等于 `--running_updates_limit` 秒
* 在主库上,`show processlist` 输出中没有任何 update 查询耗时超过 `--running_updates_limit` 秒

这些限制是为了安全,以及尽可能快地切换到新主库。

`masterha_master_switch` 在做在线主库切换时接受以下参数。

* `--new_master_host=(主机名)`

  新主库的主机名。

* `--orig_master_is_new_slave`

  主库切换完成后,旧主库将作为新主库的从库运行。默认是禁用的(旧主库不会加入新的复制环境)。
  如果使用这个选项,你需要在配置文件里设置 [repl_password](Parameters.md#repl_password) 参数,因为当前主库不知道新主库的复制密码。

* `--running_updates_limit=(秒数)`

  如果当前主库执行写查询耗时超过这个值,或任何 MySQL 从库落后主库超过这个值,主库切换会中止。默认是 1(1 秒)。

* `--remove_orig_master_conf`

  设置该选项后,如果主库切换成功,MHA Manager 会自动从配置文件中移除已切换主库对应的段。默认情况下,配置文件完全不会被修改。

* `--skip_lock_all_tables`

  做主库切换时,MHA 在原主库上执行 `FLUSH TABLES WITH READ LOCK` 来确保更新真的停了。但 `FLUSH TABLES WITH READ LOCK` 代价很大,如果你能通过 `master_ip_online_change_script` 等方式确保没有更新发到原主库,你可以用这个参数避免锁表。
