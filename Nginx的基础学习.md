# Nginx 学习笔记

> 整理来源：课程笔记 + 实战排错经验。按 **Nginx 的作用** 分章，格式统一为表格，方便速查。

---

## 一、Nginx 简介

### 1.1 定义

| 概念 | 说明 |
|---|---|
| **Nginx** | C 语言编写、开源、高性能的 **HTTP 服务器和反向代理服务器**；同时可作为 POP3/SMTP/IMAP 邮件代理服务器 |
| **POP3** | 邮局协议版本 3（收邮件） |
| **SMTP** | 简单邮件传输协议（发邮件） |
| **IMAP** | 交互式邮件存取协议（收邮件，功能更强） |

### 1.2 常见 Web 服务器对比

| 服务器 | 特点 |
|---|---|
| IIS | 微软出品，性能一般 |
| Tomcat | Java 专用、重量级，静态资源、高并发弱，本质是 Java Web 容器 |
| Apache | 老牌，并发模型老旧 |
| Lighttpd | 轻量高性能，国外使用多，国内资料少 |
| **Nginx** | 高并发、配置简洁、模块化、热部署、BSD 协议商用免费 |

### 1.3 Nginx 优势

- 高并发、速度快，基于 **IO 多路复用 epoll**
- 配置简洁，模块化，扩展性好
- 多进程模型：`Master 进程 + Worker 进程`，Master 管理 Worker
- **热部署**：不停服务，直接升级 Nginx
- 衍生版本：OpenResty（Nginx+Lua）、Tengine（淘宝）

### 1.4 核心组成与常用功能

| 核心组成 | 作用 |
|---|---|
| **nginx** | 二进制可执行程序 |
| **nginx.conf** | 主配置文件 |
| **error.log** | 错误日志 |
| **access.log** | 访问日志 |

| 常用功能 | 对应章节 |
|---|---|
| 静态资源部署 | 第三章 |
| 反向代理 / 正向代理 | 第四章 |
| HTTPS | 第五章 |
| 负载均衡（7 层 + 4 层） | 第六章 |

---

## 二、源码安装与升级

### 2.1 环境准备（Rocky/CentOS 系）

**① 关闭 SELinux**

```bash
sestatus                 # 查看状态
getenforce               # 查看当前模式（Enforcing / Permissive / Disabled）
vim /etc/selinux/config  # 修改配置，SELINUX=disabled（永久关闭）
```

| 模式 | 效果 | 建议 |
|---|---|---|
| `enforcing` | 强制拦截，nginx 可能被静默拒绝 | 生产保留 |
| `permissive` | 只记录警告不拦截 | 学习期推荐 |
| `disabled` | 彻底关闭 | 学习期可接受 |

临时切换：`setenforce 0`（permissive）/ `setenforce 1`（enforcing），重启失效。

**② 依赖包一键安装**

```bash
# gcc编译器、pcre(正则rewrite)、zlib(压缩)、openssl(https加密)
yum install -y gcc pcre pcre-devel zlib zlib-devel openssl openssl-devel
rpm -qa pcre pcre-devel openssl openssl-devel   # 校验
```

**③ 防火墙放行端口（firewalld）**

```bash
firewall-cmd --list-all                       # 查看当前放行
firewall-cmd --permanent --add-port=80/tcp    # 永久放行 80
firewall-cmd --reload                         # 必须重载才生效
```

| 命令 | 作用 |
|---|---|
| `firewall-cmd --state` | 防火墙是否运行 |
| `firewall-cmd --list-all` | 查看所有放行信息 |
| `firewall-cmd --permanent --add-port=80/tcp` | 永久放行端口 |
| `firewall-cmd --permanent --remove-port=80/tcp` | 删除放行 |
| `firewall-cmd --reload` | 重载配置，永久改动后必做 |

> 铁律：加了 `--permanent` 必须 `--reload`；不加 permanent 是临时放行，重启失效。
> 实战教训：后端机曾因防火墙只放行了 22，导致负载均衡池端口全被拒，JMeter 100% 超时。

### 2.2 源码编译安装

**安装流程：**

1. 下载官网压缩包（nginx.org/download），解压到 `/root/nginx/core`
2. `./configure`：**环境检测 + 生成编译脚本**（可追加自定义编译参数）
3. `make && make install`：编译 + 安装
4. 启动：进入 `sbin` 目录 `./nginx`
5. 防火墙放行 80 端口
6. 查看信息：`./nginx -V`

> 默认安装路径：`/usr/local/nginx`

**./configure 的作用：**

| 职责 | 说明 |
|---|---|
| 检测系统环境 | 检查 gcc、PCRE、zlib、OpenSSL 是否齐全，缺了报错 |
| 收集编译选项 | 读取 `--prefix`、`--with-xxx` 等参数 |
| 生成 Makefile | 把检测结果+选项写进 Makefile，`make` 照图纸编译 |

**完整编译参数：**

```bash
./configure \
--prefix=/usr/local/nginx \
--sbin-path=/usr/local/nginx/sbin/nginx \
--modules-path=/usr/local/nginx/modules \
--conf-path=/usr/local/nginx/conf/nginx.conf \
--error-log-path=/usr/local/nginx/logs/error.log \
--http-log-path=/usr/local/nginx/logs/access.log \
--pid-path=/usr/local/nginx/logs/nginx.pid \
--lock-path=/usr/local/nginx/logs/nginx.lock \
--with-http_gzip_static_module \
--with-http_ssl_module \
--with-stream
```

> 三个大坑：
> 1. 多行写法每行末尾 `\` 后**不留空格**，最后一行不加 `\`，否则报 `--sbin-path=... 没有那个文件或目录`
> 2. **增量编译必须把之前所有参数全量带上，再追加新参数**（如 `--with-stream`），否则新二进制会丢掉 ssl/gzip 等旧模块
> 3. `--with-http_ssl_module` 默认**不开启**，想用 HTTPS 必须自己加

**yum 安装 vs 源码编译安装：**

| 对比 | yum 安装 | 源码编译安装 |
|---|---|---|
| 速度 | 简单快速 | 较慢 |
| 编译参数 | 固定 | 可自定义 |
| 第三方模块 | 难扩展 | 灵活增加 |
| 适用 | 快速部署 | 生产定制 |

卸载旧源码版：`./nginx -s stop` → `rm -rf /usr/local/nginx` → `make clean` → 重新 configure。

### 2.3 目录结构

```bash
yum install -y tree
tree /usr/local/nginx
```

```
/usr/local/nginx/
├── conf/     # 配置文件（nginx.conf 主配置、mime.types 媒体类型表；.default 是原文件副本）
├── html/     # 默认网页目录（index.html、50x.html）
├── logs/     # 日志目录（access.log、error.log、nginx.pid）
└── sbin/     # 可执行文件（nginx）
```

| 目录/文件 | 说明 |
|---|---|
| `conf/` | nginx.conf 主配置；mime.types 媒体类型映射表 |
| `html/` | index.html 成功默认页；50x.html 错误页 |
| `logs/` | access.log 访问日志、error.log 错误日志、nginx.pid 主进程 PID |
| `sbin/` | 二进制可执行文件 nginx |

**常用查看命令：** `whereis nginx`（找安装位置）、`./nginx -v`（版本）、`./nginx -V`（版本+编译参数）

### 2.4 启动与排错

**标准启动姿势：**

```bash
cd /usr/local/nginx/sbin
./nginx -t    # ① 检查配置语法（syntax is ok）
./nginx       # ② 启动
```

标准流程：先 `ps -ef | grep nginx` 看有没有在跑 → 没在跑才 `./nginx`；改完配置 `./nginx -s reload`，**不要重复启动**。

**启动报错：bind() failed (98: Address already in use)**

| 占用者 | 处理 |
|---|---|
| 就是 nginx（master+worker） | 已在运行，直接访问验证，别重复启动 |
| 其他服务（httpd 等） | `systemctl stop httpd` 再启动 |
| 不想停别人的服务 | 改 nginx.conf 的 `listen 8080;` |

排查命令：`ss -tlnp | grep :80`、`ps -ef | grep nginx`

**访问不通排查顺序：**

| 排查项 | 命令 |
|---|---|
| 防火墙 | `firewall-cmd --list-all` |
| SELinux | `getenforce` |
| nginx 进程 | `ps -ef \| grep nginx`，没起来看 logs/error.log |
| IP 漂移 | 虚拟机 DHCP 会换 IP，重启后 `ip addr` 确认 |

### 2.5 进程模型与信号控制

| 进程 | 作用 |
|---|---|
| **master** | 主进程：管理 worker、读取配置、处理信号 |
| **worker** | 工作进程：真正处理请求，数量由 `worker_processes` 控制 |

```bash
kill -信号 `cat /usr/local/nginx/logs/nginx.pid`
```

| 信号 | 等价命令 | 作用 |
|---|---|---|
| `TERM`/`INT` | `./nginx -s stop` | 快速停止 |
| `QUIT` | `./nginx -s quit` | 优雅停止（处理完当前请求再退） |
| `HUP` | `./nginx -s reload` | 重载配置，会重开 worker |
| `USR1` | `./nginx -s reopen` | 重新打开日志文件（日志切割） |
| **`USR2`** | — | 平滑升级（启动新 master，新旧并存） |
| `WINCH` | — | 优雅关闭旧 worker（配合 USR2） |

**命令行参数：**

| 参数 | 作用 |
|---|---|
| `-v` | 只查看版本号 |
| `-V` | 版本 + 各种编译信息 |
| `-t` | 检查配置语法 |
| `-T` | 同 -t，且输出完整配置信息 |
| `-s signal` | stop / quit / reopen（≈USR1）/ reload（≈HUP） |
| `-c` | 指定配置文件路径 |
| `-g` | 指定参数配置（少用） |

### 2.6 版本升级与新增模块

**平滑升级（核心命令序列）：**

> 升级原理：USR2 启动新 master，新旧并存；确认新版正常后 QUIT 旧 master。

```bash
# ① 备份旧二进制（不要直接 cp 覆盖！会报 ETXTBSY: 文本文件忙）
mv /usr/local/nginx/sbin/nginx /usr/local/nginx/sbin/nginx.old

# ② 拷贝新编译的二进制
cp /root/nginx/core/nginx-1.28.3/objs/nginx /usr/local/nginx/sbin/nginx

# ③ 语法检查 + 启动新 master
nginx -t
kill -USR2 `cat /usr/local/nginx/logs/nginx.pid`
sleep 1

# ④ 确认新版正常后，关掉旧 master
kill -QUIT `cat /usr/local/nginx/logs/nginx.pid.oldbin`

# ⑤ 验证
nginx -V | grep ssl
```

| 两个 PID 文件 | 内容 |
|---|---|
| `nginx.pid` | 新 master 的 PID（USR2 后写入） |
| `nginx.pid.oldbin` | 旧 master 的 PID |

> 关键经验：
> - **ETXTBSY（文本文件忙）** = 旧 nginx 还在运行，文件被占用，直接 cp 覆盖会失败。解法就是 **mv 改名 → cp 新文件 → USR2 → QUIT**
> - QUIT 前务必确认新版正常（`nginx -V` 有新模块、`curl` 有响应）；新版有问题别 QUIT，`kill -HUP \`cat nginx.pid.oldbin\`` 可回滚
> - `make upgrade` 只做信号切换，**不做编译和安装**，跳过 make 直接 upgrade 等于没升

**新增模块示例（--with-http_ssl_module / --with-stream）：**

```bash
cd /root/nginx/core/nginx-源码目录
make clean                       # 清旧编译产物
./configure <上面全量参数> --with-stream   # 全量参数 + 新模块！
make
mv /usr/local/nginx/sbin/nginx /usr/local/nginx/sbin/nginx.old
cp objs/nginx /usr/local/nginx/sbin/nginx
kill -USR2 `cat /usr/local/nginx/logs/nginx.pid`
sleep 1
kill -QUIT `cat /usr/local/nginx/logs/nginx.pid.oldbin`
nginx -V | grep stream           # 验证模块已编译
```

### 2.7 配置为系统服务 + 环境变量

**① 配置成 systemd 服务（开机自启）**

```bash
vim /usr/lib/systemd/system/nginx.service
```

```ini
[Unit]
Description=nginx web service
Documentation=http://nginx.org/en/docs/
After=network.target

[Service]
Type=forking
PIDFile=/usr/local/nginx/logs/nginx.pid
ExecStartPre=/usr/local/nginx/sbin/nginx -t -c /usr/local/nginx/conf/nginx.conf
ExecStart=/usr/local/nginx/sbin/nginx
ExecReload=/usr/local/nginx/sbin/nginx -s reload
ExecStop=/usr/local/nginx/sbin/nginx -s stop
PrivateTmp=true

[Install]
WantedBy=default.target
```

| 配置段 | 作用 |
|---|---|
| `[Unit]` | 服务描述与依赖：`After=network.target` 等网络就绪后再启动 |
| `[Service]` | 启动/停止/重载命令；`Type=forking` 表示 master 会 fork 出 worker 进程；`PIDFile` 指向 nginx.pid；`ExecStartPre` 启动前先做语法检查 |
| `[Install]` | `WantedBy=default.target` 让服务随系统开机自启 |

```bash
systemctl daemon-reload       # ① 改了 unit 文件必须执行：重新加载定义
systemctl enable --now nginx  # ② 设置开机自启 + 立即启动
systemctl status nginx        # ③ 查看状态
```

| systemctl 命令 | 作用 |
|---|---|
| `systemctl daemon-reload` | 修改 unit 文件后必须执行 |
| `systemctl enable nginx` | 设置开机自启 |
| `systemctl start nginx` | 启动 |
| `systemctl status nginx` | 查看状态（含错误日志） |
| `systemctl reload nginx` | 重载配置（等价 `nginx -s reload`） |
| `systemctl stop nginx` | 停止 |

> ⚠️ 注意：原文里 `Unit]`、`escription=` 等字母丢失是粘贴丢了首字母，上面是**完整正确版**，直接照抄。
> 配了 systemd 服务后，重启虚拟机 nginx 会自动拉起。**当前两台学习机的 nginx 都是手动 `./nginx` 启动的，重启 VM 后必须手动拉起**，这也是之前 JMeter 全超时的原因之一。

**② 配置到系统环境变量（任意目录直接敲 nginx）**

```bash
vim /etc/profile
# 在最后一行追加：
export PATH=$PATH:/usr/local/nginx/sbin
source /etc/profile
nginx -V    # 生效验证
```

| 点 | 说明 |
|---|---|
| 改 `/etc/profile` | 全用户生效（推荐）；只改 `~/.bashrc` 则只对当前用户生效 |
| `source /etc/profile` | 当前终端立即生效；新开的终端窗口也会自动带上 |
| 效果 | 任何目录直接敲 `nginx`、`nginx -t`、`nginx -s reload`，不用再 cd 到 sbin |

### 2.8 核心配置文件结构

配置位置：`/usr/local/nginx/conf/nginx.conf`

```
nginx.conf
├── 全局块（events 和 http 以外的内容）
├── events 块（网络连接相关）
└── http 块
    └── server 块（可多个）
        └── location 块（一个 server 可多个）
```

**全局块：**

| 指令 | 作用 |
|---|---|
| `user user [group]` | 运行 worker 的用户；不指定 group 默认等于用户名，默认 nobody；与 Linux 用户有关，利于权限控制 |
| `master_process on\|off` | 是否开启主进程，默认 on |
| `worker_processes number` | 工作进程数量，用于并发处理请求 |
| `daemon on\|off` | 是否守护进程启动，默认 on（独立于控制终端） |
| `pid 路径` | master 进程 PID 文件路径 |
| `error_log 路径` | 错误日志路径 |
| `include file` | 引入其他配置文件 |

**events 块：**

| 指令 | 作用 |
|---|---|
| `accept_mutex on\|off` | 默认 on：worker 一个一个醒来，防止连接争抢；off：一次性激活所有 worker |
| `multi_accept on\|off` | 默认 off：worker 是否同时接收多个连接，建议 on |
| `worker_connections number` | 单个 worker 的最大连接数 |
| `use epoll` | 事件驱动模型，建议 epoll |

**http 块：**

| 指令 | 作用 |
|---|---|
| `include mime.types` | 媒体类型映射表 |
| `default_type application/octet-stream` | 兜底返回格式（二进制流）。常用：text/plain、text/html、application/json |
| `access_log path [format]` | 访问日志位置和名称 |
| `log_format name 格式` | 日志输出格式，name 与 access_log 的 format 相同 |
| `sendfile on\|off` | 高效文件传输，大幅提升静态资源性能，建议开 |
| `keepalive_timeout time` | 长连接超时时间 |
| `keepalive_requests number` | 一个 keep-alive 连接可使用的请求次数 |

> 一个 http 可有多个 server，一个 server 可有多个 location。access_log 配置遵循**就近原则**（location 覆盖 server）。
> 每次改配置：`./nginx -t` 检查 → `./nginx -s reload` 重载。

---

## 三、静态资源部署

### 3.1 静态资源概念

| 类型 | 内容 |
|---|---|
| 静态资源 | html、css、js、图片、视频等不变的文件 |
| 动态资源 | 需要后端程序生成（JSP、接口返回等），一般部署在 Tomcat |

### 3.2 server 配置基础

```nginx
server {
    listen       80;
    server_name  localhost;
    location / {
        root   html;
        index  index.html index.htm;
    }
}
```

**listen 语法：**

| 写法 | 含义 |
|---|---|
| `listen 127.0.0.1:8000;` | 指定 IP+端口 |
| `listen 127.0.0.1;` | 指定 IP 的所有端口 |
| `listen 8000;` | 指定端口（所有 IP） |
| `listen *:8000;` | 同 listen 8000，`*` 代表所有 IPv4 |
| `listen 80 default_server;` | 指定默认服务器（端口匹配但 server_name 都没命中时兜底） |

> 当 IP 没匹配到任何 server_name 时，匹配到**第一个 server 模块**；可通过 `default_server` 显式指定。

### 3.3 server_name 匹配

| 方式 | 写法 | 说明 |
|---|---|---|
| 精确匹配 | `server_name www.jidai.com;` | 最常用，可空格隔开多个 |
| 通配符 | `server_name *.jidai.com;` | `*` 只能在域名首/尾部，不能放中间（`www.*.com` 不行） |
| 正则匹配 | `server_name ~^www\.\w+\.com;` | 以 `~` 开头，用正则表达式 |

**匹配顺序：**

```
精确匹配 → 通配符开头匹配 → 通配符结尾匹配 → 正则匹配 → default_server → 找不到则 404/第一个 server
```

> 实战：域名解析靠 `/etc/hosts`（Windows: C:\Windows\System32\drivers\etc）。非管理员改 hosts 会被 UAC 拒绝；`1.1.1.1` 是公网 Cloudflare 地址，浏览器直访到不了本机，必须 hosts 映射。

### 3.4 location 匹配优先级（高频考点）

```
= 精确匹配  >  ^~ 前缀匹配(命中即停)  >  正则(~ 区分大小写 / ~* 不区分)  >  普通前缀(取最长)
```

| 写法 | 示例 | 规则 |
|---|---|---|
| 不带符号 | `location /abc` | 前缀匹配：/abc、/abcd、/abcdf 都能访问 |
| `=` | `location = /abc` | 精确匹配，必须完全相等（/abc/ 也不行），优先级最高 |
| `~` | `location ~ \.png$` | 正则匹配，区分大小写 |
| `~*` | `location ~* \.(png\|jpg)$` | 正则匹配，不区分大小写 |
| `^~` | `location ^~ /server` | 普通前缀命中后**不再向后匹配**，可防正则块抢走 |

> 实战教训：
> - 防盗链正则块 `~*\.(html|js|css|png)$` 会抢掉前缀块的请求 → 用 `^~ /server` 或调整正则
> - 正则 location 一旦匹配就**覆盖**普通前缀（取最长规则失效）

### 3.5 root / alias（高频易混）

| 指令 | 拼接规则 | 示例 |
|---|---|---|
| `root` | **root 路径 + location 路径**（最上层目录） | `root html;` + `location /images` → html/images/... |
| `alias` | **替换** location 路径（目录别名） | `alias /data/img;` + `location /images` → /data/img/... |

> 若 location 以 `/` 结尾，alias 也必须以 `/` 结尾；root 无此要求。

### 3.6 index 与 error_page

```nginx
location / {
    root   html;
    index  index.html index.htm;   # 可多个，从左到右匹配
}
error_page   500 502 503 504  /50x.html;
location = /50x.html {
    root   html;
}
```

| 关键点 | 说明 |
|---|---|
| `index` 管目录 | 访问**目录**时自动找默认文件 |
| `error_page` 管出错 | 状态码 → 内部重定向到**具体 URI**，不走 index 逻辑 |
| 为什么用 `=` | 精确匹配优先级最高，保证内部跳转不被 `location /` 干扰 |
| 改状态码 | `error_page 500 502 503 504 =200 /50x.html;` 把响应码改成 200 |
| 跳外链 | `error_page 404 http://www.bilibili.com;` 重定向到外部地址 |
| 命名 location | `error_page 404 @jump_to_error;` + `location @jump_to_error` |

### 3.7 MIME 类型（default_type 相关）

> `default_type` 是**兜底值**：请求的文件扩展名在 mime.types 里找不到对应类型时才用它。`include mime.types;` 之后绝大多数常见类型已自动映射。

| MIME 类型 | 对应文件 | 说明 |
|---|---|---|
| `text/html` | .html .htm | 网页 |
| `text/plain` | .txt | 纯文本 |
| `text/css` | .css | 样式 |
| `text/javascript` | .js | JS |
| `application/json` | .json | JSON 接口返回最常用 |
| `image/png` / `image/jpeg` / `image/gif` | .png .jpg .jpeg .gif | 图片 |
| `video/mp4` | .mp4 | 视频 |
| `application/pdf` / `application/zip` | .pdf .zip | 文件下载 |
| `application/octet-stream` | 任意 | **默认兜底**，浏览器会直接下载而不是打开 |
| `font/woff2` | .woff2 | 字体（前端部署常踩坑） |

### 3.8 传输优化（sendfile / tcp_nopush / tcp_nodelay）

| 指令 | 作用 | 前提 |
|---|---|---|
| `sendfile on` | 高效文件传输，减少用户态↔内核态两次拷贝和进程切换 | — |
| `tcp_nopush on` | 数据先攒到缓冲区，满了再一次性发，提升网络包传输效率 | 必须在 sendfile on 下生效 |
| `tcp_nodelay on` | 有数据就发，提高实时性 | 必须在 keep-alive 开启下生效 |

> tcp_nopush 是"攒够再发"（吞吐优先），tcp_nodelay 是"有就发"（实时优先），两者可同时开。

### 3.9 gzip 压缩

```nginx
gzip on;                     # 开启压缩
gzip_types text/html text/css application/javascript;  # 压缩哪些类型
gzip_comp_level 1;           # 1-9：1 压缩最低最快，9 最高最慢，默认 1
gzip_vary on;                # 响应头加 Vary: Accept-Encoding
gzip_min_length 1024;        # 小于该字节数不压缩（默认 20 字节）
gzip_buffers 4 16k;          # 压缩缓存数量和大小
gzip_disable "MSIE [1-6]\.(.*?)$";  # 匹配 User-Agent 的客户端不压缩
```

| 易混点 | 说明 |
|---|---|
| `gzip` 与 `gzip_static` | 不互斥；gzip_static 直接发预压缩的 .gz 文件 |
| `gzip_min_length` | 默认 20 字节，太小压了没意义 |
| sendfile 与 gzip 的矛盾 | sendfile 数据不进应用程序，但压缩需要进应用 → 两者同开时 nginx 自动处理 |

### 3.10 浏览器缓存（强缓存 / 协商缓存）

```
用户发请求
   ↓
① 本地有缓存吗？
   ├─ 没有 → 直接请求服务器，拿新数据存缓存
   └─ 有 ↓
② 缓存过期了吗？(强缓存)
   ├─ 没过期 → 直接用本地缓存，不发请求 ← 强缓存
   └─ 过期了 ↓
③ 带 ETag / Last-Modified 问服务器(协商缓存)
   ├─ 服务器说 304(没变) → 用本地缓存
   └─ 服务器说 200(变了) → 拿新数据，更新缓存
```

| 缓存类型 | 相关头 | 机制 |
|---|---|---|
| 强缓存 | `Expires`（过期时间）、`Cache-Control: max-age`（秒） | 没过期直接用本地，不发请求 |
| 协商缓存 | `Last-Modified`（最后修改时间）、`ETag`（实体标签） | 每次带条件问服务器，304 就用本地 |

**expires 指令：**

| 写法 | 效果 |
|---|---|
| `expires 时间`（正整数/0） | Cache-Control: max-age=time |
| `expires -1`（负数） | Cache-Control: no-cache（全走协商缓存） |
| `expires epoch` | Expires=1970，Cache-Control: no-cache |
| `expires max` | Cache-Control: max-age=10年 |
| `expires off` | 默认，不设置缓存头 |

> 实战教训：配置了防盗链/新规则但浏览器还显示旧图 = **浏览器缓存**，强刷 Ctrl+F5 或用 expires -1 验证。

### 3.11 跨域 CORS（同源策略）

**同源策略**：协议 + IP(域名) + 端口 三者全部相同才叫同源，A 页面异步请求 B 服务器数据 = 跨域。

```nginx
location /getUser {
    default_type application/json;
    add_header Access-Control-Allow-Origin *;              # 允许来源：* 或指定 http://192.168.228.128
    add_header Access-Control-Allow-Methods GET,POST,PUT,DELETE;
    return 200 '{"id":1,"name":"jidai","age":18}';
}
```

| 坑 | 说明 |
|---|---|
| `Access-Control-Allow-Origin http:192.168.228.128` | 少个斜杠 `http:` 应为 `http://`，浏览器不识别 |
| 指定来源写法 | `add_header Access-Control-Allow-Origin http://192.168.228.128;` |

### 3.12 防盗链 valid_referers

**原理**：HTTP 头 `Referer` 告诉服务器"这个请求是从哪个页面链接过来的"。nginx 把 Referer 和 valid_referers 匹配，匹配不上就把 `$invalid_referer` 置 1。

```nginx
location ~*\.(html|js|css|png)$ {
    valid_referers none blocked www.bilibili.com;   # 白名单
    if ($invalid_referer) {
        return 403;
    }
    expires max;
}
```

| 参数 | 含义 |
|---|---|
| `none` | 没有 Referer 头也允许（直接输 URL 访问） |
| `blocked` | Referer 被防火墙/代理过滤后也允许 |
| `www.bilibili.com` | 白名单域名（可多个），支持 `*.` 通配符和正则 |

> 高频坑：
> - **`none` 和 `blocked` 必须一起写**，单独写 `none` 会报错：`the "none" or "blocked" referers are specified ... without any valid referer`
> - 正则 location 抢前缀块会导致防盗链不生效（location 优先级问题）
> - **Referer 什么时候会带上**：页面里的 img/script/link 等资源请求会带（来源是当前页面 URL）；地址栏直接输入、或超链接跳转**不带** Referer（属 none）
> - 浏览器缓存也会让"改了配置还看到图"

### 3.13 rewrite 地址重写

依赖 pcre（正则库），由 ngx_http_rewrite_module 解析。

```nginx
rewrite ^/rewrite/url\w*$  https://www.bilibili.com;      # 跳外网
rewrite ^/rewrite/(testbreak)\w*$  /$1 last;              # 捕获组 + last
rewrite ^/rewrite/(testreturn)\w*$  /$1 last;
```

**核心指令：**

| 指令 | 作用 |
|---|---|
| `set $key value;` | 设置变量（不能和 nginx 预设全局变量重名） |
| `if (条件) {}` | 条件判断：`~` 区分大小写、`~*` 不区分；`-f` 文件存在、`-d` 目录存在、`-e` 文件或目录存在、`-x` 可执行；前面加 `!` 取反 |
| `break` | 退出 rewrite，不匹配其他 location，在当前 root 找资源 |
| `return code [text/url]` | 直接返回状态码/重定向；301 永久、302 临时 |
| `rewrite regex replacement [flag]` | 重写规则 |

**flag 四种：**

| flag | 行为 |
|---|---|
| `last` | 匹配后**去其他 location 块继续匹配**（最常用） |
| `break` | 停止 rewrite，不换 location，在本 location 的 root 下找文件 |
| `redirect` | 返回 302 临时重定向（浏览器地址栏变化） |
| `permanent` | 返回 301 永久重定向 |

**应用场景：** 域名跳转（www→不带 www）、域名镜像（旧目录跳新目录）、URL 简化（长地址正则转短）、防盗链完善。

> 实战教训：rewrite 多次失败大多是**缺括号/缺斜杠/正则写错**；`~^/rewrite/(testbreak)\w*$` 里捕获组 `$1` 配合 `last` 是最常用组合。

### 3.14 URL 组成（请求报文里）

**浏览器地址栏 URL ≠ 请求报文里的 URL：**

| 组成部分 | 地址栏（你看到的） | 请求行里实际发出 |
|---|---|---|
| 协议 `http://` | ✅ | ❌（版本单独写 HTTP/1.1） |
| 主机 `192.168.228.128:81` | ✅ | ❌（放 Host 请求头） |
| 路径 `/server/44.html` | ✅ | ✅ |
| 参数 `?name=jidai` | ✅ | ✅ |
| 锚点 `#top` | ✅ | ❌（根本不发，浏览器自留地） |

```
实际请求行：GET /server/44.html?name=jidai HTTP/1.1
            Host: 192.168.228.128:81
```

| nginx 变量 | 含义 | 对应 |
|---|---|---|
| `$request_uri` | 请求行里原样（路径+参数，未解码） | `/server/44.html?name=jidai` |
| `$uri` | nginx 处理后的路径（去参数、可被 rewrite 改） | `/server/44.html` |
| `$args` | 查询参数（= $query_string） | `name=jidai` |
| `$scheme` | 协议 | http |
| `$host` | 主机（不带端口） | 192.168.228.128 |

---

## 四、代理

### 4.1 正向代理 vs 反向代理

```
正向代理：客户端 → 代理 → 目标服务器，代表【客户端】，隐藏客户端 IP
反向代理：客户端 → 代理 → 后端多台服务器，代表【服务器】，隐藏后端真实服务器
```

| 对比项 | 正向代理 | 反向代理 |
|---|---|---|
| 配置方 | 客户端（浏览器/本机设置） | 服务端配置，客户端无感知 |
| 代表对象 | 客户端 | 后端服务器集群 |
| 隐藏对象 | 客户端 IP | 后端服务器 IP |
| 客户端感知 | 知道代理存在 | 以为代理就是目标服务器 |
| 典型场景 | 内网出口、梯子 | Nginx 负载均衡、统一入口、HTTPS |

> 记忆口诀：**正向藏客户端，反向藏服务器。**

### 4.2 正向代理配置

```nginx
server {
    listen 8090;
    resolver 8.8.8.8;                       # DNS 解析器
    location / {
        proxy_pass http://$host$request_uri;  # 拿客户端请求的 host 和 url
        proxy_set_header Host $host;
    }
}
```

**链路：** 客户端在浏览器/系统配置代理 IP+端口 → 请求到代理端 nginx → nginx 拿 Host 和 URL 用 `proxy_pass http://$host$request_uri` 转发 → 服务端响应原路返回。

### 4.3 反向代理配置

```nginx
server {
    listen 80;
    location / {
        proxy_pass http://192.168.56.101;    # 转发到后端
        proxy_set_header username jidai;     # 添加/修改请求头
    }
}
```

| 指令 | 作用 |
|---|---|
| `proxy_pass url` | 转发地址（可带路径、可带变量） |
| `proxy_set_header 字段 值` | 添加/删除请求头（如 Host、X-Real-IP） |
| `proxy_redirect redirect replacement` | 修改后端返回的 Location/Refresh 头 |

> 实战教训：
> - 后端 IP 写错（192.168 写成 192.128/192.169）→ 502/超时
> - `if (!-f $request_filename)` 对目录 `/` 永远"不存在" → 无限 302 死循环，改用 `if (!-e ...)`

### 4.4 安全隔离

客户端**永远不直接连后端**，只连代理（nginx）一个入口；防火墙只开放代理的 80/443，后端全藏内网，客户端根本不知道它们存在。

---

## 五、HTTPS 与 SSL

### 5.1 HTTP vs HTTPS

| 对比 | HTTP | HTTPS |
|---|---|---|
| 传输内容 | 密码、账号、请求体明文，抓包可见 | 加密，抓包看到乱码 |
| 流量劫持 | 运营商/中间人可篡改页面（插广告） | 篡改即失效 |
| 身份验证 | 无法确认对方是谁 | 证书验证服务器身份 |

> HTTPS = HTTP + TLS；TLS 是 SSL 3.0 的继任者，网课先讲 SSL，学完不用重学，同一套东西。

### 5.2 自签证书（一键生成，2048 位）

```bash
mkdir -p /root/cert
openssl req -x509 -newkey rsa:2048 -nodes \
  -keyout /root/cert/server.key -out /root/cert/server.crt \
  -days 365 -subj "/CN=www.jidai.com"
```

> 必须 2048 位！Rocky 9 的 OpenSSL 3 默认安全等级**拒绝 1024 位**证书：
> `SSL_CTX_use_certificate() failed (SSL: error:0A00018F:SSL routines::ee key too small)`

### 5.3 HTTPS server 配置

```nginx
server {
    listen       443 ssl;
    server_name  localhost;
    ssl_certificate      /root/cert/server.crt;
    ssl_certificate_key  /root/cert/server.key;
    ssl_session_cache    shared:SSL:1m;
    ssl_session_timeout  5m;
    ssl_ciphers  HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers  on;
    location / {
        root   html;
        index  index.html index.htm;
    }
}
```

> 浏览器访问 `https://192.168.228.128/` 会提示自签证书不安全，点"继续访问"即可验收（自签警告属正常，`curl -skI` 的 ssl_verify_result=18 也是自签正常现象）。正式上线去阿里云/腾讯云买证书（需域名）。

---

## 六、负载均衡

### 6.1 为什么需要负载均衡

服务器处理并发能力有限、可能宕机。系统扩展两种方式：

| 扩展方式 | 思路 | 代价 | 上限 |
|---|---|---|---|
| **纵向扩展**(scale up) | 一台机器加 CPU/内存 | 花钱换硬件 | 受硬件限制 |
| **横向扩展**(scale out) | 加机器多台干活 | 需要负载均衡器分发 | 理论上无限 |

> 负载均衡器侧重**内容一样**（分发到集群），反向代理侧重**内容不一样**（转发到不同后端）。

### 6.2 七层 vs 四层负载均衡

| 概念 | 在第几层 | 对应知识 |
|---|---|---|
| 浏览器输 URL、Host 头 | 7 应用层 | HTTP、server_name 匹配 |
| 80/443 端口 | 4 传输层 | listen 80、443 ssl |
| IP 地址 | 3 网络层 | 192.168.228.128 |
| **nginx 负载均衡** | **7 层 (HTTP)** | 按 URL/Host/Cookie 分发，能看到 HTTP 内容 |
| **四层负载均衡**(如 LVS) | **4 层 (TCP/IP)** | 只按 IP+端口转发，更快但看不到内容 |

### 6.3 upstream 配置（7 层负载均衡）

```nginx
upstream backend {
    server 192.168.56.101:80;
    server 192.168.56.101:8080;
    server 192.168.56.101:5672;
}
server {
    listen 81;
    location / {
        proxy_pass http://backend;
    }
}
```

| upstream server 状态参数 | 作用 |
|---|---|
| `weight=2` | 权重，默认 1 |
| `down` | 当前 server 不参与负载均衡 |
| `backup` | 预留备份服务器，其他全挂了才上 |
| `max_fails` + `fail_timeout` | 允许失败次数 + 失败后暂停时间（故障转移） |
| `max_conns` | 最大连接数 |

> 高频坑：**upstream 里 `server` 只能写 IP[:端口]，不能带路径**！`server 192.168.56.101:80/server1;` 会报 `invalid host in upstream`。路径属于 location/proxy_pass 层。

### 6.4 负载均衡算法一览

| 算法 | 配置 | 分配规则 | 官方内置? | 适用/注意 |
|---|---|---|---|---|
| 轮询 | （默认） | 轮流分发 | ✅ | 默认、最常用 |
| 加权轮询 | `weight=2` | 按权重比例分 | ✅ | 服务器性能不同时 |
| ip_hash | `ip_hash;` | 按客户端 IP 哈希，**同一 IP 固定同一台** | ✅ | 会话保持；单机压测 IP 全相同会**全打一台**，负载均衡失效 |
| least_conn | `least_conn;` | 谁连接少分给谁 | ✅ | **生产推荐**，请求耗时不均时 |
| url_hash | `hash $request_uri;` | 按 URL 哈希，同一 URL 固定一台 | ✅ | 缓存命中场景（配 `consistent` 是一致性哈希） |
| fair | 第三方模块 | 按后端**响应时间**，谁快多分谁 | ❌ 需编译 | 用得少，官方有 least_conn 替代 |

> ip_hash 和 url_hash 区别：**ip_hash 按客户端 IP（单机压测 IP 全相同会全打一台、NAT 后一堆人共享一个 IP 也没意义）；url_hash 按 URL（IP 不同没关系）**。

### 6.5 四层负载均衡（stream 模块，用的少）

| 方案 | 类型 | 特点 | 适用 |
|---|---|---|---|
| **LVS** | 内核态 L4 | 性能最高，经典方案 | 大规模高并发 |
| **HAProxy** | 专业 L4/L7 代理 | 功能全 | 中小规模讲究 |
| **云负载均衡**(SLB/NLB) | 云厂商托管 | 免运维 | 云上主流 |
| **nginx stream** | Web 服务器兼职 | 配置简单、与 nginx 统一管理 | 小项目顺带转发端口 |

> **LVS 不是中间件**：它是 Linux 内核自带功能（ip_vs 模块），内核态转发所以性能高；配上 `ipvsadm` 工具配置规则，三大模式：NAT / DR / TUN。
> nginx 做 4 层只是"兼职"（stream 块在 main 层，和 http 平级），生产主流是 LVS/HAProxy/云 LB。

```nginx
stream {
    upstream mysql_pool {
        server 192.168.56.101:3306;
        server 192.168.56.101:3307;
    }
    server {
        listen 33000;
        proxy_pass mysql_pool;
    }
}
```

### 6.6 高可用（keepalived）—— 了解概念即可

| 技术 | 解决什么 | 核心机制 | 类似物 |
|---|---|---|---|
| keepalived | IP 高可用：主挂了 VIP 漂到备 | VRRP 心跳 + VIP 虚拟IP + 主备漂移 | ≈ **Redis 哨兵**（故障切换） |
| Redis 主从 | 数据冗余（复制） | RDB/AOF 同步 | 只是"备胎"，不会自动切换 |
| Redis 哨兵 | 自动故障转移 | 心跳监控 + 选举新主 | ≈ keepalived |

> 记忆：**"keepalived ≈ Redis 哨兵"（都做故障切换），Redis 主从只是复制数据。** 非运维方向了解概念即可。

### 6.7 动静分离

```nginx
# 静态资源 → nginx 自己
location ~* \.(html|css|js|png|jpg)$ {
    root html;
    expires max;
}
# 动态请求 → 转发 Tomcat
location / {
    proxy_pass http://192.168.56.101:8080;
}
```

### 6.8 JMeter 压测验证负载均衡（实战）

**测试目标**：压 81 端口（upstream 池），观察请求是否被轮询分发到 80/8080/5672。

**JMeter 使用要点：**

| 项 | 要点 |
|---|---|
| 测试计划结构 | 线程组(nginx) → HTTP请求采样器 → 聚合报告/查看结果树 |
| 线程组 | 200 线程、Ramp-up 1s、循环 1 次 |
| HTTP 请求 | 协议 **http**（默认值别写成 tcp，否则 100% 异常）、服务器 IP、端口 81、路径 / |

**全链路排错顺序（压测失败排查）：**

| 层 | 检查 | 现象 |
|---|---|---|
| JMeter 配置 | 协议是否 http、有没有 HTTP 请求采样器 | 全异常、平均 21084ms≈连接超时 |
| 后端服务 | `ps -ef \| grep nginx` 看后端是否运行 | 后端没启动 → 81 全超时 |
| 网络 | 从 Windows 测 `后端IP:80`（python socket） | 防火墙只放行 22 导致 80/8080/5672 全被拒 |
| 防火墙 | `firewall-cmd --list-all` | 放行后端所有池端口 |
| 负载均衡验证 | 看三台后端 access.log 或响应内容 | 轮询时应三台都出现请求 |

> 实战教训：**手动启动的 nginx 重启虚拟机后不会自动启动**，开机后要手动 `/usr/local/nginx/sbin/nginx`（或配 systemd 服务）。演示/考试前先确认两台机器的 nginx 都在跑。

---

## 七、开发高频避坑汇总

1. **改完 nginx.conf 必须**：`./nginx -t` 检查语法 → `./nginx -s reload` 重载，改完不 reload 不生效；
2. 启动报 `bind() failed (98: Address already in use)` = 端口被占，`ss -tlnp | grep :80` 查占用者，**nginx 已在跑就别重复启动**；
3. **ETXTBSY(文本文件忙)** = 旧 nginx 还在运行，直接 cp 覆盖失败 → **mv 改名 → cp 新文件 → kill -USR2 → kill -QUIT** 平滑升级；
4. `make upgrade` **只做信号切换不做编译安装**，必须先 `make && make install` 或手动 cp objs/nginx；
5. 平滑升级后先验证新版正常（`nginx -V`、curl）再 QUIT 旧 master，否则旧进程留着可回滚；
6. **增量编译新增模块，configure 参数必须全量带上再加新的**（`--with-stream`/`--with-http_ssl_module`），否则丢旧模块；
7. configure 多行写法：每行末尾 `\` 后**不留空格**，最后一行不加 `\`；
8. 防火墙加了 `--permanent` 必须 `--reload`；后端机防火墙要放行负载均衡池的所有端口；
9. `location` 匹配优先级：`=` > `^~` > 正则 > 普通前缀(取最长)；正则命中覆盖前缀；防盗链正则块会抢前缀块的请求；
10. `root` 拼接 URL 路径，`alias` 直接替换前缀，别混用；
11. `valid_referers` 的 **none 和 blocked 必须一起写**，单独写 none 直接报错；防盗链生效看 Referer：img/script 资源请求带 Referer，直接输 URL 不带（属 none）；
12. `upstream` 里 `server` 只能写 **IP[:端口] 不能带路径**，路径属于 location/proxy_pass 层；
13. `Access-Control-Allow-Origin http:192.168.228.128` 少斜杠 = 跨域失效，要 `http://`;
14. **Rocky 9 的 OpenSSL3 拒绝 1024 位证书**（ee key too small），自签证书一律 rsa:2048；
15. 后端 IP 别写错（192.168 vs 192.128/192.169）；`if (!-f)` 对目录永远为假导致死循环，用 `!-e`；
16. **手动启动的 nginx 重启虚拟机后不会自动启动**，演示前先确认 `ps -ef | grep nginx`；
17. JMeter 压测：协议必须 `http`（不是 tcp）、线程组下要有 HTTP 请求采样器，否则 100% 异常；
18. 浏览器缓存会骗你：改了配置还看到旧图/旧页面，强刷 Ctrl+F5 或 `expires -1` 验证；
19. 虚拟机 DHCP 会让 IP 漂移，重启后访问不通先 `ip addr` 确认新 IP，建议配静态 IP；
20. vim 里文件出现奇怪的黄色高亮 = 搜索残留，`:noh` 清掉，`~/.vimrc` 加 `set nohlsearch` 一劳永逸。
