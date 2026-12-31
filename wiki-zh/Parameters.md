# 参数

| **参数名** | **必填?** | **作用域** | **默认值** | **示例** |
|:---|:---|:---|:---|:---|
| [hostname](#hostname) | 是 | 本机 | - | hostname=mysql_server1, hostname=192.168.0.1 等 |
| [ip](#ip) | 否 | 本机 | gethostbyname($hostname) | ip=192.168.1.3 |
| [port](#port) | 否 | 本机/应用/全局 | 3306 | port=3306 |
| [ssh_host](#ssh_host) | 否 | 本机 | 与 hostname 相同 | ssh_host=mysql_server1, ssh_host=192.168.0.1 等 |
| [ssh_ip](#ssh_ip) | 否 | 本机 | gethostbyname($ssh_host) | ssh_ip=192.168.1.3 |
| [ssh_port](#ssh_port) | 否 | 本机/应用/全局 | 22 | ssh_port=22 |
| [ssh_connection_timeout](#ssh_connection_timeout) | 否 | 本机/应用/全局 | 5 | ssh_connection_timeout=20 |
| [ssh_options](#ssh_options) | 否 | 本机/应用/全局 | ""(空字符串) | ssh_options="-i /root/.ssh/id_dsa2" |
| [candidate_master](#candidate_master) | 否 | 本机 | 0 | candidate_master=1 |
| [no_master](#no_master) | 否 | 本机 | 0 | no_master=1 |
| [ignore_fail](#ignore_fail) | 否 | 本机 | 0 | ignore_fail=1 |
| [skip_init_ssh_check](#skip_init_ssh_check) | 否 | 本机 | 0 | skip_init_ssh_check=1 |
| [skip_reset_slave](#skip_reset_slave) | 否 | 本机/应用/全局 | 0 | skip_reset_slave=1 |
| [user](#user) | 否 | 本机/应用/全局 | root | user=mysql_root |
| [password](#password) | 否 | 本机/应用/全局 | ""(空字符串) | password=rootpass |
| [repl_user](#repl_user) | 否 | 本机/应用/全局 | SHOW SLAVE STATUS 中的 Master_User 值 | repl_user=repl |
| [repl_password](#repl_password) | 否 | 本机/应用/全局 | - (当前复制密码) | repl_user=replpass |
| [disable_log_bin](#disable_log_bin) | 否 | 本机/应用/全局 | 0 | disable_log_bin=1 |
| [master_pid_file](#master_pid_file) | 否 | 本机/应用/全局 | ""(空字符串) | master_pid_file=/var/lib/mysql/master1.pid |
| [ssh_user](#ssh_user) | 否 | 本机/应用/全局 | 当前 OS 用户 | ssh_user=root |
| [remote_workdir](#remote_workdir) | 否 | 本机/应用/全局 | /var/tmp | remote_workdir=/var/log/masterha/app1 |
| [master_binlog_dir](#master_binlog_dir) | 否 | 本机/应用/全局 | /var/lib/mysql | master_binlog_dir=/data/mysql1,/data/mysql2 |
| [log_level](#log_level) | 否 | 应用/全局 | info | log_level=debug |
| [manager_workdir](#manager_workdir) | 否 | 应用 | /var/tmp | manager_workdir=/var/log/masterha |
| [client_bindir](#client_bindir) | 否 | 应用 | - | client_bindir=/usr/mysql/bin |
| [client_libdir](#client_libdir) | 否 | 应用 | - | client_libdir=/usr/lib/mysql |
| [manager_log](#manager_log) | 否 | 应用 | STDERR | manager_log=/var/log/masterha/app1.log |
| [check_repl_delay](#check_repl_delay) | 否 | 应用/全局 | 1 | check_repl_delay=0 |
| [check_repl_filter](#check_repl_filter) | 否 | 应用/全局 | 1 | check_repl_filter=0 |
| [latest_priority](#latest_priority) | 否 | 应用/全局 | 1 | latest_priority=0 |
| [multi_tier_slave](#multi_tier_slave) | 否 | 应用/全局 | 0 | multi_tier_slave=1 |
| [ping_interval](#ping_interval) | 否 | 应用/全局 | 3 | ping_interval=5 |
| [ping_type](#ping_type) | 否 | 应用/全局 | SELECT | ping_type=CONNECT |
| [secondary_check_script](#secondary_check_script) | 否 | 应用/全局 | null | secondary_check_script= masterha_secondary_check -s remote_dc1 -s remote_dc2 |
| [master_ip_failover_script](#master_ip_failover_script) | 否 | 应用/全局 | null | master_ip_failover_script=/usr/local/custom_script/master_ip_failover |
| [master_ip_online_change_script](#master_ip_online_change_script) | 否 | 应用/全局 | null | master_ip_online_change_script= /usr/local/custom_script/master_ip_online_change |
| [shutdown_script](#shutdown_script) | 否 | 应用/全局 | null | shutdown_script= /usr/local/custom_script/master_shutdown |
| [report_script](#report_script) | 否 | 应用/全局 | null | report_script= /usr/local/custom_script/report |
| [init_conf_load_script](#init_conf_load_script) | 否 | 应用/全局 | null | init_conf_load_script = /usr/local/custom_script/init_conf_loader |


  * **本机作用域 (Local Scope)**:每台服务器范围的参数。本机作用域参数应该写在[应用配置文件](Configuration.md#写应用配置文件)中的 `[server_xxx]` 段。
  * **应用作用域 (App Scope)**:每对 {master, slaves} 的参数。这些参数应该写在[应用配置文件](Configuration.md#写应用配置文件)中的 `[server_default]` 段。
  * **全局作用域 (Global Scope)**:所有 {master, slaves} 对共享的参数。全局作用域参数仅在从单台 Manager 服务器管理多对 {master, slaves} 时有用。这些参数应该写在[全局配置文件](Configuration.md#写全局配置文件)中。


### hostname

目标 MySQL 服务器的主机名或 IP 地址。此参数必填,且必须写在[应用配置文件](Configuration.md#写应用配置文件)中的 `[server_xxx]` 段下。

### ip

目标 MySQL 服务器的 IP 地址。默认是 `gethostbyname($hostname)`。MHA Manager 和 MHA Node 内部用这个 IP 地址通过 MySQL 和 SSH 连接。通常你不需要配置这个参数,因为它会从 hostname 参数自动解析。

### port

目标 MySQL 服务器的端口号。默认是 3306。MHA 用 IP 地址和端口连接 MySQL 服务器。

### ssh_host
> (从 0.53 起支持)

用于通过 SSH 连接的目标 MySQL 服务器的主机名或 IP 地址。当你的环境是多 VLAN 时这个参数(以及 ssh_port 参数)很有用:出于安全原因,数据 VLAN 上不允许 SSH。

默认与 hostname 相同。

### ssh_ip
> (从 0.53 起支持)

用于通过 SSH 连接的目标 MySQL 服务器的 IP 地址。默认是 `gethostbyname($ssh_host)`。

### ssh_port
>(从 0.53 起支持)

用于通过 SSH 连接的目标 MySQL 服务器的端口号。默认是 22。

### ssh_connection_timeout
> (从 0.54 起支持)

默认是 5 秒。加入这个参数之前,超时是硬编码的。

### ssh_options
> (从 0.53 起支持)

额外的 SSH 命令行选项。

### candidate_master

你的从库可能用不同种类的机器,你可能希望把最可靠的机器提升为新主库(即把 RAID1+0 的从库提升为主库,而不是 RAID0 的从库)。

把 candidate_master 设为 1 后,只要该服务器满足成为新主库的条件(即启用了 binlog、复制延迟不严重等),它就被优先作为新主库。所以 `candidate_master=1` 并不意味着指定的主机在当前主库崩溃时一定会成为新主库,只是有助于设置优先级。

如果你在多台服务器上设置了 `candidate_master=1`,优先级按块名(`[server_xxx]`)的字母顺序决定。`[server_1]` 比 `[server_2]` 的优先级高。

### no_master

在目标服务器上设 `no_master=1` 后,该服务器永远不会被提升为新主库。如果你有一些服务器不应该成为新主库,这个参数很有用。例如,你在不可靠的(RAID0)机器上跑从库,或者在远端机房跑从库,这时你可以设 `no_master=1`。

注意,如果没有任何从库可以成为新主库,MHA 会中止,不会开始监控/故障切换。

### ignore_fail

默认情况下,如果任何从库服务器失败(无法通过 MySQL/SSH 连接、SQL 线程因错误停止等),MHA Manager 不会启动故障切换。但在某些情况下,你可能希望即使某些特定从库失败,也要继续故障切换。在特定服务器上设 `ignore_fail=1` 后,即使这些服务器失败,MHA 也会继续故障切换。默认是 0。

### skip_init_ssh_check

跳过启动时的 SSH 连通性检查。

### skip_reset_slave
> (从 0.56 起支持)

主库故障切换后跳过执行 `RESET SLAVE (ALL)`。

### user

目标 MySQL 服务器的 MySQL 管理数据库用户名。应该是 root,因为它要执行所有必需的管理命令,如 `STOP SLAVE`、`CHANGE MASTER`、`RESET SLAVE` 等。默认是 root。

### password

user 用户的 MySQL 密码。默认是空。

### repl_user

在每台从库上 `CHANGE MASTER TO master_user ..` 中使用的 MySQL 复制用户名。这个用户应该在目标主库上具有 REPLICATION SLAVE 权限。默认使用新主库(当前作为从库运行)上 `SHOW SLAVE STATUS` 中的 Master_User。

### repl_password

repl_user 用户的 MySQL 密码。默认是当前复制密码,也就是当前主库的密码。如果你用 `--orig_master_is_new_slave` 设置跑[在线主库切换](masterha_master_switch.md#计划在线主库切换)(即当前主库作为新主库的从库运行),不设置 repl_password 启动从库会失败,因为在当前主库上默认复制密码是空的(MHA 会在原主库上执行 change master 时不设置复制密码,但在其他从库上设置当前复制密码)。

### disable_log_bin

设置该选项后,向从库应用差异中继日志时,从库不生成 binlog。MHA 内部会向 mysqlbinlog 命令传 `--disable-log-bin`。

### master_pid_file

设置主库的 pid 文件。当你在单台服务器上跑多个 MySQL 实例时,这个参数可能有用。详见 [shutdown_script](#shutdown_script) 参数。

### ssh_user

MHA Manager 和 MHA Node 用来访问 MySQL 服务器的 OS 用户名。这用于多种目的,如远程执行命令(Manager -> MySQL)、从最新从库复制差异中继日志到其他从库(MySQL -> MySQL)等。

该用户必须至少具有 MySQL binlog/中继日志文件和 `relay_log.info` 文件的读权限,以及日志目录(每台 MySQL 服务器上的 remote_workdir)的写权限。

该用户必须能不进行任何交互操作就连接到服务器。一般建议使用 SSH 公钥认证。默认情况下,ssh_user 是 Manager 上的当前 OS 用户。

### remote_workdir

每台 MHA Node(跑在 MySQL 服务器上)生成日志文件的工作目录全路径名。如果不存在,MHA Node 会自动创建。如果权限不够,MHA Node 会中止。注意,MHA Manager 和 MHA Node 都不会检查可用磁盘空间,所以你需要自己留意。默认情况下,remote_workdir 是 "/var/tmp"。

### master_binlog_dir

MySQL 在主库上生成 binlog 的目录全路径名。仅当已死 MySQL 主库通过 SSH 可达时,这个参数才会被用于读取和复制必要的 binlog 事件。需要这个参数是因为,如果主库 MySQL 已死,无法自动识别 binlog 目录。

默认情况下,master_binlog_dir 是 "/var/lib/mysql,/var/log/mysql"。/var/lib/mysql 是大多数 MySQL 发行版的默认 binlog 输出目录,/var/log/mysql 是 Ubuntu MySQL 包的默认 binlog 输出目录。你可以设置多个目录,用逗号分隔(即 /data1,/data2,…)。

### log_level

MHA Manager 打印的日志阈值。默认是 info,大多数情况下够用。可设为 debug/info/warning/error 中的一个。

### manager_workdir

MHA Manager 生成相关状态文件的工作目录全路径。如果不设,使用 /var/tmp。

### client_bindir

如果 MySQL 命令行工具装在非标准目录下,用这个选项设置目录。

### client_libdir

如果 MySQL 库装在非标准目录下,用这个选项设置目录。

### manager_log

MHA Manager 生成日志的全路径文件名。如果不设,MHA Manager 打印到 STDOUT/STDERR。执行手动故障切换(交互式故障切换)时,MHA Manager 忽略 manager_log 设置,总是打印到 STDOUT/STDERR。

### check_repl_delay

默认情况下,如果某台从库比主库落后超过 100MB 的中继日志(即需要应用超过 100MB 的中继日志),MHA 不会把它选为新主库,因为恢复时间太长。设 `check_repl_delay=0` 后,MHA 在选新主库时忽略复制延迟。当你在特定主机上设了 `candidate_master=1`,并希望确保该主机可以成为新主库时,这个选项很有用。

### check_repl_filter

默认情况下,如果任何主库或从库的 binlog/复制过滤规则不一致,MHA 会报错,不会开始监控或故障切换。这是为了避免像"表不存在"这样的意外恢复错误。如果你 100% 确定不同的过滤设置不会引发恢复问题,可以设 `check_repl_filter = 0`。注意,MHA 在应用差异中继日志时不检查过滤规则,所以如果设了 `check_repl_filter = 0`,你可能会遇到"表不存在"(或其他)错误。设这个参数时要非常小心。

### latest_priority

默认情况下,最新从库(收到最新 binlog 事件的从库)被优先作为新主库。如果你想完全控制优先级顺序(即 host2 -> host3 -> host4..),设 `latest_priority=0` 即可。详见 [FAQ](FAQ.md#哪些主机会被选为新主库)。

### multi_tier_slave
> (从 0.52 起支持)

从 MHA Manager 0.52 起,支持多主复制配置。

默认情况下,MHA 配置文件中不允许设置三层及以上的复制主机。例如,假设 host2 从 host1 复制,host3 从 host2 复制。默认情况下,不允许在配置文件中写 host1、2、3,因为它是三层复制,MHA Manager 会因错误而停止。

设了 `multi_tier_slave` 后,MHA Manager 不会因三层复制中止,而是简单地忽略第三层主机。如果 host1(主库)崩溃,host2 会被选为主库,host3 继续从 host2 复制。

### ping_interval

这个参数指定 MHA Manager 多久 ping(执行 ping SQL 语句)主库一次。连续丢失三个连接间隔后,MHA Manager 判定 MySQL 主库已死。所以通过 ping 机制发现故障的最长时间是 ping 间隔的 4 倍。默认是 3(3 秒)。

如果 MHA Manager 因连接数过多或认证错误无法连接,不算主库死了。

### ping_type
> (从 0.53 起支持)

默认情况下,MHA 与主库建立持久连接,通过执行 `SELECT 1` 来检查主库可用性(`ping_type=SELECT`)。

但某些情况下,每次连接/断开进行检查更合适,因为更严格,可以更快地检测到 TCP 连接级别的故障。设 `ping_type=CONNECT` 就可以实现这种行为。

从 0.56 起,新增了 `ping_type=INSERT`。

### secondary_check_script

通常,强烈建议通过两条或多条网络路径检查 MySQL 主库服务器可用性。默认情况下,MHA Manager 只检查单一路径:从 Manager 到 Master。但这不推荐。MHA 实际上可以通过调用在 `secondary_check_script` 参数中定义的外部脚本来实现两条或多条检查路径。示例配置:

```
    secondary_check_script = masterha_secondary_check -s remote_host1 -s remote_host2
```

`masterha_secondary_check` 包含在 MHA Manager 包中。大多数情况下,内置的 `masterha_secondary_check` 脚本够用,但你可以在这里调用任何脚本。

在上面的示例中,MHA Manager 通过 Manager-(A)->remote_host1-(B)->master_host 和 Manager-(A)->remote_host2-(B)->master_host 两条路径检查 MySQL 主库活动。如果两条路径中 A 都成功、B 都失败,`masterha_secondary_check` 以返回码 0 退出,MHA Manager 判定 MySQL 主库真的死了,会启动故障切换。如果 A 失败,`masterha_secondary_check` 以返回码 2 退出,MHA Manager 推测是网络问题,不会启动故障切换。如果 B 成功,`masterha_secondary_check` 以返回码 3 退出,MHA Manager 明白 MySQL 主库实际上是存活的,不会启动故障切换。

一般而言,remote_host1 和 remote_host2 应位于与 MHA Manager 和 MySQL 服务器不同的网段。

MHA 调用 `secondary_check_script` 参数中定义的脚本,并自动传入以下参数(所以你不需要在配置文件中设置这些参数)。`masterha_secondary_check` 在很多场景下都适用,但如果你需要更多功能,你可以自己写网络检查脚本。

  * `--user=(远端主机的 SSH 用户名。传 [ssh_user](#ssh_user) 参数的值)`
  * `--master_host=(主库主机名)`
  * `--master_ip=(主库 IP 地址)`
  * `--master_port=(主库端口号)`

注意,内置的 `masterha_secondary_check` 脚本依赖 IO::Socket::INET Perl 包,Perl v5.6.0 起默认包含。`masterha_secondary_check` 脚本还会通过 SSH 连接到所有远端服务器,所以需要配置 SSH 公钥认证。

另外,`masterha_secondary_check` 脚本会从远端服务器(由 -s 设置)尝试与 MySQL 主库建立 TCP 连接。这意味着 my.cnf 中的 max_connections 设置不会影响。如果 TCP 连接成功,主库上的 Aborted_connects 状态变量会加 1。

### master_ip_failover_script

在常见的 HA 环境中,很多情况下人们会在主库上分配一个虚拟 IP 地址。如果主库崩溃,像 Pacemaker 这样的 HA 软件会把虚拟 IP 地址接管到备用服务器上。

另一种常见做法是建立一个全局目录数据库,保存应用名称和读/写 IP 地址之间的所有映射关系(比如 {app1_master1, 192.168.0.1}、{app_master2, 192.168.0.2}…),而不是使用虚拟 IP 地址。这种情况下,主库宕机时需要更新目录数据库。

两种方式各有优缺点。MHA 不强制某一种方式,而是允许用户使用任何 IP 地址故障切换方案。`master_ip_failover_script` 参数可以用于这个目的。换句话说,你需要写一个脚本来让应用透明地连接到新主库,并在 `master_ip_failover_script` 参数中定义它。示例:

```
    master_ip_failover_script= /usr/local/sample/bin/master_ip_failover
```

示例脚本位于 (MHA Manager 包)/samples/scripts/master_ip_failover。示例脚本在 MHA Manager 的 tar 包和 GitHub 分支里都有。

MHA Manager 会调用 `master_ip_failover_script` 三次。第一次是在进入主库监控之前(检查脚本有效性),第二次是在调用 shutdown_script 之前,第三次是在把所有中继日志应用到新主库之后。MHA Manager 传入以下参数(你不需要在配置文件中设置这些参数)。

  * **检查阶段**
    * `--command=status`
    * `--ssh_user=(当前主库的 ssh 用户名)`
    * `--orig_master_host=(当前主库的主机名)`
    * `--orig_master_ip=(当前主库的 IP 地址)`
    * `--orig_master_port=(当前主库的端口号)`

  * **当前主库关闭阶段**
    * `--command=stop` 或 `stopssh`
    * `--ssh_user=(已死主库的 ssh 用户名,如果通过 ssh 可达的话)`
    * `--orig_master_host=(当前(已死)主库的主机名)`
    * `--orig_master_ip=(当前(已死)主库的 IP 地址)`
    * `--orig_master_port=(当前(已死)主库的端口号)`

  * **新主库激活阶段**
    * `--command=start`
    * `--ssh_user=(新主库的 ssh 用户名)`
    * `--orig_master_host=(已死主库的主机名)`
    * `--orig_master_ip=(已死主库的 IP 地址)`
    * `--orig_master_port=(已死主库的端口号)`
    * `--new_master_host=(新主库的主机名)`
    * `--new_master_ip=(新主库的 IP 地址)`
    * `--new_master_port=(新主库的端口号)`
    * `--new_master_user=(新主库的用户)`
    * `--new_master_password=(新主库的密码)`

如果你在主库上使用共享的虚拟 IP 地址,在主库关闭阶段你可能什么都不用做,只要在 [shutdown_script](#shutdown_script) 里之后关掉机器。在新主库激活阶段,你可以把虚拟 IP 分配到新主库上。

如果你用目录数据库方式,你可能需要在主库关闭阶段删除或更新已死主库的记录。在新主库激活阶段,你可以插入/更新新主库的记录。

此外,你还可以做任何需要做的事,让应用能写入新主库。例如,`SET GLOBAL read_only=0`、创建具有写权限的数据库用户等。

MHA Manager 检查脚本的退出码(返回码)。如果脚本以返回码 0 或 10 退出,MHA Manager 继续操作。

如果脚本以非 0 或 10 的返回码退出,MHA Manager 中止,不会继续故障切换。

默认参数为空,所以 MHA Manager 默认不调用任何东西。

### master_ip_online_change_script

这个参数类似于 `master_ip_failover_script` 参数,但不是被主库故障切换命令使用,而是被主库在线变更命令使用(`masterha_master_switch --master_state=alive`)。

传入的参数如下。

  * **当前主库写冻结阶段**
    * `--command=stop` 或 `stopssh`
    * `--orig_master_host=(当前主库的主机名)`
    * `--orig_master_ip=(当前主库的 IP 地址)`
    * `--orig_master_port=(当前主库的端口号)`
    * `--orig_master_user=(当前主库的用户)`
    * `--orig_master_password=(当前主库的密码)`
    * `--orig_master_ssh_user=(从 0.56 起,当前主库的 ssh 用户)`
    * `--orig_master_is_new_slave=(从 0.56 起,通知原主库是否会变成新从库)`

  * **新主库授权写阶段**
    * `--command=start`
    * `--orig_master_host=(原主库的主机名)`
    * `--orig_master_ip=(原主库的 IP 地址)`
    * `--orig_master_port=(原主库的端口号)`
    * `--new_master_host=(新主库的主机名)`
    * `--new_master_ip=(新主库的 IP 地址)`
    * `--new_master_port=(新主库的端口号)`
    * `--new_master_user=(新主库的用户)`
    * `--new_master_password=(新主库的密码)`
    * `--new_master_ssh_user=(从 0.56 起,新主库的 ssh 用户)`

MHA 在"当前主库写冻结阶段"之后立即在当前主库上执行 `FLUSH TABLES WITH READ LOCK`。你可以写任何逻辑来做[优雅的主库切换](http://www.slideshare.net/matsunobu/automated-master-failover/44)。

在新主库授权写阶段,你可以做与 `master_ip_failover_script` 几乎相同的事。例如,创建有权限的用户、执行 `SET GLOBAL read_only=0`、更新目录数据库等。

如果脚本以非 0 或 10 的返回码退出,MHA Manager 中止,不会继续主库切换。

默认参数为空,所以 MHA Manager 默认不调用任何东西。

示例脚本位于 (MHA Manager 包)/samples/scripts/master_ip_online_change。示例脚本在 MHA Manager 的 tar 包和 GitHub 分支里都有。

### shutdown_script

你可能想强制关闭主库服务器,使其不再重启服务(node fencing)。这对避免脑裂很重要。示例:

```
    shutdown_script= /usr/local/sample/bin/power_manager
```

示例脚本位于 (MHA Manager 包)/samples/scripts/power_manager。示例脚本在 MHA Manager 的 tar 包和 GitHub 分支里都有。

在调用 `shutdown_script` 之前,MHA Manager 内部会检查 MySQL 主库是否通过 SSH 可达。如果 SSH 可达(OS 还活着但 mysqld 没跑,比如数据文件损坏),MHA Manager 传入以下参数:

  * `--command=stopssh`
  * `--ssh_user=(能用来连接主库的 ssh 用户名)`
  * `--host=(主库的主机名)`
  * `--ip=(主库的 IP 地址)`
  * `--port=(主库的端口号)`
  * `--pid_file=(主库的 pid 文件)`

如果主库不能通过 SSH 访问,MHA Manager 传入以下参数:

  * `--command=stop`
  * `--host=(主库的主机名)`
  * `--ip=(主库的 IP 地址)`

示例脚本工作方式如下。

如果传入了 `--command=stopssh`,脚本会通过 ssh 在主库上用 -9 杀掉所有 mysqld 和 mysqld_safe 进程。如果也传入了 `--pid_file`,脚本会尝试只杀掉指定的进程,如果失败再杀所有 mysqld 和 mysqld_safe 进程。当你在主库上跑多个 mysqld 实例时,这很有用。

如果通过 SSH 停止成功,脚本以返回码 10 退出。如果返回码是 10,MHA Manager 之后会通过 SSH 连接到主库并保存必要的 binlog。

如果脚本无法通过 SSH 连接到主库,或者 MHA Manager 传入了 `--command=stop`,脚本会尝试关闭机器电源。关电命令取决于硬件。对于 HP(iLO),常用 ipmitool 或 SSL。对于 Dell(DRAC),常用 dracadm。

如果关电成功,脚本以返回码 0 退出。否则以返回码 1 退出。

如果返回码是 0,MHA Manager 启动故障切换流程。如果返回码不是 0 或 10,MHA Manager 中止故障切换。

默认参数为空,所以 MHA Manager 默认不调用任何东西。

另外,MHA Manager 启动监控时会调用 `shutdown_script`。此时传入以下参数。你可以在此检查脚本设置。电源控制高度依赖硬件,所以强烈建议在此检查电源状态。如果有什么问题,可以在开始监控前发现。

  * `--command=status`
  * `--host=(主库的主机名)`
  * `--ip=(主库的 IP 地址)`


### report_script

你可能想在故障切换完成或因错误结束时发送报告(即电子邮件)。`report_script` 可以用于此目的。MHA Manager 传入以下参数。

  * `--orig_master_host=(已死主库的主机名)`
  * `--new_master_host=(新主库的主机名)`
  * `--new_slave_hosts=(新从库的主机名,以逗号分隔)`
  * `--subject=(邮件主题)`
  * `--body=(正文)`

默认参数为空,所以 MHA Manager 默认不调用任何东西。

示例脚本位于 (MHA Manager 包)/samples/scripts/send_report。示例脚本在 MHA Manager 的 tar 包和 GitHub 分支里都有。

### init_conf_load_script

当你不希望在配置文件中以明文形式设置密码(即 password 和 repl_password)时,可以使用这个脚本。通过从这个脚本返回 "name=value" 对,可以覆盖全局配置文件的参数。示例脚本:

```
    #!/usr/bin/perl

    print "password=$ROOT_PASS\n";
    print "repl_password=$REPL_PASS\n";
```

默认参数为空,所以 MHA Manager 默认不调用任何东西。
