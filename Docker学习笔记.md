# Docker 学习笔记

> 适用环境:Rocky Linux 9.8,dnf 包管理器
> 安装版本:Docker 29.8.1 + Compose v5.5.1

---

## 1. Docker 是什么

快速构建、运行、管理应用的工具。把应用和运行环境打包成镜像,到处都能跑。

---

## 2. 安装(Rocky Linux)

### 2.1 环境检查

```bash
cat /etc/rocky-release     # 系统版本
uname -r                    # 内核
df -h /                     # 磁盘空间(建议至少 10G)
free -h                     # 内存
```

### 2.2 添加仓库

```bash
# 安装 dnf 插件
dnf install -y dnf-plugins-core

# 直接用阿里云源(国内不需要官方源)
curl -sL -o /etc/yum.repos.d/docker-ce.repo https://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo

# 刷新缓存
dnf clean all && dnf makecache

```

### 2.3 安装

```bash
dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

docker --version
docker compose version
```

### 2.4 启动服务

```bash
systemctl enable --now docker       # 启动 + 开机自启
systemctl status docker --no-pager   # 查看状态
```

### 2.5 配置镜像加速器(国内必需)

```bash
vim /etc/docker/daemon.json
```

写入:
```json
{
  "registry-mirrors": [
    "https://docker.1panel.live",
    "https://docker.m.daocloud.io",
    "https://docker.1ms.run"
  ]
}
```

```bash
systemctl restart docker
docker info | grep -A3 'Registry Mirrors'
```

### 2.6 验证

```bash
docker run --rm hello-world
# 看到 Hello from Docker! 即成功
```

---

## 3. 核心概念

### 3.1 三个核心词

| 概念 | 说明 |
|------|------|
| **镜像(Image)** | 打包好的"安装包",包含应用 + 运行环境 + 依赖 + 配置 |
| **容器(Container)** | 镜像运行起来的实例,是隔离的运行环境 |
| **镜像仓库(Registry)** | 存放镜像的平台,官方 Docker Hub,国内用阿里云 |

### 3.2 架构一句话

```
Client(你敲命令) → Docker Daemon(守护进程) → 本地没镜像就从仓库拉 → 存到本地 → 实例化成容器运行
```

### 3.3 跑一个 MySQL 示例

```bash
docker run -d \
    --name mysql \
    -p 3306:3306 \
    -e TZ=Asia/Shanghai \
    -e MYSQL_ROOT_PASSWORD=20070408llT \
    mysql
```

**参数说明**:
- `-d`:后台运行
- `--name`:容器名(必须唯一)
- `-p 宿主机端口:容器端口`:端口映射
- `-e key=value`:环境变量(MySQL 必须设 `MYSQL_ROOT_PASSWORD`)
- 最后是镜像名 `repository:tag`,不写 tag 默认 `latest`

---

## 4. 常用命令

### 4.1 镜像相关

| 命令 | 作用 |
|------|------|
| `docker pull 镜像名` | 从仓库拉取镜像 |
| `docker images` | 查看本地所有镜像 |
| `docker rmi 镜像名` | 删除镜像 |
| `docker save -o 文件名.tar 镜像名:版本` | 导出镜像到 tar |
| `docker load -i 文件名.tar` | 从 tar 导入镜像 |

### 4.2 容器相关

| 命令 | 作用 |
|------|------|
| `docker ps` | 查看运行中的容器 |
| `docker ps -a` | 查看所有容器(含停止的) |
| `docker stop 容器名` | 停止容器 |
| `docker start 容器名` | 启动已停止的 |
| `docker restart 容器名` | 重启 |
| `docker rm -f 容器名` | 强制删除 |
| `docker logs 容器名` | 查看日志 |
| `docker logs -f 容器名` | 持续跟踪日志 |
| `docker exec -it 容器名 bash` | 进入容器内部(exit 退出) |
| `docker inspect 容器名` | 查看详细信息(挂载、网络、环境变量) |
| `docker system df` | 查看磁盘占用 |

### 4.3 别名配置(美化 docker ps)

在 `/root/.bashrc` 末尾加:
```bash
alias dps='docker ps --format "table {{.ID}}\t{{.Image}}\t{{.Ports}}\t{{.Status}}\t{{.Names}}"'
```
生效:
```bash
source ~/.bashrc
```

---

## 5. 数据卷(Volume)

### 5.1 为什么要用

- 容器是精简系统,没有 vi/vim,改文件麻烦
- 容器删了数据就没了
- 数据卷 = 宿主机目录和容器目录的映射桥梁,**双向同步**

### 5.2 两种挂载方式

| 方式 | 写法 | 适用场景 |
|------|------|----------|
| **命名卷** | `-v 卷名:/容器目录` | 数据库等"程序自己管"的数据 |
| **绑定挂载** | `-v /宿主绝对路径:/容器目录` | 配置文件、网页等"要亲手改"的文件 |

> **口诀**:数据用卷,文件用绑定

### 5.3 常用命令

| 命令 | 作用 |
|------|------|
| `docker volume ls` | 查看所有卷 |
| `docker volume create 卷名` | 创建卷 |
| `docker volume inspect 卷名` | 查看卷在宿主机的实际路径 |
| `docker volume rm 卷名` | 删除卷 |
| `docker volume prune` | 清理无用卷(**会误删匿名卷,慎用**) |

### 5.4 注意事项

- 挂载**只能在创建容器时指定**,创建后不能改(要改就删了重建)
- `-v 本地目录:容器目录`,本地目录必须是**绝对路径**,否则被当成命名卷
- MySQL 镜像会自动创建**匿名卷**(名字是 hash),不好管理,建议手动用命名卷

---

## 6. 自定义镜像(Dockerfile)

### 6.1 JDK / JRE / JVM

```
JDK(开发工具包)
 ├── JRE(运行环境)
 │    ├── JVM(Java 虚拟机)
 │    └── 核心类库
 └── 开发工具:javac(编译器)、javadoc、jar 等
```

- JDK 9 以后不再单独发布 JRE,直接装 JDK 就够了
- 只跑程序用 JRE,开发用 JDK
- LTS 版本:8、11、17、21(推荐 17)

### 6.2 部署 Java 应用的步骤

1. 准备 Linux 环境
2. 安装 JRE 并配置环境变量
3. 拷贝 jar 包
4. 运行 jar 包

Docker 把这四步写成 Dockerfile,一键打包。

### 6.3 Dockerfile 常用指令

| 指令 | 作用 |
|------|------|
| `FROM 镜像:标签` | 指定基础镜像(起点) |
| `ENV KEY=value` | 设置环境变量 |
| `COPY 本地文件 镜像路径` | 把本地文件复制进镜像 |
| `RUN 命令` | **构建时**执行(装软件、解压等) |
| `ENTRYPOINT ["命令","参数"]` | **容器启动时**执行 |
| `EXPOSE 端口` | 声明暴露端口 |

### 6.4 实际示例

```dockerfile
# 基础镜像:Adoptium Temurin 17 JRE (Ubuntu 22.04)
FROM eclipse-temurin:17-jre-jammy

# 时区
ENV TZ=Asia/Shanghai
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

# 拷贝 jar
COPY hm-service.jar /app.jar

# 入口(加 --add-opens 解决 JDK 17 反射限制)
ENTRYPOINT ["java", "--add-opens", "java.base/java.lang.invoke=ALL-UNNAMED", "-jar", "/app.jar"]
```

> **为什么用 eclipse-temurin 而不是 openjdk**:
> 官方 openjdk 镜像已停止维护,eclipse-temurin 由 Adoptium 基金会维护,大厂背书,长期更新。

### 6.5 构建命令

```bash
docker build -t 镜像名:版本 .
# -t 给镜像起名,最后的 . 是构建上下文
```

---

## 7. 网络

### 7.1 默认网络

- 装 Docker 后自动创建 `docker0` 网桥(172.17.0.1/16)
- 所有不指定网络的容器都在这个默认网络
- **默认网络容器之间只能用 IP 访问,不能用容器名**

### 7.2 自定义网络(推荐)

```bash
# 创建网络
docker network create 网络名

# 运行容器时指定网络
docker run -d --name mysql --network 网络名 mysql

# 把已有容器加入网络
docker network connect 网络名 容器名
```

**好处**:容器之间可以直接用**容器名**互相访问(内置 DNS)。比如后端配置写 `jdbc:mysql://mysql:3306`,这里的 `mysql` 就是容器名。

### 7.3 常用命令

| 命令 | 作用 |
|------|------|
| `docker network ls` | 查看所有网络 |
| `docker network create 名称` | 创建网络 |
| `docker network connect 网络名 容器名` | 把容器加入网络 |
| `docker network inspect 网络名` | 查看详情(里面有哪些容器) |

---

## 8. 部署实战

### 8.1 架构

```
前端(nginx 18080/18081) → 后端 Java(hmall 8080) → 数据库(mysql 3306)
```

所有容器放在同一个自定义网络,用容器名互相访问。

### 8.2 nginx 配置要点

```nginx
# 前端静态文件
location / {
    root /usr/share/nginx/html/hmall-portal;
}

# /api 反代到后端,去掉 /api 前缀
location /api {
    rewrite /api/(.*) /$1 break;
    proxy_pass http://hmall:8080;
}
```

### 8.3 Docker Compose

把一堆 `docker run` 写成一个 yml,一键启动/停止所有服务。

**常用命令**:

| 命令 | 作用 |
|------|------|
| `docker compose up -d` | 后台启动所有服务 |
| `docker compose down` | 停止并删除所有容器和网络 |
| `docker compose ps` | 查看状态 |
| `docker compose logs -f` | 实时看日志 |
| `docker compose exec 服务名 bash` | 进入容器 |
| `docker compose build` | 重新构建镜像 |
| `docker compose up -d --build` | 改了代码后重新构建并启动 |
| `docker compose config` | 验证 yml 语法 |

**常用选项**:

| 选项 | 作用 |
|------|------|
| `-d` | 后台运行 |
| `--build` | 启动前重新构建 |
| `--force-recreate` | 强制重建容器 |
| `-v` | down 时连数据卷一起删(**危险,慎用**) |

> **注意**:`depends_on` 只保证启动顺序,不保证 mysql 真的准备好了。

---

## 9. 踩坑记录

### 9.1 版本不兼容

| 坑 | 原因 | 解决 |
|----|------|------|
| Lombok 编译报错 | 1.18.20 不兼容 JDK 21 | 升级到 1.18.34 |
| MyBatis-Plus 反射报错 | 3.4.3 不兼容 JDK 17 | 升级到 3.5.5 + 加 `--add-opens` |

### 9.2 连接问题

| 坑 | 原因 | 解决 |
|----|------|------|
| 后端连不上数据库 | 容器不在同一网络 | 都加入同一个自定义网络 |
| Access denied | root@'%' 密码和应用配置不一致 | 统一密码 |
| 默认网络不能用容器名 | 默认 docker0 没有 DNS | 用自定义网络 |

### 9.3 其他

| 坑 | 原因 | 解决 |
|----|------|------|
| `volume prune` 误删数据 | 匿名卷名是 hash | 用命名卷 |
| MySQL 改密码不生效 | 数据目录已有数据 | 用 ALTER USER |
| Dockerfile 改了不生效 | 构建用了缓存 | `docker build --no-cache` |
| 官方源 SSL 报错 | 国内网络不可达 | 换阿里云源 |
| 拉镜像 connection refused | docker.io 被墙 | 配镜像加速器 |

---

## 10. 一句话总结

> **镜像 = 安装包,容器 = 运行实例,数据卷 = 持久化桥梁,自定义网络 = 容器间通信通道,Compose = 一键编排**
