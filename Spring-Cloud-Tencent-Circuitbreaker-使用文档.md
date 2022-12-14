# 目录

- [模块简介](#模块简介)
- [快速入门](#快速入门)
  - [第一步：引入 Polaris 服务端](#第一步引入-polaris-服务端)
  - [第二步：引入服务注册与发现和熔断依赖](#第二步引入服务注册与发现和熔断依赖)
  - [第三步：增加相关配置文件](#第三步增加相关配置文件)
  - [第四步：启动应用](#第四步启动应用)
  - [第五步：验证](#第五步验证)
- [拓展使用](#拓展使用)
  - [调整熔断参数配置](#调整熔断参数配置)
  - [配置列表](#配置列表)
  - [针对`Feign` & `RestTemplate` 请求异常时，依据Http状态码是否上报北极星的配置](#针对feign--resttemplate-请求异常时依据http状态码是否上报北极星的配置)

# 模块简介

故障实例熔断是常见的一种容错保护机制。故障实例熔断能实现主调方迅速自动屏蔽错误率高或故障的服务实例，并启动定时任务对熔断实例进行探活。在达到恢复条件后对其进行半开恢复。在半开恢复后，释放少量请求去进行真实业务探测。并根据真实业务探测结果去判断是否完全恢复正常。

如下图所示当被调端 `Instance3` 出现异常时，主调端会自动的把请求只打到 `Instance1`，`Instance2`，通过这种方式保证主调端能够正常的调用服务。

<img width="539" alt="image" src="https://user-images.githubusercontent.com/4991116/161234560-ad9fb472-29da-41ff-95fc-3c805cd86357.png">

## 熔断策略
- 故障比例熔断：当服务实例在上一个时间窗（默认1分钟）内，通过的请求量达到或超过最小请求阈值（默认10个），且错误率达到或超过故障比率阈值（默认`50%`），实例会进入隔离状态。故障比率的阈值范围是 `[0.0, 1.0]`，代表 `0% - 100%`。
- 连续故障熔断：当实例在上一个时间窗（默认1分钟）内，连续失败的请求数达到或者超过连续故障阈值（默认10个），实例会进入隔离状态。
- 熔断隔离时间：默认隔离`30s`，支持可配置。

Spring Cloud Tencent CircuitBreaker 结合 [Polaris](https://github.com/PolarisMesh/polaris) 的熔断能力提供了标准的熔断实现。

# 快速入门

本章节将介绍如何在 `Spring Cloud` 项目中使用 `Spring Cloud Tencent Circuitbreaker` 的功能。

完整 Example 代码请参考：[polaris-discovery-example](https://github.com/Tencent/spring-cloud-tencent/tree/main/spring-cloud-tencent-examples/polaris-circuitbreaker-example)

## 第一步：引入 Polaris 服务端

请参考 [安装北极星服务端](https://github.com/Tencent/spring-cloud-tencent/wiki/%E5%AE%89%E8%A3%85%E5%8C%97%E6%9E%81%E6%98%9F%E6%9C%8D%E5%8A%A1%E7%AB%AF)

## 第二步：引入服务注册与发现和熔断依赖

参考 [Spring Cloud Tencent 版本管理](https://github.com/Tencent/spring-cloud-tencent/wiki/Spring-Cloud-Tencent-%E7%89%88%E6%9C%AC%E7%AE%A1%E7%90%86) 文档获取最新的版本号，引入 `Spring Cloud Tencent Bom`。

>注意： Spring Cloud 、 Spring Boot 、 Spring Framework 之间有严格的版本对应关系，在 [Spring Cloud Tencent 版本管理](https://github.com/Tencent/spring-cloud-tencent/wiki/Spring-Cloud-Tencent-%E7%89%88%E6%9C%AC%E7%AE%A1%E7%90%86) 文档中有详细罗列版本兼容性关系。请您在引入 Spring Cloud Tencent 版本时，根据项目 Spring Boot 和 Spring Framework 的版本，选择合适的 Spring Cloud Tencent 版本。

例如：

```` XML
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.tencent.cloud</groupId>
            <artifactId>spring-cloud-tencent-dependencies</artifactId>
            <version>1.8.2-Hoxton.SR9</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
````

### 1. 主调方和被调方都引入服务注册与发现依赖

因为熔断能力依赖服务发现能力，所以需要主调方和被调方都引入服务注册与发现依赖。

#### 1.1 引入 Spring Cloud Tencent Discovery Starter

**方式一：只引入`spring-cloud-starter-tencent-polaris-discovery`**

```XML
<dependency>
    <groupId>com.tencent.cloud</groupId>
    <artifactId>spring-cloud-starter-tencent-polaris-discovery</artifactId>
</dependency>
```

**方式二：通过 `spring-cloud-starter-tencent-all` 引入 sct 所有 starters**

```XML
<dependency>
    <groupId>com.tencent.cloud</groupId>
    <artifactId>spring-cloud-starter-tencent-all</artifactId>
    <!-- 注意需要指定 type=pom-->
    <type>pom</type> 
</dependency>
```

如果使用 `Spring Cloud 2021` 版本，还需要添加如下依赖：

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-bootstrap</artifactId>
</dependency>
```

### 2. 主调方引入熔断依赖

**方式一：只引入 `spring-cloud-starter-tencent-polaris-circuitbreaker`**

```XML
<dependency>
    <groupId>com.tencent.cloud</groupId>
    <artifactId>spring-cloud-starter-tencent-polaris-circuitbreaker</artifactId>
</dependency>
```

**方式二：通过 `spring-cloud-starter-tencent-all` 引入 sct 所有 starters**

```XML
<dependency>
    <groupId>com.tencent.cloud</groupId>
    <artifactId>spring-cloud-starter-tencent-all</artifactId>
    <!-- 注意需要指定 type=pom-->
    <type>pom</type> 
</dependency>
```

## 第三步：增加相关配置文件

1. 在您的 `bootstrap.yml` 配置文件中加入以下配置内容

```yaml
spring:
  application:
    name: ${application.name}
  cloud:
    polaris:
      address: grpc://${修改为第一步部署的 Polaris 服务地址}:8091
      namespace: default
    loadbalancer:
      configurations: polaris # 2020.0.x SDK需要添加这个配置
```

## 第四步：启动应用
应用成功启动后，到 Polaris 控制台查看服务注册信息。如下图所示：

![image](https://user-images.githubusercontent.com/4991116/161026188-62cb1916-c071-4f0a-b7c7-f7f3b4baafdf.png)

## 第五步：验证

为了验证熔断能力，被调端至少启动两个实例。提供的 [polaris-circuitbreaker-example](https://github.com/Tencent/spring-cloud-tencent/tree/main/spring-cloud-tencent-examples/polaris-circuitbreaker-example) 中 ```example-b``` 模拟正常的服务，```example-b2``` 模拟异常的服务。

测试主调方向被调方发起服务调用，前几个请求会出现往有问题的服务发起调用，这时候会触发熔断，后面的请求都只会往正常的服务发起调用。

到此接入 `Spring Cloud Tencent Circuitbreaker` 即已完成。

# 拓展使用

## 调整熔断参数配置

Polaris 控制台提供了动态下发熔断配置的能力，如下图所示可以根据自身业务的实际场景调整参数。

![image](https://user-images.githubusercontent.com/4991116/161363924-49d8988b-cf25-485c-a5c4-075f1075f7d9.png)

> 注意：熔断规则需要配置在被调方的服务

## 配置列表

| 配置项Key                                       | 默认值                     |是否必填| 配置项说明                   |
| ----------------------------------------------- | -----------------------| --------- | ---------------------------- |
| spring.cloud.polaris.circuitbreaker.enabled    | true                      |否| 是否开启故障熔断   |

## 针对`Feign` & `RestTemplate` 请求异常时，依据Http状态码是否上报北极星的配置

默认配置下，仅 `5xx` 且不为 `500` 的状态码将会触发熔断。详细配置参考 [RPC增强自定义参数](https://github.com/Tencent/spring-cloud-tencent/wiki/RPC%E5%A2%9E%E5%BC%BA#%E8%87%AA%E5%AE%9A%E4%B9%89%E5%8F%82%E6%95%B0)中 `spring.cloud.tencent.rpc-enhancement.reporter` 开头的配置。
