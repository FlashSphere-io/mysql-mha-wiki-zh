# MHA 在监控和故障切换时做了什么

下面是 MHA([masterha_manager](masterha_manager.md))在主库监控和故障切换时的基本流程。

## 验证复制配置和识别当前主库

  * 通过连接配置文件中描述的所有主机来识别当前主库。你不必指定哪台是当前主库。MHA 自动检查复制配置并识别当前主库。>(注意:MHA 本身不搭建复制环境(即添加/删除从库)。MHA 在已有复制环境上监控主库)

  * 如果任何从库在这一步已经挂了,出于安全考虑脚本会中止(如果任何从库挂了,MHA 当然无法恢复它)。

  * 如果每台 MySQL 服务器上(MHA Node)没有装必要的脚本,MHA 会在这一步中止,不会开始监控。

## 监控主库

  * 等待当前主库死亡

    在这一步,MHA 不监控从库。停止/重启/添加/移除从库对当前正在监控的 MHA 没有影响。当你添加/移除从库时,应更新配置文件并最好重启 MHA。

## 检测主库故障

  * 如果 MHA 连续三次无法连接主库,就进入这一步

  * 如果在配置文件中设置了 [secondary_check_script](Parameters.md#secondary_check_script) 参数,MHA 会调用该脚本来二次确认主库真的死了

> 下面这些步骤也由 [masterha_master_switch](masterha_master_switch.md) 命令执行。你可以对 masterha_manager 使用相同的参数。

## 再次验证从库配置

  * 再次读取配置文件,连接所有主机,验证当前主库已死,所有其他从库从已死主库复制。如果检测到任何无效的复制配置(即某些从库从不同的主库复制),MHA 在这里因错误停止。你可以通过在配置文件中设置 [ignore_fail](Parameters.md#ignore_fail) 参数来改变这个行为。

    这是出于安全考虑。因为从 [masterha_manager](masterha_manager.md) 启动到这时可能已经过了很长时间(几周/几个月),复制配置可能已经改变,所以一般推荐进行二次检查。

  * 检查上次故障切换状态

    如果上次故障切换因错误结束,或者上次故障切换完成得太近,MHA 在这里停止,不会开始故障切换。你可以通过 ignore_last_failover 和 wait_on_failover_error 参数改变这个行为,这两个参数是 [masterha_manager](masterha_manager.md) 命令的参数。

## 关闭已死主库(可选)

  * 如果在配置文件中定义了 [master_ip_failover_script](Parameters.md#master_ip_failover_script) 和/或 [shutdown_script](Parameters.md#shutdown_script),MHA 会调用这些脚本。
    * 停用当前主库的 IP 地址
  * 关闭已死主库的电源,以避免脑裂

## 恢复新主库

  * 如果可能,从崩溃的主库保存 binlog 事件

    * 如果已死主库通过 SSH 可达,从最新从库的 end_log_pos(Read_Master_Log_Pos)复制 binlog

  * 确定新主库
    * 基于配置文件设置和当前 MySQL 设置
    * 如果你有一些主机作为候选主库,在配置文件中设置 [candidate_master=1](Parameters.md#candidate_master)。
    * 如果你有一些主机永远不应该作为主库,在配置文件中设置 [no_master=1](Parameters.md#no_master)。

  * 识别最新从库(收到最新中继日志的从库)

  * 恢复并提升新主库
    * 为新主库生成差异 binlog/中继日志事件
    * 把日志事件应用到新主库
    * 如果这一步发生任何错误(即 duplicate key 错误),MHA 中止,下面的恢复步骤(包括恢复其他从库)不会进行

## 激活新主库

  * 如果在配置文件中定义了 [master_ip_failover_script](Parameters.md#master_ip_failover_script),MHA 会调用该脚本
    * 你可以在这里做任何事,比如激活当前主库的 IP 地址、创建有权限的用户等

## 恢复其他从库

  * 恢复其他从库
    * 并行向从库生成差异 binlog/中继日志事件
    * 并行向从库应用日志事件
    * 从新主库开始复制
    * 即使在这一步发生恢复错误(即从库 3 上的 duplicate key 错误),MHA 也不会中止。失败的从库不会从新主库复制,但其他成功恢复的从库可以开始复制。

## 通知(可选)

  * 如果在配置文件中定义了 [report_script](Parameters.md#report_script),MHA 会调用该脚本。你可以做任何想做的事,例如:
    * 发送邮件
    * 在新主库上禁用计划备份任务
    * 更新内部管理工具状态等


# MHA 在在线(快速)主库切换时做了什么

> 下面的步骤可以通过 [masterha_master_switch](masterha_master_switch.md) 命令(带 `--master_state=alive` 参数)执行。

## 验证复制配置和识别当前主库

  * 通过连接配置文件中描述的所有主机来识别当前主库(注意:MHA 本身不搭建复制环境(即添加/删除从库)。MHA 在已有复制环境上监控主库)

  * 在当前主库上执行 FLUSH TABLES(可选)。这是为了减少后面要执行的 FLUSH TABLES WITH READ LOCK 的代价(时间)

  * 检查既没有 MHA 主库监控也没有故障切换在运行

  * 检查是否满足以下条件
    * 所有从库上的 IO 线程都在运行
    * 所有从库上的 SQL 线程都在运行
    * 所有从库的 `Seconds_Behind_Master` 都小于 2(秒)(可以通过 `--running_updates_limit=(秒数)` 参数修改)
    * 在主库上,`show processlist` 输出中没有任何 update 查询耗时超过 2 秒

## 识别新主库

  * 新主库主机可以通过 `--new_master_host` 参数设置。否则从配置文件中自动识别新主库。
  * 原主库和新主库的 binlog 过滤规则(`binlog-do-db` 和 `binlog-ignore-db`)必须一致。

## 拒绝在当前主库上写

  * 如果在配置文件中定义了 [master_ip_online_change_script](Parameters.md#master_ip_online_change_script) 参数,MHA 会调用该脚本。
    * 你可以在这里优雅地阻塞写(比如删除可写用户、执行 `SET GLOBAL read_only=1` 等)
  * 在当前主库上执行 `FLUSH TABLES WITH READ LOCK` 以阻塞所有写(可以通过 `--skip_lock_all_tables` 参数跳过)

## 等待所有从库追上复制

  * 这里使用 `MASTER_LOG_POS()` 函数

## 授权新主库可写

  * 执行 `SHOW MASTER STATUS` 以识别新主库的当前 binlog 文件和位置
  * 如果在配置文件中定义了 [master_ip_online_change_script](Parameters.md#master_ip_online_change_script) 参数,MHA 会调用该脚本。你可以创建可写用户、执行 `SET GLOBAL read_only=0` 等。

## 切换所有其他从库上的复制

  * 并行执行 CHANGE MASTER、START SLAVE
