# 用户管理API

<cite>
**本文引用的文件**
- [UserProfileController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/UserProfileController.java)
- [AccountMergeController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AccountMergeController.java)
- [UserProfileService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserProfileService.java)
- [AccountMergeService.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeService.java)
- [AccountMergeRequest.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeRequest.java)
- [UpdateProfileRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/UpdateProfileRequest.java)
- [UserProfileResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/UserProfileResponse.java)
- [types.ts](file://web/src/api/types.ts)
- [use-auth.ts](file://web/src/features/auth/use-auth.ts)
- [use-account-merge.ts](file://web/src/features/auth/use-account-merge.ts)
- [security.tsx](file://web/src/pages/settings/security.tsx)
- [DeviceAuthService.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/device/DeviceAuthService.java)
- [user-management.md](file://document/i18n/en/docusaurus-plugin-content-docs/current/02-administration/governance/user-management.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件系统性梳理SkillHub平台的用户管理API，覆盖以下能力：
- 用户个人信息管理：查看与更新显示名称；支持待审核变更展示与策略控制
- 账户设置：密码修改（含登出刷新）、会话状态查询、设备认证流程
- 账户合并：发起、校验、确认三阶段流程，保留操作历史
- 隐私与安全：字段编辑策略、审核配置、审计日志、令牌与绑定迁移

文档同时提供接口参数、响应格式、权限要求、请求示例路径、错误处理与最佳实践。

## 项目结构
后端采用分层架构，前端通过React Query消费API：
- 控制器层：用户资料与账户合并控制器
- 领域服务层：用户资料更新、合并业务编排
- 数据模型：账户合并请求实体
- 前端类型与Hook：统一的API类型定义与认证状态钩子

```mermaid
graph TB
subgraph "前端(Web)"
FE_AUTH["use-auth.ts<br/>认证状态查询"]
FE_PROFILE["ProfileSettingsPage<br/>资料页面"]
FE_SECURITY["SecuritySettingsPage<br/>安全设置"]
FE_MERGE["use-account-merge.ts<br/>合并流程Hook"]
end
subgraph "后端(App)"
CTRL_PROFILE["UserProfileController<br/>GET/ PATCH /api/v1/user/profile"]
CTRL_MERGE["AccountMergeController<br/>POST /api/v1/account/merge/{initiate|verify|confirm}"]
end
subgraph "领域服务(Domain)"
SVC_PROFILE["UserProfileService<br/>资料更新与审核"]
end
subgraph "认证与合并(Auth)"
SVC_MERGE["AccountMergeService<br/>合并编排"]
ENTITY_MERGE["AccountMergeRequest<br/>合并请求实体"]
DEV_AUTH["DeviceAuthService<br/>设备授权流程"]
end
FE_AUTH --> CTRL_PROFILE
FE_PROFILE --> CTRL_PROFILE
FE_SECURITY --> CTRL_PROFILE
FE_MERGE --> CTRL_MERGE
CTRL_PROFILE --> SVC_PROFILE
CTRL_MERGE --> SVC_MERGE
SVC_MERGE --> ENTITY_MERGE
DEV_AUTH --> CTRL_MERGE
```

图表来源
- [UserProfileController.java:44-110](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/UserProfileController.java#L44-L110)
- [AccountMergeController.java:35-75](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AccountMergeController.java#L35-L75)
- [UserProfileService.java:64-127](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserProfileService.java#L64-L127)
- [AccountMergeService.java:81-167](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeService.java#L81-L167)
- [AccountMergeRequest.java:13-78](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeRequest.java#L13-L78)
- [DeviceAuthService.java:51-148](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/device/DeviceAuthService.java#L51-L148)

章节来源
- [UserProfileController.java:44-110](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/UserProfileController.java#L44-L110)
- [AccountMergeController.java:35-75](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AccountMergeController.java#L35-L75)

## 核心组件
- 用户资料控制器：提供获取与更新当前用户资料的REST接口
- 用户资料服务：执行字段策略、机器审核、人工审核、应用变更与审计
- 账户合并控制器：提供合并三阶段接口
- 账户合并服务：协调凭证、身份绑定、角色、命名空间成员、令牌迁移与状态更新
- 设备认证服务：为CLI类客户端提供设备授权流程（设备码生成、用户授权、轮询换令牌）

章节来源
- [UserProfileController.java:44-110](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/UserProfileController.java#L44-L110)
- [UserProfileService.java:64-127](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserProfileService.java#L64-L127)
- [AccountMergeController.java:35-75](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AccountMergeController.java#L35-L75)
- [AccountMergeService.java:81-167](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeService.java#L81-L167)
- [DeviceAuthService.java:51-148](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/device/DeviceAuthService.java#L51-L148)

## 架构总览
用户管理API遵循“控制器-服务-仓储”的分层设计，前端通过类型化API客户端调用，控制器负责鉴权与参数校验，服务层完成业务编排与持久化。

```mermaid
sequenceDiagram
participant FE as "前端"
participant CTRL as "UserProfileController"
participant SVC as "UserProfileService"
participant DB as "数据库"
FE->>CTRL : PATCH /api/v1/user/profile
CTRL->>CTRL : 校验认证与请求体
CTRL->>SVC : updateProfile(userId, changes, 元信息)
SVC->>DB : 读取用户与旧值快照
SVC->>SVC : 机器审核(可选)
SVC->>SVC : 拆分立即生效/待审字段
SVC->>DB : 应用立即生效变更
SVC->>DB : 记录变更请求与审计
SVC-->>CTRL : 返回结果(APPLIED/PENDING/MIXED)
CTRL-->>FE : ApiResponse<UpdateProfileResponse>
```

图表来源
- [UserProfileController.java:118-178](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/UserProfileController.java#L118-L178)
- [UserProfileService.java:64-127](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserProfileService.java#L64-L127)

## 详细组件分析

### 用户资料管理
- 接口
  - GET /api/v1/user/profile：返回当前用户资料、待审变更与字段策略
  - PATCH /api/v1/user/profile：更新用户资料字段（如显示名称），支持立即生效或进入审核队列
- 参数与响应
  - 请求体：UpdateProfileRequest（显示名称）
  - 响应体：UserProfileResponse（显示名称、头像、邮箱、待审变更、字段策略）
- 权限与行为
  - 需要认证；仅能修改自己的资料
  - 支持字段策略与审核配置，变更可能立即生效、部分生效或排队等待人工审核
  - 成功后刷新会话中的用户主体信息
- 错误处理
  - 缺少认证、请求体为空、显示名称长度/格式不合法等均抛出相应异常

```mermaid
sequenceDiagram
participant FE as "前端"
participant CTRL as "UserProfileController"
participant SVC as "UserProfileService"
participant SESS as "PlatformSessionService"
FE->>CTRL : GET /api/v1/user/profile
CTRL->>CTRL : requireAuth()
CTRL->>SVC : 查询用户与待审变更
SVC-->>CTRL : 用户资料+策略
CTRL-->>FE : ApiResponse<UserProfileResponse>
FE->>CTRL : PATCH /api/v1/user/profile
CTRL->>CTRL : 校验至少一个字段
CTRL->>SVC : updateProfile(changes)
SVC-->>CTRL : 结果(APPLIED/PENDING/MIXED)
alt APPLIED/MIXED
CTRL->>SESS : 刷新会话主体(displayName/avatarUrl)
end
CTRL-->>FE : ApiResponse<UpdateProfileResponse>
```

图表来源
- [UserProfileController.java:74-110](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/UserProfileController.java#L74-L110)
- [UserProfileController.java:118-178](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/UserProfileController.java#L118-L178)
- [UserProfileService.java:64-127](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserProfileService.java#L64-L127)

章节来源
- [UserProfileController.java:74-110](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/UserProfileController.java#L74-L110)
- [UserProfileController.java:118-178](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/UserProfileController.java#L118-L178)
- [UpdateProfileRequest.java:20-33](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/UpdateProfileRequest.java#L20-L33)
- [UserProfileResponse.java:17-23](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/UserProfileResponse.java#L17-L23)
- [UserProfileService.java:64-127](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserProfileService.java#L64-L127)

### 密码修改与会话管理
- 接口
  - PATCH /api/v1/user/profile（显示名称）：用于资料更新
  - POST /api/v1/auth/change-password：密码修改（由前端安全页触发）
  - GET /api/v1/auth/me：认证状态查询
- 行为
  - 密码修改成功后，前端会主动登出并清理会话级查询缓存，确保后续以新凭据重建会话
  - 认证状态查询采用定时轮询，保持UI与服务端会话一致
- 错误处理
  - 当前密码错误返回401；其他错误统一提示

```mermaid
sequenceDiagram
participant FE as "前端安全页"
participant AUTH as "Auth API"
participant CTRL as "AuthController"
participant SESS as "会话/令牌"
FE->>AUTH : changePassword({currentPassword,newPassword})
AUTH->>CTRL : 变更密码
CTRL-->>AUTH : 成功
AUTH-->>FE : 成功
FE->>AUTH : logout()
AUTH->>SESS : 清理会话/令牌
AUTH-->>FE : 成功
FE->>AUTH : getMe() 定时轮询
AUTH-->>FE : 用户信息(含角色)
```

图表来源
- [security.tsx:31-71](file://web/src/pages/settings/security.tsx#L31-L71)
- [use-auth.ts:11-34](file://web/src/features/auth/use-auth.ts#L11-L34)

章节来源
- [security.tsx:18-71](file://web/src/pages/settings/security.tsx#L18-L71)
- [use-auth.ts:11-34](file://web/src/features/auth/use-auth.ts#L11-L34)

### 账户合并
- 接口
  - POST /api/v1/account/merge/initiate：发起合并，返回合并请求ID、次级用户ID、一次性验证码与过期时间
  - POST /api/v1/account/merge/verify：校验验证码，将请求置为已验证
  - POST /api/v1/account/merge/confirm：确认合并，迁移凭证、绑定、角色、成员、令牌，标记次级账号为已合并
- 流程图

```mermaid
flowchart TD
Start(["开始"]) --> Initiate["发起合并(initiate)<br/>输入: 主账号, 次级标识"]
Initiate --> Verify["校验验证码(verify)<br/>输入: 合并请求ID, 验证码"]
Verify --> Confirm["确认合并(confirm)<br/>输入: 合并请求ID"]
Confirm --> Migrate["迁移数据<br/>凭证/绑定/角色/成员/令牌"]
Migrate --> UpdateStatus["更新状态<br/>主账号保留, 次级账号标记MERGED"]
UpdateStatus --> End(["结束"])
```

图表来源
- [AccountMergeController.java:35-75](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AccountMergeController.java#L35-L75)
- [AccountMergeService.java:81-167](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeService.java#L81-L167)

- 关键点
  - 验证码有效期30分钟，匹配后请求状态从PENDING转为VERIFIED
  - 合并时对角色、成员、令牌进行去重与合并，邮箱优先保留非空值
  - 次级账号状态置为MERGED，并记录合并完成时间
- 前端Hook
  - useInitiateAccountMerge/useVerifyAccountMerge/useConfirmAccountMerge分别对应三个接口，确认完成后失效认证缓存以刷新用户信息

章节来源
- [AccountMergeController.java:35-75](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AccountMergeController.java#L35-L75)
- [AccountMergeService.java:81-167](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeService.java#L81-L167)
- [AccountMergeRequest.java:17-20](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeRequest.java#L17-L20)
- [use-account-merge.ts:5-25](file://web/src/features/auth/use-account-merge.ts#L5-L25)

### 设备认证（CLI场景）
- 功能
  - 生成设备码与用户码，浏览器授权后轮询换取API令牌
  - 使用Redis存储状态，避免服务端会话耦合
- 关键常量与流程
  - 设备码与用户码字符集、过期时间、轮询间隔
  - authorizeDeviceCode：将用户码与具体用户绑定
  - pollToken：轮询返回pending或成功换取令牌
  - redeemAuthorizedDeviceCode：一次性兑换令牌并标记使用

```mermaid
sequenceDiagram
participant CLI as "CLI客户端"
participant DEV as "DeviceAuthService"
participant REDIS as "Redis"
participant TOKEN as "ApiTokenService"
CLI->>DEV : generateDeviceCode()
DEV->>REDIS : 存储DEVICE_CODE_PREFIX与USER_CODE_PREFIX
CLI-->>CLI : 在浏览器打开授权页, 输入userCode
CLI->>DEV : pollToken(deviceCode)
DEV->>REDIS : 读取状态
alt AUTHORIZED
DEV->>TOKEN : rotateToken(userId, 名称, 作用域)
TOKEN-->>DEV : 返回rawToken
DEV->>REDIS : 标记DEVICE_CLAIM_PREFIX并更新DEVICE_CODE_PREFIX
else PENDING/USED
DEV-->>CLI : 返回pending或错误
end
```

图表来源
- [DeviceAuthService.java:51-148](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/device/DeviceAuthService.java#L51-L148)

章节来源
- [DeviceAuthService.java:23-63](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/device/DeviceAuthService.java#L23-L63)
- [DeviceAuthService.java:68-93](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/device/DeviceAuthService.java#L68-L93)
- [DeviceAuthService.java:99-148](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/device/DeviceAuthService.java#L99-L148)

### 类型与数据模型
- 前端类型
  - ChangePasswordRequest：当前密码、新密码
  - MergeInitiateRequest/MergeVerifyRequest/MergeConfirmRequest：合并相关请求体
  - User：认证状态返回的用户信息（含平台角色）
- 后端DTO
  - UpdateProfileRequest：显示名称（可选）
  - UserProfileResponse：显示名称、头像、邮箱、待审变更、字段策略

章节来源
- [types.ts:59-72](file://web/src/api/types.ts#L59-L72)
- [types.ts:80-98](file://web/src/api/types.ts#L80-L98)
- [types.ts:3-10](file://web/src/api/types.ts#L3-L10)
- [UpdateProfileRequest.java:20-33](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/UpdateProfileRequest.java#L20-L33)
- [UserProfileResponse.java:17-23](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/UserProfileResponse.java#L17-L23)

## 依赖分析
- 控制器到服务：UserProfileController依赖UserProfileService；AccountMergeController依赖AccountMergeService
- 服务到仓储：UserProfileService与AccountMergeService分别依赖对应的仓储接口
- 实体：AccountMergeRequest为JPA实体，承载合并请求状态与元数据
- 前端到后端：use-auth.ts与use-account-merge.ts分别驱动认证状态与合并流程

```mermaid
graph LR
CTRL_PROFILE["UserProfileController"] --> SVC_PROFILE["UserProfileService"]
CTRL_MERGE["AccountMergeController"] --> SVC_MERGE["AccountMergeService"]
SVC_MERGE --> ENTITY_MERGE["AccountMergeRequest"]
FE_AUTH["use-auth.ts"] --> CTRL_PROFILE
FE_MERGE["use-account-merge.ts"] --> CTRL_MERGE
```

图表来源
- [UserProfileController.java:57-69](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/UserProfileController.java#L57-L69)
- [AccountMergeController.java:30-33](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AccountMergeController.java#L30-L33)
- [AccountMergeService.java:59-77](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeService.java#L59-L77)
- [AccountMergeRequest.java:13-78](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeRequest.java#L13-L78)
- [use-auth.ts:11-34](file://web/src/features/auth/use-auth.ts#L11-L34)
- [use-account-merge.ts:5-25](file://web/src/features/auth/use-account-merge.ts#L5-L25)

章节来源
- [UserProfileController.java:57-69](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/UserProfileController.java#L57-L69)
- [AccountMergeController.java:30-33](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AccountMergeController.java#L30-L33)
- [AccountMergeService.java:59-77](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeService.java#L59-L77)
- [AccountMergeRequest.java:13-78](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeRequest.java#L13-L78)
- [use-auth.ts:11-34](file://web/src/features/auth/use-auth.ts#L11-L34)
- [use-account-merge.ts:5-25](file://web/src/features/auth/use-account-merge.ts#L5-L25)

## 性能考虑
- 前端轮询：认证状态查询默认每60秒轮询一次，窗口焦点与网络重连自动刷新，避免频繁请求
- 会话刷新：资料更新成功后仅在必要时刷新会话主体，减少不必要的会话重建
- 合并事务：合并流程在单事务中完成，减少中间状态不一致风险
- 审核分流：通过字段策略与审核配置，将高风险变更隔离至人工审核，降低系统负载

## 故障排除指南
- 认证失败
  - 症状：返回未认证错误
  - 处理：检查是否携带有效会话或令牌；确认前端已正确初始化认证查询
- 密码修改失败
  - 症状：401未授权
  - 处理：确认当前密码正确；修改成功后需重新登录以刷新会话
- 资料更新失败
  - 症状：参数校验错误或审核拒绝
  - 处理：检查显示名称长度与字符集；关注待审变更状态与审核原因
- 账户合并异常
  - 症状：请求不存在、非PENDING状态、验证码过期/无效、同账号合并、次级账号非激活
  - 处理：按错误提示修正；确认验证码在有效期内且与请求匹配；确保主/次级账号均处于激活状态
- 设备授权异常
  - 症状：设备码无效、用户码过期、已被使用
  - 处理：重新生成设备码；确保用户码与设备码映射正确；避免重复兑换

章节来源
- [UserProfileController.java:237-241](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/UserProfileController.java#L237-L241)
- [UserProfileService.java:77-84](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserProfileService.java#L77-L84)
- [AccountMergeService.java:112-132](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeService.java#L112-L132)
- [AccountMergeService.java:134-167](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeService.java#L134-L167)
- [DeviceAuthService.java:106-111](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/device/DeviceAuthService.java#L106-L111)

## 结论
本用户管理API以清晰的分层设计实现了资料管理、密码修改、会话管理与账户合并等核心功能。通过字段策略与审核配置，系统在开放性与合规性之间取得平衡；通过设备认证与令牌迁移，满足多终端与自动化场景需求。建议在生产环境中结合监控与审计日志，持续优化审核策略与用户体验。

## 附录
- 权限与角色
  - 所有用户资料接口需要认证；合并接口面向主账号发起
- 管理后台说明
  - 公共管理API支持将用户状态设为ACTIVE/DISABLED；Approve用户即设为ACTIVE；不直接支持PENDING/MERGED状态

章节来源
- [user-management.md:45-62](file://document/i18n/en/docusaurus-plugin-content-docs/current/02-administration/governance/user-management.md#L45-L62)