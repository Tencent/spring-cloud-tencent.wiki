# 目录

- [版本时间线](#版本时间线)
- [版本号规则说明](#版本号规则说明)
- [版本历史](#版本历史)

# 版本时间线

- 2.X：自2024年，从1.X版本发展，兼容1.X。继续由开源社区维护，同时合入商业化北极星的功能，并介入稳定的测试计划。
- 1.X：自2021年。开源社区首次发布，由开源社区维护。

# 版本号规则说明

**背景**

Spring Cloud Tencent 为实现了 Spring Cloud 标准微服务 SPI 的服务治理组件，因此其不包含服务调用组件相关的功能。换句话说，用户自身的应用本身可能带有服务调用组件，Spring Cloud Tencent 能提供基于 Spring Cloud 标准接口的服务调用中的服务治理功能。因为 Spring Cloud Tencent 实现的是 Spring Cloud 定义的标准接口，而开源的 Spring Cloud 有不同版本的提供，因此 Spring Cloud Tencent 针对不同版本的 Spring Cloud 也需要对应的支持。
与此同时，Spring Cloud Tencent 也存在自身的版本规划，以便用户根据自身应用和北极星服务端版本，选择对应的 Spring Cloud Tencent 版本。所以需要该文档指定 Spring Cloud Tencent 与 Spring Cloud 的版本对应关系。

**版本适配规范**

Spring Cloud Tecnent 每1-2年会发布一个大版本（前2位版本号），例如：2024年发布 Spring Cloud Tencent 2.0。Spring Cloud Tencent 对 Spring Cloud 开源版本的适配策略：
- 默认适配发布年份前两年的 Spring Cloud 开源版本，例如：2024年发布的 Spring Cloud Tencent 2.0 默认适配 Spring Cloud 2022。
- 如有必要，最早适配发布年份前五年的 Spring Cloud 开源版本，例如：2024年发布的 Spring Cloud Tencent 2.0 最早适配 Spring Cloud Hoxton。
- 在每个版本EOS之前（不含EOS当年），按需适配上一年到发布年份的 Spring Cloud 开源版本。

**规则**

Spring Cloud Tencent 采用4位版本号，即 a.b.c.d-xyz，其中每位版本号含义如下：

- a.b：和集成的北极星服务端的前两位版本号保持一致。
- c：需求开发版本号。如果有需求开发，增加此版本号。
- d：缺陷修复版本号。如果仅有缺陷修复，增加此版本号。
- xyz：和集成的 Spring Cloud 版本号保持一致。

示例：版本号 2.0.0.0-2022.0.5 表示对接 2.0.x.x 版本的北极星服务端和 Spring Cloud 2022.0.5 版本。

- 如果 Spring Cloud Tencent 有需求开发，北极星服务端没有变化，版本号变为 2.0.1.0-2022.0.5。
- 如果 Spring Cloud Tencent 有缺陷修复，北极星服务端没有变化，版本号变为 2.0.1.1-2022.0.5。
- 如果 Spring Cloud Tencent 没有变化，北极星服务端需求开发版本号变化：版本号变为 2.0.2.0-2022.0.5。
- 如果 Spring Cloud Tencent 没有变化，北极星服务端缺陷修复版本号变化：版本号变为 2.0.2.1-2022.0.5。

**设计初衷**

- `Spring Cloud` 、 `Spring Boot` 、 `Spring Framework` 版本之间有严格的兼容性要求。所以在版本号中引入 `Spring Cloud` 版本是为了一眼就能识别 `Spring Cloud` 版本，便于开发者引入正确的版本。
- SCT 自身版本号在各个 `Spring Cloud` 系列中严格一致，这样开发者在升级 `Spring Cloud` 版本时，能够清晰明了升级对应的 SCT 版本号。

**最佳实践**

开发者应对照组件兼容性列表，根据自身应用的 `Spring Boot` & `Spring Framework` 版本选择兼容的 `Spring Cloud` 版本，再选择推荐的 SCT 版本。

# 版本历史

2025年10月，Spring Cloud Tencent 2.1 发布。
| Spring Cloud 版本 | 2025年 | 2026年 | 2027年 |2028年（EOS） |
| --- | --- | --- | --- | --- | 
| 2020 | 按需适配 | 按需适配 | 按需适配 | 按需适配 | 
| 2021 | 按需适配 | 按需适配 | 按需适配 | 按需适配 | 
| 2022 | 按需适配 | 按需适配 | 按需适配 | 按需适配 | 
| 2023 | 按需适配 | 按需适配 | 按需适配 | 按需适配 | 
| 2024 |  **默认适配** | **默认适配** | **默认适配** | **默认适配** | 
| 2025 |  - | 按需适配 | 按需适配 | 按需适配 | 
| 2026（如有） |  - | - | 按需适配 | 按需适配 | 
| 2027（如有） | - | - | - | 不适配 | 

2024年12月，Spring Cloud Tencent 2.0 发布。
| Spring Cloud 版本 | 2024年 | 2025年 | 2026年 |2027年（EOS） |
| --- | --- | --- | --- | --- | 
| Hoxton | 按需适配 | 按需适配 | 按需适配 | 按需适配 | 
| 2020 | 按需适配 | 按需适配 | 按需适配 | 按需适配 | 
| 2021 | 按需适配 | 按需适配 | 按需适配 | 按需适配 | 
| 2022 |  **默认适配** | **默认适配** | **默认适配** | **默认适配** | 
| 2023 |  按需适配 | 按需适配 | 按需适配 | 按需适配 | 
| 2024 |  - | 按需适配 | 按需适配 | 按需适配 | 
| 2025（如有） |  - | - | 按需适配 | 按需适配 | 
| 2026（如有） | - | - | - | 不适配 | 
