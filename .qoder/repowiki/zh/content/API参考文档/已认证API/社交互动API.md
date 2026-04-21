# 社交互动API

<cite>
**本文引用的文件**
- [NotificationController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationController.java)
- [NotificationPreferenceController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationPreferenceController.java)
- [NotificationService.java](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java)
- [NotificationPreferenceService.java](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationPreferenceService.java)
- [NotificationDispatcher.java](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationDispatcher.java)
- [Notification.java](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/Notification.java)
- [GovernanceNotificationService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/GovernanceNotificationService.java)
- [UserNotification.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/UserNotification.java)
- [use-notification-sse.ts](file://web/src/features/notification/use-notification-sse.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向后端与前端开发者，系统性梳理 SkillHub 平台的社交互动与通知体系，覆盖以下能力：
- 通知管理：分页列表、未读计数、单条标记已读、全部标记已读、删除已读、SSE 实时推送
- 通知偏好：应用内通知偏好开关、批量更新
- 前端集成：SSE 连接、未读计数缓存、事件监听与状态同步
- 数据模型：通知实体、治理通知实体、通知偏好实体
- 错误处理与鉴权：基于用户上下文的鉴权、参数校验与异常抛出

注意：当前代码库中未发现“技能评分”“收藏/取消收藏”“下载统计”“社交数据聚合/排行榜/用户行为分析”等接口的具体实现。本文档聚焦于现有通知与偏好相关接口，并在相应章节给出扩展建议。

## 项目结构
后端采用多模块划分，社交与通知相关逻辑主要分布在以下模块：
- skillhub-app：对外 HTTP 控制器（通知、偏好）
- skillhub-notification：通知领域服务与持久化
- skillhub-domain：治理通知与用户通知实体及服务
- web：前端通知 SSE 集成与状态管理

```mermaid
graph TB
subgraph "后端"
APP["skillhub-app<br/>控制器层"]
NOTI_DOMAIN["skillhub-notification<br/>通知领域"]
DOMAIN["skillhub-domain<br/>治理与用户通知"]
end
subgraph "前端"
WEB["web<br/>通知SSE集成"]
end
APP --> NOTI_DOMAIN
APP --> DOMAIN
WEB --> APP
```

图表来源
- [NotificationController.java:23-40](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationController.java#L23-L40)
- [NotificationPreferenceController.java:16-27](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationPreferenceController.java#L16-L27)
- [use-notification-sse.ts:34-49](file://web/src/features/notification/use-notification-sse.ts#L34-L49)

章节来源
- [NotificationController.java:23-40](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationController.java#L23-L40)
- [NotificationPreferenceController.java:16-27](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationPreferenceController.java#L16-L27)
- [use-notification-sse.ts:34-49](file://web/src/features/notification/use-notification-sse.ts#L34-L49)

## 核心组件
- 控制器层
  - 通知控制器：提供通知列表、未读计数、标记已读、全部标记已读、删除已读、SSE 接入
  - 通知偏好控制器：提供偏好查询与批量更新
- 领域服务层
  - 通知服务：创建通知、分页查询、未读计数、标记已读、全部标记已读、删除已读
  - 通知偏好服务：按用户查询/更新偏好，支持去重校验
  - 通知派发器：根据用户偏好过滤后持久化并推送 SSE
- 持久化层
  - 通知实体：收件人、分类、事件类型、标题、正文、实体类型/ID、状态、时间戳
  - 用户通知实体：治理类通知的用户可见集合
- 前端集成
  - SSE 连接：建立与断开连接、事件监听、查询客户端缓存更新
  - 未读计数缓存：本地缓存未读数，避免频繁请求

章节来源
- [NotificationController.java:42-84](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationController.java#L42-L84)
- [NotificationPreferenceController.java:29-57](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationPreferenceController.java#L29-L57)
- [NotificationService.java:26-75](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java#L26-L75)
- [NotificationPreferenceService.java:25-73](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationPreferenceService.java#L25-L73)
- [NotificationDispatcher.java:31-60](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationDispatcher.java#L31-L60)
- [Notification.java:6-45](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/Notification.java#L6-L45)
- [GovernanceNotificationService.java:27-74](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/GovernanceNotificationService.java#L27-L74)
- [UserNotification.java:13-48](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/UserNotification.java#L13-L48)
- [use-notification-sse.ts:34-49](file://web/src/features/notification/use-notification-sse.ts#L34-L49)

## 架构总览
通知系统由“控制器 → 领域服务 → 持久化”三层组成，前端通过 SSE 实时接收通知；派发器在写库后触发 SSE 推送。

```mermaid
sequenceDiagram
participant FE as "前端"
participant CTRL as "通知控制器"
participant SVC as "通知服务"
participant DISP as "通知派发器"
participant DB as "数据库"
FE->>CTRL : GET /api/v1/notifications?page&size
CTRL->>SVC : 分页查询(用户ID, 分类, 分页)
SVC->>DB : 查询通知
DB-->>SVC : 结果集
SVC-->>CTRL : Page<通知>
CTRL-->>FE : 200 OK + 分页响应
DISP->>SVC : 创建通知(收件人, 分类, 事件, 标题, 正文, 实体)
SVC->>DB : 插入通知
DISP->>FE : SSE 推送(事件JSON)
```

图表来源
- [NotificationController.java:42-53](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationController.java#L42-L53)
- [NotificationService.java:26-41](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java#L26-L41)
- [NotificationDispatcher.java:39-58](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationDispatcher.java#L39-L58)

## 详细组件分析

### 通知控制器 API
- 列表查询
  - 方法与路径：GET /api/v1/notifications
  - 权限：需登录（从 RequestAttribute 读取 userId）
  - 参数：
    - category：可选，枚举值（非法值会抛错）
    - page：默认 0，最小 0
    - size：默认 20，范围 [1, 100]
  - 返回：分页结果，包含目标路由解析
- 未读计数
  - 方法与路径：GET /api/v1/notifications/unread-count
  - 返回：{ count: number }
- 单条标记已读
  - 方法与路径：PUT /api/v1/notifications/{id}/read
  - 校验：仅允许操作自己的通知
- 全部标记已读
  - 方法与路径：PUT /api/v1/notifications/read-all
  - 返回：{ updated: number }
- 删除已读
  - 方法与路径：DELETE /api/v1/notifications/{id}
  - 校验：仅允许删除自己的已读通知
- SSE 接入
  - 方法与路径：GET /api/v1/notifications/sse
  - 返回：SseEmitter，用于实时推送

章节来源
- [NotificationController.java:42-84](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationController.java#L42-L84)
- [NotificationController.java:105-126](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationController.java#L105-L126)
- [NotificationController.java:139-148](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationController.java#L139-L148)

### 通知偏好控制器 API
- 查询偏好
  - 方法与路径：GET /api/v1/notification-preferences
  - 返回：按分类枚举的偏好视图（IN_APP）
- 批量更新偏好
  - 方法与路径：PUT /api/v1/notification-preferences
  - 请求体：List<{ category, channel, enabled }>
  - 校验：channel 必须为 IN_APP；同一用户+分类+通道不可重复

章节来源
- [NotificationPreferenceController.java:29-57](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationPreferenceController.java#L29-L57)
- [NotificationPreferenceController.java:59-73](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationPreferenceController.java#L59-L73)

### 通知服务与派发流程
- 创建通知
  - 输入：收件人、分类、事件类型、标题、正文 JSON、实体类型与 ID
  - 输出：持久化后的通知对象
- 分页查询
  - 支持按分类过滤
- 未读计数
  - 统计 UNREAD 数量
- 标记已读/全部已读/删除已读
  - 标记已读：校验归属
  - 全部已读：批量更新
  - 删除已读：仅允许删除自己的已读项
- 派发流程
  - 依据用户偏好过滤（IN_APP）
  - 写库后通过 SSE 推送
  - SSE 失败不阻塞写库

```mermaid
flowchart TD
Start(["派发入口"]) --> CheckPref["检查用户偏好(IN_APP)"]
CheckPref --> Enabled{"是否启用?"}
Enabled --> |否| Skip["跳过派发"]
Enabled --> |是| Persist["持久化通知"]
Persist --> SSE["SSE 推送"]
SSE --> Done(["完成"])
Skip --> Done
```

图表来源
- [NotificationDispatcher.java:31-60](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationDispatcher.java#L31-L60)
- [NotificationService.java:26-41](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java#L26-L41)

章节来源
- [NotificationService.java:26-75](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java#L26-L75)
- [NotificationDispatcher.java:31-60](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationDispatcher.java#L31-L60)

### 数据模型
- 通知实体（notification）
  - 关键字段：收件人、分类、事件类型、标题、正文 JSON、实体类型/ID、状态、创建/读取时间
- 用户通知实体（user_notification）
  - 用于治理类通知，字段与通知实体类似，但存储在独立表中
- 通知偏好实体
  - 字段：用户ID、分类、通道、启用状态

```mermaid
erDiagram
NOTIFICATION {
bigint id PK
varchar recipient_id
enum category
varchar event_type
varchar title
text body_json
varchar entity_type
bigint entity_id
enum status
timestamp created_at
timestamp read_at
}
USER_NOTIFICATION {
bigint id PK
varchar user_id
varchar category
varchar entity_type
bigint entity_id
varchar title
text body_json
enum status
timestamp created_at
timestamp read_at
}
NOTIFICATION_PREFERENCE {
bigint id PK
varchar user_id
enum category
enum channel
boolean enabled
}
```

图表来源
- [Notification.java:6-45](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/Notification.java#L6-L45)
- [UserNotification.java:13-48](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/UserNotification.java#L13-L48)

章节来源
- [Notification.java:6-45](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/domain/Notification.java#L6-L45)
- [UserNotification.java:13-48](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/UserNotification.java#L13-L48)

### 前端集成（SSE）
- 建立连接
  - 在有 userId 时发起 SSE 连接，注册监听器，断开时清理
- 事件处理
  - 使用查询客户端缓存进行状态更新
- 未读计数
  - 可结合后端未读计数接口或前端本地缓存

```mermaid
sequenceDiagram
participant FE as "前端"
participant SSE as "SSE连接"
participant CTRL as "通知控制器"
participant SVC as "通知服务"
FE->>CTRL : GET /api/v1/notifications/sse
CTRL-->>FE : SseEmitter
CTRL->>SSE : 推送事件(JSON)
FE->>FE : 解析事件并更新本地状态
FE->>CTRL : GET /api/v1/notifications/unread-count
CTRL->>SVC : 计算未读数
SVC-->>CTRL : 数字
CTRL-->>FE : {count}
```

图表来源
- [use-notification-sse.ts:34-49](file://web/src/features/notification/use-notification-sse.ts#L34-L49)
- [NotificationController.java:81-84](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationController.java#L81-L84)
- [NotificationController.java:55-59](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationController.java#L55-L59)

章节来源
- [use-notification-sse.ts:34-49](file://web/src/features/notification/use-notification-sse.ts#L34-L49)
- [NotificationController.java:81-84](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationController.java#L81-L84)
- [NotificationController.java:55-59](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationController.java#L55-L59)

## 依赖关系分析
- 控制器依赖领域服务与 SSE 管理器
- 领域服务依赖仓库与时钟
- 派发器依赖偏好服务、通知服务与 SSE 管理器
- 前端依赖控制器提供的 SSE 接口与分页/未读接口

```mermaid
graph LR
CTRL["通知控制器"] --> SVC["通知服务"]
CTRL --> PREF_CTRL["通知偏好控制器"]
PREF_CTRL --> PREF_SVC["通知偏好服务"]
SVC --> REPO["通知仓库"]
DISP["通知派发器"] --> PREF_SVC
DISP --> SVC
FE["前端"] --> CTRL
```

图表来源
- [NotificationController.java:23-40](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationController.java#L23-L40)
- [NotificationPreferenceController.java:16-27](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationPreferenceController.java#L16-L27)
- [NotificationService.java:15-24](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java#L15-L24)
- [NotificationDispatcher.java:31-41](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationDispatcher.java#L31-L41)

章节来源
- [NotificationController.java:23-40](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationController.java#L23-L40)
- [NotificationPreferenceController.java:16-27](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationPreferenceController.java#L16-L27)
- [NotificationService.java:15-24](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java#L15-L24)
- [NotificationDispatcher.java:31-41](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationDispatcher.java#L31-L41)

## 性能考虑
- SSE 连接池与心跳
  - 合理设置超时与重连策略，避免长连接占用资源
- 分页与排序
  - 列表接口默认按创建时间倒序，建议在数据库层面建立复合索引（收件人+状态+时间）
- 未读计数
  - 可在 Redis 中维护每个用户的未读计数，写库成功后原子性加一；SSE 推送时减一；拉取时回源校准
- 批量操作
  - 全部标记已读使用批量更新，减少往返
- 偏好过滤
  - 派发前先查偏好，避免无效写库与推送

[本节为通用性能建议，无需特定文件来源]

## 故障排查指南
- 无权限/非本人通知
  - 标记已读与删除已读会校验归属，若失败返回禁止访问错误
- 未找到通知
  - 标记已读/删除已读时若通知不存在，返回未找到错误
- 非法参数
  - 分类枚举非法、请求体为空、重复的偏好命令均会抛出参数错误
- SSE 推送失败
  - 写库成功但 SSE 推送异常不会影响持久化，属于非关键错误

章节来源
- [NotificationService.java:48-74](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java#L48-L74)
- [NotificationController.java:139-148](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationController.java#L139-L148)
- [NotificationPreferenceService.java:58-73](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationPreferenceService.java#L58-L73)
- [NotificationDispatcher.java:55-58](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationDispatcher.java#L55-L58)

## 结论
- 当前代码库提供了完善的通知与偏好接口，覆盖了通知的全生命周期管理与前端实时推送
- 若需扩展“技能评分”“收藏/取消收藏”“下载统计”“社交聚合/排行榜/行为分析”，可在现有控制器与服务模式下新增领域服务与实体，并复用通知派发与 SSE 推送机制
- 建议在新增接口中统一鉴权与参数校验，确保一致的错误码与响应格式

[本节为总结性内容，无需特定文件来源]

## 附录

### API 定义与使用要点

- 通知列表
  - 路径：GET /api/v1/notifications
  - 查询参数：category（可选）、page（默认 0）、size（默认 20，最大 100）
  - 返回：分页通知列表，包含目标类型/路由
- 未读计数
  - 路径：GET /api/v1/notifications/unread-count
  - 返回：{ count }
- 标记单条已读
  - 路径：PUT /api/v1/notifications/{id}/read
- 全部标记已读
  - 路径：PUT /api/v1/notifications/read-all
  - 返回：{ updated }
- 删除已读
  - 路径：DELETE /api/v1/notifications/{id}
- SSE 接入
  - 路径：GET /api/v1/notifications/sse
  - 响应：SseEmitter，事件包含通知字段

- 通知偏好
  - 查询：GET /api/v1/notification-preferences
  - 更新：PUT /api/v1/notification-preferences
    - 请求体：List<{ category, channel=IN_APP, enabled:boolean }>
    - 校验：同一用户+分类+通道不可重复

章节来源
- [NotificationController.java:42-84](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationController.java#L42-L84)
- [NotificationPreferenceController.java:29-57](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationPreferenceController.java#L29-L57)

### 权限与错误码参考
- 鉴权
  - 控制器通过 RequestAttribute 注入 userId，所有操作以 userId 作为边界
- 常见错误
  - 未找到通知：通知不存在或非本人
  - 无权限：非通知归属者
  - 参数非法：分类枚举无效、请求体为空、偏好重复

章节来源
- [NotificationController.java:139-148](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationController.java#L139-L148)
- [NotificationService.java:48-74](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationService.java#L48-L74)
- [NotificationPreferenceService.java:58-73](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationPreferenceService.java#L58-L73)

### 扩展建议（非现有实现）
- 技能评分
  - 新增评分实体与服务，提供提交/修改/删除接口；评分变更可派发“评分更新”事件并通过 SSE 推送
- 收藏/取消收藏
  - 新增收藏实体与服务，提供收藏/取消收藏接口；变更后派发“收藏变更”事件
- 下载统计
  - 在下载事件中累加统计，提供聚合查询接口；可结合 Redis 缓存热点技能的统计
- 社交聚合/排行榜/行为分析
  - 基于事件日志与统计表，提供聚合查询与排行榜接口；对高频查询使用缓存与物化视图

[本节为概念性扩展建议，无需特定文件来源]