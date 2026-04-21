# API参考文档

<cite>
**本文引用的文件**
- [AuthController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java)
- [BaseApiController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java)
- [TokenController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java)
- [ClawHubCompatController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/compat/ClawHubCompatController.java)
- [AdminSkillController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillController.java)
- [RateLimit.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java)
- [types.ts](file://web/src/api/types.ts)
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
本文件为SkillHub的完整API参考文档，覆盖以下内容：
- 公共API端点与已认证API接口
- CLI兼容API规范（ClawHub风格）
- RESTful API的HTTP方法、URL模式、请求/响应模式与认证方式
- API版本控制策略、速率限制规则与错误码定义
- OpenAPI规范与TypeScript类型定义
- 使用示例、SDK集成指南与最佳实践
- WebSocket/SSE等实时通信实现要点
- API测试工具、调试技巧与性能监控方法

## 项目结构
后端采用Spring Web MVC控制器分层设计，按功能域划分模块：
- 认证与会话：AuthController、TokenController
- 兼容层（CLI/旧客户端）：ClawHubCompatController
- 管理端：AdminSkillController
- 基础设施：BaseApiController（统一响应工厂）、RateLimit注解（速率限制）

```mermaid
graph TB
subgraph "后端API层"
AC["AuthController<br/>/api/v1/auth"]
TC["TokenController<br/>/api/v1/tokens"]
CC["ClawHubCompatController<br/>/api/v1/* (兼容)"]
ASC["AdminSkillController<br/>/api/v1/admin/skills"]
BA["BaseApiController<br/>统一响应"]
RL["RateLimit 注解<br/>@RateLimit"]
end
AC --> BA
TC --> BA
CC --> RL
ASC --> BA
```

图表来源
- [AuthController.java:49-200](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L49-L200)
- [TokenController.java:25-109](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java#L25-L109)
- [ClawHubCompatController.java:37-180](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/compat/ClawHubCompatController.java#L37-L180)
- [AdminSkillController.java:24-81](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillController.java#L24-L81)
- [BaseApiController.java:9-21](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java#L9-L21)
- [RateLimit.java:11-19](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java#L11-L19)

章节来源
- [AuthController.java:49-200](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L49-L200)
- [TokenController.java:25-109](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java#L25-L109)
- [ClawHubCompatController.java:37-180](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/compat/ClawHubCompatController.java#L37-L180)
- [AdminSkillController.java:24-81](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillController.java#L24-L81)
- [BaseApiController.java:9-21](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java#L9-L21)
- [RateLimit.java:11-19](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java#L11-L19)

## 核心组件
- 统一响应工厂与基础控制器
  - BaseApiController封装了ApiResponseFactory的调用，简化控制器中“成功”响应的构造。
- 认证与令牌管理
  - AuthController：提供“当前用户信息”“认证方法列表”“直接登录”“会话重建”等端点。
  - TokenController：提供自服务API令牌的创建、查询、吊销与过期更新。
- CLI兼容层
  - ClawHubCompatController：暴露/search、/resolve、/download、/skills、/stars、/publish、/whoami等旧式路由与负载形态。
- 管理端
  - AdminSkillController：平台级治理操作（隐藏/取消隐藏技能、版本下架）。

章节来源
- [BaseApiController.java:9-21](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java#L9-L21)
- [AuthController.java:49-200](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L49-L200)
- [TokenController.java:25-109](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java#L25-L109)
- [ClawHubCompatController.java:37-180](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/compat/ClawHubCompatController.java#L37-L180)
- [AdminSkillController.java:24-81](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillController.java#L24-L81)

## 架构总览
SkillHub后端以REST控制器为核心，通过统一响应工厂与速率限制注解实现一致的API体验；前端通过TypeScript类型定义对接后端契约。

```mermaid
sequenceDiagram
participant C as "客户端"
participant A as "AuthController"
participant T as "TokenController"
participant X as "ClawHubCompatController"
participant AD as "AdminSkillController"
C->>A : GET /api/v1/auth/me
A-->>C : 200 响应(当前用户)
C->>T : POST /api/v1/tokens
T-->>C : 201 创建的令牌
C->>X : GET /api/v1/search?q=...
X-->>C : 302 重定向到下载/或返回兼容结果
C->>AD : POST /api/v1/admin/skills/{id}/hide
AD-->>C : 200 更新成功
```

图表来源
- [AuthController.java:82-115](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L82-L115)
- [TokenController.java:38-62](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java#L38-L62)
- [ClawHubCompatController.java:46-54](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/compat/ClawHubCompatController.java#L46-L54)
- [AdminSkillController.java:35-49](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillController.java#L35-L49)

## 详细组件分析

### 认证与会话 API
- 版本与前缀
  - 路径前缀：/api/v1/auth
- 端点清单
  - GET /api/v1/auth/me
    - 功能：返回当前认证用户信息，并在角色或资料变化时刷新会话。
    - 认证：需要已认证的会话。
    - 响应：包含用户标识、显示名、头像、平台角色等。
  - GET /api/v1/auth/providers
    - 功能：列出浏览器可用的OAuth提供方。
    - 查询参数：returnTo（可选）。
  - GET /api/v1/auth/methods
    - 功能：列出所有认证方式（含直连与OAuth）。
    - 查询参数：returnTo（可选）。
  - POST /api/v1/auth/session/bootstrap
    - 功能：从上游身份断言重建会话（受信任前端/Gateway）。
    - 速率限制：分类“auth-session-bootstrap”，窗口60秒。
  - POST /api/v1/auth/direct/login
    - 功能：执行直连登录并建立会话。
    - 速率限制：分类“auth-direct-login”，窗口60秒。
    - 安全：失败次数按用户名+客户端IP进行节流。

```mermaid
sequenceDiagram
participant U as "用户代理"
participant AC as "AuthController"
participant RL as "RateLimit(注解)"
participant AF as "AuthFailureThrottleService"
U->>AC : POST /api/v1/auth/direct/login
AC->>RL : 检查分类"direct : {provider}"配额
AC->>AF : 校验失败阈值(用户名+IP)
AF-->>AC : 允许/拒绝
AC-->>U : 200 成功或401 失败
```

图表来源
- [AuthController.java:157-183](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L157-L183)
- [RateLimit.java:11-19](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java#L11-L19)

章节来源
- [AuthController.java:82-115](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L82-L115)
- [AuthController.java:121-135](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L121-L135)
- [AuthController.java:143-151](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L143-L151)
- [AuthController.java:157-183](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L157-L183)

### API令牌管理 API
- 版本与前缀
  - 路径前缀：/api/v1/tokens
- 端点清单
  - POST /api/v1/tokens
    - 功能：创建API令牌（支持自定义作用域JSON、过期时间）。
    - 默认作用域：若未提供则回退为[skill:read,skill:publish]。
  - GET /api/v1/tokens?page=&size=
    - 功能：分页列出有效令牌。
  - DELETE /api/v1/tokens/{id}
    - 功能：吊销指定令牌。
  - PUT /api/v1/tokens/{id}/expiration
    - 功能：更新令牌过期时间。

```mermaid
flowchart TD
Start(["创建令牌"]) --> ParseScopes["解析scopes JSON"]
ParseScopes --> ScopesProvided{"是否提供scopes?"}
ScopesProvided --> |否| UseDefault["使用默认作用域"]
ScopesProvided --> |是| ValidateJson["校验JSON有效性"]
ValidateJson --> |失败| UseDefault
ValidateJson --> |成功| UseProvided["使用提供的作用域"]
UseDefault --> Rotate["生成新令牌(含前缀/过期)"]
UseProvided --> Rotate
Rotate --> Return["返回令牌明文与元数据"]
```

图表来源
- [TokenController.java:38-62](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java#L38-L62)

章节来源
- [TokenController.java:38-103](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java#L38-L103)

### CLI兼容 API（ClawHub风格）
- 版本与前缀
  - 路径前缀：/api/v1
- 速率限制
  - 所有端点均标注@RateLimit(category=...)，默认窗口60秒。
- 端点清单
  - GET /api/v1/search
    - 查询参数：q、page、limit、userId、userNsRoles。
  - GET /api/v1/resolve
    - 支持按slug或路径解析，带version/hash。
  - GET /api/v1/download
    - 返回302重定向至实际下载地址。
  - GET /api/v1/skills
    - 列表：page、limit、sort、userId、userNsRoles。
  - GET /api/v1/skills/{canonicalSlug}
    - 获取技能详情。
  - DELETE /api/v1/skills/{canonicalSlug}
    - 删除技能（需认证）。
  - POST /api/v1/skills/{canonicalSlug}/undelete
    - 恢复删除（需认证）。
  - POST /api/v1/stars/{canonicalSlug}
    - 加星标（需认证）。
  - DELETE /api/v1/stars/{canonicalSlug}
    - 取消星标（需认证）。
  - POST /api/v1/skills
    - 发布技能（multipart，payload与files）。
  - POST /api/v1/publish
    - 发布（multipart，file与namespace）。
  - GET /api/v1/whoami
    - 当前用户信息（需认证）。

```mermaid
sequenceDiagram
participant C as "兼容客户端"
participant CC as "ClawHubCompatController"
participant RL as "RateLimit(注解)"
C->>CC : GET /api/v1/search?q=...
CC->>RL : 检查分类"search"配额
RL-->>CC : 允许
CC-->>C : 302 或 结果
```

图表来源
- [ClawHubCompatController.java:46-54](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/compat/ClawHubCompatController.java#L46-L54)
- [RateLimit.java:11-19](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java#L11-L19)

章节来源
- [ClawHubCompatController.java:46-172](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/compat/ClawHubCompatController.java#L46-L172)

### 管理员技能治理 API
- 版本与前缀
  - 路径前缀：/api/v1/admin/skills
- 端点清单
  - POST /api/v1/admin/skills/{skillId}/hide
    - 需SUPER_ADMIN角色。
  - POST /api/v1/admin/skills/{skillId}/unhide
    - 需SUPER_ADMIN角色。
  - POST /api/v1/admin/skills/versions/{versionId}/yank
    - 需SKILL_ADMIN或SUPER_ADMIN角色。

章节来源
- [AdminSkillController.java:35-79](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillController.java#L35-L79)

## 依赖分析
- 控制器与基础设施
  - 所有业务控制器继承BaseApiController，统一使用ApiResponseFactory构造响应。
- 速率限制
  - RateLimit注解用于声明每端点的配额与窗口；兼容控制器广泛使用该注解。
- 类型定义
  - 前端web/src/api/types.ts导出与后端响应模型对应的TypeScript类型，便于强类型消费。

```mermaid
classDiagram
class BaseApiController {
+ok(messageCode, data, args)
}
class AuthController
class TokenController
class ClawHubCompatController
class AdminSkillController
AuthController --|> BaseApiController
TokenController --|> BaseApiController
AdminSkillController --|> BaseApiController
```

图表来源
- [BaseApiController.java:9-21](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java#L9-L21)
- [AuthController.java:50](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L50)
- [TokenController.java:27](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java#L27)
- [AdminSkillController.java:25](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillController.java#L25)

章节来源
- [BaseApiController.java:9-21](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java#L9-L21)
- [AuthController.java:50](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L50)
- [TokenController.java:27](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java#L27)
- [AdminSkillController.java:25](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillController.java#L25)

## 性能考虑
- 速率限制
  - 通过@RateLimit在方法级别声明配额与窗口（默认60秒），避免滥用与DDoS。
  - 兼容端点与认证端点均应用该策略。
- 会话一致性
  - /api/v1/auth/me在检测到角色或资料变更时会刷新会话，确保权限与UI状态一致。
- 下载重定向
  - 兼容下载端点返回302重定向，由对象存储或CDN承载，降低应用服务器压力。
- 分页与默认参数
  - 列表类端点提供page/size等分页参数，建议客户端合理设置大小以平衡网络与内存占用。

章节来源
- [RateLimit.java:11-19](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java#L11-L19)
- [AuthController.java:99-114](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L99-L114)
- [ClawHubCompatController.java:75-87](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/compat/ClawHubCompatController.java#L75-L87)

## 故障排查指南
- 认证相关
  - 未认证访问受保护端点将触发未授权异常；请确认携带有效会话或令牌。
  - 直连登录失败可能触发失败节流，检查用户名/IP与速率限制配置。
- 令牌管理
  - 创建令牌时若scopes JSON无效，将回退到默认作用域；请检查输入格式。
  - 吊销/更新过期时需确保令牌属于当前用户。
- 兼容端点
  - 下载端点返回302，请确认重定向目标可达；必要时检查对象存储配置。
- 日志与审计
  - 平台侧可结合审计日志定位问题；管理员端点记录操作来源与UA/IP。

章节来源
- [AuthController.java:86-93](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L86-L93)
- [AuthController.java:162-178](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L162-L178)
- [TokenController.java:42-51](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java#L42-L51)
- [ClawHubCompatController.java:174-178](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/compat/ClawHubCompatController.java#L174-L178)

## 结论
本API参考文档梳理了SkillHub的核心REST接口、速率限制策略与CLI兼容层，提供了统一的响应与类型定义支撑。建议在生产环境中：
- 明确各端点的速率限制与配额，结合监控告警优化阈值。
- 使用API令牌进行自动化集成，严格限定作用域。
- 对兼容端点进行缓存与CDN加速，提升下载性能。
- 在前端通过TypeScript类型定义与OpenAPI契约进行强约束。

## 附录

### API版本控制策略
- 版本前缀：/api/v1
- 设计原则：向后兼容优先；新增端点采用新路径；不破坏既有行为。

章节来源
- [AuthController.java:49](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L49)
- [TokenController.java:26](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java#L26)
- [ClawHubCompatController.java:37](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/compat/ClawHubCompatController.java#L37)
- [AdminSkillController.java:24](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSkillController.java#L24)

### 速率限制规则
- 注解：@RateLimit
  - 属性：category（分类）、authenticated（认证用户配额）、anonymous（匿名配额）、windowSeconds（窗口秒数，默认60）。
- 应用范围：认证端点与兼容端点广泛使用该注解。

章节来源
- [RateLimit.java:11-19](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java#L11-L19)
- [AuthController.java:144](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L144)
- [AuthController.java:158](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L158)
- [ClawHubCompatController.java:46-172](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/compat/ClawHubCompatController.java#L46-L172)

### 错误码定义
- 未授权
  - 触发条件：访问受保护端点但未认证。
  - 行为：抛出未授权异常，提示需要认证。
- 登录失败节流
  - 触发条件：直连登录失败且达到失败阈值。
  - 行为：记录失败并拒绝后续请求直至重置。

章节来源
- [AuthController.java:86-93](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L86-L93)
- [AuthController.java:172-178](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L172-L178)

### OpenAPI规范与TypeScript类型
- OpenAPI
  - 后端控制器定义了明确的HTTP方法、路径与参数；前端通过schema.d.ts与types.ts映射响应模型。
- TypeScript类型
  - web/src/api/types.ts导出与后端响应模型对应的TypeScript类型，便于在前端进行强类型消费与IDE提示。

章节来源
- [types.ts:1-455](file://web/src/api/types.ts#L1-L455)

### 使用示例与SDK集成
- SDK建议
  - 基于OpenAPI契约生成客户端SDK，统一处理认证头、错误码与分页。
- 最佳实践
  - 使用API令牌进行自动化任务；限制令牌作用域；定期轮换与吊销。
  - 对列表类请求设置合理的page/size；对搜索类请求启用缓存。
  - 兼容端点尽量走CDN重定向，减少应用服务器负载。

### WebSocket/SSE与实时通信
- 当前后端未在上述控制器中发现WebSocket/SSE端点；如需实时通知，建议：
  - 前端通过轮询或SSE订阅后端通知服务（如存在）。
  - 若未来引入WebSocket，建议基于Spring WebSocket或Server-Sent Events实现。

### API测试工具与调试技巧
- 测试工具
  - 使用curl或Postman对各端点进行手动验证；对速率限制场景模拟并发请求。
- 调试技巧
  - 关注302重定向与对象存储签名URL；检查UA/IP记录与审计日志。
  - 对令牌创建失败场景，重点检查scopes JSON格式与默认回退逻辑。