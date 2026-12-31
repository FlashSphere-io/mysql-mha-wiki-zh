# 典型用例

## MHA Manager 部署在哪里

* **专用 Manager 服务器 + 多组 MySQL(主库 + 从库)服务器**

  由于 MHA Manager 占用极少的 CPU/内存,你可以从单台 MHA Manager 管理大量(主库 + 从库)对。单台 Manager 服务器甚至可以管理 100+ 对。

* **MHA Manager 跑在其中一台 MySQL 从库上**

  如果你只有一对(主库 + 从库),你可能不愿意为 MHA Manager 单独配一台机器,因为这会带来相对较高的成本。这种情况下,把 MHA Manager 跑在某一台从库上是合理的。需要注意的是,当前版本的 MHA Manager 通过 SSH 连接到 MySQL 从库服务器,即使这台 MySQL 服务器与 MHA Manager 在同一台主机上,所以你需要从同一台主机启用 SSH 公钥认证。

## 复制配置

### 单主多从

```
            M(RW)                                       M(RW), promoted from S1
             |                                           |
      +------+------+        --(master crash)-->   +-----+------+
    S1(R)  S2(R)  S3(R)                          S2(R)        S3(R)
```

这是最常见的复制配置,MHA 在这里工作得非常好。

### 单主多从(其中一从在远端机房)

```
            M(RW)                                        M(RW), promoted from S1
             |                                            |
      +------+------+        --(master crash)-->   +------+------+
    S1(R)  S2(R)  Sr(R,no_master=1)              S2(R)         Sr(R,no_master=1)
```

在很多场景下,你希望至少有一台从库部署在远端机房。当主库崩溃时,你可能不希望把远端从库提升为新主库,而是让本地机房的其他从库中的一台成为新主库。MHA 支持这种需求。在[配置文件](Configuration.md)里设置 [no_master=1](Parameters.md#no_master),可以使该从库永远不会被提升为新主库。

### 单主多从 + 一台候选主库

```
            M(RW)-----S0(R,candidate_master=1)           M(RW), promoted from S0
             |                                            |
      +------+------+        --(master crash)-->   +------+------+
    S1(R)         S2(R)                          S1(R)         S2(R)
```

在某些情况下,你可能希望在当前主库崩溃时,把特定的一台服务器提升为新主库。这种情况下,在[配置文件](Configuration.md)里设置 [candidate_master=1](Parameters.md#candidate_master) 即可。

### 多主多从

```
           M(RW)<--->M2(R,candidate_master=1)           M(RW), promoted from M2
            |                                            |
     +------+------+        --(master crash)-->   +------+------+
    S(R)         S2(R)                          S1(R)      S2(R)
```

在某些情况下,你可能想用多主配置,并希望当主库崩溃时,把那个 read-only 的主库提升为新主库。

MHA Manager 支持多主配置,只要所有非主主库(本例中的 M2)是 read-only 的。

### 三层复制

```
            M(RW)                                        M(RW), promoted from S1
             |                                            |
      +------+------+        --(master crash)-->   +------+------+
    S1(R)  S2(R)  Sr(R)                          S2(R)         Sr(R)
                    |                                            |
                    +                                            +
                   Sr2                                          Sr2
```

在某些情况下,你想用三层复制。MHA 仍然能用于主库故障切换。在[配置文件](Configuration.md)里,管理主库和所有第二层从库(本例中,把 M、S1、S2、Sr 加到 MHA 配置文件里,但不要加 Sr2)。如果当前主库(M)失败,MHA 会自动把某台第二层从库(S1、S2、Sr,你可以设置优先级)提升为新主库,并恢复其他第二层从库。第三层从库(Sr2)不受 MHA 管理,但只要 Sr(Sr2 的主库)还活着,Sr2 就可以在不做任何改动的情况下继续复制。

如果 Sr 崩溃,Sr2 就无法继续复制,因为 Sr2 的主库是 Sr。MHA **不能**用来恢复 Sr2。这就是需要[对全局事务 ID 的支持](GTID_Based_Failover.md)的地方。希望这种问题没有主库崩溃那么严重。

### 三层复制 + 多主

```
           M1(host1,RW) <-----------------> M2(host2,read-only)
             |                                |
      +------+------+                         +
    S1(host3,R)   S2(host4,R)               S3(host5,R)
```

=> 故障切换后

```
                 M2(host2,RW)
                   |
    +--------------+--------------+
  S1(host3,R)    S2(host4,R)    S3(host5,R)
```

这种结构也受支持。这种情况下,host5 是第三层从库,所以 MHA 不管理 host5(主主库 host1 失败时,MHA 不会在 host5 上执行 CHANGE MASTER)。当前主主库 host1 宕机后,host2 会成为新主库,所以 host5 不需要做任何改动就可以从 host2 继续复制。

下面是[配置](Configuration.md)文件示例:

```
    [server default]
    multi_tier_slave=1

    [server1]
    hostname=host1
    candidate_master=1

    [server2]
    hostname=host2
    candidate_master=1

    [server3]
    hostname=host3

    [server4]
    hostname=host4

    [server5]
    hostname=host5
```

## 主库 IP 地址的管理

在常见的 HA 环境中,很多情况下人们会在主库上分配一个虚拟 IP 地址。如果主库崩溃,像 Pacemaker 这样的 HA 软件会把虚拟 IP 地址接管到备用服务器上。

另一种常见做法是建立一个全局目录数据库,保存应用名称和读/写 IP 地址之间的所有映射关系(比如 {app1_writer, 192.168.0.1}、{app2_writer, 192.168.0.2}…),而不是使用虚拟 IP 地址。这种情况下,当主库宕机时,你需要更新目录数据库。

两种方式各有优缺点。MHA 不强制某一种方式,而是让用户可以使用任何 IP 地址故障切换方案。MHA 有一个选项,可以调用外部脚本来停用/启用写库 IP 地址,做法是在 Manager 配置文件中设置 [master_ip_failover_script](Parameters.md#master_ip_failover_script) 参数。你可以在脚本里更新目录数据库、接管虚拟 IP,或做任何你想做的事。你也可以用现有的 HA 软件(如 Pacemaker)来做 IP 故障切换。这种情况下 MHA 自己就不做 IP 故障切换了。

## 与半同步复制配合使用

虽然 MHA 试图从崩溃的主库保存 binlog,但并不总是能成功。比如,崩溃的主库因硬件故障挂了,或通过 SSH 无法访问,MHA 就无法保存 binlog,只能在不应用那些仅存在于崩溃主库上的 binlog 事件的情况下进行故障切换。这会导致最近的数据丢失。

使用半同步复制可以大大降低这种数据丢失的风险。MHA 基于 MySQL 复制机制,所以也支持半同步复制。值得注意的是,如果只有一个从库收到了最新的 binlog 事件,MHA 能把这些事件应用到所有其他从库,这样它们之间可以保持一致。
