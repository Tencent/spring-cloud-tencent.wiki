# Module introduction

When service A calls service B, it first obtains the full address information of service B from the registry. When there is no service route and load balancing is performed directly, a service instance is selected from the full B service address according to the load balancing algorithm to initiate a service call.
After joining the service routing phase, selecting service instances is divided into two phases:

- Phase 1: Select a batch of target service addresses from full service addresses according to routing rules
- Stage 2: From a batch of target service addresses selected in stage 1, select an instance according to the load balancing algorithm

<img width="317" alt="image" src="https://user-images.githubusercontent.com/4991116/161888864-4ab558c8-c3f4-4165-8261-274eb29b1a90.png">

The concept needs to be clarified:

- **Service routing** : Select a part of the instances from the full instance list according to the routing rules
- **Load Balancing** : Select an instance from a batch of instances according to the load balancing algorithm

Service routing has a wide range of usage scenarios, such as canary publishing, grayscale publishing, blue-green publishing, and traffic convergence by computer room.

Before the ```Spring Cloud Hoxton``` version, Spring Cloud Netflix Ribbon provided load balancing capabilities and did not have the ability to service routing. ``` Spring Cloud Tencent Router ``` extends the routing capabilities. ``` Spring Cloud Tencent Router ``` integrates the routing function of [Polaris](https://github.com/PolarisMesh/polaris) and provides out-of-the-box routing capabilities.

# Quick start

This chapter will introduce how to use the functions of Spring Cloud Tencent Router in Spring Cloud projects.
For the complete example code, please refer to: [polaris-router-example](https://github.com/Tencent/spring-cloud-tencent/tree/main/spring-cloud-tencent-examples/polaris-router-example)

## 1.Service Routing

### Step 1: Prepare the Polaris server

To build Polaris service, please refer to [Polaris Getting Started](https://github.com/PolarisMesh/polaris#getting-started)

> Tencent Cloud provides an O&M-free Polaris cloud service. Based on the cloud service, a production-level high-availability Polaris cluster can be quickly opened [Learn more](https://cloud.tencent.com/product/tse)

### Step 2: Introduce Spring Cloud Tencent Router dependencies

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

2. Introduce Spring Cloud Tencent Router Starter

2.1 The transferred end only needs to import ``` spring-cloud-starter-tencent-polaris-discovery ```

````XML
<dependency>
    <groupId>com.tencent.cloud</groupId>
    <artifactId>spring-cloud-starter-tencent-polaris-discovery</artifactId>
</dependency>
````

2.2 The host side needs to introduce both ``` spring-cloud-starter-tencent-polaris-discovery ``` and ``` spring-cloud-starter-tencent-polaris-router ```

````XML
<dependency>
    <groupId>com.tencent.cloud</groupId>
    <artifactId>spring-cloud-starter-tencent-polaris-discovery</artifactId>
</dependency>

<dependency>
    <groupId>com.tencent.cloud</groupId>
    <artifactId>spring-cloud-starter-tencent-polaris-router</artifactId>
</dependency>
````

### Step 3: Add the configuration file of Spring Cloud Tencent Router Starter

1. Add the following configuration content to the bootstrap.yml configuration file of the service being transferred

The core capability of service routing is label routing, by adding a series of labels to the called party, and then filtering the called instance by the label. The called party can be marked in the form of ```spring.cloud.tencent.metadata.content.label1=value1```. Common label information, such as: computer room label, city label, version number label, blue-green label, etc.

In order to experience the label routing capability, you can start two instances of the called end as in Example, and set different labels for each part, for example, one instance label1=value1, the other instance label2=Value2

````yaml
spring:
  application:
    name: ${application.name}
  cloud:
    tencent:
      metadata:
        content:
          label1: value1
    polaris:
      address: grpc://${modified to the Polaris service address deployed in the first step}:8091
      namespace: default
````
2. Add the following configuration content to the bootstrap.yml configuration file of the host service

> The main call terminal service does not need to be marked

````yaml
spring:
  application:
    name: ${application.name}
  cloud:
    polaris:
      address: grpc://${modified to the Polaris service address deployed in the first step}:8091
````

### Step 4: Start the calling end and the called end service

After all services are successfully started, go to the Polaris console to view the service information, as shown in the following figure:

1. List of instances of the called end
<img width="1792" alt="image" src="https://user-images.githubusercontent.com/4991116/161951591-0b7c8c3f-1095-4eea-9702-d01a9e571fc1.png">

2. Callee instance label information
<img width="790" alt="image" src="https://user-images.githubusercontent.com/4991116/161951641-decedf48-ccee-4995-8878-2729f3345067.png">

3. Instance list of the main caller
<img width="1790" alt="image" src="https://user-images.githubusercontent.com/4991116/161951540-e26c5640-6c90-48d0-a652-8f48272421b9.png">

The service is accessed through the Http interface exposed by the main dispatcher. In the absence of routing rules, two instances of the dispatched terminal will be called according to the load balancing algorithm.

### Step 5: Polaris console to set routing rules
Suppose we let all service calls be transferred to the instance where label1=value1, then we only need to create a routing rule on the called end service.

> Note: Routing rules are created on the called side service, not the calling side

5.1 Create rules
Fill in the content of the response according to the form item, as shown in the figure below, all requests are 100% forwarded to the instance of label1=value1.

<img width="1790" alt="image" src="https://user-images.githubusercontent.com/4991116/161950719-1c20933e-1702-4dc1-8d46-a715b9a92c42.png">

5.2 Submission Rules
After the routing rules are created, the rules need to be submitted to take effect.
<img width="1792" alt="image" src="https://user-images.githubusercontent.com/4991116/161950777-b45ed2d4-9679-494a-9044-7c6b6627cb4d.png">

5.3 Check whether the rule has been delivered to the main tuner
The routing rules will be cached to the local disk of the host, so you can view the issued routing rules through the cache file on the local disk.
<img width="1514" alt="image" src="https://user-images.githubusercontent.com/4991116/161950492-76412786-2bde-486b-836d-75841878fb5d.png">

### Step 6: Verify service routing capability
Request the Http interface of the host again, and find that all requests will only be forwarded to the instance of label1=value1.

## 2. Load Balancing

### When using Spring Cloud of version of Hoxton or Greenwich

Add this to enable Polaris load balancing:
```
@Bean
public IRule polarisRibbonRule() {
    return new PolarisWeightedRandomRule();
}
```