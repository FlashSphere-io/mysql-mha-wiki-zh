## 基于 GTID 的故障切换

从 MHA 0.56 开始,MHA 同时支持基于 GTID 的故障切换和传统基于中继日志的故障切换。MHA 会自动选择使用哪种方式。要启用基于 GTID 的故障切换,需要满足以下所有条件:

  * 使用 MySQL 5.6 或更高版本
  * 所有 MySQL 实例都设置 `gtid_mode=1`
  * 至少有一个实例启用了 auto_position
