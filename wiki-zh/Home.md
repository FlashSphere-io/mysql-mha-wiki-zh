# 目录

### 关于 MHA
  * [概述](Overview.md)
  * [现有 HA 方案及其问题](Other_HA_Solutions.md)
  * [MHA 架构](Architecture.md)
  * [MHA 优势](Advantages.md)
  * [典型用例](UseCases.md)

### 入门
  * [教程](Tutorial.md)
  * [安装](Installation.md)
  * [配置](Configuration.md)
  * [系统要求](Requirements.md)
  * [基于 GTID 的故障切换](GTID_Based_Failover.md)

### 命令参考
  * [masterha_manager](masterha_manager.md)(主库监控并在主库宕机时自动故障切换)
  * [masterha_master_switch](masterha_master_switch.md)(手动或非交互式故障切换,以及在线主库切换)
  * [masterha_check_status](masterha_check_status.md)
  * [masterha_check_repl](masterha_check_repl.md)
  * [masterha_stop](masterha_stop.md)
  * [masterha_conf_host](masterha_conf_host.md)
  * [masterha_ssh_check](Requirements.md#ssh-公钥认证)(检查 SSH 配置)
  * [purge_relay_logs](Requirements.md#purge_relay_logs-脚本)(删除旧的中继日志,且不引发复制延迟)

### 进阶
  * [MHA 时序](Sequences_of_MHA.md)
  * [参数](Parameters.md)
  * [以守护进程方式运行](Runnning_Background.md)
  * [监控多个应用](Monitoring_Multpile.md)
  * [与其他集群软件配合](Using_With_Clustering_Software.md)

### 常见问题
  * [FAQ](FAQ.md)
  * [典型错误及解决方法](TypicalErrors.md)

### 其他信息
  * [商业支持](CommercialSupport.md)
  * [发布说明](ReleaseNotes.md)
  * [路线图](Roadmap.md)

### 产品内部实现
  * [MHA 内部工作原理](HowMHAWorks.md)


---

[日语资料入口](MHA_Docs_JP.md)
