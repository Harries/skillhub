# 平台推广API

<cite>
**本文引用的文件**
- [PromotionController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/PromotionController.java)
- [PromotionPortalAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/PromotionPortalAppService.java)
- [GovernanceWorkflowAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkflowAppService.java)
- [use-promotion-list.ts](file://web/src/features/promotion/use-promotion-list.ts)
- [promotions.tsx](file://web/src/pages/dashboard/promotions.tsx)
- [client.ts](file://web/src/api/client.ts)
- [schema.d.ts](file://web/src/api/generated/schema.d.ts)
- [types.ts](file://web/src/api/types.ts)
- [promotion.md](file://document/docs/03-user-guide/collaboration/promotion.md)
- [promotion-smoke-test.sh](file://scripts/promotion-smoke-test.sh)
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
本文件系统化梳理 SkillHub 平台“推广”能力的前后端实现与对外 API 规范，覆盖以下能力：
- 推广申请提交（从团队技能到全局空间）
- 推广状态查询与分页列表
- 推广审核（批准/驳回）
- 推广详情查看
- 后台治理与审计日志
- 权限控制与角色校验
- 前端治理看板与交互流程

同时给出接口定义、参数说明、响应格式、权限要求、业务流程与常见问题排查建议。

## 项目结构
推广相关能力由后端 Spring 控制器与应用服务层、前端 React Hooks 与页面共同构成，并通过统一的 OpenAPI 类型定义进行契约约束。

```mermaid
graph TB
subgraph "前端"
FE_Client["API 客户端<br/>client.ts"]
FE_Hooks["推广 Hooks<br/>use-promotion-list.ts"]
FE_Page["治理看板页面<br/>promotions.tsx"]
FE_Schema["OpenAPI 类型定义<br/>schema.d.ts"]
FE_Types["前端类型别名<br/>types.ts"]
end
subgraph "后端"
BE_Controller["PromotionController<br/>REST 控制器"]
BE_Workflow["GovernanceWorkflowAppService<br/>工作流编排"]
BE_PortalSvc["PromotionPortalAppService<br/>推广门户服务"]
BE_Domain["PromotionService/Repository<br/>领域服务与仓储"]
BE_Audit["AuditLogService<br/>审计日志"]
BE_RBAC["RbacService<br/>平台角色校验"]
end
FE_Client --> FE_Hooks
FE_Hooks --> FE_Page
FE_Client --> FE_Schema
FE_Types --> FE_Hooks
FE_Client --> BE_Controller
FE_Hooks --> BE_Controller
BE_Controller --> BE_Workflow
BE_Workflow --> BE_PortalSvc
BE_PortalSvc --> BE_Domain
BE_PortalSvc --> BE_Audit
BE_PortalSvc --> BE_RBAC
```

图表来源
- [PromotionController.java:28-101](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/PromotionController.java#L28-L101)
- [PromotionPortalAppService.java:24-169](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/PromotionPortalAppService.java#L24-L169)
- [GovernanceWorkflowAppService.java:148-176](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkflowAppService.java#L148-L176)
- [use-promotion-list.ts:1-60](file://web/src/features/promotion/use-promotion-list.ts#L1-L60)
- [promotions.tsx:1-96](file://web/src/pages/dashboard/promotions.tsx#L1-L96)
- [client.ts:858-886](file://web/src/api/client.ts#L858-L886)
- [schema.d.ts:5996-6179](file://web/src/api/generated/schema.d.ts#L5996-L6179)

章节来源
- [PromotionController.java:28-101](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/PromotionController.java#L28-L101)
- [PromotionPortalAppService.java:24-169](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/PromotionPortalAppService.java#L24-L169)
- [use-promotion-list.ts:1-60](file://web/src/features/promotion/use-promotion-list.ts#L1-L60)
- [promotions.tsx:1-96](file://web/src/pages/dashboard/promotions.tsx#L1-L96)
- [client.ts:858-886](file://web/src/api/client.ts#L858-L886)
- [schema.d.ts:5996-6179](file://web/src/api/generated/schema.d.ts#L5996-L6179)

## 核心组件
- 后端控制器：提供 REST 接口，负责参数解析、鉴权与调用应用服务层。
- 应用服务层：封装推广工作流的核心逻辑，包括提交、审核、查询、权限校验与审计。
- 前端 Hooks：封装查询与变更操作，统一处理分页、缓存失效与治理看板联动。
- 前端页面：治理看板，支持按状态筛选、批量审批/驳回与评论输入。
- OpenAPI 类型：统一前后端契约，确保接口参数与响应结构一致。

章节来源
- [PromotionController.java:28-101](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/PromotionController.java#L28-L101)
- [PromotionPortalAppService.java:24-169](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/PromotionPortalAppService.java#L24-L169)
- [use-promotion-list.ts:1-60](file://web/src/features/promotion/use-promotion-list.ts#L1-L60)
- [promotions.tsx:1-96](file://web/src/pages/dashboard/promotions.tsx#L1-L96)
- [schema.d.ts:5996-6179](file://web/src/api/generated/schema.d.ts#L5996-L6179)

## 架构总览
推广工作流从“提交推广申请”开始，经“后台审核（批准/驳回）”，最终在“全局命名空间生成新技能副本”。期间涉及权限校验、审计日志与通知路由。

```mermaid
sequenceDiagram
participant FE as "前端客户端"
participant API as "PromotionController"
participant WF as "GovernanceWorkflowAppService"
participant SVC as "PromotionPortalAppService"
participant DOM as "PromotionService/Repo"
participant AUDIT as "AuditLogService"
participant RBAC as "RbacService"
FE->>API : POST /api/v1/promotions
API->>WF : submitPromotion(...)
WF->>SVC : submitPromotion(...)
SVC->>RBAC : 获取平台角色
SVC->>DOM : 创建推广请求并持久化
SVC->>AUDIT : 记录 PROMOTION_SUBMIT 审计
SVC-->>FE : 返回推广任务详情
FE->>API : GET /api/v1/promotions?status=PENDING
API->>WF : listPendingPromotions(...)
WF->>SVC : listPendingPromotions(...)
SVC->>DOM : 查询待审推广请求
SVC-->>FE : 分页返回推广任务列表
FE->>API : POST /api/v1/promotions/{id}/approve
API->>WF : approvePromotion(...)
WF->>SVC : approvePromotion(...)
SVC->>DOM : 更新状态为 APPROVED
SVC->>AUDIT : 记录 PROMOTION_APPROVE 审计
SVC-->>FE : 返回更新后的推广任务
```

图表来源
- [PromotionController.java:40-100](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/PromotionController.java#L40-L100)
- [PromotionPortalAppService.java:44-169](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/PromotionPortalAppService.java#L44-L169)
- [GovernanceWorkflowAppService.java:148-176](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkflowAppService.java#L148-L176)

## 详细组件分析

### 接口清单与规范

- 提交推广申请
  - 方法与路径
    - POST /api/v1/promotions
    - POST /api/web/promotions
  - 请求体
    - PromotionRequestDto
      - 字段：sourceSkillId、sourceVersionId、targetNamespaceId
  - 响应
    - ApiResponse<PromotionResponseDto>
  - 权限
    - 需为技能所有者或目标命名空间 ADMIN；且无待审推广请求
  - 审计
    - PROMOTION_SUBMIT

- 列出推广任务
  - 方法与路径
    - GET /api/v1/promotions
    - GET /api/web/promotions
  - 查询参数
    - status: PENDING/APPROVED/REJECTED（默认 PENDING）
    - page: 页码（默认 0）
    - size: 每页大小（默认 20）
  - 响应
    - ApiResponse<PageResponse<PromotionResponseDto>>

- 列出待审推广
  - 方法与路径
    - GET /api/v1/promotions/pending
    - GET /api/web/promotions/pending
  - 查询参数
    - page: 页码（默认 0）
    - size: 每页大小（默认 20）
  - 响应
    - ApiResponse<PageResponse<PromotionResponseDto>>

- 获取推广详情
  - 方法与路径
    - GET /api/v1/promotions/{id}
    - GET /api/web/promotions/{id}
  - 路径参数
    - id: 推广任务 ID
  - 响应
    - ApiResponse<PromotionResponseDto>

- 批准推广
  - 方法与路径
    - POST /api/v1/promotions/{id}/approve
    - POST /api/web/promotions/{id}/approve
  - 路径参数
    - id: 推广任务 ID
  - 请求体
    - PromotionActionRequest
      - 字段：comment（可选）
  - 响应
    - ApiResponse<PromotionResponseDto>
  - 权限
    - 平台角色需包含 SKILL_ADMIN 或 SUPER_ADMIN
  - 审计
    - PROMOTION_APPROVE

- 驳回推广
  - 方法与路径
    - POST /api/v1/promotions/{id}/reject
    - POST /api/web/promotions/{id}/reject
  - 路径参数
    - id: 推广任务 ID
  - 请求体
    - PromotionActionRequest
      - 字段：comment（可选）
  - 响应
    - ApiResponse<PromotionResponseDto>
  - 权限
    - 平台角色需包含 SKILL_ADMIN 或 SUPER_ADMIN
  - 审计
    - PROMOTION_REJECT

章节来源
- [PromotionController.java:40-100](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/PromotionController.java#L40-L100)
- [PromotionPortalAppService.java:96-169](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/PromotionPortalAppService.java#L96-L169)
- [schema.d.ts:5996-6179](file://web/src/api/generated/schema.d.ts#L5996-L6179)

### 数据模型与类型

- PromotionRequestDto
  - 字段：sourceSkillId、sourceVersionId、targetNamespaceId
  - 用途：提交推广时的输入参数

- PromotionActionRequest
  - 字段：comment（可选）
  - 用途：批准/驳回时附带评论

- PromotionResponseDto
  - 字段：id、sourceSkillId、sourceNamespace、sourceSkillSlug、sourceVersion、targetNamespace、targetSkillId、status、submittedBy、reviewedBy、reviewComment、submittedAt、reviewedAt 等
  - 用途：推广任务的完整展示信息

- PromotionTask（前端类型别名）
  - 字段：id、sourceSkillId、sourceNamespace、sourceSkillSlug、sourceVersion、targetNamespace、targetSkillId、status、submittedBy、reviewedBy、reviewComment、submittedAt、reviewedAt
  - 用途：治理看板中展示与交互

章节来源
- [schema.d.ts:3320-3355](file://web/src/api/generated/schema.d.ts#L3320-L3355)
- [schema.d.ts:3351-3355](file://web/src/api/generated/schema.d.ts#L3351-L3355)
- [schema.d.ts:3877-3890](file://web/src/api/generated/schema.d.ts#L3877-L3890)
- [types.ts:225-229](file://web/src/api/types.ts#L225-L229)
- [types.ts:331-347](file://web/src/api/types.ts#L331-L347)

### 权限与安全

- 平台管理员权限
  - 列表与详情查询仅允许平台角色包含 SKILL_ADMIN 或 SUPER_ADMIN 的用户访问
- 可见性校验
  - 详情查看需满足 canViewPromotion 条件，防止越权查看
- 审计日志
  - 所有推广动作均记录审计，包含操作人、资源、请求上下文与详情 JSON

章节来源
- [PromotionPortalAppService.java:130-135](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/PromotionPortalAppService.java#L130-L135)
- [PromotionPortalAppService.java:121-128](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/PromotionPortalAppService.java#L121-L128)
- [PromotionPortalAppService.java:145-160](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/PromotionPortalAppService.java#L145-L160)

### 前端集成与交互

- Hooks
  - usePromotionList(status): 获取指定状态的推广任务列表（内部解包 PageResponse）
  - usePromotionDetail(id): 获取单条推广任务详情
  - useApprovePromotion(): 批准推广，成功后刷新推广与治理看板缓存
  - useRejectPromotion(): 驳回推广，成功后刷新推广与治理看板缓存
- 页面
  - 治理看板支持 PENDING/APPROVED/REJECTED 三栏，待审栏支持输入评论并执行批准/驳回

章节来源
- [use-promotion-list.ts:1-60](file://web/src/features/promotion/use-promotion-list.ts#L1-L60)
- [promotions.tsx:1-96](file://web/src/pages/dashboard/promotions.tsx#L1-L96)
- [client.ts:858-886](file://web/src/api/client.ts#L858-L886)

### 业务流程图

```mermaid
flowchart TD
Start(["开始：用户提交推广"]) --> CheckPerm["校验权限与前置条件"]
CheckPerm --> PermOK{"满足条件？"}
PermOK --> |否| Deny["拒绝并提示原因"]
PermOK --> |是| CreateReq["创建推广请求并持久化"]
CreateReq --> AuditSubmit["记录 PROMOTION_SUBMIT 审计"]
AuditSubmit --> Notify["发送通知至治理看板"]
Notify --> AdminReview["管理员在看板中查看待审项"]
AdminReview --> Action{"选择操作"}
Action --> |批准| Approve["更新状态为 APPROVED 并记录审计"]
Action --> |驳回| Reject["更新状态为 REJECTED 并记录审计"]
Approve --> End(["结束"])
Reject --> End
Deny --> End
```

图表来源
- [PromotionPortalAppService.java:44-94](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/PromotionPortalAppService.java#L44-L94)
- [PromotionPortalAppService.java:145-160](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/PromotionPortalAppService.java#L145-L160)
- [promotion.md:11-38](file://document/docs/03-user-guide/collaboration/promotion.md#L11-L38)

## 依赖分析

```mermaid
classDiagram
class PromotionController {
+submitPromotion()
+approvePromotion()
+rejectPromotion()
+listPromotions()
+listPendingPromotions()
+getPromotionDetail()
}
class GovernanceWorkflowAppService {
+submitPromotion()
+approvePromotion()
+rejectPromotion()
+listPromotions()
+listPendingPromotions()
+getPromotionDetail()
}
class PromotionPortalAppService {
+submitPromotion()
+approvePromotion()
+rejectPromotion()
+listPromotions()
+listPendingPromotions()
+getPromotionDetail()
-requirePromotionAdmin()
-recordAudit()
}
PromotionController --> GovernanceWorkflowAppService : "委托"
GovernanceWorkflowAppService --> PromotionPortalAppService : "编排"
```

图表来源
- [PromotionController.java:28-101](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/PromotionController.java#L28-L101)
- [GovernanceWorkflowAppService.java:148-176](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkflowAppService.java#L148-L176)
- [PromotionPortalAppService.java:24-169](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/PromotionPortalAppService.java#L24-L169)

章节来源
- [PromotionController.java:28-101](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/PromotionController.java#L28-L101)
- [PromotionPortalAppService.java:24-169](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/PromotionPortalAppService.java#L24-L169)
- [GovernanceWorkflowAppService.java:148-176](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkflowAppService.java#L148-L176)

## 性能考虑
- 分页查询
  - 使用 page/size 参数限制返回数量，避免一次性加载过多推广任务
- 缓存与失效
  - 批准/驳回成功后主动失效推广与治理看板相关缓存，保证界面一致性
- 审计日志
  - 审计记录包含请求上下文，便于追踪与性能分析

[本节为通用指导，无需列出具体文件来源]

## 故障排查指南
- 提交失败
  - 检查是否满足“推广前提”（技能已发布、申请人身份、无待审推广）
  - 查看响应错误码与消息，确认权限与参数
- 无法看到待审项
  - 确认当前用户具备 SKILL_ADMIN 或 SUPER_ADMIN 平台角色
  - 使用 /api/v1/promotions/pending 或 /api/v1/promotions?status=PENDING 查询
- 审批/驳回异常
  - 确认推广任务 ID 存在且状态为 PENDING
  - 检查请求体 comment 是否符合格式
- 审计与通知
  - 审计日志包含操作类型、资源 ID、请求 ID、IP/UA 等，用于定位问题

章节来源
- [PromotionPortalAppService.java:130-135](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/PromotionPortalAppService.java#L130-L135)
- [PromotionPortalAppService.java:145-160](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/PromotionPortalAppService.java#L145-L160)
- [promotion.md:11-38](file://document/docs/03-user-guide/collaboration/promotion.md#L11-L38)

## 结论
推广 API 以清晰的职责分层与严格的权限控制保障了跨命名空间推广的安全与可治理性。前端通过 Hooks 与看板实现了高效的治理体验，后端通过审计与角色校验提供了可追溯的运营能力。建议在生产环境中结合分页与缓存策略优化性能，并完善监控与告警以提升可观测性。

[本节为总结性内容，无需列出具体文件来源]

## 附录

### 请求示例与参数说明

- 提交推广申请
  - 方法：POST
  - 路径：/api/v1/promotions
  - 请求体字段：
    - sourceSkillId: 数字，源技能 ID
    - sourceVersionId: 数字，源版本 ID
    - targetNamespaceId: 数字，目标命名空间 ID
  - 成功响应：PromotionResponseDto

- 列出推广任务
  - 方法：GET
  - 路径：/api/v1/promotions
  - 查询参数：
    - status: 字符串，可选值 PENDING/APPROVED/REJECTED，默认 PENDING
    - page: 数字，默认 0
    - size: 数字，默认 20
  - 成功响应：PageResponse<PromotionResponseDto>

- 列出待审推广
  - 方法：GET
  - 路径：/api/v1/promotions/pending
  - 查询参数：
    - page: 数字，默认 0
    - size: 数字，默认 20
  - 成功响应：PageResponse<PromotionResponseDto>

- 获取推广详情
  - 方法：GET
  - 路径：/api/v1/promotions/{id}
  - 路径参数：id
  - 成功响应：PromotionResponseDto

- 批准推广
  - 方法：POST
  - 路径：/api/v1/promotions/{id}/approve
  - 路径参数：id
  - 请求体字段：
    - comment: 字符串，可选
  - 成功响应：PromotionResponseDto

- 驳回推广
  - 方法：POST
  - 路径：/api/v1/promotions/{id}/reject
  - 路径参数：id
  - 请求体字段：
    - comment: 字符串，可选
  - 成功响应：PromotionResponseDto

章节来源
- [PromotionController.java:40-100](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/PromotionController.java#L40-L100)
- [schema.d.ts:5996-6179](file://web/src/api/generated/schema.d.ts#L5996-L6179)

### 用户指南与前置条件
- 推广前提
  - 技能在团队空间已发布
  - 申请人是技能 owner 或命名空间 ADMIN
  - 技能没有待审核的提升申请
- 审核流程
  - 平台管理员收到推广申请
  - 审核技能质量与适用性
  - 审核通过后在全局空间创建新技能并保留原团队技能
- 提升后
  - 全局空间的新技能独立管理
  - 原团队技能继续存在，版本不自动同步

章节来源
- [promotion.md:11-38](file://document/docs/03-user-guide/collaboration/promotion.md#L11-L38)

### 端到端测试参考
- 测试脚本覆盖流程
  - 创建命名空间 → 发布团队技能 → 审核团队技能 → 标记可推广 → 提交推广 → 管理员查看待审 → 批准推广
- 关键断言
  - canSubmitPromotion 字段正确
  - 待审推广列表包含提交的技能
  - 审批成功并返回推广任务详情

章节来源
- [promotion-smoke-test.sh:166-190](file://scripts/promotion-smoke-test.sh#L166-L190)