<img src="https://github.com/Tencent/spring-cloud-tencent/raw/2021.0/doc/logo/rectangle-white.png" width="60%" height="60%"  alt="Spring-Cloud-Tencent-Logo"/>

---

## 介绍

Spring Cloud Tencent 是腾讯开源的一站式微服务解决方案。

Spring Cloud Tencent 实现了Spring Cloud 标准微服务 SPI，开发者可以基于 Spring Cloud Tencent 快速开发 Spring Cloud
云原生分布式应用。

Spring Cloud Tencent 的核心依托腾讯开源的一站式服务发现与治理平台 [PolarisMesh](https://polarismesh.cn/)
，实现各种分布式微服务场景。

- [北极星 Github 主页](https://github.com/polarismesh/polaris)
- [北极星主页](https://polarismesh.cn/)

Spring Cloud Tencent提供的能力包括但不限于：

<img width="1029" alt="image" src="https://user-images.githubusercontent.com/4991116/170412323-ecaf544c-1d7b-45db-9cf0-591544e50c64.png">

## 体验环境

- 管控台地址： http://119.91.66.223/
    - 账号：polaris
    - 密码：polaris
- 控制面地址： `grpc://119.91.66.223:8091`
- `spring-cloud-tencent-example` 下 example 地址都默认指向了体验服务地址（`grpc://119.91.66.223:8091`），如果您只是体验 Spring Cloud Tencent，可直接一键运行任何 example。

## 文档目录

- 项目介绍
  - [项目概览](https://github.com/Tencent/spring-cloud-tencent/wiki/%E9%A1%B9%E7%9B%AE%E6%A6%82%E8%A7%88)
  - [版本管理](https://github.com/Tencent/spring-cloud-tencent/wiki/Spring-Cloud-Tencent-%E7%89%88%E6%9C%AC%E7%AE%A1%E7%90%86)
  - [功能列表](https://github.com/Tencent/spring-cloud-tencent/wiki/功能列表)
- 使用指南
  - [纯小白10分钟快速入门](https://github.com/Tencent/spring-cloud-tencent/wiki/%E7%BA%AF%E5%B0%8F%E7%99%BD10%E5%88%86%E9%92%9F%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8)
  - [安装北极星服务端](https://github.com/Tencent/spring-cloud-tencent/wiki/%E5%AE%89%E8%A3%85%E5%8C%97%E6%9E%81%E6%98%9F%E6%9C%8D%E5%8A%A1%E7%AB%AF)
  - [服务注册与发现](https://github.com/Tencent/spring-cloud-tencent/wiki/Spring-Cloud-Tencent-Discovery-%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3)
    - [负载均衡](https://github.com/Tencent/spring-cloud-tencent/wiki/负载均衡)
  - [配置中心](https://github.com/Tencent/spring-cloud-tencent/wiki/配置中心)
    - [配置中心原理](https://github.com/Tencent/spring-cloud-tencent/wiki/配置中心原理)
  - [服务限流](https://github.com/Tencent/spring-cloud-tencent/wiki/Spring-Cloud-Tencent-Rate-Limit-%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3)
    - [匀速排队限流](https://github.com/Tencent/spring-cloud-tencent/wiki/匀速排队限流)
  - [服务熔断](https://github.com/Tencent/spring-cloud-tencent/wiki/Spring-Cloud-Tencent-Circuitbreaker-%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3)
    - [服务级熔断](https://github.com/Tencent/spring-cloud-tencent/wiki/%E6%9C%8D%E5%8A%A1%E7%BA%A7%E7%86%94%E6%96%AD)
    - [接口级熔断](https://github.com/Tencent/spring-cloud-tencent/wiki/%E6%8E%A5%E5%8F%A3%E7%BA%A7%E7%86%94%E6%96%AD)
    - [节点级熔断](https://github.com/Tencent/spring-cloud-tencent/wiki/%E8%8A%82%E7%82%B9%E7%BA%A7%E7%86%94%E6%96%AD)
  - [服务路由](https://github.com/Tencent/spring-cloud-tencent/wiki/Spring-Cloud-Tencent-Router-%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3)
    - [服务路由基础操作](https://github.com/Tencent/spring-cloud-tencent/wiki/%E6%9C%8D%E5%8A%A1%E8%B7%AF%E7%94%B1%E5%9F%BA%E7%A1%80%E6%93%8D%E4%BD%9C)
    - [元数据路由](https://github.com/Tencent/spring-cloud-tencent/wiki/%E6%9C%8D%E5%8A%A1%E8%B7%AF%E7%94%B1%E4%B9%8B%E5%85%83%E6%95%B0%E6%8D%AE%E8%B7%AF%E7%94%B1)
    - [就近路由](https://github.com/Tencent/spring-cloud-tencent/wiki/%E6%9C%8D%E5%8A%A1%E8%B7%AF%E7%94%B1%E4%B9%8B%E5%B0%B1%E8%BF%91%E8%B7%AF%E7%94%B1)
    - [规则路由](https://github.com/Tencent/spring-cloud-tencent/wiki/%E6%9C%8D%E5%8A%A1%E8%B7%AF%E7%94%B1%E4%B9%8B%E8%A7%84%E5%88%99%E8%B7%AF%E7%94%B1)
  - [RPC增强](https://github.com/Tencent/spring-cloud-tencent/wiki/RPC%E5%A2%9E%E5%BC%BA)
  - [元数据传递](https://github.com/Tencent/spring-cloud-tencent/wiki/Spring-Cloud-Tencent-Metadata-Transfer-%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97)
  - [场景化插件](https://github.com/Tencent/spring-cloud-tencent/wiki/场景化插件)
    - [测试环境路由](https://github.com/Tencent/spring-cloud-tencent/wiki/%E6%B5%8B%E8%AF%95%E7%8E%AF%E5%A2%83%E8%B7%AF%E7%94%B1)
    - [Spring Cloud Gateway 流量染色](https://github.com/Tencent/spring-cloud-tencent/wiki/Spring-Cloud-Gateway-%E6%B5%81%E9%87%8F%E6%9F%93%E8%89%B2)
    - [Prometheus Push Gateway](https://github.com/Tencent/spring-cloud-tencent/wiki/Prometheus-Push-Gateway-%E6%8F%92%E4%BB%B6)
    - [其他注册中心适配](https://github.com/Tencent/spring-cloud-tencent/wiki/其他注册中心适配)
  - [Actuator Endpoint 扩展](https://github.com/Tencent/spring-cloud-tencent/wiki/Actuator-Endpoint-%E6%89%A9%E5%B1%95)
  - [监控数据上报](https://github.com/Tencent/spring-cloud-tencent/wiki/%E7%9B%91%E6%8E%A7%E6%95%B0%E6%8D%AE%E4%B8%8A%E6%8A%A5)
  - SCT Agent 
    - [概述](https://github.com/Tencent/spring-cloud-tencent/wiki/SCT-Agent-%E6%A6%82%E8%BF%B0)
    - [服务注册与发现](https://github.com/Tencent/spring-cloud-tencent/wiki/SCT-Agent-%E6%9C%8D%E5%8A%A1%E6%B3%A8%E5%86%8C%E4%B8%8E%E5%8F%91%E7%8E%B0)
    - [服务限流](https://github.com/Tencent/spring-cloud-tencent/wiki/SCT-Agent-%E6%9C%8D%E5%8A%A1%E9%99%90%E6%B5%81)
    - [服务路由](https://github.com/Tencent/spring-cloud-tencent/wiki/SCT-Agent-%E6%9C%8D%E5%8A%A1%E8%B7%AF%E7%94%B1)
- 最佳实践
  - [多注册与多发现](https://github.com/Tencent/spring-cloud-tencent/wiki/Multi-registration-and-multi-discovery)
- 开发文档
  - [参与共建](https://github.com/Tencent/spring-cloud-tencent/wiki/参与共建)
- 学习资料
  - [B站 Spring Cloud Tencent 微服务系列教程 @北冥](https://www.bilibili.com/video/BV1re4y1Z7QT?share_source=copy_web)
  - [腾讯正式开源Spring Cloud Tencent，打造一站式微服务解决方案](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651119554&idx=2&sn=1293b3225a7f8908f8e30f85a08d9353&chksm=bdb927918aceae87706980d21874011de436522e91451e9ba00f6ea58115f7d1b27b0af0ab85&scene=27#wechat_redirect)
  - [如何解决 Spring Cloud 下测试环境路由问题](https://mp.weixin.qq.com/s/AViqUPlTyxcb8okDiDXHrQ)
