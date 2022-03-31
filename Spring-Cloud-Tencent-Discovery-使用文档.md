# 模块简介

服务注册发现模块是 Spring Cloud Tencent 最核心的模块之一，实现了标准的 Spring Cloud Discovery SPI 接口。任何一个 Spring Cloud 标准应用都能快速平滑的使用 Spring Cloud Tencent Discovery。

Spring Cloud Tencent Discovery 背后对接的是社区流行的统一服务发现和治理平台 [Polaris](https://github.com/PolarisMesh/polaris) .


# 功能介绍

## 服务注册与发现

实现 Spring Cloud 定义的标准服务注册和发现接口。

## 负载均衡

负载均衡支持从满足本次转发要求的服务实例集中， 通过一定的均衡策略，选取一个实例返回给主调方，供主调方进行服务请求发送。负载均衡规则包括权重随机策略、权重响应时间策略和一致性哈希算法。

Spring Cloud Tencent 的负载均衡实现通过对接 Spring Cloud Netflix Ribbon 或者 Spring Cloud LoadBalance 实现。

## 快速入门

本章节将介绍如何在 Spring Cloud 项目中使用 Spring Cloud Tencent Discovery 的功能。

完整 Example 代码请参考：[polaris-discovery-example](https://github.com/Tencent/spring-cloud-tencent/tree/main/spring-cloud-tencent-examples/polaris-discovery-example)

### 第一步：准备 Polaris 服务端

本地部署请参考 [Polaris Getting Started](https://github.com/PolarisMesh/polaris#getting-started)。

### 第二步：引入 Spring Cloud Tencent Discovery 依赖

1. 参考 [Spring Cloud Tencent 版本管理](https://github.com/Tencent/spring-cloud-tencent/wiki/Spring-Cloud-Tencent-%E7%89%88%E6%9C%AC%E7%AE%A1%E7%90%86) 文档获取最新的版本号，引入 Spring Cloud Tencent Bom，例如：

```` XML
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.tencent.cloud</groupId>
            <artifactId>spring-cloud-tencent-dependencies</artifactId>
            <version>1.2.0-Hoxton.SR9</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
````

2. 引入 Spring Cloud Tencent Discovery Starter


```XML
<dependency>
    <groupId>com.tencent.cloud</groupId>
    <artifactId>spring-cloud-starter-tencent-polaris-discovery</artifactId>
</dependency>
```

### 第三步：增加 Spring Cloud Tencent Discovery Starter 的配置文件

1. 在您的 bootstrap.yml 配置文件中加入以下配置内容

```yaml
spring:
  application:
    name: ${application.name}
  cloud:
    polaris:
      address: grpc://${修改为第一步部署的 Polaris 服务地址}:8091
```

2. 如果您部署的是单机版 Polaris，您需要在项目中添加如下 Polaris 配置文件（../resources/polaris.yml）：

```yaml
global:
  system:
    discoverCluster:
      sameAsBuiltin: true
    healthCheckCluster:
      sameAsBuiltin: true
```

### 第四步：启动项目
项目成功启动后，到 Polaris 控制台查看服务注册信息。如下图所示：

![image](https://user-images.githubusercontent.com/4991116/161026188-62cb1916-c071-4f0a-b7c7-f7f3b4baafdf.png)


到此接入 Spring Cloud Tencent Discovery 即已完成。

# 拓展使用

## 控制台调整实例的权重、下线实现等操作

如下图所示，可以在控制台上对实例进行一系列管控操作，例如隔离实例，调整实例权重等。

![image](https://user-images.githubusercontent.com/4991116/161026971-f57814fc-6e26-47ad-aa6d-16ff1e8d57ad.png)

## 自定义参数

除了控制台页面可以调整参数以外，Spring Cloud Tencent Discovery 提供了很多自定义参数满足各类场景。以权重随机策略为例，您可以在项目里的 bootstrap.yml 配置文件里配置 ```spring.cloud.polaris.weight``` 既可以调整权重值（默认为 100）。

**完整的的配置列表如下**

| 配置项Key                                          | 默认值                        | 是否必填 | 配置项说明                     |
|-------------------------------------------------|----------------------------|------|---------------------------|
| spring.cloud.polaris.server-addr                | 无                          | 是    | Polaris 后端地址               |
| spring.cloud.polaris.namespace                  | default                    | 否    | 服务所在的命名空间名称               |
| spring.cloud.polaris.local-ip-address           | 无                    | 否    | 注册的 IP 地址，默认情况下 Spring Boot 会自动获取 IP 地址无需指定 IP 地址，当需要自定义 IP 地址时才需要设置               |
| spring.cloud.polaris.discovery.service          | ${spring.application.name} | 否    | 服务名称                      |
| spring.cloud.polaris.discovery.enabled          | true                       | 否    | 是否开启服务注册与发现               |
| spring.cloud.polaris.discovery.instance-enabled | true                       | 否    | 当前微服务实例是否可以被访问            |
| spring.cloud.polaris.discovery.token            | 无                          | 否    | 鉴权 Token                   |
| spring.cloud.polaris.discovery.version          | null                       | 否    | 微服务版本                     |
| spring.cloud.polaris.protocol                   | null                       | 否    | 微服务协议类型                   |
| spring.cloud.polaris.weight                     | 100                        | 否    | 微服务权重                     |
| spring.cloud.loadbalancer.polaris.enabled       | true                       | 否    | 是否开启负载均衡                  |
| spring.cloud.loadbalancer.polaris.strategy      | weighted_random            | 否    | 负载均衡策略                    |

