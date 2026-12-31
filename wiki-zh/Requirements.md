# 系统要求和限制

要让 MHA 真正工作,你需要确认以下设置。大部分设置在启动 [masterha_manager](masterha_manager.md) 或 [masterha_check_repl](masterha_check_repl.md) 时会自动检查。

# SSH 公钥认证

MHA Manager 内部通过 SSH 连接到 MySQL 服务器。最"新"从库上的 MHA Node 也会通过 SSH(scp)把中继日志文件发送到其他从库。为了让这些流程自动化,通常建议启用免密码短语的 SSH 公钥认证。

你可以用 MHA Manager 里的 `masterha_check_ssh` 命令检查 SSH 连接是否正常。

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

当你用 `masterha_secondary_check` 脚本检查额外的网络连通性时,你也要确认从 MHA Manager 到远端主机的 SSH 公钥访问可用。

MHA Manager 内部并行执行恢复。在生成差异中继日志文件时,MHA 通过 SSH 并行连接到最新从库,生成差异中继日志并发送到非最新从库。如果你有几十台从库,或把几十个 MySQL 实例合并到单台 OS 上,sshd 可能会拒绝 SSH 连接请求,这会导致从库恢复错误。要避免这个问题,可以调高 `/etc/ssh/sshd_config` 中的 MaxStartups 参数(默认 10),然后重启 sshd。

# 操作系统

MHA 只在 Linux 上测试过。

# 单可写主库 + 多从库(或只读主库)

MHA 在主库崩溃时会修复从库之间的一致性问题。此外,MHA 会尝试从崩溃主库保存未发送的 binlog 事件,并把事件应用到所有从库。如果你只有一台从库,就不必关心从库之间的一致性问题。

即使你只用一台从库,只要崩溃的主库能通过 SSH 访问,MHA 仍然能通过保存崩溃主库的事件带来好处。但用半同步复制也能解决这个问题。

从 MHA Manager 0.52 开始,支持多主复制配置。下面是让 MHA 与多主一起工作的一些注意事项:

  * 只允许一个主用主库(可写)。其他 MySQL 主库上必须设置全局变量 "read-only=1"。
  * 默认情况下,所有被管理的服务器(MHA 配置文件中定义的)应该在两层复制通道里。详见下文。

在 MHA Manager 0.52 之前,MHA 会检查所有被管理的主机,只有在所有从库都从同一台主库复制时,才会开始监控/故障切换。也就是说,MHA **不支持**多主配置。一般来说,只要 MHA 是用来做自动故障切换的,用多主配置的理由很有限,比如在线 schema 变更。如果你想临时用多主配置(只是为了做 schema 变更),可以先停掉 MHA,在操作期间配置多主。操作完成后,重新恢复成单主多从配置,然后重启 MHA。

# 三层及以上复制环境的管理

MHA 默认不支持三层及以上的复制结构(即 Master1 -> Master2 -> Slave3)。

MHA 只对直接从当前主用主库复制的从库做故障切换和恢复。MHA 可以管理 master1 和 master2,并在 master1 崩溃时把 master2 提升为主库,但 MHA 不能监控和恢复 slave3,因为 slave3 是从不同的主库(master2)复制的。要让 MHA 在这种结构下工作,可以按下面任一方式配置:

  * 只在 MHA 配置文件中设置主库和第二层主机(本例中是 master1 和 master2)
  * 用 ["multi_tier_slave=1"](Parameters.md#multi_tier_slave) 参数,并在 MHA 配置文件中设置所有主机

不管哪种方式,MHA 都只管理主用主库和第二层从库。这仍然非常有用,因为主用主库(master1)崩溃时,可以自动从 master1 切到 master2,第三层从库仍然可以工作。详见 [UseCases](UseCases.md#三层复制) 页面。


# MySQL 5.0 或更高版本

MHA 支持 MySQL 5.0 或更高版本。**不支持** MySQL 4.1 及更早版本。这是因为从 MySQL 5.0 开始,binlog 格式变了(叫 binlog v4 格式)。MHA 解析 binlog 来识别目标中继日志位置时,binlog 格式必须是 v4,所以 MySQL 4.1 在这里不行。

MySQL 5.0 及以上版本的 mysqlbinlog 也要求 binlog 格式为 v4。

值得一提的是,早期版本的 MySQL 在 MySQL 复制处理上存在一些严重问题,所以强烈建议用更高版本。尤其是 MySQL 5.0.60 之前的版本,建议升级。

# MySQL 5.1+ 请用 mysqlbinlog 5.1+

MHA 用 mysqlbinlog 把 binlog 事件应用到目标从库。如果主库用行格式,行事件就写在 binlog 里。这种 binlog 只能由 MySQL 5.1 或更高版本的 mysqlbinlog 解析,因为 MySQL 5.0 的 mysqlbinlog 不支持行格式。

mysqlbinlog(以及 mysql)的版本可以这样检查:

```
    [app@slave_host1]$  mysqlbinlog --version
    mysqlbinlog Ver 3.3 for unknown-linux-gnu at x86_64
```

如果 mysqlbinlog 是 MySQL 5.1 自带的,版本应该是 3.3 或更高。

MHA 内部会检查所有从库上的 MySQL 和 mysqlbinlog 版本。如果 mysqlbinlog 是 3.2 或更早,而 MySQL 是 5.1 或更高,MHA 会在开始监控前因错误停止。

# 候选主库必须启用 log-bin

如果当前从库没有设置 log-bin,它们显然不能成为新主库。

MHA Manager 内部会检查 log-bin 设置,不会把它们提升为新主库。如果当前从库都没有设置 log-bin,MHA Manager 不会继续执行故障切换。

# 所有服务器的 binlog 和中继日志过滤规则必须一致

所有 MySQL 服务器上的复制过滤规则(binlog-do-db、replicate-ignore-db 等)必须相同。MHA 在启动时会检查过滤规则,如果各服务器之间不一致,就不会启动监控或故障切换。

# 候选主库上必须存在复制用户

主库故障切换完成后,所有其他从库会执行 `CHANGE MASTER TO` 语句。

要启动复制,新主库上必须存在一个复制用户(具有 REPLICATION SLAVE 权限)。

# 保留中继日志并定期清理

默认情况下,从库上的中继日志在 SQL 线程执行完后会自动删除。但在恢复其他从库时,这些中继日志可能还会被用到。

所以你需要禁用自动中继日志清理,并定期清理旧的中继日志。

但是手工清理中继日志时要注意复制延迟问题。在 ext3 文件系统上,删除大文件需要的时间很长,这会导致严重的复制延迟。为了避免复制延迟,可以先创建中继日志的硬链接。

详见[这两张](http://www.slideshare.net/matsunobu/automated-master-failover/26)[幻灯片](http://www.slideshare.net/matsunobu/automated-master-failover/27)。

## purge_relay_logs 脚本

MHA Node 提供了命令行工具 `purge_relay_logs` 来做这件事。

`purge_relay_logs` 实现了上面幻灯片里描述的所有操作。也就是说,它创建硬链接,执行 "SET GLOBAL relay_log_purge=1",等几秒钟让 SQL 线程切换到新的中继日志(只要它落后得足够多),然后执行 "SET GLOBAL relay_log_purge=0"。

`purge_relay_logs` 接受以下参数。`purge_relay_logs` 内部连接到 MySQL 从库服务器,所以需要 MySQL 认证参数。

  * `--user`
    MySQL 用户名。默认是 root。

  * `--password`
    MySQL 密码,对应 `--user`。默认是空。

  * `--host`
    MySQL 主机名。默认是 127.0.0.1。`--host` 必须是跑 `purge_relay_logs` 的同一台服务器。例如,如果在 host1 上传入 `--host=host2`,`purge_relay_logs` 会中止。如果在 host1 上有虚拟主机名 vhost1,那么在 host1 上传入 `--host=vhost1` 是有效的,`purge_relay_logs` 不会中止。

  * `--port`
    MySQL 端口号。默认是 3306。

  * `--workdir`
    临时目录,用于创建和删除硬链接的中继日志。脚本成功执行后,硬链接的中继日志文件会被删除。默认是 `/var/tmp`。
    如果中继日志文件在不同于 `/var/tmp` 的 OS 分区上,你需要显式设置这个参数。这是因为不同 OS 分区之间不能创建硬链接(会报 "Invalid cross-device link" 错误)。这种情况下,把 `--workdir` 设到与中继日志文件所在 OS 分区相同的目录。

  * `--disable_relay_log_purge`
    默认情况下,如果 MySQL 中 `relay_log_purge` 是 ON(1),`purge_relay_logs` 脚本会什么都不做就退出。所以 `relay_log_purge` 仍然是 ON(1)。设置 `--disable_relay_log_purge` 后,`purge_relay_logs` 脚本不会退出,而是自动把 `relay_log_purge` 设为 0。脚本执行完后,`relay_log_purge` 变成 OFF(0)。

## 调度运行 purge_relay_logs 脚本

`purge_relay_logs` 删除中继日志时不会阻塞 SQL 线程。

中继日志需要定期清理(比如每天一次、每 6 小时一次等),所以 `purge_relay_logs` 应该由任务调度器在每台从库服务器上定期调用。

例如,可以这样从 cron 调用 `purge_relay_logs`:

```
    [app@slave_host1]$ cat /etc/cron.d/purge_relay_logs
    # purge relay logs at 5am
    0 5 * * * app /usr/bin/purge_relay_logs --user=root --password=PASSWORD --disable_relay_log_purge >> /var/log/masterha/purge_relay_logs.log 2>&1
```

建议在不同从库上错开 cron 时间。如果所有从库同时调用 `purge_relay_logs`,崩溃时可能没有从库有必需的中继日志事件。

# 不要在基于语句的 binlog 中使用 LOAD DATA INFILE

当主库在执行完基于语句 binlog 的 `LOAD DATA INFILE` 之后立即崩溃时,如果你用的是非事务性存储引擎,或 MySQL 版本过老(如 5.0.45 等),MHA 可能无法生成差异中继日志事件。在 SBR 中用 `LOAD DATA INFILE` 存在一些已知问题,且从 MySQL 5.1 起就被弃用。`LOAD DATA INFILE` 还会导致严重的复制延迟,所以没有用它的充分理由。

如果你想用 LOAD DATA,更推荐的做法是:

```
SET sql_log_bin=0; LOAD DATA … ; SET sql_log_bin=1;
```
