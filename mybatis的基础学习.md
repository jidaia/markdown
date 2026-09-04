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

