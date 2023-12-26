# 目录

- [功能简介](#功能简介)
- [使用方式](#使用方式)
- [输出样例](#输出样例)
  - [服务发现端点](#1-服务发现端点)
  - [动态配置端点](#2-动态配置端点)
  - [元数据端点](#3-元数据端点)
  - [服务限流端点](#4-服务限流端点)
  - [服务路由端点](#5-服务路由端点)


# 功能简介

服务端点功能自`1.6.0`版本开始提供，它基于 `spring-boot-actuator` 提供的标准接口进行实现，提供 `spring-cloud-tencent` 开发框架的服务治理相关信息的查询，开发者可以通过引入 `spring-boot-starter-actuator` 依赖以开启该功能。后面也会持续完善更多的信息提供。

> Notice:
> 由于部分服务治理信息数据比较敏感，因此可以借助 `spring-boot-starter-security` 提供访问权限控制的功能。

# 使用方式

1. 添加 actuator 依赖

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

2. 指定要暴露的端点
```yml
management:
  endpoints:
    web:
      exposure:
        include:
          - polaris-discovery
          - polaris-config
          - polaris-metadata
          - polaris-ratelimit
          - polaris-router
```

# 输出样例

## 1. 服务发现端点

- Request URL 样例

> http://127.0.0.1:8080/actuator/polaris-discovery/{serviceId}

- Response body 样例

```json
{
    "ServiceInstances": [
        {
            "instances": [
                {
                    "instanceLocalValue": {
                        "detectResult": null,
                        "statusDimensions": []
                    },
                    "namespace": "default",
                    "circuitBreakerStatus": null,
                    "metadata": {
                        "internal-ip": "127.0.0.1",
                        "internal-address": "127.0.0.1:8080",
                        "protocol": "http",
                        "region": "shanghai"
                    },
                    "weight": 100,
                    "campus": "",
                    "logicSet": "",
                    "statusDimensions": [],
                    "healthy": true,
                    "revision": "xxx",
                    "isolated": false,
                    "enableHealthCheck": true,
                    "detectResult": null,
                    "service": "DiscoveryCallerService",
                    "priority": 0,
                    "id": "xxx",
                    "protocol": "http",
                    "host": "127.0.0.1",
                    "port": 8080,
                    "region": "shanghai",
                    "version": "",
                    "zone": ""
                }
            ],
            "totalWeight": 100,
            "allInstances": [
                {
                    "instanceLocalValue": {
                        "detectResult": null,
                        "statusDimensions": []
                    },
                    "namespace": "default",
                    "circuitBreakerStatus": null,
                    "metadata": {
                        "internal-ip": "127.0.0.1",
                        "internal-address": "127.0.0.1:8080",
                        "protocol": "http",
                        "region": "shanghai"
                    },
                    "weight": 100,
                    "campus": "",
                    "logicSet": "",
                    "statusDimensions": [],
                    "healthy": true,
                    "revision": "xxx",
                    "isolated": false,
                    "enableHealthCheck": true,
                    "detectResult": null,
                    "service": "DiscoveryCallerService",
                    "priority": 0,
                    "id": "xxx",
                    "protocol": "http",
                    "host": "127.0.0.1",
                    "port": 8080,
                    "region": "shanghai",
                    "version": "",
                    "zone": ""
                }
            ],
            "namespace": "default",
            "metadata": {
                "internal-auto-created": "true"
            },
            "serviceKey": {
                "namespace": "default",
                "service": "DiscoveryCallerService"
            },
            "initialized": true,
            "revision": "xxx",
            "service": "DiscoveryCallerService"
        }
    ],
    "PolarisDiscoveryProperties": {
        "namespace": "default",
        "service": "DiscoveryCallerService",
        "token": null,
        "weight": 100,
        "version": null,
        "protocol": "http",
        "port": 8080,
        "enabled": true,
        "registerEnabled": true,
        "heartbeatEnabled": true,
        "healthCheckUrl": "/discovery/service/caller/healthCheck",
        "serviceListRefreshInterval": 60000
    }
}
```

## 2. 动态配置端点

- Request URL 样例

> http://127.0.0.1:8080/actuator/polaris-config

- Response body 样例

```json
{
    "PolarisPropertySource": [
        {
            "name": "default-polaris-config-example-config/application.properties",
            "source": {},
            "namespace": "default",
            "group": "polaris-config-example",
            "fileName": "config/application.properties",
            "propertySourceName": "default-polaris-config-example-config/application.properties",
            "propertyNames": []
        },
        {
            "name": "default-polaris-config-example-config/bootstrap.yml",
            "source": {},
            "namespace": "default",
            "group": "polaris-config-example",
            "fileName": "config/bootstrap.yml",
            "propertySourceName": "default-polaris-config-example-config/bootstrap.yml",
            "propertyNames": []
        },
        {
            "name": "default-polaris-config-example-bootstrap.properties",
            "source": {},
            "namespace": "default",
            "group": "polaris-config-example",
            "fileName": "bootstrap.properties",
            "propertySourceName": "default-polaris-config-example-bootstrap.properties",
            "propertyNames": []
        },
        {
            "name": "default-polaris-config-example-bootstrap.yml",
            "source": {},
            "namespace": "default",
            "group": "polaris-config-example",
            "fileName": "bootstrap.yml",
            "propertySourceName": "default-polaris-config-example-bootstrap.yml",
            "propertyNames": []
        },
        {
            "name": "default-polaris-config-example-application.yml",
            "source": {
                "teacher.age": "19",
                "teacher.name": "张三"
            },
            "namespace": "default",
            "group": "polaris-config-example",
            "fileName": "application.yml",
            "propertySourceName": "default-polaris-config-example-application.yml",
            "propertyNames": [
                "teacher.age",
                "teacher.name"
            ]
        },
        {
            "name": "default-polaris-config-example-application.properties",
            "source": {},
            "namespace": "default",
            "group": "polaris-config-example",
            "fileName": "application.properties",
            "propertySourceName": "default-polaris-config-example-application.properties",
            "propertyNames": []
        }
    ],
    "PolarisConfigProperties": {
        "enabled": true,
        "address": null,
        "port": 8093,
        "autoRefresh": true,
        "groups": [
            {
                "name": "polaris-config-example",
                "files": [
                    "config/application.properties",
                    "config/bootstrap.yml"
                ]
            }
        ]
    }
}
```

## 3. 元数据端点

- Request URL 样例

> http://127.0.0.1:8080/actuator/polaris-metadata

- Response body 样例

```json
{
    "zone": null,
    "Config": {
        "CUSTOM-METADATA-KEY-TRANSITIVE": "CUSTOM-VALUE-TRANSITIVE",
        "CUSTOM-METADATA-KEY-LOCAL": "CUSTOM-VALUE-LOCAL"
    },
    "campus": null,
    "ConfigTransitive": {
        "CUSTOM-METADATA-KEY-TRANSITIVE": "CUSTOM-VALUE-TRANSITIVE"
    },
    "MergeStatic": {
        "CUSTOM-METADATA-KEY-TRANSITIVE": "CUSTOM-VALUE-TRANSITIVE",
        "CUSTOM-METADATA-KEY-LOCAL": "CUSTOM-VALUE-LOCAL"
    },
    "CustomSPI": {},
    "Env": {},
    "region": null,
    "EnvTransitive": {}
}
```

## 4. 服务限流端点（1.7.0 版本开始提供）

- Request URL 样例

> http://127.0.0.1:8080/actuator/polaris-ratelimit

- Response body 样例

```json
{
    "rateLimitRules":[
        {
            "amounts":"[{maxAmount=4, validDuration=1s}]",
            "service":"RateLimitCalleeService",
            "disable":"false",
            "namespace":"default",
            "action":"UNIRATE",
            "ctime":"2022-06-14 14:32:57",
            "id":"947ba6c1cc6b43e0a35335ada3cf360c",
            "priority":"0",
            "type":"LOCAL",
            "mtime":"2022-07-14 15:42:17",
            "labels":"{*={type=REGEX, value=*}, method={type=REGEX, value=/business/info/*}}",
            "revision":"879b902e2144455aa5e11575cbda2883"
        }
    ],
    "service":"RateLimitCalleeService",
    "namespace":"default",
    "properties":{
        "rejectRequestTips":null,
        "rejectRequestTipsFilePath":"reject-tips.html",
        "rejectHttpCode":429,
        "maxQueuingTime":500
    }
}

```

## 5. 服务路由端点（1.7.0 版本开始提供）

- Request URL 样例

> http://127.0.0.1:8080/actuator/polaris-router/${被调端服务名}

````json
{
    "routerRules":[
        {
            "sources":[
                {
                    "metadata":"{${http.header.uid}={value=1000}}",
                    "service":"*",
                    "namespace":"*"
                }
            ],
            "destinations":[
                {
                    "isolate":"false",
                    "metadata":"{label={value=value1}}",
                    "service":"RouterCalleeService",
                    "namespace":"default",
                    "weight":"100",
                    "priority":"0"
                },
                {
                    "isolate":"true",
                    "metadata":"{dd={value=ddd}}",
                    "service":"RouterCalleeService",
                    "namespace":"default",
                    "weight":"100",
                    "priority":"0"
                }
            ]
        },
        {
            "sources":[
                {
                    "metadata":"{*={value=*}}",
                    "service":"*",
                    "namespace":"*"
                }
            ],
            "destinations":[
                {
                    "isolate":"false",
                    "metadata":"{q={value=q}}",
                    "service":"RouterCalleeService",
                    "namespace":"default",
                    "weight":"100",
                    "priority":"0"
                }
            ]
        }
    ]
}
````

## 6. 服务熔断端点（1.13.0 版本开始提供）

- Request URL 样例

> http://127.0.0.1:8080/actuator/polaris-circuit-breaker/${被调端服务名}
```json
{
    "circuitBreakerRules": [
        {
            "errorConditions": "[{inputType=RET_CODE, condition={value=502}}]",
            "ruleMatcher": "{source={service=QuickstartCallerService, namespace=default}, destination={service=QuickstartCalleeService, namespace=default}}",
            "triggerCondition": "[{triggerType=ERROR_RATE, errorCount=10, errorPercent=50, interval=5, minimumRequest=1}]",
            "level": "SERVICE",
            "fallbackConfig": "{enable=true, response={code=203, headers=[{key=name, value=skye}], body=熔断了}}",
            "mtime": "2023-12-26 16:17:54",
            "revision": "ad720faf304849b1ab8d27a11b2105dc",
            "faultDetectConfig": "{}",
            "recoverCondition": "{sleepWindow=60, consecutiveSuccess=3}",
            "enable": "true",
            "name": "quickstart-caller",
            "namespace": "default",
            "ctime": "2023-12-26 16:17:54",
            "id": "161dcae0c53f48be9832231ae3e022d4"
        }
    ],
    "service": "QuickstartCallerService",
    "namespace": "default"
}
```