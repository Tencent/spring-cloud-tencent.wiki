## 功能开启

注入javaagent（javaagent 版本 >= 1.6.1 )后默认开启，注入方法参考以下文档：[SCT Agent 注入javaagent](https://github.com/Tencent/spring-cloud-tencent/wiki/SCT-Agent-注入javaagent)

## 参数设置

注入 agent 时通过修改 annotation 中的 polarismesh.cn/javaagentConfig 可以修改无损上下线相关配置。可以修改的参数参考  [无损上下线插件完整参数](https://github.com/Tencent/spring-cloud-tencent/wiki/%E6%97%A0%E6%8D%9F%E4%B8%8A%E4%B8%8B%E7%BA%BF%E6%8F%92%E4%BB%B6#%E5%AE%8C%E6%95%B4%E5%8F%82%E6%95%B0%E8%AF%B4%E6%98%8E)