# 控制器（Controllers）

<cite>
**本文引用的文件**
- [BaseApiController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java)
- [AuthController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java)
- [DeviceAuthController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/DeviceAuthController.java)
- [TokenController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java)
- [HealthController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/HealthController.java)
- [GovernanceController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java)
- [LabelController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/LabelController.java)
- [AdminSkillController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillController.java)
- [UserManagementController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/UserManagementController.java)
- [AuditLogController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AuditLogController.java)
- [AdminLabelController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminLabelController.java)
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
本文件系统性梳理 SkillHub 后端控制器层的实现与设计，聚焦以下目标：
- 解析控制器的分层与职责：门户控制器（portal）、管理控制器（admin）、支持控制器（support）等分类及边界
- 深入 REST API 设计模式：HTTP 方法映射、请求参数绑定、响应数据转换、错误处理机制
- 抽象基类与通用能力：基础 API 控制器的统一响应封装与继承关系
- 典型端点实现示例：端点路径、请求体/查询参数、返回结构与状态码策略
- 测试策略与最佳实践：参数校验、鉴权与速率限制、异常与安全处理

## 项目结构
控制器位于后端模块 skillhub-app 的 controller 包下，按领域与访问范围分为三类：
- 基础层：统一响应封装与通用能力
- 门户层（portal）：面向用户工作台的治理、标签等端点
- 管理层（admin）：平台级治理、审计、标签与用户管理等端点
- 支持层（support）：当前仓库未发现 support 控制器文件；本文在“概念性概述”中给出建议

```mermaid
graph TB
subgraph "基础层"
BAC["BaseApiController<br/>统一响应封装"]
end
subgraph "门户层 portal"
GC["GovernanceController<br/>治理仪表盘/收件箱/活动/通知"]
LC["LabelController<br/>可见标签列表"]
end
subgraph "管理层 admin"
ASC["AdminSkillController<br/>技能隐藏/取消隐藏/版本拉回"]
UMC["UserManagementController<br/>用户列表/角色/状态/密码重置"]
ALC["AuditLogController<br/>审计日志查询"]
ALB["AdminLabelController<br/>标签定义/排序维护"]
end
subgraph "支持层 support"
SC["SupportController<br/>概念性预留"]
end
BAC --> GC
BAC --> LC
BAC --> ASC
BAC --> UMC
BAC --> ALC
BAC --> ALB
BAC --> SC
```

图表来源
- [BaseApiController.java:1-21](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java#L1-L21)
- [GovernanceController.java:1-123](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java#L1-L123)
- [LabelController.java:1-30](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/LabelController.java#L1-L30)
- [AdminSkillController.java:1-81](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillController.java#L1-L81)
- [UserManagementController.java:1-96](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/UserManagementController.java#L1-L96)
- [AuditLogController.java:1-55](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AuditLogController.java#L1-L55)
- [AdminLabelController.java:1-76](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminLabelController.java#L1-L76)

章节来源
- [BaseApiController.java:1-21](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java#L1-L21)
- [GovernanceController.java:1-123](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java#L1-L123)
- [LabelController.java:1-30](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/LabelController.java#L1-L30)
- [AdminSkillController.java:1-81](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillController.java#L1-L81)
- [UserManagementController.java:1-96](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/UserManagementController.java#L1-L96)
- [AuditLogController.java:1-55](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AuditLogController.java#L1-L55)
- [AdminLabelController.java:1-76](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminLabelController.java#L1-L76)

## 核心组件
- 基础 API 控制器（BaseApiController）
  - 职责：集中注入并使用统一的响应工厂，提供 ok(...) 快捷方法，确保所有控制器返回一致的 ApiResponse 结构
  - 关键点：构造函数注入 ApiResponseFactory，受保护的 ok(...) 将消息码、数据与参数透传给工厂
- 统一响应模型
  - 所有控制器通过 ok(...) 返回 ApiResponse<T>，内部由 ApiResponseFactory 组装标准结构（消息码、数据、元信息等），便于前端与监控统一处理

章节来源
- [BaseApiController.java:1-21](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java#L1-L21)

## 架构总览
控制器层采用“按领域分包 + 基类复用”的组织方式，结合 Spring MVC 注解完成 HTTP 映射与参数绑定，并通过 Spring Security 注解进行鉴权控制。

```mermaid
graph TB
subgraph "控制器层"
AC["AuthController"]
DAC["DeviceAuthController"]
TKC["TokenController"]
HC["HealthController"]
GC["GovernanceController"]
LC["LabelController"]
ASC["AdminSkillController"]
UMC["UserManagementController"]
ALC["AuditLogController"]
ALB["AdminLabelController"]
end
BAC["BaseApiController"]
BAC --> AC
BAC --> DAC
BAC --> TKC
BAC --> HC
BAC --> GC
BAC --> LC
BAC --> ASC
BAC --> UMC
BAC --> ALC
BAC --> ALB
```

图表来源
- [BaseApiController.java:1-21](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java#L1-L21)
- [AuthController.java:1-200](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L1-L200)
- [DeviceAuthController.java:1-39](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/DeviceAuthController.java#L1-L39)
- [TokenController.java:1-109](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java#L1-L109)
- [HealthController.java:1-26](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/HealthController.java#L1-L26)
- [GovernanceController.java:1-123](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java#L1-L123)
- [LabelController.java:1-30](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/LabelController.java#L1-L30)
- [AdminSkillController.java:1-81](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillController.java#L1-L81)
- [UserManagementController.java:1-96](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/UserManagementController.java#L1-L96)
- [AuditLogController.java:1-55](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AuditLogController.java#L1-L55)
- [AdminLabelController.java:1-76](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminLabelController.java#L1-L76)

## 详细组件分析

### 基础 API 控制器（BaseApiController）
- 设计要点
  - 通过构造函数注入 ApiResponseFactory，避免在每个控制器重复创建响应对象
  - 提供受保护的 ok(...) 方法，统一返回 ApiResponse<T>，简化控制器实现
- 复杂度与性能
  - O(1) 响应封装，开销极低，提升一致性与可维护性

```mermaid
classDiagram
class BaseApiController {
-ApiResponseFactory responseFactory
+ok(messageCode, data, args) ApiResponse
}
```

图表来源
- [BaseApiController.java:1-21](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java#L1-L21)

章节来源
- [BaseApiController.java:1-21](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java#L1-L21)

### 认证与会话控制器（AuthController）
- 职责
  - 对外暴露认证方法与提供商查询、会话重建、直接登录等端点
  - 会话刷新与角色一致性检测，防止会话过期或权限漂移
- HTTP 方法与路径
  - GET /api/v1/auth/me
  - GET /api/v1/auth/providers
  - GET /api/v1/auth/methods
  - POST /api/v1/auth/session/bootstrap
  - POST /api/v1/auth/direct/login
- 请求参数绑定
  - 使用 @AuthenticationPrincipal 获取已认证主体
  - 使用 @RequestParam/@RequestBody 进行查询参数与请求体绑定
- 响应数据转换
  - 返回 ApiResponse<AuthMeResponse> 或列表响应，内部由 ok(...) 统一封装
- 错误处理
  - 未认证时抛出 UnauthorizedException
  - 直接登录失败时触发限流记录
- 鉴权与速率限制
  - 会话重建与直接登录均应用 @RateLimit 注解进行限流

```mermaid
sequenceDiagram
participant C as "客户端"
participant AC as "AuthController"
participant SBS as "SessionBootstrapService"
participant DAS as "DirectAuthService"
C->>AC : POST /api/v1/auth/session/bootstrap
AC->>SBS : bootstrap(provider, request)
SBS-->>AC : Principal
AC-->>C : ApiResponse<AuthMeResponse>
C->>AC : POST /api/v1/auth/direct/login
AC->>DAS : authenticate(provider, username, password, request)
DAS-->>AC : Principal 或异常
AC-->>C : ApiResponse<AuthMeResponse>
```

图表来源
- [AuthController.java:143-183](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L143-L183)

章节来源
- [AuthController.java:1-200](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L1-L200)

### 设备授权控制器（DeviceAuthController）
- 职责
  - 支持 CLI 场景的设备授权流程：申请设备码与轮询令牌
- HTTP 方法与路径
  - POST /api/v1/auth/device/code
  - POST /api/v1/auth/device/token
- 参数绑定与响应
  - 请求体为 TokenRequest（包含 deviceCode）
  - 返回 ApiResponse<DeviceCodeResponse/DeviceTokenResponse>

```mermaid
sequenceDiagram
participant C as "客户端"
participant DC as "DeviceAuthController"
participant DAS as "DeviceAuthService"
C->>DC : POST /api/v1/auth/device/code
DC->>DAS : generateDeviceCode()
DAS-->>DC : DeviceCodeResponse
DC-->>C : ApiResponse<DeviceCodeResponse>
C->>DC : POST /api/v1/auth/device/token {deviceCode}
DC->>DAS : pollToken(deviceCode)
DAS-->>DC : DeviceTokenResponse
DC-->>C : ApiResponse<DeviceTokenResponse>
```

图表来源
- [DeviceAuthController.java:27-35](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/DeviceAuthController.java#L27-L35)

章节来源
- [DeviceAuthController.java:1-39](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/DeviceAuthController.java#L1-L39)

### 令牌控制器（TokenController）
- 职责
  - 用户自服务的 API 令牌生命周期管理：创建、列出、吊销、更新过期时间
- HTTP 方法与路径
  - POST /api/v1/tokens
  - GET /api/v1/tokens
  - DELETE /api/v1/tokens/{id}
  - PUT /api/v1/tokens/{id}/expiration
- 参数绑定与响应
  - 使用 @AuthenticationPrincipal 获取当前用户
  - 列表返回分页包装的 TokenSummaryResponse
  - 创建时对 scopes 进行 JSON 序列化兜底
- 状态码
  - 成功删除返回 204 No Content

```mermaid
flowchart TD
Start(["进入 TokenController"]) --> Create["POST /tokens<br/>创建令牌"]
Create --> BindScopes["绑定请求体并序列化 scopes"]
BindScopes --> Rotate["调用 ApiTokenService.rotateToken"]
Rotate --> OkCreate["ok(...)<br/>返回 TokenCreateResponse"]
Start --> List["GET /tokens<br/>分页列出"]
List --> MapList["映射为 TokenSummaryResponse 并分页"]
MapList --> OkList["ok(...)<br/>返回 PageResponse"]
Start --> Revoke["DELETE /tokens/{id}<br/>吊销令牌"]
Revoke --> DeleteCall["ApiTokenService.revokeToken"]
DeleteCall --> NoContent["返回 204 No Content"]
Start --> Expire["PUT /tokens/{id}/expiration<br/>更新过期"]
Expire --> UpdateExp["ApiTokenService.updateExpiration"]
UpdateExp --> OkExpire["ok(...)<br/>返回 TokenSummaryResponse"]
```

图表来源
- [TokenController.java:38-103](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java#L38-L103)

章节来源
- [TokenController.java:1-109](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java#L1-L109)

### 健康检查控制器（HealthController）
- 职责
  - 最小化健康检查端点，用于探针与基本可用性验证
- HTTP 方法与路径
  - GET /api/v1/health
- 响应
  - 返回 ApiResponse<MessageResponse>，消息体为固定字符串

章节来源
- [HealthController.java:1-26](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/HealthController.java#L1-L26)

### 门户控制器

#### 治理控制器（GovernanceController）
- 职责
  - 提供治理工作台摘要、收件箱、活动与通知列表，以及标记通知为已读
- HTTP 方法与路径
  - GET /api/v1/governance/summary
  - GET /api/v1/governance/inbox
  - GET /api/v1/governance/activity
  - GET /api/v1/governance/notifications
  - POST /api/v1/governance/notifications/{id}/read
- 参数绑定
  - 使用 @RequestAttribute 注入 userId 与用户命名空间角色映射
  - 使用 @RequestParam 绑定分页与过滤参数
- 响应
  - 摘要与活动返回 ApiResponse<T>
  - 收件箱与通知返回分页包装的 PageResponse
- 鉴权
  - 内部通过 RBAC 服务获取用户角色集合，用于权限判定

```mermaid
sequenceDiagram
participant C as "客户端"
participant GC as "GovernanceController"
participant GW as "GovernanceWorkbenchAppService"
participant RS as "RbacService"
participant NS as "GovernanceNotificationService"
C->>GC : GET /api/v1/governance/summary
GC->>RS : getUserRoleCodes(userId)
RS-->>GC : 角色集合
GC->>GW : getSummary(userId, nsRoles, roles)
GW-->>GC : GovernanceSummaryResponse
GC-->>C : ApiResponse<GovernanceSummaryResponse>
C->>GC : GET /api/v1/governance/notifications
GC->>NS : listNotifications(userId, page, size)
NS-->>GC : 分页通知
GC-->>C : ApiResponse<PageResponse<GovernanceNotificationResponse>>
```

图表来源
- [GovernanceController.java:48-103](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java#L48-L103)

章节来源
- [GovernanceController.java:1-123](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java#L1-L123)

#### 标签控制器（LabelController）
- 职责
  - 返回对外可见的标签集合，供筛选与展示
- HTTP 方法与路径
  - GET /api/v1/labels
- 响应
  - 返回 ApiResponse<List<SkillLabelDto>>

章节来源
- [LabelController.java:1-30](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/LabelController.java#L1-L30)

### 管理控制器

#### 技能治理控制器（AdminSkillController）
- 职责
  - 平台级技能治理操作：隐藏/取消隐藏技能、版本拉回（Yank）
- HTTP 方法与路径
  - POST /api/v1/admin/skills/{skillId}/hide
  - POST /api/v1/admin/skills/{skillId}/unhide
  - POST /api/v1/admin/versions/{versionId}/yank
- 鉴权
  - 使用 @PreAuthorize 限定角色：超级管理员、技能管理员等
- 请求参数
  - 使用 @AuthenticationPrincipal 获取平台主体，携带用户 ID 与平台角色
  - 使用 HttpServletRequest 获取远端 IP 与 UA，用于审计与追踪
- 响应
  - 返回 ApiResponse<AdminSkillMutationResponse>，包含变更后的状态

```mermaid
sequenceDiagram
participant C as "客户端"
participant ASC as "AdminSkillController"
participant SGS as "SkillGovernanceService"
C->>ASC : POST /api/v1/admin/skills/{skillId}/hide
ASC->>SGS : hideSkill(skillId, operatorId, ip, ua, reason?)
SGS-->>ASC : 技能实体
ASC-->>C : ApiResponse<AdminSkillMutationResponse>
C->>ASC : POST /api/v1/admin/versions/{versionId}/yank
ASC->>SGS : yankVersion(versionId, operatorId, ip, ua, reason?)
SGS-->>ASC : 版本实体
ASC-->>C : ApiResponse<AdminSkillMutationResponse>
```

图表来源
- [AdminSkillController.java:35-79](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillController.java#L35-L79)

章节来源
- [AdminSkillController.java:1-81](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillController.java#L1-L81)

#### 用户管理控制器（UserManagementController）
- 职责
  - 用户列表、角色更新、状态变更、启用/禁用与密码重置触发
- HTTP 方法与路径
  - GET /api/v1/admin/users
  - PUT /api/v1/admin/users/{userId}/role
  - PUT /api/v1/admin/users/{userId}/status
  - POST /api/v1/admin/users/{userId}/approve
  - POST /api/v1/admin/users/{userId}/enable
  - POST /api/v1/admin/users/{userId}/disable
  - POST /api/v1/admin/users/{userId}/password-reset
- 鉴权
  - 使用 @PreAuthorize 限定 USER_ADMIN 或 SUPER_ADMIN
- 参数绑定
  - 使用 @AuthenticationPrincipal 获取平台主体，用于审计
  - 使用 @Valid 对请求体进行参数校验
- 错误处理
  - 密码重置触发前校验主体是否有效，否则抛出 UnauthorizedException

```mermaid
flowchart TD
Start(["进入 UserManagementController"]) --> List["GET /users<br/>分页查询"]
List --> OkList["ok(PageResponse)"]
Start --> Role["PUT /{userId}/role<br/>更新角色"]
Role --> OkRole["ok(AdminUserMutationResponse)"]
Start --> Status["PUT /{userId}/status<br/>更新状态"]
Status --> OkStatus["ok(AdminUserMutationResponse)"]
Start --> Approve["POST /{userId}/approve<br/>审批通过"]
Approve --> OkApprove["ok(AdminUserMutationResponse)"]
Start --> Enable["POST /{userId}/enable<br/>启用账户"]
Enable --> OkEnable["ok(AdminUserMutationResponse)"]
Start --> Disable["POST /{userId}/disable<br/>禁用账户"]
Disable --> OkDisable["ok(AdminUserMutationResponse)"]
Start --> Reset["POST /{userId}/password-reset<br/>触发重置"]
Reset --> Check["校验主体有效性"]
Check --> |无效| Throw["抛出 UnauthorizedException"]
Check --> |有效| Call["PasswordResetService.adminTriggerPasswordReset"]
Call --> OkReset["ok(null)"]
```

图表来源
- [UserManagementController.java:39-94](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/UserManagementController.java#L39-L94)

章节来源
- [UserManagementController.java:1-96](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/UserManagementController.java#L1-L96)

#### 审计日志控制器（AuditLogController）
- 职责
  - 审计员与超级管理员只读查询审计日志
- HTTP 方法与路径
  - GET /api/v1/admin/audit-logs
- 查询参数
  - 支持按用户、动作、请求 ID、IP、资源类型/ID、时间范围等过滤
- 响应
  - 返回分页包装的 AuditLogItemResponse

章节来源
- [AuditLogController.java:1-55](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AuditLogController.java#L1-L55)

#### 标签管理控制器（AdminLabelController）
- 职责
  - 平台级标签定义的增删改与排序维护
- HTTP 方法与路径
  - GET /api/v1/admin/labels
  - POST /api/v1/admin/labels
  - PUT /api/v1/admin/labels/{slug}
  - DELETE /api/v1/admin/labels/{slug}
  - PUT /api/v1/admin/labels/sort-order
- 鉴权
  - 使用 @PreAuthorize 限定 SUPER_ADMIN
- 请求参数
  - 使用 @AuthenticationPrincipal 与 HttpServletRequest 记录审计上下文
- 响应
  - 列表、创建、更新、排序均返回 ApiResponse<T>，删除返回通用消息

章节来源
- [AdminLabelController.java:1-76](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminLabelController.java#L1-L76)

## 依赖分析
- 控制器与服务层
  - 控制器通过构造函数注入领域服务（如 GovernanceWorkbenchAppService、SkillGovernanceService、AdminUserAppService 等），遵循依赖倒置原则
- 控制器与安全框架
  - 使用 Spring Security 注解（@PreAuthorize、@AuthenticationPrincipal）进行角色与主体注入
- 控制器与响应工厂
  - 统一通过 BaseApiController.ok(...) 返回 ApiResponse，保证响应结构一致

```mermaid
graph LR
AC["AuthController"] --> SBS["SessionBootstrapService"]
AC --> DAS["DirectAuthService"]
GC["GovernanceController"] --> GW["GovernanceWorkbenchAppService"]
GC --> RS["RbacService"]
ASC["AdminSkillController"] --> SGS["SkillGovernanceService"]
UMC["UserManagementController"] --> AUS["AdminUserAppService"]
UMC --> PRS["PasswordResetService"]
ALC["AuditLogController"] --> AALS["AdminAuditLogAppService"]
ALB["AdminLabelController"] --> LAS["LabelAdminAppService"]
```

图表来源
- [AuthController.java:60-76](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L60-L76)
- [GovernanceController.java:34-45](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java#L34-L45)
- [AdminSkillController.java:29-33](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillController.java#L29-L33)
- [UserManagementController.java:31-37](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/UserManagementController.java#L31-L37)
- [AuditLogController.java:23-27](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AuditLogController.java#L23-L27)
- [AdminLabelController.java:27-31](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminLabelController.java#L27-L31)

章节来源
- [AuthController.java:1-200](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L1-L200)
- [GovernanceController.java:1-123](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java#L1-L123)
- [AdminSkillController.java:1-81](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillController.java#L1-L81)
- [UserManagementController.java:1-96](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/UserManagementController.java#L1-L96)
- [AuditLogController.java:1-55](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AuditLogController.java#L1-L55)
- [AdminLabelController.java:1-76](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminLabelController.java#L1-L76)

## 性能考虑
- 响应封装成本极低：ok(...) 仅做结构化封装，不引入额外计算
- 分页查询：列表接口默认分页，避免一次性传输大量数据
- 速率限制：认证相关端点使用 @RateLimit，降低暴力破解与滥用风险
- 会话一致性：/me 端点在角色或头像变化时重建会话，减少后续鉴权分支判断成本

## 故障排查指南
- 未认证访问
  - 现象：返回 UnauthorizedException
  - 排查：确认会话有效、主体已认证、用户状态正常
- 直接登录失败
  - 现象：触发限流记录，可能返回 UNAUTHORIZED
  - 排查：检查用户名/密码、客户端 IP、速率限制配置
- 密码重置触发失败
  - 现象：触发 UnauthorizedException
  - 排查：确认 @AuthenticationPrincipal 是否存在且有效
- 删除标签返回消息
  - 现象：返回通用删除成功消息
  - 排查：确认调用方具备 SUPER_ADMIN 权限

章节来源
- [AuthController.java:82-115](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L82-L115)
- [AuthController.java:157-183](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L157-L183)
- [UserManagementController.java:85-94](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/UserManagementController.java#L85-L94)
- [AdminLabelController.java:58-65](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminLabelController.java#L58-L65)

## 结论
- 控制器层以 BaseApiController 为核心，统一响应结构与错误策略，提升一致性与可维护性
- 门户与管理层端点清晰分离：前者关注用户体验与工作台，后者聚焦平台治理与审计
- 鉴权与速率限制贯穿关键端点，保障安全性与稳定性
- 建议在后续迭代中补充 support 控制器的端点设计与实现，形成更完整的控制器体系

## 附录

### 支持控制器（SupportController）概念性概述
- 设计建议
  - 作为“支持通道”，提供工单、帮助与自助服务类端点
  - 与门户/管理控制器保持职责边界：不参与业务治理，专注支持与自助
- 可能的端点方向
  - GET /api/v1/support/help-categories
  - POST /api/v1/support/tickets
  - GET /api/v1/support/tickets/{id}
  - PUT /api/v1/support/tickets/{id}/status
- 鉴权与限流
  - 根据场景设置匿名/认证访问策略，必要时加入速率限制
- 与现有控制器的关系
  - 与门户控制器并列，不与管理控制器交叉
  - 继承 BaseApiController，统一响应结构

[本节为概念性内容，不直接分析具体源文件，故不附“章节来源”]