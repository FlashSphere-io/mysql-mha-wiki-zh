# 与集群软件配合使用

如果你为主库使用了虚拟 IP 地址,你可能已经在用 Pacemaker 这样的集群软件。如果你熟悉现有的集群工具,你可能希望用它们来管理虚拟 IP 地址,而不是把一切都交给 MHA 来做。MHA 可以只用于(非交互式)故障切换,所以你可以同时用集群软件和 MHA 来做主库故障切换。

集群软件管理主库上的虚拟 IP 地址并做节点隔离(node fencing)。MHA 专注于提升新主库和修复从库一致性。

下面是配置 Pacemaker(Heartbeat v1 模式)的简要示例。

```
    # /etc/ha.d/haresources on host2
    host2  failover_start  IPaddr::192.168.0.3
```

> `failover_start` 脚本示例

```
    start)
    masterha_master_switch --master_state=dead --interactive=0 --wait_on_failover_error=0 --dead_master_host=host1 --new_master_host=host2
    exit

    stop)
    # do nothing
```

> 应用配置文件:

```
    [server1]
    hostname=host1
    candidate_master=1

    [server2]
    hostname=host2
    candidate_master=1

    [server3]
    hostname=host3
    no_master=1
```

由于数据文件不是共享的,数据资源不需要由集群软件或 DRBD 管理。为此,集群软件只需要调用 `masterha_master_switch` 脚本并接管虚拟 IP 地址。你也可以通过自己写的脚本来做同样的事。
