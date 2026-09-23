# MyBatis的学习笔记

## 一、基础概念

| 概念 | 全称 / 说明 |
| --- | --- |
| **MyBatis** | Apache开源的持久层框架，作用于DAO层，简化原始JDBC操作数据库 |
| **JDBC** | Java DataBase Connectivity，Java操作关系型数据库一套规范接口；数据库厂商提供驱动实现 |
| **数据库连接池** | 实现连接复用，避免频繁创建销毁连接；SpringBoot默认Hikari；Druid阿里开源带监控 |
| **Lombok** | Java类库，**编译期自动生成代码**，简化POJO实体类get/set/构造器等代码 |

## 二、MyBatis入门

### 2.1 application.properties数据库配置

```
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.url=jdbc:mysql://127.0.0.1:3306/mybatis?useSSL=false&serverTimezone=Asia/Shanghai&allowPublicKeyRetrieval=true
spring.datasource.username=root
spring.datasource.password=密码
```

### 2.2 Mapper两种注解方式

| 用法 | 说明 |
| --- | --- |
| `@Mapper` | 写在Mapper接口上，运行生成代理实现类，放入IOC容器 |
| `@MapperScan("com.mybatis.mapper")` | 写在启动类，批量扫描mapper包，接口上可以省略`@Mapper` |

>
> IDEA安装MybatisX插件，支持Mapper接口与SQL互相跳转。

### 2.3 JDBC原始五步操作

1. 注册驱动
2. 获取Connection连接对象
3. 获取执行sql语句的Statement对象，执行sql语句，返回结果
4. 封装处理结果数据
5. 释放资源（关闭resultSet、statement、connection）

### Lombok常用注解表格

| 注解 | 作用 |
| --- | --- |
| `@Getter / @Setter` | 给类所有属性自动生成get、set方法 |
| `@ToString` | 自动生成`toString()`，打印类的全部字段 |
| `@EqualsAndHashCode` | 根据非static字段重写`equals()`、`hashCode()` |
| `@Data` | **等价于`@Getter+@Setter+@ToString+@EqualsAndHashCode`；⚠️不生成任何构造器** |
| `@NoArgsConstructor` | 生成**无参构造方法**，MyBatis反射实例化实体，**必须要有无参构造** |
| `@AllArgsConstructor` | 生成**全参构造方法**（static字段除外） |

Lombok maven依赖

```
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <optional>true</optional>
</dependency>
```

## 三、MyBatis基础使用

### 3.1 注解SQL

| 注解 | 功能 |
| --- | --- |
| `@Select` | 查询语句 |
| `@Insert` | 新增语句 |
| `@Update` | 更新语句 |
| `@Delete` | 删除语句 |

### 3.2 #{} 和 ${}对比

| 符号 | 特性 | 风险 | 适用场景 |
| --- | --- | --- | --- |
| `#{}` | 预编译占位符，参数作为值传入 | 无SQL注入风险 | 绝大多数传参场景 |
| `${}` | 直接字符串拼接替换 | 存在SQL注入风险 | 动态表名、动态排序字段 |

>
> 开启控制台打印完整SQL日志配置

```
mybatis.configuration.log-impl=org.apache.ibatis.logging.stdout.StdOutImpl
```

### 3.3 字段与实体属性名不一致三种解决方案

1. SQL查询字段起别名，别名与实体类属性一致
2. `@Results + @Result`手动映射字段‑属性
3. 开启驼峰命名自动映射

```
mybatis.configuration.map-underscore-to-camel-case=true
```

### 3.4 XML映射文件方式

| 要点 | 说明 |
| --- | --- |
| 文件名 | XML映射文件名要与Mapper接口名保持一致 |
| namespace | 写Mapper接口**全限定类名** |
| id | 标签id与Mapper接口抽象方法名一致 |
| resultType | 返回实体类全类名，自动封装查询结果 |

>
> SpringBoot读取resources外的xml，需要pom配置资源拷贝，否则打包xml丢失。

### 3.5 XML动态SQL标签

| 标签 | 用途 | 说明 |
| --- | --- | --- |
| `<where> <if>` | 多条件组合查询 | 自动去掉多余and/or |
| `<set> <if>` | 动态更新字段 | 自动去掉末尾多余逗号 |
| `<foreach>` | 遍历集合 | 用于in批量查询、批量插入 |
| `<sql> <include>` | SQL片段抽取 | 复用重复SQL代码 |

### 补充考点

1. `useGeneratedKeys="true" keyProperty="id"`：插入数据后，数据库自增主键回填POJO对象id属性。
2. POJO实体**必须有无参构造函数**，MyBatis依靠反射创建对象；`@Data`不会生成无参构造，需要额外加`@NoArgsConstructor`。
3. Mapper只是接口，**没有手写实现类**，运行期JDK动态代理生成实现对象交给IOC容器。
4. 单元测试插入：表存在唯一索引，重复执行报`DuplicateKeyException`；测试用例尽量可重复运行。

## 四、开发高频避坑汇总

1. 优先使用`#{}`，避免`${}`带来SQL注入风险。
2. XML文件namespace、id、resultType必须配置正确。
3. 实体类缺少无参构造会导致MyBatis反射实例化失败。
4. 打包后XML丢失，检查maven资源拷贝配置。

---
# MyBatis Plus 学习笔记

> 项目环境：Spring Boot 4.0.8 · JDK 21 · MyBatis Plus 3.5.17 · MySQL
> 笔记基于黑马课程 + 项目实战踩坑整理，补充内容标注【补充】

---

## 1. MP 是什么

- **对 MyBatis 的增强，不是代替**（plus 蓝色 = 增强，MyBatis 红色 = 基础）
- 对 MyBatis **无侵入**
- 单表的增删改查都可以直接调方法，不用写 SQL

【补充】本项目同时移除了 `mybatis-spring-boot-starter`（MP 已内置 MyBatis），只保留 MP 的 starter，避免冲突。

---

## 2. 快速开始

### 2.1 依赖

```xml
<!-- Spring Boot 2.x 用 mybatis-plus-boot-starter -->
<!-- Spring Boot 3.x / 4.x 用 mybatis-plus-spring-boot3/4-starter -->
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-spring-boot4-starter</artifactId>
    <version>3.5.17</version>
</dependency>

<!-- 【补充】分页插件 3.5.9+ 已拆到独立模块，必须额外引入 -->
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-jsqlparser</artifactId>
    <version>3.5.17</version>
</dependency>
```

【补充】`mybatis-plus-boot-starter:3.5.3.1` 是 Boot2 专用，Boot4 项目引它会直接起不来。

### 2.2 Mapper 接口

```java
// 继承 BaseMapper，泛型写实体类，即可快速实现 CRUD
public interface UserMapper extends BaseMapper<User> {
}
```

### 2.3 启动类扫描

```java
@MapperScan("com.yangli.mp.mapper")
@SpringBootApplication
public class MpDemoApplication { }
```

---

## 3. 反射映射规则（MP 的核心机制）

MP 通过**扫描实体类、基于反射**获取实体类信息，当作数据库表的信息。

| 规则 | 说明 |
|---|---|
| 类名驼峰转下划线 | `UserInfo` → 表 `user_info` |
| 名为 `id` 的属性 | 作为主键 |
| 变量名驼峰转下划线 | `createTime` → 字段 `create_time` |

### 3.1 不符合规则时用注解指定

| 注解 | 作用 |
|---|---|
| `@TableName` | 指定表名 |
| `@TableId` | 指定主键信息 |
| `@TableField` | 指定普通字段 |

### 3.2 细节

- **布尔字段以 is 开头**（如 `isMarried`）：驼峰转下划线会变成 `is_married`，`is` 会被去掉，需加转义 `` `isMarried` ``
- **`@TableId` 的 type**：
  - `AUTO`：数据库自增（推荐）
  - `INPUT`：程序自己输入
  - `ASSIGN_ID`：由 MP 生成
- **id 默认用雪花算法生成**（Long 类型），一般要指定成 `AUTO`

```java
@TableName(value = "user", autoResultMap = true)  // autoResultMap：支持 JSON 字段映射
public class User {
    @TableId(type = IdType.AUTO)
    private Long id;

    @TableField(typeHandler = Jackson3TypeHandler.class)  // 【补充】JSON 字符串 ↔ 对象
    private UserInfo info;
}
```

【补充】`Jackson3TypeHandler`：数据库存 JSON 字符串，Java 里是对象（`UserInfo`）。配合 `@TableName(autoResultMap = true)` 使用，自动互转，无需手写 SQL。

---

## 4. 常见配置（application.yml）

```yaml
mybatis-plus:
  mapper-locations: classpath*:mapper/*.xml   # 自定义 SQL 位置
  type-enums-package: com.yangli.mp.enums      # 枚举扫描包
  configuration:
    default-enum-type-handler: com.baomidou.mybatisplus.core.handlers.MybatisEnumTypeHandler
  global-config:
    db-config:
      id-type: auto                            # 主键自增
      logic-delete-field: deleted              # 逻辑删除字段
      logic-delete-value: 1                    # 删除值
      logic-not-delete-value: 0                # 未删除值
```

数据源补充：批量插入性能优化必须开启 JDBC 参数 `rewriteBatchedStatements=true`。

---

## 5. 条件构造器（Wrapper）

| 类 | 使用建议 |
|---|---|
| `QueryWrapper` / `UpdateWrapper` | **少用**（字符串硬编码列名，重构易出错） |
| `LambdaQueryWrapper` | **推荐**，避免硬编码，常用来构建 select / delete / update 的 where 部分 |
| `LambdaUpdateWrapper` | 有特殊 set 语句时才使用 |

### 5.1 比较类方法（最常用）

| 方法 | 全称 | 作用 | 生成的 SQL |
|---|---|---|---|
| `eq` | **e**qual**s** | 等于 | `username = 'Lucy'` |
| `ne` | **n**ot **e**qual | 不等于 | `username != 'Lucy'` |
| `gt` | **g**reater **t**han | 大于 | `balance > 1000` |
| `ge` | **g**reater than or **e**qual | 大于等于 | `balance >= 1000` |
| `lt` | **l**ess **t**han | 小于 | `balance < 1000` |
| `le` | **l**ess than or **e**qual | 小于等于 | `balance <= 1000` |

### 5.2 其他常用方法

| 方法 | 作用 |
|---|---|
| `like` / `notLike` | 模糊查询 `%o%` |
| `in` / `notIn` | 范围 |
| `between` / `notBetween` | 区间 |
| `isNull` / `isNotNull` | 空判断 |
| `orderByAsc` / `orderByDesc` | 排序 |
| `select` | 指定查询列 |
| `eq(条件, 列, 值)` | 条件为 true 才拼接（动态 SQL 核心） |

### 5.3 Lambda 写法示例

```java
LambdaQueryWrapper<User> wrapper = new LambdaQueryWrapper<User>()
        .select(User::getId, User::getUsername, User::getBalance)
        .like(User::getUsername, "o")
        .ge(User::getBalance, 1000)
        .orderByDesc(User::getBalance);
List<User> users = userMapper.selectList(wrapper);
```

【补充】**泛型坑**：`new QueryWrapper<>()` 链式调用会推断为 `QueryWrapper<Object>`，导致类型不匹配编译报错。必须显式写泛型：`new QueryWrapper<User>()`；Lambda 写法没有这个问题，这也是推荐它的原因之一。

---

## 6. 自定义 SQL

- **MP 主要用于 where 条件的构建**
- 自定义 SQL 中，where 之前的部分自己写，条件用条件构造器
- 用 `@Param("ew")` 起别名 `ew`，再通过 `${ew.customSqlSegment}` 拼接条件

```java
// Mapper 接口
@Update("UPDATE user SET balance = balance - #{amount} ${ew.customSqlSegment}")
int updateBalanceByIds(@Param("ew") LambdaQueryWrapper<User> wrapper,
                       @Param("amount") int amount);
```

【补充】**自定义 SQL 不会自动加逻辑删除条件**（`AND deleted = 0`）！MP 只对它自己生成的方法生效，手写 SQL 里需要自己补。

---

## 7. Service 接口

### 7.1 结构

1. 自定义接口继承 `IService<实体>`（注意是 `com.baomidou.mybatisplus.spring.service.IService`）
2. 实现类继承 `ServiceImpl<实体Mapper, 实体>`，实现自定义接口

```java
public interface IUserService extends IService<User> {
    void deductBalance(long id, Integer money);
}

@Service
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements IUserService {
    // 业务方法里直接用 this.save() / lambdaQuery() / lambdaUpdate() 等
}
```

### 7.2 批量插入性能优化（实测数据）

| 方案 | 耗时（10 万条） | 瓶颈 |
|---|---|---|
| 逐条 `save()` | ~127 秒 | 10 万次应用层往返 |
| `saveBatch()`（每批 1000） | ~16 秒 | JDBC 层仍逐条发送 |
| `saveBatch()` + `rewriteBatchedStatements=true` | **~4.6 秒** | 一条 SQL 多组 VALUES |

要点：数据量大时**不要一条一条插**，攒批后用 `saveBatch`，并在 JDBC URL 加 `rewriteBatchedStatements=true`。

【补充】`saveBatch` 的常见 bug：循环里写成了 `userService.save(user)` 而不是 `users.add(user)`，列表永远是空的——攒批要把对象加进 List，再批量调 `saveBatch(users)`。

---

## 8. 分层设计：DTO / PO / VO

```
前端提交表单 → DTO（收数据）→ PO（存数据库）→ VO（返回给前端）
                UserFormDTO        User          UserVO
```

| 对象 | 职责 |
|---|---|
| `DTO`（Data Transfer Object） | 接收前端传来的数据，如 `UserFormDTO` |
| `PO`（Persistent Object） | 对应数据库表，如 `User` |
| `VO`（View Object） | 返回给前端的数据，如 `UserVO`（去掉 password 等敏感字段） |

【补充】企业里这个分层**依然流行**（尤其大项目）。简单项目可能 DTO 直接用，但 PO/VO 分离基本是标配。

### BeanUtils 使用注意

```java
// ① 返回 void，不能 return，目标必须是实例（不是 Class）
User user = new User();
BeanUtils.copyProperties(userFormDTO, user);

// ② 批量拷贝用 Hutool（项目已引入 hutool-all）
List<UserVO> vos = BeanUtil.copyToList(users, UserVO.class);

// ③ 源和目标属性类型不同会拷贝失败（如 Integer ↔ 枚举），要保证类型一致
```

---

## 9. 扩展功能

### 9.1 Db 静态工具（【补充】课程有、企业不常用）

- 不需要注入 Service / Mapper，直接 `Db.方法()`
- **注意：带 id / wrapper 的方法必须显式传实体 Class**

```java
Db.getById(1L, User.class);          // 查询
Db.save(user);                       // 新增（泛型可推断，不用传 Class）
Db.lambdaQuery(User.class).like(...).list();
```

适用：非 Spring 管理的工具类、快速验证；业务代码主流还是注入 Service（可测试、可事务）。

### 9.2 逻辑删除

| 改动 | 内容 |
|---|---|
| 表结构 | `ALTER TABLE user ADD deleted TINYINT NOT NULL DEFAULT 0` |
| 实体 | `@TableLogic private Integer deleted;` |
| 配置 | `logic-delete-field/value/not-delete-value` |

```java
@TableLogic
private Integer deleted;
```

**效果**：
- `removeById(5L)` → 实际执行 `UPDATE user SET deleted=1 WHERE id=5 AND deleted=0`
- 所有查询自动加 `AND deleted=0`，删除的数据自动"隐身"

**恢复**：
```sql
UPDATE user SET deleted = 0 WHERE id = 4;
```

**经验总结**：
- 重要数据逻辑删、量大定期做归档、纯垃圾直接物理删
- ⚠️ 加字段后**已有数据的 deleted 是 NULL**，必须执行 `UPDATE user SET deleted=0 WHERE deleted IS NULL`，否则旧数据全部查不出来
- ⚠️ 唯一索引冲突：逻辑删除的 username 还占着索引，再插同名会报 Duplicate，可用 `username + deleted` 组合唯一索引
- ⚠️ 自定义 SQL 不会自动加逻辑删除条件

### 9.3 枚举处理器

把状态字段从 Integer 换成枚举，数据库仍是 INT，MP 自动互转：

```java
@Getter
@AllArgsConstructor
public enum UserStatus {
    NORMAL(1, "正常"),
    FROZEN(2, "冻结");

    @EnumValue                       // MP：数据库存这个值
    private final int value;

    private final String desc;

    @JsonValue                       // Jackson：JSON 输出 1/2（不是 "NORMAL"）
    public int getValue() { return value; }

    @JsonCreator                     // Jackson：JSON 输入 1 → NORMAL
    public static UserStatus of(int value) { ... }
}
```

**要点**：
- MP 管数据库存取（`@EnumValue`），Jackson 管 JSON 序列化（`@JsonValue`/`@JsonCreator`），**两套都要配**
- 实体 `User.status` 改为 `UserStatus` 后，`UserVO` 也要同步改类型（否则 `BeanUtils` 拷不过去）
- 查询入口参数（如 `UserQuery.status`）**保持 Integer**，GET 参数绑定枚举会解析失败
- 业务判断用 `user.getStatus() == UserStatus.FROZEN`，不再写魔法数字 2

### 9.4 分页查询

#### 配置（必须，否则分页静默失效）

```java
@Configuration
public class PageConfig {
    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();
        interceptor.addInnerInterceptor(new PaginationInnerInterceptor(DbType.MYSQL));
        return interceptor;
    }
}
```

【补充】⚠️ **MP 3.5.9+ 分页插件被拆到 `mybatis-plus-jsqlparser` 模块**（依赖 JSqlParser 解析 SQL），只引 starter 找不到 `PaginationInnerInterceptor`，必须额外加依赖（见 2.1）。

#### 用法

```java
// Mapper 层
Page<User> page = new Page<>(1, 2);
Page<User> result = userMapper.selectPage(page, wrapper);

// Service 层（更推荐）
Page<User> result = lambdaQuery()
        .like(name != null, User::getUsername, name)
        .page(new Page<>(pageNo, pageSize));
```

#### 工作流程（一次 selectPage 调用）

1. 调用 `selectPage(page, wrapper)`
2. `MybatisPlusInterceptor` 拦截 SQL 执行
3. 发现参数里有 `Page` 对象 → 进入分页逻辑
4. 先执行 `SELECT COUNT(*)` → 得 total
5. 计算 `offset = (页码-1) × 每页条数`，SQL 拼 `LIMIT offset, size`
6. 再执行分页查询 → 得当前页 records
7. 把 total / records 回填 Page 返回

日志里会看到**两条 SQL**（先 COUNT 后 SELECT LIMIT）——这是拦截器在干活。

#### 排序

```java
// 方式 A：Page 上加（必须在 selectPage 之前！之后调用不生效）
page.addOrder(OrderItem.desc("balance"), OrderItem.desc("id"));

// 方式 B：Wrapper 里（推荐，排序常和条件一起）
wrapper.orderByDesc(User::getBalance);
```

⚠️ 注意：
- `OrderItem` 的列名是**数据库列名**（`update_time` 不是 `updateTime`），写错报 `Unknown column`
- **排序字段要加白名单校验**，防止用户传任意字符串拼进 ORDER BY（SQL 注入）
- 多字段排序按顺序：先按第一个，相同再按第二个

#### 分页参数设计（企业标准）

```java
// 分页参数基类
@Data
public class PageQuery {
    private Integer pageNo;
    private Integer pageSize;
    private String sortBy;
    private Boolean istAsc;
}

// 查询条件继承分页参数
@Data
public class UserQuery extends PageQuery {
    private String name;
    private Integer status;
    private Integer minBalance;
    private Integer maxBalance;
}

// 统一分页返回
@Data
public class PageDto<T> {
    private Long total;
    private Long pages;
    private List<T> result;
}
```

---

## 10. 常见坑速查（对话实战踩坑汇总）

| 坑 | 原因 | 解决 |
|---|---|---|
| `QueryWrapper<Object>` 编译报错 | 菱形泛型推断失败 | 显式 `new QueryWrapper<User>()`，或用 Lambda 版 |
| 分页 total=0 / 返回全量 | 没配 `PaginationInnerInterceptor` | 配置拦截器（3.5.9+ 还要加 jsqlparser 依赖） |
| 找不到 `PaginationInnerInterceptor` | 3.5.9+ 拆到独立模块 | 加 `mybatis-plus-jsqlparser` 依赖 |
| `ORDER BY updateTime` 报错 | OrderItem 要数据库列名 | 写 `update_time` |
| `page.addOrder` 不生效 | 放在 selectPage 之后 | 必须在调用前设置 |
| 逻辑删除后旧数据全查不到 | 已有数据 deleted 是 NULL | `UPDATE ... SET deleted=0 WHERE deleted IS NULL` |
| 插入报 `Field 'info' doesn't have a default value` | info 非空无默认值，MP 跳过 null 字段 | 插入时给 info 赋值 |
| 批量插入慢（127s） | 逐条 save | saveBatch + `rewriteBatchedStatements=true` |
| `BeanUtils.copyProperties` 报错 | 返回 void 不能 return / 不能传 Class | new 目标实例再拷；批量用 `BeanUtil.copyToList` |
| 扣余额判断错误 | 用 status 判断余额 | 用 `getBalance()` |
| 8080 端口被占 | nginx 等进程占用 | `taskkill /IM nginx.exe /F` 或换端口 |

---

## 11. 学习路线总结

```
环境搭建（Boot4 + JDK21 + MP3.5.17）
  → 单表 CRUD（BaseMapper）
  → 条件构造器（LambdaQueryWrapper）
  → 自定义 SQL（${ew.customSqlSegment}）
  → Service 层（IService/ServiceImpl）
  → 批量插入优化（saveBatch）
  → DTO/PO/VO 分层
  → 逻辑删除 / 枚举处理器 / JSON 字段
  → 分页查询（拦截器 + Page）
  → 进阶：乐观锁、多表、代码生成器...
```

