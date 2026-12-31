# 教程

## 简单故障切换

### 搭建普通复制环境

MHA 本身不搭建复制环境,所以你需要自己配置复制。换句话说,你可以在已有复制环境的基础上部署 MHA。

举个例,假设有 4 台主机:host1、host2、host3、host4。当前主库跑在 host1 上,两台从库跑在 host2 和 host3 上。所以 MySQL 服务器在 host1、host2、host3 上跑。我们在 host4(manager_host)上跑 MHA Manager。

### 在 host1-host4 上安装 MHA Node

参见[安装 MHA Node](Installation.md#安装-mha-node)。

### 在 host4(manager_host)上安装 MHA Manager

参见[安装 MHA Manager](Installation.md#安装-mha-manager)。MHA Manager 依赖 MHA Node 包,所以在 Manager 服务器上也要装 MHA Node。

### 创建配置文件

下一步是在 MHA Manager 上创建配置文件。参数包括每台 MySQL 服务器的主机名、MySQL 用户名和密码、MySQL 复制用户名和密码、工作目录名等。所有参数在 [Parameters](Parameters.md) 页面有详细说明。

```
    manager_host$ cat /etc/app1.cnf

    [server default]
    # mysql user and password
    user=root
    password=mysqlpass
    ssh_user=root
    # working directory on the manager
    manager_workdir=/var/log/masterha/app1
    # working directory on MySQL servers
    remote_workdir=/var/log/masterha/app1

    [server1]
    hostname=host1

    [server2]
    hostname=host2

    [server3]
    hostname=host3
```

注意,你不需要指定 host1 是当前主库。MHA 会自动检测当前主库。

### 检查 SSH 连接

MHA Manager 内部通过 SSH 调用 MHA Node 包里的程序。MHA Node 程序也会通过 SSH(scp)把差异中继日志文件发送到其他非最新从库。为了让这些流程非交互,需要设置 SSH 公钥认证。MHA Manager 提供了一个简单的检查程序 `masterha_check_ssh`,可以验证非交互式 SSH 连接是否在节点间互通。

```
    # masterha_check_ssh --conf=/etc/app1.cnf

    Sat May 14 14:42:19 2011 - [warn] Global configuration file /etc/masterha_default.cnf not found. Skipping.
    Sat May 14 14:42:19 2011 - [info] Reading application default configurations from /etc/app1.cnf..
    Sat May 14 14:42:19 2011 - [info] Reading server configurations from /etc/app1.cnf..
    Sat May 14 14:42:19 2011 - [info] Starting SSH connection tests..
    Sat May 14 14:42:19 2011 - [debug]  Connecting via SSH from root@host1(192.168.0.1) to root@host2(192.168.0.2)..
    Sat May 14 14:42:20 2011 - [debug]   ok.
    Sat May 14 14:42:20 2011 - [debug]  Connecting via SSH from root@host1(192.168.0.1) to root@host3(192.168.0.3)..
    Sat May 14 14:42:20 2011 - [debug]   ok.
    Sat May 14 14:42:21 2011 - [debug]  Connecting via SSH from root@host2(192.168.0.2) to root@host1(192.168.0.1)..
    Sat May 14 14:42:21 2011 - [debug]   ok.
    Sat May 14 14:42:21 2011 - [debug]  Connecting via SSH from root@host2(192.168.0.2) to root@host3(192.168.0.3)..
    Sat May 14 14:42:21 2011 - [debug]   ok.
    Sat May 14 14:42:22 2011 - [debug]  Connecting via SSH from root@host3(192.168.0.3) to root@host1(192.168.0.1)..
    Sat May 14 14:42:22 2011 - [debug]   ok.
    Sat May 14 14:42:22 2011 - [debug]  Connecting via SSH from root@host3(192.168.0.3) to root@host2(192.168.0.2)..
    Sat May 14 14:42:22 2011 - [debug]   ok.
    Sat May 14 14:42:22 2011 - [info] All SSH connection tests passed successfully.
```

如果 `masterha_check_ssh` 因错误或认证请求停止,说明 SSH 配置对 MHA 来说无效,需要修复后重试。最可能的原因是 SSH 公钥认证没设置好。

### 检查复制配置

要让 MHA 工作,配置文件中定义的所有 MySQL 主库和从库都必须正确工作。MHA Manager 提供了 [masterha_check_repl](masterha_check_repl.md) 命令,可以快速检查复制健康状况。

```
    manager_host$ masterha_check_repl --conf=/etc/app1.cnf
    ...
    MySQL Replication Health is OK.
```

如果这里有任何错误,看日志修复。当前主库不能是从库,所有其他从库必须从主库复制。可以参考 [TypicalErrors](TypicalErrors.md) 页面来修复设置错误。

### 启动 Manager

MySQL 复制已经配置好,MHA Node 和 MHA Manager 都装好了,SSH 公钥认证也配置好了。下一步是启动 MHA Manager。可以用 [masterha_manager](masterha_manager.md) 命令启动 MHA Manager。

```
    manager_host$ masterha_manager --conf=/etc/app1.cnf
    ....
    Sat May 14 15:58:29 2011 - [info] Connecting to the master host1(192.168.0.1:3306) and sleeping until it doesn't respond..
```

如果所有配置都有效,[masterha_manager](masterha_manager.md) 会一直检查 MySQL 主库的可用性,直到主库宕机。如果 [masterha_manager](masterha_manager.md) 在开始监控主库前就因错误停止了,看错误日志修复配置。所有日志默认打印到标准错误(STDERR),但可以通过 ["manager_log" 配置参数](Parameters.md#manager_log) 修改。典型错误是 MySQL 复制配置无效,或者 ssh_user 权限不够(最低要求是对中继日志的读权限和对 remote_workdir 的写权限)。

默认情况下,[masterha_manager](masterha_manager.md) 在前台运行。如果向 masterha_manager 发送 SIGINT(按 Ctrl+C),masterha_manager 会停止监控并退出。

### 检查 Manager 状态

MHA Manager 监控 MySQL 主库后,在主库不可达或 Manager 自己终止前,不会再输出任何东西。你可能想检查 MHA Manager 是否真的工作正常。[masterha_check_status](masterha_check_status.md) 命令可以用来检查当前 MHA Manager 的状态。示例:

```
    manager_host$ masterha_check_status --conf=/etc/app1.cnf
    app1 (pid:5057) is running(0:PING_OK), master:host1
```

"app1" 是 MHA 内部处理的应用名,它是配置文件名的前缀。

如果 Manager 停止或配置文件无效,会返回以下错误:

```
    manager_host$ masterha_check_status --conf=/etc/app1.cnf
    app1 is stopped(1:NOT_RUNNING).
```

### 停止 Manager

可以用 [masterha_stop](masterha_stop.md) 命令停止 MHA Manager。

```
    manager_host$ masterha_stop --conf=/etc/app1.cnf
    Stopped app1 successfully.
```

如果停不下来(比如挂住了),加 `--abort` 参数。

理解了怎么停止之后,我们再重新启动 [masterha_manager](masterha_manager.md)。

### 测试主库故障切换

现在 MHA Manager 正在监控 MySQL 主库可用性。下一步,我们来测试主库故障切换是否正常工作。模拟这个最简单的方法是在主库上直接 kill mysqld。

```
    host1$  killall -9 mysqld mysqld_safe
```

在某些发行版(如 Ubuntu)上,mysqld 会被 angel 进程自动重启。如果 mysqld 重启得很快(几秒钟),在 MHA 启动故障切换之前 ping 就会重新成功。这种情况下,故障切换不会启动。如果 mysqld 重启时间较长(比如 InnoDB crash recovery 要 2 分钟),故障切换就会启动。

如果在测试时 kill mysqld 有困难,或者想测试 Linux 内核侧的问题,触发内核 panic 也很简单。

```
    host1#  echo c > /proc/sysrq-trigger
```

查看 MHA Manager 上的日志,验证 host2 成为新主库,host3 从 host2 复制。

故障切换完成(或因错误结束)后,MHA Manager 进程会停止。这是预期行为。如果想长期运行 MHA Manager,请阅读["在后台运行 MHA Manager"](Runnning_Background.md) 一节。

## 下一步

到这里,我们已经覆盖了主库故障切换的基本测试。在实际中,你可能还想做下面这些事:

  * **通过两条或多条网络路径检查 MySQL 主库可用性**
    详见 [secondary_check_script 参数](Parameters.md#secondary_check_script)。

  * **写主库 IP 故障切换脚本**
    在上面的教程里,新主库的 IP 地址(host2 的 IP)从已死主库的 IP(host1 的 IP)换了。所以应用必须改主库 IP。这有点麻烦。解决办法是用 [master_ip_failover_script 参数](Parameters.md#master_ip_failover_script)。你可以写任何程序来更新主库 IP,比如接管虚拟 IP、更新全局目录数据库等。MHA Manager 包里包含了示例脚本(参见 (MHA Manager 目录)/samples/scripts/master_ip_failover)。示例脚本在 MHA Manager 的 tar 包和 GitHub 分支里都有。

  * **在后台运行 MHA Manager**
    详见 [Runnning_Background](Runnning_Background.md) 页面。

  * **关闭 MySQL 主库以避免脑裂**
    详见 [shutdown_script 参数](Parameters.md#shutdown_script) 和 MHA Manager 包里 (MHA Manager 目录)/samples/scripts/power_manager 中的示例脚本。

  * **故障切换完成后发邮件**
    详见 [report_script 参数](Parameters.md#report_script) 和 MHA Manager 包里 (MHA Manager 目录)/samples/scripts/send_report 中的示例脚本。

  * **故障切换错误和手动故障切换测试**

    你可能想测试故障场景。参见下面的示例:

    ```
        terminal1# masterha_manager --conf=/etc/app1.cnf
        terminal2# mysql -hhost2 db1 -e "insert into t1 values (100, 100, 100)"
        terminal2# mysql -hhost1 db1 -e "insert into t1 values (100, 100, 100)"
        检查复制因错误停止
        kill master
        检查主库故障切换不工作
        mysql_host2> set global slave_sql_skip_counter=1;
        mysql_host2> start slave;
        检查复制重新开始

        测试手动故障切换
        # 移除错误文件
        # rm -f /var/log/masterha/mha_test50/mha_test50.failover.error
        # masterha_master_switch  --master_state=dead --conf=/path/to/conf --dead_master_host=host1
    ```
