* [MHA Manager](#mha-manager)
  * [Manager 0.57 变更](#manager-057-变更)
  * [Manager 0.56 变更](#manager-056-变更)
  * [Manager 0.55 变更](#manager-055-变更)
  * [Manager 0.54 变更](#manager-054-变更)
  * [Manager 0.53 变更](#manager-053-变更)
  * [Manager 0.52 变更](#manager-052-变更)
  * [Manager 0.51 变更](#manager-051-变更)
  * [Manager 0.50 变更](#manager-050-变更)
* [MHA Node](#mha-node)
  * [Node 0.57 变更](#node-057-变更)
  * [Node 0.56 变更](#node-056-变更)
  * [Node 0.54 变更](#node-054-变更)
  * [Node 0.53 变更](#node-053-变更)
  * [Node 0.52 变更](#node-052-变更)
  * [Node 0.50 变更](#node-050-变更)

# MHA Manager

### Manager 0.57 变更
> (2015 年 5 月 31 日)

缺陷修复:
* 代码清理:连接检查时正确断开
* 屏蔽明文密码
* 检查长时间更新时忽略事件调度器
* ping insert 时使用 InnoDB

### Manager 0.56 变更
> (2014 年 4 月 1 日)

新特性:
* 支持 MySQL 5.6 GTID(如果启用了 GTID 和 auto position,MHA 自动使用 GTID 语法进行故障切换)
* 支持 MySQL 5.6 多线程从库
* 支持 MySQL 5.6 binlog checksum
* 支持 mysqlbinlog 流式主机。在某些场景下,人们用流式 mysqlbinlog 来归档 binlog。MHA 通过 `[binlog]` 段支持这种用法。它与 GTID 一起工作。如果加了 `[binlog]`,MHA 检查这些主机,如果它们比其他从库有更多 binlog 事件,MHA 在恢复时使用这些事件。
* 支持自定义 mysql 和 mysqlbinlog 路径
* 新增 `ping_type=INSERT` 用于检查主库的连通性。当主库不接受任何写时(比如磁盘错误),这很有用
* 为 master_ip_online_change_script 新增 `--orig_master_is_new_slave`、`--orig_master_ssh_user` 和 `--new_master_ssh_user`

### Manager 0.55 变更
> (2012 年 12 月 12 日)

缺陷修复:
* 如果 MySQL 密码为空,MHA 不启动。这是 0.54 中的回归 bug([详情](http://code.google.com/p/mysql-master-ha/issues/detail?id=44))

> 译者注(原文无此段):Google Code 链接已失效。

### Manager 0.54 变更
> (2012 年 12 月 1 日)

依赖:
* MHA Manager 0.54 要求 MHA Node 0.54。MHA Node 0.54 不能被 MHA Manager 0.53 或更早版本调用。

新特性:
* 为 master_ip_failover_script 支持 `--new_master_user` 和 `--new_master_port`,为 master_ip_online_change_script 支持 `--orig_master_user`、`--orig_master_password`、`--new_master_user` 和 `--new_master_password`
* 新增 `ssh_connection_timeout` 参数。默认是 5 秒。加入这个参数之前,超时是硬编码的。
* 新增 `--ignore_fail_on_start` 命令行参数,即使打了 `ignore_fail` 标记的从库宕机,masterha_monitor 也不会停止
* 支持 `--skip_change_master` 命令行参数。在主库故障切换时设置此参数,MHA 在应用完差异中继日志后退出,跳过 CHANGE MASTER 和 START SLAVE
* 新增 `--skip_disable_read_only` 命令行参数。传此参数后,MHA 跳过在新主库上执行 `SET GLOBAL read_only=0`。当你需要手工禁用只读时,这可能会很有用

缺陷修复:
* 使用 Log::Dispatch 2.30 或更高版本时,MHA 会因错误(UUV)停止
* MySQL 用户名和密码应该正确转义(包含特殊字符时原本没有正确处理)
* masterha_check_ssh 在文件不存在时不应该尝试读取

### Manager 0.53 变更
> (2012 年 1 月 9 日)

新特性:
* [Manager-Issue#12](https://github.com/yoshinorim/mha4mysql-manager/issues/12) 支持 MySQL 5.5.16 中的 RESET SLAVE ALL
* [Manager-Issue#15](https://github.com/yoshinorim/mha4mysql-manager/issues/15) 支持 `skip_reset_slave` 参数,避免在被提升的从库上运行 CHANGE MASTER TO
* [Manager-Issue#18](https://github.com/yoshinorim/mha4mysql-manager/issues/18) 除了 SELECT 之外,还通过 CONNECT 检查主库的 ping 状态
* 支持在线主库切换的 `--check_only` 参数 / [patch](https://github.com/yoshinorim/mha4mysql-manager/commit/b7ce7c7444220f2f4209dddc2c959ada027d7466)
* 支持 MySQL 5.6.3 的 `mysql --binary-mode` / [patch](https://github.com/yoshinorim/mha4mysql-manager/commit/09cf63f7ad0930bf6a9955205a3cd6ee51e76308)
* 支持 ssh_host 和 ssh_port 参数 / [patch](https://github.com/yoshinorim/mha4mysql-manager/commit/0e0bb1bccfced545dfa45e2747d8d55bf0a7b444)
* 支持 ssh_options 参数 / [patch](https://github.com/yoshinorim/mha4mysql-manager/commit/fe6b425bf323e577a065b963151aa7d4c14bd856)
* 在做在线主库切换时,MHA 检查新主库上是否有长查询。这对减少新主库负载很重要。查询时间限制可以通过 `--running_seconds_limit` 控制 / [patch](https://github.com/yoshinorim/mha4mysql-manager/commit/4bb9953fce0d11e1c22be406b24fb9904a4b0b3e)
* 在在线主库切换上执行 SIGINT 时,MHA 尝试通过 MHA 断开已建立的连接 / [patch](https://github.com/yoshinorim/mha4mysql-manager/commit/2996e082846c4c6db5a3f2182a211e0b07554baa)
* 在线主库切换时额外检查复制过滤规则 / [patch](https://github.com/yoshinorim/mha4mysql-manager/commit/051f362bf3442ac5892f1f65afc307382d13b5e2)

缺陷修复:
* [Manager-Issue#13](https://github.com/yoshinorim/mha4mysql-manager/issues/13) MHA Manager 在错误的位置查找 relay-log.info
* [Manager-Issue#14](https://github.com/yoshinorim/mha4mysql-manager/issues/14) master_ip_failover_script 的选项错误
* [Manager-Issue#17](https://github.com/yoshinorim/mha4mysql-manager/issues/17) SSH 连接健康检查的超时设置并不总是有效
* 修改 rpm spec 文件,为 64 位 RHEL6 创建有效的 rpm 包 / [patch](https://github.com/yoshinorim/mha4mysql-manager/commit/9d149aa5ea3fdea72615d12f6b83bb7e795a5e5a)
* [Manager-Issue#19](https://github.com/yoshinorim/mha4mysql-manager/issues/19) 加强更严格的 ssh 检查。原本 MHA 只是通过 SSH 连接主库并以返回码 0 退出来检查主库可达性。这在某些情况下不起作用,尤其是 SSH 正常但数据文件不可访问时。在这次修复中,MHA 通过执行 save_binary_logs 命令(干跑)来检查主库的 ssh 可达性。MHA Client 也需要更新到 0.53。
* 主库 ping 超时时残留僵尸进程 / [patch](https://github.com/yoshinorim/mha4mysql-manager/commit/3de2e93078b63751f19464e63b05823160518c84)
* 不需要时不要执行 `SET GLOBAL read_only=(0|1)` / [patch](https://github.com/yoshinorim/mha4mysql-manager/commit/06dd340ecba89494bda82c3b548723e0cad14b10)

    ```
    SET GLOBAL read_only=(0|1) 与长查询冲突,
    并且会阻塞所有更新(包括 root 和 SQL 线程)
    直到冲突的查询结束。理论上这应该只
    在从 0 设为 1 时发生,5.5 工作正常,
    但当前的 5.1 任何时候都会锁(包括 0->0、1->1、1->0)。
    这很危险,所以如果不需要就不要运行 SET GLOBAL read_only=(0|1)。
    MHA 应该只在以下情况下执行 SET GLOBAL read_only:
    - 在线主库切换:在当前主库上 SET GLOBAL read_only=1
    (从 master_ip_online_change script)
    - 故障切换和在线主库切换:如果当前 read_only 值是 1,
    在新主库上 SET GLOBAL read_only=0
    ```

    在在线主库切换时,会事先执行 `FLUSH NO_WRITE_TO_BINLOG TABLES`(手工),所以这个问题很少发生。

### Manager 0.52 变更
> (2011 年 9 月 16 日)

包名变更:
* 包名从 "MySQL-MasterHA-Manager-X.Y" 改为 "mha4mysql-manager-X.Y"。这是为了避免潜在的商标问题。

新特性:
* [Manager-Issue#5](https://github.com/yoshinorim/mha4mysql-manager/issues/5) 支持多主配置

缺陷修复:
* [Manager-Issue#6](https://github.com/yoshinorim/mha4mysql-manager/issues/6) masterha_check_repl 在主库死亡时可能因 UUV 退出
* [Manager-Issue#8](https://github.com/yoshinorim/mha4mysql-manager/issues/8) 如果 Log::Dispatch 版本是 2.22 或更低,MHA Manager 不会启动
* [Manager-Issue#10](https://github.com/yoshinorim/mha4mysql-manager/issues/10) change master 时应保留 @@global.relay_log_purge
* [Manager-Issue#11](https://github.com/yoshinorim/mha4mysql-manager/issues/11) 如果 errstr 为空(罕见情况),Manager 会因 UUV 中止

其他:
* [Manager-Issue#7](https://github.com/yoshinorim/mha4mysql-manager/issues/7) 连接检查并行完成。当多台 MySQL 服务器不可达时,故障切换可以快得多。
* 遵循 Perl 最佳实践

### Manager 0.51 变更
> (2011 年 8 月 18 日)

缺陷修复:
* [Manager-Issue#4](http://github.com/yoshinorim/mha4mysql-manager/issues/4) 某些临时工作文件写在当前目录,而不是工作目录
* [Manager-Issue#3](http://github.com/yoshinorim/mha4mysql-manager/issues/3) MySQL 5.5+ 的从库状态字符串检查不正确。这可能会停止从库恢复。
* [Manager-Issue#2](http://github.com/yoshinorim/mha4mysql-manager/issues/2) masterha_manager 的退出码错误
* [Manager-Issue#1](http://github.com/yoshinorim/mha4mysql-manager/issues/1) 当定义了多台主机名相同但端口不同的服务器时,迁移信息打印不正确

其他:
* 添加了公开测试用例

### Manager 0.50 变更
> (2011 年 7 月 23 日)

首次公开发布

# MHA Node

### Node 0.57 变更
> (2015 年 5 月 31 日)
* 用 MyISAM 引擎创建/删除测试表,而不是 InnoDB

### Node 0.56 变更
> (2014 年 4 月 1 日)
* 0.55 跳过了
* 支持 MySQL 5.6 binlog checksum
* 为 purge_relay_logs 添加 `--socket` 和 `--defaults-file`

### Node 0.54 变更
> (2012 年 12 月 1 日)

依赖:
* MHA Manager 0.54 要求 MHA Node 0.54。MHA Node 0.54 不能被 MHA Manager 0.53 或更早版本调用。

缺陷修复:
* MySQL 用户名和密码应该正确转义(包含特殊字符时原本没有正确处理)

### Node 0.53 变更
> (2012 年 1 月 9 日)

新特性:
* [Issue#3](https://github.com/yoshinorim/mha4mysql-node/issues/3) 支持 MySQL 5.6.3 的 `mysql --binary-mode`
* 支持 ssh_host 和 ssh_port 参数
* 支持 ssh_options 参数

缺陷修复:
* [Issue#2](https://github.com/yoshinorim/mha4mysql-node/issues/2) MHA Manager 在错误的位置查找 relay-log.info
* [Issue#4](https://github.com/yoshinorim/mha4mysql-node/issues/4) 加强更严格的 ssh 检查。


### Node 0.52 变更
> (2011 年 9 月 16 日)

包名变更:
* 包名从 "MySQL-MasterHA-Node-X.Y" 改为 "mha4mysql-node-X.Y"。这是为了避免潜在的商标问题。

其他:
* 遵循 Perl 最佳实践
* 跳过了 0.51 版本


### Node 0.50 变更
> (2011 年 7 月 23 日)

首次公开发布

RPM 包:
    * [Node-Issue#1](http://github.com/yoshinorim/mha4mysql-node/issues/1) Node rpm 包不应该依赖 MODULE_COMPAT
    * 提供 RH4、5、6 的 RPM 包
