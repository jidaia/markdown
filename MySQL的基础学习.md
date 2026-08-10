# MySQL 基础学习笔记

## 一、基础概念

| 概念 | 全称 / 说明 |
|---|---|
| **数据库** | 存储数据的仓库 |
| **关系型数据库** | 使用二维表来维护数据的数据库（如 MySQL、Oracle） |
| **非关系型数据库** | 不用表存储（如 Redis、MongoDB） |
| **DBMS** | Database Management System，数据库管理系统；一个 DBMS 下可以有多个数据库，一个数据库可以有多张表 |
| **SQL** | Structured Query Language，结构化查询语言，用于操作关系型数据库 |

**SQL 基本规则：**
- 语句以分号 `;` 结尾
- **不区分大小写**
- 注释：`-- 内容`、`# 内容`（单行）、`/* 内容 */`（多行）

---

## 二、环境变量配置与 MySQL 服务命令

| 序号 | 命令 | 作用 |
|---:|---|---|
| 1 | `mysqld --initialize-insecure` | 初始化数据库，在 mysql 文件夹生成 data 目录 |
| 2 | `mysqld --install mysql` | 注册成 Windows 系统服务 |
| 3 | `net start mysql` | 启动 MySQL 服务 |
| 4 | `net stop mysql` | 停止 MySQL 服务 |
| 5 | `mysqladmin -u root -p password 密码` | 设置 root 密码 |
| 6 | `mysql -uroot -p` | 登录 MySQL（回车后输入密码） |
| 7 | `exit` | 退出 MySQL 连接 |

---

## 三、SQL 四大语句分类

| 缩写 | 全称 | 中文名称 | 作用 | 典型关键字 | 一句话记忆 |
|---|---|---|---|---|---|
| **DDL** | Data Definition Language | 数据定义语言 | 定义库、表、字段等**数据库对象** | `create` `drop` `alter` | 管架子 |
| **DML** | Data Manipulation Language | 数据操作语言 | 操作表里的**行数据**：增删改 | `insert` `delete` `update` | 管数据改动 |
| **DQL** | Data Query Language | 数据查询语言 | 查询表中的数据记录 | `select` | 只查不改 |
| **DCL** | Data Control Language | 数据控制语言 | 创建用户、分配权限、管控访问 | `grant` `revoke` `create user` | 管账号权限 |

> 补充：部分教材还会提到 **TCL**（事务控制语言）：`commit`、`rollback`，用于事务提交与回滚。

**语句分类示例：**
```sql
create database Test01;   -- DDL：创建数据库对象
show databases;           -- DQL：查询
use Test01;               -- 切换当前数据库
```

---

## 四、DDL — 数据库操作

| 操作 | 语法 | 示例 |
|---|---|---|
| 查询所有数据库 | `show databases;` | `show databases;` |
| 查看当前数据库 | `select database();` | `select database();` |
| 创建数据库 | `create database [if not exists] 库名;` | `create database if not exists Test01;` |
| 使用 / 切换数据库 | `use 数据库名;` | `use Test01;` |
| 删除数据库 | `drop database [if exists] 库名;` | `drop database if exists Test01;` |

> `database` 可以用 `schema` 替代，效果相同。

---

## 五、DDL — 表操作

### 5.1 表查询

| 操作 | 语句 |
|---|---|
| 查看当前库所有表 | `show tables;` |
| 查看表结构（字段信息） | `desc 表名;` |
| 查看建表语句 | `show create table 表名;` |

### 5.2 建表语句语法

```sql
create table 表名(
    字段1 字段类型 [约束] [comment '字段1注释'],
    字段2 字段类型 [约束] [comment '字段2注释'],
    ……
    字段n 字段类型 [约束] [comment '字段n注释']
)[comment '表注释'];
```

| 组成部分 | 作用 |
|---|---|
| `create table 表名` | 声明创建一张数据表 |
| 字段名 | 定义列的名称 |
| 字段类型 | 指定该列存储的数据类型 |
| `[约束]` | 可选：主键、非空、唯一、默认值等 |
| `comment 'xxx'` | 注释，**必须加单引号** |

**注意事项：**
1. 多个字段用**逗号**隔开，最后一个字段后**不加逗号**
2. `[]` 表示可选部分
3. 注释字符串必须用**单引号**包裹

**完整示例：**
```sql
create table user(
    id int primary key comment '用户编号',
    name varchar(20) not null comment '用户姓名',
    age int comment '用户年龄'
) comment '用户信息表';
```

### 5.3 修改表结构（ALTER TABLE）

| 功能 | 语法模板 | 示例 |
|---|---|---|
| **添加字段** | `alter table 表名 add 字段名 类型(长度) [comment 注释] [约束];` | `alter table tb_emp add age int comment '年龄';` |
| **修改字段类型**（不改名字） | `alter table 表名 modify 字段名 新类型(长度);` | `alter table tb_emp modify name varchar(20);` |
| **修改字段名+类型** | `alter table 表名 change 旧字段名 新字段名 类型(长度);` | `alter table tb_emp change name realname varchar(10);` |
| **删除字段** | `alter table 表名 drop column 字段名;` | `alter table tb_emp drop column age;` |
| **修改表名** | `rename table 表名 to 新表名;` | `rename table tb_emp to emp;` |
| **删除表** | `drop table [if exists] 表名;` | `drop table if exists tb_emp;` |

### 5.4 modify vs change 辨析

| 关键字 | 能否改字段名 | 能否改类型/约束 | 语法特点 |
|---|:---:|:---:|---|
| `modify` | ❌ | ✅ | 只写一次字段名 |
| `change` | ✅ | ✅ | 旧名、新名都要写（不改名也要写两遍相同的） |

**示例对比：**
```sql
-- modify：只改类型，名字不变
alter table tb_emp modify password varchar(30);

-- change：既改名字又改类型
alter table tb_emp change password pwd varchar(25);
```

### 5.5 修改 / 删除约束（拓展）

| 操作 | 语句 |
|---|---|
| 删除唯一约束 | `alter table 表名 drop index 约束名;` |
| 添加唯一约束 | `alter table 表名 add constraint 约束名 unique(字段名);` |

> ⚠️ **生产环境提醒**：表有大量数据时，`alter` 操作会锁表，尽量不要在高峰期执行。

---

## 六、MySQL 五大约束

| 约束 | 关键字 | 描述 | 一张表数量限制 |
|---|---|---|---|
| 非空约束 | `not null` | 字段值不能为 `null` | 可多个 |
| 唯一约束 | `unique` | 字段值唯一、不重复 | 可多个 |
| 主键约束 | `primary key` | 一行数据的唯一标识，**非空 + 唯一** | **只能 1 个** |
| 默认约束 | `default` | 未指定值时自动填入默认值 | 可多个 |
| 外键约束 | `foreign key` | 两张表建立连接，保证数据一致性 | 可多个 |

### 重点辨析

| 对比项 | 主键 `primary key` | 唯一约束 `unique` |
|---|---|---|
| 是否允许 NULL | ❌ 不允许 | ✅ 允许（NULL 不算重复） |
| 一张表数量 | 只能 1 个 | 可以多个 |
| 作用 | 行的唯一标识 | 保证列值不重复 |

| 对比项 | 说明 |
|---|---|
| `not null` vs 空字符串 | 非空约束只是不能存 `null`，可以存空字符串 `''` |
| `default` 触发条件 | 只有插入数据**不给该字段赋值**时才生效；手动填 `null` 不会触发默认值 |
| 物理外键 vs 逻辑外键 | 物理外键在数据库层面强制约束；开发中常用**逻辑外键**（代码层面控制关联），不开启物理外键 |

**建表示例：**
```sql
create table student(
    id int primary key comment '主键，非空且唯一',
    name varchar(20) not null comment '姓名不能为空',
    phone varchar(11) unique comment '手机号不能重复',
    gender char(1) default '男' comment '不填性别默认男'
);
```

---

## 七、MySQL 常用数据类型

### 7.1 数值类型

| 类型 | 字节 | 有符号范围 | 无符号范围 | 典型场景 |
|---|---:|---|---|---|
| `tinyint` | 1 | -128 ~ 127 | 0 ~ 255 | 状态、年龄、性别标记 |
| `smallint` | 2 | -32768 ~ 32767 | 0 ~ 65535 | 小计数 |
| `mediumint` | 3 | -8388608 ~ 8388607 | 0 ~ 16777215 | 中等计数 |
| `int` | 4 | -21亿 ~ 21亿 | 0 ~ 42亿 | 普通 ID、数量 |
| `bigint` | 8 | -2⁶³ ~ 2⁶³-1 | 0 ~ 2⁶⁴-1 | 大表主键、雪花 ID |
| `float` | 4 | 单精度浮点 | — | ⚠️ 有精度丢失，**不要存金额** |
| `double` | 8 | 双精度浮点 | — | ⚠️ 有精度丢失，**不要存金额** |
| `decimal` | 可变 | 由 M、D 决定 | — | ✅ 金额、价格，`decimal(M,D)` |

> `decimal(5,2)`：一共 5 位数字，2 位小数，最大 `999.99`

### 7.2 字符串类型

| 类型 | 大小 | 特点 | 推荐场景 |
|---|---|---|---|
| `char` | 0~255 byte | 定长，不足补空格，查询快 | 手机号、身份证、性别 |
| `varchar` | 0~65535 byte | 变长，按需占用，省空间 | 姓名、地址、标题 |
| `tinytext` | 0~255 byte | 短文本 | 简短备注 |
| `text` | 0~65535 byte | 长文本 | 评论、摘要 |
| `mediumtext` | 0~16MB | 中等文本 | 文章正文 |
| `longtext` | 0~4GB | 超大文本 | 海量日志、大文档 |
| `blob` 系列 | 对应上面大小 | 二进制存储 | ❌ 不建议存文件，存路径即可 |

### 7.3 日期时间类型

| 类型 | 字节 | 格式 | 取值范围 | 用途 |
|---|---:|---|---|---|
| `date` | 3 | `yyyy-MM-dd` | 1000-01-01 ~ 9999-12-31 | 只存日期（生日） |
| `time` | 3 | `HH:mm:ss` | -838:59:59 ~ 838:59:59 | 只存时间、时长 |
| `datetime` | 8 | `yyyy-MM-dd HH:mm:ss` | 1000-01-01 ~ 9999-12-31 | ✅ 业务记录时间，首选 |
| `timestamp` | 4 | `yyyy-MM-dd HH:mm:ss` | 1970-01-01 ~ 2038-01-19 | ⚠️ 2038 年溢出，自动时区转换 |
| `year` | 1 | `yyyy` | 1901 ~ 2155 | 只存年份 |

---

## 八、开发选型速查表

| 数据场景 | 推荐类型 | 理由 |
|---|---|---|
| 状态、年龄、性别标记 | `tinyint` | 字节最小，够用 |
| 普通 ID、数量 | `int` | 4 字节，范围足够 |
| 大表主键、雪花 ID | `bigint` | 避免溢出 |
| 金额、价格 | `decimal(M,D)` | 无精度丢失 |
| 固定长度字符串（手机号、身份证） | `char` | 定长查询快 |
| 不固定长度（姓名、地址） | `varchar` | 按需占用，省空间 |
| 大段文章、正文 | `mediumtext` | 16MB 足够 |
| 业务创建 / 更新时间 | `datetime` | 范围大，无 2038 问题 |
| 文件、图片 | **存路径字符串** | 不存 blob，数据库只管元数据 |

##  九 、DML

###  9.1 insert

| 用法类型 | 语法 |
|---|---|
| 指定字段添加数据 | `insert into 表名 (字段名1, 字段名2) values (值1, 值2);` |
| 全部字段添加数据 | `insert into 表名 values (值1, 值2, ...);` |
| 批量添加数据（指定字段） | `insert into 表名 (字段名1, 字段名2) values (值1, 值2), (值1, 值2);` |
| 批量添加数据（全部字段） | `insert into 表名 values (值1, 值2, ...), (值1, 值2, ...);` |
### 9.2 update
用法 update 表明 set  字段名 = 值1， 字段名 = 值2 [where 条件] 不加where就是全部更新  
### 9.3 delete
delete  from  tb_emp(表明) [where id = 1]

##  十、DQL

### 1. 基础查询

|功能|sql示例|说明|
| ---- | ---- | ---- |
|查询指定字段|`select name,enrtydate from tb_emp;`|逗号分隔多个字段|
|查询全部字段|`select * from tb_emp;`|不推荐，效率低、可读性差|
|字段起别名|`select name 姓名,enrtydate 入职日期 from tb_emp;`|as可以省略，别名含特殊符号用单引号|
|去重查询|`select distinct job from tb_emp;`|去除重复的数据行|

### 2. 条件查询 where
|功能|sql示例|说明|
| ---- | ---- | ---- |
|等值查询|`select * from tb_emp where name = '韩二';`|字符串值加单引号|
|比较运算|`select * from tb_emp where id <=5;`|支持 > < >= <= = != <>|
|判断null|`select * from tb_emp where job is null;`|不能用 = null|
|判断非null|`select * from tb_emp where job is not null;`|查询字段有值的数据|
|区间between and|`select * from tb_emp where id between 5 and 10;`|闭区间，包含两端数值|
|in多选一|`select * from tb_emp where job in (1,3);`|等价于多个or条件|
|模糊查询下划线|`select * from tb_emp where name like '___';`|一个下划线匹配1个任意字符|
|模糊查询百分号|`select * from tb_emp where name like '张%';`|%匹配任意数量任意字符|

> 逻辑运算符：`and`同时满足，`or`满足其一，`not`取反

### 3. 聚合函数（纵向统计）
|函数|作用|sql示例|备注|
| ---- | ---- | ---- | ---- |
|count|统计行数|`select count(*) from tb_emp;`|count(*)推荐，mysql做优化；count(字段)忽略null|
|min|取最小值|`select min(enrtydate) from tb_emp;`|可用于日期、数字|
|max|取最大值|`select max(enrtydate) from tb_emp;`|可用于日期、数字|
|avg|求平均值|`select avg(id) from tb_emp;`|只计算数值类型|
|sum|求和|`select sum(id) from tb_emp;`|只计算数值类型|

### 4. 分组查询 group by
|功能|sql示例|说明|
| ---- | ---- | ---- |
|简单分组统计|`select gender,count(*) from tb_emp group by gender;`|select后面一般只能放分组字段+聚合函数|
|分组后过滤having|`select job,count(*) from tb_emp where enrtydate <= '2022-06-11' group by job having count(*)>=2;`|where：分组**之前**过滤；having：分组**之后**过滤，可以写聚合函数条件|

### 5. 排序 order by
|功能|sql示例|说明|
| ---- | ---- | ---- |
|降序排序|`select * from tb_emp order by enrtydate desc;`|desc降序；asc升序，asc默认可以省略|
|多字段排序|`select * from tb_emp order by enrtydate,update_time desc;`|先按第一个字段，相等再按后面字段排序|

### 6. 分页 limit
|功能|sql示例|公式|
| ---- | ---- | ---- |
|第1页，每页5条|`select * from tb_emp limit 0,5;`|起始索引从0开始，第一页索引0|
|第2页，每页5条|`select * from tb_emp limit 5,5;`|起始索引 = (页数‑1) * 每页条数|

完整语法顺序：
`select ... from 表 where ... group by ... having ... order by ... limit ...`

### 7. 条件函数
|函数|示例|说明|
| ---- | ---- | ---- |
|if三元函数|`select if(gender=1,'男性员工','女性员工'),count(*) from tb_emp group by gender;`|if(条件,true返回值,false返回值)|
|case表达式|```select case job when 1 then '班主任' when 2 then '讲师' else '未分配职位' end as 职位,count(*) as 人数 from tb_emp group by job;```|多分支判断，end不能丢|

## 小笔记

1. 日期、字符串值必须包裹**单引号**
2. 判断空值只能用 `is null` / `is not null`，不要写 `= null`
3. where执行在分组前，不能写聚合函数；having在分组之后，可以写聚合
4. datagrip快捷键 `ctrl+alt+l` 格式化sql

