# Spring Cloud Tencent Metadata

## 模块简介

Spring Cloud Tencent中元数据管理分为读写与上下游传递两部分，其中元数据读写部分处在`spring-cloud-tencent-common`模块，
而元数据上下游传递处在`spring-cloud-starter-tencent-metadata-transfer`模块。因此，如果需要使用元数据上下游传递时，需要引入`spring-cloud-starter-tencent-metadata-transfer`模块，
而元数据读写是默认引入的，因为元数据被Spring Cloud Tencent各个模块使用。

## 详细说明

1. 元数据保存于`InheritableThreadLocal.class`实现的上下文中，可被子线程共享。
2. 元数据包括自定义元数据与系统元数据。
3. 自定义元数据。
- 自定义元数据分为否可传递，使用者可以在配置文件中设置可以被传递的元数据Key列表，如下所示。`content`为该应用运行时会读取的元数据Map，而`transitive`为该应用将要向下游传递的元数据Key列表。因此，`(a,1)`将会被传递到下游服务，而`(b,2)`不会被传递。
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
- 向下游传递的元数据可以由用户自定义interceptor直接写在Header内，Key为`SCT-CUSTOM-METADATA`，最后由spring-cloud-tencent-metadata自带的interceptor合并可传递元数据，传到下游微服务中。

4. 系统元数据。
系统元数据为Spring Cloud Tencent自身需要使用的元数据，包括自身的命名空间、服务名、被调接口、对端命名空间、对端服务名、对端接口等。该元数据不会被传递到下游服务。系统元数据将在ServletFilter或者ReactiveFilter中被初始化，即服务收到请求后，会在上下文初始化系统元数据。

## 使用方式

### 系统属性

> 一些常用的系统属性，包含于`MetadataContext`的静态变量中。

```
MetadataContext.LOCAL_NAMESPACE
MetadataContext.LOCAL_SERVICE
```

### 可传递的自定义 metadata

> 可以从主调方传递给被调方的 metadata

- 获取只读的所有可传递的自定义 metadata 的映射表
```
Map<String, String> customMetadataMap = MetadataContextHolder.get().getAllTransitiveCustomMetadata();
```

- 根据 key 获取可传递的自定义 metadata
```
String value = MetadataContextHolder.get().getTransitiveCustomMetadata(KEY);
```

- 以key-value形式保存可传递的自定义 metadata
```
MetadataContextHolder.get().putTransitiveCustomMetadata(KEY, VALUE);
```

- 从一个 map 中读取并保存到可传递的自定义 metadata 映射表中
```
MetadataContextHolder.get().putAllTransitiveCustomMetadata(ANOTHER_MAP);
```

### 系统 metadata

> 系统 metadata 不可被传递。

- 获取只读的所有系统 metadata 的映射表
```
Map<String, String> systemMetadataMap = MetadataContextHolder.get().getAllSystemMetadata();
```

- 根据key获取系统 metadata
```
String value = MetadataContextHolder.get().getSystemMetadata(KEY);
```

- 以 key-value 形式保存系统 metadata
```
MetadataContextHolder.get().putSystemMetadata(KEY, VALUE);
```

- 从一个映射表中读取并保存到系统 metadata 映射表中
```
MetadataContextHolder.get().putAllSystemMetadata(ANOTHER_MAP);
```

- 系统 metadata 映射表的 key 如下所示：
- PEER_NAMESPACE
- PEER_SERVICE
- PEER_PATH
