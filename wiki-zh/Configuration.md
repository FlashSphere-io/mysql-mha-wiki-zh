* [写应用配置文件](#写应用配置文件)
* [写全局配置文件](#写全局配置文件)
* [Binlog server](#binlog-server)

## 写应用配置文件

要让 MHA 工作,你需要创建一个配置文件并设置参数。参数包括每台 MySQL 服务器的主机名、MySQL 用户名和密码、工作目录名等。所有参数在 [Parameters](Parameters.md) 页面有说明。

下面是一个配置文件的示例。

`manager_host$ cat /etc/app1.cnf`

```
    [server default]
    # mysql user and password
    user=root
    password=mysqlpass
    # working directory on the manager
    manager_workdir=/var/log/masterha/app1
    # manager log file
    manager_log=/var/log/masterha/app1/app1.log
    # working directory on MySQL servers
    remote_workdir=/var/log/masterha/app1

    [server1]
    hostname=host1

    [server2]
    hostname=host2

    [server3]
    hostname=host3
```

所有参数必须遵循 `param=value` 的语法。例如,下面的参数写法是错误的。

```
    [server1]
    hostname=host1
    # 错误:必须是 "no_master=1"
    no_master
```

应用作用域的参数应该写在 `[server default]` 块里。在 `[serverN]` 块里,应该设置本地作用域的参数。`hostname` 是必填的本地作用域参数,所以必须写在这里。块名必须以 "server" 开头。在内部,服务器配置按块名排序,而 MHA 决定新主库时这个排序顺序是有影响的(详见 [FAQ](FAQ.md))。

## 写全局配置文件

如果你打算从一台 Manager 服务器管理多个 MySQL 应用((master, slaves) 对),建一个全局配置文件会让配置工作轻松很多。写在全局配置文件里的参数,就不必在每个应用里都设置一遍。如果在 `/etc/masterha_default.cnf` 创建文件,MHA Manager 脚本会自动把它当作全局配置文件读取。

可以在全局配置文件里设置应用作用域的参数。例如,如果所有 MySQL 服务器上的管理用户名和密码都一样,就可以把 `user` 和 `password` 写在这里。

### 全局配置示例:

> 全局配置文件 (`/etc/masterha_default.cnf`)

```
    [server default]
    user=root
    password=rootpass
    ssh_user=root
    master_binlog_dir= /var/lib/mysql
    remote_workdir=/data/log/masterha
    secondary_check_script= masterha_secondary_check -s remote_host1 -s remote_host2
    ping_interval=3
    master_ip_failover_script=/script/masterha/master_ip_failover
    shutdown_script= /script/masterha/power_manager
    report_script= /script/masterha/send_master_failover_mail
```

这些参数会作用于本机上运行的 MHA Manager 所监控的所有应用。

每个应用的配置文件要单独写。下面是分别配置 app1(host1-4)和 app2(host11-14)的示例。

> app1:

`manager_host$ cat /etc/app1.cnf`

```
    [server default]
    manager_workdir=/var/log/masterha/app1
    manager_log=/var/log/masterha/app1/app1.log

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
    no_master=1
```

在上面的例子里,MHA Manager 在 `/var/log/masterha/app1` 下生成工作文件(包括状态文件),日志文件是 `/var/log/masterha/app1/app1.log`。在监控其他应用时,需要设置唯一的工作目录和日志文件名。

> app2:

`manager_host$ cat /etc/app2.cnf`

```
    [server default]
    manager_workdir=/var/log/masterha/app2
    manager_log=/var/log/masterha/app2/app2.log

    [server1]
    hostname=host11
    candidate_master=1

    [server2]
    hostname=host12
    candidate_master=1

    [server3]
    hostname=host13

    [server4]
    hostname=host14
    no_master=1
```

如果在全局配置文件和应用配置文件里设置了相同的参数,以后者(应用配置)为准。

## Binlog server

从 MHA 0.56 起,MHA 支持新的 `[binlogN]` 段。在 binlog 段里,你可以定义 [mysqlbinlog 流式服务器](http://dev.mysql.com/doc/refman/5.6/en/mysqlbinlog-backup.html)。当 MHA 做基于 GTID 的故障切换时,MHA 会检查 binlog server;如果 binlog server 比其他从库更"新",MHA 在恢复之前会先把差异 binlog 事件应用到新主库。MHA 做非 GTID 模式(传统)的故障切换时,会忽略 binlog server。

下面是配置示例。

`manager_host$ cat /etc/app1.cnf`

```
    [server default]
    # mysql user and password
    user=root
    password=mysqlpass
    # working directory on the manager
    manager_workdir=/var/log/masterha/app1
    # manager log file
    manager_log=/var/log/masterha/app1/app1.log
    # working directory on MySQL servers
    remote_workdir=/var/log/masterha/app1

    [server1]
    hostname=host1

    [server2]
    hostname=host2

    [server3]
    hostname=host3

    [binlog1]
    hostname=binlog_host1

    [binlog2]
    hostname=binlog_host2
```
