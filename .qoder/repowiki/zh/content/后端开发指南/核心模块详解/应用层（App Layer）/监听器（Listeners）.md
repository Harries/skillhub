# 监听器（Listeners）

<cite>
**本文引用的文件**
- [NotificationEventListener.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java)
- [SkillRatingEventListener.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/SkillRatingEventListener.java)
- [SkillStarEventListener.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/SkillStarEventListener.java)
- [AsyncConfig.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/AsyncConfig.java)
- [NotificationEventListenerAsyncTest.java](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/listener/NotificationEventListenerAsyncTest.java)
- [NotificationEventListenerTest.java](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/listener/NotificationEventListenerTest.java)
- [SkillPublishedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SkillPublishedEvent.java)
- [ReviewSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReviewSubmittedEvent.java)
- [ReviewApprovedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReviewApprovedEvent.java)
- [PromotionSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/PromotionSubmittedEvent.java)
- [ReportSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportSubmittedEvent.java)
- [SkillReportService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java)
- [ReviewService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/ReviewService.java)
- [PromotionService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/PromotionService.java)
- [SseEmitterManager.java](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/sse/SseEmitterManager.java)
- [SseEmitterManagerTest.java](file://server/skillhub-notification/src/test/java/com/iflytek/skillhub/notification/sse/SseEmitterManagerTest.java)
- [NotificationService.java](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java)
- [GovernanceNotificationService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/GovernanceNotificationService.java)
- [SkillRatedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/event/SkillRatedEvent.java)
- [SkillStarredEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/event/SkillStarredEvent.java)
- [SkillUnstarredEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/event/SkillUnstarredEvent.java)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [组件详解](#组件详解)
6. [依赖关系分析](#依赖关系分析)
7. [性能与并发特性](#性能与并发特性)
8. [监控、调试与可观测性](#监控调试与可观测性)
9. [故障排查指南](#故障排查指南)
10. [结论](#结论)

## 引言
本文件系统化梳理 SkillHub 的监听器（Listeners）体系，聚焦 Spring 事件监听机制在领域事件驱动架构中的落地实践。内容涵盖：
- 通知事件监听：对技能发布、评审、推广、举报等事件进行异步通知分发
- 接收者解析：基于命名空间与平台角色解析通知接收方
- 技能社交事件监听：对评分、加星等社交行为进行投影更新
- 事件发布-订阅模式：领域服务通过 ApplicationEventPublisher 发布事件，监听器异步消费
- 异步处理与线程池：统一的异步执行器与拒绝策略
- 事件传播规则：事务性事件监听与传播边界
- 在领域事件驱动架构中的价值：解耦、最终一致性和可扩展性

## 项目结构
监听器相关代码主要分布在以下模块：
- 应用层监听器：server/skillhub-app/listener
- 领域事件模型：server/skillhub-domain/event 与 social/event
- 异步配置：server/skillhub-app/config
- 通知子系统：server/skillhub-notification（含 SSE 管理器与通知服务）
- 领域服务：server/skillhub-domain 下的 review、report 等服务负责发布事件

```mermaid
graph TB
subgraph "应用层"
A["监听器<br/>NotificationEventListener.java"]
B["监听器<br/>SkillRatingEventListener.java"]
C["监听器<br/>SkillStarEventListener.java"]
D["异步配置<br/>AsyncConfig.java"]
end
subgraph "领域事件"
E["SkillPublishedEvent.java"]
F["ReviewSubmittedEvent.java"]
G["ReviewApprovedEvent.java"]
H["PromotionSubmittedEvent.java"]
I["ReportSubmittedEvent.java"]
J["SkillRatedEvent.java"]
K["SkillStarredEvent.java"]
L["SkillUnstarredEvent.java"]
end
subgraph "领域服务"
M["ReviewService.java"]
N["PromotionService.java"]
O["SkillReportService.java"]
end
subgraph "通知子系统"
P["通知服务<br/>NotificationService.java"]
Q["治理通知服务<br/>GovernanceNotificationService.java"]
R["SSE 管理器<br/>SseEmitterManager.java"]
end
M --> E
M --> F
M --> G
N --> H
O --> I
A --> P
A --> Q
A --> R
B --> J
C --> K
C --> L
D --> A
D --> B
D --> C
```

图表来源
- [NotificationEventListener.java:1-225](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java#L1-L225)
- [SkillRatingEventListener.java:1-27](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/SkillRatingEventListener.java#L1-L27)
- [SkillStarEventListener.java:1-33](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/SkillStarEventListener.java#L1-L33)
- [AsyncConfig.java:1-32](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/AsyncConfig.java#L1-L32)
- [SkillPublishedEvent.java:1-4](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SkillPublishedEvent.java#L1-L4)
- [ReviewSubmittedEvent.java:1-3](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReviewSubmittedEvent.java#L1-L3)
- [ReviewApprovedEvent.java:1-3](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReviewApprovedEvent.java#L1-L3)
- [PromotionSubmittedEvent.java:1-3](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/PromotionSubmittedEvent.java#L1-L3)
- [ReportSubmittedEvent.java:1-3](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportSubmittedEvent.java#L1-L3)
- [SkillReportService.java:1-175](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java#L1-L175)
- [ReviewService.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/ReviewService.java#L1-L200)
- [PromotionService.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/PromotionService.java#L1-L200)
- [NotificationService.java:1-120](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java#L1-L120)
- [GovernanceNotificationService.java:1-120](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/GovernanceNotificationService.java#L1-L120)
- [SseEmitterManager.java:1-136](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/sse/SseEmitterManager.java#L1-L136)

章节来源
- [NotificationEventListener.java:1-225](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java#L1-L225)
- [AsyncConfig.java:1-32](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/AsyncConfig.java#L1-L32)

## 核心组件
- 通知事件监听器（NotificationEventListener）
  - 负责响应技能生命周期与治理相关事件，构建通知内容并分发给接收者
  - 使用 @Async("skillhubEventExecutor") 与 @TransactionalEventListener 实现异步且事务性监听
- 社交事件监听器（SkillRatingEventListener、SkillStarEventListener）
  - 响应技能评分与加星/取消加星事件，刷新投影统计
  - 同样采用异步与事务性监听
- 异步配置（AsyncConfig）
  - 定义名为 skillhubEventExecutor 的线程池执行器，设置核心/最大线程、队列容量与拒绝策略
- SSE 管理器（SseEmitterManager）
  - 维护用户到 SseEmitter 的映射，支持推送与心跳清理失败连接
- 通知服务（NotificationService、GovernanceNotificationService）
  - 提供持久化通知、查询未读数、标记已读等能力；治理通知服务用于平台级通知

章节来源
- [NotificationEventListener.java:1-225](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java#L1-L225)
- [SkillRatingEventListener.java:1-27](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/SkillRatingEventListener.java#L1-L27)
- [SkillStarEventListener.java:1-33](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/SkillStarEventListener.java#L1-L33)
- [AsyncConfig.java:1-32](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/AsyncConfig.java#L1-L32)
- [SseEmitterManager.java:1-136](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/sse/SseEmitterManager.java#L1-L136)
- [NotificationService.java:1-120](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java#L1-L120)
- [GovernanceNotificationService.java:1-120](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/GovernanceNotificationService.java#L1-L120)

## 架构总览
下图展示事件从领域服务发布到监听器消费、再到通知分发的整体流程。

```mermaid
sequenceDiagram
participant DS as "领域服务<br/>ReviewService/PromotionService/SkillReportService"
participant EP as "事件发布器<br/>ApplicationEventPublisher"
participant EL as "监听器<br/>NotificationEventListener"
participant RD as "接收者解析<br/>RecipientResolver"
participant ND as "通知分发器<br/>NotificationDispatcher"
participant NS as "通知服务<br/>NotificationService"
participant SSE as "SSE 管理器<br/>SseEmitterManager"
DS->>EP : "publishEvent(领域事件)"
EP-->>EL : "触发事务性监听方法"
EL->>RD : "解析接收者列表"
EL->>ND : "构建通知并分发"
ND->>NS : "持久化通知"
NS-->>SSE : "推送通知事件"
SSE-->>客户端 : "Server-Sent Events"
```

图表来源
- [ReviewService.java:116-122](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/ReviewService.java#L116-L122)
- [PromotionService.java:121-123](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/PromotionService.java#L121-L123)
- [SkillReportService.java:82-84](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java#L82-L84)
- [NotificationEventListener.java:48-190](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java#L48-L190)
- [SseEmitterManager.java:70-96](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/sse/SseEmitterManager.java#L70-L96)

## 组件详解

### 通知事件监听器（NotificationEventListener）
职责与行为
- 对技能发布、评审提交/审批、推广提交/审批、举报提交/解决等事件进行监听
- 在事务提交后异步处理，避免阻塞主业务流程
- 解析技能信息、版本号、命名空间等上下文，序列化为 JSON 并分发给指定接收者
- 使用专用的异步执行器 skillhubEventExecutor，确保事件处理隔离

关键点
- 事务性监听：使用 @TransactionalEventListener，保证仅在事务成功提交后触发
- 异步执行：使用 @Async("skillhubEventExecutor")，绑定到自定义线程池
- 接收者解析：通过 RecipientResolver 解析命名空间管理员或平台技能管理员
- 通知分发：通过 NotificationDispatcher 将消息投递到通知服务与 SSE 管道

```mermaid
classDiagram
class NotificationEventListener {
+onSkillPublished(event)
+onReviewSubmitted(event)
+onReviewApproved(event)
+onReviewRejected(event)
+onPromotionSubmitted(event)
+onPromotionApproved(event)
+onPromotionRejected(event)
+onReportSubmitted(event)
+onReportResolved(event)
}
class RecipientResolver {
+resolveNamespaceAdmins(namespaceId)
+resolvePlatformSkillAdmins()
}
class NotificationDispatcher {
+dispatch(recipientId, category, type, title, body, refType, refId)
}
class NotificationService {
+save(...)
+list(recipientId, category, pageable)
+countUnread(recipientId)
+markRead(notificationId, userId)
}
class SseEmitterManager {
+register(userId)
+push(userId, data)
+heartbeat()
}
NotificationEventListener --> RecipientResolver : "解析接收者"
NotificationEventListener --> NotificationDispatcher : "分发通知"
NotificationDispatcher --> NotificationService : "持久化"
NotificationService --> SseEmitterManager : "推送事件"
```

图表来源
- [NotificationEventListener.java:1-225](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java#L1-L225)
- [SseEmitterManager.java:1-136](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/sse/SseEmitterManager.java#L1-L136)
- [NotificationService.java:1-120](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java#L1-L120)

章节来源
- [NotificationEventListener.java:48-190](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java#L48-L190)

### 社交事件监听器（SkillRatingEventListener、SkillStarEventListener）
职责与行为
- SkillRatingEventListener：响应 SkillRatedEvent，刷新技能评分统计
- SkillStarEventListener：响应 SkillStarredEvent 与 SkillUnstarredEvent，刷新技能加星计数
- 均采用 @Async 与 @TransactionalEventListener，确保异步与事务一致性

```mermaid
sequenceDiagram
participant Social as "社交领域事件"
participant RatingEL as "SkillRatingEventListener"
participant StarEL as "SkillStarEventListener"
participant Projection as "SkillEngagementProjectionService"
Social-->>RatingEL : "SkillRatedEvent"
RatingEL->>Projection : "refreshRatingStats(skillId)"
Social-->>StarEL : "SkillStarredEvent / SkillUnstarredEvent"
StarEL->>Projection : "refreshStarCount(skillId)"
```

图表来源
- [SkillRatingEventListener.java:1-27](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/SkillRatingEventListener.java#L1-L27)
- [SkillStarEventListener.java:1-33](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/SkillStarEventListener.java#L1-L33)
- [SkillRatedEvent.java:1-4](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/event/SkillRatedEvent.java#L1-L4)
- [SkillStarredEvent.java:1-4](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/event/SkillStarredEvent.java#L1-L4)
- [SkillUnstarredEvent.java:1-4](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/event/SkillUnstarredEvent.java#L1-L4)

章节来源
- [SkillRatingEventListener.java:1-27](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/SkillRatingEventListener.java#L1-L27)
- [SkillStarEventListener.java:1-33](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/SkillStarEventListener.java#L1-L33)

### 异步配置与线程池
- 自定义执行器 skillhubEventExecutor
  - 核心线程数：2
  - 最大线程数：4
  - 队列容量：100
  - 拒绝策略：CallerRunsPolicy（调用线程执行）
  - 线程前缀：skillhub-event-
- 作用：隔离事件监听任务，避免与主线程争抢资源；当队列满时由调用线程兜底执行，降低丢事件风险

```mermaid
flowchart TD
Start(["提交监听任务"]) --> Queue["进入队列<br/>容量=100"]
Queue --> Worker["工作线程执行<br/>核心=2, 最大=4"]
Worker --> Done(["完成"])
Queue --> Reject{"队列是否已满?"}
Reject --> |是| CallerRun["调用线程执行<br/>CallerRunsPolicy"]
CallerRun --> Done
Reject --> |否| Worker
```

图表来源
- [AsyncConfig.java:21-31](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/AsyncConfig.java#L21-L31)

章节来源
- [AsyncConfig.java:1-32](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/AsyncConfig.java#L1-L32)

### SSE 管理器与心跳清理
- 维护用户到 SseEmitter 的映射，支持注册、推送与心跳
- 心跳与推送失败时自动清理失效连接，保证内存与带宽不被泄漏
- 提供清理幂等性保障，避免重复清理导致的并发问题

```mermaid
flowchart TD
Reg["注册用户SSE"] --> Push["推送通知"]
Push --> TrySend{"发送成功?"}
TrySend --> |是| Keep["保持连接"]
TrySend --> |否| Cleanup["清理失效连接"]
Keep --> Heartbeat["定时心跳"]
Heartbeat --> TryHB{"心跳成功?"}
TryHB --> |是| Keep
TryHB --> |否| Cleanup
```

图表来源
- [SseEmitterManager.java:70-96](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/sse/SseEmitterManager.java#L70-L96)
- [SseEmitterManagerTest.java:77-155](file://server/skillhub-notification/src/test/java/com/iflytek/skillhub/notification/sse/SseEmitterManagerTest.java#L77-L155)

章节来源
- [SseEmitterManager.java:1-136](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/sse/SseEmitterManager.java#L1-L136)
- [SseEmitterManagerTest.java:77-155](file://server/skillhub-notification/src/test/java/com/iflytek/skillhub/notification/sse/SseEmitterManagerTest.java#L77-L155)

### 事件类型与发布点
- 技能发布：ReviewService 在发布版本成功后发布 SkillPublishedEvent
- 评审流程：ReviewService 发布 ReviewSubmittedEvent 与 ReviewApprovedEvent
- 推广流程：PromotionService 发布 PromotionSubmittedEvent
- 举报流程：SkillReportService 发布 ReportSubmittedEvent 与 ReportResolvedEvent

```mermaid
sequenceDiagram
participant RS as "ReviewService"
participant PS as "PromotionService"
participant RPT as "SkillReportService"
participant EP as "ApplicationEventPublisher"
participant EL as "NotificationEventListener"
RS->>EP : "publishEvent(ReviewSubmittedEvent/ReviewApprovedEvent)"
PS->>EP : "publishEvent(PromotionSubmittedEvent)"
RPT->>EP : "publishEvent(ReportSubmittedEvent/ReportResolvedEvent)"
EP-->>EL : "触发对应监听方法"
```

图表来源
- [ReviewService.java:116-122](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/ReviewService.java#L116-L122)
- [PromotionService.java:121-123](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/PromotionService.java#L121-L123)
- [SkillReportService.java:82-84](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java#L82-L84)
- [SkillReportService.java:115-116](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java#L115-L116)
- [SkillReportService.java:141-142](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java#L141-L142)

章节来源
- [ReviewService.java:116-122](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/ReviewService.java#L116-L122)
- [PromotionService.java:121-123](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/PromotionService.java#L121-L123)
- [SkillReportService.java:82-84](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java#L82-L84)
- [SkillReportService.java:115-116](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java#L115-L116)
- [SkillReportService.java:141-142](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java#L141-L142)

## 依赖关系分析
- 监听器与领域事件
  - NotificationEventListener 依赖多个领域事件类型（技能发布、评审、推广、举报）
  - 社交监听器依赖社交事件类型（评分、加星/取消加星）
- 监听器与基础设施
  - 通过 RecipientResolver 解析接收者
  - 通过 NotificationDispatcher 与通知服务交互
  - 通过 SSE 管理器向客户端推送
- 异步执行器
  - 所有监听器方法均绑定到 skillhubEventExecutor，避免与业务线程池冲突

```mermaid
graph LR
Event["领域事件"] --> EL["NotificationEventListener"]
Event2["社交事件"] --> SR["SkillRatingEventListener"]
Event2 --> SS["SkillStarEventListener"]
EL --> Exec["skillhubEventExecutor"]
SR --> Exec
SS --> Exec
EL --> Resolver["RecipientResolver"]
EL --> Dispatcher["NotificationDispatcher"]
Dispatcher --> NotiSvc["NotificationService"]
NotiSvc --> SSE["SseEmitterManager"]
```

图表来源
- [NotificationEventListener.java:1-225](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java#L1-L225)
- [SkillRatingEventListener.java:1-27](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/SkillRatingEventListener.java#L1-L27)
- [SkillStarEventListener.java:1-33](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/SkillStarEventListener.java#L1-L33)
- [AsyncConfig.java:21-31](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/AsyncConfig.java#L21-L31)

章节来源
- [NotificationEventListener.java:1-225](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java#L1-L225)
- [SkillRatingEventListener.java:1-27](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/SkillRatingEventListener.java#L1-L27)
- [SkillStarEventListener.java:1-33](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/SkillStarEventListener.java#L1-L33)
- [AsyncConfig.java:1-32](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/AsyncConfig.java#L1-L32)

## 性能与并发特性
- 异步隔离
  - 监听器任务运行在独立线程池，避免阻塞业务线程
  - 队列容量 100，峰值流量下可通过 CallerRunsPolicy 降低丢事件概率
- 事务性监听
  - 仅在事务成功提交后触发监听，保证数据一致性
- SSE 连接管理
  - 心跳与异常推送自动清理失效连接，防止连接泄漏
- 通知持久化与查询
  - 通知服务提供分页查询与未读计数，前端可按需拉取

章节来源
- [AsyncConfig.java:21-31](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/AsyncConfig.java#L21-L31)
- [NotificationEventListener.java:48-190](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java#L48-L190)
- [SseEmitterManager.java:70-96](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/sse/SseEmitterManager.java#L70-L96)
- [NotificationService.java:31-60](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java#L31-L60)

## 监控、调试与可观测性
- 单元测试验证
  - NotificationEventListenerAsyncTest：验证监听器方法绑定到 skillhubEventExecutor
  - NotificationEventListenerTest：验证通知分发逻辑（如技能发布事件仅分发给创建者）
  - SseEmitterManagerTest：验证推送失败清理、心跳清理与幂等清理
- 日志与告警
  - 监听器中对 JSON 序列化失败进行日志记录，便于定位数据结构问题
  - SSE 管理器在推送与心跳失败时记录调试日志，辅助排查连接问题
- 性能观测建议
  - 关注 skillhubEventExecutor 的队列长度与拒绝次数
  - 观察 SSE 连接总数与清理频率，评估客户端活跃度
  - 监控通知服务的写入延迟与查询耗时

章节来源
- [NotificationEventListenerAsyncTest.java:1-44](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/listener/NotificationEventListenerAsyncTest.java#L1-L44)
- [NotificationEventListenerTest.java:33-68](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/listener/NotificationEventListenerTest.java#L33-L68)
- [SseEmitterManagerTest.java:77-155](file://server/skillhub-notification/src/test/java/com/iflytek/skillhub/notification/sse/SseEmitterManagerTest.java#L77-L155)
- [NotificationEventListener.java:216-223](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java#L216-L223)
- [SseEmitterManager.java:70-96](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/sse/SseEmitterManager.java#L70-L96)

## 故障排查指南
常见问题与定位思路
- 监听器未触发
  - 检查是否使用 @TransactionalEventListener，并确认事务成功提交
  - 确认方法上 @Async 的执行器名称与配置一致
- 通知未送达
  - 检查 RecipientResolver 是否正确解析接收者
  - 查看 NotificationDispatcher 与 NotificationService 的持久化状态
  - 检查 SSE 管理器是否清理了失效连接
- 性能瓶颈
  - 观察 skillhubEventExecutor 队列积压与拒绝次数
  - 评估监听器内数据库查询与序列化开销
- 数据不一致
  - 确认监听器方法在事务提交后执行
  - 检查监听器内部异常是否影响事务回滚

章节来源
- [NotificationEventListener.java:48-190](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java#L48-L190)
- [AsyncConfig.java:21-31](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/AsyncConfig.java#L21-L31)
- [SseEmitterManager.java:70-96](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/sse/SseEmitterManager.java#L70-L96)

## 结论
SkillHub 的监听器体系以 Spring 事件为核心，结合事务性监听与自定义异步执行器，实现了高内聚、低耦合的通知与投影更新机制。通过明确的事件类型定义、严格的接收者解析与健壮的 SSE 管理，系统在保证数据一致性的同时，提供了良好的可扩展性与可观测性。建议在生产环境中持续关注线程池负载、SSE 连接健康与通知持久化性能，以维持稳定的用户体验。