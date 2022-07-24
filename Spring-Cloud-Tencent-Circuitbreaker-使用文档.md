# 模块简介

故障实例熔断是常见的一种容错保护机制。故障实例熔断能实现主调方迅速自动屏蔽错误率高或故障的服务实例，并启动定时任务对熔断实例进行探活。在达到恢复条件后对其进行半开恢复。在半开恢复后，释放少量请求去进行真实业务探测。并根据真实业务探测结果去判断是否完全恢复正常。

如下图所示当被调端 Instance3 出现异常时，主调端会自动的把请求只打到 Instance1，Instance2，通过这种方式保证主调端能够正常的调用服务。

<img width="539" alt="image" src="https://user-images.githubusercontent.com/4991116/161234560-ad9fb472-29da-41ff-95fc-3c805cd86357.png">

## 熔断策略
- 故障比例熔断：当服务实例在上一个时间窗（默认1分钟）内，通过的请求量达到或超过最小请求阈值（默认10个），且错误率达到或超过故障比率阈值（默认50%），实例会进入隔离状态。故障比率的阈值范围是 [0.0, 1.0]，代表 0% - 100%。
- 连续故障熔断：当实例在上一个时间窗（默认1分钟）内，连续失败的请求数达到或者超过连续故障阈值（默认10个），实例会进入隔离状态。
- 熔断隔离时间：默认隔离30s，支持可配置。

Spring Cloud Tencent CircuitBreaker 结合 [Polaris](https://github.com/PolarisMesh/polaris) 的熔断能力提供了标准的熔断实现。

# 快速入门

本章节将介绍如何在 Spring Cloud 项目中使用 Spring Cloud Tencent Circuitbreaker 的功能。

完整 Example 代码请参考：[polaris-discovery-example](https://github.com/Tencent/spring-cloud-tencent/tree/main/spring-cloud-tencent-examples/polaris-circuitbreaker-example)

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

## 第二步：引入 Spring Cloud Tencent Discovery 和 Spring Cloud Tencent Circuitbreaker 依赖

参考 [Spring Cloud Tencent 版本管理](https://github.com/Tencent/spring-cloud-tencent/wiki/Spring-Cloud-Tencent-%E7%89%88%E6%9C%AC%E7%AE%A1%E7%90%86) 文档获取最新的版本号，引入 Spring Cloud Tencent Bom，例如：

```` XML
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.tencent.cloud</groupId>
            <artifactId>spring-cloud-tencent-dependencies</artifactId>
            <version>1.5.0-Hoxton.SR9</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
````

### 1. 主调方和被调方都引入 Spring Cloud Tencent Discovery 依赖

因为熔断能力依赖服务发现能力，所以需要主调方和被调方都引入 Spring Cloud Tencent Discovery 依赖。

#### 1.1 引入 Spring Cloud Tencent Discovery Starter

```XML
<dependency>
    <groupId>com.tencent.cloud</groupId>
    <artifactId>spring-cloud-starter-tencent-polaris-discovery</artifactId>
</dependency>
```

### 2. 主调方引入 Spring Cloud Tencent Circuitbreaker 依赖

```XML
<dependency>
    <groupId>com.tencent.cloud</groupId>
    <artifactId>spring-cloud-starter-tencent-polaris-circuitbreaker</artifactId>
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
    loadbalancer:
      configurations: polaris # 2020.0.x SDK需要添加这个配置
```

## 第四步：启动应用
应用成功启动后，到 Polaris 控制台查看服务注册信息。如下图所示：

![image](https://user-images.githubusercontent.com/4991116/161026188-62cb1916-c071-4f0a-b7c7-f7f3b4baafdf.png)

## 第五步：验证

为了验证熔断能力，被调端至少启动两个实例。提供的 [polaris-circuitbreaker-example](https://github.com/Tencent/spring-cloud-tencent/tree/main/spring-cloud-tencent-examples/polaris-circuitbreaker-example) 中 ```example-b``` 模拟正常的服务，```example-b2``` 模拟异常的服务。

测试主调方向被调方发起服务调用，前几个请求会出现往有问题的服务发起调用，这时候会触发熔断，后面的请求都只会往正常的服务发起调用。

到此接入 Spring Cloud Tencent Circuitbreaker 即已完成。

# 调整熔断参数配置

Polaris 控制台提供了动态下发熔断配置的能力，如下图所示可以根据自身业务的实际场景调整参数。

![image](https://user-images.githubusercontent.com/4991116/161363924-49d8988b-cf25-485c-a5c4-075f1075f7d9.png)

> 注意：熔断规则需要配置在被调方的服务

# 配置列表

| 配置项Key                                       | 默认值                     |是否必填| 配置项说明                   |
| ----------------------------------------------- | -----------------------| --------- | ---------------------------- |
| spring.cloud.polaris.circuitbreaker.enabled    | true                      |否| 是否开启故障熔断   |

# 针对`Feign` & `RestTemplate` 请求异常时，依据Http状态码是否上报北极星的配置

| 配置项Key                                       | 默认值                     |是否必填| 配置项说明                   |
| ----------------------------------------------- | -----------------------| --------- | ---------------------------- |
| spring.cloud.tencent.rpc-enhancement.enabled    | true                      |否| 是否开启故障熔断   |
| spring.cloud.tencent.rpc-enhancement.ignore-internal-server-error    | true                      |否| 是否忽略 http 500 状态码   |
| spring.cloud.tencent.rpc-enhancement.series    | server_error                      |否| Http状态码场景枚举，取值范围：INFORMATIONAL, SUCCESSFUL, REDIRECTION, CLIENT_ERROR, SERVER_ERROR   |
| spring.cloud.tencent.rpc-enhancement.statuses    | 空                      |否| 自定义需要进入熔断上报的状态码列表   |
