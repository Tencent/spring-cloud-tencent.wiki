# 模块简介

微服务调用中，常常需要在链路上传递一些元数据信息，典型的场景例如：tracer 上下文信息、服务路由的标签信息等。`Spring Cloud` 默认的服务调用组件无法做到传递元数据。
```Spring Cloud Tencent Metadata Transfer``` 扩展了 Feign 的能力，能够简单的集成链路元数据传递能力。

而有一些元数据只希望在当前节点使用，不希望被传递到链路上。

# 快速入门

元数据包括自定义元数据与系统元数据
  - 自定义元数据分为两类：
     - **不可传递元数据** ：元数据只会在当前链路节点使用到。
     - **传递元数据** ：元数据会顺着链路一直传递。
 - **系统元数据**：为 Spring Cloud Tencent 内置的元数据，包括自身的命名空间、服务名、被调接口、对端命名空间、对端服务名、对端接口等。该元数据不会被传递到下游服务。系统元数据将在 ServletFilter 或者 ReactiveFilter 中被初始化，即服务收到请求后，会在上下文初始化系统元数据。

## 静态打标
自定义元数据通过 `spring.cloud.tencent.metadata.content` 打标，需要被链路上传递的标签则需要在 `spring.cloud.tencent.metadata.transitive` 指定 Key。不在 `spring.cloud.tencent.metadata.transitive` 中的 Key 则不会被传递到链路上。

如下所示 `(a,1)`将会被传递到下游服务，而`(b,2)`不会被传递。

```yml
spring:
  cloud:
    tencent:
      metadata:
        content:
          a: 1
          b: 2
        transitive:
          - a
```

## 动态打标

除了通过配置文件的方式静态打标以外，也可以通过拦截器动态打标。实现方式为在拦截器中往请求里写入 Key 为 `SCT-CUSTOM-METADATA` 的 Header。`Spring-Cloud-Tencent-Metadata` 内置的拦截器会合并动态打标和静态打标的元数据，并通过请求 Header 传递到下游。

## 引入 `Spring Cloud Tencent Metadata Transfer` 依赖

使用元数据传递能力需要增加以下依赖

```xml
<!-- 引入 Bom -->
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

<!-- 引入依赖 -->
<dependency>
    <groupId>com.tencent.cloud</groupId>
    <artifactId>spring-cloud-starter-tencent-metadata-transfer</artifactId>
</dependency>
```


# 元数据 API

### 系统属性

> 一些常用的系统属性，包含于 `MetadataContext` 的静态变量中。

```
MetadataContext.LOCAL_NAMESPACE
MetadataContext.LOCAL_SERVICE
```

### 可传递的自定义 Metadata

- 获取上游传递的自定义 Metadata 的映射表

```
Map<String, String> customMetadataMap = MetadataContextHolder.get().getAllTransitiveCustomMetadata();
```

- 获取上游传递的自定义 Metadata 特定的 Key
```
String value = MetadataContextHolder.get().getTransitiveCustomMetadata(KEY);
```

- 新增 Metadata 自定义参数，新增的参数也会被传递到下游 
```
MetadataContextHolder.get().putTransitiveCustomMetadata(KEY, VALUE);
```

- 新增一批 Metadata 自定义参数，新增的参数也会被传递到下游  
```
MetadataContextHolder.get().putAllTransitiveCustomMetadata(ANOTHER_MAP);
```

### 系统 Metadata

> 系统 Metadata 只会在当前节点中使用，并不会传递到链路上

- 获取所有系统 Metadata 的映射表
```
Map<String, String> systemMetadataMap = MetadataContextHolder.get().getAllSystemMetadata();
```

- 获取特定 Key 的系统 Metadata
```
String value = MetadataContextHolder.get().getSystemMetadata(KEY);
```

- 新增单个系统 Metadata
```
MetadataContextHolder.get().putSystemMetadata(KEY, VALUE);
```

- 新增一批系统 Metadata
```
MetadataContextHolder.get().putAllSystemMetadata(ANOTHER_MAP);
```

- 系统 Metadata 内置的 Key 如下所示：
- PEER_NAMESPACE （对端 Namespace）
- PEER_SERVICE （对端服务）
- PEER_PATH （调用的 Path 信息）
