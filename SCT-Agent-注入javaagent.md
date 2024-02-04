## 简介

Spring-Cloud-Tencent的javaagent支持针对容器部署的应用以及虚拟机部署的应用进行注入。

## 容器化注入

容器化场景下，用户只需要往对应的deployment中打入对应的标签，即可完成javaagent的自动注入。

### 安装polaris-controller

用户需要首先在自己的K8S集群中安装polaris-controller，以下为安装方式：

- 如果使用的是开源版本北极星，可以参考以下文档进行polaris-controller的安装：[安装polaris-controller](https://polarismesh.cn/docs/%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97/k8s%E5%92%8C%E7%BD%91%E6%A0%BC%E4%BB%A3%E7%90%86/%E5%AE%89%E8%A3%85polaris-controller/)
- 如果使用的是腾讯云产品TSE-服务治理中心，则可以通过关联K8S集群的方式进行安装：[关联k8s集群](https://cloud.tencent.com/document/product/1364/65869)

### 在命名空间开启自动注入功能

找到需要注入javaagent的应用所在命名空间，通过以下命令开启自动注入：

```
kubectl label namespace <命名空间名> polaris-injection=enabled

```

可通过以下命令查询命名空间是否开启了自动注入：

```
kubectl get namespace -L polaris-injection

输出结果：
NAME             STATUS   AGE    POLARIS-INJECTION
default          Active   3d2h   enabled
```

### 往SpringCloud应用打标签指定注入javaagent

找到需要注入javaagent的应用（一般是deployment或者statefulset），编辑yaml并增加以下标签：

```
apiVersion: apps/v1
kind: Deployment
......
spec:
......
  template:
    metadata:
      annotations:
        # 声明需要往这个POD中注入javaagent
        polarismesh.cn/javaagent: "true"
        # 声明应用的框架类型，对于SpringCloud应用则填写spring-cloud
        polarismesh.cn/javaagentFrameworkName: spring-cloud
        # 声明应用的框架版本，当前支持hoxton, 2021, 2020
        polarismesh.cn/javaagentFrameworkVersion: hoxton
        # 声明java-agent包的镜像版本
        polarismesh.cn/javaagentVersion: 1.6.0
......
```

修改yaml后，需要重新部署应用。重新部署后，会自动完成java-agent的注入，可以观察应用日志，如果启动的时候出现以下关键字，则证明java-agent注入成功。

```
......
2024-02-01 21:19:16 [INFO ](PolarisAgentBootStrap) [Bootstrap] start bootStrapStarter:default
......
2024-02-01 21:19:16 [INFO ](PluginCreator) [BootStrap] plugin spring-cloud-hoxton-plugin has been loading
```