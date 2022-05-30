# Module introduction

Service throttling is one of the most common self-protection measures for services to prevent traffic floods from overwhelming services. The Spring Cloud Tencent Rate Limit module has built-in current limiting filters for Spring Web and Spring WebFlux scenarios, combined with the current limiting function of [Polaris](https://github.com/polarismesh/polaris) to help businesses quickly access current limiting capabilities.

Supported current limiting scenarios include:

1. Service-level current limiting
2. Limit current based on path
3. Fine-grained current limiting based on QueryParam, Header and other parameters in Request

If you are interested in the source code, you can view the core current limiting Filter implementation class [RateLimitFilter](https://github.com/Tencent/spring-cloud-tencent/tree/main/spring-cloud-starter-tencent-polaris-ratelimit/src/main/java/com/tencent/cloud/polaris/ratelimit/filter)

# Quick start

This chapter will introduce how to use the functions of Spring Cloud Tencent RateLimit in Spring Cloud projects.
For the complete example code, please refer to: [polaris-ratelimit-example](https://github.com/Tencent/spring-cloud-tencent/tree/main/spring-cloud-tencent-examples/polaris-ratelimit-example)

## Step 1: Prepare the Polaris server

To build Polaris service, please refer to [Polaris Getting Started](https://github.com/PolarisMesh/polaris#getting-started)

> Tencent Cloud provides an O&M-free Polaris cloud service. Based on the cloud service, a production-level high-availability Polaris cluster can be quickly opened [Learn more](https://cloud.tencent.com/product/tse)

## Step 2: Introduce Spring Cloud Tencent Rate Limit dependency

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

2. Introduce Spring Cloud Tencent Rate Limit Starter

````XML
<dependency>
    <groupId>com.tencent.cloud</groupId>
    <artifactId>spring-cloud-starter-tencent-polaris-ratelimit</artifactId>
</dependency>
````

## Step 3: Add the configuration file of Spring Cloud Tencent Rate Limit Starter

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

## Step 4: Configure current limiting rules

You can dynamically configure throttling rules in the Polaris console.

### 4.1 Create service

If you do not use the Spring Cloud Tencent Discovery capability, you need to manually create service information in the console. As shown below:
![image](https://user-images.githubusercontent.com/4991116/161224002-7b4406a5-2118-45c1-a193-e363b3e986d9.png)

### 4.2 Create current limiting rules

1. Click the service name to enter the service homepage
2. Switch to the ```Service Limit``` tab
3. Create rules
4. Fill in the rules as required. Among them, the rate limiting effect of a single machine can be set to fail-fast or unirate (you can [click here](https://github.com/Tencent/spring-cloud-tencent/wiki/匀速排队限流) for unirate details), distributed throttling currently only supports fail-fast.

![image](https://user-images.githubusercontent.com/4991116/161224923-73dbca77-0005-4a77-b09a-da8518a65bc6.png)

**Notice**

If you want to use distributed rate limiting, you need to deploy the rate limiting server and register the rate limiting server with Polaris ([Rate Limiting Server Deployment Reference Document](https://github.com/polarismesh/polaris-limiter)), limit The streaming client obtains the service address of the rate limiting server through Polaris. Limiter Server The default service name is `polaris.limiter` and is registered under the `Polaris` namespace. If you customize the service name of the rate limiting server, you need to configure the rate limiting server service name in `resources/polaris.yml`, as shown below:

````yaml
provider:
   # Current limiting configuration
   rateLimit:
     # The namespace of the rate service
     limiterNamespace: Polaris
     # Current rate service name, change to custom service name
     limiterService: polaris.limiter
````

## Step 5: Launch the application

After the application starts successfully, access the http interface of the application to test whether the current limit is effective. If the request is throttled, the following will be returned:

````
The request is deny by rate limit because the throttling threshold is reached
````

HttpCode is 429

> When the current is limited, you can customize the response content through ``` spring.cloud.polaris.ratelimit.rejectRequestTips ```, please refer to the configuration list for details.

At this point, the current-limited access has been completed.

# config list

| Configuration item Key | Default value | Required | Configuration item description |
| --------------------------------------------------------- |-----------------------|---------|------------------------------|
| spring.cloud.polaris.ratelimit.enabled | true | no | whether to enable service rate limit |
| spring.cloud.polaris.ratelimit.rejectRequestTips | |No | Customize the text content of the reject request response |
| spring.cloud.polaris.ratelimit.rejectRequestTipsFilePath | |No | Customize the file address of the rejection request response content, often used to return html file content, etc. Currently only files under the classpath are supported and placed in the resources directory. |
| spring.cloud.polaris.ratelimit.rejectHttpCode | 429(Too Many Request) |No | Customize the Http status code of the rejected request response |