* [常见问题](#常见问题)
  * [支持哪些 MySQL 版本?](#支持哪些-mysql-版本)
  * [支持哪些操作系统?](#支持哪些操作系统)
  * [MHA 可靠吗?](#mha-可靠吗)
  * [你们提供 MHA 的商业支持吗?](#你们提供-mha-的商业支持吗)
  * [支持基于行的 binlog 格式吗?](#支持基于行的-binlog-格式吗)
  * [MHA 能在云环境上工作吗?](#mha-能在云环境上工作吗)
  * [还有没有其他做同样事情的方案?](#还有没有其他做同样事情的方案)
  * [能不能提升特定服务器为新主库?](#能不能提升特定服务器为新主库)
  * [能不能用 MHA 做手动交互式故障切换?](#能不能用-mha-做手动交互式故障切换)
  * [什么时候 MHA Manager 不做故障切换?](#什么时候-mha-manager-不做故障切换)
  * [哪些主机不会被选为新主库?](#哪些主机不会被选为新主库)
  * [哪些主机会被选为新主库?](#哪些主机会被选为新主库)
  * [如何让 MHA Manager 节点本身高可用?](#如何让-mha-manager-节点本身高可用)
  * [添加或移除 MySQL 服务器时,需要做什么?](#添加或移除-mysql-服务器时需要做什么)
  * [我不想在配置文件中写明文密码。](#我不想在配置文件中写明文密码)
  * [如何在配置文件中设置主库主机?](#如何在配置文件中设置主库主机)
  * [如果在执行故障切换时,purge_relay_logs 清理了必需的中继日志怎么办?](#如果在执行故障切换时purge_relay_logs-清理了必需的中继日志怎么办)

# 常见问题

## 支持哪些 MySQL 版本?

支持 MySQL 5.0 及更高版本。**不支持** MySQL 4.1 及更低版本。

MHA 也透明地支持 5.6+ 的系统表复制信息(在系统表里管理中继日志位置)。

## 支持哪些操作系统?

MHA 支持所有 Linux 发行版。在其他 UNIX 平台上应该也能工作,但尚未测试。**不支持** Windows。

## MHA 可靠吗?

是的,只要你用的是两层(常规的主从)复制。在两层复制中,主库的 binlog 文件和位置写在从库的中继日志里(详见[幻灯片第 17 页及之后](http://www.slideshare.net/matsunobu/automated-master-failover/17)),所以它起到全局事务 ID 的作用。因此只要从库服务器还活着,MHA 就能通过解析中继日志识别精确的起始位置。默认情况下,除非所有从库都活着,MHA 不会开始故障切换,所以 MHA 工作时就应该是可靠的。

## 你们提供 MHA 的商业支持吗?

是的,[SkySQL](http://www.skysql.com/en/index) 提供 MHA 的商业支持。

> 译者注(原文无此段):SkySQL 后来更名为 MariaDB Corporation,上方的原链接可能已失效。

## 支持基于行的 binlog 格式吗?

是的。支持所有 binlog 格式,包括基于语句的(SBR)、基于行的(RBR)和混合的(mixed)。一个已知问题是,当主库在执行完基于语句 binlog 的大 LOAD DATA 后立即失败,恢复可能失败。在基于语句的 binlog 中使用 LOAD DATA 已在 MySQL 中被弃用,所以请不要使用它。

## MHA 能在云环境上工作吗?

如果你有 root 账户,就能用。MHA 需要 MySQL 服务器上的 OS 账户,以便读取 binlog 或中继日志,并生成工作文件。读取 binlog/中继日志通常需要 mysql 或 root OS 用户账户。如果你的云服务不提供 OS 账户,MHA 就不能在那里使用。MHA 不依赖虚拟 IP 地址。所以即使云厂商不提供很多虚拟 IP 地址,你也可以使用 MHA。

## 还有没有其他做同样事情的方案?

据我所知,没有。如果你只有一个主库和一台从库,"某些从库落后于最新从库"的情况永远不会发生,所以自动故障切换就容易多了。在云环境中,Amazon RDS 的 Multi-AZ 提供了这样的功能。但请记住,只用一台从库会带来很多潜在问题。

## 能不能提升特定服务器为新主库?
(我不想提升某些服务器,因为它们没那么稳定)

可以。看 [candidate_master](Parameters.md#candidate_master) 和 [no_master](Parameters.md#no_master) 参数。

## 能不能用 MHA 做手动交互式故障切换?

可以。看 [masterha_master_switch](masterha_master_switch.md) 命令。

## 什么时候 MHA Manager 不做故障切换?

当一台或多台从库服务器不存活,或处于下面描述的某些情况时,MHA 不会启动故障切换。

"不存活"意味着:

  * 无法通过 MySQL 连接
  * SQL 线程无法启动并报错
  * 无法通过 SSH 连接(仅在需要应用差异中继日志事件时)

例如,如果某台从库因 duplicate key 错误停止,MHA 不会启动故障切换。这是因为这种 SQL 错误无法自动解决,需要 DBA 手工修复。由 MySQL/OS/硬件故障引起的主库故障不会导致 SQL 线程停止(除非你用的是过时有 bug 的 MySQL 版本),所以这种场景不应该发生。

如果你在配置文件里为每台主机设置了 [ignore_fail](Parameters.md#ignore_fail) 参数,即使某些主机不存活,MHA 也会启动故障切换。

MHA 在以下情况下也不会启动故障切换。

  * 当从库之间的 binlog 或中继日志过滤规则(`binlog-do-db`、`replicate-do-db` 等)不一致
  * 上次故障切换失败。这种情况下,故障切换错误文件会在 workdir 下创建。删除它并重启手动故障切换
  * 上次故障切换完成得太近(默认 8 小时,可以通过设置 `--last_failover_minute=(分钟)` 修改)。这种情况下,MHA Manager 不做故障切换,因为很可能问题无法只靠再做一次故障切换解决

## 哪些主机不会被选为新主库?

以下主机**不会**被选为新主库。

  * 在配置文件中设置了 `no_master=1`
  * MySQL 中没有启用 log-bin
  * 主 MySQL 版本(5.0/5.1/..)不是所有从库中最老的
  * SQL 线程延迟严重。如果目标从库的 `Relay_Master_Log_File` 落后于最新从库的 `Master_Log_File`,或者 `Exec_Master_Log_Pos` 落后于最新从库的 `Read_Master_Log_Pos` 超过 100,000,000,MHA 认为目标从库延迟严重

## 哪些主机会被选为新主库?

如果主机满足上述条件,新主库按以下规则确定。

  * 如果你在某些主机上设置了 `candidate_master=1`,它们会被优先。
    * 如果它们中某些是最新的(收到了最新 binlog 事件的从库),该主机被选为新主库
    * 如果多台主机都是最新的,新主库按"配置文件中段名的字母顺序"确定。如果你有 server1、server2、server3 段,并且 server1 和 server3 都是 candidate_master 且都是最新的,server1 会被选为新主库。

  * 如果没有服务器设置 `candidate_master=1`,最新的从库会成为新主库。如果多台从库都是最新的,应用"按段名排序"的规则。

  * 如果最新的从库都不能成为新主库,某一台非最新从库会成为新主库。这里也应用"按段名排序"的规则。

  * 如果你把 [latest_priority](Parameters.md#latest_priority) 参数设为 0,"从库是不是最新"完全不影响新主库的决定。如果你想完全控制新主库的优先级(你可以在配置文件中决定规则:按段名排序),用这个参数可能会有帮助。

## 如何让 MHA Manager 节点本身高可用?

当前不支持从多个 MHA Manager 监控同一个主库。所以如果 MHA Manager 挂了,自动主库故障切换就无法启动。MHA Manager 挂了不会导致主库挂,所以问题严重程度低得多,但你可能还是想让 MHA Manager 尽可能高可用。

当前推荐的 MHA Manager HA 方案是使用常见的 active/standby 方案,比如 Pacemaker。

## 添加或移除 MySQL 服务器时,需要做什么?

当添加或移除 MySQL 服务器时,应该更新应用配置文件,以便添加新主机或删除旧主机。更新文件后,建议重启 MHA Manager。

[masterha_conf_host](masterha_conf_host.md) 在你想自动化这个过程时很有用。

## 我不想在配置文件中写明文密码。

看 [init_conf_load_script](Parameters.md#init_conf_load_script) 参数。这个参数正是为此目的而引入的。

## 如何在配置文件中设置主库主机?

你不需要在应用配置文件中设置主库主机。MHA Manager 连接配置文件中的所有主机,并自动识别当前主库服务器。

## 如果在执行故障切换时,purge_relay_logs 清理了必需的中继日志怎么办?

这种情况永远不会发生。MHA Manager 在故障切换开始时在所有从库上拿 advisory lock。`purge_relay_logs` 客户端程序在执行清理操作时也会在目标从库上拿同一个 advisory lock。
