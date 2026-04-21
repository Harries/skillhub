# 审核与举报领域（Review & Report Domain）

<cite>
**本文引用的文件**
- [SkillReportService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java)
- [SkillReport.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReport.java)
- [SkillReportStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportStatus.java)
- [SkillReportDisposition.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportDisposition.java)
- [ReportSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportSubmittedEvent.java)
- [ReportResolvedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportResolvedEvent.java)
- [SkillGovernanceService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillGovernanceService.java)
- [GovernanceNotificationService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/GovernanceNotificationService.java)
- [AdminProfileReviewAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminProfileReviewAppService.java)
- [ReviewPortalAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/ReviewPortalAppService.java)
- [ReviewSkillDetailAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/ReviewSkillDetailAppService.java)
- [AdminProfileReviewController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminProfileReviewController.java)
- [ReviewController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java)
- [SkillReportController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java)
- [AdminSkillReportController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillReportController.java)
- [AuditLogService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java)
- [SkillRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillRepository.java)
- [SkillReportRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportRepository.java)
- [UserNotificationRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/UserNotificationRepository.java)
- [UserNotification.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/UserNotification.java)
- [UserNotificationStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/UserNotificationStatus.java)
- [GovernanceWorkbenchAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkbenchAppService.java)
- [GovernanceWorkflowAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkflowAppService.java)
- [GovernanceController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java)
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
本文件聚焦“审核与举报领域”，系统性梳理举报系统的提交、处理与状态跟踪，以及治理通知服务的消息持久化与分发机制；同时阐明审核相关的权限校验、任务分配与决策执行的实现逻辑，并给出举报处理、审核流程与通知推送的异步处理机制说明。文档面向开发者与运维人员，兼顾可读性与工程落地。

## 项目结构
该领域主要由以下层次构成：
- 领域层（Domain）：举报实体与状态、治理服务、通知服务、事件模型等
- 应用层（App Service）：面向门户与后台的审核与举报应用服务
- 控制器层（Controller）：对外暴露的REST接口
- 基础设施与仓储：仓库接口与审计日志服务等

```mermaid
graph TB
subgraph "控制器层"
C1["ReviewController"]
C2["AdminProfileReviewController"]
C3["SkillReportController"]
C4["AdminSkillReportController"]
C5["GovernanceController"]
end
subgraph "应用服务层"
S1["ReviewPortalAppService"]
S2["AdminProfileReviewAppService"]
S3["ReviewSkillDetailAppService"]
S4["GovernanceWorkbenchAppService"]
S5["GovernanceWorkflowAppService"]
end
subgraph "领域服务层"
D1["SkillReportService"]
D2["SkillGovernanceService"]
D3["GovernanceNotificationService"]
end
subgraph "领域模型与事件"
M1["SkillReport"]
M2["SkillReportStatus"]
M3["SkillReportDisposition"]
E1["ReportSubmittedEvent"]
E2["ReportResolvedEvent"]
end
subgraph "基础设施"
R1["SkillRepository"]
R2["SkillReportRepository"]
R3["UserNotificationRepository"]
A1["AuditLogService"]
end
C1 --> S1
C2 --> S2
C3 --> S1
C4 --> S2
C5 --> S4
C5 --> S5
S1 --> D1
S2 --> D1
S1 --> D2
S2 --> D2
S4 --> D3
S5 --> D3
D1 --> R1
D1 --> R2
D1 --> D2
D1 --> D3
D1 --> A1
D3 --> R3
```

图示来源
- [ReviewController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java)
- [AdminProfileReviewController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminProfileReviewController.java)
- [SkillReportController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java)
- [AdminSkillReportController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillReportController.java)
- [GovernanceController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java)
- [ReviewPortalAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/ReviewPortalAppService.java)
- [AdminProfileReviewAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminProfileReviewAppService.java)
- [ReviewSkillDetailAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/ReviewSkillDetailAppService.java)
- [GovernanceWorkbenchAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkbenchAppService.java)
- [GovernanceWorkflowAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkflowAppService.java)
- [SkillReportService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java)
- [SkillGovernanceService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillGovernanceService.java)
- [GovernanceNotificationService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/GovernanceNotificationService.java)
- [SkillReport.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReport.java)
- [SkillReportStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportStatus.java)
- [SkillReportDisposition.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportDisposition.java)
- [ReportSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportSubmittedEvent.java)
- [ReportResolvedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportResolvedEvent.java)
- [SkillRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillRepository.java)
- [SkillReportRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportRepository.java)
- [UserNotificationRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/UserNotificationRepository.java)
- [AuditLogService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java)

章节来源
- [ReviewController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java)
- [AdminProfileReviewController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminProfileReviewController.java)
- [SkillReportController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java)
- [AdminSkillReportController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillReportController.java)
- [GovernanceController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java)

## 核心组件
- 举报服务（SkillReportService）：负责举报提交、处理（解决/驳回）、与治理动作联动（隐藏/归档），并记录审计日志与发布领域事件
- 治理服务（SkillGovernanceService）：提供技能隐藏、归档、解隐、解档、版本撤回/下架等治理能力
- 通知服务（GovernanceNotificationService）：持久化治理类通知，支持列表、分页、未读计数与标记已读
- 举报领域模型：举报实体、状态枚举、处置选项
- 事件模型：举报提交/解决事件
- 审核应用服务：门户与后台的审核入口服务
- 控制器：对外暴露的REST接口

章节来源
- [SkillReportService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java)
- [SkillGovernanceService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillGovernanceService.java)
- [GovernanceNotificationService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/GovernanceNotificationService.java)
- [SkillReport.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReport.java)
- [SkillReportStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportStatus.java)
- [SkillReportDisposition.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportDisposition.java)
- [ReportSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportSubmittedEvent.java)
- [ReportResolvedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportResolvedEvent.java)

## 架构总览
举报与审核领域采用清晰的分层架构：
- 控制器接收请求，调用应用服务
- 应用服务编排领域服务与仓储
- 领域服务执行业务规则、权限校验与治理动作
- 通过审计日志与事件总线实现可观测性与异步扩展
- 通知服务负责用户侧消息持久化与查询

```mermaid
sequenceDiagram
participant U as "用户/审核员"
participant Ctrl as "控制器"
participant App as "应用服务"
participant Domain as "领域服务"
participant Repo as "仓储/存储"
participant Audit as "审计日志"
participant Event as "事件总线"
participant Notify as "通知服务"
U->>Ctrl : 提交举报/处理举报
Ctrl->>App : 转发请求
App->>Domain : 执行业务逻辑
Domain->>Repo : 读写数据
Domain->>Audit : 记录审计
Domain->>Event : 发布领域事件
Domain->>Notify : 写入用户通知
Notify-->>U : 通知可见
Event-->>外部订阅者 : 事件广播
```

图示来源
- [SkillReportService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java)
- [GovernanceNotificationService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/GovernanceNotificationService.java)
- [AuditLogService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java)
- [ReportSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportSubmittedEvent.java)
- [ReportResolvedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportResolvedEvent.java)

## 详细组件分析

### 举报服务（SkillReportService）
职责与流程
- 举报提交：校验技能状态、举报人与重复性，保存举报并记录审计日志，发布“举报已提交”事件
- 举报处理：支持“仅解决”、“解决并隐藏”、“解决并归档”三种处置；对“隐藏/归档”联动治理服务；更新举报状态、记录处理人与时间，发布“举报已解决”事件，向举报人推送治理通知
- 举报驳回：校验待处理状态，更新为“已驳回”，记录审计日志，发布事件并推送通知

关键点
- 权限与前置条件：禁止自举报、不可对非活跃或隐藏技能举报、同一举报人对同一技能的重复待处理举报
- 处置联动：当处置为“隐藏/归档”时，委托治理服务执行对应动作
- 异步扩展：通过ApplicationEventPublisher发布领域事件，供下游订阅者消费
- 审计追踪：统一通过审计日志服务记录操作上下文

```mermaid
flowchart TD
Start(["开始"]) --> Validate["校验参数与前置条件"]
Validate --> Valid{"有效？"}
Valid --> |否| Err["抛出异常"]
Valid --> |是| Save["保存举报记录"]
Save --> Audit["记录审计日志"]
Audit --> PublishEvt["发布举报已提交事件"]
PublishEvt --> End(["结束"])
ResolveStart(["处理举报"]) --> RequirePending["获取并校验待处理举报"]
RequirePending --> Disposition{"处置类型？"}
Disposition --> |仅解决| SetResolved["设置为已解决"]
Disposition --> |隐藏| Hide["调用治理服务隐藏技能"]
Disposition --> |归档| Archive["调用治理服务归档技能"]
Hide --> SetResolved
Archive --> SetResolved
SetResolved --> SaveResolved["保存并记录审计"]
SaveResolved --> PublishResolvedEvt["发布举报已解决事件"]
PublishResolvedEvt --> NotifyUser["向举报人推送治理通知"]
NotifyUser --> ResolveEnd(["结束"])
```

图示来源
- [SkillReportService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java)
- [ReportSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportSubmittedEvent.java)
- [ReportResolvedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportResolvedEvent.java)
- [SkillGovernanceService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillGovernanceService.java)
- [AuditLogService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java)

章节来源
- [SkillReportService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java)
- [ReportSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportSubmittedEvent.java)
- [ReportResolvedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportResolvedEvent.java)

### 治理通知服务（GovernanceNotificationService）
职责与流程
- 用户通知持久化：按用户维度写入治理类通知，包含分类、实体类型与ID、标题与正文
- 查询与统计：支持按用户列出通知、分页查询、计算未读数量
- 权限与状态：标记已读时进行用户身份校验，防止越权访问

```mermaid
classDiagram
class GovernanceNotificationService {
+notifyUser(userId, category, entityType, entityId, title, bodyJson) UserNotification
+listNotifications(userId) UserNotification[]
+listNotifications(userId, page, size) Page~UserNotification~
+countUnreadNotifications(userId) long
+markRead(notificationId, userId) UserNotification
}
class UserNotificationRepository {
+save(entity) UserNotification
+findByUserIdOrderByCreatedAtDesc(userId) UserNotification[]
+findByUserIdOrderByCreatedAtDesc(userId, pageRequest) Page~UserNotification~
+countByUserIdAndStatus(userId, status) long
+findById(id) Optional~UserNotification~
}
class UserNotification {
+id
+userId
+category
+entityType
+entityId
+title
+bodyJson
+createdAt
+markRead(now)
}
GovernanceNotificationService --> UserNotificationRepository : "使用"
UserNotificationRepository --> UserNotification : "持久化"
```

图示来源
- [GovernanceNotificationService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/GovernanceNotificationService.java)
- [UserNotificationRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/UserNotificationRepository.java)
- [UserNotification.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/UserNotification.java)
- [UserNotificationStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/UserNotificationStatus.java)

章节来源
- [GovernanceNotificationService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/GovernanceNotificationService.java)

### 报告领域模型与事件
- 实体：举报记录包含技能ID、命名空间ID、举报人、原因、详情、状态、处理人、处理评论与时间戳等
- 状态：PENDING、RESOLVED、DISMISSED
- 处置：RESOLVE_ONLY、RESOLVE_AND_HIDE、RESOLVE_AND_ARCHIVE
- 事件：举报提交事件、举报解决事件（携带处理动作）

```mermaid
classDiagram
class SkillReport {
+id
+skillId
+namespaceId
+reporterId
+reason
+details
+status
+handledBy
+handleComment
+createdAt
+handledAt
}
class SkillReportStatus {
<<enumeration>>
PENDING
RESOLVED
DISMISSED
}
class SkillReportDisposition {
<<enumeration>>
RESOLVE_ONLY
RESOLVE_AND_HIDE
RESOLVE_AND_ARCHIVE
}
class ReportSubmittedEvent {
+reportId
+skillId
+reporterId
}
class ReportResolvedEvent {
+reportId
+skillId
+handlerId
+reporterId
+action
}
SkillReport --> SkillReportStatus : "使用"
SkillReportService ..> SkillReport : "持久化"
SkillReportService ..> ReportSubmittedEvent : "发布"
SkillReportService ..> ReportResolvedEvent : "发布"
```

图示来源
- [SkillReport.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReport.java)
- [SkillReportStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportStatus.java)
- [SkillReportDisposition.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportDisposition.java)
- [ReportSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportSubmittedEvent.java)
- [ReportResolvedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportResolvedEvent.java)

章节来源
- [SkillReport.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReport.java)
- [SkillReportStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportStatus.java)
- [SkillReportDisposition.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportDisposition.java)
- [ReportSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportSubmittedEvent.java)
- [ReportResolvedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportResolvedEvent.java)

### 治理服务（SkillGovernanceService）
职责与流程
- 技能治理：隐藏/解隐、归档/解档、删除版本、版本撤回/下架
- 权限校验：基于命名空间角色与所有权判断是否具备生命周期管理权限
- 存储清理补偿：在事务提交后异步删除对象存储资源，并记录失败补偿
- 审计与事件：统一记录审计日志，发布状态变更事件

```mermaid
flowchart TD
GStart(["治理操作入口"]) --> Op{"操作类型？"}
Op --> |隐藏| Hide["设置隐藏标志与时间"]
Op --> |归档| Archive["设置归档状态并发布事件"]
Op --> |解隐| Unhide["清除隐藏标志与时间"]
Op --> |解档| Unarchive["恢复为活跃状态并发布事件"]
Op --> |删除版本| DelVer["校验状态与最后版本约束<br/>删除文件/扫描记录/版本<br/>异步删除存储并补偿"]
Op --> |版本撤回| Withdraw["将待审版本退回为已上传"]
Op --> |版本下架| Yank["将已发布版本标记为下架"]
Hide --> GAudit["记录审计"]
Archive --> GAudit
Unhide --> GAudit
Unarchive --> GAudit
DelVer --> GAudit
Withdraw --> GAudit
Yank --> GAudit
GAudit --> GEnd(["结束"])
```

图示来源
- [SkillGovernanceService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillGovernanceService.java)
- [AuditLogService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java)

章节来源
- [SkillGovernanceService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillGovernanceService.java)

### 审核应用服务与控制器
- 门户审核应用服务：提供技能详情审核视图、列表等能力
- 后台审核应用服务：提供管理员视角的审核任务与处理能力
- 控制器：分别面向前台用户与后台管理员，提供REST接口

```mermaid
sequenceDiagram
participant Client as "客户端"
participant PortalCtrl as "ReviewController"
participant AdminCtrl as "AdminProfileReviewController"
participant PortalSvc as "ReviewPortalAppService"
participant AdminSvc as "AdminProfileReviewAppService"
Client->>PortalCtrl : 获取审核列表/详情
PortalCtrl->>PortalSvc : 调用门户审核服务
PortalSvc-->>PortalCtrl : 返回审核数据
Client->>AdminCtrl : 处理审核任务
AdminCtrl->>AdminSvc : 调用后台审核服务
AdminSvc-->>AdminCtrl : 返回处理结果
```

图示来源
- [ReviewController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java)
- [AdminProfileReviewController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminProfileReviewController.java)
- [ReviewPortalAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/ReviewPortalAppService.java)
- [AdminProfileReviewAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminProfileReviewAppService.java)

章节来源
- [ReviewController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java)
- [AdminProfileReviewController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminProfileReviewController.java)
- [ReviewPortalAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/ReviewPortalAppService.java)
- [AdminProfileReviewAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminProfileReviewAppService.java)

### 举报控制器与应用服务
- 门户举报控制器：用户提交举报
- 后台举报控制器：管理员处理举报
- 应用服务：封装业务编排，调用领域服务与仓储

```mermaid
sequenceDiagram
participant User as "用户"
participant PortalCtrl as "SkillReportController"
participant AdminCtrl as "AdminSkillReportController"
participant PortalSvc as "ReviewPortalAppService"
participant AdminSvc as "AdminProfileReviewAppService"
participant ReportSvc as "SkillReportService"
User->>PortalCtrl : 提交举报
PortalCtrl->>PortalSvc : 转发
PortalSvc->>ReportSvc : submitReport(...)
ReportSvc-->>PortalCtrl : 保存成功
User->>AdminCtrl : 处理举报
AdminCtrl->>AdminSvc : 转发
AdminSvc->>ReportSvc : resolveReport/dismissReport(...)
ReportSvc-->>AdminCtrl : 处理完成
```

图示来源
- [SkillReportController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java)
- [AdminSkillReportController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillReportController.java)
- [ReviewPortalAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/ReviewPortalAppService.java)
- [AdminProfileReviewAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminProfileReviewAppService.java)
- [SkillReportService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java)

章节来源
- [SkillReportController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java)
- [AdminSkillReportController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillReportController.java)
- [ReviewPortalAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/ReviewPortalAppService.java)
- [AdminProfileReviewAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminProfileReviewAppService.java)
- [SkillReportService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java)

## 依赖分析
- 组件耦合
  - SkillReportService依赖SkillRepository、SkillReportRepository、SkillGovernanceService、GovernanceNotificationService、AuditLogService与事件发布器
  - SkillGovernanceService依赖多个仓储与服务，承担治理主责
  - GovernanceNotificationService依赖UserNotificationRepository
- 外部依赖
  - 事件发布器用于异步扩展
  - 审计日志服务统一记录操作轨迹
- 循环依赖
  - 当前结构未见循环依赖迹象

```mermaid
graph LR
SRV["SkillReportService"] --> SRepo["SkillRepository"]
SRV --> RRepo["SkillReportRepository"]
SRV --> SGov["SkillGovernanceService"]
SRV --> GNoti["GovernanceNotificationService"]
SRV --> Audit["AuditLogService"]
SRV --> Event["ApplicationEventPublisher"]
SGov --> SRepo
SGov --> SVRepo["SkillVersionRepository"]
SGov --> SFRepo["SkillFileRepository"]
SGov --> ObjStore["ObjectStorageService"]
SGov --> Audit
SGov --> Event
GNoti --> UNRepo["UserNotificationRepository"]
```

图示来源
- [SkillReportService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java)
- [SkillGovernanceService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillGovernanceService.java)
- [GovernanceNotificationService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/GovernanceNotificationService.java)
- [SkillRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillRepository.java)
- [SkillReportRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportRepository.java)
- [UserNotificationRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/UserNotificationRepository.java)

章节来源
- [SkillReportService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java)
- [SkillGovernanceService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillGovernanceService.java)
- [GovernanceNotificationService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/GovernanceNotificationService.java)

## 性能考虑
- 事务边界：举报提交与处理、治理操作均在事务内完成，确保一致性
- 异步扩展：通过事件发布器将领域事件广播给下游订阅者，避免阻塞主流程
- 存储清理补偿：在事务提交后异步删除对象存储资源，并记录失败以便后续补偿
- 分页与未读统计：通知查询支持分页与未读计数，降低前端压力
- 审计日志：统一记录关键操作上下文，便于问题定位与性能分析

## 故障排查指南
常见问题与定位建议
- 举报提交失败
  - 检查技能状态与可见性、举报人与重复性校验
  - 关注领域异常信息与审计日志
- 举报处理异常
  - 确认举报状态为待处理
  - 检查处置类型与治理服务调用链
- 通知未送达
  - 核对通知持久化与用户权限
  - 检查未读计数与分页查询
- 存储清理失败
  - 查看事务提交后的补偿记录与错误日志

章节来源
- [SkillReportService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java)
- [GovernanceNotificationService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/GovernanceNotificationService.java)
- [SkillGovernanceService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillGovernanceService.java)

## 结论
本领域通过清晰的分层与职责划分，实现了从举报提交、处理到治理动作与通知推送的完整闭环。事务一致性、事件驱动与审计日志共同保障了系统的可靠性与可追溯性。后续可在事件处理与通知推送上进一步引入消息队列与重试策略，以增强异步扩展能力与容错性。

## 附录
- 设计模式
  - 领域服务模式：将复杂业务封装在领域服务中，保证用例边界清晰
  - 事件驱动模式：通过ApplicationEventPublisher实现异步扩展
  - 仓储模式：通过Repository接口隔离数据访问
- 合规与审计
  - 审计日志覆盖关键操作，保留操作上下文
  - 通知服务支持用户维度的数据可追溯
- 状态机示意（概念）
```mermaid
stateDiagram-v2
[*] --> 待处理
待处理 --> 已解决 : "仅解决"
待处理 --> 已解决 : "隐藏/归档"
待处理 --> 已驳回 : "驳回"
已解决 --> [*]
已驳回 --> [*]
```