# 举报投诉API

<cite>
**本文引用的文件**
- [SkillReport.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReport.java)
- [SkillReportStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportStatus.java)
- [SkillReportDisposition.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportDisposition.java)
- [SkillReportRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportRepository.java)
- [SkillReportService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java)
- [SkillReportController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java)
- [AdminSkillReportController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillReportController.java)
- [AdminSkillReportActionRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/AdminSkillReportActionRequest.java)
- [SkillReportMutationResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SkillReportMutationResponse.java)
- [SkillReportSubmitRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SkillReportSubmitRequest.java)
- [ReportSubmittedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportSubmittedEvent.java)
- [ReportResolvedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/ReportResolvedEvent.java)
- [AuditLogService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java)
- [AuditLogQueryService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogQueryService.java)
- [AuditLogRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogRepository.java)
- [client.ts](file://web/src/api/client.ts)
- [zh.json](file://web/src/i18n/locales/zh.json)
- [notifications.tsx](file://web/src/pages/notifications.tsx)
- [notification-content.ts](file://web/src/features/notification/notification-content.ts)
- [03-authentication-design.md](file://docs/03-authentication-design.md)
- [audit-logs.md](file://document/docs/02-administration/security/audit-logs.md)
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
本文件系统化梳理举报投诉API，覆盖技能举报、用户举报、内容审核等能力，明确举报提交、处理、状态跟踪的接口规范与流程。同时提供举报数据分析、统计报表、处理效率等管理功能的API建议，以及举报权限控制、匿名举报、保密等特殊场景的接口说明与工作流程、责任分工、质量保证机制。

## 项目结构
举报投诉能力由前端Web应用与后端服务共同实现，核心涉及以下模块：
- 前端：举报提交UI、通知与国际化文案
- 应用层：Portal控制器（用户举报）、Admin控制器（举报处理）
- 领域层：举报实体、状态、处置策略、服务与事件
- 基础设施：审计日志记录与查询

```mermaid
graph TB
subgraph "前端"
WEB["Web 应用<br/>举报提交/通知/国际化"]
end
subgraph "应用层"
PC["SkillReportController<br/>用户举报提交"]
AC["AdminSkillReportController<br/>管理员处理举报"]
end
subgraph "领域层"
SRV["SkillReportService<br/>举报业务逻辑"]
ENT["SkillReport 实体<br/>状态/处置/审计字段"]
ENUMS["状态/处置枚举<br/>PENDING/RESOLVED/DISMISSED"]
end
subgraph "基础设施"
AUDIT["AuditLogService/AuditLogQueryService<br/>审计日志"]
end
WEB --> PC
WEB --> AC
PC --> SRV
AC --> SRV
SRV --> ENT
SRV --> AUDIT
```

图表来源
- [SkillReportController.java:43-59](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java#L43-L59)
- [AdminSkillReportController.java:45-91](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillReportController.java#L45-L91)
- [SkillReportService.java:158-174](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java#L158-L174)
- [SkillReport.java:19-63](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReport.java#L19-L63)
- [AuditLogService.java:23-44](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java#L23-L44)

章节来源
- [SkillReportController.java:22-72](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java#L22-L72)
- [AdminSkillReportController.java:26-93](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillReportController.java#L26-L93)
- [SkillReport.java:15-130](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReport.java#L15-L130)
- [AuditLogService.java:9-45](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java#L9-L45)

## 核心组件
- 举报实体与状态
  - 实体字段：技能ID、命名空间ID、举报人ID、举报原因、详情、状态、处理人、处理评论、创建时间、处理时间
  - 状态枚举：PENDING（待处理）、RESOLVED（已处理）、DISMISSED（已驳回）
  - 处置策略：RESOLVE_ONLY（仅处理）、RESOLVE_AND_HIDE（处理并隐藏）、RESOLVE_AND_ARCHIVE（处理并归档）

- 举报服务
  - 提交举报、处理举报（含处置策略）、驳回举报、幂等检查、状态转换校验

- 控制器
  - Portal控制器：用户对技能提交举报
  - Admin控制器：管理员分页查询、处理（标记处理/隐藏/归档）、驳回举报

- 审计与通知
  - 审计日志记录关键操作
  - 通知系统支持举报相关事件

章节来源
- [SkillReport.java:19-128](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReport.java#L19-L128)
- [SkillReportStatus.java:3-7](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportStatus.java#L3-L7)
- [SkillReportDisposition.java:3-7](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportDisposition.java#L3-L7)
- [SkillReportService.java:158-174](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java#L158-L174)
- [SkillReportController.java:43-59](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java#L43-L59)
- [AdminSkillReportController.java:45-91](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillReportController.java#L45-L91)
- [AuditLogService.java:23-44](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java#L23-L44)

## 架构总览
举报流程从用户提交开始，经领域服务处理，持久化状态与审计日志，最终通过通知与管理界面呈现。

```mermaid
sequenceDiagram
participant U as "用户"
participant PC as "SkillReportController"
participant SRV as "SkillReportService"
participant REPO as "SkillReportRepository"
participant AUDIT as "AuditLogService"
U->>PC : "POST /api/v1/skills/@ns/slug/reports"
PC->>SRV : "submitReport(skillId, reporterId, reason, details)"
SRV->>REPO : "save(report)"
SRV->>AUDIT : "record(action='SUBMIT_REPORT')"
SRV-->>PC : "返回报告ID与状态"
PC-->>U : "201 Created + 报告ID/状态"
```

图表来源
- [SkillReportController.java:43-59](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java#L43-L59)
- [SkillReportService.java:158-174](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java#L158-L174)
- [SkillReportRepository.java:12-19](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportRepository.java#L12-L19)
- [AuditLogService.java:23-44](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java#L23-L44)

章节来源
- [SkillReportController.java:43-59](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java#L43-L59)
- [SkillReportService.java:158-174](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java#L158-L174)

## 详细组件分析

### 用户举报提交 API
- 功能概述
  - 已登录用户对指定技能提交举报，系统记录举报原因与详情，生成待处理状态的举报记录。

- 请求路径与方法
  - POST /api/v1/skills/@{namespace}/{slug}/reports

- 请求参数
  - 路径参数
    - namespace：命名空间标识（支持带@或不带@）
    - slug：技能标识
  - 请求体：包含举报原因与可选详情
    - 示例字段：reason（必填）、details（可选）

- 响应
  - 返回举报ID与当前状态（PENDING）

- 错误与边界
  - 命名空间或技能解析失败时抛出错误
  - 重复提交同一技能的同一状态举报需幂等处理

```mermaid
sequenceDiagram
participant C as "客户端"
participant CTRL as "SkillReportController"
participant SVC as "SkillReportService"
participant NRepo as "NamespaceRepository"
participant SRR as "SkillSlugResolutionService"
C->>CTRL : "POST /api/v1/skills/@ns/slug/reports"
CTRL->>NRepo : "查找命名空间"
CTRL->>SRR : "解析技能已发布版本"
CTRL->>SVC : "submitReport(skillId, reporterId, reason, details)"
SVC-->>CTRL : "返回报告ID与状态"
CTRL-->>C : "201 + {id,status}"
```

图表来源
- [SkillReportController.java:43-70](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java#L43-L70)
- [SkillReportSubmitRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SkillReportSubmitRequest.java)
- [SkillReportService.java:158-174](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java#L158-L174)

章节来源
- [SkillReportController.java:43-59](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java#L43-L59)
- [SkillReportSubmitRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SkillReportSubmitRequest.java)
- [SkillReportService.java:158-174](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java#L158-L174)

### 管理员处理举报 API
- 功能概述
  - 管理员分页查询待处理举报，对举报进行处理（仅处理/处理并隐藏/处理并归档）或驳回。

- 分页查询
  - GET /api/v1/admin/skill-reports
  - 参数：status（可选，PENDING/RESOLVED/DISMISSED）、page、size
  - 返回：分页列表（摘要）

- 处理举报
  - POST /api/v1/admin/skill-reports/{reportId}/resolve
  - 请求体：disposition（RESOLVE_ONLY/RESOLVE_AND_HIDE/RESOLVE_AND_ARCHIVE，默认RESOLVE_ONLY）、comment（可选）
  - 权限：SKILL_ADMIN或SUPER_ADMIN；隐藏/归档需SUPER_ADMIN

- 驳回举报
  - POST /api/v1/admin/skill-reports/{reportId}/dismiss
  - 请求体：comment（可选）

- 响应
  - 成功返回举报ID与新的状态（RESOLVED/DISMISSED）

```mermaid
sequenceDiagram
participant M as "管理员"
participant A as "AdminSkillReportController"
participant S as "SkillReportService"
participant R as "SkillReportRepository"
participant Aduit as "AuditLogService"
M->>A : "GET /admin/skill-reports?status=PENDING&page=0&size=20"
A-->>M : "分页列表"
M->>A : "POST /admin/skill-reports/{id}/resolve(disposition, comment)"
A->>S : "resolveReport(reportId, operator, disposition, comment)"
S->>R : "更新状态/处理人/时间"
S->>Aduit : "record(action='RESOLVE_REPORT')"
S-->>A : "返回更新后的报告"
A-->>M : "200 + {id,status}"
M->>A : "POST /admin/skill-reports/{id}/dismiss(comment)"
A->>S : "dismissReport(reportId, operator, comment)"
S->>R : "更新状态/处理人/时间"
S->>Aduit : "record(action='DISMISS_REPORT')"
S-->>A : "返回更新后的报告"
A-->>M : "200 + {id,status}"
```

图表来源
- [AdminSkillReportController.java:45-91](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillReportController.java#L45-L91)
- [AdminSkillReportActionRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/AdminSkillReportActionRequest.java)
- [SkillReportService.java:158-174](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java#L158-L174)
- [AuditLogService.java:23-44](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java#L23-L44)

章节来源
- [AdminSkillReportController.java:45-91](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillReportController.java#L45-L91)
- [AdminSkillReportActionRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/AdminSkillReportActionRequest.java)
- [SkillReportService.java:158-174](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java#L158-L174)

### 举报状态与处置策略
- 状态流转
  - PENDING → RESOLVED 或 DISMISSED
  - RESOLVE_AND_HIDE：将技能标记为隐藏（需SUPER_ADMIN）
  - RESOLVE_AND_ARCHIVE：将技能标记为归档（需SUPER_ADMIN）

- 数据模型要点
  - 举报实体包含状态、处理人、处理时间、处理评论等字段
  - 处置策略通过请求体传递，服务层进行权限校验与状态更新

```mermaid
stateDiagram-v2
[*] --> 待处理
待处理 --> 已处理 : "resolve(仅处理)"
待处理 --> 已驳回 : "dismiss"
待处理 --> 已处理_隐藏 : "resolve_and_hide"
待处理 --> 已处理_归档 : "resolve_and_archive"
已处理 --> [*]
已驳回 --> [*]
已处理_隐藏 --> [*]
已处理_归档 --> [*]
```

图表来源
- [SkillReportStatus.java:3-7](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportStatus.java#L3-L7)
- [SkillReportDisposition.java:3-7](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportDisposition.java#L3-L7)
- [SkillReport.java:94-128](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReport.java#L94-L128)

章节来源
- [SkillReportStatus.java:3-7](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportStatus.java#L3-L7)
- [SkillReportDisposition.java:3-7](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportDisposition.java#L3-L7)
- [SkillReport.java:94-128](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReport.java#L94-L128)

### 权限控制与匿名举报
- 权限控制
  - 管理员处理接口需具备SKILL_ADMIN或SUPER_ADMIN角色
  - 处理并隐藏/归档需SUPER_ADMIN
  - 参考平台角色与判定来源

- 匿名举报
  - 当前实现基于已登录用户ID记录举报人ID；如需匿名举报，可在服务层增加匿名化策略（例如生成临时标识、脱敏存储、审计日志中隐藏真实身份等）

章节来源
- [AdminSkillReportController.java:54-65](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillReportController.java#L54-L65)
- [03-authentication-design.md:616-634](file://docs/03-authentication-design.md#L616-L634)

### 举报数据与统计
- 审计日志
  - 系统记录举报提交、处理、驳回等关键操作，便于合规审计
  - 管理员可通过Admin API查询审计日志

- 统计建议
  - 按时间段、状态、处置类型统计举报数量与趋势
  - 按技能维度统计举报次数与处理结果分布
  - 处理时效：计算从提交到处理完成的平均时长

章节来源
- [AuditLogService.java:23-44](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java#L23-L44)
- [AuditLogQueryService.java:19-21](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogQueryService.java#L19-L21)
- [audit-logs.md:1-39](file://document/docs/02-administration/security/audit-logs.md#L1-L39)

### 通知与状态跟踪
- 通知分类
  - 举报事件归类为REPORT类别，前端支持按类别过滤与展示

- 国际化文案
  - 前端提供举报相关标题、按钮、确认提示等多语言文案

章节来源
- [notifications.tsx:26-58](file://web/src/pages/notifications.tsx#L26-L58)
- [notification-content.ts:29-44](file://web/src/features/notification/notification-content.ts#L29-L44)
- [zh.json:946-977](file://web/src/i18n/locales/zh.json#L946-L977)

## 依赖分析
举报API的依赖关系如下：

```mermaid
classDiagram
class SkillReportController {
+submitReport(namespace, slug, request, userId)
}
class AdminSkillReportController {
+listReports(status, page, size)
+resolveReport(reportId, request, principal)
+dismissReport(reportId, request, principal)
}
class SkillReportService {
+submitReport(...)
+resolveReport(...)
+dismissReport(...)
}
class SkillReportRepository {
+save(report)
+findById(id)
+findByStatus(status, pageable)
+existsBySkillIdAndReporterIdAndStatus(...)
}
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
SkillReportController --> SkillReportService : "调用"
AdminSkillReportController --> SkillReportService : "调用"
SkillReportService --> SkillReportRepository : "持久化"
SkillReportService --> SkillReport : "读写"
```

图表来源
- [SkillReportController.java:43-59](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java#L43-L59)
- [AdminSkillReportController.java:45-91](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillReportController.java#L45-L91)
- [SkillReportService.java:158-174](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java#L158-L174)
- [SkillReportRepository.java:12-19](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportRepository.java#L12-L19)
- [SkillReport.java:19-128](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReport.java#L19-L128)

章节来源
- [SkillReportController.java:22-72](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java#L22-L72)
- [AdminSkillReportController.java:26-93](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillReportController.java#L26-L93)
- [SkillReportService.java:158-174](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java#L158-L174)
- [SkillReportRepository.java:12-19](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportRepository.java#L12-L19)
- [SkillReport.java:19-128](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReport.java#L19-L128)

## 性能考虑
- 分页查询
  - 管理端分页查询举报时，建议结合状态、时间范围等条件建立索引，避免全表扫描
- 幂等性
  - 举报提交需确保同一用户对同一技能在相同状态下不会重复创建
- 审计日志
  - 审计写入采用事务封装，注意批量查询与导出时的分页与索引优化

## 故障排查指南
- 常见问题
  - 无法提交举报：检查命名空间与技能解析、用户登录态、请求体格式
  - 处理权限不足：确认角色是否具备SKILL_ADMIN或SUPER_ADMIN
  - 重复提交：服务层存在幂等检查，避免重复创建

- 审计追踪
  - 使用审计日志查询接口定位操作轨迹，核对操作人、目标、时间、IP与User-Agent

章节来源
- [SkillReportService.java:158-174](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/SkillReportService.java#L158-L174)
- [AuditLogQueryService.java:19-21](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogQueryService.java#L19-L21)
- [client.ts:1125-1151](file://web/src/api/client.ts#L1125-L1151)

## 结论
举报投诉API围绕“用户提交—管理员处理—状态跟踪—审计留痕”的闭环设计，具备清晰的状态机与权限控制。建议在后续迭代中完善匿名举报、处置策略扩展、统计分析与通知推送能力，以进一步提升治理效率与用户体验。

## 附录

### API 规范速查
- 用户举报提交
  - 方法：POST
  - 路径：/api/v1/skills/@{namespace}/{slug}/reports
  - 请求体：reason（必填）、details（可选）
  - 响应：{id, status}

- 管理员分页查询
  - 方法：GET
  - 路径：/api/v1/admin/skill-reports
  - 查询参数：status（可选）、page（默认0）、size（默认20）

- 处理举报
  - 方法：POST
  - 路径：/api/v1/admin/skill-reports/{reportId}/resolve
  - 请求体：disposition（RESOLVE_ONLY/RESOLVE_AND_HIDE/RESOLVE_AND_ARCHIVE，默认RESOLVE_ONLY）、comment（可选）
  - 权限：SKILL_ADMIN或SUPER_ADMIN；隐藏/归档需SUPER_ADMIN

- 驳回举报
  - 方法：POST
  - 路径：/api/v1/admin/skill-reports/{reportId}/dismiss
  - 请求体：comment（可选）

- 审计日志查询（Admin）
  - 方法：GET
  - 路径：/api/v1/admin/audit-logs
  - 查询参数：action、userId、requestId、ipAddress、resourceType、resourceId、startTime、endTime、page、size

章节来源
- [SkillReportController.java:43-59](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java#L43-L59)
- [AdminSkillReportController.java:45-91](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillReportController.java#L45-L91)
- [client.ts:1125-1151](file://web/src/api/client.ts#L1125-L1151)