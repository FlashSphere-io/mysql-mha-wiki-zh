## MHA Node 未装在一台 MySQL 服务器上

```
    ...
    Sat Jul 2 13:24:25 2011 - [info] Checking MHA Node version..
    Sat Jul 2 13:24:25 2011 - [error][/usr/lib/perl5/site_perl/5.8.5/MHA/ManagerUtil.pm, ln114] Got error when getting node version. Error:
    Sat Jul 2 13:24:25 2011 - [error][/usr/lib/perl5/site_perl/5.8.5/MHA/ManagerUtil.pm, ln115]
    bash: apply_diff_relay_logs: command not found
    Sat Jul 2 13:24:25 2011 - [error][/usr/lib/perl5/site_perl/5.8.5/MHA/ManagerUtil.pm, ln130] node version on host2 not found! Maybe MHA Node package is not installed?
     at /usr/lib/perl5/site_perl/5.8.5/MHA/MasterMonitor.pm line 276
    Sat Jul 2 13:24:25 2011 - [error][/usr/lib/perl5/site_perl/5.8.5/MHA/MasterMonitor.pm, ln316] Error happend while checking configurations. Died at /usr/lib/perl5/site_perl/5.8.5/MHA/ManagerUtil.pm line 131.
    Sat Jul 2 13:24:25 2011 - [error][/usr/lib/perl5/site_perl/5.8.5/MHA/MasterMonitor.pm, ln397] Error happened while monitoring servers.
    Sat Jul 2 13:24:25 2011 - [info] Got exit code 1 (Not master dead).
    Died at /usr/bin/masterha_manager line 59.
```

这种情况下,host2 上没有装 MHA Node 包。下载该包并安装。

## 找不到主库的 binlog ##

```
    Sat Jul 3 20:03:40 2011 - [info] Checking MHA Node version..
    Sat Jul 3 20:03:41 2011 - [info]  Version check ok.
    Sat Jul 3 20:03:41 2011 - [info] Checking SSH publickey authentication and checking recovery script configurations on the current master..
    Sat Jul 3 20:03:41 2011 - [info]   Executing command: save_binary_logs --command=test --start_file=binlog.000002 --start_pos=4 --binlog_dir=/var/lib/mysql,/var/log/mysql --output_file=/var/tmp/save_binary_logs_test --manager_version=0.50
    Sat Jul 3 20:03:41 2011 - [info]   Connecting to root@hostx(192.168.0.1)..
    Failed to save binary log: Binlog not found from /var/lib/mysql,/var/log/mysql!
     at /usr/bin/save_binary_logs line 95
            eval {...} called at /usr/bin/save_binary_logs line 59
            main::main() called at /usr/bin/save_binary_logs line 55
    Sat Jul 3 20:03:41 2011 - [error][/usr/lib/perl5/site_perl/5.8.8/MHA/MasterMonitor.pm, ln94] Master setting check failed!
    Sat Jul 3 20:03:41 2011 - [error][/usr/lib/perl5/site_perl/5.8.8/MHA/MasterMonitor.pm, ln296] Master configuration failed.
    Sat Jul 3 20:03:41 2011 - [error][/usr/lib/perl5/site_perl/5.8.8/MHA/MasterMonitor.pm, ln316] Error happend on checking configurations.  at /usr/bin/masterha_manager line 50
```

在这个例子中,主库 hostx 把 binlog 存在 `/data/mysql`(通过在 my.cnf 中设置 log-bin)。MHA 需要知道主库上的 binlog 写在哪里,以便在故障切换时保存 binlog。这可以在 [master_binlog_dir](Parameters.md#master_binlog_dir) 参数中设置,如下:

```
    [server default]
    master_binlog_dir=/data/mysql
```

## 没有授予 binlog/中继日志的读权限

```
    ...
    Sat Jul 2 13:27:21 2011 - [info] Checking SSH publickey authentication and checking recovery script configurations on the current master..
    Sat Jul 2 13:27:21 2011 - [info]   Executing command: save_binary_logs --command=test --start_file=mysqld-bin.000001 --start_pos=4 --binlog_dir=/var/lib/mysql --output_file=/var/log/masterha/save_binary_logs_test --manager_version=0.50
    Sat Jul 2 13:27:21 2011 - [info]   Connecting to app@host1(host1)..
    Failed to save binary log: Permission denied:/var/lib/mysql/mysqld-bin.000001
     at /usr/bin/save_binary_logs line 96
    Sat Jul 2 13:27:21 2011 - [error][/usr/lib/perl5/site_perl/5.8.5/MHA/MasterMonitor.pm, ln94] Master setting check failed!
    Sat Jul 2 13:27:21 2011 - [error][/usr/lib/perl5/site_perl/5.8.5/MHA/MasterMonitor.pm, ln296] Master configuration failed.
    Sat Jul 2 13:27:21 2011 - [error][/usr/lib/perl5/site_perl/5.8.5/MHA/MasterMonitor.pm, ln316] Error happend while checking configurations.  at /usr/bin/masterha_manager line 50
    Sat Jul 2 13:27:21 2011 - [error][/usr/lib/perl5/site_perl/5.8.5/MHA/MasterMonitor.pm, ln397] Error happened while monitoring servers.
    Sat Jul 2 13:27:21 2011 - [info] Got exit code 1 (Not master dead).
    Died at /usr/bin/masterha_manager line 59.
```

这种情况下,ssh_user 是 app,但 host1 上的 app 用户对 binlog 文件 `/var/lib/mysql/mysqld-bin.000001` 没有读权限。修复方法:授予 app 用户对 binlog 的读权限,或用更强的用户(如 root)做 SSH。

## 使用多主复制(不支持)

```
    ...
    Sat Jul 2 13:23:14 2011 - [error][/usr/lib/perl5/site_perl/5.8.5/MHA/ServerManager.pm, ln522] FATAL: Replication configuration error. All slaves should replicate from the same master.
    Sat Jul 2 13:23:14 2011 - [error][/usr/lib/perl5/site_perl/5.8.5/MHA/ServerManager.pm, ln1066] MySQL master is not correctly configured. Check master/slave settings
    Sat Jul 2 13:23:14 2011 - [error][/usr/lib/perl5/site_perl/5.8.5/MHA/MasterMonitor.pm, ln316] Error happend while checking configurations.  at /usr/lib/perl5/site_perl/5.8.5/MHA/MasterMonitor.pm line 243
    Sat Jul 2 13:23:14 2011 - [error][/usr/lib/perl5/site_perl/5.8.5/MHA/MasterMonitor.pm, ln397] Error happened while monitoring servers.
    Sat Jul 2 13:23:14 2011 - [info] Got exit code 1 (Not master dead).
    Died at /usr/bin/masterha_manager line 59.
```

这个错误最可能的原因是你在用多主复制。目前 MHA 不支持多主复制。详见 [Requirements 页面](Requirements.md#单可写主库--多从库或只读主库)。
