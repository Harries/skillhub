# 技能生命周期API

<cite>
**本文引用的文件**
- [SkillLifecycleController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java)
- [SkillLifecycleAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillLifecycleAppService.java)
- [SkillLifecycleProjectionService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillLifecycleProjectionService.java)
- [SkillLifecycleMutationResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SkillLifecycleMutationResponse.java)
- [SkillLifecycleVersionResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SkillLifecycleVersionResponse.java)
- [AdminSkillActionRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/AdminSkillActionRequest.java)
- [SkillVersionRereleaseRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SkillVersionRereleaseRequest.java)
- [SubmitReviewRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SubmitReviewRequest.java)
- [ConfirmPublishRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ConfirmPublishRequest.java)
- [14-skill-lifecycle.md](file://docs/14-skill-lifecycle.md)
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
本文件系统化梳理技能生命周期管理API，覆盖从草稿保存、提交审核、审核通过、发布上线、下架回收、删除清理的完整状态流转。文档基于当前代码实现，明确状态模型、权限边界、条件约束、事件触发与审计日志机制，并提供批量状态操作、状态查询、历史追踪等能力的设计思路与接口规范。

## 项目结构
技能生命周期API由三层组成：
- 控制器层：对外暴露REST接口，负责参数解析与响应封装
- 应用服务层：编排领域服务，执行业务规则与权限校验
- 领域服务层：提供生命周期投影、治理、审核、发布等核心能力

```mermaid
graph TB
subgraph "控制器层"
C1["SkillLifecycleController<br/>REST接口"]
end
subgraph "应用服务层"
S1["SkillLifecycleAppService<br/>业务编排"]
end
subgraph "领域服务层"
D1["SkillLifecycleProjectionService<br/>生命周期投影"]
D2["SkillReviewSubmitService<br/>提交审核"]
D3["SkillPublishService<br/>发布服务"]
D4["SkillGovernanceService<br/>治理服务"]
D5["ReviewService<br/>审核服务"]
end
C1 --> S1
S1 --> D1
S1 --> D2
S1 --> D3
S1 --> D4
S1 --> D5
```

**图表来源**
- [SkillLifecycleController.java:29-159](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java#L29-L159)
- [SkillLifecycleAppService.java:27-267](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillLifecycleAppService.java#L27-L267)
- [SkillLifecycleProjectionService.java:21-171](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillLifecycleProjectionService.java#L21-L171)

**章节来源**
- [SkillLifecycleController.java:29-159](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java#L29-L159)
- [SkillLifecycleAppService.java:27-267](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillLifecycleAppService.java#L27-L267)
- [SkillLifecycleProjectionService.java:21-171](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillLifecycleProjectionService.java#L21-L171)

## 核心组件
- 控制器：提供技能生命周期状态变更的HTTP接口，包括归档/取消归档、删除版本、撤回审核、重发版本、提交审核、确认发布等
- 应用服务：封装业务编排逻辑，进行权限校验、状态检查、审计日志记录与错误处理
- 领域服务：提供生命周期投影（公开/拥有者预览）、治理（隐藏/恢复/归档）、审核（提交/撤回）、发布（重发/确认发布）

**章节来源**
- [SkillLifecycleController.java:29-159](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java#L29-L159)
- [SkillLifecycleAppService.java:27-267](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillLifecycleAppService.java#L27-L267)
- [SkillLifecycleProjectionService.java:21-171](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillLifecycleProjectionService.java#L21-L171)

## 架构总览
技能生命周期API遵循“控制器-应用服务-领域服务”的分层架构，所有状态变更均通过应用服务进行编排，确保权限与业务规则的一致性。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Controller as "SkillLifecycleController"
participant AppSvc as "SkillLifecycleAppService"
participant Domain as "领域服务集合"
Client->>Controller : "POST /api/v1/skills/{ns}/{slug}/submit-review"
Controller->>AppSvc : "submitForReview(...)"
AppSvc->>Domain : "SkillReviewSubmitService.submitForReview(...)"
Domain-->>AppSvc : "完成"
AppSvc->>Domain : "AuditLogService.record(...)"
AppSvc-->>Controller : "返回变更结果"
Controller-->>Client : "响应"
```

**图表来源**
- [SkillLifecycleController.java:124-140](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java#L124-L140)
- [SkillLifecycleAppService.java:178-211](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillLifecycleAppService.java#L178-L211)

## 详细组件分析

### 接口总览与状态模型
- 接口路径前缀：`/api/v1/skills` 与 `/api/web/skills`
- 支持的操作：
  - 归档：POST `/archive`
  - 取消归档：POST `/unarchive`
  - 删除版本：DELETE `/versions/{version}`
  - 撤回审核：POST `/versions/{version}/withdraw-review`
  - 重发版本：POST `/versions/{version}/rerelease`
  - 提交审核：POST `/submit-review`
  - 确认发布：POST `/confirm-publish`

状态模型（版本状态）：
- 草稿：DRAFT
- 待审：PENDING_REVIEW
- 已发布：PUBLISHED
- 拒绝：REJECTED
- 撤回：YANKED

权限边界：
- 撤回审核：仅提交人本人
- 删除版本：技能所有者或命名空间管理员，且仅限草稿/拒绝状态
- 归档/取消归档：技能所有者或命名空间管理员
- 隐藏/恢复/撤回已发布版本：平台技能治理权限

**章节来源**
- [SkillLifecycleController.java:41-157](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java#L41-L157)
- [14-skill-lifecycle.md:15-156](file://docs/14-skill-lifecycle.md#L15-L156)

### 状态流转与业务规则
- 首次上传：创建待审版本并生成待审任务，不创建初始草稿，不更新最新版本指针
- 审核通过：待审→已发布，更新最新版本指针，刷新展示元数据
- 审核拒绝：待审→拒绝，版本保留供后续删除
- 撤回审核：待审→草稿，删除关联待审任务，仅提交人本人可操作
- 重传新版本：若存在旧的待审版本，先将其降回草稿，再创建新的待审版本
- 已发布版本重发：从已发布版本复制并重新走发布流程，支持特权路径直接产出新已发布版本
- 隐藏/恢复/归档/取消归档/撤回已发布版本：分别对应治理覆盖层与容器状态变更

```mermaid
flowchart TD
Start(["开始"]) --> Draft["草稿(DRAFT)"]
Draft --> Pending["待审(PENDING_REVIEW)"]
Pending --> Approved{"审核通过?"}
Approved --> |是| Published["已发布(PUBLISHED)"]
Approved --> |否| Rejected["拒绝(REJECTED)"]
Published --> Yank["撤回(YANKED)"]
Pending --> Withdraw["撤回审核(DRAFT)"]
Published --> Hidden["隐藏(治理覆盖)"]
Draft --> Delete["删除版本"]
Rejected --> Delete
Draft --> Archive["归档/取消归档"]
Archive --> Unarchive["取消归档"]
```

**图表来源**
- [14-skill-lifecycle.md:77-129](file://docs/14-skill-lifecycle.md#L77-L129)

**章节来源**
- [14-skill-lifecycle.md:77-129](file://docs/14-skill-lifecycle.md#L77-L129)

### 生命周期投影与可见性
- 生命周期投影统一用于详情页、我的技能、搜索等读模型
- 投影包含：
  - headlineVersion：当前页面主展示版本
  - publishedVersion：最新已发布版本
  - ownerPreviewVersion：拥有者/命名空间管理者可见的待审核预览版本
  - resolutionMode：PUBLISHED / OWNER_PREVIEW / NONE
- 约束：
  - 公开浏览、安装、下载、搜索只认已发布版本
  - 无已发布版本时，拥有者详情页允许使用拥有者预览版本
  - 促销、兼容最新版本、默认下载等公开分发行为绑定已发布版本

```mermaid
classDiagram
class SkillLifecycleProjectionService {
+projectForViewer(skill, userId, roles) Projection
+projectForOwnerSummary(skill) Projection
+projectPublishedSummaries(skills) Map
}
class Projection {
+headlineVersion
+publishedVersion
+ownerPreviewVersion
+resolutionMode
}
class VersionProjection {
+id
+version
+status
}
SkillLifecycleProjectionService --> Projection
Projection --> VersionProjection
```

**图表来源**
- [SkillLifecycleProjectionService.java:21-171](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillLifecycleProjectionService.java#L21-L171)

**章节来源**
- [SkillLifecycleProjectionService.java:48-104](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillLifecycleProjectionService.java#L48-L104)

### 审计日志与事件触发
- 所有状态变更均记录审计日志，包含操作类型、对象类型、对象ID、IP、UA与上下文JSON
- 典型审计事件：
  - SUBMIT_REVIEW：提交审核
  - REVIEW_WITHDRAW：撤回审核
  - CONFIRM_PUBLISH：确认发布
  - RERELEASE_SKILL_VERSION：重发版本
- 审计日志由应用服务统一调用审计服务记录

**章节来源**
- [SkillLifecycleAppService.java:123-132](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillLifecycleAppService.java#L123-L132)
- [SkillLifecycleAppService.java:159-169](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillLifecycleAppService.java#L159-L169)
- [SkillLifecycleAppService.java:195-204](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillLifecycleAppService.java#L195-L204)
- [SkillLifecycleAppService.java:228-237](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillLifecycleAppService.java#L228-L237)

### 权限验证与条件约束
- 权限来源：
  - 用户ID：通过请求属性注入
  - 命名空间角色映射：Map<Long, NamespaceRole>
- 校验规则：
  - 撤回审核：仅版本提交人本人
  - 删除版本：仅限草稿/拒绝状态，且操作人需为技能所有者或命名空间管理员
  - 归档/取消归档：技能所有者或命名空间管理员
  - 隐藏/恢复/撤回已发布版本：平台技能治理权限
- 异常处理：
  - 命名空间/技能不存在：抛出“参数错误”异常
  - 版本不存在：抛出“参数错误”异常

**章节来源**
- [SkillLifecycleController.java:42-55](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java#L42-L55)
- [SkillLifecycleController.java:74-88](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java#L74-L88)
- [SkillLifecycleAppService.java:246-261](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillLifecycleAppService.java#L246-L261)
- [14-skill-lifecycle.md:144-149](file://docs/14-skill-lifecycle.md#L144-L149)

### 接口规范与响应模型

#### 归档/取消归档
- 归档：POST `/api/v1/skills/{namespace}/{slug}/archive`
- 取消归档：POST `/api/v1/skills/{namespace}/{slug}/unarchive`
- 请求体：可选管理员操作请求体（含原因）
- 响应：包含技能ID、动作类型与最终状态

**章节来源**
- [SkillLifecycleController.java:41-71](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java#L41-L71)
- [SkillLifecycleMutationResponse.java:3-8](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SkillLifecycleMutationResponse.java#L3-L8)

#### 删除版本
- DELETE `/api/v1/skills/{namespace}/{slug}/versions/{version}`
- 权限：技能所有者或命名空间管理员
- 约束：仅草稿/DRAFT或拒绝/REJECTED状态可删除
- 响应：包含技能ID、版本ID、动作类型与目标版本号

**章节来源**
- [SkillLifecycleController.java:73-88](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java#L73-L88)
- [SkillLifecycleMutationResponse.java:3-8](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SkillLifecycleMutationResponse.java#L3-L8)

#### 撤回审核
- POST `/api/v1/skills/{namespace}/{slug}/versions/{version}/withdraw-review`
- 权限：仅版本提交人本人
- 行为：将待审版本降回草稿，删除关联待审任务
- 响应：包含技能ID、版本ID、动作类型与新状态

**章节来源**
- [SkillLifecycleController.java:90-103](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java#L90-L103)
- [SkillLifecycleMutationResponse.java:3-8](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SkillLifecycleMutationResponse.java#L3-L8)

#### 重发版本
- POST `/api/v1/skills/{namespace}/{slug}/versions/{version}/rerelease`
- 请求体：包含目标版本号
- 行为：从已发布版本复制并重新走发布流程，支持特权路径直接产出新已发布版本
- 响应：包含技能ID、版本ID、动作类型与新版本状态

**章节来源**
- [SkillLifecycleController.java:105-122](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java#L105-L122)
- [SkillLifecycleMutationResponse.java:3-8](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SkillLifecycleMutationResponse.java#L3-L8)

#### 提交审核
- POST `/api/v1/skills/{namespace}/{slug}/submit-review`
- 请求体：包含目标版本号与可见性
- 行为：将指定版本提交审核，创建待审任务
- 响应：包含技能ID、版本ID、动作类型与“待审”状态

**章节来源**
- [SkillLifecycleController.java:124-140](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java#L124-L140)
- [SkillLifecycleMutationResponse.java:3-8](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SkillLifecycleMutationResponse.java#L3-L8)

#### 确认发布
- POST `/api/v1/skills/{namespace}/{slug}/confirm-publish`
- 请求体：包含目标版本号
- 行为：确认发布，将待审版本转为已发布，更新最新版本指针
- 响应：包含技能ID、版本ID、动作类型与“已发布”状态

**章节来源**
- [SkillLifecycleController.java:142-157](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java#L142-L157)
- [SkillLifecycleMutationResponse.java:3-8](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SkillLifecycleMutationResponse.java#L3-L8)

### 数据模型与请求/响应
- 生命周期变更响应模型：包含技能ID、版本ID、动作类型与状态
- 版本信息响应模型：包含版本ID、版本号与状态
- 管理员操作请求体：包含操作原因
- 重发版本请求体：包含目标版本号
- 提交审核请求体：包含版本号与目标可见性
- 确认发布请求体：包含版本号

```mermaid
erDiagram
SKILL {
bigint id PK
string slug
string ownerId
enum status
bigint latestVersionId
}
SKILL_VERSION {
bigint id PK
bigint skillId FK
string version
enum status
datetime publishedAt
}
NAMESPACE {
bigint id PK
string slug
}
SKILL_VERSION }o--|| SKILL : "belongsTo"
NAMESPACE ||--o{ SKILL : "owns"
```

**图表来源**
- [SkillLifecycleProjectionService.java:106-116](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillLifecycleProjectionService.java#L106-L116)

**章节来源**
- [SkillLifecycleMutationResponse.java:3-8](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SkillLifecycleMutationResponse.java#L3-L8)
- [SkillLifecycleVersionResponse.java:3-7](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SkillLifecycleVersionResponse.java#L3-L7)
- [AdminSkillActionRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/AdminSkillActionRequest.java)
- [SkillVersionRereleaseRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SkillVersionRereleaseRequest.java)
- [SubmitReviewRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SubmitReviewRequest.java)
- [ConfirmPublishRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ConfirmPublishRequest.java)

## 依赖关系分析
- 控制器依赖应用服务进行业务编排
- 应用服务依赖多个领域服务：治理、审核、发布、投影与审计
- 领域服务依赖仓储与实体模型

```mermaid
graph LR
Controller["SkillLifecycleController"] --> AppSvc["SkillLifecycleAppService"]
AppSvc --> Governance["SkillGovernanceService"]
AppSvc --> Review["ReviewService"]
AppSvc --> Publish["SkillPublishService"]
AppSvc --> ReviewSubmit["SkillReviewSubmitService"]
AppSvc --> Audit["AuditLogService"]
AppSvc --> Projection["SkillLifecycleProjectionService"]
```

**图表来源**
- [SkillLifecycleController.java:33-39](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java#L33-L39)
- [SkillLifecycleAppService.java:39-54](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillLifecycleAppService.java#L39-L54)

**章节来源**
- [SkillLifecycleController.java:33-39](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java#L33-L39)
- [SkillLifecycleAppService.java:39-54](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillLifecycleAppService.java#L39-L54)

## 性能考虑
- 批量投影：提供批量已发布摘要投影，减少多次查询成本
- 最新版本指针：通过latestVersionId快速定位已发布版本，避免全表扫描
- 权限缓存：命名空间角色映射在应用服务层进行标准化处理，减少重复计算

**章节来源**
- [SkillLifecycleProjectionService.java:68-104](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillLifecycleProjectionService.java#L68-L104)

## 故障排查指南
- 常见错误类型：
  - 参数错误：命名空间/技能不存在、版本不存在
  - 权限不足：非本人/非管理员执行受限操作
- 排查步骤：
  - 检查请求路径与权限头（userId、userNsRoles）
  - 核对版本状态是否满足操作前置条件
  - 查看审计日志中对应事件记录
- 相关实现：
  - 参数校验与异常抛出
  - 审计日志记录

**章节来源**
- [SkillLifecycleAppService.java:246-261](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillLifecycleAppService.java#L246-L261)
- [SkillLifecycleAppService.java:123-132](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillLifecycleAppService.java#L123-L132)
- [SkillLifecycleAppService.java:159-169](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillLifecycleAppService.java#L159-L169)
- [SkillLifecycleAppService.java:195-204](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillLifecycleAppService.java#L195-L204)
- [SkillLifecycleAppService.java:228-237](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillLifecycleAppService.java#L228-L237)

## 结论
技能生命周期API通过清晰的状态模型、严格的权限边界与完善的审计日志，实现了从草稿到发布的全链路管理。控制器层专注传输协议，应用服务层统一编排业务规则，领域服务层提供投影与治理能力，整体设计具备良好的扩展性与可维护性。

## 附录
- 状态模型与业务规则参考：[技能生命周期规范:15-156](file://docs/14-skill-lifecycle.md#L15-L156)
- 接口路径前缀：`/api/v1/skills` 与 `/api/web/skills`