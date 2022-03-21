# Spring Cloud Tencent

## 介绍
Spring Cloud Tencent 是腾讯内部长期实践沉淀的微服务解决方案整合 Spring Cloud 生态的产物。例如结合[北极星](https://github.com/polarismesh)提供一整套统一服务发现和服务治理能力。基于 Spring Cloud 框架的开发者可以使用 Spring Cloud Tencent 套件快速进行分布式应用的开发。

## 主要功能

* **服务注册与发现**：基于 Spring Cloud Common 的标准进行微服务的注册与发现。
* **服务路由与负载均衡**：基于 Ribbon 的接口标准，提供场景更丰富的动态路由以及负载均衡的能力。
* **故障节点熔断**：提供故障节点的熔断剔除以及主/被动探测恢复的能力，保证分布式服务的可靠性。
* **服务限流**：支持微服务被调接入层和网关主动调用的限流功能，保证后台微服务稳定性，可通过控制台动态配置规则，及查看流量监控数据。
* **元数据传递**: 支持网关及微服务应用之间的自定义元数据传递。

# 目录

- 使用文档
  - [引入依赖](https://github.com/Tencent/spring-cloud-tencent/wiki/dependency-management)
  - [使用服务注册与发现](https://github.com/Tencent/spring-cloud-tencent/wiki/spring-cloud-tencent-polaris-discovery)
  - [使用服务限流](https://github.com/Tencent/spring-cloud-tencent/wiki/spring-cloud-tencent-polaris-ratelimit)
  - [使用服务熔断](https://github.com/Tencent/spring-cloud-tencent/wiki/spring-cloud-tencent-polaris-circuitbreaker)
  - [使用元数据传递](https://github.com/Tencent/spring-cloud-tencent/wiki/spring-cloud-tencent-metadata)

- 示例代码
  - [快速入门示例](https://github.com/Tencent/spring-cloud-tencent/wiki/quick-start-example)
  - [服务限流示例](https://github.com/Tencent/spring-cloud-tencent/wiki/ratelimit-example)
  - [服务熔断示例](https://github.com/Tencent/spring-cloud-tencent/wiki/circuitbreaker-example)
  - [网关示例](https://github.com/Tencent/spring-cloud-tencent/wiki/gateway-example)

- 最佳实践
  - [多注册与多发现](https://github.com/Tencent/spring-cloud-tencent/wiki/Multi-registration-and-multi-discovery)
