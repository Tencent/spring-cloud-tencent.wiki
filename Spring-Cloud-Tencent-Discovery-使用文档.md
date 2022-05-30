# 模块简介

服务注册发现模块是 Spring Cloud Tencent 最核心的模块之一，实现了标准的 Spring Cloud Discovery SPI 接口 （[PolarisDiscoveryClient.java](https://github.com/Tencent/spring-cloud-tencent/blob/main/spring-cloud-starter-tencent-polaris-discovery/src/main/java/com/tencent/cloud/polaris/discovery/PolarisDiscoveryClient.java)）。任何一个 Spring Cloud 标准应用都能快速平滑的使用 Spring Cloud Tencent Discovery。

Spring Cloud Tencent Discovery 背后对接的是社区流行的统一服务发现和治理平台 [Polaris](https://github.com/PolarisMesh/polaris) 


# 快速入门

本章节将介绍如何在 Spring Cloud 项目中使用 Spring Cloud Tencent Discovery 的功能。

完整 Example 代码请参考：[polaris-discovery-example](https://github.com/Tencent/spring-cloud-tencent/tree/main/spring-cloud-tencent-examples/polaris-discovery-example)

## 第一步：引入 Polaris 服务端

### 方式一：搭建本地北极星服务

搭建北极星服务请参考 [Polaris Getting Started](https://github.com/PolarisMesh/polaris#getting-started)

### 方式二：使用北极星开源提供的体验环境

- Console Address : http://14.116.241.63:8080/
  - Username: polaris
  - Password: polaris
- Server Address: `grpc://183.47.111.80:8091`

### 方式三：使用腾讯云北极星服务

腾讯云提供了免运维的北极星云服务，基于云服务可以快速开通生产级高可用北极星集群 [了解更多](https://cloud.tencent.com/product/tse)

## 第二步：引入 Spring Cloud Tencent Discovery 依赖

1. 参考 [Spring Cloud Tencent 版本管理](https://github.com/Tencent/spring-cloud-tencent/wiki/Spring-Cloud-Tencent-%E7%89%88%E6%9C%AC%E7%AE%A1%E7%90%86) 文档获取最新的版本号，引入 Spring Cloud Tencent Bom，例如：

```` XML
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.tencent.cloud</groupId>
            <artifactId>spring-cloud-tencent-dependencies</artifactId>
            <version>1.4.1-Hoxton.SR9</version>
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

## 第三步：增加 Spring Cloud Tencent Discovery Starter 的配置文件

1. 在您的 bootstrap.yml 配置文件中加入以下配置内容

```yaml
spring:
  application:
    name: ${application.name}
  cloud:
    polaris:
      address: grpc://${修改为第一步部署的 Polaris 服务地址}:8091
      namespace: default
```

## 第四步：启动应用
应用成功启动后，到 Polaris 控制台查看服务注册信息。如下图所示：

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
| spring.cloud.polaris.address                | 无                          | 是    | Polaris 后端地址               |
| spring.cloud.polaris.namespace                  | default                    | 否    | 服务所在的命名空间名称               |
| spring.cloud.polaris.service          | ${spring.application.name} | 否    | 服务名称                      |
| spring.cloud.polaris.local-ip-address           | 无                    | 否    | 注册的 IP 地址，默认情况下 Spring Boot 会自动获取 IP 地址无需指定 IP 地址，当需要自定义 IP 地址时才需要设置               |
| spring.cloud.polaris.discovery.enabled          | true                       | 否    | 是否开启服务发现               |
| spring.cloud.polaris.discovery.register          | true                       | 否    | 是否开启服务注册              |
| spring.cloud.polaris.discovery.instance-enabled | true                       | 否    | 当前微服务实例是否可以被访问            |
| spring.cloud.polaris.discovery.token            | 无                          | 否    | 鉴权 Token                   |
| spring.cloud.polaris.discovery.version          | null                       | 否    | 微服务版本                     |
| spring.cloud.polaris.discovery.protocol                   | null                       | 否    | 微服务协议类型                   |
| spring.cloud.polaris.discovery.weight                     | 100                        | 否    | 微服务权重                     |
|spring.cloud.polaris.discovery.service-list-refresh-interval| 60000                        | 否    | 服务列表刷新间隔（毫秒）                     |

