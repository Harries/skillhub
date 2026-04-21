# 通知模块（Notification Module）

<cite>
**本文引用的文件**
- [Notification.java](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/Notification.java)
- [NotificationPreference.java](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationPreference.java)
- [NotificationCategory.java](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationCategory.java)
- [NotificationStatus.java](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationStatus.java)
- [NotificationChannel.java](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationChannel.java)
- [NotificationRepository.java](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationRepository.java)
- [NotificationPreferenceRepository.java](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationPreferenceRepository.java)
- [NotificationService.java](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java)
- [NotificationDispatcher.java](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationDispatcher.java)
- [NotificationPreferenceService.java](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationPreferenceService.java)
- [SseEmitterManager.java](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/sse/SseEmitterManager.java)
- [NotificationCleanupTask.java](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationCleanupTask.java)
- [NotificationEventListener.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java)
- [PromotionSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/PromotionSubmittedEvent.java)
- [ReviewSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReviewSubmittedEvent.java)
- [SkillPublishedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SkillPublishedEvent.java)
- [ReportSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportSubmittedEvent.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件系统化梳理通知模块（Notification Module）的技术设计与实现，覆盖领域模型（通知实体与偏好）、服务层（创建、查询、标记已读、清理）、异步分发与实时推送（SSE）、事件驱动架构以及可扩展的多通道设计。目标是帮助开发者快速理解通知系统的数据结构、处理流程、性能与可靠性保障，并为后续扩展（如邮件、IM 渠道）提供清晰的落点。

## 项目结构
通知模块位于后端子工程中，采用按职责分层的组织方式：domain 定义领域模型与仓储接口；service 提供业务能力；sse 提供实时推送管理；app 层通过事件监听器触发通知生成。

```mermaid
graph TB
subgraph "通知模块"
DM["领域模型<br/>Notification, NotificationPreference,<br/>NotificationCategory, NotificationStatus, NotificationChannel"]
REPO["仓储接口<br/>NotificationRepository, NotificationPreferenceRepository"]
SVC["服务层<br/>NotificationService, NotificationPreferenceService, NotificationDispatcher"]
SSE["SSE 管理<br/>SseEmitterManager"]
CLEAN["清理任务<br/>NotificationCleanupTask"]
end
subgraph "应用层"
LISTENER["事件监听器<br/>NotificationEventListener"]
EVENTS["领域事件<br/>PromotionSubmittedEvent, ReviewSubmittedEvent,<br/>SkillPublishedEvent, ReportSubmittedEvent"]
end
DM --> REPO
REPO --> SVC
SVC --> SSE
SVC --> CLEAN
LISTENER --> SVC
EVENTS --> LISTENER
```

图表来源
- [Notification.java:1-78](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/Notification.java#L1-L78)
- [NotificationPreference.java:1-44](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationPreference.java#L1-L44)
- [NotificationRepository.java](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationRepository.java)
- [NotificationPreferenceRepository.java](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationPreferenceRepository.java)
- [NotificationService.java:1-76](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java#L1-L76)
- [NotificationPreferenceService.java:1-75](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationPreferenceService.java#L1-L75)
- [NotificationDispatcher.java:1-61](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationDispatcher.java#L1-L61)
- [SseEmitterManager.java:1-137](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/sse/SseEmitterManager.java#L1-L137)
- [NotificationCleanupTask.java:1-45](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationCleanupTask.java#L1-L45)
- [NotificationEventListener.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java)
- [PromotionSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/PromotionSubmittedEvent.java)
- [ReviewSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReviewSubmittedEvent.java)
- [SkillPublishedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SkillPublishedEvent.java)
- [ReportSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportSubmittedEvent.java)

章节来源
- [Notification.java:1-78](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/Notification.java#L1-L78)
- [NotificationPreference.java:1-44](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationPreference.java#L1-L44)
- [NotificationService.java:1-76](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java#L1-L76)
- [NotificationDispatcher.java:1-61](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationDispatcher.java#L1-L61)
- [SseEmitterManager.java:1-137](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/sse/SseEmitterManager.java#L1-L137)
- [NotificationCleanupTask.java:1-45](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationCleanupTask.java#L1-L45)
- [NotificationEventListener.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java)
- [PromotionSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/PromotionSubmittedEvent.java)
- [ReviewSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReviewSubmittedEvent.java)
- [SkillPublishedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SkillPublishedEvent.java)
- [ReportSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportSubmittedEvent.java)

## 核心组件
- 领域模型
  - 通知实体：包含接收者、分类、事件类型、标题、正文、关联实体类型与ID、状态、创建与阅读时间等字段。
  - 通知偏好：按用户+分类+通道组合存储是否启用该类通知。
  - 枚举：通知分类（发布、评审、推广、报告）、状态（未读/已读）、通道（站内信，预留邮件、飞书、钉钉等）。
- 仓储接口：定义通知与偏好的持久化契约（查询、计数、批量更新、删除等）。
- 服务层：
  - 通知服务：创建通知、分页查询、统计未读、标记已读、批量标记、删除已读。
  - 偏好服务：查询用户对各分类的通知偏好、更新单条或批量偏好。
  - 分发器：根据偏好检查、创建通知、通过 SSE 推送。
  - 清理任务：定时清理过期通知（区分已读/未读保留天数）。
- 实时推送：SSE 管理器负责连接注册、并发控制、心跳保活、异常清理。
- 事件监听：应用层监听领域事件，触发通知分发。

章节来源
- [Notification.java:1-78](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/Notification.java#L1-L78)
- [NotificationPreference.java:1-44](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationPreference.java#L1-L44)
- [NotificationCategory.java:1-6](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationCategory.java#L1-L6)
- [NotificationStatus.java:1-6](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationStatus.java#L1-L6)
- [NotificationChannel.java:1-7](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationChannel.java#L1-L7)
- [NotificationRepository.java](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationRepository.java)
- [NotificationPreferenceRepository.java](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationPreferenceRepository.java)
- [NotificationService.java:1-76](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java#L1-L76)
- [NotificationPreferenceService.java:1-75](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationPreferenceService.java#L1-L75)
- [NotificationDispatcher.java:1-61](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationDispatcher.java#L1-L61)
- [SseEmitterManager.java:1-137](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/sse/SseEmitterManager.java#L1-L137)
- [NotificationCleanupTask.java:1-45](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationCleanupTask.java#L1-L45)

## 架构总览
通知系统采用“事件驱动 + 服务编排 + 实时推送”的架构。领域事件由应用层监听器捕获，调用分发器进行偏好校验与持久化，随后通过 SSE 即时推送到客户端。后台定时任务负责清理过期通知，回收数据库空间。

```mermaid
sequenceDiagram
participant Domain as "领域事件"
participant Listener as "通知事件监听器"
participant Dispatcher as "通知分发器"
participant PrefSvc as "偏好服务"
participant NotiSvc as "通知服务"
participant Repo as "通知仓储"
participant SSE as "SSE 管理器"
Domain->>Listener : 触发事件
Listener->>Dispatcher : 调用分发
Dispatcher->>PrefSvc : 检查用户偏好(IN_APP)
PrefSvc-->>Dispatcher : 允许/拒绝
alt 允许
Dispatcher->>NotiSvc : 创建通知
NotiSvc->>Repo : 保存
Repo-->>NotiSvc : 返回通知
Dispatcher->>SSE : 推送通知事件
SSE-->>Dispatcher : 成功/失败
else 拒绝
Dispatcher-->>Listener : 结束
end
```

图表来源
- [NotificationEventListener.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java)
- [NotificationDispatcher.java:30-59](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationDispatcher.java#L30-L59)
- [NotificationPreferenceService.java:25-29](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationPreferenceService.java#L25-L29)
- [NotificationService.java:26-33](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java#L26-L33)
- [SseEmitterManager.java:70-82](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/sse/SseEmitterManager.java#L70-L82)

## 详细组件分析

### 领域模型与数据结构
- 通知实体（Notification）
  - 关键字段：接收者ID、分类、事件类型、标题、正文JSON、关联实体类型与ID、状态、创建与阅读时间。
  - 状态机：未读/已读，支持标记已读。
- 通知偏好（NotificationPreference）
  - 复合唯一索引：用户+分类+通道，确保每项配置唯一。
  - 默认策略：未显式配置时默认启用（偏好查询返回true）。
- 枚举
  - 分类：发布、评审、推广、报告。
  - 状态：未读、已读。
  - 通道：站内信（预留邮件、飞书、钉钉）。

```mermaid
classDiagram
class Notification {
+Long id
+String recipientId
+NotificationCategory category
+String eventType
+String title
+String bodyJson
+String entityType
+Long entityId
+NotificationStatus status
+Instant createdAt
+Instant readAt
+markRead(readAt)
}
class NotificationPreference {
+Long id
+String userId
+NotificationCategory category
+NotificationChannel channel
+boolean enabled
+setEnabled(enabled)
}
class NotificationCategory {
<<enumeration>>
+PUBLISH
+REVIEW
+PROMOTION
+REPORT
}
class NotificationStatus {
<<enumeration>>
+UNREAD
+READ
}
class NotificationChannel {
<<enumeration>>
+IN_APP
}
Notification --> NotificationCategory : "使用"
Notification --> NotificationStatus : "使用"
NotificationPreference --> NotificationCategory : "使用"
NotificationPreference --> NotificationChannel : "使用"
```

图表来源
- [Notification.java:8-77](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/Notification.java#L8-L77)
- [NotificationPreference.java:8-43](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationPreference.java#L8-L43)
- [NotificationCategory.java:3-5](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationCategory.java#L3-L5)
- [NotificationStatus.java:3-5](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationStatus.java#L3-L5)
- [NotificationChannel.java:3-6](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationChannel.java#L3-L6)

章节来源
- [Notification.java:1-78](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/Notification.java#L1-L78)
- [NotificationPreference.java:1-44](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationPreference.java#L1-L44)
- [NotificationCategory.java:1-6](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationCategory.java#L1-L6)
- [NotificationStatus.java:1-6](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationStatus.java#L1-L6)
- [NotificationChannel.java:1-7](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationChannel.java#L1-L7)

### 通知服务（NotificationService）
- 能力清单
  - 创建通知：接收参数包括接收者、分类、事件类型、标题、正文、关联实体类型与ID，统一记录创建时间。
  - 列表查询：支持按接收者与分类过滤，分页返回。
  - 统计未读：按接收者与状态统计未读数量。
  - 标记已读：校验权限后更新状态与阅读时间。
  - 批量标记：将某用户的全部通知标记为已读。
  - 删除已读：仅允许删除已读态且匹配接收者的单条通知。
- 错误处理
  - 未找到通知、越权访问、非法请求等场景抛出领域异常。

```mermaid
flowchart TD
Start(["进入创建通知"]) --> Build["构造通知对象<br/>填充接收者/分类/事件/标题/正文/实体信息"]
Build --> Save["持久化保存"]
Save --> Done(["返回通知"])
MarkReadStart(["进入标记已读"]) --> Load["加载通知"]
Load --> Check{"接收者匹配?"}
Check -- 否 --> Forbidden["抛出无权限异常"]
Check -- 是 --> Update["更新状态为已读/写入阅读时间"]
Update --> Save2["持久化保存"]
Save2 --> Done2(["完成"])
```

图表来源
- [NotificationService.java:26-62](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java#L26-L62)

章节来源
- [NotificationService.java:1-76](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java#L1-L76)

### 通知偏好服务（NotificationPreferenceService）
- 能力清单
  - 查询偏好：返回用户在站内信通道下对各分类的通知开关状态（未配置则默认开启）。
  - 更新单条偏好：限制通道为站内信，不存在则新增，存在则更新。
  - 批量更新偏好：校验请求体合法性与去重，逐条更新。
- 设计要点
  - 默认值策略：未配置即视为启用，避免漏通知。
  - 通道约束：当前仅支持站内信通道，其他通道需扩展。

```mermaid
flowchart TD
QStart(["查询偏好"]) --> FetchSaved["查询用户已保存的站内信偏好"]
FetchSaved --> BuildDefault["构建默认集合(未配置=启用)"]
BuildDefault --> Merge["合并枚举分类集"]
Merge --> ReturnQ["返回视图列表"]
UStart(["更新偏好"]) --> Validate["校验通道=站内信"]
Validate --> Upsert["存在则更新，否则新建"]
Upsert --> SaveU["持久化保存"]
SaveU --> ReturnU(["完成"])
```

图表来源
- [NotificationPreferenceService.java:31-56](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationPreferenceService.java#L31-L56)

章节来源
- [NotificationPreferenceService.java:1-75](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationPreferenceService.java#L1-L75)

### 通知分发器（NotificationDispatcher）
- 流程
  - 偏好检查：仅当用户对站内信通道的对应分类启用时才继续。
  - 创建通知：调用通知服务持久化。
  - 实时推送：通过 SSE 管理器向接收者推送事件，异常不中断通知持久化。
- 错误策略
  - SSE 推送失败记录告警但不回滚持久化，保证数据一致性优先。

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant Disp as "分发器"
participant Pref as "偏好服务"
participant Noti as "通知服务"
participant Repo as "通知仓储"
participant SSE as "SSE 管理器"
Caller->>Disp : dispatch(recipient, category, eventType, ...)
Disp->>Pref : isEnabled(userId, category, IN_APP)
Pref-->>Disp : true/false
alt true
Disp->>Noti : create(...)
Noti->>Repo : save(notification)
Repo-->>Noti : notification
Disp->>SSE : push(userId, payload)
SSE-->>Disp : ok/error
else false
Disp-->>Caller : 结束
end
```

图表来源
- [NotificationDispatcher.java:30-59](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationDispatcher.java#L30-L59)
- [NotificationPreferenceService.java:25-29](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationPreferenceService.java#L25-L29)
- [NotificationService.java:26-33](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java#L26-L33)
- [SseEmitterManager.java:70-82](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/sse/SseEmitterManager.java#L70-L82)

章节来源
- [NotificationDispatcher.java:1-61](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationDispatcher.java#L1-L61)

### SSE 发射器管理（SseEmitterManager）
- 连接生命周期
  - 注册：限制全局与单用户最大连接数，超限抛出异常；连接完成后回调清理。
  - 心跳：周期性发送 ping 保持连接活性，失败自动清理。
  - 推送：向指定用户所有活跃连接发送通知事件，IO 异常触发清理。
- 并发与稳定性
  - 使用线程安全容器与原子变量，避免竞态。
  - 清理策略：完成、超时、错误均触发清理，移除失效连接并维护计数。

```mermaid
flowchart TD
RegStart(["注册连接"]) --> CheckLimit{"是否超过全局上限?"}
CheckLimit -- 是 --> Throw["抛出连接数超限异常"]
CheckLimit -- 否 --> Create["创建并跟踪连接"]
Create --> AddCallbacks["注册完成/超时/错误回调"]
AddCallbacks --> SendConnected["发送连接确认事件"]
SendConnected --> Ready["等待/心跳/推送"]
Heartbeat["定时心跳"]) --> Ping["发送ping"]
Ping --> IOErr{"IO异常?"}
IOErr -- 是 --> Cleanup["清理连接"]
IOErr -- 否 --> Continue["继续运行"]
Push["推送通知"]) --> ForEach["遍历用户连接"]
ForEach --> SendEvt["发送通知事件"]
SendEvt --> IOErr2{"IO异常?"}
IOErr2 -- 是 --> Cleanup2["清理连接"]
IOErr2 -- 否 --> Next["下一个连接"]
```

图表来源
- [SseEmitterManager.java:36-96](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/sse/SseEmitterManager.java#L36-L96)

章节来源
- [SseEmitterManager.java:1-137](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/sse/SseEmitterManager.java#L1-L137)

### 通知清理任务（NotificationCleanupTask）
- 定时策略：每天凌晨两点执行。
- 清理规则：分别计算已读与未读通知的保留天数，删除超出保留期的数据。
- 配置项：可通过配置注入读取与未读保留天数，默认分别为30天与90天。

```mermaid
flowchart TD
Cron["定时触发(每日2点)"] --> Now["计算当前时间"]
Now --> CalcRead["计算已读保留截止时间"]
CalcUnread["计算未读保留截止时间"]
CalcRead --> DeleteRead["删除已读且早于截止时间的通知"]
CalcUnread --> DeleteUnread["删除未读且早于截止时间的通知"]
DeleteRead --> Log["记录清理日志"]
DeleteUnread --> Log
Log --> End["结束"]
```

图表来源
- [NotificationCleanupTask.java:35-43](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationCleanupTask.java#L35-L43)

章节来源
- [NotificationCleanupTask.java:1-45](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationCleanupTask.java#L1-L45)

### 通知通道（NotificationChannel）
- 当前通道：站内信（IN_APP）。
- 扩展建议：预留邮件、飞书、钉钉等通道枚举，结合分发器与外部适配器实现多渠道通知。

章节来源
- [NotificationChannel.java:1-7](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/NotificationChannel.java#L1-L7)

### 通知事件监听器（事件驱动架构）
- 应用层监听器订阅领域事件（如技能发布、评审提交、推广提交、举报提交），转换为通知分发调用。
- 解耦设计：事件与通知逻辑分离，便于扩展新的事件类型与通知模板。

```mermaid
sequenceDiagram
participant DomainEvt as "领域事件"
participant AppListener as "应用层监听器"
participant Dispatcher as "通知分发器"
DomainEvt->>AppListener : 事件到达
AppListener->>Dispatcher : 调用分发
Dispatcher-->>AppListener : 完成/忽略
```

图表来源
- [NotificationEventListener.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java)
- [PromotionSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/PromotionSubmittedEvent.java)
- [ReviewSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReviewSubmittedEvent.java)
- [SkillPublishedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SkillPublishedEvent.java)
- [ReportSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportSubmittedEvent.java)

章节来源
- [NotificationEventListener.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java)
- [PromotionSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/PromotionSubmittedEvent.java)
- [ReviewSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReviewSubmittedEvent.java)
- [SkillPublishedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SkillPublishedEvent.java)
- [ReportSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportSubmittedEvent.java)

## 依赖分析
- 内聚与耦合
  - 服务层内部职责清晰：通知服务专注 CRUD 与状态管理；偏好服务专注用户配置；分发器协调两者与 SSE；清理任务独立于业务流程。
  - 事件监听器与分发器之间通过接口解耦，便于替换实现或扩展新事件。
- 外部依赖
  - 数据持久化：JPA 仓储接口。
  - 实时推送：Spring MVC 的 SseEmitter。
  - 定时任务：基于注解的调度。

```mermaid
graph LR
Listener["事件监听器"] --> Dispatcher["通知分发器"]
Dispatcher --> PrefSvc["偏好服务"]
Dispatcher --> NotiSvc["通知服务"]
NotiSvc --> Repo["通知仓储"]
PrefSvc --> PrefRepo["偏好仓储"]
NotiSvc --> SSE["SSE 管理器"]
Cleaner["清理任务"] --> Repo
```

图表来源
- [NotificationEventListener.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java)
- [NotificationDispatcher.java:18-28](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationDispatcher.java#L18-L28)
- [NotificationPreferenceService.java:16-20](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationPreferenceService.java#L16-L20)
- [NotificationService.java:18-24](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java#L18-L24)
- [SseEmitterManager.java:16-26](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/sse/SseEmitterManager.java#L16-L26)
- [NotificationCleanupTask.java:20-23](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationCleanupTask.java#L20-L23)

章节来源
- [NotificationDispatcher.java:1-61](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationDispatcher.java#L1-L61)
- [NotificationPreferenceService.java:1-75](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationPreferenceService.java#L1-L75)
- [NotificationService.java:1-76](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java#L1-L76)
- [SseEmitterManager.java:1-137](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/sse/SseEmitterManager.java#L1-L137)
- [NotificationCleanupTask.java:1-45](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationCleanupTask.java#L1-L45)

## 性能考虑
- 数据层
  - 为通知表建立合适的索引（接收者、状态、创建时间），以支撑高频查询与清理任务。
  - 分页查询与批量更新减少单次事务压力。
- 服务层
  - 偏好查询采用默认值策略，避免频繁空值判断。
  - 标记已读与批量标记使用数据库层面的更新语句，降低 Java 侧开销。
- 实时推送
  - SSE 连接数限制与心跳保活，防止内存泄漏与无效连接占用。
  - 推送失败即时清理，避免堆积。
- 清理策略
  - 定时清理减少历史数据膨胀，提升查询性能与存储利用率。

## 故障排查指南
- SSE 推送失败
  - 现象：客户端未收到通知事件。
  - 排查：查看分发器日志中 SSE 推送告警；确认用户是否存在活跃连接；检查网络与客户端断线重连。
- 连接数超限
  - 现象：注册连接时报错提示达到上限。
  - 排查：评估并发峰值与心跳间隔；调整最大连接数阈值；检查是否有连接未正确关闭。
- 通知未显示
  - 现象：用户端看不到通知。
  - 排查：确认用户对该分类的站内信通道偏好是否启用；核对事件监听器是否触发；检查通知创建与查询条件。
- 权限与删除异常
  - 现象：标记已读/删除已读报错。
  - 排查：确认请求用户与通知接收者一致；确认通知状态为已读方可删除。

章节来源
- [NotificationDispatcher.java:55-58](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationDispatcher.java#L55-L58)
- [SseEmitterManager.java:37-39](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/sse/SseEmitterManager.java#L37-L39)
- [NotificationService.java:49-74](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java#L49-L74)

## 结论
通知模块以清晰的领域模型与分层服务为核心，结合事件驱动与 SSE 实时推送，实现了从事件到展示的完整闭环。通过偏好控制与清理任务保障用户体验与系统性能。未来可在通道枚举与适配器层扩展邮件、IM 等多渠道，同时完善监控与告警体系以进一步提升可观测性。

## 附录
- 配置项
  - 已读通知保留天数：skillhub.notification.cleanup.read-retention-days（默认30）
  - 未读通知保留天数：skillhub.notification.cleanup.unread-retention-days（默认90）
- 建议扩展
  - 新增通道：扩展枚举并在偏好服务与分发器中增加通道分支。
  - 多渠道适配：引入消息队列与异步处理器，实现可靠投递与重试。
  - 监控指标：连接数、推送成功率、清理数量、延迟等。