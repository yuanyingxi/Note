# 1. Maven 是什么？

Maven 是 Apache 提供的 Java 项目管理和自动化构建工具，主要解决三个问题：

| 核心功能                        | 作用           | 实际开发场景                          |
| --------------------------- | ------------ | ------------------------------- |
| 项目构建（Build）                 | 自动编译、测试、打包项目 | 将 Java 源代码编译成 JAR 包             |
| 依赖管理（Dependency Management） | 自动下载和管理第三方依赖 | 引入 Spring Boot、MyBatis、MySQL 驱动 |
| 项目管理（Project Management）    | 统一项目结构和构建规范  | 多人协作时统一目录和构建方式                  |

## 1.1 为什么需要 Maven？

不使用 Maven 时，需要手动下载 JAR、配置 ClassPath，并处理依赖版本冲突。使用 Maven，只需在 `pom.xml` 中声明依赖：

``` xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
        <version>3.2.5</version>
    </dependency>
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <version>8.3.0</version>
    </dependency>
</dependencies>
```

Maven 会根据依赖坐标解析、下载并管理对应构件。**Maven 不只是下载 JAR 包的工具，还负责项目的整个构建过程。**

## 1.2 POM 与 pom.xml

POM 是 Project Object Model，即项目对象模型。Maven 项目通常通过 `pom.xml` 描述项目的构建信息。

| 配置 | 作用 |
|---|---|
| `groupId` | 项目所属组织 |
| `artifactId` | 项目或构件名称 |
| `version` | 项目版本 |
| `packaging` | 打包类型 |
| `dependencies` | 声明实际依赖 |
| `dependencyManagement` | 管理依赖版本和配置 |
| `build` | 配置构建过程 |
| `plugins` | 配置构建插件 |
| `modules` | 声明聚合子模块 |
| `properties` | 定义公共属性 |

``` xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>demo</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>
</project>
```

注意：`modelVersion` 表示 POM 模型版本，不是 Maven 软件本身的版本。

# 2. Maven 坐标（Coordinates）

Maven 坐标用于标识一个构件（Artifact），可以理解为构件的"身份证"。常见坐标由五部分组成：

| 坐标                   | 含义               | 是否必须 |
| -------------------- | ---------------- | ---- |
| `groupId`            | 组织或项目所属组织        | 是    |
| `artifactId`         | 构件名称             | 是    |
| `version`            | 构件版本             | 是    |
| `packaging` / `type` | 构件类型，通常默认为 `jar` | 有默认值 |
| `classifier`         | 区分同一构件的不同变体      | 否    |

例如：

``` xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <version>3.2.5</version>
</dependency>
```

-   `groupId`：组织标识，常采用反向域名，如 `com.alibaba`、`org.springframework`。
-   `artifactId`：具体构件名称，如 `minichat-user`。
-   `version`：构件版本。`1.0.0-SNAPSHOT` 通常表示开发中的快照版本。
-   `packaging`：常见为 `jar`、`war`、`pom`。父工程通常使用 `pom`。
-   `classifier`：区分同一构件的不同变体，例如 `sources`、`javadoc`。

# 3. Maven 依赖管理
## 3.1 dependencies 与 dependencyManagement

这是 Maven 中非常重要的区别：

-   `dependencies`：声明当前项目实际需要使用的依赖。
-   `dependencyManagement`：统一管理依赖的版本和相关配置，本身不会自动引入依赖。

父工程：

``` xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <version>8.3.0</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

子工程：

``` xml
<dependencies>
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
    </dependency>
</dependencies>
```

子工程不需要重复写版本号，因为父工程已经管理了版本。但如果子工程没有在自己的 `dependencies` 中声明这个依赖，即使父工程在 `dependencyManagement` 中声明了它，子工程也不会自动获得该依赖。

``` text
dependencies         = 引入依赖
dependencyManagement = 管理依赖版本和配置
```

# 4. Maven 依赖范围（Scope）
## 4.1 依赖范围的作用

Maven 使用 `scope` 控制依赖在哪些阶段有效。

| Scope      | 主代码编译 | 测试编译和运行 | 应用运行时 | 典型场景           |
| ---------- | ----- | ------- | ----- | -------------- |
| `compile`  | 是     | 是       | 是     | Spring、MyBatis |
| `test`     | 否     | 是       | 否     | JUnit、Mockito  |
| `provided` | 是     | 是       | 否     | Servlet API    |
| `runtime`  | 否     | 是       | 是     | JDBC 驱动        |
| `system`   | 是     | 是       | 否     | 本地指定的 JAR      |
| `import`   | 特殊用途  | 特殊用途    | 特殊用途  | BOM 版本管理       |

注意：`import` 不是普通依赖范围，只用于 `dependencyManagement` 中导入  `pom` 类型的 BOM。

## 4.2 compile

默认依赖范围。不写 `scope` 时默认就是 `compile`，主代码编译、测试代码编译和运行时均有效。

## 4.3 test

只在测试阶段有效，例如 JUnit：

``` xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.10.2</version>
    <scope>test</scope>
</dependency>
```

## 4.4 provided

表示依赖在编译和测试阶段需要，但运行环境会提供。例如传统 WAR 项目部署到外部 Tomcat 时，Servlet API 通常由容器提供。注意 Spring Boot 内嵌 Tomcat 与传统外部 Tomcat 部署场景不同，不要看到 Servlet 相关依赖就一律设置为 `provided`。

## 4.5 runtime

表示编译主代码时不需要，但运行和测试时需要。经典例子是 JDBC 驱动：

``` xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <version>8.3.0</version>
    <scope>runtime</scope>
</dependency>
```

## 4.6 system

通过本地指定路径引用 JAR：

``` xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>custom-sdk</artifactId>
    <version>1.0.0</version>
    <scope>system</scope>
    <systemPath>${project.basedir}/lib/custom-sdk.jar</systemPath>
</dependency>
```

它依赖本地路径，不利于团队协作和 CI/CD。现代项目通常更推荐将内部 JAR 发布到 Maven 私服，或将其作为正式模块管理。

# 5. 依赖传递与依赖冲突
## 5.1 依赖传递（Transitive Dependencies）

如果 A 依赖 B，B 又依赖 C，那么 A 通常也会自动引入 C：

``` text
项目 A
  |
  +-- B
       |
       +-- C
            |
            +-- D
```

A 只需声明直接依赖 B，Maven 通常会自动解析 B 的传递依赖。优点是减少手动声明；缺点是可能引入不需要的组件，也可能产生版本冲突。

## 5.2 依赖冲突（Dependency Conflict）

例如：

``` text
项目 A
  |
  +-- B
  |    |
  |    +-- X 1.0
  |
  +-- C
       |
       +-- X 2.0
```

项目间接引入了同一构件的不同版本。Maven 的依赖解析通常会为同一坐标选择一个版本进入最终依赖图。

## 5.3 Maven 的依赖调解原则

**原则一：路径最短优先（Nearest Definition）**。距离当前项目路径更短的版本优先。例如 `A -> B -> C -> X 1.0` 长度为 3，而 `A -> D -> X 2.0` 长度为 2，因此选择 `X 2.0`。

**原则二：路径相同时，先声明者优先（First Declaration Wins）**。如果两个版本到当前项目的路径长度相同，则依赖树中先出现的版本优先。不是简单地认为同一个 POM 中后声明的一定生效。

## 5.4 依赖冲突可能导致的问题

| 异常                     | 含义                   |
| ---------------------- | -------------------- |
| `NoClassDefFoundError` | JVM 运行时需要某个类，但找不到类定义 |
| `NoSuchMethodError`    | 找到了类，但找不到预期的方法       |

这类问题经常与依赖版本不兼容有关，但也可能有其他原因。

## 5.5 如何排查依赖冲突？

``` bash
# 查看完整依赖树
mvn dependency:tree

# 只查看指定依赖
mvn dependency:tree -Dincludes=org.slf4j:slf4j-api

# 分析依赖
mvn dependency:analyze
```

## 5.6 如何解决依赖冲突？

**方法一：使用 dependencyManagement 统一版本。**

``` xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-api</artifactId>
            <version>2.0.13</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

它只管理版本，不会主动引入该依赖。

**方法二：使用 exclusions 排除传递依赖。**

``` xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>A</artifactId>
    <version>1.0.0</version>
    <exclusions>
        <exclusion>
            <groupId>com.example</groupId>
            <artifactId>X</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

然后显式引入希望使用的版本。`exclusions` 只排除指定依赖路径下的传递依赖；如果其他路径仍引入 X，它仍可能出现在依赖树中。

**方法三：升级上层依赖。**
如果上层组件与新版本底层依赖不兼容，单纯强制指定底层版本可能造成更多问题，应检查兼容性，必要时升级上层组件。

排查建议：找到冲突来源，确认各组件的版本要求，优先使用官方 BOM 或父工程统一管理版本，必要时排除传递依赖或升级上层组件，最后重新编译并测试。

## 5.7 optional：可选依赖

`optional` 控制依赖是否继续传递给下游项目：

``` xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>optional-library</artifactId>
    <version>1.0.0</version>
    <optional>true</optional>
</dependency>
```

如果 A 依赖 B，而 B 对 C 的依赖设置了 `optional=true`，那么 A 不会因为引入 B 就自动获得 C。A 如果确实需要 C，应自行声明。

# 6. Maven 仓库（Repository） 
## 6.1 仓库是什么？

Maven 仓库用于存放构件，包括第三方 JAR、Maven
插件、其他项目发布的构件等。主要分为本地仓库和远程仓库；远程仓库又包括中央仓库、镜像仓库和私服。

## 6.2 本地仓库

默认路径：

``` text
${user.home}/.m2/repository
```

Windows 通常为：

``` text
C:\Users\用户名\.m2\repository
```

本地仓库用于缓存下载的依赖、保存本地安装的构件和 Mave 插件，减少重复下载。可以在 `settings.xml` 中修改：

``` xml
<settings>
    <localRepository>D:/maven/repository</localRepository>
</settings>
```

## 6.3 远程仓库

常见类型：

1.  **中央仓库（Central Repository）**：包含大量常见开源依赖。
2.  **公共镜像仓库（Mirror）**：改善网络访问速度。
3.  **私服（Private Repository）**：企业或团队自己搭建的仓库。

常见私服工具包括 Nexus Repository 和 JFrog Artifactory。

## 6.4 私服在企业开发中的作用

私服可以保存公司内部公共 JAR、管理内部构件版本、缓存外部依赖、统一依赖来源并控制访问权限。例如公司将 `company-common` 发布到私服，其他项目通过坐标即可依赖：

``` xml
<dependency>
    <groupId>com.company</groupId>
    <artifactId>company-common</artifactId>
    <version>1.0.0</version>
</dependency>
```

## 6.5 Maven 查找依赖的过程

``` text
项目需要依赖 X
       |
       v
检查本地仓库
       |
       +-- 找到符合条件的构件 -> 使用
       |
       +-- 未找到
              |
              v
          查询远程仓库
              |
              +-- 找到 -> 下载到本地并使用
              |
              +-- 找不到 -> 构建失败
```

实际解析还会涉及仓库配置、镜像、更新策略、版本解析和元数据等机制。

## 6.6 settings.xml 与 pom.xml 的区别

| 文件 | 作用 | 常见配置 |
|---|---|---|
| `pom.xml` | 当前项目的构建配置 | 依赖、插件、模块、打包 |
| `settings.xml` | Maven 用户或环境级配置 | 本地仓库、镜像、代理、认证 |

镜像配置示例：

``` xml
<mirrors>
    <mirror>
        <id>company-mirror</id>
        <mirrorOf>central</mirrorOf>
        <url>https://repo.example.com/repository/maven-central/</url>
    </mirror>
</mirrors>
```

`pom.xml` 通常随项目提交到 Git；`settings.xml` 通常保存在开发者本地或构建服务器。私服账号密码应放在 `settings.xml` 的 `servers` 中，不要直接写进项目 POM。

# 7. Maven 生命周期（Lifecycle）
## 7.1 什么是生命周期？

Maven 生命周期是对项目构建过程的标准化管理。Maven 定义了三个相互独立的生命周期：

| 生命周期      | 主要作用      |
| --------- | --------- |
| `clean`   | 清理构建产生的文件 |
| `default` | 项目的核心构建过程 |
| `site`    | 生成项目站点文档  |

## 7.2 default 生命周期

| 阶段（Phase）                 | 作用       |
| ------------------------- | -------- |
| `validate`                | 验证项目是否正确 |
| `initialize`              | 初始化构建状态  |
| `generate-sources`        | 生成源代码    |
| `process-sources`         | 处理源代码    |
| `generate-resources`      | 生成资源文件   |
| `process-resources`       | 处理资源文件   |
| `compile`                 | 编译主代码    |
| `process-classes`         | 处理编译后的类  |
| `generate-test-sources`   | 生成测试源代码  |
| `process-test-sources`    | 处理测试源代码  |
| `generate-test-resources` | 生成测试资源   |
| `process-test-resources`  | 处理测试资源   |
| `test-compile`            | 编译测试代码   |
| `process-test-classes`    | 处理测试类    |
| `test`                    | 执行单元测试   |
| `prepare-package`         | 打包前准备    |
| `package`                 | 打包项目     |
| `pre-integration-test`    | 集成测试前准备  |
| `integration-test`        | 执行集成测试   |
| `post-integration-test`   | 集成测试后处理  |
| `verify`                  | 验证构建结果   |
| `install`                 | 安装到本地仓库  |
| `deploy`                  | 发布到远程仓库  |

### 7.3 为什么 mvn test 会自动编译？

执行：

``` bash
mvn test
```

Maven 会从 default 生命周期起点执行到 `test` 阶段，而不只是单独执行： 

``` text
mvn test
   |
   +-- validate
   +-- initialize
   +-- ...
   +-- compile
   +-- ...
   +-- test-compile
   +-- test
```

因此会先编译主代码和测试代码，再执行测试。同理，`mvn package` 会执行到 `package` 阶段之前的相关阶段。

### 7.4 clean 生命周期

| 阶段 | 作用 |
|---|---|
| `pre-clean` | 清理前执行 |
| `clean` | 清理上次构建产生的文件 |
| `post-clean` | 清理后执行 |

常用命令：

``` bash
mvn clean
```

通常会删除项目的 `target/` 目录。修改代码生成配置、怀疑旧 class 文件影响运行，或 IDE 与 Maven 构建结果不一致时，可以先 clean 再构建。

### 7.5 site 生命周期

包含
`pre-site -> site -> post-site -> site-deploy`，主要用于生成项目文档、报告和站点，普通
Spring Boot 业务开发中使用频率较低。

## 7.6 常见 Maven 命令

| 命令 | 作用 |
|---|---|
| `mvn clean` | 清理 target 目录 |
| `mvn compile` | 编译主代码 |
| `mvn test` | 编译并运行单元测试 |
| `mvn package` | 编译、测试并打包 |
| `mvn verify` | 执行到验证阶段 |
| `mvn install` | 安装构件到本地仓库 |
| `mvn deploy` | 发布构件到远程仓库 |
| `mvn clean package` | 清理后重新打包 |
| `mvn clean install` | 清理后构建并安装 |
| `mvn clean deploy` | 清理、构建并发布 |

**compile：** 编译 `src/main/java` 下的主代码，通常输出到
`target/classes`，不会执行测试，也不会生成最终应用 JAR。

**test：** 编译主代码、测试代码并执行单元测试。测试代码通常位于
`src/test/java`。

**package：** 执行前面的构建阶段并打包为 JAR 或 WAR。配置了 Spring Boot
Maven Plugin 的应用，还可以生成可执行 Spring Boot JAR。

**install：** 将当前项目构建产生的构件安装到本地 Maven 仓库，供本机其他
Maven 项目使用。它不是安装到操作系统，也不是部署到服务器。

**deploy：** 将构件发布到远程 Maven
仓库，供团队或其他项目使用，需要配置远程仓库和认证信息。

# 8. Maven 插件（Plugins）
## 8.1 插件是什么？

Maven 本质上是一个插件执行框架。生命周期阶段通常通过绑定插件的 Goal
来完成实际工作。

``` text
Maven 生命周期
  |
  +-- clean 阶段 -> Clean Plugin
  +-- compile 阶段 -> Compiler Plugin
  +-- test 阶段 -> Surefire Plugin
  +-- package 阶段 -> Jar Plugin
```

### 8.2 Plugin 与 Goal 的区别

-   **Plugin（插件）**：一组相关功能的集合。
-   **Goal（目标）**：插件提供的一个具体任务。

例如 `maven-compiler-plugin` 提供 `compile`、`testCompile` 等
Goal。可以直接执行：

``` bash
mvn compiler:compile
```

### 8.3 常见 Maven 插件

| 插件                         | 作用               | 使用场景        |
| -------------------------- | ---------------- | ----------- |
| `maven-clean-plugin`       | 清理构建目录           | 删除 target   |
| `maven-compiler-plugin`    | 编译 Java 代码       | 指定 JDK 编译目标 |
| `maven-surefire-plugin`    | 执行单元测试           | JUnit 测试    |
| `maven-failsafe-plugin`    | 执行集成测试           | 集成测试        |
| `maven-jar-plugin`         | 生成 JAR           | 普通 Java 项目  |
| `maven-war-plugin`         | 生成 WAR           | Web 项目      |
| `maven-install-plugin`     | 安装到本地仓库          | 本地模块复用      |
| `maven-deploy-plugin`      | 发布到远程仓库          | 私服发布        |
| `spring-boot-maven-plugin` | Spring Boot 打包运行 | 生成可执行 JAR   |
  `spring-boot-maven-plugin`   Spring Boot 打包运行   生成可执行 JAR

### 8.4 配置插件

``` xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.13.0</version>
            <configuration>
                <release>21</release>
            </configuration>
        </plugin>
    </plugins>
</build>
```

`release=21` 表示使用 Java 21 的语言特性和对应 API
目标进行编译；实际运行 Maven 的 JDK 也必须满足要求。

### 8.5 plugins 与 pluginManagement

| 配置 | 作用 |
|---|---|
| `build/plugins` | 配置当前项目实际使用的构建插件 |
| `build/pluginManagement` | 统一管理插件版本和配置，供子模块使用 |

父工程可在 `pluginManagement` 中管理插件版本，子模块在 `build/plugins`
中声明使用。`pluginManagement` 本身不会让插件自动执行。

## 9. Maven 多模块管理（Multi-Module Project）

### 9.1 什么是多模块项目？

多模块项目将大型项目拆分成多个独立模块，每个模块负责不同业务或技术功能。例如：

``` text
MiniChat
  |
  +-- minichat-common
  +-- minichat-user
  +-- minichat-message
  +-- minichat-gateway
```

| 模块 | 职责 |
|---|---|
| `minichat-common` | 公共工具类、统一响应、公共 DTO |
| `minichat-user` | 用户、好友、群组业务 |
| `minichat-message` | 消息处理、存储、推送 |
| `minichat-gateway` | 网关、统一认证、请求路由 |

### 9.2 为什么使用多模块？

1.  降低模块间耦合。
2.  提高公共代码复用率。
3.  方便团队分工协作。
4.  让项目结构和职责更清晰。

### 9.3 父工程与子工程

父工程通常负责管理子模块、统一依赖版本、插件版本和公共构建配置；子工程负责具体功能实现。

``` text
minichat
  |
  +-- pom.xml
  +-- minichat-common/pom.xml
  +-- minichat-user/pom.xml
  +-- minichat-message/pom.xml
  +-- minichat-gateway/pom.xml
```

### 9.4 父工程配置

父工程通常使用 `pom` 打包类型：

``` xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.minichat</groupId>
    <artifactId>minichat</artifactId>
    <version>1.0.0</version>
    <packaging>pom</packaging>
    <modules>
        <module>minichat-common</module>
        <module>minichat-user</module>
        <module>minichat-message</module>
        <module>minichat-gateway</module>
    </modules>
</project>
```

`modules` 声明当前聚合工程包含哪些子模块。

### 9.5 子工程继承父工程

``` xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>com.minichat</groupId>
        <artifactId>minichat</artifactId>
        <version>1.0.0</version>
        <relativePath>../pom.xml</relativePath>
    </parent>
    <artifactId>minichat-user</artifactId>
</project>
```

子工程通过 `parent` 继承父工程配置。

### 9.6 子模块依赖其他模块

例如 `minichat-user` 使用 `minichat-common`：

``` xml
<dependency>
    <groupId>com.minichat</groupId>
    <artifactId>minichat-common</artifactId>
    <version>1.0.0</version>
</dependency>
```

### 9.7 聚合与继承的区别

-   **聚合（Aggregation）**：将多个模块组织在一起，方便统一构建。
-   **继承（Inheritance）**：让子模块复用父工程中的配置。

| 比较 | 聚合 | 继承 |
|---|---|---|
| 作用 | 统一管理和构建多个模块 | 复用父工程配置 |
| 关键标签 | `modules` | `parent` |
| 是否必须同时存在 | 否 | 否 |
| 典型用途 | 一次构建多个模块 | 统一依赖和插件配置 |

实际项目中，父工程通常同时承担聚合和继承作用，但两者是不同机制。

## 10. 现代 Java 项目中的重要补充

### 10.1 BOM（Bill of Materials）

BOM
可以理解为一份依赖版本清单，用于统一管理一组相互关联的组件版本。Spring
Boot
生态中有许多相互关联的依赖，手动指定每个版本容易造成不兼容，因此可使用
BOM：

``` xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>3.2.5</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

-   `type=pom`：导入的是一个 POM 文件。
-   `scope=import`：将 BOM 管理的依赖版本导入当前项目的
    `dependencyManagement`。

之后可以不写版本号：

``` xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

常见 BOM：

| BOM | 作用 |
|---|---|
| `spring-boot-dependencies` | 管理 Spring Boot 生态依赖 |
| `spring-cloud-dependencies` | 管理 Spring Cloud 生态依赖 |
| `spring-cloud-alibaba-dependencies` | 管理 Spring Cloud Alibaba 生态依赖 |
| `jackson-bom` | 管理 Jackson 组件版本 |
| `junit-bom` | 管理 JUnit 组件版本 |

不同 BOM 可能管理相同依赖，导入顺序和当前 POM
中显式管理的配置都可能影响最终版本，不应随意叠加。

### 10.2 Maven Profiles

Maven Profiles 可以在构建阶段切换构建配置：

``` xml
<profiles>
    <profile>
        <id>dev</id>
        <properties>
            <env>dev</env>
        </properties>
    </profile>
    <profile>
        <id>prod</id>
        <properties>
            <env>prod</env>
        </properties>
    </profile>
</profiles>
```

``` bash
# 激活开发构建配置
mvn clean package -Pdev

# 激活生产构建配置
mvn clean package -Pprod
```

**Maven Profile 与 Spring Boot Profile 不同：**

| 比较 | Maven Profile | Spring Profile |
|---|---|---|
| 作用时间 | 构建阶段 | 应用运行阶段 |
| 管理对象 | Maven 构建配置 | Spring Bean 和应用配置 |
| 常见用途 | 构建参数、资源过滤 | 切换数据库、Redis 等配置 |
| 激活方式 | `-Pdev` | `spring.profiles.active=dev` |

例如 `mvn clean package -Pprod` 是构建时激活 Maven
Profile；`java -jar app.jar --spring.profiles.active=prod` 是运行时激活
Spring Profile。两者可以配合使用，但不能混为一谈。

### 10.3 Maven Wrapper

Maven Wrapper 用于让项目统一使用指定的 Maven 版本，减少开发者本机和 CI
服务器之间的 Maven 版本差异。

常见文件：

``` text
项目
  |
  +-- .mvn/wrapper/maven-wrapper.properties
  +-- mvnw
  +-- mvnw.cmd
  +-- pom.xml
```

使用方式：

``` bash
# Windows
mvnw.cmd clean package

# Linux / macOS
./mvnw clean package
```

Wrapper 会按照项目配置的版本运行 Maven，而不是完全依赖本机安装的 Maven。

### 10.4 Maven 与 JDK 版本

``` xml
<properties>
    <maven.compiler.release>21</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
</properties>
```

| 概念 | 含义 |
|---|---|
| JDK | Java 开发工具包 |
| Maven | 项目构建工具 |
| Compiler Plugin | Maven 中负责编译 Java 代码的插件 |
| `release` | 指定 Java 编译目标版本 |

指定 `release=21` 不代表 Maven 会自动安装 JDK 21；运行 Maven 的 JDK
也必须满足编译要求。

## 11. 实战：Spring Boot 多模块项目

### 11.1 项目结构

``` text
demo-project
  |
  +-- pom.xml
  +-- demo-common/pom.xml
  +-- demo-user/pom.xml
  +-- demo-order/pom.xml
```

### 11.2 父工程 pom.xml

``` xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>demo-project</artifactId>
    <version>1.0.0</version>
    <packaging>pom</packaging>

    <properties>
        <java.version>21</java.version>
        <spring-boot.version>3.2.5</spring-boot.version>
    </properties>

    <modules>
        <module>demo-common</module>
        <module>demo-user</module>
        <module>demo-order</module>
    </modules>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-dependencies</artifactId>
                <version>${spring-boot.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <build>
        <pluginManagement>
            <plugins>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <version>3.13.0</version>
                    <configuration>
                        <release>${java.version}</release>
                    </configuration>
                </plugin>
            </plugins>
        </pluginManagement>
    </build>
</project>
```

### 11.3 子模块 pom.xml

例如 `demo-user`：

``` xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>com.example</groupId>
        <artifactId>demo-project</artifactId>
        <version>1.0.0</version>
    </parent>
    <artifactId>demo-user</artifactId>

    <dependencies>
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>demo-common</artifactId>
            <version>${project.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

体现的知识点：

| 配置 | 对应知识点 |
|---|---|
| `<modules>` | 多模块聚合 |
| `<parent>` | 父子工程继承 |
| `<dependencyManagement>` | 统一管理依赖版本 |
| `scope=import` | 导入 BOM |
| `<pluginManagement>` | 统一管理插件 |
| `<dependencies>` | 声明实际使用的依赖 |
| `${project.version}` | Maven 内置项目属性 |

这是用于理解 Maven 机制的简化示例。实际 Spring Boot
可执行应用还需要根据模块职责配置 Spring Boot Maven Plugin 等打包插件。

### 11.4 多模块构建流程

在父工程目录执行：

``` bash
mvn clean package
```

Maven 会读取父工程
POM、解析模块及其依赖关系，并按合理顺序清理、编译、测试和打包模块。如果
`demo-user` 依赖 `demo-common`，Maven 会根据模块依赖关系确定构建顺序。

## 12. 常见问题与实际开发技巧

### 12.1 修改 pom.xml 后 IDEA 没有自动下载依赖

可以依次检查：

1.  在 IDEA 中重新加载 Maven 项目。
2.  检查 Maven 配置的本地仓库。
3.  检查远程仓库或镜像配置。
4.  检查依赖坐标和版本是否正确。
5.  检查网络连接。

也可以执行：

``` bash
mvn dependency:resolve
```

### 12.2 Maven 下载依赖失败

常见原因：网络异常、仓库配置错误、依赖版本不存在、私服需要认证、本地文件下载不完整。可以尝试：

``` bash
mvn -U clean package
```

`-U`
表示强制检查远程仓库中的更新版本和快照依赖，并不是删除所有本地依赖重新下载。

### 12.3 package 成功，但程序运行失败

``` text
编译成功 != 运行一定成功
```

可能原因包括依赖版本不兼容、配置文件缺失、数据库连接失败、Spring Bean
装配失败、第三方服务连接失败或运行环境 JDK 不兼容。Maven
负责项目构建，并不保证所有运行环境和业务配置都正确。

### 12.4 install 与 deploy 的区别

| 命令 | 位置 | 用途 |
|---|---|---|
| `install` | 本地 Maven 仓库 | 供本机其他项目使用 |
| `deploy` | 远程 Maven 仓库 | 供团队或其他项目使用 |

### 12.5 package 与 install 的区别

`package` 生成 JAR/WAR；`install` 执行前面的构建阶段，生成 JAR/WAR
后再安装到本地 Maven 仓库。

### 12.6 修改 common 后其他模块仍使用旧版本

如果其他独立项目依赖的是已经发布到本地仓库的
`demo-common:1.0.0`，修改源码但没有重新构建安装时，其他项目可能仍然使用旧构件。

可以在父工程目录执行：

``` bash
mvn clean install
```

如果是同一个聚合项目，Maven
通常会根据模块依赖关系构建当前源码中的模块。也可以执行：

``` bash
# 构建 demo-user 及其依赖模块
mvn clean package -pl demo-user -am

# 构建 demo-common 以及依赖它的模块
mvn clean package -pl demo-common -amd
```

-   `-pl`：指定需要构建的模块。
-   `-am`：同时构建该模块依赖的其他模块。
-   `-amd`：同时构建依赖指定模块的模块，方向与 `-am` 不同。

## 13. Maven 常用命令速查表

### 13.1 基础构建命令

| 命令 | 用途 |
|---|---|
| `mvn clean` | 清理构建产物 |
| `mvn compile` | 编译主代码 |
| `mvn test` | 执行单元测试 |
| `mvn package` | 打包项目 |
| `mvn verify` | 验证构建结果 |
| `mvn install` | 安装到本地仓库 |
| `mvn deploy` | 发布到远程仓库 |
| `mvn clean package` | 清理后打包 |
| `mvn clean install` | 清理后安装 |
| `mvn clean deploy` | 清理后发布 |
  `mvn clean deploy`    清理后发布

### 13.2 依赖管理命令

``` bash
mvn dependency:tree
mvn dependency:tree -Dincludes=groupId:artifactId
mvn dependency:resolve
mvn dependency:analyze
```

### 13.3 多模块构建命令

``` bash
# 构建整个项目
mvn clean package

# 只构建指定模块
mvn clean package -pl demo-user

# 构建指定模块及其依赖模块
mvn clean package -pl demo-user -am

# 构建指定模块及依赖它的模块
mvn clean package -pl demo-common -amd
```

### 13.4 其他常见命令

``` bash
# 跳过测试执行，但仍然编译测试代码
mvn package -DskipTests

# 跳过测试代码编译和测试执行
mvn package -Dmaven.test.skip=true

# 强制检查远程仓库更新
mvn -U clean package

# 指定 Maven Profile
mvn clean package -Pdev

# 查看 Maven 版本
mvn -version

# 查看 Maven 帮助
mvn -help
```

-   `-DskipTests`：不执行测试，但仍然编译测试代码。
-   `-Dmaven.test.skip=true`：同时跳过测试代码编译和测试执行。

团队 CI/CD 中不应该为了让构建通过而长期跳过测试。

## 14. 高频面试问题

**Q1：Maven 是什么？有什么作用？**
Maven 是 Java
项目的构建和依赖管理工具，主要用于自动化构建、管理第三方依赖以及统一项目结构。

**Q2：什么是 Maven 坐标？**
Maven 坐标用于标识一个构件，主要由 `groupId`、`artifactId`、`version`
组成，还可以通过 `packaging` 和 `classifier` 描述构件类型和变体。

**Q3：dependencies 和 dependencyManagement 有什么区别？**
`dependencies` 用于实际引入项目依赖；`dependencyManagement`
用于统一管理依赖版本和相关配置，本身不会自动引入依赖。

**Q4：Maven 有哪些依赖范围？**
`compile`、`test`、`provided`、`runtime`、`system`、`import`。其中
`import` 只用于 `dependencyManagement` 中导入 BOM。

**Q5：什么是依赖传递？**
项目 A 依赖 B，B 又依赖 C，那么 A 通常也会自动引入 C，这就是依赖传递。

**Q6：Maven 如何解决依赖冲突？**
主要通过路径最短优先和路径相同时声明顺序优先进行依赖调解，也可以通过
`dependencyManagement` 和 `exclusions` 手动控制依赖版本。

**Q7：Maven 有哪三大生命周期？**
`clean`、`default`、`site`。

**Q8：mvn test 为什么会自动编译？**
执行某个生命周期阶段时，会按顺序执行该阶段之前的阶段，因此 `mvn test`
会先执行主代码编译、测试代码编译，再执行测试。

**Q9：package、install、deploy 有什么区别？**
`package` 将项目打包成 JAR 或 WAR；`install` 将构件安装到本地 Maven
仓库；`deploy` 将构件发布到远程 Maven 仓库。

**Q10：Maven 插件是什么？**
Maven 插件是完成具体构建任务的组件，插件中的 Goal
表示具体执行的任务。生命周期阶段通常通过绑定插件 Goal 来完成实际操作。

**Q11：聚合和继承有什么区别？**
聚合使用 `modules` 将多个模块组织起来，方便统一构建；继承使用 `parent`
让子模块复用父工程配置。

**Q12：什么是 BOM？**
BOM 是依赖版本清单，用于统一管理一组相关组件的版本，通常通过
`dependencyManagement` 和 `import` 引入。

## 15. Maven 知识体系与学习优先级

### 15.1 知识体系

``` text
                       Maven
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
       项目管理        依赖管理        项目构建
          |              |              |
       pom.xml         坐标管理        生命周期
          |              |              |
       多模块          依赖范围        clean
          |              |              |
       parent         传递依赖        default
       modules        依赖冲突        site
          |              |              |
       聚合/继承       exclusions      插件
                         |              |
                      仓库管理          Goal
                         |
                   本地仓库
                   远程仓库
                   私服
                         |
                  BOM / 版本管理
```

### 15.2 学习优先级

| 优先级 | 知识点 | 学习目标 |
|---|---|---|
| 必须掌握 | `pom.xml` | 看懂基本项目配置 |
| 必须掌握 | Maven 坐标 | 理解依赖如何定位 |
| 必须掌握 | `dependencies` | 会引入第三方依赖 |
| 必须掌握 | Scope | 理解依赖使用范围 |
| 必须掌握 | 依赖传递与冲突 | 能分析依赖树 |
| 必须掌握 | Maven 生命周期 | 掌握常见构建命令 |
| 必须掌握 | 多模块管理 | 看懂父子工程 |
| 建议掌握 | `dependencyManagement` | 统一管理版本 |
| 建议掌握 | BOM | 理解 Spring 生态版本管理 |
| 建议掌握 | Maven 插件 | 理解构建任务如何执行 |
| 建议掌握 | Maven Profile | 理解不同构建环境 |
| 建议掌握 | Maven Wrapper | 理解团队构建环境统一 |
| 了解即可 | site 生命周期 | 知道用途即可 |
| 了解即可 | system 依赖 | 知道其局限性即可 |

### 15.3 学习建议

对于 Java 后端开发，不需要一开始就研究 Maven
插件的底层实现。最重要的是能够看懂真实 Spring Boot 多模块项目的
`pom.xml`，理解：

1.  依赖从哪里来。
2.  版本由谁管理。
3.  模块之间如何关联。
4.  Maven 如何执行编译、测试和打包。
5.  出现依赖冲突时如何通过 `dependency:tree` 定位。

掌握这些后，再结合 Spring Boot、Spring Cloud Alibaba 项目中的 BOM
和多模块管理进行实践，就基本具备日常 Java 后端开发所需的 Maven 能力。

## 16. 参考资料

-   [JavaGuide：Maven
    核心概念总结](https://javaguide.cn/tools/maven/maven-core-concepts.html)
-   [Apache Maven：Dependency
    Mechanism](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html)
-   [Apache Maven：POM Reference](https://maven.apache.org/pom.html)
-   [Apache Maven：Introduction to the Build
    Lifecycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html)
