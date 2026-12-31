# masterha_conf_host:用于在配置文件中添加/移除主机条目的辅助脚本

某些情况下,你可能想自动在配置文件中添加/移除主机条目。例如,在配置新从库服务器时,可以不用手工编辑配置文件,直接添加新主机条目,像这样:

```
    # masterha_conf_host --command=add --conf=/etc/conf/masterha/app1.cnf --hostname=db101
```

然后下面这些行会加到配置文件中:

```
   [server_db101]
   hostname=db101
```

注意,新配置文件中的所有注释和空白字符会被去掉。

你也可以通过传 `--params` 参数(用分号 `;` 分隔)来在配置文件中添加多个参数:

```
    # masterha_conf_host --command=add --conf=/etc/conf/masterha/app1.cnf --hostname=db101 --block=server100 --params="no_master=1;ignore_fail=1"
```

下面这些行会加到配置文件中:

```
   [server100]
   hostname=db101
   no_master=1
   ignore_fail=1
```

你也可以移除指定的块。下面的命令会移除 [server100] 整段:

```
    # masterha_conf_host --command=delete --conf=/etc/conf/masterha/app1.cnf --block=server100
```

`masterha_conf_host` 接受以下参数。

# 公共参数

* `--command=(add|delete)`

  向配置文件添加块(`--command=add`)或从配置文件删除块(`--command=delete`)。此参数必填。

* `--conf=(配置文件路径)`

  应用作用域和本地作用域的配置文件。此参数必填。

* `--hostname=(主机名)`

  要添加的块对应的主机名。设置 `--command=add` 时,此参数必填。

* `--block=(块名)`

  配置文件中块的名称。添加块时,块名不能与配置文件中已有的块同名。删除块时,块名必须已存在于配置文件中。如果没设 `--block`,块名会是 `server_$hostname`。

* `--params=(key1=value1;key2=value2;...)`

  参数列表,用分号分隔。
