# SpringBoot原理简单理解

## 一、配置的优先级（高频考点）

1\. 配置文件优先级：**properties \> yml \> yaml**，日常开发中 **yml 为主流配置格式**

2\. Java系统属性：通过 `-Dserver.port=9000` 设置，对应 IDEA 中 **Add VM options（虚拟机选项）**

3\. 命令行参数：通过`--server.port=9000` 设置，对应 IDEA 程序实参，启动程序时生效

4\. 全局优先级（从高到低）：**命令行参数 \> VM虚拟机选项 \> 配置文件**

5\. 打包重要注意：**命令行参数、Java系统属性不会打入Jar包**，项目部署运行时需要手动传入配置

## 二、Bean的管理核心

### 1\. Bean的获取方式

Spring IOC容器中获取Bean的三种方式：

- 根据 Bean 名称获取

- 根据 Bean 类型获取（常用，解耦性更强）

- 名称 \+ 类型 联合获取（精准匹配，避免同类型多Bean冲突）

### 2\. Bean的作用域

- **singleton（单例）**：SpringBoot默认作用域，整个IOC容器中，同一个名称的Bean仅存在**一个全局实例**，容器启动时初始化

- **prototype（多例）**：每次从容器中获取、使用该Bean时，都会**创建一个全新的实例**，随用随创，容器不统一管理

### 3\. 第三方Bean注入

项目中自定义的类可通过 `@Component` 系列注解注入容器，**第三方非自己编写的类**，必须使用 **@Bean 注解** 实现注入。

## 三、SpringBoot核心特性

SpringBoot 基于 Spring Framework 封装，极大简化Spring开发，核心两大特性：**起步依赖、自动配置**。

### 1\. 起步依赖

底层基于 **Maven依赖传递机制**，无需开发者手动管理繁杂依赖及版本冲突，SpringBoot通过父工程统一管控所有依赖版本，开箱即用。

### 2\. 自动配置原理（核心重点）

#### （1）核心注解：@Import

作用：手动将第三方类、配置类、Bean组件导入IOC容器。

所有 `@EnableXXX` 启动注解（如@EnableWebMvc），本质都是**封装了@Import**，实现批量导入自动配置类。

#### （2）核心自动配置包

`spring‑boot‑autoconfigure‑xxx.jar`

该包中存放SpringBoot所有内置自动配置类，项目启动时，SpringBoot会扫描所有自动配置类，**满足条件注解规则**后，执行类中@Bean方法，创建Bean并注入IOC容器。

## 四、条件装配（Conditional注解体系）

核心作用：**满足指定条件，才创建Bean并注入IOC容器**，实现按需装配、自定义Bean覆盖默认Bean。

### 1\. 常用核心条件注解

- **@ConditionalOnClass**：参数填写**类全限定名**，仅当项目依赖中存在该类时，当前配置类/Bean才会生效

- **@ConditionalOnMissingBean**：仅当IOC容器中**不存在对应Bean**时，才创建当前Bean；**开发者自定义Bean优先，覆盖框架默认自动配置Bean**（核心特性）

- 拓展：@ConditionalOnProperty（配置文件存在指定配置才生效）、@ConditionalOnWebApplication（Web环境才生效）

## 五、ImportSelector 机制（自动配置底层核心）

### 1\. 核心作用

是Spring提供的**批量导入配置类接口**，用于替代手动写多个@Import，实现**动态、批量导入自动配置类**，SpringBoot自动配置底层大量使用该机制。

### 2\. 工作原理

自定义类实现 `ImportSelector` 接口，重写 `selectImports()` 方法，**返回需要导入的配置类全类名字符串数组**，Spring会自动将这些类加载并注入容器。

### 3\. 核心价值

实现**解耦与自动化装配**，SpringBoot的@Enable自动配置注解，底层几乎都是通过ImportSelector批量加载自动配置类。

## 六、自定义 Starter 完整原理

自定义Starter用于封装通用功能，实现项目开箱即用、复用组件，分为**两个核心模块**，职责完全分离。

### 1\. autoconfiguration 自动配置模块

核心功能模块：存放所有**自动配置类、条件注解、Bean创建逻辑、属性绑定配置**，是starter的核心实现，所有装配逻辑都写在此模块。

### 2\. starter 依赖启动模块

极简空模块，**仅负责引入autoconfiguration模块的Maven坐标**，无任何业务代码。开发者使用时只需引入starter依赖，即可间接引入自动配置模块，实现自动装配。

### 3\. 自定义Starter启动流程

引入starter依赖 → 传递引入autoconfiguration模块 → 项目启动扫描自动配置类 → 条件注解校验通过 → 自动创建Bean注入容器。

## 七、终极考点总结（背诵版）

1. 配置优先级：**命令行参数 \> VM虚拟机参数 \> 配置文件（pro\>yml\>yaml）**

2. Bean作用域：singleton默认单例、prototype多例

3. 条件装配核心：**@ConditionalOnMissingBean实现自定义Bean覆盖默认配置**

4. 自动配置底层：@Import \+ ImportSelector批量导入配置类，autoconfiguration包存放所有自动配置逻辑

5. 自定义starter分工：starter负责引依赖，autoconfiguration负责实现自动装配逻辑

6. 打包特性：运行时参数（命令行、VM参数）不会打入Jar包

> 
