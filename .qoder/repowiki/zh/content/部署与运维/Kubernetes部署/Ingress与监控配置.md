# Ingress与监控配置

<cite>
**本文引用的文件**
- [ingress.yaml](file://deploy/k8s/base/ingress.yaml)
- [skillhub-ingress.yaml](file://deploy/skillhub-ingress.yaml)
- [services.yaml](file://deploy/k8s/base/services.yaml)
- [backend-deployment.yaml](file://deploy/k8s/base/backend-deployment.yaml)
- [frontend-deployment.yaml](file://deploy/k8s/base/frontend-deployment.yaml)
- [configmap.yaml](file://deploy/k8s/base/configmap.yaml)
- [secret.yaml.example](file://deploy/k8s/base/secret.yaml.example)
- [kustomization.yaml](file://deploy/k8s/base/kustomization.yaml)
- [with-infra kustomization.yaml](file://deploy/k8s/overlays/with-infra/kustomization.yaml)
- [external kustomization.yaml](file://deploy/k8s/overlays/external/kustomization.yaml)
- [prometheus.yml](file://monitoring/prometheus.yml)
- [docker-compose.monitoring.yml](file://monitoring/docker-compose.monitoring.yml)
- [SkillHubMetrics.java](file://server/skillhub-app/src/main/java/com/iflytek/(skillhub/metrics/SkillHubMetrics.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向SkillHub在Kubernetes中的Ingress与监控配置，系统性说明以下内容：
- Ingress控制器配置：路由规则、限流与安全注解、域名与后端服务映射
- TLS证书管理与域名解析建议
- Prometheus监控：指标采集、告警与可视化
- Grafana集成与仪表板配置
- 服务发现、负载均衡与高可用部署
- 日志收集、链路追踪与性能监控最佳实践

## 项目结构
与Ingress及监控相关的核心目录与文件如下：
- deploy/k8s/base：基础Kubernetes资源定义（Service、Deployment、Ingress、ConfigMap、Secret）
- deploy/k8s/overlays：环境覆盖层（with-infra、external）
- monitoring：Prometheus与Grafana本地监控编排
- server：后端应用暴露Micrometer指标（/actuator/prometheus）

```mermaid
graph TB
subgraph "Kubernetes 基础资源"
SVC["Services<br/>services.yaml"]
BE["后端服务 Deployment<br/>backend-deployment.yaml"]
FE["前端服务 Deployment<br/>frontend-deployment.yaml"]
ING["Nginx Ingress<br/>ingress.yaml / skillhub-ingress.yaml"]
CM["ConfigMap<br/>configmap.yaml"]
SEC["Secret 示例<br/>secret.yaml.example"]
KUS["Kustomization<br/>kustomization.yaml"]
end
subgraph "监控"
PROM["Prometheus<br/>prometheus.yml"]
DC["Docker Compose 监控<br/>docker-compose.monitoring.yml"]
end
ING --> SVC
SVC --> BE
SVC --> FE
BE --> CM
BE --> SEC
FE --> CM
PROM --> BE
DC --> PROM
```

图表来源
- [services.yaml:1-42](file://deploy/k8s/base/services.yaml#L1-L42)
- [backend-deployment.yaml:1-161](file://deploy/k8s/base/backend-deployment.yaml#L1-L161)
- [frontend-deployment.yaml:1-39](file://deploy/k8s/base/frontend-deployment.yaml#L1-L39)
- [ingress.yaml:1-27](file://deploy/k8s/base/ingress.yaml#L1-L27)
- [skillhub-ingress.yaml:1-33](file://deploy/skillhub-ingress.yaml#L1-L33)
- [configmap.yaml:1-45](file://deploy/k8s/base/configmap.yaml#L1-L45)
- [secret.yaml.example:1-32](file://deploy/k8s/base/secret.yaml.example#L1-L32)
- [kustomization.yaml:1-27](file://deploy/k8s/base/kustomization.yaml#L1-L27)
- [prometheus.yml:1-11](file://monitoring/prometheus.yml#L1-L11)
- [docker-compose.monitoring.yml:1-18](file://monitoring/docker-compose.monitoring.yml#L1-L18)

章节来源
- [kustomization.yaml:1-27](file://deploy/k8s/base/kustomization.yaml#L1-L27)
- [with-infra kustomization.yaml:1-17](file://deploy/k8s/overlays/with-infra/kustomization.yaml#L1-L17)
- [external kustomization.yaml:1-16](file://deploy/k8s/overlays/external/kustomization.yaml#L1-L16)

## 核心组件
- Nginx Ingress控制器：负责HTTP(S)流量接入、路由转发与安全策略
- Service：为后端与前端提供稳定网络访问入口
- 后端与前端Deployment：分别承载Spring Boot应用与静态Web服务
- Prometheus：拉取后端/应用指标
- Grafana：基于Prometheus数据进行可视化

章节来源
- [ingress.yaml:1-27](file://deploy/k8s/base/ingress.yaml#L1-L27)
- [skillhub-ingress.yaml:1-33](file://deploy/skillhub-ingress.yaml#L1-L33)
- [services.yaml:1-42](file://deploy/k8s/base/services.yaml#L1-L42)
- [backend-deployment.yaml:1-161](file://deploy/k8s/base/backend-deployment.yaml#L1-L161)
- [frontend-deployment.yaml:1-39](file://deploy/k8s/base/frontend-deployment.yaml#L1-L39)
- [prometheus.yml:1-11](file://monitoring/prometheus.yml#L1-L11)
- [docker-compose.monitoring.yml:1-18](file://monitoring/docker-compose.monitoring.yml#L1-L18)

## 架构总览
下图展示了从客户端到后端服务的请求路径、Ingress路由与服务发现的关系。

```mermaid
graph TB
Client["客户端浏览器/工具"] --> Ingress["Nginx Ingress 控制器"]
Ingress --> SvcWeb["Service: skillhub-web (80)"]
Ingress --> SvcServer["Service: skillhub-server (8080)"]
SvcWeb --> PodWeb["Pod: skillhub-web"]
SvcServer --> PodServer["Pod: skillhub-server"]
subgraph "监控"
Prom["Prometheus"]
Graf["Grafana"]
end
PodServer --> Act["/actuator/prometheus 指标端点"]
Act --> Prom
Prom --> Graf
```

图表来源
- [ingress.yaml:1-27](file://deploy/k8s/base/ingress.yaml#L1-L27)
- [skillhub-ingress.yaml:1-33](file://deploy/skillhub-ingress.yaml#L1-L33)
- [services.yaml:1-42](file://deploy/k8s/base/services.yaml#L1-L42)
- [backend-deployment.yaml:1-161](file://deploy/k8s/base/backend-deployment.yaml#L1-L161)
- [frontend-deployment.yaml:1-39](file://deploy/k8s/base/frontend-deployment.yaml#L1-L39)
- [prometheus.yml:1-11](file://monitoring/prometheus.yml#L1-L11)

## 详细组件分析

### Ingress控制器配置
- 路由规则
  - 域名：skills.example.com
  - 路径前缀映射：
    - /api → 后端服务 skillhub-server:8080
    - / → 前端服务 skillhub-web:80
- 安全与限流注解
  - RPS限制、突发倍数、连接数限制
  - 自定义server-snippet对特定路径组启用更细粒度的限流
- Ingress类
  - 指定ingressClassName为nginx

```mermaid
flowchart TD
Start(["请求进入"]) --> Host["匹配 Host: skills.example.com"]
Host --> PathAPI{"路径是否以 /api 开头？"}
PathAPI --> |是| ToServer["转发到 Service: skillhub-server:8080"]
PathAPI --> |否| PathRoot{"路径是否以 / 开头？"}
PathRoot --> |是| ToWeb["转发到 Service: skillhub-web:80"]
PathRoot --> |否| NotFound["返回 404"]
ToServer --> End(["完成"])
ToWeb --> End
NotFound --> End
```

图表来源
- [ingress.yaml:10-26](file://deploy/k8s/base/ingress.yaml#L10-L26)
- [skillhub-ingress.yaml:16-32](file://deploy/skillhub-ingress.yaml#L16-L32)

章节来源
- [ingress.yaml:1-27](file://deploy/k8s/base/ingress.yaml#L1-L27)
- [skillhub-ingress.yaml:1-33](file://deploy/skillhub-ingress.yaml#L1-L33)

### TLS证书管理与域名解析
- 域名解析
  - 将skills.example.com解析至Ingress控制器对外IP或LoadBalancer地址
- TLS证书
  - 建议通过Ingress TLS字段或外部证书管理（如cert-manager）自动签发与续期
  - 在生产环境务必启用HTTPS并强制重定向

[本节为通用实践说明，不直接分析具体文件]

### Prometheus监控配置
- 指标采集
  - Job名称：skillhub-backend
  - 指标端点：/actuator/prometheus
  - 目标：host.docker.internal:8080（开发环境示例）
- 采集间隔
  - 全局抓取间隔与评估间隔均为15秒

```mermaid
sequenceDiagram
participant P as "Prometheus"
participant S as "后端容器"
participant A as "Actuator 指标端点"
P->>S : "定时拉取 /actuator/prometheus"
S->>A : "读取 Micrometer 指标"
A-->>S : "返回指标文本"
S-->>P : "返回指标响应"
```

图表来源
- [prometheus.yml:5-10](file://monitoring/prometheus.yml#L5-L10)
- [SkillHubMetrics.java:1-45](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java#L1-L45)

章节来源
- [prometheus.yml:1-11](file://monitoring/prometheus.yml#L1-L11)
- [SkillHubMetrics.java:1-45](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java#L1-L45)

### Grafana集成与可视化
- Grafana容器通过docker-compose启动，端口映射3001:3000
- Prometheus作为数据源，Grafana依赖Prometheus提供指标
- 建议在Grafana中创建仪表板，展示后端关键指标（如登录、发布、下载等）

章节来源
- [docker-compose.monitoring.yml:1-18](file://monitoring/docker-compose.monitoring.yml#L1-L18)

### 服务发现、负载均衡与高可用
- 服务发现
  - Service通过selector选择对应Pod，实现服务发现与负载均衡
- 负载均衡
  - Service默认ClusterIP，Ingress作为入口；可结合Ingress注解实现会话亲和或速率限制
- 高可用
  - 增加Deployment副本数（当前示例为1），确保多副本部署
  - 结合就绪/存活探针保障健康检查

```mermaid
classDiagram
class Service {
+name
+selector
+ports
}
class Deployment {
+replicas
+template
+selector
}
class Pod {
+containerPorts
+probes
}
Deployment --> Pod : "创建"
Service --> Pod : "选择标签"
```

图表来源
- [services.yaml:1-42](file://deploy/k8s/base/services.yaml#L1-L42)
- [backend-deployment.yaml:1-161](file://deploy/k8s/base/backend-deployment.yaml#L1-L161)
- [frontend-deployment.yaml:1-39](file://deploy/k8s/base/frontend-deployment.yaml#L1-L39)

章节来源
- [services.yaml:1-42](file://deploy/k8s/base/services.yaml#L1-L42)
- [backend-deployment.yaml:1-161](file://deploy/k8s/base/backend-deployment.yaml#L1-L161)
- [frontend-deployment.yaml:1-39](file://deploy/k8s/base/frontend-deployment.yaml#L1-L39)

### 环境覆盖与基础设施
- with-infra：内置PostgreSQL与Redis，便于快速试用
- external：使用外部数据库，需在ConfigMap与Secret中更新连接信息

章节来源
- [with-infra kustomization.yaml:1-17](file://deploy/k8s/overlays/with-infra/kustomization.yaml#L1-L17)
- [external kustomization.yaml:1-16](file://deploy/k8s/overlays/external/kustomization.yaml#L1-L16)
- [configmap.yaml:1-45](file://deploy/k8s/base/configmap.yaml#L1-L45)
- [secret.yaml.example:1-32](file://deploy/k8s/base/secret.yaml.example#L1-L32)

## 依赖关系分析
- Ingress依赖Service进行后端转发
- Service依赖Deployment的Pod标签选择器
- 后端容器通过Actuator暴露Micrometer指标供Prometheus抓取
- 监控编排通过docker-compose启动Prometheus与Grafana

```mermaid
graph LR
ING["Ingress"] --> SVCW["Service: skillhub-web"]
ING --> SVCS["Service: skillhub-server"]
SVCW --> PODW["Pod: skillhub-web"]
SVCS --> PODS["Pod: skillhub-server"]
PODS --> METRICS["/actuator/prometheus"]
METRICS --> PROM["Prometheus"]
PROM --> GRAF["Grafana"]
```

图表来源
- [ingress.yaml:1-27](file://deploy/k8s/base/ingress.yaml#L1-L27)
- [services.yaml:1-42](file://deploy/k8s/base/services.yaml#L1-L42)
- [backend-deployment.yaml:1-161](file://deploy/k8s/base/backend-deployment.yaml#L1-L161)
- [prometheus.yml:1-11](file://monitoring/prometheus.yml#L1-L11)
- [docker-compose.monitoring.yml:1-18](file://monitoring/docker-compose.monitoring.yml#L1-L18)

章节来源
- [ingress.yaml:1-27](file://deploy/k8s/base/ingress.yaml#L1-L27)
- [services.yaml:1-42](file://deploy/k8s/base/services.yaml#L1-L42)
- [backend-deployment.yaml:1-161](file://deploy/k8s/base/backend-deployment.yaml#L1-L161)
- [prometheus.yml:1-11](file://monitoring/prometheus.yml#L1-L11)
- [docker-compose.monitoring.yml:1-18](file://monitoring/docker-compose.monitoring.yml#L1-L18)

## 性能考量
- Ingress限流
  - 通过RPS、连接数与自定义server-snippet对关键路径进行限流，避免突发流量冲击
- 探针与健康检查
  - 后端与前端均配置就绪/存活探针，提升滚动升级与故障恢复能力
- 指标采集
  - 合理设置抓取间隔，避免过高的采集频率造成后端压力

章节来源
- [skillhub-ingress.yaml:5-12](file://deploy/skillhub-ingress.yaml#L5-L12)
- [backend-deployment.yaml:145-156](file://deploy/k8s/base/backend-deployment.yaml#L145-L156)
- [frontend-deployment.yaml:27-38](file://deploy/k8s/base/frontend-deployment.yaml#L27-L38)
- [prometheus.yml:1-3](file://monitoring/prometheus.yml#L1-L3)

## 故障排查指南
- 访问异常
  - 检查Ingress规则与域名解析是否正确
  - 确认Service端口与后端容器端口一致
- 指标不可见
  - 确认后端已暴露/actuator/prometheus端点
  - 检查Prometheus目标与网络连通性
- 健康检查失败
  - 查看探针路径与端口配置，确认容器内进程正常运行

章节来源
- [ingress.yaml:1-27](file://deploy/k8s/base/ingress.yaml#L1-L27)
- [services.yaml:1-42](file://deploy/k8s/base/services.yaml#L1-L42)
- [backend-deployment.yaml:145-156](file://deploy/k8s/base/backend-deployment.yaml#L145-L156)
- [frontend-deployment.yaml:27-38](file://deploy/k8s/base/frontend-deployment.yaml#L27-L38)
- [prometheus.yml:1-11](file://monitoring/prometheus.yml#L1-L11)

## 结论
本文档梳理了SkillHub在Kubernetes中的Ingress路由与安全策略、服务发现与负载均衡、以及基于Prometheus/Grafana的监控体系。建议在生产环境中补充TLS与证书管理、完善告警规则与仪表板，并根据业务流量调整Ingress限流参数与后端副本规模，持续优化可观测性与稳定性。

## 附录
- 关键端点与职责
  - /actuator/prometheus：后端指标端点
  - /actuator/health：健康检查端点
  - /nginx-health：前端Nginx健康检查端点
- 建议的后续步骤
  - 引入cert-manager管理证书
  - 在Grafana中创建关键业务指标仪表板
  - 配置Prometheus告警规则并接入通知渠道

章节来源
- [backend-deployment.yaml:145-156](file://deploy/k8s/base/backend-deployment.yaml#L145-L156)
- [frontend-deployment.yaml:27-38](file://deploy/k8s/base/frontend-deployment.yaml#L27-L38)
- [SkillHubMetrics.java:1-45](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java#L1-L45)