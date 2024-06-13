
## 容器化注入

### 功能开启

注入javaagent（javaagent 版本 >= 1.6.1 )后默认开启，注入方法参考以下文档：[SCT Agent 注入javaagent](https://github.com/Tencent/spring-cloud-tencent/wiki/SCT-Agent-注入javaagent)

### 参数设置

容器化注入需要在上一个步骤中的“SpringCloud 应用 yaml 文件中声明 Java Agent 标签”添加对应的无损上下线参数

[无损上下线插件完整参数](https://github.com/Tencent/spring-cloud-tencent/wiki/%E6%97%A0%E6%8D%9F%E4%B8%8A%E4%B8%8B%E7%BA%BF%E6%8F%92%E4%BB%B6#%E5%AE%8C%E6%95%B4%E5%8F%82%E6%95%B0%E8%AF%B4%E6%98%8E)


### 配置就绪检查

容器化注入需要在[容器服务 TKE ](https://cloud.tencent.com/product/tke)等 K8s 应用部署平台中配置就绪检查，如下图所示。

路径：/online。

端口：28080。


<img src="https://github.com/Tencent/spring-cloud-tencent/assets/139424001/a391e85b-a3dc-4cdc-8fb2-ec6d48545da9" width="500">

### 无损下线

在[容器服务 TKE ](https://cloud.tencent.com/product/tke)等 K8s 应用部署平台中配置 preStop 生命周期检查。

preStop 配置检查指令：
```
curl -X PUT http://localhost:28080/offline && sleep 20
```



## 虚拟机注入

### 参数设置

注入 agent 时通过修改 annotation 中的 polarismesh.cn/javaagentConfig 可以修改无损上下线相关配置。可以修改的参数参考  [无损上下线插件完整参数](https://github.com/Tencent/spring-cloud-tencent/wiki/%E6%97%A0%E6%8D%9F%E4%B8%8A%E4%B8%8B%E7%BA%BF%E6%8F%92%E4%BB%B6#%E5%AE%8C%E6%95%B4%E5%8F%82%E6%95%B0%E8%AF%B4%E6%98%8E)

### 配置就绪检查


与 Spring Cloud Tencent 无损上下线插件一致，参考 [无损上下线插件配置就绪检查和 preStop 脚本](https://github.com/Tencent/spring-cloud-tencent/wiki/%E6%97%A0%E6%8D%9F%E4%B8%8A%E4%B8%8B%E7%BA%BF%E6%8F%92%E4%BB%B6#2-%E9%85%8D%E7%BD%AE%E5%B0%B1%E7%BB%AA%E6%A3%80%E6%9F%A5%E5%92%8C-prestop-%E8%84%9A%E6%9C%AC)

### 无损下线

preStop 配置检查指令：
```
curl -X PUT http://localhost:28080/offline && sleep 20
```



