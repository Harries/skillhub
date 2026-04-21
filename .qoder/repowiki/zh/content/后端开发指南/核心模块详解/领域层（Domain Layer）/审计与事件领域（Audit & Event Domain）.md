# 审计与事件领域（Audit & Event Domain）

<cite>
**本文引用的文件**
- [AuditLog.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLog.java)
- [AuditLogService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java)
- [AuditLogQueryService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogQueryService.java)
- [AuditLogRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogRepository.java)
- [AdminAuditLogAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminAuditLogAppService.java)
- [AuditLogServiceTest.java](file://server/skillhub-domain/src/test/java/com/iflytek/skillhub/domain/audit/AuditLogServiceTest.java)
- [AdminAuditLogAppServiceTest.java](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/service/AdminAuditLogAppServiceTest.java)
- [PromotionSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/PromotionSubmittedEvent.java)
- [PromotionApprovedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/PromotionApprovedEvent.java)
- [PromotionRejectedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/PromotionRejectedEvent.java)
- [ReviewSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReviewSubmittedEvent.java)
- [ReviewApprovedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReviewApprovedEvent.java)
- [ReviewRejectedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReviewRejectedEvent.java)
- [ReportSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportSubmittedEvent.java)
- [ReportResolvedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportResolvedEvent.java)
- [SkillPublishedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SkillPublishedEvent.java)
- [SkillDownloadedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SkillDownloadedEvent.java)
- [AbstractStreamConsumer.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/stream/AbstractStreamConsumer.java)
- [AbstractStreamConsumerTest.java](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/stream/AbstractStreamConsumerTest.java)
- [IdempotencyInterceptor.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/IdempotencyInterceptor.java)
- [IdempotencyInterceptorTest.java](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/filter/IdempotencyInterceptorTest.java)
- [IdempotencyRecord.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/idempotency/IdempotencyRecord.java)
- [IdempotencyRecordRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/idempotency/IdempotencyRecordRepository.java)
- [IdempotencyStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/idempotency/IdempotencyStatus.java)
- [SseEmitterManagerTest.java](file://server/skillhub-notification/src/test/java/com/iflytek/skillhub/notification/sse/SseEmitterManagerTest.java)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [组件详解](#组件详解)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 引言
本文件聚焦于“审计与事件领域”，系统化梳理审计日志模型、日志记录机制与合规追踪能力；阐明领域事件的类型与发布机制、消息格式与事件驱动架构中的生产者、消费者与订阅机制；解释幂等性记录的实现、重复请求处理与数据一致性保障；并给出审计日志的查询接口、过滤条件与导出能力的设计思路与最佳实践。

## 项目结构
审计与事件相关代码主要分布在以下模块：
- 领域层（skillhub-domain）：审计实体与仓库、事件模型、幂等性模型与仓库
- 应用服务层（skillhub-app）：审计日志应用服务、幂等拦截器、流式消费者抽象
- 前端与集成（web、notification）：审计日志页面、SSE通知等

```mermaid
graph TB
subgraph "领域层"
D_Audit["审计模型<br/>AuditLog.java"]
D_Events["领域事件<br/>Promotion/Review/Report/Skill 等事件类"]
D_Idemp["幂等性模型<br/>IdempotencyRecord.java"]
end
subgraph "应用服务层"
S_AppSvc["审计应用服务<br/>AdminAuditLogAppService.java"]
S_Filter["幂等拦截器<br/>IdempotencyInterceptor.java"]
S_Stream["流消费者抽象<br/>AbstractStreamConsumer.java"]
end
subgraph "前端与通知"
F_UI["审计日志页面<br/>web/admin/audit-log.*"]
N_SSE["SSE 通知测试<br/>SseEmitterManagerTest.java"]
end
D_Audit --> S_AppSvc
D_Events --> S_Stream
D_Idemp --> S_Filter
S_Filter --> S_AppSvc
S_AppSvc --> F_UI
S_Stream --> F_UI
N_SSE --> F_UI
```

图表来源
- [AuditLog.java:1-100](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLog.java#L1-L100)
- [AdminAuditLogAppService.java:1-120](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminAuditLogAppService.java#L1-L120)
- [IdempotencyInterceptor.java:1-160](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/IdempotencyInterceptor.java#L1-L160)
- [AbstractStreamConsumer.java:1-300](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/stream/AbstractStreamConsumer.java#L1-L300)
- [SseEmitterManagerTest.java:150-207](file://server/skillhub-notification/src/test/java/com/iflytek/skillhub/notification/sse/SseEmitterManagerTest.java#L150-L207)

章节来源
- [AuditLog.java:1-100](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLog.java#L1-L100)
- [AdminAuditLogAppService.java:1-120](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminAuditLogAppService.java#L1-L120)

## 核心组件
- 审计日志模型：统一记录操作人、动作、目标类型与ID、请求标识、客户端IP、UA、详情JSON、时间戳等关键字段，支撑合规追踪与审计回溯。
- 审计查询服务：封装分页、过滤与统计查询，支持按用户、动作、请求ID、IP、资源类型/ID、时间范围等条件检索。
- 领域事件：围绕治理与业务闭环的关键事件（如评审、推广、举报、技能发布/下载），用于跨模块解耦与异步通知。
- 幂等性控制：通过请求ID去重、Redis+PostgreSQL双写策略，确保重复请求不产生副作用。
- 流消费者抽象：提供通用的消费者组管理、待处理消息回收、错误重试与完成标记，支撑事件驱动架构。

章节来源
- [AuditLog.java:47-81](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLog.java#L47-L81)
- [AuditLogQueryService.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogQueryService.java#L1-L200)
- [AdminAuditLogAppService.java:53-120](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminAuditLogAppService.java#L53-L120)
- [IdempotencyInterceptor.java:32-146](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/IdempotencyInterceptor.java#L32-L146)
- [AbstractStreamConsumer.java:99-285](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/stream/AbstractStreamConsumer.java#L99-L285)

## 架构总览
下图展示从请求到审计记录、事件发布与幂等控制的整体流程：

```mermaid
sequenceDiagram
participant C as "客户端"
participant G as "网关/控制器"
participant I as "幂等拦截器"
participant S as "业务服务"
participant A as "审计应用服务"
participant AR as "审计仓库"
participant E as "事件总线/流"
participant Q as "消费者"
C->>G : "发起请求(含 X-Request-Id)"
G->>I : "进入拦截器"
I->>I : "检查请求是否重复"
alt "重复请求"
I-->>C : "返回重复请求响应"
else "新请求"
I-->>G : "放行"
G->>S : "执行业务逻辑"
S->>A : "记录审计日志"
A->>AR : "持久化审计记录"
S->>E : "发布领域事件"
E-->>Q : "投递事件"
Q->>Q : "消费并处理"
Q-->>E : "确认/重试/失败处理"
end
```

图表来源
- [IdempotencyInterceptor.java:52-138](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/IdempotencyInterceptor.java#L52-L138)
- [AdminAuditLogAppService.java:53-120](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminAuditLogAppService.java#L53-L120)
- [AbstractStreamConsumer.java:130-285](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/stream/AbstractStreamConsumer.java#L130-L285)

## 组件详解

### 审计日志模型与持久化
- 模型字段覆盖操作主体、动作、目标类型与ID、请求ID、客户端信息、详情JSON与时间戳，便于合规审计与问题复盘。
- 查询服务支持多维过滤与分页统计，应用服务负责拼装SQL条件与参数绑定，返回分页结果。
- 单元测试验证了按用户、动作、请求ID、IP、资源类型/ID、时间范围等条件的查询行为。

```mermaid
classDiagram
class AuditLog {
+Long id
+String actorUserId
+String action
+String targetType
+Long targetId
+String requestId
+String clientIp
+String userAgent
+String detailJson
+Instant createdAt
}
class AuditLogRepository {
+save(AuditLog)
+findByConditions(...)
}
class AuditLogQueryService {
+buildWhereClause(...)
+count(...)
+list(...)
}
class AdminAuditLogAppService {
+listAuditLogs(page,size,...)
}
AuditLogQueryService --> AuditLogRepository : "使用"
AdminAuditLogAppService --> AuditLogQueryService : "调用"
```

图表来源
- [AuditLog.java:47-81](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLog.java#L47-L81)
- [AuditLogRepository.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogRepository.java#L1-L200)
- [AuditLogQueryService.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogQueryService.java#L1-L200)
- [AdminAuditLogAppService.java:53-120](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminAuditLogAppService.java#L53-L120)

章节来源
- [AuditLog.java:47-81](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLog.java#L47-L81)
- [AuditLogQueryService.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogQueryService.java#L1-L200)
- [AdminAuditLogAppService.java:53-120](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminAuditLogAppService.java#L53-L120)
- [AuditLogServiceTest.java:1-120](file://server/skillhub-domain/src/test/java/com/iflytek/skillhub/domain/audit/AuditLogServiceTest.java#L1-L120)
- [AdminAuditLogAppServiceTest.java:30-65](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/service/AdminAuditLogAppServiceTest.java#L30-L65)

### 领域事件与事件驱动
- 事件类型涵盖推广、评审、举报、技能发布/下载等，事件对象承载必要上下文，便于跨模块协作与异步处理。
- 事件发布后由流消费者抽象统一管理：消费者组、待处理消息回收、错误重试与完成标记，确保可靠性与可观察性。

```mermaid
classDiagram
class PromotionSubmittedEvent
class PromotionApprovedEvent
class PromotionRejectedEvent
class ReviewSubmittedEvent
class ReviewApprovedEvent
class ReviewRejectedEvent
class ReportSubmittedEvent
class ReportResolvedEvent
class SkillPublishedEvent
class SkillDownloadedEvent
class AbstractStreamConsumer {
+createStream()
+consumeAvailableMessages()
+safeReclaimPendingMessages()
+retryMessage(...)
+markProcessing(...)
+markCompleted(...)
+markFailed(...)
}
PromotionSubmittedEvent --> AbstractStreamConsumer : "被消费"
PromotionApprovedEvent --> AbstractStreamConsumer
PromotionRejectedEvent --> AbstractStreamConsumer
ReviewSubmittedEvent --> AbstractStreamConsumer
ReviewApprovedEvent --> AbstractStreamConsumer
ReviewRejectedEvent --> AbstractStreamConsumer
ReportSubmittedEvent --> AbstractStreamConsumer
ReportResolvedEvent --> AbstractStreamConsumer
SkillPublishedEvent --> AbstractStreamConsumer
SkillDownloadedEvent --> AbstractStreamConsumer
```

图表来源
- [PromotionSubmittedEvent.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/PromotionSubmittedEvent.java#L1-L200)
- [PromotionApprovedEvent.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/PromotionApprovedEvent.java#L1-L200)
- [PromotionRejectedEvent.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/PromotionRejectedEvent.java#L1-L200)
- [ReviewSubmittedEvent.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReviewSubmittedEvent.java#L1-L200)
- [ReviewApprovedEvent.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReviewApprovedEvent.java#L1-L200)
- [ReviewRejectedEvent.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReviewRejectedEvent.java#L1-L200)
- [ReportSubmittedEvent.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportSubmittedEvent.java#L1-L200)
- [ReportResolvedEvent.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportResolvedEvent.java#L1-L200)
- [SkillPublishedEvent.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SkillPublishedEvent.java#L1-L200)
- [SkillDownloadedEvent.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SkillDownloadedEvent.java#L1-L200)
- [AbstractStreamConsumer.java:99-285](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/stream/AbstractStreamConsumer.java#L99-L285)

章节来源
- [AbstractStreamConsumer.java:99-285](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/stream/AbstractStreamConsumer.java#L99-L285)
- [AbstractStreamConsumerTest.java:124-188](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/stream/AbstractStreamConsumerTest.java#L124-L188)

### 幂等性记录与重复请求处理
- 幂等拦截器在控制器前检查请求ID，优先查Redis缓存，若为已完成则直接返回重复请求响应；否则在PostgreSQL中创建“处理中”记录，并同步到Redis。
- 请求完成后更新状态与HTTP状态码，确保后续重复请求能正确返回相同响应。
- 单元测试覆盖新请求放行、重复请求拦截、无请求ID放行、GET等非变更方法放行等场景。

```mermaid
flowchart TD
Start(["进入拦截器"]) --> CheckMethod["是否为变更方法(POST/PUT/DELETE)?"]
CheckMethod --> |否| PassThrough["放行"]
CheckMethod --> |是| CheckRID["是否存在请求ID?"]
CheckRID --> |否| PassThrough
CheckRID --> |是| CheckRedis["Redis 是否存在且为 COMPLETED?"]
CheckRedis --> |是| ReturnDup["返回重复请求响应"]
CheckRedis --> |否| CheckPG["PostgreSQL 是否存在已完成记录?"]
CheckPG --> |是| ReturnDup
CheckPG --> |否| CreateRec["创建 PROCESSING 记录并写入Redis"]
CreateRec --> PassThrough
PassThrough --> End(["结束"])
ReturnDup --> End
```

图表来源
- [IdempotencyInterceptor.java:52-138](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/IdempotencyInterceptor.java#L52-L138)
- [IdempotencyRecord.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/idempotency/IdempotencyRecord.java#L1-L200)
- [IdempotencyRecordRepository.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/idempotency/IdempotencyRecordRepository.java#L1-L200)
- [IdempotencyStatus.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/idempotency/IdempotencyStatus.java#L1-L200)

章节来源
- [IdempotencyInterceptor.java:32-146](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/IdempotencyInterceptor.java#L32-L146)
- [IdempotencyInterceptorTest.java:35-104](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/filter/IdempotencyInterceptorTest.java#L35-L104)

### 审计日志查询接口与导出
- 分页查询接口支持按用户、动作集合、请求ID、IP、资源类型/ID、起止时间等条件过滤，内部通过动态拼接WHERE子句与参数绑定实现。
- 导出能力建议基于查询接口的过滤参数，以CSV/Excel格式批量拉取历史数据，注意大体量导出的分批与限速策略。

章节来源
- [AdminAuditLogAppService.java:53-120](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminAuditLogAppService.java#L53-L120)
- [AdminAuditLogAppServiceTest.java:30-65](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/service/AdminAuditLogAppServiceTest.java#L30-L65)

## 依赖关系分析
- 审计模块依赖应用服务进行查询与分页统计，应用服务再依赖仓库与查询构建器。
- 幂等拦截器依赖Redis与PostgreSQL双存储，确保高可用与一致性。
- 事件模块通过流消费者抽象实现统一的事件消费与重试机制。

```mermaid
graph LR
A["AdminAuditLogAppService"] --> Q["AuditLogQueryService"]
Q --> R["AuditLogRepository"]
A --> M["IdempotencyInterceptor"]
M --> IR["IdempotencyRecordRepository"]
IR --> PG["PostgreSQL"]
M --> RS["Redis"]
E["领域事件"] --> SC["AbstractStreamConsumer"]
```

图表来源
- [AdminAuditLogAppService.java:53-120](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminAuditLogAppService.java#L53-L120)
- [AuditLogQueryService.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogQueryService.java#L1-L200)
- [AuditLogRepository.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogRepository.java#L1-L200)
- [IdempotencyInterceptor.java:32-146](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/IdempotencyInterceptor.java#L32-L146)
- [IdempotencyRecordRepository.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/idempotency/IdempotencyRecordRepository.java#L1-L200)
- [AbstractStreamConsumer.java:99-285](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/stream/AbstractStreamConsumer.java#L99-L285)

章节来源
- [AdminAuditLogAppService.java:53-120](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminAuditLogAppService.java#L53-L120)
- [IdempotencyInterceptor.java:32-146](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/IdempotencyInterceptor.java#L32-L146)
- [AbstractStreamConsumer.java:99-285](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/stream/AbstractStreamConsumer.java#L99-L285)

## 性能考量
- 审计查询
  - 使用参数化SQL与索引覆盖常见过滤字段（actor_user_id、action、request_id、target_id、created_at）。
  - 分页查询限制每页最大条数，避免超大数据集一次性返回。
- 幂等控制
  - Redis作为热点缓存，PostgreSQL作为强一致存储；设置合理过期时间与异常降级策略。
  - 对重复请求快速短路，减少数据库写入压力。
- 事件消费
  - 合理配置消费者组与并发度，启用待处理消息回收与指数退避重试，避免堆积。
  - 对失败消息进行死信或人工干预通道隔离。

## 故障排查指南
- 审计查询无结果
  - 检查过滤条件是否正确传入，确认SQL动态拼接逻辑与参数绑定。
  - 核对时间范围与资源ID类型转换（字符串与数值）。
- 重复请求未生效
  - 确认请求头是否携带请求ID，检查Redis连接与键空间是否被清理。
  - 观察幂等记录状态是否从PROCESSING变为COMPLETED或FAILED。
- 事件未被消费
  - 检查消费者组是否已存在与存活，确认消息是否进入待处理队列。
  - 查看重试与失败处理逻辑，定位具体异常栈。

章节来源
- [AdminAuditLogAppServiceTest.java:30-65](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/service/AdminAuditLogAppServiceTest.java#L30-L65)
- [IdempotencyInterceptorTest.java:35-104](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/filter/IdempotencyInterceptorTest.java#L35-L104)
- [AbstractStreamConsumerTest.java:124-188](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/stream/AbstractStreamConsumerTest.java#L124-L188)
- [SseEmitterManagerTest.java:152-207](file://server/skillhub-notification/src/test/java/com/iflytek/skillhub/notification/sse/SseEmitterManagerTest.java#L152-L207)

## 结论
该领域通过统一的审计日志模型与查询服务，结合幂等拦截器与事件驱动架构，实现了合规追踪、重复请求防护与跨模块解耦。建议持续完善索引与查询优化、事件重试与监控告警，以及审计数据的批量导出与归档策略，以满足长期运营与监管要求。

## 附录
- 设计模式
  - 幂等拦截器采用“预检查+双存储”模式，提升可用性与一致性。
  - 事件消费采用模板方法与回调模式，统一处理流程与异常。
- 监控建议
  - 审计查询延迟与错误率、幂等命中率、事件积压时延、消费者失败率等指标纳入监控。
- 最佳实践
  - 审计日志仅保留必要字段，避免敏感信息泄露；事件消息体保持精简，复杂数据走引用。
  - 对高并发场景引入限流与削峰策略，保障系统稳定性。