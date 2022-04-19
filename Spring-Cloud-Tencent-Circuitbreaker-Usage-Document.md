# Module introduction

Fusing fault instances is a common fault-tolerant protection mechanism. The fault instance fuse can realize that the master dispatcher can quickly and automatically shield service instances with high error rate or failure, and start a scheduled task to detect the fuse instance. It is half-open for recovery after the recovery condition is reached. After half-open recovery, a small number of requests are released for real business detection. And according to the real business detection results to determine whether it is completely back to normal.

As shown in the figure below, when an exception occurs in Instance3 of the called end, the calling end will automatically send the request only to Instance1 and Instance2. In this way, the calling end can call the service normally.

<img width="539" alt="image" src="https://user-images.githubusercontent.com/4991116/161234560-ad9fb472-29da-41ff-95fc-3c805cd86357.png">

## circuit breaker strategy
- Failure proportional fuse: When the service instance is in the last time window (default 1 minute), the number of passed requests reaches or exceeds the minimum request threshold (default 10), and the error rate reaches or exceeds the failure ratio threshold (default 50%) , the instance enters the isolated state. The threshold range for failure ratio is [0.0, 1.0], representing 0% - 100%.
- Continuous fault fuse: When the number of consecutive failed requests within the last time window (default 1 minute) reaches or exceeds the continuous fault threshold (default 10), the instance enters the isolated state.
- Fusing isolation time: The default isolation time is 30s, support is configurable.

Spring Cloud Tencent CircuitBreaker provides a standard circuit breaker implementation in combination with the circuit breaker capability of [Polaris](https://github.com/PolarisMesh/polaris).

# Quick start

This chapter will introduce how to use the functions of Spring Cloud Tencent Circuitbreaker in Spring Cloud projects.

For the complete example code, please refer to: [polaris-discovery-example](https://github.com/Tencent/spring-cloud-tencent/tree/main/spring-cloud-tencent-examples/polaris-circuitbreaker-example)

## Step 1: Prepare the Polaris server

To build Polaris service, please refer to [Polaris Getting Started](https://github.com/PolarisMesh/polaris#getting-started)

> Tencent Cloud provides an O&M-free Polaris cloud service. Based on the cloud service, a production-level high-availability Polaris cluster can be quickly opened [click to learn more](https://console.cloud.tencent.com/tse/zookeeper?rid=5)

## Step 2: Introduce Spring Cloud Tencent Discovery and Spring Cloud Tencent Circuitbreaker dependencies

Refer to [Spring Cloud Tencent Version Management](https://github.com/Tencent/spring-cloud-tencent/wiki/Spring-Cloud-Tencent-Version-Management) document to get the latest version number and introduce Spring Cloud Tencent Bom, for example:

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

### 1. Both the caller and the callee introduce Spring Cloud Tencent Discovery dependencies

Because the circuit breaking capability depends on the service discovery capability, both the caller and the callee need to introduce Spring Cloud Tencent Discovery dependencies.

#### 1.1 Introducing Spring Cloud Tencent Discovery Starter

````XML
<dependency>
    <groupId>com.tencent.cloud</groupId>
    <artifactId>spring-cloud-starter-tencent-polaris-discovery</artifactId>
</dependency>
````

### 2. The caller introduces Spring Cloud Tencent Circuitbreaker dependency

````XML
<dependency>
    <groupId>com.tencent.cloud</groupId>
    <artifactId>spring-cloud-starter-tencent-circuitbreaker-discovery</artifactId>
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

## Step 5: Verify

In order to verify the fusing capability, at least two instances are started on the called end. In the [polaris-circuitbreaker-example](https://github.com/Tencent/spring-cloud-tencent/tree/main/spring-cloud-tencent-examples/polaris-circuitbreaker-example) ```example-b``` simulates a normal service, ```example-b2``` simulates an abnormal service.

The test caller initiates a service call in the direction of the callee. The first few requests will initiate a call to the service in question. At this time, a circuit breaker will be triggered, and subsequent requests will only initiate a call to the normal service.

Access to Spring Cloud Tencent Circuitbreaker here is complete.

# Adjust the fuse parameter configuration

The Polaris console provides the ability to dynamically deliver fuse configuration. As shown in the figure below, you can adjust the parameters according to the actual scenario of your own business.

![image](https://user-images.githubusercontent.com/4991116/161363924-49d8988b-cf25-485c-a5c4-075f1075f7d9.png)

> Note: The circuit breaker rule needs to be configured in the called service

# config list

| Configuration item Key | Default value | Required | Configuration item description |
| --------------------------------------------------------- | -----------------------| --------- | ------------------------------ |
| spring.cloud.polaris.circuitbreaker.enabled | true | no | whether to enable fault breaker |