# MyBatis的学习

## 1、概念和用途

1. MyBatis 用于dao层，用来操作数据库，简化原始JDBC，是Apache开源的持久层框架。

## 2、MyBatis的入门

1. 在SpringBoot项目中，在`resources`下的`application.properties`配置数据库连接四要素

```
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.url=jdbc:mysql://127.0.0.1:3306/mybatis?useSSL=false&serverTimezone=Asia/Shanghai&allowPublicKeyRetrieval=true
spring.datasource.username=root
spring.datasource.password=密码
```

2. 数据库表字段和POJO实体类属性尽量一一对应，方便MyBatis自动结果封装。
3. 创建Mapper接口，加上`@Mapper`注解，运行时MyBatis生成代理实现类，自动加入IOC容器；测试类使用`@Autowired`完成依赖注入，调用接口方法执行SQL。
> 替代方案：启动类添加`@MapperScan("com.mybatis.mapper")`批量扫描mapper包，接口上可以省略`@Mapper`。
4. `@Select`注解写SQL，IDEA安装MybatisX插件，右键选择显示上下文操作，开启SQL语言注入提示。
5. JDBC 全称 `Java DataBase Connectivity`，Java操作关系型数据库的一套规范接口；MySQL、Oracle、SQLServer各自提供对应实现，叫做数据库驱动。
6. JDBC原始五步操作
   - 注册驱动
   - 获取Connection连接对象
   - 获取执行sql语句的Statement对象，执行sql语句，返回结果
   - 封装处理结果数据
   - 释放资源（关闭resultSet、statement、connection）
7. 数据库连接池
   - 核心：连接资源复用，不用频繁创建、销毁数据库连接
   - 优势：提升系统响应速度，避免数据库连接遗漏耗尽
   - SpringBoot默认连接池：Hikari，实现`DataSource`接口
   - Druid：阿里巴巴开源连接池，pom引入druid依赖即可使用，提供监控功能
8. lombok工具>
> Lombok：Java类库，**编译期自动生成代码**，省去手写get、set、构造器、toString，简化POJO实体类开发。

### 常用注解表格

| 注解 | 作用 |
| --- | --- |
| `@Getter / @Setter` | 给类所有属性自动生成get、set方法 |
| `@ToString` | 自动生成`toString()`，打印类的全部字段 |
| `@EqualsAndHashCode` | 根据非static字段重写`equals()`、`hashCode()` |
| `@Data` | **等价于上面三个注解合体**：`@Getter+@Setter+@ToString+@EqualsAndHashCode`；⚠️**不生成任何构造器** |
| `@NoArgsConstructor` | 生成**无参构造方法**，MyBatis反射实例化实体，**必须要有无参构造** |
| `@AllArgsConstructor` | 生成**全参构造方法**（static字段除外） |

### Maven依赖（复制到pom.xml）

```
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <optional>true</optional>
</dependency>
```

## 3、MyBatis的基础

1. `@Delete`注解编写删除语句；`#{}`为参数占位符，底层生成预编译SQL，防止SQL注入。
2. 配置mybatis日志，打印完整SQL输出到控制台

```
mybatis.configuration.log-impl=org.apache.ibatis.logging.stdout.StdOutImpl
```

3. `${}`：直接字符串拼接，存在SQL注入风险；`#{}`预编译占位符，开发优先使用`#{}`。
4. 添加数据：`@Insert`，参数较多直接传入POJO实体类，`#{属性名}`取值。
5. 更新数据：`@Update`注解编写更新SQL。
6. 查询数据：`@Select`；**数据库字段名和实体类属性名一致，MyBatis自动封装结果**；
   字段与属性名不一致的三种解决方式：
   - SQL中给查询字段起别名，别名和实体属性名相同
   - 使用`@Results + @Result`手动做字段‑属性映射
   - 开启MyBatis驼峰命名自动映射（下划线转驼峰）

```
mybatis.configuration.map-underscore-to-camel-case=true
```

7. XML映射文件方式写SQL
   - XML映射文件名要与Mapper接口名保持一致，推荐和Mapper接口同包存放
   - XML文件的`namespace`属性写Mapper接口**全限定类名**
   - XML内部标签的`id`值，和Mapper接口抽象方法名保持一致
   - `resultType`指定返回结果实体类全类名，用于自动封装查询结果>
   > 注意：SpringBoot读取resources外的xml，需要在pom配置资源拷贝，否则打包后xml丢失。
8. MybatisX IDEA插件：快速跳转，Mapper接口与XML/SQL之间互相定位。
9. 动态SQL（写在XML映射文件中）
   - `<where> <if>`：拼接查询条件，自动去掉多余`and/or`，多条件组合查询
   - `<set> <if>`：用于更新操作，动态拼接要修改的字段，自动去掉末尾多余逗号
   - `<foreach>`：遍历集合，常用于in批量查询、批量插入
   - `<sql> <include>`：抽取重复SQL片段，复用SQL，减少重复代码

### 补充考点

1. `useGeneratedKeys="true" keyProperty="id"`：插入数据后，把数据库自增主键回填到POJO实体对象的id属性。
2. #{} 和 ${}对比

- `#{}`：预编译，参数当作值，防止sql注入，支持简单属性、POJO对象
- `${}`：直接字符串替换拼接，不能防注入；一般用于动态表名、动态排序字段。

3. 实体POJO要求：**必须有无参构造函数**，MyBatis通过反射创建对象；Lombok的`@Data`不会生成无参构造，需要手动加上`@NoArgsConstructor`。
4. Mapper是接口，**没有手写实现类**，运行期MyBatis通过JDK动态代理生成实现对象交给IOC容器。
5. 单元测试插入数据注意：如果表存在唯一索引，重复执行会报`DuplicateKeyException`；测试用例最好做到可重复运行，测试前后清理测试数据。