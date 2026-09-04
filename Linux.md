# Linux学习笔记

## 一、基础概念

| 概念 | 全称 / 说明 |
| --- | --- |
| **操作系统** | 管理计算机硬件与软件资源的系统软件，向上提供程序运行环境 |
| **Linux内核** | 操作系统核心，负责CPU调度、内存管理、文件系统、网络、IO设备交互 |
| **Linux发行版** | **内核 + 系统级应用程序**组合而成的可用操作系统 |
| **虚拟机** | 软件模拟完整计算机硬件，可在本机运行另一套操作系统 |
| **SSH** | Secure Shell，加密远程登录协议，远程操作Linux服务器 |

>
> 创始人：林纳斯·托瓦兹，1991年发布Linux内核。
> 主流发行版：CentOS、Ubuntu、Rocky Linux（CentOS替代版本）

## 二、虚拟机环境操作命令

| 序号 | 命令/操作 | 作用 |
| --- | --- | --- |
| 1 | `ncpa.cpl` | Windows打开网络适配器 |
| 2 | 右侧`Ctrl` | VirtualBox释放鼠标，退出虚拟机捕获 |
| 3 | `ssh root@192.168.56.101` | SSH远程连接虚拟机 |
| 4 | `shutdown -h now` | 立即关机 |

>
> 网卡配置为**仅主机模式**，实现本机访问虚拟机；快照用于环境备份，可随时回滚。

## 三、Linux目录基础

### 3.1 基础说明

1. 唯一根目录：`/`
2. 路径分隔符：Linux `/`；Windows `\`
3. 命令通用格式：`command [-options] [-parameter]`

- 选项：控制命令行为；参数：操作目标

### 3.2 基础目录操作命令

| 功能 | 命令示例 | 说明 |
| --- | --- | --- |
| 列出目录内容 | `ls [-a -l -h]` | `-a`全部含隐藏；`‑l`详细列表；`‑h`人性化大小配合`‑l` |
| 切换目录 | `cd 目标路径` | `cd ..`上级；`cd ~`回到用户家目录 |
| 打印当前路径 | `pwd` | 输出当前工作目录 |

#### 权限字符串解读

1. 第1位文件类型：`d`目录、`‑`普通文件、`l`软链接
2. 后9位分三段：属主、属组、其他人
3. `r`读(4)、`w`写(2)、`x`执行(1)；`‑`代表无权限

#### 特殊路径符号

| 符号 | 含义 |
| --- | --- |
| `.` | 当前目录 |
| `..` | 上一级目录 |
| `../..` | 向上两级 |
| `~` | 用户家目录 |

### 3.3 文件&文件夹操作

| 功能 | 语法模板 | 示例 |
| --- | --- | --- |
| 递归创建目录 | `mkdir -p 目录` | `mkdir -p /a/b/c` |
| 创建空文件 | `touch 文件名` | `touch test.txt` |
| 一次性读取全部内容 | `cat 文件` | `cat test.txt` |
| 分页查看 | `more 文件` | 空格翻页，q退出 |
| 复制 | `cp [-r] 源 目标` | `‑r`复制文件夹必须加 |
| 移动/重命名 | `mv 源 目标` | `mv a.txt /opt/` |
| 删除 | `rm [-f -r] 文件/目录` | `‑f`强制不提示；`‑r`删除文件夹 |

>
> 通配符`*`：匹配任意字符

### 3.4 查找命令

| 功能 | 语法 | 说明 |
| --- | --- | --- |
| 查找命令程序路径 | `which 命令` | 查找二进制程序所在路径 |
| 按名称查找文件 | `find 起始路径 -name "文件名"` | 支持通配符 |
| 按大小查找文件 | `find 起始路径 -size +n/-n` | 单位k/M/G；+大于、‑小于 |

### 3.5 文本处理

| 功能 | 语法 | 说明 |
| --- | --- | --- |
| 过滤匹配行 | `grep [-n] "关键字" 文件` | `‑n`显示行号 |
| 统计文件信息 | `wc [-c/m/l/w] 文件` | 字节、字符、行数、单词数 |
| 管道符 | `命令1 | 命令2` |
| 输出内容 | `echo 内容` | 打印输出文本 |
| 执行命令获取输出 | `\`命令\`` | 反引号包裹命令 |
| 覆盖重定向 | `命令 > 文件` | 覆盖写入文件 |
| 追加重定向 | `命令 >> 文件` | 追加写入文件末尾 |
| 查看文件尾部 | `tail [-f num] 文件` | `‑f`跟踪日志；Ctrl+C终止 |

### 3.6 vim编辑器

| 操作 | 说明 |
| --- | --- |
| `vim 文件路径` | 打开文件 |
| `i` | 命令模式进入输入编辑模式 |
| `Esc` | 退回命令模式 |
| `:` | 进入底线命令模式 |
| `w` | 保存 |
| `q` | 退出 |
| `wq` | 保存退出 |
| `set nu` | 显示行号 |
| `set paste` | 粘贴模式 |

>
> 三种模式：命令模式（默认）、输入模式、底线命令模式

### 3.7 用户与权限

#### 用户切换

```
su - 用户名      #切换用户，exit退回
sudo 命令        #临时获取root权限
usermod -aG wheel 用户名   #普通用户加入wheel组获得sudo权限
```

#### 用户管理

| 命令 | 作用 |
| --- | --- |
| `useradd [-g 组名] 用户名` | 新建用户，无‑g则自动创建同名组 |
| `passwd 用户名` | 设置用户密码 |
| `groupadd 组名` | 创建用户组 |
| `groupdel 组名` | 删除用户组 |
| `id [用户名]` | 查看用户id、组信息 |
| `usermod -aG 组名 用户名` | 追加附属组 |
| `getent passwd` | 查看全部用户 |
| `getent group` | 查看全部组 |

#### 修改权限

| 命令 | 作用 |
| --- | --- |
| `chmod [-R] 权限 文件/目录` | 修改文件权限，符号/八进制；‑R递归 |
| `chown [-R] 用户:组 文件` | 修改属主属组，仅root可执行 |

>
> `-R`递归：对文件夹内部所有子文件子目录全部生效

## 四、实用技巧

### 4.1 命令行快捷键

| 快捷键 | 作用 |
| --- | --- |
| `Ctrl+C` | 强制终止当前命令 |
| `Ctrl+D` | 登出退出终端 |
| `history` | 查看历史命令 |
| `!前缀` | 执行历史匹配前缀的命令 |
| `Ctrl+R` | 关键词搜索历史命令 |
| `Ctrl+A` | 跳到行首 |
| `Ctrl+E` | 跳到行尾 |
| `Ctrl+L` | 清屏，等价clear |

### 4.2 软件安装

| 系统 | 包管理器 | 示例 |
| --- | --- | --- |
| Rocky/RHEL9 | dnf/yum | `dnf [-y] install/remove/search 软件名`；`‑y`自动确认 |
| Ubuntu | apt | `apt install 软件名` |

>
> dnf为yum软链接，Rocky9优先dnf；rpm为底层包管理器。
> 系统服务管理：`systemctl start/stop/status/enable/disable 服务名`，如firewalld、sshd；chrony为时间同步服务。

### 4.3 链接、日期、网络

| 功能 | 命令模板 | 说明 |
| --- | --- | --- |
| 创建软链接 | `ln -s 源文件 链接位置` | 软链接，源文件删除链接失效 |
| 格式化日期输出 | `date +%Y年%m月%d日 %H:%M:%S` | 输出自定义格式时间 |
| 查看主机名 | `hostname` |  |
| 修改主机名 | `hostnamectl set‑hostname xxx` |  |
| 测试连通性 | `ping [-c 次数] IP` | `‑c`指定ping次数 |
| 后台下载 | `wget [-b] url` | `‑b`后台运行 |
| 发起http请求 | `curl url` | `‑O`保存下载文件 |
| 端口扫描 | `nmap` | 扫描主机端口 |
| 查看端口占用 | `netstat -anp | grep 端口` |

>
> 端口划分：1‑1023公认端口；1024‑49151注册端口；49152‑65535动态端口。

### 4.4 进程管理

| 命令 | 作用 |
| --- | --- |
| `ps -ef` | 查看进程快照 |
| `ps -aux` | 查看进程快照另一种格式 |
| `kill [-9] PID` | 结束进程，‑9强制杀死 |
| `top` | 实时资源监控 |

>
> top交互快捷键：q退出、M按内存排序、P按CPU排序、k杀死进程；参数‑d刷新间隔、‑u指定用户、‑p指定PID、‑b批处理输出。

### 4.5 磁盘IO网络监控

| 命令 | 作用 | 依赖包 |
| --- | --- | --- |
| `df -h` | 查看磁盘使用情况 | 无 |
| `iostat [-x] 间隔 次数` | IO统计 | sysstat |
| `sar -n DEV 间隔 次数` | 网络流量统计 | sysstat |

### 4.6 环境变量

| 操作 | 命令/路径 | 说明 |
| --- | --- | --- |
| 查看全部环境变量 | `env` |  |
| 读取PATH变量 | `echo $PATH` |  |
| 临时设置变量 | `export key=value` | 终端关闭失效 |
| 用户永久变量 | `~/.bashrc` | 当前用户生效 |
| 全局永久变量 | `/etc/profile` | 所有用户生效 |
| 加载配置文件 | `source 文件` | 配置立即生效 |

### 4.7 文件上传下载

```
yum install lrzsz
rz   #上传文件
sz 文件  #下载文件
```

### 4.8 压缩解压

| 压缩格式 | 语法模板 |
| --- | --- |
| zip压缩 | `zip -r 输出.zip 源` |
| unzip解压 | `unzip xxx.zip [-d 目录]` |
| tar.gz打包压缩 | `tar -zcvf test.tar.gz 文件/文件夹` |
| tar.gz解压 | `tar -zxvf test.tar.gz -C /opt` |

tar参数说明

| 参数 | 说明 |
| --- | --- |
| `‑c` | 创建打包 |
| `‑x` | 解压 |
| `‑v` | 打印过程 |
| `‑f` | 指定包名，**必须放参数末尾** |
| `‑z` | gzip压缩 |
| `‑C` | 指定解压目标目录 |

>
> 口诀：c创建 x解压，v看过程 z压缩，f放最后，‑C指定去哪放

## 五、Linux常见文件夹的作用

>
> 执行 `ls /` 查看根目录，Linux没有C/D盘，一切从根`/`开始。

| 目录 | 全称 | 核心作用 | 重点笔记 |
| --- | --- | --- | --- |
| `/bin` | binary | 所有用户可用的基础命令二进制程序 | ls、cp、cat、mkdir；Rocky9是软链接指向`/usr/bin` |
| `/sbin` | system binary | 管理员root使用系统命令 | fdisk、ifconfig、reboot；软链接到`/usr/sbin` |
| `/boot` | boot | 系统启动文件 | 内核`vmlinuz`、grub引导、initramfs。**不要乱删，删完开不了机** |
| `/dev` | device | 硬件设备文件 | 硬盘`/dev/sda`、终端`tty`、黑洞`/dev/null`；c字符设备、b块设备都在这里 |
| `/etc` | etcetera | **系统全局配置文件** | `passwd`、`group`、`shadow`、yum源、systemd服务、网络配置。**纯配置，没有二进制程序** |
| `/home` | home | 普通用户家目录 | `/home/jidai`、`/home/pomian`，普通用户登录默认进入这里 |
| `/root` | root | root管理员家目录 | 超级用户个人目录，**不在/home下**，普通用户无权访问 |
| `/lib` / `/lib64` | library | 系统共享库（类似Windows dll） | 64位程序库放在lib64，很多命令依赖这些库文件 |
| `/media` | media | 自动挂载外设 | U盘、光盘，系统自动挂载到此目录 |
| `/mnt` | mount | 手动临时挂载点 | 运维手动挂载硬盘、NFS，用来临时挂载，系统不会自动挂载东西过来 |
| `/opt` | optional | 第三方完整大型软件 | 整套软件全部放这里，如oracle、jdk，软件自成一套目录结构 |
| `/proc` | process | **虚拟文件系统（内存，不占磁盘）** | 进程、内核信息。`/proc/cpuinfo`看CPU；`/proc/进程号`对应进程；find扫描这里经常报文件消失的报错 |
| `/sys` | system | 内核硬件虚拟文件 | 查看、修改硬件信息，硬件驱动相关，内存虚拟目录，重启清空 |
| `/run` | runtime | 运行时临时数据（tmpfs内存） | pid文件、socket套接字，例如`/run/mysqld`；**重启全部丢失**，旧版链接`/var/run` |
| `/tmp` | temporary | 全局临时文件目录 | 所有用户都可以读写；系统会自动清理旧文件，重启数据丢失 |
| `/usr` | unix system resource | 第二根目录，系统软件资源 | `/usr/bin`普通命令，`/usr/sbin`管理命令，`/usr/local`编译安装软件，man手册、文档都在这里 |
| `/var` | variable | 经常变化的数据目录 | 日志`/var/log`、数据库`/var/lib/mysql`、缓存、邮件。系统运行过程中会不断变大的文件放这里 |
| `/srv` | service | 服务数据目录 | 网站、ftp服务存放数据，生产用得比较少 |

### 区分重点（考试高频）

1. **/etc**：配置；**/usr**：程序软件；**/var**：变化的数据（日志、数据库）
2. `/proc` `/sys` `/run`：**虚拟文件系统，在内存，不占硬盘，重启全部消失**
3. `/mnt`手动挂载；`/media`自动挂载U盘光盘
4. `/root`是root家目录；`/`是根目录，两个完全不一样。
5. `/opt`整套第三方软件；`/usr/local`源码编译安装软件。

### 高频重要子目录

- `/etc/passwd` 用户信息
- `/etc/group` 用户组
- `/etc/shadow` 用户密码密文
- `/var/log/mysqld.log` mysql日志
- `/var/lib/mysql` mysql数据目录
- `/run/mysqld/mysqld.sock` mysql套接字
- `/proc/cpuinfo`查看cpu信息

>
> 笔记记忆口诀：
> etc存配置，usr装程序，var变数据；
> proc sys是虚拟，重启就消失；
> home普通用户，root管理员家；
> boot管启动，dev管硬件。

## 六、Rocky Linux9 中间件部署

### JDK21部署

>
> 方式一：dnf包管理器安装（推荐）

```
# 搜索jdk
dnf search java-21-openjdk
# 安装JDK21
dnf install -y java-21-openjdk java-21-openjdk-devel
java -version
javac -version
```

>
> 方式二：手动解压部署

```
cd /opt
wget https://download.java.net/java/GA/jdk21.0.2/f2283984656d49d69e91c558476027ac/13/GPL/openjdk-21.0.2_linux-x64_bin.tar.gz
tar -zxvf openjdk-21.0.2_linux-x64_bin.tar.gz
vim /etc/profile
#文件末尾追加环境变量
export JAVA_HOME=/opt/jdk-21.0.2
export PATH=$PATH:$JAVA_HOME/bin
source /etc/profile
java -version
```

>
> 辅助查询命令

```
alternatives --list | grep java
```

### MySQL8.0

```
dnf install -y mysql-community-server --nogpgcheck
systemctl enable --now mysqld
systemctl status mysqld
#获取初始密码
grep 'temporary password' /var/log/mysqld.log
mysql -uroot -p
```

```
ALTER USER 'root'@'localhost' IDENTIFIED BY '你的密码';
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '你的密码';
update mysql.user set host='%' where user='root';
flush privileges;
exit;
```

```
#防火墙放行3306端口
firewall-cmd --add-port=3306/tcp --permanent
firewall-cmd --reload
```

>
> 密码策略：大小写+数字+英文符号，禁止中文符号

#### 密码忘记重置方案

```
systemctl stop mysqld
systemctl set-environment MYSQLD_OPTS="--skip-grant-tables --skip-networking"
systemctl start mysqld
mysql -uroot
```

```
flush privileges;
ALTER USER 'root'@'localhost' IDENTIFIED BY '你的密码';
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '你的密码';
update mysql.user set host='%' where user='root';
flush privileges;
exit;
```

```
systemctl unset-environment MYSQLD_OPTS
systemctl restart mysqld
```

>
> ⚠️务必清除环境变量，否则永久免密登录，有安全风险

MySQL服务命令

```
systemctl status mysqld
systemctl stop mysqld
systemctl start mysqld
systemctl restart mysqld
systemctl enable mysqld
systemctl disable mysqld
```

#### MySQL踩坑总结

1. `firewall‑cmd`是shell命令，不能在mysql交互内执行
2. 密码符号必须英文半角
3. 远程连接填写虚拟机IP，不要写localhost
4. 重置密码必须清除`MYSQLD_OPTS`环境变量
5. 配置完成建议打虚拟机快照保存环境

### Nginx

```
yum -y install yum-utils
#配置nginx源文件 /etc/yum.repos.d/nginx.repo
yum -y install nginx
#启动开机自启
systemctl enable --now nginx
#放行80端口
firewall-cmd --add-port=80/tcp --permanent
firewall-cmd --reload
```

### RabbitMQ

>
> Rocky9 会出现epel源GPG密钥警告，安装时使用`gpgcheck=0`关闭校验

```
yum makecache
yum install erlang rabbitmq-server -y
#启动并开机自启
systemctl enable --now rabbitmq-server
#启用web管理插件
rabbitmq-plugins enable rabbitmq_management
#创建管理员账号admin，密码123456
rabbitmqctl add_user admin 123456
rabbitmqctl set_user_tags admin administrator
rabbitmqctl set_permissions -p / admin ".*" ".*" ".*"
#放行防火墙端口
firewall-cmd --add-port=15672/tcp --permanent
firewall-cmd --add-port=5672/tcp --permanent
firewall-cmd --reload
```

>
> 访问地址：`http://虚拟机IP:15672`
> 15672：web后台；5672：程序业务连接端口

### Redis

```
#epel源，Rocky9一般自带，缺失再执行
yum install -y epel-release
yum -y install redis
#启动开机自启
systemctl enable --now redis
#放行6379端口
firewall-cmd --add-port=6379/tcp --permanent
firewall-cmd --reload
#测试连通
redis-cli ping
```

>
> 返回`PONG`代表正常

>
> 注意：默认无密码，仅本机访问，SpringBoot接入前需要配置密码、开放外部访问。

## 七、环境保存建议

所有中间件部署完毕，**执行虚拟机快照**，防止环境损坏，方便快速回滚。



