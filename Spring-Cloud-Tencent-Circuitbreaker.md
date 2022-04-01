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

本章节将介绍如何最简单地在 Spring Cloud 项目中使用 Polaris
CircuitBreaker 的功能。启动微服务之前，需要启动 Polaris，具体启动方式参考 [Polaris Getting Started](https://github.com/PolarisMesh/polaris#getting-started)。

1. 您可以在项目中加入```spring-cloud-starter-tencent-polaris-circuitbreaker```依赖即可使用故障熔断的特性。如 Maven 项目中，在 pom 中添加如下配置：

```XML
<dependency>
    <groupId>com.tencent.cloud</groupId>
    <artifactId>spring-cloud-starter-tencent-polaris-circuitbreaker</artifactId>
</dependency>
```

2. 更加详细的使用方法参考 [Polaris CircuitBreaker Example](https://github.com/Tencent/spring-cloud-tencent/wiki/circuitbreaker-example)。

## 配置列表

| 配置项Key                                       | 默认值                     |是否必填| 配置项说明                   |
| ----------------------------------------------- | -----------------------| --------- | ---------------------------- |
| spring.cloud.polaris.circuitbreaker.enabled    | true                      |否| 是否开启故障熔断   |

