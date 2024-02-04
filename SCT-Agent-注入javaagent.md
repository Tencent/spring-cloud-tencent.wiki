## 简介

Spring-Cloud-Tencent的javaagent支持针对容器部署的应用以及虚拟机部署的应用进行注入。

## 容器化注入

容器化场景下，用户只需要往对应的deployment中打入对应的标签，即可完成javaagent的自动注入。

### 安装polaris-controller

用户需要首先在自己的K8S集群中安装polaris-controller，以下为安装方式：

- 如果使用的是开源版本北极星，可以参考以下文档进行polaris-controller的安装：[安装polaris-controller](https://polarismesh.cn/docs/%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97/k8s%E5%92%8C%E7%BD%91%E6%A0%BC%E4%BB%A3%E7%90%86/%E5%AE%89%E8%A3%85polaris-controller/)
- 如果使用的是腾讯云产品TSE-服务治理中心，则可以通过关联K8S集群的方式进行安装：[关联k8s集群](https://cloud.tencent.com/document/product/1364/65869)

### 在命名空间开启自动注入功能

