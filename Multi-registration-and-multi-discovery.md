# 多注册与多发现

当使用者想要使用多个服务注册中心，或者是想从其他注册中心平滑迁移到 [Polaris](https://github.com/PolarisMesh/polaris) 时，必然存在单个服务进行多注册和多发现的场景。借助封装好 [polaris-java] 提供的多注册和多发现的功能，使用者可以轻松地实现该场景。

**注意：**目前仅支持 Polarisi 与 Consul 的多注册和多发现。

## 方案设计

为满足原有使用者平滑迁移的诉求，该方案将读取 Polaris 以外服务注册中心原本设定于 Spring Cloud 的主要配置，排除 Polaris 不兼容的功能配置。同时，所有的注册中心将默认使用心跳上报的方式进行健康检查，与 Polaris 相同。


## 使用方式

使用者只需依赖```spring-cloud-starter-tencent-polaris-discovery```模块，并配置包括Polaris在内的多个注册中心配置，即可实现多注册与多发现。其中，注意开启其他只注册配置中心的注册选项，例如：
```yml
spring:
  application:
    name: DiscoveryCalleeService
  cloud:
    polaris:
      address: grpc://127.0.0.1:8091
      discovery:
        ip-address: 127.0.0.1
    consul:
      port: 8500
      host: 127.0.0.1
      enabled: true
      discovery:
        register: true
        instance-id: ${spring.application.name}:${spring.cloud.client.ip-address}:${server.port}
        enabled: true
        service-name: ${spring.application.name}
        ip-address: localhost
        prefer-ip-address: true
```

## 配置项列表

### Consul 可生效的配置

| 配置项Key          | 默认值                      | 是否必填 | 配置项说明         |
|-------------------|----------------------------|------|---------------------|
| spring.cloud.consul.host             | 无     | 是    | Consul后端地址        |
| spring.cloud.consul.port             | 无     | 是    | Consul端口号          |
| spring.cloud.consul.enabled          | true   | 否    | 是否启用Consul        |
| spring.cloud.consul.discovery.enabled   | true   | 否    | 是否启用Consul服务发现        |
| spring.cloud.consul.discovery.register   | true   | 否    | 是否启用Consul服务注册        |
| spring.cloud.consul.discovery.service-name   | ${spring.application.name}   | 否    | 注册服务名        |
| spring.cloud.consul.discovery.instance-id   | 服务名-IP-端口号   | 否    | 注册实例ID       |
| spring.cloud.consul.discovery.prefer-ip-address   | false   | 否    | 是否使用自定义IP注册       |
| spring.cloud.consul.discovery.ip-address   | 无  | 否    | 自定义注册IP       |
