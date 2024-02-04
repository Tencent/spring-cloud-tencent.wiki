## 功能概述

```SpringCloudTecent```支持javaagent的方式进行接入。对于SpringCloud应用（原生SpringCloud应用或者其他SpringCloud扩展的应用），可以不用对应用代码及依赖进行任何变更的情况下，只需要在应用启动时，添加-javaagent的JVM参数，即可使用SpringCloudTencent的功能。


## Spring Cloud各版本及功能在javaagent上的支持计划

|  功能大类       |     功能项       | Spring Cloud 2021 | Spring Cloud 2020 | Spring Cloud Hoxton |
|    -------     |-------          |-------            |-------            |-------              |
| javaagent注入   | 虚拟机注入       | 支持               |            支持    |  支持               |
|                | 容器化注入       | 支持               |            支持    |  支持               |
|  注册中心       | 单元格5 | 单元格6 |
|  服务治理       | 单元格5 | 单元格6 |
|  配置中心       | 单元格5 | 单元格6 |

## JDK支持计划

