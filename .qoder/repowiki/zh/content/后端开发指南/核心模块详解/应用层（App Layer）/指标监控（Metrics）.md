# 指标监控（Metrics）

<cite>
**本文引用的文件**
- [SkillHubMetrics.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java)
- [application.yml](file://server/skillhub-app/src/main/resources/application.yml)
- [application-local.yml](file://server/skillhub-app/src/main/resources/application-local.yml)
- [prometheus.yml](file://monitoring/prometheus.yml)
- [docker-compose.monitoring.yml](file://monitoring/docker-compose.monitoring.yml)
- [PrometheusEndpointTest.java](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/metrics/PrometheusEndpointTest.java)
- [PrometheusSecurityTest.java](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/metrics/PrometheusSecurityTest.java)
- [backend-deployment.yaml](file://deploy/k8s/base/backend-deployment.yaml)
- [README.md](file://README.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [组件详解](#组件详解)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可扩展性](#性能与可扩展性)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向SkillHub后端的指标监控体系，系统化阐述应用层监控指标的设计与落地，涵盖指标命名规范、标签使用、聚合策略、与Prometheus的集成方式、可观测性价值以及部署与运维建议。当前实现基于Micrometer与Spring Boot Actuator，通过统一的指标门面类集中发布业务指标，并由Prometheus定期抓取。

## 项目结构
与指标监控直接相关的代码与配置分布如下：
- 指标门面与业务指标发布：server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java
- 应用配置（Actuator与Micrometer导出）：server/skillhub-app/src/main/resources/application.yml、application-local.yml
- 监控系统（Prometheus/Grafana）：monitoring/prometheus.yml、monitoring/docker-compose.monitoring.yml
- 测试用例（指标暴露与安全）：server/skillhub-app/src/test/java/com/iflytek/skillhub/metrics/*.java
- Kubernetes部署（健康检查与抓取目标）：deploy/k8s/base/backend-deployment.yaml
- 文档与默认抓取地址说明：README.md

```mermaid
graph TB
subgraph "后端服务"
A["SkillHubMetrics<br/>指标门面"]
B["Micrometer<br/>MeterRegistry"]
C["Spring Boot Actuator<br/>/actuator/prometheus"]
end
subgraph "监控系统"
D["Prometheus<br/>抓取配置"]
E["Grafana<br/>可视化"]
end
A --> B
B --> C
C --> D
D --> E
```

图表来源
- [SkillHubMetrics.java:1-64](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java#L1-L64)
- [application.yml:185-202](file://server/skillhub-app/src/main/resources/application.yml#L185-L202)
- [prometheus.yml:5-11](file://monitoring/prometheus.yml#L5-L11)
- [docker-compose.monitoring.yml:1-18](file://monitoring/docker-compose.monitoring.yml#L1-L18)

章节来源
- [application.yml:185-202](file://server/skillhub-app/src/main/resources/application.yml#L185-L202)
- [application-local.yml:1-54](file://server/skillhub-app/src/main/resources/application-local.yml#L1-L54)
- [prometheus.yml:1-11](file://monitoring/prometheus.yml#L1-L11)
- [docker-compose.monitoring.yml:1-18](file://monitoring/docker-compose.monitoring.yml#L1-L18)
- [backend-deployment.yaml:140-160](file://deploy/k8s/base/backend-deployment.yaml#L140-L160)
- [README.md:290-310](file://README.md#L290-L310)

## 核心组件
- 指标门面（SkillHubMetrics）：封装Micrometer的MeterRegistry，统一指标名称与标签，屏蔽底层实现细节，便于在业务流程中按需调用。
- Micrometer与Actuator：通过application.yml启用/导出Prometheus格式指标，并在测试与生产环境中保持一致的暴露路径。
- Prometheus抓取配置：monitoring/prometheus.yml定义了抓取后端指标的job与路径，支持本地开发与容器编排环境。
- Grafana可视化：通过docker-compose.monitoring.yml启动，连接Prometheus进行仪表盘展示。
- 安全与测试：PrometheusEndpointTest与PrometheusSecurityTest验证指标端点暴露与访问控制行为。

章节来源
- [SkillHubMetrics.java:1-64](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java#L1-L64)
- [application.yml:185-202](file://server/skillhub-app/src/main/resources/application.yml#L185-L202)
- [prometheus.yml:5-11](file://monitoring/prometheus.yml#L5-L11)
- [docker-compose.monitoring.yml:1-18](file://monitoring/docker-compose.monitoring.yml#L1-L18)
- [PrometheusEndpointTest.java:1-42](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/metrics/PrometheusEndpointTest.java#L1-L42)
- [PrometheusSecurityTest.java:1-38](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/metrics/PrometheusSecurityTest.java#L1-L38)

## 架构总览
下图展示了从后端业务到Prometheus抓取与Grafana可视化的完整链路：

```mermaid
sequenceDiagram
participant Biz as "业务逻辑"
participant Facade as "SkillHubMetrics"
participant Mic as "MeterRegistry"
participant Act as "Actuator /actuator/prometheus"
participant Prom as "Prometheus 抓取"
participant Dash as "Grafana"
Biz->>Facade : 调用指标方法计数/标签
Facade->>Mic : 发布指标counter/标签
Mic-->>Act : 导出Prometheus格式
Prom->>Act : GET /actuator/prometheus
Act-->>Prom : 指标文本
Prom->>Dash : 提供查询数据源
```

图表来源
- [SkillHubMetrics.java:18-62](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java#L18-L62)
- [application.yml:185-202](file://server/skillhub-app/src/main/resources/application.yml#L185-L202)
- [prometheus.yml:6-10](file://monitoring/prometheus.yml#L6-L10)
- [docker-compose.monitoring.yml:2-17](file://monitoring/docker-compose.monitoring.yml#L2-L17)

## 组件详解

### 指标门面（SkillHubMetrics）
- 角色定位：对Micrometer的轻量封装，集中管理指标命名与标签，确保跨模块一致性。
- 主要能力：
  - 用户注册计数：skillhub.user.register
  - 登录事件计数：skillhub.auth.login（带method=local、result=success/failure）
  - 技能发布计数：skillhub.skill.publish（带namespace、status）
  - 下载交付计数：skillhub.skill.download.delivery（带mode、fallback_bundle）
  - 缺失回退计数：skillhub.skill.download.bundle_missing_fallback
  - 限流超限计数：skillhub.ratelimit.exceeded（带category）
  - 存储访问失败计数：skillhub.storage.failure（带operation）

```mermaid
classDiagram
class SkillHubMetrics {
+incrementUserRegister()
+recordLocalLogin(success)
+incrementSkillPublish(namespace, status)
+recordDownloadDelivery(mode, fallbackBundle)
+incrementBundleMissingFallback()
+incrementRateLimitExceeded(category)
+incrementStorageAccessFailure(operation)
}
class MeterRegistry {
+counter(name, tags)
}
SkillHubMetrics --> MeterRegistry : "使用"
```

图表来源
- [SkillHubMetrics.java:10-62](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java#L10-L62)

章节来源
- [SkillHubMetrics.java:1-64](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java#L1-L64)

### 指标命名规范与标签策略
- 命名规范
  - 使用点分层级：skillhub.<领域>.<动作>，如skillhub.auth.login、skillhub.skill.publish。
  - 动作采用动词短语，避免过长，保证查询与告警可读性。
- 标签策略
  - 结果类指标：result=success/failure；模式类：mode、fallback_bundle等。
  - 分类类指标：category、operation等用于区分维度。
  - 业务域标签：namespace、status等用于限定范围。
- 聚合策略
  - 计数器（Counter）：适合累计事件次数，天然支持rate()与sum_over_time()。
  - 标签聚合：通过group_left、by(...)等PromQL实现按标签维度聚合。
  - 建议：为高频标签设置上限，避免cardinality爆炸。

章节来源
- [SkillHubMetrics.java:18-62](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java#L18-L62)

### Prometheus集成与导出
- Actuator暴露路径：/actuator/prometheus（由application.yml启用）。
- 抓取配置：monitoring/prometheus.yml定义job与metrics_path，targets指向后端服务。
- 默认抓取地址：README.md中说明默认抓取地址为host.docker.internal:8080/actuator/prometheus。
- 生产部署：Kubernetes健康检查与探针配置位于backend-deployment.yaml，保障抓取稳定性。

```mermaid
flowchart TD
Start(["开始"]) --> Conf["配置 /actuator/prometheus 暴露"]
Conf --> Scrape["Prometheus 抓取 /actuator/prometheus"]
Scrape --> Export["Micrometer 导出指标文本"]
Export --> Store["Prometheus 存储样本"]
Store --> Query["Grafana 查询与展示"]
Query --> End(["结束"])
```

图表来源
- [application.yml:185-202](file://server/skillhub-app/src/main/resources/application.yml#L185-L202)
- [prometheus.yml:5-11](file://monitoring/prometheus.yml#L5-L11)
- [README.md:290-310](file://README.md#L290-L310)
- [backend-deployment.yaml:140-160](file://deploy/k8s/base/backend-deployment.yaml#L140-L160)

章节来源
- [application.yml:185-202](file://server/skillhub-app/src/main/resources/application.yml#L185-L202)
- [prometheus.yml:1-11](file://monitoring/prometheus.yml#L1-L11)
- [README.md:290-310](file://README.md#L290-L310)
- [backend-deployment.yaml:140-160](file://deploy/k8s/base/backend-deployment.yaml#L140-L160)

### 可观测性价值
- 运行时洞察：登录成功率、发布状态分布、下载交付模式占比、限流触发频率、存储失败原因等。
- 业务健康度：用户增长趋势、技能生态活跃度、异常回退与失败率。
- 运维效率：快速定位异常维度（namespace、status、operation），结合告警规则实现自动化处置。

章节来源
- [SkillHubMetrics.java:18-62](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java#L18-L62)

### 监控配置与部署
- 本地开发
  - 启动Prometheus与Grafana：使用monitoring/docker-compose.monitoring.yml。
  - 确认抓取目标与路径：prometheus.yml中job与metrics_path。
- 生产部署
  - Kubernetes：backend-deployment.yaml中配置存活/就绪探针，确保/actuator/health与/actuator/prometheus可达。
  - 环境变量：根据实际网络调整抓取目标（host.docker.internal或集群内服务域名）。
- 配置要点
  - application.yml中management.endpoints.web.exposure.include包含prometheus与metrics。
  - application.yml中management.metrics.export.prometheus.enabled=true。
  - application.yml中management.metrics.tags.application=skillhub统一标签。

章节来源
- [docker-compose.monitoring.yml:1-18](file://monitoring/docker-compose.monitoring.yml#L1-L18)
- [prometheus.yml:5-11](file://monitoring/prometheus.yml#L5-L11)
- [application.yml:185-202](file://server/skillhub-app/src/main/resources/application.yml#L185-L202)
- [backend-deployment.yaml:140-160](file://deploy/k8s/base/backend-deployment.yaml#L140-L160)

### 告警规则示例（概念性）
以下为常见场景的告警规则思路（不包含具体代码内容）：
- 登录失败率突增：基于skillhub.auth.login的result标签聚合，计算失败比例，设定阈值告警。
- 发布失败堆积：基于skillhub.skill.publish的status标签，统计非成功状态占比。
- 下载回退频繁：基于skillhub.skill.download.delivery的fallback_bundle标签，检测回退比例。
- 限流超限：基于skillhub.ratelimit.exceeded的category标签，按类别统计速率。
- 存储失败：基于skillhub.storage.failure的operation标签，追踪失败类型与频率。

[本节为概念性说明，无需“章节来源”]

## 依赖关系分析
- SkillHubMetrics依赖MeterRegistry，后者由Micrometer提供。
- Actuator通过application.yml启用/actuator/prometheus与/actuator/metrics。
- Prometheus通过prometheus.yml抓取后端指标。
- Grafana通过docker-compose.monitoring.yml连接Prometheus。

```mermaid
graph LR
M["Micrometer"] --> A["Actuator /actuator/prometheus"]
A --> P["Prometheus 抓取"]
P --> G["Grafana 可视化"]
S["SkillHubMetrics"] --> M
```

图表来源
- [SkillHubMetrics.java:12-16](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java#L12-L16)
- [application.yml:185-202](file://server/skillhub-app/src/main/resources/application.yml#L185-L202)
- [prometheus.yml:6-10](file://monitoring/prometheus.yml#L6-L10)
- [docker-compose.monitoring.yml:2-17](file://monitoring/docker-compose.monitoring.yml#L2-L17)

章节来源
- [SkillHubMetrics.java:1-64](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java#L1-L64)
- [application.yml:185-202](file://server/skillhub-app/src/main/resources/application.yml#L185-L202)
- [prometheus.yml:1-11](file://monitoring/prometheus.yml#L1-L11)
- [docker-compose.monitoring.yml:1-18](file://monitoring/docker-compose.monitoring.yml#L1-L18)

## 性能与可扩展性
- 指标基数控制
  - 限制高基数标签数量与取值空间，例如status、namespace应受控。
  - 对外部输入（如用户ID、请求参数）谨慎入标签，必要时做采样或归一化。
- 导出与抓取
  - 合理设置scrape_interval与超时，避免Prometheus压力过大。
  - 在高QPS场景下，优先使用Counter+PromQL聚合，减少瞬时样本体积。
- 可观测性成本
  - 通过application.yml的management.metrics.tags.application统一标签，便于跨服务聚合与过滤。
- 扩展建议
  - 引入Histogram/Timing用于延迟与大小分布观测（如下载耗时、包体大小）。
  - 增加JVM与数据库连接池等系统级指标，完善全景画像。

[本节为通用指导，无需“章节来源”]

## 故障排查指南
- 指标端点无法访问
  - 确认Actuator已启用且路径正确：/actuator/prometheus。
  - 检查management.endpoints.web.exposure.include是否包含prometheus与metrics。
  - 参考PrometheusSecurityTest断言端点需要授权访问。
- 抓取失败
  - 核对prometheus.yml中的job与targets配置。
  - 确保后端服务可从Prometheus所在网络访问/actuator/prometheus。
  - 参考README.md中的默认抓取地址说明。
- 指标未出现
  - 在Prometheus中查询对应指标名称与标签，确认业务侧是否调用了SkillHubMetrics相应方法。
  - 参考PrometheusEndpointTest中对指标暴露的断言思路。
- Kubernetes环境
  - 检查backend-deployment.yaml中的探针配置，确保/actuator/health可用，以辅助抓取稳定性。

章节来源
- [application.yml:185-202](file://server/skillhub-app/src/main/resources/application.yml#L185-L202)
- [prometheus.yml:5-11](file://monitoring/prometheus.yml#L5-L11)
- [README.md:290-310](file://README.md#L290-L310)
- [PrometheusSecurityTest.java:33-37](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/metrics/PrometheusSecurityTest.java#L33-L37)
- [PrometheusEndpointTest.java:37-42](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/metrics/PrometheusEndpointTest.java#L37-L42)
- [backend-deployment.yaml:140-160](file://deploy/k8s/base/backend-deployment.yaml#L140-L160)

## 结论
SkillHub当前的指标监控以Micrometer为核心，通过SkillHubMetrics统一发布关键业务指标，并借助Actuator与Prometheus完成采集与可视化。该方案具备良好的可维护性与扩展性，建议在现有基础上逐步引入更丰富的分布型指标与系统级指标，完善可观测性闭环。

[本节为总结性内容，无需“章节来源”]

## 附录

### 指标清单与建议
- 用户与认证
  - skillhub.user.register：累计用户注册数
  - skillhub.auth.login：登录事件（method=local，result=success/failure）
- 技能与发布
  - skillhub.skill.publish：发布事件（namespace、status）
  - skillhub.skill.download.delivery：下载交付（mode、fallback_bundle）
  - skillhub.skill.download.bundle_missing_fallback：缺失回退计数
- 限流与存储
  - skillhub.ratelimit.exceeded：限流超限（category）
  - skillhub.storage.failure：存储失败（operation）
- 建议新增
  - 下载耗时分布：skillhub.skill.download.duration_seconds
  - 包体大小分布：skillhub.skill.package.size_bytes
  - 数据库连接池指标：通过Micrometer暴露

[本节为概念性说明，无需“章节来源”]