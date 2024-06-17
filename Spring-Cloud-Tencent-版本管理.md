# 目录

- [Maven Repository 页面](#maven-repository-页面)
- [版本号规则说明](#版本号规则说明)
- [2022 系列](#2022-系列)
- [2021 系列](#2021-系列)
- [2020 系列](#2020-系列)
- [Hoxton 系列](#Hoxton-系列)
- [Greenwich 系列](#Greenwich-系列已停止维护)

# Maven Repository 页面

[Mvn repository](https://mvnrepository.com/artifact/com.tencent.cloud/spring-cloud-tencent-dependencies)

# 版本号规则说明

**规则**

SCT 版本号由两部分组成：

- {SCT 自身版本}-{对应的 Spring Cloud 版本}

**说明**

- SCT 自身版本号在各个 `Spring Cloud` 系列版本之间功能对齐，例如 `1.8.1-Hoxton.SR12` 和 `1.8.1-2022.0.0-RC2` ，SCT 版本号都是 `1.8.1`，功能完全对齐，只是对应的 `Spring Cloud` 版本不同。

- `1.8.1-Hoxton.SR12` 对应 `Spring Cloud` `Hoxton.SR12` 版本，而 `1.8.1-2022.0.0-RC2` 对应的是 `2022.0.0-RC2` 版本。

**设计初衷**

- `Spring Cloud` 、 `Spring Boot` 、 `Spring Framework` 版本之间有严格的兼容性要求。所以在版本号中引入 `Spring Cloud` 版本是为了一眼就能识别 `Spring Cloud` 版本，便于开发者引入正确的版本。
- SCT 自身版本号在各个 `Spring Cloud` 系列中严格一致，这样开发者在升级 `Spring Cloud` 版本时，能够清晰明了升级对应的 SCT 版本号。

**最佳实践**

开发者应对照组件兼容性列表，根据自身应用的 `Spring Boot` & `Spring Framework` 版本选择兼容的 `Spring Cloud` 版本，再选择推荐的 SCT 版本。

# 对于Spring Cloud版本的支持策略

## 功能支持策略

- 主干版本：`Spring Cloud Tencent`会将次新大版本（包含）及往前的2个大版本（共3个大版本）作为主干版本，所有规划的功能会在主干版本上进行支持。当前主干版本为2022系列、2021系列、2020系列。
- CherryPick版本：`Spring Cloud Tencent`会将最新大版本（包含）及往前的4个大版本，除去主干版本外，作为CherryPick版本。CherryPick版本不作为新增功能的版本，只根据社区issue上的要求版本，将主干版本上支持的功能，回合到CherryPick版本中。当前CherryPick版本为2023系列、Hoxton系列。

## 缺陷修复策略

所有的缺陷，都会先在缺陷所发现的版本上进行修复，并回合到最新大版本（包含）及往前的4个大版本中。当前支持修复回合的版本为2023系列、2022系列、2021系列、2020系列、Hoxton系列。

## 总结

| Spring Cloud 版本 | 是否支持 | 支持策略 | 说明 |
| --- | --- | --- | --- | 
| 2023系列 | 支持 | CherryPick版本 | 功能按需合入，修复当前版本缺陷并回合其他版本的缺陷 | 
| 2022系列 | 支持 | 主干版本 | 功能优先支持，修复当前版本缺陷并回合其他版本的缺陷 | 
| 2021系列 | 支持 | 主干版本 | 功能优先支持，修复当前版本缺陷并回合其他版本的缺陷 | 
| 2020系列 | 支持 | 主干版本 | 功能优先支持，修复当前版本缺陷并回合其他版本的缺陷 | 
| Hoxton系列 | 支持 | CherryPick版本 | 功能按需合入，修复当前版本缺陷并回合其他版本的缺陷 | 
| GreenWitch系列 | 不支持 | - | 不支持新增功能，只修复当前版本缺陷 | 

# 2023 系列

## 引入版本
如果您想使用 `Spring Cloud Tencent` 微服务开发套件，您可以直接依赖以下 bom，即在 `pom.xml` 的 <dependencyManagement> 中添加如下代码。后续使用 starter 下的依赖无需带版本号即可引入。


```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.tencent.cloud</groupId>
            <artifactId>spring-cloud-tencent-dependencies</artifactId>
            <version>1.13.2-2023.0.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

**注意：由于 `Spring Cloud 2023` 对于 `bootstrap.yml` 和 `bootstrap.properties` 的限制，不再默认引入如下依赖。如您的项目将配置存放在 `bootstrap.yml` 或 `bootstrap.properties` 内，必须引入如下依赖：**

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-bootstrap</artifactId>
</dependency>
```

## 版本列表
| Spring Cloud Tencent 版本 | 支持 Spring Boot 版本 | Spring Cloud 版本 | Spring Boot 版本 | Spring Framework 版本 | 版本发布说明 |
| --- | --- | --- | --- | --- | -- |
| ```1.13.2-2023.0.0（推荐）``` | >=3.2.0 | 2023.0.0 | 3.2.3 | 6.1.4 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.13.2-2023.0.0) |

## 组件兼容性

- JDK 17 +
- Spring Framework 6.1
- Spring Boot 3.2

# 2022 系列

## 引入版本
如果您想使用 `Spring Cloud Tencent` 微服务开发套件，您可以直接依赖以下 bom，即在 `pom.xml` 的 <dependencyManagement> 中添加如下代码。后续使用 starter 下的依赖无需带版本号即可引入。


```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.tencent.cloud</groupId>
            <artifactId>spring-cloud-tencent-dependencies</artifactId>
            <version>1.13.2-2022.0.4</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

**注意：由于 `Spring Cloud 2022` 对于 `bootstrap.yml` 和 `bootstrap.properties` 的限制，不再默认引入如下依赖。如您的项目将配置存放在 `bootstrap.yml` 或 `bootstrap.properties` 内，必须引入如下依赖：**

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-bootstrap</artifactId>
</dependency>
```

## 版本列表
| Spring Cloud Tencent 版本 | 支持 Spring Boot 版本 | Spring Cloud 版本 | Spring Boot 版本 | Spring Framework 版本 | 版本发布说明 |
| --- | --- | --- | --- | --- | -- |
| ```1.13.2-2022.0.4（推荐）``` | >=3.0.0 | 2022.0.4 | 3.1.7 | 6.0.16 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.13.2-2022.0.4) |
| 1.12.4-2022.0.4 | >=3.0.0 | 2022.0.4 | 3.1.2 | 6.0.11 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.12.4-2022.0.4) |
| 1.11.9-2022.0.1 | >=3.0.0 | 2022.0.1 | 3.0.4 | 6.0.7 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.11.9-2022.0.1) |
| 1.10.3-2022.0.1 | >=3.0.0 | 2022.0.1 | 3.0.4 | 6.0.7 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.10.3-2022.0.1) |
| 1.9.0-2022.0.1 | >=3.0.0 | 2022.0.1 | 3.0.2 | 6.0.4 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.9.0-2022.0.1) |
| 1.8.5-2022.0.1 | >=3.0.0 | 2022.0.1 | 3.0.2 | 6.0.4 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.8.5-2022.0.1) |

## 组件兼容性

- JDK 17 +
- Spring Framework 6.0
- Spring Boot 3.0



# 2021 系列
## 引入版本
如果您想使用 `Spring Cloud Tencent` 微服务开发套件，您可以直接依赖以下 bom，即在 `pom.xml` 的 <dependencyManagement> 中添加如下代码。后续使用 starter 下的依赖无需带版本号即可引入。


```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.tencent.cloud</groupId>
            <artifactId>spring-cloud-tencent-dependencies</artifactId>
            <version>1.13.2-2021.0.9</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

**注意：由于 `Spring Cloud 2021` 对于 `bootstrap.yml` 和 `bootstrap.properties` 的限制，不再默认引入如下依赖。如您的项目将配置存放在 `bootstrap.yml` 或 `bootstrap.properties` 内，必须引入如下依赖：**

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-bootstrap</artifactId>
</dependency>
```

## 版本列表
| Spring Cloud Tencent 版本 | 支持 Spring Boot 版本 | Spring Cloud 版本 | Spring Boot 版本 | Spring Framework 版本 | 版本发布说明 |
| --- | --- | --- | --- | --- | -- |
| ```1.13.2-2021.0.9（推荐）``` | >=2.6.1 & <3.0.0-M1 | 2021.0.9 | 2.7.18 | 5.3.31 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.13.2-2021.0.9) |
| 1.12.4-2021.0.8 | >=2.6.1 & <3.0.0-M1 | 2021.0.8 | 2.6.15 | 5.3.29 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.12.4-2021.0.8) |
| 1.11.9-2021.0.6 | >=2.6.1 & <3.0.0-M1 | 2021.0.6 | 2.6.14 | 5.3.25 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.11.9-2021.0.6) |
|1.10.3-2021.0.6 | >=2.6.1 & <3.0.0-M1 | 2021.0.6 | 2.6.14 | 5.3.25 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.10.3-2021.0.6) |
| 1.9.1-2021.0.5 | >=2.6.1 & <3.0.0-M1 | 2021.0.5 | 2.6.14 | 5.3.25 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.9.1-2021.0.5) |
| 1.8.3-2021.0.3 | >=2.6.1 & <3.0.0-M1 | 2021.0.3 | 2.6.9 | 5.3.21 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.8.3-2021.0.3) |
| 1.7.0-2021.0.3 | >=2.6.1 & <3.0.0-M1 |  2021.0.3 | 2.6.9 | 5.3.21 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.7.0-2021.0.3) |
| 1.6.0-2021.0.3 | >=2.6.1 & <3.0.0-M1 |  2021.0.3 | 2.6.9 | 5.3.21 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.6.0-2021.0.3) |
| 1.5.3-2021.0.2 | >=2.6.1 & <3.0.0-M1 |  2021.0.2 | 2.6.7 | 5.3.21 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.5.3-2021.0.2) |

## 组件兼容性
- Spring Boot 2.6.x
- JDK 8-19

# 2020 系列
## 引入版本
如果您想使用 `Spring Cloud Tencent` 微服务开发套件，您可以直接依赖以下 bom，即在 `pom.xml` 的 <dependencyManagement> 中添加如下代码。后续使用 starter 下的依赖无需带版本号即可引入。


```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.tencent.cloud</groupId>
            <artifactId>spring-cloud-tencent-dependencies</artifactId>
            <version>1.13.2-2020.0.6</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```
## 版本列表
| Spring Cloud Tencent 版本 | 支持 Spring Boot 版本 | Spring Cloud 版本 | Spring Boot 版本 | Spring Framework 版本 | 版本发布说明 |
| --- | --- | --- | --- | --- |--- |
| ```1.13.2-2020.0.6（推荐）``` | >=2.4.0.M1 & <2.6.0-M1 | 2020.0.6  | 2.4.13 | 5.3.25 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.13.2-2020.0.6) |
| 1.12.5-2020.0.6 | >=2.4.0.M1 & <2.6.0-M1 | 2020.0.6  | 2.4.13 | 5.3.25 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.12.5-2020.0.6) |
| 1.11.9-2020.0.6 | >=2.4.0.M1 & <2.6.0-M1 | 2020.0.6  | 2.4.13 | 5.3.25 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.11.9-2020.0.6) |
|1.10.3-2020.0.6 | >=2.4.0.M1 & <2.6.0-M1 | 2020.0.6  | 2.4.13 | 5.3.25 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.10.3-2020.0.6) |
| 1.9.1-2020.0.5 | >=2.4.0.M1 & <2.6.0-M1 | 2020.0.5  | 2.4.13 | 5.3.21 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.9.1-2020.0.5) |
| 1.8.7-2020.0.5 | >=2.4.0.M1 & <2.6.0-M1 | 2020.0.5  | 2.4.13 | 5.3.21 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.8.7-2020.0.5) |
| 1.7.0-2020.0.5 | >=2.4.0.M1 & <2.6.0-M1 |  2020.0.5  | 2.4.13 | 5.3.21 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.7.0-2020.0.5) |
| 1.6.0-2020.0.5 | >=2.4.0.M1 & <2.6.0-M1 |  2020.0.5  | 2.4.13 | 5.3.21 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.6.0-2020.0.5) |
| 1.5.3-2020.0.5 | >=2.4.0.M1 & <2.6.0-M1 | 2020.0.5  | 2.4.13 | 5.3.21 | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.5.3-2020.0.5) |

## 组件兼容性
- Spring Boot 2.4.x, 2.5.x (Starting with 2020.0.3)
- JDK 8-15

# Hoxton 系列
## 引入版本
如果您想使用 `Spring Cloud Tencent` 微服务开发套件，您可以直接依赖以下 bom，即在 `pom.xml` 的 <dependencyManagement> 中添加如下代码。后续使用 starter 下的依赖无需带版本号即可引入。


```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.tencent.cloud</groupId>
            <artifactId>spring-cloud-tencent-dependencies</artifactId>
            <version>1.13.2-Hoxton.SR12</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```
## 版本列表
| Spring Cloud Tencent 版本 | 支持 Spring Boot 版本 | Spring Cloud 版本 | Spring Boot 版本 | Spring Framework 版本 | 版本发布说明 |
| --- | --- | --- | --- | --- |--- |
| ```1.13.2-Hoxton.SR12（推荐）``` | >=2.2.0.RELEASE & <2.4.0.M1 |  Hoxton.SR12  | 2.3.12.RELEASE | 5.2.25.RELEASE | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.13.2-Hoxton.SR12) |
| 1.12.4-Hoxton.SR12 | >=2.2.0.RELEASE & <2.4.0.M1 |  Hoxton.SR12  | 2.3.12.RELEASE | 5.2.25.RELEASE | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.12.4-Hoxton.SR12) |
| 1.11.10-Hoxton.SR12 | >=2.2.0.RELEASE & <2.4.0.M1 |  Hoxton.SR12  | 2.3.12.RELEASE | 5.2.22.RELEASE | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.11.10-Hoxton.SR12) |
| 1.9.1-Hoxton.SR12 | >=2.2.0.RELEASE & <2.4.0.M1 |  Hoxton.SR12  | 2.3.12.RELEASE | 5.2.22.RELEASE | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.9.1-Hoxton.SR12) |
| 1.8.4-Hoxton.SR12 | >=2.2.0.RELEASE & <2.4.0.M1 |  Hoxton.SR12  | 2.3.12.RELEASE | 5.2.22.RELEASE | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.8.4-Hoxton.SR12) |
| 1.7.1-Hoxton.SR12 | >=2.2.0.RELEASE & <2.4.0.M1 |  Hoxton.SR12  | 2.3.12.RELEASE | 5.2.22.RELEASE | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.7.1-Hoxton.SR12) |
| 1.6.0-Hoxton.SR12 | >=2.2.0.RELEASE & <2.4.0.M1 |  Hoxton.SR12  | 2.3.12.RELEASE | 5.2.22.RELEASE | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.6.0-Hoxton.SR12) |
| 1.5.3-Hoxton.SR9| >=2.2.0.RELEASE & <2.4.0.M1 |  Hoxton.SR9  | 2.3.2.RELEASE | 5.2.15.RELEASE | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.5.3-Hoxton.SR9) |

## 组件兼容性
- Spring Boot 2.2.x, 2.3.x (Starting with SR5)
- JDK 8-15

# Greenwich 系列(已停止维护)
## 引入版本
如果您想使用 `Spring Cloud Tencent` 微服务开发套件，您可以直接依赖以下 bom，即在 pom.xml 的 <dependencyManagement> 中添加如下代码。后续使用 starter 下的依赖无需带版本号即可引入。


```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.tencent.cloud</groupId>
            <artifactId>spring-cloud-tencent-dependencies</artifactId>
            <version>1.5.4-Greenwich.SR6</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```
## 版本列表
| Spring Cloud Tencent 版本 | Spring Cloud 版本 | Spring Boot 版本 | Spring Framework版本 | 版本发布说明 |
| --- | --- | --- | --- | --- |
| ```1.5.4-Greenwich.SR6（推荐）``` |  Greenwich.SR6  | 2.1.13.RELEASE | 5.1.14.RELEASE | [Release Note](https://github.com/Tencent/spring-cloud-tencent/releases/tag/1.5.4-Greenwich.SR6) |

## 组件兼容性
- Spring Boot 2.1.x
- JDK 8-12
