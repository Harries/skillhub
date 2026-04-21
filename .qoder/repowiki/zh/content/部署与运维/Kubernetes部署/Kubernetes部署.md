# Kubernetes部署

<cite>
**本文引用的文件**
- [deploy/k8s/base/kustomization.yaml](file://deploy/k8s/base/kustomization.yaml)
- [deploy/k8s/base/backend-deployment.yaml](file://deploy/k8s/base/backend-deployment.yaml)
- [deploy/k8s/base/frontend-deployment.yaml](file://deploy/k8s/base/frontend-deployment.yaml)
- [deploy/k8s/base/scanner-deployment.yaml](file://deploy/k8s/base/scanner-deployment.yaml)
- [deploy/k8s/base/services.yaml](file://deploy/k8s/base/services.yaml)
- [deploy/k8s/base/configmap.yaml](file://deploy/k8s/base/configmap.yaml)
- [deploy/k8s/base/secret.yaml.example](file://deploy/k8s/base/secret.yaml.example)
- [deploy/k8s/base/ingress.yaml](file://deploy/k8s/base/ingress.yaml)
- [deploy/k8s/overlays/with-infra/kustomization.yaml](file://deploy/k8s/overlays/with-infra/kustomization.yaml)
- [deploy/k8s/overlays/with-infra/postgres-statefulset.yaml](file://deploy/k8s/overlays/with-infra/postgres-statefulset.yaml)
- [deploy/k8s/overlays/with-infra/redis-statefulset.yaml](file://deploy/k8s/overlays/with-infra/redis-statefulset.yaml)
- [deploy/k8s/overlays/external/kustomization.yaml](file://deploy/k8s/overlays/external/kustomization.yaml)
- [deploy/k8s/README.md](file://deploy/k8s/README.md)
- [deploy/skillhub-ingress.yaml](file://deploy/skillhub-ingress.yaml)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与容量规划](#性能与容量规划)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本指南面向在Kubernetes上部署SkillHub的运维与开发人员，基于仓库中的Kustomize配置，系统性说明以下内容：
- Kustomization配置结构与环境分离策略
- 基础部署配置：Deployment、Service、ConfigMap、Secret
- 环境覆盖：with-infra（内置数据库与缓存）与external（外部数据库）
- 持久化存储、Ingress路由与限流策略
- Helm Chart使用建议与自定义参数
- Pod安全策略、资源配额与自动扩缩容
- 滚动更新、蓝绿与金丝雀发布实践

## 项目结构
SkillHub的Kubernetes部署采用Kustomize的“base + overlays”结构：
- base：所有环境共享的基础资源（Deployment、Service、ConfigMap、Secret、Ingress等）
- overlays：
  - with-infra：在集群内同时部署PostgreSQL与Redis（StatefulSet），适合全新环境
  - external：仅复用外部数据库与缓存，适合已有基础设施的环境

```mermaid
graph TB
subgraph "命名空间 skillhub"
subgraph "基础层 base"
K["kustomization.yaml"]
CM["ConfigMap(skillhub-config)"]
SEC["Secret(skillhub-secret)"]
SVC["Services.yaml"]
BE["backend-deployment.yaml"]
FE["frontend-deployment.yaml"]
SC["scanner-deployment.yaml"]
IN["ingress.yaml"]
end
subgraph "覆盖层 overlays"
WI["with-infra/kustomization.yaml"]
PG["postgres-statefulset.yaml"]
RD["redis-statefulset.yaml"]
EX["external/kustomization.yaml"]
end
end
WI --> PG
WI --> RD
WI --> K
EX --> K
K --> CM
K --> SEC
K --> SVC
K --> BE
K --> FE
K --> SC
K --> IN
```

**图表来源**
- [deploy/k8s/base/kustomization.yaml:1-27](file://deploy/k8s/base/kustomization.yaml#L1-L27)
- [deploy/k8s/overlays/with-infra/kustomization.yaml:1-17](file://deploy/k8s/overlays/with-infra/kustomization.yaml#L1-L17)
- [deploy/k8s/overlays/external/kustomization.yaml:1-16](file://deploy/k8s/overlays/external/kustomization.yaml#L1-L16)

**章节来源**
- [deploy/k8s/README.md:12-34](file://deploy/k8s/README.md#L12-L34)

## 核心组件
- 命名空间与标签
  - 基础命名空间：skillhub
  - 公共标签：app.kubernetes.io/part-of=skillhub；app.kubernetes.io/managed-by=kustomize
- 资源清单
  - ConfigMap：集中存放非敏感配置（Redis、存储、扫描器、会话等）
  - Secret：存放敏感配置（数据库连接、管理员密码、OAuth、LLM等）
  - Services：暴露后端API、前端Web、扫描器服务
  - Deployments：后端、前端、扫描器
  - Ingress：统一入口与路由规则

**章节来源**
- [deploy/k8s/base/kustomization.yaml:5-27](file://deploy/k8s/base/kustomization.yaml#L5-L27)
- [deploy/k8s/base/configmap.yaml:1-45](file://deploy/k8s/base/configmap.yaml#L1-L45)
- [deploy/k8s/base/secret.yaml.example:1-32](file://deploy/k8s/base/secret.yaml.example#L1-L32)
- [deploy/k8s/base/services.yaml:1-42](file://deploy/k8s/base/services.yaml#L1-L42)
- [deploy/k8s/base/backend-deployment.yaml:1-161](file://deploy/k8s/base/backend-deployment.yaml#L1-L161)
- [deploy/k8s/base/frontend-deployment.yaml:1-39](file://deploy/k8s/base/frontend-deployment.yaml#L1-L39)
- [deploy/k8s/base/scanner-deployment.yaml:1-49](file://deploy/k8s/base/scanner-deployment.yaml#L1-L49)
- [deploy/k8s/base/ingress.yaml:1-27](file://deploy/k8s/base/ingress.yaml#L1-L27)

## 架构总览
下图展示SkillHub在Kubernetes中的典型部署拓扑，以及with-infra与external两种环境的差异。

```mermaid
graph TB
subgraph "skillhub 命名空间"
FE["skillhub-web<br/>前端容器 :80"]
BE["skillhub-server<br/>后端容器 :8080"]
SC["skillhub-scanner<br/>扫描器容器 :8000"]
subgraph "可选内置基础设施with-infra"
PG["PostgreSQL<br/>:5432"]
RD["Redis<br/>:6379"]
end
PVC1["PVC skillhub-storage-pvc<br/>10Gi"]
PVC2["PVC postgres-data-0<br/>10Gi"]
PVC3["PVC redis-data-0<br/>5Gi"]
end
FE --> |"HTTP"| BE
BE --> |"DB/Cache"| PG
BE --> |"缓存"| RD
BE -.->|"文件存储"| PVC1
PG -.->|"数据持久化"| PVC2
RD -.->|"数据持久化"| PVC3
```

**图表来源**
- [deploy/k8s/base/backend-deployment.yaml:1-161](file://deploy/k8s/base/backend-deployment.yaml#L1-L161)
- [deploy/k8s/base/frontend-deployment.yaml:1-39](file://deploy/k8s/base/frontend-deployment.yaml#L1-L39)
- [deploy/k8s/base/scanner-deployment.yaml:1-49](file://deploy/k8s/base/scanner-deployment.yaml#L1-L49)
- [deploy/k8s/base/configmap.yaml:36-45](file://deploy/k8s/base/configmap.yaml#L36-L45)
- [deploy/k8s/overlays/with-infra/postgres-statefulset.yaml:1-87](file://deploy/k8s/overlays/with-infra/postgres-statefulset.yaml#L1-L87)
- [deploy/k8s/overlays/with-infra/redis-statefulset.yaml:1-76](file://deploy/k8s/overlays/with-infra/redis-statefulset.yaml#L1-L76)

## 详细组件分析

### 基础部署配置（base）
- ConfigMap（skillhub-config）
  - 非敏感配置集中管理，包括Redis地址/端口、存储路径与提供方、扫描器开关与URL、会话Cookie安全标志等
  - 提供PersistentVolumeClaim声明，用于技能文件存储
- Secret（skillhub-secret）
  - 敏感配置集中管理，包括数据库连接URL、用户名、密码、默认管理员密码、可选的OAuth与LLM配置
- Services
  - skillhub-server：后端API服务（8080）
  - skillhub-web：前端Web服务（80）
  - skillhub-scanner：扫描器服务（8000）
- Deployments
  - 后端：通过envFrom从ConfigMap/Secret注入运行时配置，并挂载PVC进行文件存储
  - 前端：通过环境变量指向后端上游地址，提供健康探针
  - 扫描器：注入LLM相关可选配置，提供健康探针
- Ingress
  - 支持按路径将/api路由至后端、/路由至前端
  - 可选的独立Ingress（deploy/skillhub-ingress.yaml）提供RPS/连接数限制与特定路径的限流片段

**章节来源**
- [deploy/k8s/base/configmap.yaml:1-45](file://deploy/k8s/base/configmap.yaml#L1-L45)
- [deploy/k8s/base/secret.yaml.example:1-32](file://deploy/k8s/base/secret.yaml.example#L1-L32)
- [deploy/k8s/base/services.yaml:1-42](file://deploy/k8s/base/services.yaml#L1-L42)
- [deploy/k8s/base/backend-deployment.yaml:1-161](file://deploy/k8s/base/backend-deployment.yaml#L1-L161)
- [deploy/k8s/base/frontend-deployment.yaml:1-39](file://deploy/k8s/base/frontend-deployment.yaml#L1-L39)
- [deploy/k8s/base/scanner-deployment.yaml:1-49](file://deploy/k8s/base/scanner-deployment.yaml#L1-L49)
- [deploy/k8s/base/ingress.yaml:1-27](file://deploy/k8s/base/ingress.yaml#L1-L27)
- [deploy/skillhub-ingress.yaml:1-33](file://deploy/skillhub-ingress.yaml#L1-L33)

### 环境覆盖配置（overlays）

#### with-infra（内置数据库与缓存）
- 覆盖要点
  - 引入PostgreSQL与Redis的StatefulSet与对应Service
  - 通过labels区分部署类型（with-infra）
- 配置影响
  - 后端无需修改数据库地址，直接使用内置服务名
  - Redis地址/端口由ConfigMap控制，保持默认即可

```mermaid
flowchart TD
Start(["应用 with-infra"]) --> ApplyBase["应用 base 资源"]
ApplyBase --> AddPG["部署 Postgres StatefulSet"]
ApplyBase --> AddRD["部署 Redis StatefulSet"]
AddPG --> Done(["完成"])
AddRD --> Done
```

**图表来源**
- [deploy/k8s/overlays/with-infra/kustomization.yaml:1-17](file://deploy/k8s/overlays/with-infra/kustomization.yaml#L1-L17)
- [deploy/k8s/overlays/with-infra/postgres-statefulset.yaml:1-87](file://deploy/k8s/overlays/with-infra/postgres-statefulset.yaml#L1-L87)
- [deploy/k8s/overlays/with-infra/redis-statefulset.yaml:1-76](file://deploy/k8s/overlays/with-infra/redis-statefulset.yaml#L1-L76)

**章节来源**
- [deploy/k8s/overlays/with-infra/kustomization.yaml:1-17](file://deploy/k8s/overlays/with-infra/kustomization.yaml#L1-L17)
- [deploy/k8s/overlays/with-infra/postgres-statefulset.yaml:1-87](file://deploy/k8s/overlays/with-infra/postgres-statefulset.yaml#L1-L87)
- [deploy/k8s/overlays/with-infra/redis-statefulset.yaml:1-76](file://deploy/k8s/overlays/with-infra/redis-statefulset.yaml#L1-L76)

#### external（外部数据库）
- 覆盖要点
  - 仅应用base资源
  - 通过修改base/configmap.yaml与base/secret.yaml，将数据库与缓存指向外部实例
- 配置影响
  - 后端使用外部数据库URL与凭据
  - Redis地址/端口指向外部实例

```mermaid
flowchart TD
Start(["应用 external"]) --> EditCM["编辑 base/configmap.yaml<br/>调整 Redis 地址/端口"]
EditCM --> EditSEC["编辑 base/secret.yaml<br/>调整数据库URL/凭据"]
EditSEC --> ApplyBase["应用 base 资源"]
ApplyBase --> Done(["完成"])
```

**图表来源**
- [deploy/k8s/overlays/external/kustomization.yaml:1-16](file://deploy/k8s/overlays/external/kustomization.yaml#L1-L16)
- [deploy/k8s/base/configmap.yaml:1-45](file://deploy/k8s/base/configmap.yaml#L1-L45)
- [deploy/k8s/base/secret.yaml.example:1-32](file://deploy/k8s/base/secret.yaml.example#L1-L32)

**章节来源**
- [deploy/k8s/overlays/external/kustomization.yaml:1-16](file://deploy/k8s/overlays/external/kustomization.yaml#L1-L16)

### 持久化存储
- 技能文件存储
  - PVC名称：skillhub-storage-pvc
  - 容量：10Gi
  - 访问模式：ReadWriteOnce
  - 后端容器挂载该PVC以保存技能文件
- 内置数据库与缓存
  - PostgreSQL：PVC postgres-data-0，10Gi
  - Redis：PVC redis-data-0，5Gi
- 存储提供方
  - 默认本地存储（local）
  - 生产建议切换为S3/OSS，需在ConfigMap中设置provider并在Secret中补充S3凭据

**章节来源**
- [deploy/k8s/base/configmap.yaml:36-45](file://deploy/k8s/base/configmap.yaml#L36-L45)
- [deploy/k8s/overlays/with-infra/postgres-statefulset.yaml:63-71](file://deploy/k8s/overlays/with-infra/postgres-statefulset.yaml#L63-L71)
- [deploy/k8s/overlays/with-infra/redis-statefulset.yaml:52-60](file://deploy/k8s/overlays/with-infra/redis-statefulset.yaml#L52-L60)
- [deploy/k8s/README.md:197-227](file://deploy/k8s/README.md#L197-L227)

### Ingress路由与负载均衡
- 基础Ingress
  - 将/路由至前端服务，/api路由至后端服务
  - 支持代理体大小配置
- 独立Ingress（deploy/skillhub-ingress.yaml）
  - 提供RPS/连接数限制、burst配置
  - 对特定路径（如认证、搜索、下载、命名空间相关接口）进行限流片段配置
- 负载均衡
  - Service为ClusterIP，Ingress作为入口，实现四层/七层负载均衡

**章节来源**
- [deploy/k8s/base/ingress.yaml:1-27](file://deploy/k8s/base/ingress.yaml#L1-L27)
- [deploy/skillhub-ingress.yaml:1-33](file://deploy/skillhub-ingress.yaml#L1-L33)

### Helm Chart使用建议
- 当前仓库未提供Helm Chart，但可基于现有Kustomize结构进行迁移或并行使用
- 建议将base资源抽象为Helm Chart的模板，overlays映射为不同release values
- 关键参数
  - 镜像tag与pullPolicy
  - ConfigMap/Secret键值
  - Service类型（ClusterIP/LoadBalancer/Ingress）
  - 资源requests/limits
  - 探针与副本数
- 自定义参数示例（概念性说明）
  - image.server.tag、image.web.tag、image.scanner.tag
  - config.redis.host、config.redis.port
  - secret.datasource.url、secret.datasource.username、secret.datasource.password
  - ingress.enabled、ingress.host、ingress.annotations

[本节为通用实践建议，不直接分析具体文件，故无“章节来源”]

## 依赖关系分析
- 组件耦合
  - 后端依赖数据库与缓存；当使用with-infra时，依赖内置PostgreSQL与Redis；当使用external时，依赖外部实例
  - 前端依赖后端API；通过环境变量指定上游地址
  - 扫描器可选启用，后端按配置决定是否调用
- 外部依赖
  - 默认StorageClass用于PVC绑定
  - Nginx Ingress Controller用于域名访问与限流

```mermaid
graph LR
FE["skillhub-web"] --> BE["skillhub-server"]
BE --> DB["PostgreSQL/外部DB"]
BE --> RC["Redis/外部Redis"]
BE -.-> ST["PVC skillhub-storage-pvc"]
IN["Ingress"] --> FE
IN --> BE
```

**图表来源**
- [deploy/k8s/base/frontend-deployment.yaml:22-23](file://deploy/k8s/base/frontend-deployment.yaml#L22-L23)
- [deploy/k8s/base/backend-deployment.yaml:29-43](file://deploy/k8s/base/backend-deployment.yaml#L29-L43)
- [deploy/k8s/base/configmap.yaml:9-10](file://deploy/k8s/base/configmap.yaml#L9-L10)
- [deploy/k8s/base/ingress.yaml:10-26](file://deploy/k8s/base/ingress.yaml#L10-L26)

**章节来源**
- [deploy/k8s/README.md:134-162](file://deploy/k8s/README.md#L134-L162)

## 性能与容量规划
- 资源配额与请求
  - 建议为各容器设置合理的requests/limits，避免资源抢占
  - PostgreSQL与Redis在with-infra场景下应预留CPU与内存，确保稳定性
- 水平扩展
  - 前端与后端可提升replicas数量，结合Service与Ingress实现水平扩展
  - 扫描器可按并发需求调整副本数
- 存储容量
  - 根据技能文件规模与保留策略评估PVC容量
  - 建议定期清理与归档，避免PVC持续增长
- 网络与限流
  - 使用独立Ingress的限流配置保护后端API
  - 对热点接口（搜索、下载）进行限流与缓存优化

[本节提供通用指导，不直接分析具体文件，故无“章节来源”]

## 故障排查指南
- Pod状态异常
  - 检查PVC是否绑定成功与节点资源是否充足
  - 查看Pod事件描述定位问题
- 镜像拉取失败
  - 若使用私有镜像仓库，需创建镜像拉取密钥并关联到ServiceAccount
- 数据库连接失败
  - 核对Secret中的数据库URL、用户名、密码
  - 检查PostgreSQL容器日志与就绪探针状态
- 日志查看
  - 后端、前端、扫描器的日志可通过标签选择器查看
- 清理
  - 通过Kustomize删除所有资源后，可删除命名空间

**章节来源**
- [deploy/k8s/README.md:255-310](file://deploy/k8s/README.md#L255-L310)

## 结论
本指南基于仓库内的Kustomize配置，给出了SkillHub在Kubernetes上的部署路径、环境分离策略与运维要点。通过base与overlays的组合，既能快速完成内置数据库与缓存的全栈部署，也能灵活对接外部基础设施。配合合理的资源配额、存储规划与Ingress限流，可满足从开发测试到生产的多样化需求。

## 附录

### 快速部署步骤（摘要）
- 创建命名空间
- 准备Secret（复制示例并填写敏感信息）
- 选择部署方式
  - with-infra：内置数据库与缓存
  - external：使用外部数据库与缓存
- 验证与访问
  - 等待Pod就绪
  - 本地端口转发或配置Ingress域名访问

**章节来源**
- [deploy/k8s/README.md:36-133](file://deploy/k8s/README.md#L36-L133)

### 滚动更新、蓝绿与金丝雀发布（实践建议）
- 滚动更新
  - 通过Deployment的滚动更新策略（maxUnavailable、maxSurge）控制变更节奏
- 蓝绿发布
  - 使用两个完全相同的Deployment，通过Service切换目标标签实现流量切换
- 金丝雀发布
  - 通过多副本并逐步增加新版本副本数，结合探针与监控观察指标

[本节为通用实践建议，不直接分析具体文件，故无“章节来源”]