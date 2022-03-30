# Spring Cloud Tencent Metadata

## Module Introduction

The metadata management in Spring Cloud Tencent is divided into two parts: reading/writing and upstream/downstream transmission. The metadata reading/writing part is in the `spring-cloud-tencent-common` module.The upstream/downstream transfer of metadata is in the `spring-cloud-starter-tencent-metadata-transfer` module. 
Therefore, if you need to use metadata upstream/downstream transfer, you need to introduce the `spring-cloud-starter-tencent-metadata-transfer` module,
metadata read and write is introduced by default, because metadata is used by various modules of Spring Cloud Tencent.

## Detailed description

1. Metadata is stored in the context of `InheritableThreadLocal.class` implementation and can be shared by child threads.
2. Metadata includes custom metadata and system metadata.
3. Custom metadata.
- Custom metadata is divided into whether it can be passed or not. Users can set a list of metadata keys that can be passed in the configuration file, as shown below. `content` is the metadata Map that the application will read when it runs, and `transitive` is the list of metadata keys that the application will pass downstream. Therefore, `(a,1)` will be passed to the downstream service, but `(b,2)` will not be passed.
````yml
spring:
  cloud:
    tencent:
      metadata:
        content:
          a: 1
          b: 2
        transitive:
          - a
````
- The metadata passed to the downstream can be directly written in the Header by the user-defined interceptor, and the HTTP header key is `SCT-CUSTOM-METADATA`. Finally, the interceptor that comes with spring-cloud-tencent-metadata can combine the passable metadata and pass it to downstream microservices.

4. System metadata.
The system metadata is the metadata that Spring Cloud Tencent needs to use, including its own namespace, service name, called interface, peer namespace, peer service name, peer interface, etc. This metadata is not passed to downstream services. The system metadata will be initialized in the ServletFilter or ReactiveFilter, that is, after the service receives the request, it will initialize the system metadata in the context.

## Usage

### System variables.

> Some commonly used system properties are contained in the static variables of `MetadataContext`.

```
MetadataContext.LOCAL_NAMESPACE
MetadataContext.LOCAL_SERVICE
```

### Transitive Custom Metadata

> Transitive custom metadata can be transferred from caller to callee.

- Get all transitive custom metadata with read-only.
```
Map<String, String> customMetadataMap = MetadataContextHolder.get().getAllTransitiveCustomMetadata();
```

- Get transitive custom metadata with key.
```
String value = MetadataContextHolder.get().getTransitiveCustomMetadata(KEY);
```

- Put transitive custom metadata with key-value.
```
MetadataContextHolder.get().putTransitiveCustomMetadata(KEY, VALUE);
```

- Put transitive custom metadata with another map.
```
MetadataContextHolder.get().putAllTransitiveCustomMetadata(ANOTHER_MAP);
```

### System Metadata

> System metadata cannot be transferred.

- Get all system metadata with read-only.
```
Map<String, String> systemMetadataMap = MetadataContextHolder.get().getAllSystemMetadata();
```

- Get system metadata with key.
```
String value = MetadataContextHolder.get().getSystemMetadata(KEY);
```

- Put system metadata with key-value.
```
MetadataContextHolder.get().putSystemMetadata(KEY, VALUE);
```

- Put system metadata with another map.
```
MetadataContextHolder.get().putAllSystemMetadata(ANOTHER_MAP);
```

- Map key list:
- PEER_NAMESPACE
- PEER_SERVICE
- PEER_PATH
