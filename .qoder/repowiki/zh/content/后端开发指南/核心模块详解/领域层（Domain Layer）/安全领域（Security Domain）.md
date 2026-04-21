# 安全领域（Security Domain）

<cite>
**本文引用的文件**
- [security-scanning.md](file://docs/security-scanning.md)
- [security.md](file://document/docs/04-developer/architecture/security.md)
- [configuration.md](file://scanner/docs/configuration.md)
- [README.md](file://scanner/README.md)
- [SecurityAudit.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityAudit.java)
- [ScannerType.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/ScannerType.java)
- [SecurityVerdict.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityVerdict.java)
- [SecurityScanResponse.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityScanResponse.java)
- [V35__security_audit.sql](file://server/skillhub-app/src/main/resources/db/migration/V35__security_audit.sql)
- [AbstractStreamConsumer.java](file://server/skillhub-app/src/main/java/com/redis/stream/AbstractStreamConsumer.java)
- [RedissonScanTaskProducer.java](file://server/skillhub-app/src/main/java/com/redis/stream/RedissonScanTaskProducer.java)
- [RedissonScanTaskProducerTest.java](file://server/skillhub-app/src/test/java/com/redis/stream/RedissonScanTaskProducerTest.java)
- [RedissonScanTaskProducerLoggingTest.java](file://server/skillhub-app/src/test/java/com/redis/stream/RedissonScanTaskProducerLoggingTest.java)
- [scanner-deployment.yaml](file://deploy/k8s/base/scanner-deployment.yaml)
- [backend-deployment.yaml](file://deploy/k8s/base/backend-deployment.yaml)
- [services.yaml](file://deploy/k8s/base/services.yaml)
- [configmap.yaml](file://deploy/k8s/base/configmap.yaml)
- [scanner.md](file://docs/skillhub/en/guide/scanner.md)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 引言
本文件面向安全领域（Security Domain），系统化梳理 SkillHub 的安全扫描能力与审计体系，重点覆盖以下方面：
- 威胁检测机制与扫描类型
- 扫描任务管理与执行策略
- 安全审计模型、发现记录与风险评估流程
- 扫描器集成方式与配置要点
- 生产者-消费者模式、队列与并发控制
- 安全发现的严重性分级、修复建议与状态跟踪
- 设计原则、合规要求与安全最佳实践

## 项目结构
安全域横跨“前端展示”、“后端应用”、“基础设施”与“扫描器服务”四层，采用“发布即扫描”的自动化流水线，结合 Redis Streams 实现异步任务编排。

```mermaid
graph TB
subgraph "前端"
FE["前端组件<br/>安全审计展示"]
end
subgraph "后端"
PUB["发布服务<br/>SkillPublishService"]
SVC["安全扫描服务<br/>SecurityScanService"]
CONSUMER["扫描任务消费者<br/>ScanTaskConsumer"]
API["审计查询接口<br/>GET /api/.../security-audit"]
end
subgraph "基础设施"
REDIS["Redis Streams<br/>key=skillhub:scan:requests<br/>group=skillhub-scanners"]
end
subgraph "扫描器"
SCANNER["Cisco skill-scanner"]
end
FE --> API
PUB --> SVC
SVC --> REDIS
REDIS --> CONSUMER
CONSUMER --> SCANNER
SCANNER --> REDIS
REDIS --> SVC
SVC --> API
```

图表来源
- [security-scanning.md:1-17](file://docs/security-scanning.md#L1-L17)
- [README.md:34-52](file://scanner/README.md#L34-L52)
- [AbstractStreamConsumer.java:130-137](file://server/skillhub-app/src/main/java/com/redis/stream/AbstractStreamConsumer.java#L130-L137)
- [RedissonScanTaskProducer.java:34-50](file://server/skillhub-app/src/main/java/com/redis/stream/RedissonScanTaskProducer.java#L34-L50)

章节来源
- [security-scanning.md:1-17](file://docs/security-scanning.md#L1-L17)
- [security.md:9-28](file://document/docs/04-developer/architecture/security.md#L9-L28)

## 核心组件
- 安全审计实体与数据库表
  - 实体类：记录扫描 ID、扫描器类型、判定结果、是否安全、最高严重级别、发现数量、JSON 化发现详情、耗时、扫描时间戳与创建时间等；支持软删除。
  - 数据库迁移：创建 security_audit 表及索引，确保按版本、类型与最新记录的高效查询。
- 扫描器类型枚举：当前支持 skill-scanner，预留 custom。
- 判定结果枚举：SAFE、SUSPICIOUS、DANGEROUS、BLOCKED。
- 扫描响应模型：封装 scanId、verdict、findingsCount、maxSeverity、findings、scanDurationSeconds。
- 队列与任务：Redis Streams 作为消息总线，ScanTaskProducer 写入任务，ScanTaskConsumer 消费并调用扫描器。

章节来源
- [SecurityAudit.java:18-190](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityAudit.java#L18-L190)
- [V35__security_audit.sql:1-36](file://server/skillhub-app/src/main/resources/db/migration/V35__security_audit.sql#L1-L36)
- [ScannerType.java:7-36](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/ScannerType.java#L7-L36)
- [SecurityVerdict.java:3-8](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityVerdict.java#L3-L8)
- [SecurityScanResponse.java:5-12](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityScanResponse.java#L5-L12)

## 架构总览
安全扫描链路由“发布触发 → 任务入队 → 消费执行 → 结果入库 → 审计查询”构成，前端通过后端 API 获取审计详情。

```mermaid
sequenceDiagram
participant Dev as "开发者"
participant Pub as "发布服务"
participant Svc as "安全扫描服务"
participant Q as "Redis Streams"
participant C as "扫描任务消费者"
participant A as "Cisco skill-scanner"
participant DB as "数据库"
Dev->>Pub : "提交技能包"
Pub->>Svc : "触发扫描若启用"
Svc->>Q : "写入ScanTask"
Q-->>C : "拉取消息"
C->>A : "调用扫描接口"
A-->>C : "返回扫描结果"
C->>Svc : "回填审计记录"
Svc->>DB : "持久化security_audit"
Dev->>Svc : "查询安全审计"
Svc-->>Dev : "返回审计详情"
```

图表来源
- [security-scanning.md:8-16](file://docs/security-scanning.md#L8-L16)
- [README.md:34-52](file://scanner/README.md#L34-L52)
- [AbstractStreamConsumer.java:130-137](file://server/skillhub-app/src/main/java/com/redis/stream/AbstractStreamConsumer.java#L130-L137)
- [RedissonScanTaskProducer.java:34-50](file://server/skillhub-app/src/main/java/com/redis/stream/RedissonScanTaskProducer.java#L34-L50)

## 详细组件分析

### 组件一：安全审计模型与数据库
- 数据模型
  - 关键字段：skill_version_id、scan_id、scanner_type、verdict、is_safe、max_severity、findings_count、findings(JSONB)、scan_duration_seconds、scanned_at、created_at、deleted_at。
  - 默认值与约束：verdict 默认 SUSPICIOUS，is_safe 默认 false，findings 默认空数组，软删除保留历史。
- 索引设计
  - 版本活跃审计查询索引
  - 按判定结果查询索引
  - 版本+扫描器类型+最新记录索引
- 用途
  - 存储每次扫描的完整结果，支撑前端展示与后续人工复核。

```mermaid
erDiagram
SECURITY_AUDIT {
bigint id PK
bigint skill_version_id FK
varchar scan_id
varchar scanner_type
varchar verdict
boolean is_safe
varchar max_severity
int findings_count
jsonb findings
double scan_duration_seconds
timestamp scanned_at
timestamp created_at
timestamp deleted_at
}
```

图表来源
- [V35__security_audit.sql:5-19](file://server/skillhub-app/src/main/resources/db/migration/V35__security_audit.sql#L5-L19)

章节来源
- [SecurityAudit.java:18-190](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityAudit.java#L18-L190)
- [V35__security_audit.sql:1-36](file://server/skillhub-app/src/main/resources/db/migration/V35__security_audit.sql#L1-L36)

### 组件二：扫描任务生产者-消费者与队列管理
- 生产者
  - 将 ScanTask 写入 Redis Streams（key=skillhub:scan:requests），字段包含 taskId、versionId、skillPath 或 bundleKey、publisherId、createdAtMillis、metadata（如 scannerType）。
- 消费者
  - 基于 AbstractStreamConsumer 的消费循环，具备消费者组自动存在检测、挂起消息回收、重试与错误处理。
- 并发控制
  - 单线程消费者线程保证顺序处理；可配置挂起消息回收周期，避免消息长期阻塞。

```mermaid
flowchart TD
Start(["开始"]) --> Build["构建ScanTask字段集"]
Build --> Enqueue["写入Redis Streams"]
Enqueue --> Consume["消费者拉取消息"]
Consume --> Retry{"是否成功？"}
Retry --> |是| Ack["确认消息"]
Retry --> |否| Reclaim["挂起消息回收"]
Reclaim --> Consume
Ack --> End(["结束"])
```

图表来源
- [RedissonScanTaskProducer.java:34-50](file://server/skillhub-app/src/main/java/com/redis/stream/RedissonScanTaskProducer.java#L34-L50)
- [AbstractStreamConsumer.java:130-137](file://server/skillhub-app/src/main/java/com/redis/stream/AbstractStreamConsumer.java#L130-L137)

章节来源
- [RedissonScanTaskProducer.java:34-50](file://server/skillhub-app/src/main/java/com/redis/stream/RedissonScanTaskProducer.java#L34-L50)
- [RedissonScanTaskProducerTest.java:24-48](file://server/skillhub-app/src/test/java/com/redis/stream/RedissonScanTaskProducerTest.java#L24-L48)
- [RedissonScanTaskProducerLoggingTest.java:39-76](file://server/skillhub-app/src/test/java/com/redis/stream/RedissonScanTaskProducerLoggingTest.java#L39-L76)
- [AbstractStreamConsumer.java:99-137](file://server/skillhub-app/src/main/java/com/redis/stream/AbstractStreamConsumer.java#L99-L137)

### 组件三：扫描器集成与扫描类型
- 集成方式
  - 后端通过 HTTP 客户端调用 skill-scanner 的 /scan-upload 或 /scan 接口，支持 local 与 upload 两种模式。
  - 任务元数据包含 scannerType，便于区分不同扫描器。
- 扫描类型
  - 当前支持 skill-scanner；预留 custom。
- 运行模式
  - local：Scanner 直接访问本地文件系统（适用于共享卷场景）。
  - upload：通过 HTTP 上传压缩包（适用于分离部署）。

```mermaid
classDiagram
class ScannerType {
+SKILL_SCANNER
+CUSTOM
+fromValue(value)
}
class SecurityVerdict {
+SAFE
+SUSPICIOUS
+DANGEROUS
+BLOCKED
}
class SecurityAudit {
+id
+skillVersionId
+scanId
+scannerType
+verdict
+isSafe
+maxSeverity
+findingsCount
+findings
+scanDurationSeconds
+scannedAt
+createdAt
+deletedAt
}
class SecurityScanResponse {
+scanId
+verdict
+findingsCount
+maxSeverity
+findings
+scanDurationSeconds
}
SecurityAudit --> ScannerType : "使用"
SecurityAudit --> SecurityVerdict : "使用"
SecurityScanResponse --> SecurityVerdict : "使用"
```

图表来源
- [ScannerType.java:7-36](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/ScannerType.java#L7-L36)
- [SecurityVerdict.java:3-8](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityVerdict.java#L3-L8)
- [SecurityAudit.java:18-190](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityAudit.java#L18-L190)
- [SecurityScanResponse.java:5-12](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityScanResponse.java#L5-L12)

章节来源
- [security-scanning.md:18-31](file://docs/security-scanning.md#L18-L31)
- [README.md:34-52](file://scanner/README.md#L34-L52)
- [ScannerType.java:7-36](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/ScannerType.java#L7-L36)

### 组件四：风险评估与严重性分级
- 严重性分级
  - 通过 maxSeverity 字段记录最高风险等级；策略配置可设置 fail-on-severity 阈值。
- 判定流程
  - 基于扫描器输出的 findings 与阈值策略，计算最终 verdict 与 isSafe。
- 状态跟踪
  - 发布流程中版本状态在 SCANNING、PENDING_REVIEW、SCAN_FAILED 之间流转；即使扫描失败也会创建评审任务，避免阻塞。

```mermaid
flowchart TD
Start(["扫描完成"]) --> Parse["解析findings与统计"]
Parse --> Decide{"是否超过fail-on-severity？"}
Decide --> |是| VerdictDanger["verdict=DANGEROUS<br/>isSafe=false"]
Decide --> |否| VerdictSafe["verdict=SAFE<br/>isSafe=true"]
VerdictDanger --> Persist["持久化审计记录"]
VerdictSafe --> Persist
Persist --> Status["更新版本状态为PENDING_REVIEW或SCAN_FAILED"]
Status --> End(["结束"])
```

图表来源
- [configuration.md:266-286](file://scanner/docs/configuration.md#L266-L286)
- [security-scanning.md:125-132](file://docs/security-scanning.md#L125-L132)

章节来源
- [configuration.md:224-286](file://scanner/docs/configuration.md#L224-L286)
- [security-scanning.md:125-132](file://docs/security-scanning.md#L125-L132)

### 组件五：审计查询 API 与前端集成
- 查询接口
  - GET /api/v1/skills/{skillId}/versions/{versionId}/security-audit 返回 scanId、scannerType、verdict、isSafe、maxSeverity、findingsCount、findings、scanDurationSeconds、scannedAt、createdAt 等。
- 前端职责
  - 不应在现有评审详情中内嵌扫描数据，而应通过专用后端 API 获取审计详情。

章节来源
- [security-scanning.md:104-124](file://docs/security-scanning.md#L104-L124)

## 依赖分析
- 组件耦合
  - SecurityAudit 与 ScannerType、SecurityVerdict 强关联；与 skill_version 的外键关系确保审计与版本绑定。
  - 生产者与消费者通过 Redis Streams 解耦，提升可扩展性。
- 外部依赖
  - skill-scanner 服务（HTTP）、Redis（Streams）、PostgreSQL（审计表）。
- 配置依赖
  - 后端配置项（启用开关、base-url、mode、超时、重试次数、Stream 键与组）与 Kubernetes 部署清单（scanner-deployment、backend-deployment、services、configmap）共同决定运行形态。

```mermaid
graph LR
Producer["ScanTaskProducer"] --> Redis["Redis Streams"]
Consumer["ScanTaskConsumer"] --> Scanner["skill-scanner"]
Consumer --> DB["PostgreSQL"]
DB --> Audit["SecurityAudit"]
Audit --> API["审计查询API"]
API --> FE["前端"]
```

图表来源
- [RedissonScanTaskProducer.java:34-50](file://server/skillhub-app/src/main/java/com/redis/stream/RedissonScanTaskProducer.java#L34-L50)
- [AbstractStreamConsumer.java:130-137](file://server/skillhub-app/src/main/java/com/redis/stream/AbstractStreamConsumer.java#L130-L137)
- [V35__security_audit.sql:5-19](file://server/skillhub-app/src/main/resources/db/migration/V35__security_audit.sql#L5-L19)

章节来源
- [configuration.md:34-60](file://scanner/docs/configuration.md#L34-L60)
- [configmap.yaml](file://deploy/k8s/base/configmap.yaml)
- [scanner-deployment.yaml](file://deploy/k8s/base/scanner-deployment.yaml)
- [backend-deployment.yaml](file://deploy/k8s/base/backend-deployment.yaml)
- [services.yaml](file://deploy/k8s/base/services.yaml)

## 性能考虑
- 扫描速度与准确性的权衡
  - 仅启用元数据分析：快速但准确度较低；适合开发环境。
  - 启用行为分析与元数据：中等速度与准确度；适合测试环境。
  - 启用 LLM、AI Defense、VirusTotal 等：深度扫描，准确度最高；适合生产环境。
- 配置调优建议
  - 开发：禁用扫描或仅启用元数据分析。
  - 测试：启用行为分析与元数据分析。
  - 生产：启用多引擎并设置严格策略，使用 upload 模式以提升安全性。
- 超时与重试
  - 合理设置连接与读取超时，必要时减少 LLM 共识运行次数或禁用 LLM 分析以缓解超时。

章节来源
- [configuration.md:404-433](file://scanner/docs/configuration.md#L404-L433)
- [configuration.md:451-463](file://scanner/docs/configuration.md#L451-L463)
- [configuration.md:465-477](file://scanner/docs/configuration.md#L465-L477)

## 故障排查指南
- 连接失败
  - 检查 base-url 与网络连通性，确认 Scanner 服务健康。
- 扫描超时
  - 降低 LLM 共识运行次数或禁用 LLM 分析；增加超时配置。
- 失败率高
  - 提升 fail-on-severity 阈值或切换到宽松策略；检查扫描器日志与规则配置。
- 任务积压
  - 检查消费者组是否存在、挂起消息回收是否生效；确认消费者线程未被中断。

章节来源
- [configuration.md:437-477](file://scanner/docs/configuration.md#L437-L477)
- [security-scanning.md:125-132](file://docs/security-scanning.md#L125-L132)
- [AbstractStreamConsumer.java:103-112](file://server/skillhub-app/src/main/java/com/redis/stream/AbstractStreamConsumer.java#L103-L112)

## 结论
SkillHub 的安全域通过“发布即扫描”的自动化流水线，结合 Redis Streams 的生产者-消费者模型与 PostgreSQL 的审计存储，实现了对技能包的多引擎威胁检测与可追溯的风险评估。通过可配置的策略与运行模式，系统在开发、测试与生产环境中实现了性能与安全性的平衡。建议在生产环境启用多引擎与严格策略，并配合完善的监控与告警体系，持续优化扫描效率与准确性。

## 附录
- 设计原则
  - 自动化：发布即触发扫描，无需人工干预。
  - 可观测：审计记录完整、查询接口清晰。
  - 可扩展：扫描器类型枚举预留 custom，便于接入新引擎。
  - 可靠性：消费者组与挂起消息回收保障消息可靠处理。
- 合规要求
  - 审计日志保留与可追溯；敏感配置通过 Secret 注入；最小权限原则。
- 安全最佳实践
  - 生产环境使用 upload 模式；启用多引擎与严格策略；定期审查扫描规则与阈值；对扫描器与后端进行安全加固与漏洞扫描。