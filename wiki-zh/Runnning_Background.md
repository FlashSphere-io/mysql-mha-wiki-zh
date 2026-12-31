# 在后台运行 MHA Manager #

默认情况下,`masterha_manager` 在前台运行。你可以这样在后台运行 `masterha_manager`:

```
    manager_host$ nohup masterha_manager --conf=/etc/app1.cnf < /dev/null > /var/log/masterha/app1/app1.log 2>&1 &
```

设置 nohup,并确保 `masterha_manager` 不从 STDIN 读取、不向 STDOUT 和 STDERR 写入。


# 用 daemontools 跑 MHA Manager

当前 MHA Manager 进程不是作为守护进程运行的。如果故障切换成功完成,或者主进程被意外终止,Manager 就会停止工作。

要作为守护进程运行,可以用 daemontools 或任何外部守护进程程序。下面是用 daemontools 运行的示例。

1. 安装 daemontools

   对于 RedHat:

   ```
   manager_host# yum install daemontools
   ```

2. 在 `/service/masterha_(app_name)/run` 下创建 run 文件

   ```
   manager_host# mkdir /service/masterha_app1
   manager_host# cat /service/masterha_app1/run
   #!/bin/sh
   exec masterha_manager --conf=/etc/app1.cnf --wait_on_monitor_error=60 --wait_on_failover_error=60 >> /var/log/masterha/app1/app1.log 2>&1
   manager_host# chmod 755 /service/masterha_app1/run
   ```

你可以用 daemontool 命令停止/重启监控。

```
## 停止监控
manager_host# svc -d /service/masterha_app1

## 启动监控
manager_host# svc -u /service/masterha_app1
```
