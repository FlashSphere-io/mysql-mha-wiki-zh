* [MHA 工作原理参考资料](#mha-工作原理参考资料)
* [如何识别需要应用的中继日志位置起点](#如何识别需要应用的中继日志位置起点)
* [如何生成应用到目标从库的 SQL 语句](#如何生成应用到目标从库的-sql-语句)

## MHA 工作原理参考资料
(免责声明:本页内容涉及内部设计笔记。本页不像其他页面那样结构化,可能不是最新的)

  * [2011 年 MySQL Conference and Expo 演讲幻灯片](http://www.slideshare.net/matsunobu/automated-master-failover)

大部分基本算法在幻灯片中都有介绍,但我在发布幻灯片后又修改或补充了一些内容。

## 如何识别需要应用的中继日志位置起点
(幻灯片第 17-19、29 页)

很久以前(发布前)MHA 用 mysqlbinlog 来识别起始中继日志位置,但现在 MHA 不用 mysqlbinlog 做这件事了。相反,MHA 解析 binlog header 来识别目标位置。

binlog 格式在 [MySQL Forge](http://forge.mysql.com/wiki/MySQL_Internals_Binary_Log) 上有公开文档,解析 binlog header 并不难。

MHA 自己解析 binlog header 而不用 mysqlbinlog 的原因是,目前 mysqlbinlog 在这方面有一些问题。最大的原因是,mysqlbinlog 没有只输出 binlog header 的选项,它总是输出 binlog body(SQL 语句等)。

要识别目标中继日志位置,所有必要的信息(事件类型、server id、事件长度、end log pos)都存储在 binlog header 中,所以不需要解析 binlog body。mysqlbinlog 不仅增加了读取 binlog 数据的性能开销,我们还需要注意某些类型的 SQL 语句。

正如[幻灯片第 29 页](http://www.slideshare.net/matsunobu/automated-master-failover/29)所述,基于语句的 binlog 可能在 SQL 语句中包含位置信息(# at 或 end\_log\_pos)。

为了避免错误识别位置信息,使用 `mysqlbinlog --base64-output=always` 会有所帮助,如幻灯片中所述。但 `mysqlbinlog --base64-output=always` 仅在 MySQL 5.1 和 5.5 中受支持。在 5.0 中不支持,在 5.6 中已删除。我不希望 DBA 必须使用非常有限的 mysqlbinlog 版本。

### 快速中继日志位置搜索

假设目标主库 log file:pos 是 mysqld-bin.000001:504810023,最新主库 log file:pos 是 mysqld-bin.000001:504810689,最新中继日志文件是 mysqld-relay-bin.000001,文件大小超过 500MB。位置差只有 666 字节。如果 MHA 从头解析中继日志,它需要解析 500MB 以上,这会花很长时间。这种情况很常见,恢复时间长会导致更长的停机时间。

MHA 并不总是从头扫描中继日志文件,而是基于以下公式从差异位置开始扫描。

```
    $latest_mlf = 最新从库上的 Master_Log_File
    $target_mlf = 恢复目标从库上的 Master_Log_File
    $latest_rmlp = 最新从库上的 Read_Master_Log_Pos
    $target_rmlp = 恢复目标从库上的 Read_Master_Log_Pos
    $offset = $latest_rmlp - $target_rmlp
    $filesize = 最新从库上最新中继日志文件的文件大小

    if ($latest_mlf eq $target_mlf) && ($filesize > $offset), and if binlog events can be readable from ($filesize - $offset) position, MHA decides that starting recovery position is from ($filesize - $offset) position from the latest relay log file on the latest slave.
```

这可以避免扫描大文件,所以速度很快。


## 如何生成应用到目标从库的 SQL 语句

我最初的设计是这样的(在 MySQL Conference 幻灯片中有描述):

  1. 拼接从目标从库的 exec pos 到 read pos 的 mysqlbinlog 输出,去除隐式 ROLLBACK 命令
  1. 拼接从目标从库的 read pos 到最新从库的 read pos 的 mysqlbinlog 输出,去除隐式 ROLLBACK 命令
  1. 拼接从最新从库的 read pos 到主库 binlog 末尾的 mysqlbinlog 输出,去除隐式 ROLLBACK 命令
  1. 通过 mysql 命令把输出应用到目标从库

这个算法存在一些严重问题。现在 MHA 的工作方式如下。

  1. 拼接从 exec pos 到目标从库 read pos 的 binlog(不是 mysqlbinlog 输出,而是原始 binlog)
  1. 拼接从目标从库 read pos 到最新从库 read pos 的 binlog(不是 mysqlbinlog 输出,且去除 format description event)
  1. 拼接从最新从库 read pos 到主库 binlog 末尾的 binlog(不是 mysqlbinlog 输出,且去除 format description event)
  1. 对拼接后的 binlog 执行 mysqlbinlog,然后通过 mysql 命令把它应用到目标从库

通过在 `/etc/masterha_default.cnf` 中设置 `handle_row_binlog=0` 仍然可以使用原来的方式,但这种方式已弃用。

改变的原因是:

  * **为了支持基于行的 binlog 事件**

    当前 mysqlbinlog 不能正确输出有效的 SQL(BINLOG)语句,除非整个基于行的事件写在单个 binlog 文件中。例如,如果部分事件(TABLE_MAP_EVENT)写在 mysqld-relay-bin.000001,其余事件(WRITE_ROWS 事件)写在 mysqld-relay-bin.000002,mysqlbinlog 不能为这些行事件输出有效的事件。所以原来的方法(拼接多个 mysqlbinlog 输出)对基于行的格式并不总是有效。新的方法对基于行和基于语句的格式都有效,因为 mysqlbinlog 目标变成单个 binlog 文件。

    相关的 bug 报告:http://bugs.mysql.com/bug.php?id=60964

  * **为了不再需要 mysqlbinlog 过滤**

    mysqlbinlog 在 mysqlbinlog 输出末尾以及某些情况下在每个 binlog 文件的开头隐式添加 ROLLBACK 语句(以及等效的 BINLOG 事件)。这样的 ROLLBACK 语句需要被去除,以避免部分事务回滚。解析所有 mysqlbinlog 输出并替换目标 ROLLBACK 和等效的 BINLOG 语句可以使其工作,但解析所有输出会增加性能开销。新的方法会产生单个 binlog 文件,所以 ROLLBACK 语句永远不会添加到事务中间。

因此,MHA 创建单个大 binlog 文件来应用到每个目标从库。当需要拼接多个 binlog/中继日志文件时,MHA 会从除第一个 binlog 文件外的其他文件中去除 format description event。原因是 format description event 可能会从 mysqlbinlog 生成不必要的 ROLLBACK 语句。
