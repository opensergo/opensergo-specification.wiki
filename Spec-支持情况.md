| Domain | Spec | 当前版本 | 稳定版本 | 已对接框架 | 正在对接的框架 | 计划对接的框架 | 备注 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| metadata | 服务元信息 | [v1alpha1](https://github.com/opensergo/opensergo-specification/blob/main/specification/zh-Hans/service-metadata.md) | v1alpha1 | Kratos, CloudWeGo Kitex | Spring Cloud Alibaba, Dubbo |  |  |
|  | 服务发现 | 待抽象 |  |  |  |  |  |
| traffic | 流量路由 | [v1alpha1](https://github.com/opensergo/opensergo-specification/blob/main/specification/zh-Hans/traffic-routing.md) | v1alpha1 | Spring Cloud Alibaba, Dubbo | dubbo-go | Kratos, CloudWeGo  | |
|  | 全链路灰度（流量染色，泳道） | [v1alpha1 (WIP)](https://github.com/opensergo/opensergo-specification/blob/main/specification/zh-Hans/traffic-lane.md) |  |  |  | Spring Cloud Alibaba, Dubbo | work in progress |
| fault-tolerance | 流控降级与容错 | [v1alpha1](https://github.com/opensergo/opensergo-specification/blob/main/specification/zh-Hans/fault-tolerance.md) | v1alpha1 | Sentinel 连带20+框架 |  |  | 通过 Sentinel 完成所有组件对接 |
| database | 数据库治理 | [v1alpha1](https://github.com/opensergo/opensergo-specification/blob/main/specification/zh-Hans/database.md)  |  |  |  | ShardingSphere |  |