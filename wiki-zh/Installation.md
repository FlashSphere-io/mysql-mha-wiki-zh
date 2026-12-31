* [安装](#安装)
  * [下载 MHA Node 和 MHA Manager](#下载-mha-node-和-mha-manager)
  * [安装 MHA Node](#安装-mha-node)
  * [安装 MHA Manager](#安装-mha-manager)

# 安装

MHA 由 MHA Manager 和 MHA Node 两个包组成。MHA Manager 跑在 Manager 服务器上,MHA Node 跑在每台 MySQL 服务器上。MHA Node 的程序不会一直运行,而是在需要时(配置检查、故障切换等)由 MHA Manager 程序调用。MHA Manager 和 MHA Node 都是 Perl 写的。

## 下载 MHA Node 和 MHA Manager

MHA Node 和 MHA Manager 可以从[下载页面](http://code.google.com/p/mysql-master-ha/downloads/list)下载。这些是稳定版。

> 译者注(原文无此段):Google Code 已停止服务,原下载链接可能失效。可参考 [Downloads](Downloads.md) 页面。

如果想用开发中的源码,可以到 GitHub 上拉取。MHA Manager 在[这里](http://github.com/yoshinorim/mha4mysql-manager),MHA Node 在[这里](https://github.com/yoshinorim/mha4mysql-node)。

## 安装 MHA Node

MHA Node 包含以下脚本和依赖的 Perl 模块:

  * `save_binary_logs`:保存和复制已死主库的 binlog
  * `apply_diff_relay_logs`:识别中继日志差异事件并应用所有必要的事件
  * `purge_relay_logs`:清理中继日志文件

你需要在所有 MySQL 服务器(主库和从库)上安装 MHA Node。你也需要在 Manager 服务器上安装 MHA Node,因为 MHA Manager 模块内部依赖 MHA Node 模块。MHA Manager 通过 SSH 内部连接到被管理的 MySQL 服务器,并执行 MHA Node 脚本。MHA Node 除了 DBD::mysql 外不依赖任何外部 Perl 模块,所以应该可以轻松装上。

在 RHEL/CentOS 上,你可以这样安装 MHA Node 的 RPM 包:

```
    ## 如果没装 DBD::mysql,可以这样装,或者从源码装
    # yum install perl-DBD-MySQL

    ## 从"下载"页面拿到 MHA Node 的 RPM 包
    # rpm -ivh mha4mysql-node-X.Y-0.noarch.rpm
```

在 Ubuntu/Debian 上,你可以这样安装 MHA Node 的 deb 包:

```
    ## 如果没装 DBD::mysql,可以这样装,或者从源码装
    # apt-get install libdbd-mysql-perl

    ## 从"下载"页面拿到 MHA Node 的 deb 包
    # dpkg -i mha4mysql-node_X.Y_all.deb
```

也可以从源码安装 MHA Node:

```
    ## 如果没装 DBD::mysql,先装上
    $ tar -zxf mha4mysql-node-X.Y.tar.gz
    $ perl Makefile.PL
    $ make
    $ sudo make install
```

## 安装 MHA Manager

MHA Manager 包含 `masterha_manager`、`masterha_master_switch` 等管理命令行程序,以及它们依赖的 Perl 模块。MHA Manager 依赖以下 Perl 模块,在安装 MHA Manager 之前需要先装好它们。别忘了安装 MHA Node。

  * MHA Node 包
  * DBD::mysql
  * Config::Tiny
  * Log::Dispatch
  * Parallel::ForkManager
  * Time::HiRes(从 Perl v5.7.3 起自带)

在 RHEL/CentOS 上,你可以这样安装 MHA Manager 的 RPM 包:

```
    ## 安装依赖的 Perl 模块
    # yum install perl-DBD-MySQL
    # yum install perl-Config-Tiny
    # yum install perl-Log-Dispatch
    # yum install perl-Parallel-ForkManager

    ## 安装 MHA Node,因为 MHA Manager 用到 MHA Node 提供的一些模块
    # rpm -ivh mha4mysql-node-X.Y-0.noarch.rpm

    ## 最后装 MHA Manager
    # rpm -ivh mha4mysql-manager-X.Y-0.noarch.rpm
```

在 Ubuntu/Debian 上,你可以这样安装 MHA Manager 的 deb 包:

```
    ## 安装依赖的 Perl 模块
    # apt-get install libdbd-mysql-perl
    # apt-get install libconfig-tiny-perl
    # apt-get install liblog-dispatch-perl
    # apt-get install libparallel-forkmanager-perl

    ## 安装 MHA Node,因为 MHA Manager 用到 MHA Node 提供的一些模块
    # dpkg -i mha4mysql-node_X.Y_all.deb

    ## 最后装 MHA Manager
    # dpkg -i mha4mysql-manager_X.Y_all.deb
```

也可以从源码安装 MHA Manager:

```
    ## 安装依赖
    # MHA Node(见上文)
    # Config::Tiny
    ## perl -MCPAN -e "install Config::Tiny"
    # Log::Dispatch
    ## perl -MCPAN -e "install Log::Dispatch"
    # Parallel::ForkManager
    ## perl -MCPAN -e "install Parallel::ForkManager"
    ## 安装 MHA Manager
    $ tar -zxf mha4mysql-manager-X.Y.tar.gz
    $ perl Makefile.PL
    $ make
    $ sudo make install
```
