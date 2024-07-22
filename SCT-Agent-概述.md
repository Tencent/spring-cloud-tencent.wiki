## 功能概述

```SpringCloudTencent```支持javaagent的方式进行接入。对于SpringCloud应用（原生SpringCloud应用或者其他SpringCloud扩展的应用），可以不用对应用代码及依赖进行任何变更的情况下，只需要在应用启动时，添加-javaagent的JVM参数，即可使用SpringCloudTencent的功能。


## Spring Cloud各版本及功能在javaagent上的支持情况

|  功能大类       |     功能项       | Spring Cloud 2023 | Spring Cloud 2022 | Spring Cloud Hoxton | 
|    -------     |-------          |-------            |-------            |-------              |          
|   基础功能      | 虚拟机注入       | 支持               | 支持               |  支持               |  
|                | 容器化注入       | 支持               | 支持               |  支持                |
|                | JDK版本支持       | JDK17               | JDK17               |  JDK8                |
|  注册中心       | 服务注册         | 支持               | 支持               |  支持              |  
|                | 服务发现         | 支持               | 支持               |  支持              |
|                | 无损上下线       | 支持             | 支持              |  支持               |  
|  流量调度       | 全链路灰度       | 支持            | 支持              |  支持              | 
|                | 就近路由         | 支持             | 支持              |  支持             | 
|                | 自定义路由       | 支持               | 支持               |  支持              | 
|                | 服务限流         | 不支持               | 支持               |  支持              |
|  故障容错       | 故障熔断         | 不支持               | 支持               |  支持              | 
|                | 主动探测         | 不支持               | 支持               |  支持             |   
|  配置管理       | 配置订阅         | 不支持              | 不支持              |  支持              | 


不在上面列出来Spring Cloud版本，都暂未支持JavaAgent接入



