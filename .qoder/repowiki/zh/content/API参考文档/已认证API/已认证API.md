# 已认证API

<cite>
**本文引用的文件**
- [web/src/api/client.ts](file://web/src/api/client.ts)
- [web/src/api/types.ts](file://web/src/api/types.ts)
- [web/src/api/generated/schema.d.ts](file://web/src/api/generated/schema.d.ts)
- [server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java)
- [server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java)
- [server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java)
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java)
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/PromotionController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/PromotionController.java)
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java)
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java)
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java)
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimiter.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimiter.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与限流](#性能与限流)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：端点清单与规范](#附录端点清单与规范)

## 简介
本文件面向SkillHub的“已认证API”，系统性梳理需要登录态或API Token授权的后端接口，覆盖用户管理、技能发布、命名空间操作、治理审核（评审、推广、举报）等能力。内容包括：
- 认证方式与安全要求：Bearer Token与API Token的使用、CSRF策略、跨域与会话安全
- 端点规范：请求方法、路径、参数、权限与返回值
- 请求/响应示例与错误处理
- 速率限制、配额与安全最佳实践
- 不同编程语言的SDK与集成建议

## 项目结构
前端通过OpenAPI生成的类型与客户端封装统一调用后端API；后端控制器暴露REST端点，并由安全过滤器链进行认证与授权校验。

```mermaid
graph TB
FE["前端应用<br/>OpenAPI客户端"] --> API["后端API控制器"]
API --> SEC["安全过滤器链<br/>ApiTokenAuthenticationFilter"]
SEC --> POL["路由安全策略<br/>RouteSecurityPolicyRegistry"]
API --> CTRL1["评审控制器<br/>ReviewController"]
API --> CTRL2["推广控制器<br/>PromotionController"]
API --> CTRL3["举报控制器<br/>SkillReportController"]
API --> RL["限流拦截器<br/>RateLimitInterceptor"]
```

图表来源
- [web/src/api/client.ts](file://web/src/api/client.ts)
- [server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java)
- [server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java)
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java)
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/PromotionController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/PromotionController.java)
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java)
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java)

章节来源
- [web/src/api/client.ts](file://web/src/api/client.ts)
- [web/src/api/types.ts](file://web/src/api/types.ts)
- [web/src/api/generated/schema.d.ts](file://web/src/api/generated/schema.d.ts)

## 核心组件
- 前端OpenAPI客户端：统一构建请求头、处理CSRF、解包服务端响应体
- 后端安全过滤器：识别Authorization头中的Bearer Token，解析用户与角色/作用域，注入Spring Security上下文
- 路由安全策略：定义API Token可访问的端点及所需scope
- 控制器层：实现治理、命名空间、令牌等业务端点
- 限流拦截器：基于注解的速率限制，区分已认证与匿名用户

章节来源
- [web/src/api/client.ts](file://web/src/api/client.ts)
- [server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java)
- [server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java)
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java)

## 架构总览
认证与授权流程概览：

```mermaid
sequenceDiagram
participant C as "客户端"
participant F as "ApiTokenAuthenticationFilter"
participant R as "RouteSecurityPolicyRegistry"
participant CTRL as "业务控制器"
participant RL as "RateLimitInterceptor"
C->>F : "携带Authorization : Bearer <token>"
F->>F : "校验token有效性与生命周期"
F->>R : "投影用户角色与scope"
R-->>F : "允许/拒绝访问"
F->>CTRL : "放行到控制器"
CTRL->>RL : "检查速率限制"
RL-->>CTRL : "通过/429"
CTRL-->>C : "返回业务响应"
```

图表来源
- [server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java)
- [server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java)
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java)

## 详细组件分析

### 认证与授权
- Bearer Token认证
  - 过滤器从Authorization头提取Bearer token，校验哈希与有效期，成功则将用户角色与token scope投影为Spring Security权限
  - 对于API Token，CSRF保护被忽略（见策略）
- API Token作用域
  - 路由策略定义了各端点所需的最小scope，如“token:manage”、“skill:publish”等
- CSRF策略
  - 浏览器场景下默认启用CSRF；当存在Bearer Token时忽略CSRF
  - 前端在首次获取认证提供商时自动拉取CSRF令牌并设置请求头

章节来源
- [server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java)
- [server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java)
- [web/src/api/client.ts](file://web/src/api/client.ts)

### 治理审核（评审、推广、举报）

#### 评审任务（Review）
- 提交评审
  - 方法：POST
  - 路径：/api/v1/reviews 或 /api/web/reviews
  - 权限：已认证用户
  - 请求体：ReviewTaskRequest（含skillVersionId等）
  - 返回：ReviewTaskResponse
- 审批/驳回
  - 方法：POST /api*/reviews/{id}/approve | /reject
  - 权限：具备相应治理权限的用户
  - 可选请求体：ReviewActionRequest（含comment）
- 撤回
  - 方法：POST /api*/reviews/{id}/withdraw
  - 权限：任务提交者或有权限者
- 查询列表/详情
  - GET /api*/reviews?status&page&size&sortDirection
  - GET /api*/reviews/pending
  - GET /api*/reviews/my-submissions
  - GET /api*/reviews/{id}
  - GET /api*/reviews/{id}/skill-detail
- 文件预览/下载
  - GET /api*/reviews/{id}/file?path=...
  - GET /api*/reviews/{id}/download

章节来源
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java)

#### 推广任务（Promotion）
- 提交推广
  - 方法：POST /api*/promotions
  - 请求体：PromotionRequestDto（含sourceSkillId、sourceVersionId、targetNamespaceId）
- 审批/驳回
  - 方法：POST /api*/promotions/{id}/approve | /reject
  - 可选请求体：PromotionActionRequest（含comment）
- 查询列表/详情
  - GET /api*/promotions?status&page&size
  - GET /api*/promotions/pending
  - GET /api*/promotions/{id}

章节来源
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/PromotionController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/PromotionController.java)

#### 投举报（Report）
- 提交举报
  - 方法：POST /api*/skills/{namespace}/{slug}/reports
  - 请求体：SkillReportSubmitRequest（含reason、details）
  - 返回：SkillReportMutationResponse（含reportId与状态）

章节来源
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java)

### 命名空间与令牌

#### 命名空间
- 创建命名空间
  - 方法：POST /api/v1/namespaces
  - 权限：已认证用户
  - 请求体：CreateNamespaceRequest（slug、displayName、description）
- 列表/详情/冻结/解冻/归档/恢复
  - GET /api*/namespaces 或 /{slug}
  - POST /api*/namespaces/{slug}/freeze | unfreeze | archive | restore
- 成员管理
  - GET /api*/namespaces/{slug}/members
  - POST /api*/namespaces/{slug}/members
  - PUT /api*/namespaces/{slug}/members/{userId}/role
  - DELETE /api*/namespaces/{slug}/members/{userId}

章节来源
- [web/src/api/client.ts](file://web/src/api/client.ts)
- [web/src/api/types.ts](file://web/src/api/types.ts)

#### API Token
- 列表
  - 方法：GET /api/v1/tokens?page&size
- 创建
  - 方法：POST /api/v1/tokens
  - 请求体：CreateTokenRequest（name、scopes、expiresAt）
  - 返回：CreateTokenResponse（含token明文一次性展示）
- 更新过期时间
  - 方法：PUT /api/v1/tokens/{id}/expiration
- 删除
  - 方法：DELETE /api/v1/tokens/{id}

章节来源
- [web/src/api/client.ts](file://web/src/api/client.ts)
- [web/src/api/types.ts](file://web/src/api/types.ts)

### 用户与会话
- 获取当前用户
  - 方法：GET /api/v1/auth/me
- 获取认证方式/提供商
  - 方法：GET /api/v1/auth/methods?returnTo 或 /providers?returnTo
- 登录/注册/改密/重置密码
  - 方法：POST /api/v1/auth/local/login | register | change-password | password-reset/request | password-reset/confirm
- 会话引导/直接登录
  - POST /api/v1/auth/session/bootstrap | /direct/login
- 登出
  - POST /api/v1/auth/logout

章节来源
- [web/src/api/client.ts](file://web/src/api/client.ts)

## 依赖关系分析

```mermaid
classDiagram
class ApiTokenAuthenticationFilter {
+doFilterInternal()
}
class RouteSecurityPolicyRegistry {
+authorizeApiToken()
+shouldIgnoreCsrf()
}
class ReviewController
class PromotionController
class SkillReportController
class RateLimitInterceptor
ApiTokenAuthenticationFilter --> RouteSecurityPolicyRegistry : "查询路由策略"
ReviewController --> RateLimitInterceptor : "受限流注解约束"
PromotionController --> RateLimitInterceptor : "受限流注解约束"
SkillReportController --> RateLimitInterceptor : "受限流注解约束"
```

图表来源
- [server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java)
- [server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java)
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java)
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/PromotionController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/PromotionController.java)
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java)
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java)

## 性能与限流
- 速率限制注解
  - 在控制器方法上使用@RateLimit声明分类、已认证/匿名配额与窗口秒数
- 限流实现
  - 基于用户ID或匿名身份键进行配额控制，超过阈值返回429并记录指标
- 匿名下载
  - 针对下载类资源可能采用独立的身份解析策略以平衡安全与性能

章节来源
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java)
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimiter.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimiter.java)
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java)

## 故障排查指南
- 401 未认证
  - Bearer Token缺失或无效；确认Authorization头格式为“Bearer <token>”
- 403 禁止访问
  - API Token缺少必要scope；检查所需scope（如“token:manage”、“skill:publish”）
  - 或浏览器场景下CSRF问题；确保携带XSRF-TOKEN或使用已认证会话
- 429 速率超限
  - 触达@RateLimit配置的配额；降低请求频率或申请更高配额
- 400 参数错误
  - 请求体字段不合法或路径参数缺失；核对OpenAPI schema与请求体
- 5xx 服务器错误
  - 检查后端日志与指标，关注限流触发与异常堆栈

章节来源
- [server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java)
- [server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java)
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java)

## 结论
SkillHub的已认证API围绕“Bearer Token + API Token Scope”的双轨认证体系构建，结合路由安全策略与限流拦截器，既满足治理工作流的精细化权限控制，也兼顾性能与安全。前端通过OpenAPI客户端统一封装，便于多语言集成与一致性维护。

## 附录：端点清单与规范

### 通用约定
- 认证方式
  - Bearer Token：Authorization: Bearer <token>
  - API Token：需具备对应scope，部分端点支持API Token访问
- CSRF
  - 浏览器场景默认启用；携带Bearer Token时忽略CSRF
- 语言与环境
  - Accept-Language按客户端语言设置
- 响应体
  - 统一包装为包含code/msg/data的结构；非200或code!=0视为错误

章节来源
- [web/src/api/client.ts](file://web/src/api/client.ts)
- [web/src/api/generated/schema.d.ts](file://web/src/api/generated/schema.d.ts)

### 治理审核（Review）
- 提交评审
  - 方法：POST /api/v1/reviews 或 /api/web/reviews
  - 权限：authenticated
  - 请求体：ReviewTaskRequest
  - 返回：ReviewTaskResponse
- 审批/驳回
  - 方法：POST /api*/reviews/{id}/approve | /reject
  - 权限：治理权限用户
  - 请求体：ReviewActionRequest（可选comment）
- 撤回
  - 方法：POST /api*/reviews/{id}/withdraw
- 查询
  - GET /api*/reviews?status&page&size&sortDirection
  - GET /api*/reviews/pending
  - GET /api*/reviews/my-submissions
  - GET /api*/reviews/{id}
  - GET /api*/reviews/{id}/skill-detail
- 文件与下载
  - GET /api*/reviews/{id}/file?path=...
  - GET /api*/reviews/{id}/download

章节来源
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/ReviewController.java)

### 治理审核（Promotion）
- 提交推广
  - 方法：POST /api*/promotions
  - 权限：authenticated
  - 请求体：PromotionRequestDto
- 审批/驳回
  - 方法：POST /api*/promotions/{id}/approve | /reject
  - 权限：promotion管理员
  - 请求体：PromotionActionRequest（可选comment）
- 查询
  - GET /api*/promotions?status&page&size
  - GET /api*/promotions/pending
  - GET /api*/promotions/{id}

章节来源
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/PromotionController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/PromotionController.java)

### 投举报（Report）
- 提交举报
  - 方法：POST /api*/skills/{namespace}/{slug}/reports
  - 权限：authenticated
  - 请求体：SkillReportSubmitRequest
  - 返回：SkillReportMutationResponse

章节来源
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java)

### 命名空间
- 创建
  - 方法：POST /api/v1/namespaces
  - 权限：authenticated
  - 请求体：CreateNamespaceRequest
- 查询/更新/冻结/解冻/归档/恢复
  - GET /api*/namespaces 或 /{slug}
  - POST /api*/namespaces/{slug}/freeze | unfreeze | archive | restore
- 成员管理
  - GET /api*/namespaces/{slug}/members
  - POST /api*/namespaces/{slug}/members
  - PUT /api*/namespaces/{slug}/members/{userId}/role
  - DELETE /api*/namespaces/{slug}/members/{userId}

章节来源
- [web/src/api/client.ts](file://web/src/api/client.ts)
- [web/src/api/types.ts](file://web/src/api/types.ts)

### API Token
- 列表
  - 方法：GET /api/v1/tokens?page&size
  - 权限：token:manage scope
- 创建
  - 方法：POST /api/v1/tokens
  - 权限：token:manage scope
  - 请求体：CreateTokenRequest
  - 返回：CreateTokenResponse（包含一次性展示的明文token）
- 更新过期
  - 方法：PUT /api/v1/tokens/{id}/expiration
  - 权限：token:manage scope
- 删除
  - 方法：DELETE /api/v1/tokens/{id}
  - 权限：token:manage scope

章节来源
- [web/src/api/client.ts](file://web/src/api/client.ts)
- [web/src/api/types.ts](file://web/src/api/types.ts)

### 用户与会话
- 获取当前用户
  - 方法：GET /api/v1/auth/me
- 获取认证方式/提供商
  - 方法：GET /api/v1/auth/methods?returnTo 或 /providers?returnTo
- 登录/注册/改密/重置密码
  - 方法：POST /api/v1/auth/local/login | register | change-password | password-reset/request | password-reset/confirm
- 会话引导/直接登录
  - POST /api/v1/auth/session/bootstrap | /direct/login
- 登出
  - POST /api/v1/auth/logout

章节来源
- [web/src/api/client.ts](file://web/src/api/client.ts)

### API Token作用域与路由策略要点
- 允许范围
  - /api/v1/health、/api/v1/auth/providers、/api/v1/auth/me、/api/v1/auth/device/**、/.well-known/**、/actuator/**、/v3/api-docs/**、/swagger-ui/**
- 需要特定scope
  - /api/v1/tokens、/api/v1/tokens/** → token:manage
  - /api/v1/skills、/api/v1/skills/** → skill:publish
  - /api/v1/skills/*/publish、/api/web/skills/*/publish、/api/v1/publish → skill:publish
  - /api/v1/skills/id/*、/api/v1/skills/*/*（删除）→ skill:delete
- CSRF忽略
  - 当Authorization头为Bearer时忽略CSRF

章节来源
- [server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java)

### 速率限制（RateLimit）
- 注解位置：控制器方法
- 字段
  - category：分类标识
  - authenticated：已认证用户配额
  - anonymous：匿名用户配额
  - windowSeconds：统计窗口（秒）
- 行为
  - 超限返回429，记录指标

章节来源
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java)
- [server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java)