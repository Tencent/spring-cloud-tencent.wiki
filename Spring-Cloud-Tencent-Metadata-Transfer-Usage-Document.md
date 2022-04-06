# Module introduction

In microservice invocation, it is often necessary to pass some metadata information on the link. Typical scenarios include tracer context information, service routing label information, etc. The default service invocation component of `Spring Cloud` cannot pass metadata.
```Spring Cloud Tencent Metadata Transfer``` extends Feign's capabilities and can easily integrate link metadata transfer capabilities.

And some metadata is only expected to be used at the current node and is not expected to be passed to the link.

# Quick start

Metadata includes custom metadata and system metadata
  - Custom metadata is divided into two categories:
     - **Non-transmittable metadata**: Metadata will only be used on the current link node.
     - **Pass Metadata** : Metadata will be passed along the link.
 - **System metadata**: It is the built-in metadata of Spring Cloud Tencent, including its own namespace, service name, called interface, peer namespace, peer service name, peer interface, etc. This metadata is not passed to downstream services. The system metadata will be initialized in the ServletFilter or ReactiveFilter, that is, after the service receives the request, it will initialize the system metadata in the context.

## Static marking
The custom metadata is marked with `spring.cloud.tencent.metadata.content`, and the tags that need to be passed on the link need to specify the Key in `spring.cloud.tencent.metadata.transitive`. Keys not in `spring.cloud.tencent.metadata.transitive` will not be passed to the link.

As shown below `(a,1)` will be passed to downstream services, while `(b,2)` will not be passed.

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

## Dynamic marking

In addition to static marking through configuration files, dynamic marking can also be achieved through interceptors. The implementation method is to write a Header whose Key is `SCT-CUSTOM-METADATA` into the request in the interceptor. The built-in interceptor of `Spring-Cloud-Tencent-Metadata` will combine the metadata of dynamic marking and static marking, and pass it downstream through the request header.

## Import `Spring Cloud Tencent Metadata Transfer` dependency

Using the metadata delivery capability requires adding the following dependencies

````xml
<!-- import Bom -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.tencent.cloud</groupId>
            <artifactId>spring-cloud-tencent-dependencies</artifactId>
            <version>1.2.0-Hoxton.SR9</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<!-- Import dependencies -->
<dependency>
    <groupId>com.tencent.cloud</groupId>
    <artifactId>spring-cloud-starter-tencent-metadata-transfer</artifactId>
</dependency>
````


# Metadata API

### System properties

> Some commonly used system properties are contained in the static variables of `MetadataContext`.

````
MetadataContext.LOCAL_NAMESPACE
MetadataContext.LOCAL_SERVICE
````

### Passable custom metadata

- Get the mapping table of custom Metadata passed upstream

````
Map<String, String> customMetadataMap = MetadataContextHolder.get().getAllTransitiveCustomMetadata();
````

- Get the custom Metadata-specific Key passed upstream
````
String value = MetadataContextHolder.get().getTransitiveCustomMetadata(KEY);
````

- Added Metadata custom parameters, the new parameters will also be passed to the downstream
````
MetadataContextHolder.get().putTransitiveCustomMetadata(KEY, VALUE);
````

- Added a batch of Metadata custom parameters, and the new parameters will also be passed to the downstream
````
MetadataContextHolder.get().putAllTransitiveCustomMetadata(ANOTHER_MAP);
````

### System Metadata

> System Metadata will only be used in the current node and will not be passed to the link

- Get the mapping table of all system Metadata
````
Map<String, String> systemMetadataMap = MetadataContextHolder.get().getAllSystemMetadata();
````

- Get system Metadata of a specific Key
````
String value = MetadataContextHolder.get().getSystemMetadata(KEY);
````

- Added single system Metadata
````
MetadataContextHolder.get().putSystemMetadata(KEY, VALUE);
````

- Added a batch of system Metadata
````
MetadataContextHolder.get().putAllSystemMetadata(ANOTHER_MAP);
````

- The built-in Keys in the system Metadata are as follows:
- PEER_NAMESPACE (peer Namespace)
- PEER_SERVICE (peer service)
- PEER_PATH (path information of the call)