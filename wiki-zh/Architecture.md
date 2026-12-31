* [MHA 架构](#mha-架构)
  * [MHA 组件](#mha-组件)
  * [自定义扩展](#自定义扩展)

# MHA 架构

当主库崩溃时,MHA 恢复其他从库的流程如下。

![http://4.bp.blogspot.com/-AIInutsrkAk/TiF5kAcIzQI/AAAAAAAAAFg/jW1SnzM8T_E/s600/mha_recovery_procedure.png](http://4.bp.blogspot.com/-AIInutsrkAk/TiF5kAcIzQI/AAAAAAAAAFg/jW1SnzM8T_E/s600/mha_recovery_procedure.png)

> 图:恢复步骤

基本算法见 [MySQL Conference and Expo 2011 演讲幻灯片](http://www.slideshare.net/matsunobu/automated-master-failover),尤其是 [第 13 页](http://www.slideshare.net/matsunobu/automated-master-failover/13) 到 [第 34 页](http://www.slideshare.net/matsunobu/automated-master-failover/34)。

在从库的中继日志文件里,主库的 binlog 位置写在 "end\_log\_pos" 段([示例](http://www.slideshare.net/matsunobu/automated-master-failover/18))。通过比较各从库之间最新的 end\_log\_pos,我们可以识别出哪些中继日志事件还没有发送到某台从库。MHA 内部用这个机制来恢复从库(修复一致性问题)。除了 2011 演讲幻灯片中介绍的基本算法外,MHA 还做了一些优化和增强,比如非常快地生成差异中继日志(与中继日志文件大小无关)、支持基于行格式的恢复等。

## MHA 组件

MHA 由 MHA Manager 和 MHA Node 组成,如下所示。

![http://1.bp.blogspot.com/-wCKF5uopGNI/TiF4dA2df6I/AAAAAAAAAFY/AHScjL84JF4/s600/components_of_mha.png](http://1.bp.blogspot.com/-wCKF5uopGNI/TiF4dA2df6I/AAAAAAAAAFY/AHScjL84JF4/s600/components_of_mha.png)

> 图:MHA 组件

MHA Manager 包含监控 MySQL 主库、控制主库故障切换等管理程序。

MHA Node 包含故障切换辅助脚本,比如解析 MySQL binlog/中继日志、识别应该把中继日志应用到其他从库的起点位置、把事件应用到目标从库等。MHA Node 运行在每台 MySQL 服务器上。

MHA Manager 执行故障切换时,通过 SSH 连接 MHA Node,并在需要时执行 MHA Node 命令。

## 自定义扩展

MHA 有多个扩展点。例如,MHA 可以调用任何自定义脚本来更新主库的 IP 地址(更新管理主库 IP 的全局目录数据库、更新虚拟 IP 等)。这是因为 IP 地址的管理方式因用户环境而异,MHA 不想强加一种方式。

目前的扩展点如下。MHA Manager 包里包含了示例脚本。

  * [secondary\_check\_script](Parameters.md#secondary_check_script):通过多条网络路径检查主库可用性
  * [master\_ip\_failover\_script](Parameters.md#master_ip_failover_script):更新应用使用的主库 IP 地址
  * [shutdown\_script](Parameters.md#shutdown_script):强制关闭主库
  * [report\_script](Parameters.md#report_script):发送报告
  * [init\_conf\_load\_script](Parameters.md#init_conf_load_script):加载初始配置参数
  * [master\_ip\_online\_change\_script](Parameters.md#master_ip_online_change_script):更新主库 IP 地址。这个不用于主库故障切换,而用于[在线主库切换](masterha_master_switch.md#计划在线主库切换)
