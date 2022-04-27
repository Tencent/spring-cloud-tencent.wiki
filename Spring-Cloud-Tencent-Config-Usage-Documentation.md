# Module introduction
The configuration center module is one of the core modules of Spring Cloud Tencent, which implements the Spring Cloud PropertySourceLoader SPI interface ([PolarisConfigFileLocator.java](https://github.com/Tencent/spring-cloud-tencent/blob/main/spring-cloud-starter-tencent-polaris-config/src/main/java/com/tencent/cloud/polaris/config/adapter/PolarisConfigFileLocator.java)).

In the Bootstrap stage of the application startup, Spring Cloud will call PolarisConfigFileLocator to get the configuration file from the Polaris server and load it into the Spring context. Standard via Spring Boot
```@Value```, ```@ConfigurationProperties``` annotations can get the configuration content.

The dynamic configuration refresh capability is implemented through the Spring Cloud standard ``@RefreshScope`` mechanism.

> Since the Spring Cloud PropertySourceLoader SPI is called in the Bootstrap phase, the configuration content related to Polaris Config (such as the Polaris service address) needs to be placed in the bootstrap.yml file, not in the application.yml file, otherwise the initialization will fail.

# Quick start

This chapter will introduce how to use the functions of Spring Cloud Tencent Config in Spring Cloud projects.

For the complete example code, please refer to: [polaris-config-example](https://github.com/Tencent/spring-cloud-tencent/tree/main/spring-cloud-tencent-examples/polaris-config-example)

## Step 1: Prepare the Polaris server

To build Polaris service, please refer to [Polaris Getting Started](https://github.com/PolarisMesh/polaris#getting-started). Note that the open source version of Polaris currently only supports the configuration center function in the cluster deployment mode, and the stand-alone version does not support it for the time being

> Tencent Cloud provides an O&M-free Polaris cloud service. Based on the cloud service, a production-level high-availability Polaris cluster can be quickly opened [Learn more](https://cloud.tencent.com/product/tse)

## Step 2: Introduce Spring Cloud Tencent Config dependencies

1. Refer to [Spring Cloud Tencent Version Management](https://github.com/Tencent/spring-cloud-tencent/wiki/Spring-Cloud-Tencent-Version-Management) document to get the latest version number and introduce Spring Cloud Tencent Bom, for example:

```` XML
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.tencent.cloud</groupId>
            <artifactId>spring-cloud-tencent-dependencies</artifactId>
            <version>1.4.1-Hoxton.SR9</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
````

2. Introduce Spring Cloud Tencent Config Starter


````XML
<dependency>
    <groupId>com.tencent.cloud</groupId>
    <artifactId>spring-cloud-starter-tencent-polaris-config</artifactId>
</dependency>
````

## Step 3: Add the configuration file of Spring Cloud Tencent Config Starter

Add the following configuration content to the ```bootstrap.yml``` configuration file of your project, and be sure to put it in ```bootstrap.yml```

The core configuration content is to configure the Polaris server address and the injected configuration file information

````yaml
spring:
  application:
    name: ${application.name}
  cloud:
    polaris:
      namespace: default # global namespace parameter
      config:
        address: grpc://${Modify to the Polaris service address deployed in the first step}:8093 # Note that the port of the configuration center is different from the port of the registration center, the default registration center is port 8091, and the configuration center is port 8093
        auto-refresh: true # When the configuration is published, dynamically refresh the Spring context, the default value is true
        groups:
          - name: ${spring.application.name} # Configuration grouping for injection configuration
            files: [ "config/application.properties", "config/bootstrap.yml" ] # Inject the list of configuration files, when the keys conflict, the configuration files in the front will have higher priority than those in the back
````
````

The implementation principle is that when the configuration center client is initialized, the `spring.cloud.polaris.config.address` is preferentially obtained, and if it cannot be obtained, the `spring.cloud.polaris.address` value is obtained, and the port 8091 is replaced with port 8093. The following address is used as the service address of the configuration center. If your deployed Polaris configuration center port is not 8093, you can set your custom port number through `spring.cloud.polaris.config.port`.

If the registry and configuration center use different Polaris servers, you need to configure `spring.cloud.polaris.config.address` and `spring.cloud.polaris.address` at the same time.

## Step 4: Use configuration in code

### 1. Injection via ```@Value```
```` java
@Value("${timeout:1000}")
private int timeout;
````

### 2. Injection via ```@ConfigurationProperties```
````java
@Component
@ConfigurationProperties(prefix = "teacher")
public class Person {

private String name;

private int age;

String getName() {
return name;
}

void setName(String name) {
this.name = name;
}

int getAge() {
return age;
}

void setAge(int age) {
this.age = age;
}

@Override
public String toString() {
return "User{" + "name='" + name + '\'' + ", age=" + age + '}';
}

}
````

## Step 5: Add a configuration file to the Polaris console

### 1. Create Namespace

Namespace is the core concept in Polaris. Resources are logically isolated through Namespace. For example, it is usually used to identify different environments and different clusters.

### 2. Create profile grouping

Polaris's configuration file grouping concept is a collection of configuration files. It is recommended to use the application name as a group name. For example, in our example, create a new group of ``` polaris-config-example ```.
Put the ``polaris-config-example``` application configuration files under the ```polaris-config-example``` group, which is convenient for configuration management.

### 3. Create and publish configuration file
In the console of the Polaris configuration center, the configuration file name can be displayed in a tree-like directory structure through /, and the tree-like structure can manage the configuration files clearly. For example, an application is divided into different modules, and each module has an independent set of configuration files, you can create ``` module1/file1.properties```, ```module1/file2.yaml```, `` `module2/file3.yaml```.

> Note: The configuration file name strongly has a file suffix, such as .properties .yaml .yml .json etc. Because the client will parse the file content through the file name suffix, if the client finds an unrecognized suffix name, it will be treated as a .properties file by default.

The configured example is shown in the following figure:

<img width="1787" alt="image" src="https://user-images.githubusercontent.com/4991116/161973832-ea9e2ab6-a638-41b9-a3c9-04d31758deab.png">


## Step 6: Launch the application

Access to Spring Cloud Tencent Config here is complete.

# Implement dynamic refresh configuration capabilities

Spring Cloud achieves dynamic refresh capabilities by rebuilding beans when configuration changes. The refresh capability can be achieved through the following two steps:

## Step 1: Turn on the dynamic refresh switch (the default is on)

Configure ```spring.cloud.polaris.config.auto-refresh=true``` in ```bootstrap.yml```

## Step 2: Annotate the bean with ```@RefreshScope```