# Module introduction

The service registration discovery module is one of the core modules of Spring Cloud Tencent, which implements the standard Spring Cloud Discovery SPI interface ([PolarisDiscoveryClient.java](https://github.com/Tencent/spring-cloud-tencent/blob/main/spring-cloud-starter-tencent-polaris-discovery/src/main/java/com/tencent/cloud/polaris/discovery/PolarisDiscoveryClient.java)). Any Spring Cloud standard application can use Spring Cloud Tencent Discovery quickly and smoothly.

Behind Spring Cloud Tencent Discovery is the community-popular unified service discovery and governance platform [Polaris](https://github.com/PolarisMesh/polaris)


# Quick start

This chapter will introduce how to use the features of Spring Cloud Tencent Discovery in Spring Cloud projects.

For the complete example code, please refer to: [polaris-discovery-example](https://github.com/Tencent/spring-cloud-tencent/tree/main/spring-cloud-tencent-examples/polaris-discovery-example)

## Step 1: Prepare the Polaris server

To build Polaris service, please refer to [Polaris Getting Started](https://github.com/PolarisMesh/polaris#getting-started)

> Tencent Cloud provides an O&M-free Polaris cloud service. Based on the cloud service, a production-level high-availability Polaris cluster can be quickly opened [Learn more](https://cloud.tencent.com/product/tse)
## Step 2: Introduce Spring Cloud Tencent Discovery dependencies

1. Refer to [Spring Cloud Tencent Version Management](https://github.com/Tencent/spring-cloud-tencent/wiki/Spring-Cloud-Tencent-Version-Management) document to get the latest version number and introduce Spring Cloud Tencent Bom, for example:

```` XML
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
````

2. Introduce Spring Cloud Tencent Discovery Starter


````XML
<dependency>
    <groupId>com.tencent.cloud</groupId>
    <artifactId>spring-cloud-starter-tencent-polaris-discovery</artifactId>
</dependency>
````

## Step 3: Add the configuration file of Spring Cloud Tencent Discovery Starter

1. Add the following configuration to your bootstrap.yml configuration file

````yaml
spring:
  application:
    name: ${application.name}
  cloud:
    polaris:
      address: grpc://${modified to the Polaris service address deployed in the first step}:8091
      namespace: default
````

## Step 4: Launch the application
After the app starts successfully, go to the Polaris console to view the service registration information. As shown below:

![image](https://user-images.githubusercontent.com/4991116/161026188-62cb1916-c071-4f0a-b7c7-f7f3b4baafdf.png)


Access to Spring Cloud Tencent Discovery here is complete.

# Extend usage

## The console adjusts the instance's weight, offline implementation, etc.

As shown in the figure below, you can perform a series of management and control operations on the instance on the console, such as isolating the instance and adjusting the instance weight.

![image](https://user-images.githubusercontent.com/4991116/161026971-f57814fc-6e26-47ad-aa6d-16ff1e8d57ad.png)

## custom parameters

In addition to the parameters that can be adjusted on the console page, Spring Cloud Tencent Discovery provides many custom parameters to meet various scenarios. Taking the weight random strategy as an example, you can configure ```spring.cloud.polaris.weight``` in the bootstrap.yml configuration file in the project to adjust the weight value (the default is 100).

**The complete configuration list is below**

| Configuration item Key | Default value | Required or not | Configuration item description |
|------------------------------------------------- |----------------------------|------|---------------------------|
| spring.cloud.polaris.address | none | yes | Polaris backend address |
| spring.cloud.polaris.namespace | default | no | namespace name where the service is located |
| spring.cloud.polaris.service | ${spring.application.name} | no | service name |
| spring.cloud.polaris.local-ip-address | None | No | The registered IP address. By default, Spring Boot will automatically obtain the IP address without specifying the IP address. It only needs to be set when a custom IP address is required |
| spring.cloud.polaris.discovery.enabled | true | no | whether to enable service discovery |
| spring.cloud.polaris.discovery.register | true | no | whether to enable service registration |
| spring.cloud.polaris.discovery.instance-enabled | true | no | Is the current microservice instance accessible |
| spring.cloud.polaris.discovery.token | None | No | Authentication Token |
| spring.cloud.polaris.discovery.version | null | no | microservice version |
| spring.cloud.polaris.discovery.protocol | null | no | microservice protocol type |
| spring.cloud.polaris.discovery.weight | 100 | no | microservice weight |
|spring.cloud.polaris.discovery.service-list-refresh-interval| 60000                        | no    | Millis interval of refresh of service info list.                  |