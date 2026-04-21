# 治理审核API

<cite>
**本文引用的文件**
- [ReviewController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java)
- [GovernanceController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java)
- [GovernanceWorkflowAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkflowAppService.java)
- [GovernanceWorkbenchAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkbenchAppService.java)
- [ReviewTaskRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ReviewTaskRequest.java)
- [ReviewTaskResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ReviewTaskResponse.java)
- [GovernanceSummaryResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/GovernanceSummaryResponse.java)
- [GovernanceInboxItemResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/GovernanceInboxItemResponse.java)
- [NotificationController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationController.java)
- [NotificationCleanupTask.java](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationCleanupTask.java)
- [GovernanceNotificationService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/GovernanceNotificationService.java)
- [UserNotificationRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/UserNotificationRepository.java)
- [UserNotificationStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/UserNotificationStatus.java)
- [ReviewControllerTest.java](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/controller/ReviewControllerTest.java)
- [GovernanceControllerTest.java](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/controller/GovernanceControllerTest.java)
- [NotificationControllerTest.java](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/controller/portal/NotificationControllerTest.java)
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
本文件系统化梳理 SkillHub 平台的“治理审核”能力，覆盖技能审核、用户审核（举报/报告）、平台治理与通知等模块的 API 规范。重点包括：
- 审核任务的创建、查询、审批/拒绝、撤回与文件预览下载
- 治理工作台：摘要、待办、活动、通知
- 权限控制与角色模型
- 多级审核流程与紧急处理场景的扩展建议
- 统计分析、报表与审计追踪的集成方式

## 项目结构
治理审核相关代码主要分布在后端应用层（controller、service）与领域层（notification、governance），并配合前端页面进行展示。

```mermaid
graph TB
subgraph "应用层"
RC["ReviewController<br/>审核API入口"]
GC["GovernanceController<br/>治理工作台API入口"]
GWS["GovernanceWorkflowAppService<br/>审核工作流编排"]
GBS["GovernanceWorkbenchAppService<br/>治理聚合服务"]
end
subgraph "领域层"
GNS["GovernanceNotificationService<br/>治理通知服务"]
UNR["UserNotificationRepository<br/>通知持久化"]
UNS["UserNotificationStatus<br/>通知状态枚举"]
end
RC --> GWS
GC --> GBS
GBS --> GNS
GNS --> UNR
UNR --> UNS
```

图表来源
- [ReviewController.java:35-230](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java#L35-L230)
- [GovernanceController.java:30-123](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java#L30-L123)
- [GovernanceWorkflowAppService.java:26-290](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkflowAppService.java#L26-L290)
- [GovernanceWorkbenchAppService.java:34-200](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkbenchAppService.java#L34-L200)
- [GovernanceNotificationService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/GovernanceNotificationService.java)
- [UserNotificationRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/UserNotificationRepository.java)
- [UserNotificationStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/UserNotificationStatus.java)

章节来源
- [ReviewController.java:35-230](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java#L35-L230)
- [GovernanceController.java:30-123](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java#L30-L123)

## 核心组件
- 审核控制器（ReviewController）：提供提交、审批、拒绝、撤回、列表、详情、文件预览/下载等接口。
- 治理控制器（GovernanceController）：提供治理摘要、待办、活动、通知列表与已读标记等接口。
- 工作流编排服务（GovernanceWorkflowAppService）：统一编排审核、推广、生命周期等治理动作。
- 治理聚合服务（GovernanceWorkbenchAppService）：聚合待办、活动、通知等治理视图。
- 通知服务（GovernanceNotificationService）：治理相关通知的查询、标记已读、清理策略等。

章节来源
- [ReviewController.java:35-230](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java#L35-L230)
- [GovernanceController.java:30-123](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java#L30-L123)
- [GovernanceWorkflowAppService.java:26-290](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkflowAppService.java#L26-L290)
- [GovernanceWorkbenchAppService.java:34-200](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkbenchAppService.java#L34-L200)

## 架构总览
治理审核API采用“控制器-应用服务-领域服务”的分层设计，控制器负责HTTP协议与鉴权上下文注入，应用服务作为工作流编排者，领域服务负责具体业务与数据访问。

```mermaid
sequenceDiagram
participant C as "客户端"
participant RC as "ReviewController"
participant GWS as "GovernanceWorkflowAppService"
participant GBS as "GovernanceWorkbenchAppService"
participant GNS as "GovernanceNotificationService"
C->>RC : "POST /reviews 提交审核任务"
RC->>GWS : "submitReview(...)"
GWS-->>RC : "返回任务详情"
RC-->>C : "201 Created + 任务响应"
C->>GC : "GET /governance/inbox 获取待办"
GC->>GBS : "listInbox(...)"
GBS-->>GC : "待办项分页结果"
GC-->>C : "200 OK + 待办列表"
C->>GC : "GET /governance/notifications 列出通知"
GC->>GNS : "listNotifications(...)"
GNS-->>GC : "通知分页结果"
GC-->>C : "200 OK + 通知列表"
```

图表来源
- [ReviewController.java:47-60](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java#L47-L60)
- [GovernanceController.java:58-96](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java#L58-L96)
- [GovernanceWorkflowAppService.java:47-52](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkflowAppService.java#L47-L52)
- [GovernanceWorkbenchAppService.java:99-137](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkbenchAppService.java#L99-L137)
- [GovernanceNotificationService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/GovernanceNotificationService.java)

## 详细组件分析

### 审核API（技能审核）
- 接口概览
  - 提交审核任务：POST /api/v1/reviews
  - 审批：POST /api/v1/reviews/{id}/approve
  - 拒绝：POST /api/v1/reviews/{id}/reject
  - 撤回：POST /api/v1/reviews/{id}/withdraw
  - 查询列表：GET /api/v1/reviews
  - 查询待办：GET /api/v1/reviews/pending
  - 我的提交：GET /api/v1/reviews/my-submissions
  - 详情：GET /api/v1/reviews/{id}
  - 技能详情：GET /api/v1/reviews/{id}/skill-detail
  - 文件预览/下载：GET /api/v1/reviews/{id}/file 或 /download

- 请求参数与响应
  - 提交审核：请求体为技能版本ID；响应为任务详情（含任务ID、命名空间、技能标识、版本、状态、提交人、时间戳等）。
  - 审批/拒绝：可选评论；响应同任务详情。
  - 列表/待办/我的提交：分页查询，支持按命名空间过滤、排序方向等。
  - 详情/技能详情：返回任务与技能维度的详细信息。
  - 文件预览/下载：路径校验防目录穿越；安全下载策略（重定向到签名URL或直接流式下载）。

- 权限与上下文
  - 控制器通过请求属性注入当前用户ID与命名空间角色映射，用于授权判断与审计上下文构建。

- 错误处理
  - 文件预览接口对非法路径返回400；下载时根据请求安全性和签名URL策略决定重定向或直接响应。

章节来源
- [ReviewController.java:47-230](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java#L47-L230)
- [ReviewTaskRequest.java:3-4](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ReviewTaskRequest.java#L3-L4)
- [ReviewTaskResponse.java:5-19](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ReviewTaskResponse.java#L5-L19)
- [ReviewControllerTest.java](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/controller/ReviewControllerTest.java)

```mermaid
sequenceDiagram
participant U as "用户"
participant RC as "ReviewController"
participant GWS as "GovernanceWorkflowAppService"
participant S as "领域服务/仓储"
U->>RC : "POST /reviews"
RC->>RC : "校验用户身份与命名空间角色"
RC->>GWS : "submitReview(skillVersionId, userId, roles, auditCtx)"
GWS->>S : "创建/持久化审核任务"
S-->>GWS : "保存成功"
GWS-->>RC : "返回任务详情"
RC-->>U : "201 Created + 任务响应"
```

图表来源
- [ReviewController.java:47-60](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java#L47-L60)
- [GovernanceWorkflowAppService.java:47-52](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkflowAppService.java#L47-L52)

### 治理工作台API（摘要/待办/活动/通知）
- 接口概览
  - 摘要：GET /api/v1/governance/summary
  - 待办：GET /api/v1/governance/inbox（支持type过滤）
  - 活动：GET /api/v1/governance/activity（平台可见）
  - 通知：GET /api/v1/governance/notifications
  - 标记已读：POST /api/v1/governance/notifications/{id}/read

- 数据模型
  - 摘要：待审任务数、待审推广数、待审举报数、未读通知数
  - 待办：类型、ID、标题、副标题、时间戳、命名空间、技能标识
  - 通知：分类、实体类型/ID、标题、正文、状态、创建/已读时间

- 权限与范围
  - 摘要与待办会根据用户在命名空间的角色与平台角色（如管理员/审计员）进行数据范围裁剪。
  - 活动仅对具备平台治理/审计权限的用户开放。

章节来源
- [GovernanceController.java:48-121](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java#L48-L121)
- [GovernanceWorkbenchAppService.java:80-198](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkbenchAppService.java#L80-L198)
- [GovernanceSummaryResponse.java:3-9](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/GovernanceSummaryResponse.java#L3-L9)
- [GovernanceInboxItemResponse.java:3-12](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/GovernanceInboxItemResponse.java#L3-L12)

```mermaid
sequenceDiagram
participant U as "用户"
participant GC as "GovernanceController"
participant GBS as "GovernanceWorkbenchAppService"
participant GNS as "GovernanceNotificationService"
U->>GC : "GET /governance/inbox?type=REVIEW&page=0&size=20"
GC->>GBS : "listInbox(userId, nsRoles, platformRoles, type, page, size)"
GBS-->>GC : "待办项分页"
GC-->>U : "200 OK + 待办列表"
U->>GC : "GET /governance/notifications?page=0&size=20"
GC->>GNS : "listNotifications(userId, page, size)"
GNS-->>GC : "通知分页"
GC-->>U : "200 OK + 通知列表"
U->>GC : "POST /governance/notifications/{id}/read"
GC->>GNS : "markRead(id, userId)"
GNS-->>GC : "已读通知"
GC-->>U : "200 OK + 通知详情"
```

图表来源
- [GovernanceController.java:58-103](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java#L58-L103)
- [GovernanceWorkbenchAppService.java:99-137](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkbenchAppService.java#L99-L137)
- [GovernanceNotificationService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/GovernanceNotificationService.java)

### 通知与清理
- 通知路由与目标
  - 不同事件类型（如审核提交、推广提交、举报提交、发布相关）会映射到不同的前端路由目标。
- 清理策略
  - 定时任务按保留天数清理已读/未读通知，避免存储膨胀。

章节来源
- [NotificationController.java:112-143](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationController.java#L112-L143)
- [NotificationCleanupTask.java:35-43](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationCleanupTask.java#L35-L43)

```mermaid
flowchart TD
Start(["定时触发"]) --> Now["计算当前时间"]
Now --> CalcRead["计算已读保留截止时间"]
Now --> CalcUnread["计算未读保留截止时间"]
CalcRead --> DeleteRead["删除已读过期通知"]
CalcUnread --> DeleteUnread["删除未读过期通知"]
DeleteRead --> Log["记录清理日志"]
DeleteUnread --> Log
Log --> End(["完成"])
```

图表来源
- [NotificationCleanupTask.java:35-43](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationCleanupTask.java#L35-L43)

### 权限控制与审计上下文
- 用户身份与角色
  - 控制器通过请求属性注入 userId 与命名空间角色映射，用于授权与审计上下文。
- 平台角色
  - 摘要、待办、活动等视图会根据平台角色（如 SKILL_ADMIN、SUPER_ADMIN、AUDITOR）调整可见性与范围。
- 审计上下文
  - 所有治理操作均携带审计上下文（请求IP、UA、时间等），用于审计追踪。

章节来源
- [ReviewController.java:48-50](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java#L48-L50)
- [GovernanceController.java:49-51](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java#L49-L51)
- [GovernanceWorkbenchAppService.java:191-198](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkbenchAppService.java#L191-L198)

## 依赖分析
- 控制器依赖应用服务；应用服务再依赖各领域服务与仓储。
- 治理通知服务依赖通知仓储与状态枚举。
- 前端通过路由与通知目标映射跳转至对应页面。

```mermaid
graph LR
RC["ReviewController"] --> GWS["GovernanceWorkflowAppService"]
GC["GovernanceController"] --> GBS["GovernanceWorkbenchAppService"]
GBS --> GNS["GovernanceNotificationService"]
GNS --> UNR["UserNotificationRepository"]
UNR --> UNS["UserNotificationStatus"]
```

图表来源
- [ReviewController.java:35-45](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java#L35-L45)
- [GovernanceController.java:30-46](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java#L30-L46)
- [GovernanceWorkflowAppService.java:26-45](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkflowAppService.java#L26-L45)
- [GovernanceWorkbenchAppService.java:34-74](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkbenchAppService.java#L34-L74)
- [UserNotificationRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/UserNotificationRepository.java)
- [UserNotificationStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/UserNotificationStatus.java)

## 性能考虑
- 分页与大小限制：默认每页20条，建议前端按需调整并合理设置最大页大小。
- 路径校验：文件预览严格校验路径，避免目录穿越与资源滥用。
- 下载策略：优先使用签名URL以降低后端带宽压力；非HTTPS场景下可直接流式下载。
- 通知清理：定时清理过期通知，减少查询与存储压力。

## 故障排查指南
- 审核任务无法创建
  - 检查提交的技能版本ID是否有效、用户是否有相应命名空间权限。
  - 参考：[ReviewController.java:47-60](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java#L47-L60)
- 文件预览失败
  - 确认路径不包含“..”或绝对路径；检查用户对技能版本的访问权限。
  - 参考：[ReviewController.java:161-180](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java#L161-L180)
- 通知未显示或未读
  - 使用“标记已读”接口确认状态；检查通知保留策略与清理任务。
  - 参考：[GovernanceController.java:98-103](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java#L98-L103)、[NotificationCleanupTask.java:35-43](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationCleanupTask.java#L35-L43)
- 测试验证
  - 可参考单元测试用例定位问题：[ReviewControllerTest.java](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/controller/ReviewControllerTest.java)、[GovernanceControllerTest.java](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/controller/GovernanceControllerTest.java)、[NotificationControllerTest.java](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/controller/portal/NotificationControllerTest.java)

章节来源
- [ReviewController.java:161-180](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java#L161-L180)
- [GovernanceController.java:98-103](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java#L98-L103)
- [NotificationCleanupTask.java:35-43](file://server/skillhub-notification/src/main/java/com/iflytek/skillhub/notification/service/NotificationCleanupTask.java#L35-L43)
- [ReviewControllerTest.java](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/controller/ReviewControllerTest.java)
- [GovernanceControllerTest.java](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/controller/GovernanceControllerTest.java)
- [NotificationControllerTest.java](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/controller/portal/NotificationControllerTest.java)

## 结论
本治理审核API以清晰的分层与职责划分支撑了从“任务创建—审批—通知—统计”的完整闭环。通过严格的权限控制与审计上下文，确保治理过程可追溯、可审计。建议在生产环境中结合测试用例与清理策略，持续保障系统的稳定性与性能。

## 附录

### API清单与规范

- 审核任务
  - 提交审核：POST /api/v1/reviews
    - 请求体：技能版本ID
    - 成功响应：201 Created + 任务详情
    - 参考：[ReviewController.java:47-60](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java#L47-L60)、[ReviewTaskRequest.java:3-4](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ReviewTaskRequest.java#L3-L4)
  - 审批：POST /api/v1/reviews/{id}/approve
    - 请求体：可选评论
    - 成功响应：200 OK + 任务详情
    - 参考：[ReviewController.java:62-78](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java#L62-L78)
  - 拒绝：POST /api/v1/reviews/{id}/reject
    - 请求体：可选评论
    - 成功响应：200 OK + 任务详情
    - 参考：[ReviewController.java:80-96](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java#L80-L96)
  - 撤回：POST /api/v1/reviews/{id}/withdraw
    - 成功响应：200 OK
    - 参考：[ReviewController.java:98-104](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java#L98-L104)
  - 列表：GET /api/v1/reviews
    - 查询参数：status、namespaceId、page、size、sortDirection
    - 成功响应：200 OK + 分页结果
    - 参考：[ReviewController.java:106-118](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java#L106-L118)
  - 待办：GET /api/v1/reviews/pending
    - 查询参数：namespaceId、page、size
    - 成功响应：200 OK + 分页结果
    - 参考：[ReviewController.java:120-130](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java#L120-L130)
  - 我的提交：GET /api/v1/reviews/my-submissions
    - 查询参数：page、size
    - 成功响应：200 OK + 分页结果
    - 参考：[ReviewController.java:132-137](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java#L132-L137)
  - 详情：GET /api/v1/reviews/{id}
    - 成功响应：200 OK + 任务详情
    - 参考：[ReviewController.java:139-144](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java#L139-L144)
  - 技能详情：GET /api/v1/reviews/{id}/skill-detail
    - 成功响应：200 OK + 技能详情
    - 参考：[ReviewController.java:146-154](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java#L146-L154)
  - 文件预览：GET /api/v1/reviews/{id}/file?path=...
    - 成功响应：200 OK + 文件流（二进制）
    - 参考：[ReviewController.java:161-180](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java#L161-L180)
  - 版本包下载：GET /api/v1/reviews/{id}/download
    - 成功响应：302 Found（签名URL）或 200 OK（直接流）
    - 参考：[ReviewController.java:182-206](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java#L182-L206)

- 治理工作台
  - 摘要：GET /api/v1/governance/summary
    - 成功响应：200 OK + 摘要（待审/待审推广/待审举报/未读通知）
    - 参考：[GovernanceController.java:48-56](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java#L48-L56)、[GovernanceSummaryResponse.java:3-9](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/GovernanceSummaryResponse.java#L3-L9)
  - 待办：GET /api/v1/governance/inbox
    - 查询参数：type、page、size
    - 成功响应：200 OK + 分页结果（含类型、标题、时间戳等）
    - 参考：[GovernanceController.java:58-76](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java#L58-L76)、[GovernanceInboxItemResponse.java:3-12](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/GovernanceInboxItemResponse.java#L3-L12)
  - 活动：GET /api/v1/governance/activity
    - 查询参数：page、size
    - 成功响应：200 OK + 分页结果（审计动作）
    - 参考：[GovernanceController.java:78-84](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java#L78-L84)
  - 通知：GET /api/v1/governance/notifications
    - 查询参数：page、size
    - 成功响应：200 OK + 分页结果（通知）
    - 参考：[GovernanceController.java:86-96](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java#L86-L96)
  - 标记已读：POST /api/v1/governance/notifications/{id}/read
    - 成功响应：200 OK + 通知详情
    - 参考：[GovernanceController.java:98-103](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java#L98-L103)

- 通知路由映射（示例）
  - 审核提交 → /dashboard/reviews/{id}
  - 推广提交 → /dashboard/promotions
  - 举报提交 → /dashboard/reports
  - 发布/技能 → /space/{namespace}/{slug}
  - 其他 → /dashboard/notifications
  - 参考：[NotificationController.java:112-126](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NotificationController.java#L112-L126)