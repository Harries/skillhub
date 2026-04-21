# 公共API

<cite>
**本文引用的文件**   
- [HealthController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/HealthController.java)
- [SkillSearchController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillSearchController.java)
- [SkillSearchAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillSearchAppService.java)
- [SkillSearchDocument.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java)
- [SearchResult.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchResult.java)
- [RateLimit.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java)
- [RateLimitInterceptor.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java)
- [WebMvcRateLimitConfig.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/WebMvcRateLimitConfig.java)
- [ApiResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponse.java)
- [MessageResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/MessageResponse.java)
- [BaseApiController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java)
- [public.md（英文）](file://document/i18n/en/docusaurus-plugin-content-docs/current/04-developer/api/public.md)
- [public.md（中文）](file://document/docs/04-developer/api/public.md)
- [client.ts](file://web/src/api/client.ts)
- [schema.d.ts](file://web/src/api/generated/schema.d.ts)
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
10. [附录：端点清单与示例](#附录端点清单与示例)

## 简介
本文件面向使用 SkillHub 的开发者与集成方，系统性梳理“无需认证即可访问”的公共 API。内容覆盖：
- 可公开访问的端点清单与请求/响应规范
- 请求参数、查询参数、路径参数与返回体字段
- 成功与失败场景的典型示例
- API 版本控制策略、CORS 与跨域访问规则
- 使用限制、缓存策略与性能考量
- curl 与 JavaScript 调用示例

## 项目结构
公共 API 主要由后端 Spring 控制器与应用服务层组成，并通过统一响应包装与拦截器进行限流与错误处理；前端通过 OpenAPI 客户端封装统一的请求与响应解包。

```mermaid
graph TB
subgraph "后端"
HC["HealthController<br/>/api/v1/health"]
SSC["SkillSearchController<br/>/api/web/skills"]
SSA["SkillSearchAppService"]
SQS["SearchQueryService<br/>SearchResult"]
DOC["SkillSearchDocument"]
end
subgraph "前端"
FE["OpenAPI 客户端 client.ts"]
SCHEMA["schema.d.ts<br/>路径与类型定义"]
end
FE --> HC
FE --> SSC
SSC --> SSA
SSA --> SQS
SQS --> DOC
FE --> SCHEMA
```

图表来源
- [HealthController.java:1-26](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/HealthController.java#L1-L26)
- [SkillSearchController.java:1-56](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillSearchController.java#L1-L56)
- [SkillSearchAppService.java:1-231](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillSearchAppService.java#L1-L231)
- [SearchResult.java:1-13](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchResult.java#L1-L13)
- [SkillSearchDocument.java:1-18](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java#L1-L18)
- [client.ts:1-120](file://web/src/api/client.ts#L1-L120)
- [schema.d.ts:2695-2710](file://web/src/api/generated/schema.d.ts#L2695-L2710)

章节来源
- [HealthController.java:1-26](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/HealthController.java#L1-L26)
- [SkillSearchController.java:1-56](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillSearchController.java#L1-L56)
- [SkillSearchAppService.java:1-231](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillSearchAppService.java#L1-L231)
- [SearchResult.java:1-13](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchResult.java#L1-L13)
- [SkillSearchDocument.java:1-18](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java#L1-L18)
- [client.ts:1-120](file://web/src/api/client.ts#L1-L120)
- [schema.d.ts:2695-2710](file://web/src/api/generated/schema.d.ts#L2695-L2710)

## 核心组件
- 统一响应模型：后端以 ApiResponse<T> 包裹响应，包含 code、msg、data、timestamp、requestId 字段，便于前端统一解包与错误处理。
- 健康检查：/api/v1/health 提供最小可用探针。
- 搜索服务：SkillSearchController 将 HTTP 查询参数映射到 SkillSearchAppService，后者基于 SearchQueryService 执行搜索并返回标准化结果。
- 限流与跨域：通过 WebMvc 配置注册拦截器，对 /api/** 应用限流；CSRF/CORS 在安全配置中集中管理。

章节来源
- [ApiResponse.java:1-12](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponse.java#L1-L12)
- [HealthController.java:1-26](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/HealthController.java#L1-L26)
- [SkillSearchController.java:1-56](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillSearchController.java#L1-L56)
- [SkillSearchAppService.java:1-231](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillSearchAppService.java#L1-L231)
- [WebMvcRateLimitConfig.java:1-34](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/WebMvcRateLimitConfig.java#L1-L34)

## 架构总览
公共 API 的典型请求链路如下：

```mermaid
sequenceDiagram
participant C as "客户端"
participant F as "前端 OpenAPI 客户端"
participant I as "限流拦截器"
participant K as "SkillSearchController"
participant S as "SkillSearchAppService"
participant Q as "SearchQueryService"
participant D as "SkillSearchDocument"
C->>F : 发起 GET /api/web/skills?q=...
F->>I : 进入 /api/** 限流拦截
I-->>F : 放行或返回 429
F->>K : 转发请求
K->>S : 调用搜索服务
S->>Q : 构造 SearchQuery 并执行
Q-->>S : 返回 SearchResult(skillIds,total,page,size)
S-->>K : 返回 SearchResponse(items,total,page,size)
K-->>F : ApiResponse<SearchResponse>
F-->>C : 解包 data 后展示
```

图表来源
- [SkillSearchController.java:30-54](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillSearchController.java#L30-L54)
- [SkillSearchAppService.java:63-89](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillSearchAppService.java#L63-L89)
- [SearchResult.java:1-13](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchResult.java#L1-L13)
- [SkillSearchDocument.java:1-18](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java#L1-L18)
- [RateLimitInterceptor.java:60-84](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java#L60-L84)

## 详细组件分析

### 健康检查 /api/v1/health
- 方法与路径：GET /api/v1/health
- 认证要求：无需认证
- 请求参数：无
- 响应体：ApiResponse<MessageResponse>，其中 data.message 为 "UP"
- 状态码：200
- 示例：
  - curl：curl -sS http://host/api/v1/health
  - JavaScript：await fetch('/api/v1/health')

章节来源
- [HealthController.java:21-24](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/HealthController.java#L21-L24)
- [MessageResponse.java:1-6](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/MessageResponse.java#L1-L6)
- [ApiResponse.java:1-12](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponse.java#L1-L12)

### 技能搜索 /api/web/skills
- 方法与路径：GET /api/web/skills
- 认证要求：无需认证
- 查询参数：
  - q：关键词
  - namespace：命名空间过滤
  - label：标签过滤（可多值）
  - sort：排序方式，默认 newest
  - page：页码，默认 0
  - size：每页大小，默认 20
- 响应体：ApiResponse<SkillSearchAppService.SearchResponse>
  - items：技能摘要列表
  - total/page/size：分页元数据
- 状态码：200；异常时由 ApiResponse.msg 描述
- 限流：匿名默认 20 次/分钟（见 RateLimit 注解）

章节来源
- [SkillSearchController.java:30-54](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillSearchController.java#L30-L54)
- [SkillSearchAppService.java:56-61](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillSearchAppService.java#L56-L61)
- [RateLimit.java:13-18](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java#L13-L18)

### 技能详情 /api/v1/skills/{namespace}/{slug}
- 方法与路径：GET /api/v1/skills/{namespace}/{slug}
- 认证要求：无需认证
- 路径参数：
  - namespace：命名空间
  - slug：技能标识
- 响应体：ApiResponse<技能详情对象>（具体字段由后端领域模型决定）
- 状态码：200 或 4xx/5xx（由后端业务逻辑与校验决定）

章节来源
- [schema.d.ts:2631](file://web/src/api/generated/schema.d.ts#L2631)
- [public.md（英文）:21-25](file://document/i18n/en/docusaurus-plugin-content-docs/current/04-developer/api/public.md#L21-L25)

### 版本列表 /api/v1/skills/{namespace}/{slug}/versions
- 方法与路径：GET /api/v1/skills/{namespace}/{slug}/versions
- 认证要求：无需认证
- 响应体：ApiResponse<版本数组>
- 状态码：200

章节来源
- [schema.d.ts:2631](file://web/src/api/generated/schema.d.ts#L2631)
- [public.md（英文）:27-31](file://document/i18n/en/docusaurus-plugin-content-docs/current/04-developer/api/public.md#L27-L31)

### 版本详情 /api/v1/skills/{namespace}/{slug}/versions/{version}
- 方法与路径：GET /api/v1/skills/{namespace}/{slug}/versions/{version}
- 认证要求：无需认证
- 响应体：ApiResponse<版本详情对象>
- 状态码：200

章节来源
- [schema.d.ts:2631](file://web/src/api/generated/schema.d.ts#L2631)
- [public.md（英文）:33-37](file://document/i18n/en/docusaurus-plugin-content-docs/current/04-developer/api/public.md#L33-L37)

### 文件清单 /api/v1/skills/{namespace}/{slug}/versions/{version}/files
- 方法与路径：GET /api/v1/skills/{namespace}/{slug}/versions/{version}/files
- 认证要求：无需认证
- 响应体：ApiResponse<文件列表>
- 状态码：200

章节来源
- [schema.d.ts:2631](file://web/src/api/generated/schema.d.ts#L2631)
- [public.md（英文）:39-43](file://document/i18n/en/docusaurus-plugin-content-docs/current/04-developer/api/public.md#L39-L43)

### 下载技能 /api/v1/skills/{namespace}/{slug}/download 与 /api/v1/skills/{namespace}/{slug}/versions/{version}/download
- 方法与路径：GET /api/v1/skills/{namespace}/{slug}/download 或 /api/v1/skills/{namespace}/{slug}/versions/{version}/download
- 认证要求：无需认证
- 响应体：二进制内容（压缩包/归档文件）
- 状态码：200 或 4xx/5xx
- 限流：匿名默认 20 次/分钟（同搜索）

章节来源
- [schema.d.ts:7615-7662](file://web/src/api/generated/schema.d.ts#L7615-L7662)
- [public.md（英文）:45-50](file://document/i18n/en/docusaurus-plugin-content-docs/current/04-developer/api/public.md#L45-L50)

### 解析版本 /api/v1/skills/{namespace}/{slug}/resolve
- 方法与路径：GET /api/v1/skills/{namespace}/{slug}/resolve
- 认证要求：无需认证
- 查询参数：
  - version：版本号
  - tag：标签
- 响应体：ApiResponse<解析结果>
- 状态码：200

章节来源
- [schema.d.ts:1847-1862](file://web/src/api/generated/schema.d.ts#L1847-L1862)
- [public.md（英文）:52-56](file://document/i18n/en/docusaurus-plugin-content-docs/current/04-developer/api/public.md#L52-L56)

### 命名空间列表 /api/v1/namespaces
- 方法与路径：GET /api/v1/namespaces
- 认证要求：无需认证
- 响应体：ApiResponse<命名空间数组>
- 状态码：200

章节来源
- [schema.d.ts:2631](file://web/src/api/generated/schema.d.ts#L2631)
- [public.md（英文）:58-62](file://document/i18n/en/docusaurus-plugin-content-docs/current/04-developer/api/public.md#L58-L62)

### 命名空间详情 /api/v1/namespaces/{slug}
- 方法与路径：GET /api/v1/namespaces/{slug}
- 认证要求：无需认证
- 响应体：ApiResponse<命名空间详情>
- 状态码：200

章节来源
- [schema.d.ts:2631](file://web/src/api/generated/schema.d.ts#L2631)
- [public.md（英文）:64-68](file://document/i18n/en/docusaurus-plugin-content-docs/current/04-developer/api/public.md#L64-L68)

## 依赖关系分析
- 控制器层：HealthController、SkillSearchController 继承 BaseApiController，统一使用 ApiResponseFactory 生成标准响应。
- 应用服务层：SkillSearchAppService 负责组装搜索结果，依赖 SearchQueryService 与领域仓储。
- 搜索模型：SkillSearchDocument 与 SearchResult 定义了搜索索引与结果集的数据结构。
- 限流与拦截：WebMvcRateLimitConfig 注册拦截器，RateLimitInterceptor 读取 @RateLimit 注解并执行配额检查。

```mermaid
classDiagram
class BaseApiController
class HealthController
class SkillSearchController
class SkillSearchAppService
class SearchQueryService
class SearchResult
class SkillSearchDocument
class RateLimit
class RateLimitInterceptor
class WebMvcRateLimitConfig
HealthController --|> BaseApiController
SkillSearchController --|> BaseApiController
SkillSearchController --> SkillSearchAppService
SkillSearchAppService --> SearchQueryService
SearchQueryService --> SearchResult
SearchResult --> SkillSearchDocument
SkillSearchController ..> RateLimit : "注解"
RateLimitInterceptor ..> RateLimit : "读取配置"
WebMvcRateLimitConfig --> RateLimitInterceptor : "注册拦截器"
```

图表来源
- [BaseApiController.java:1-21](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java#L1-L21)
- [HealthController.java:13-25](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/HealthController.java#L13-L25)
- [SkillSearchController.java:18-28](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillSearchController.java#L18-L28)
- [SkillSearchAppService.java:31-54](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillSearchAppService.java#L31-L54)
- [SearchResult.java:1-13](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchResult.java#L1-L13)
- [SkillSearchDocument.java:1-18](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java#L1-L18)
- [RateLimit.java:13-18](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java#L13-L18)
- [RateLimitInterceptor.java:22-84](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java#L22-L84)
- [WebMvcRateLimitConfig.java:14-34](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/WebMvcRateLimitConfig.java#L14-L34)

章节来源
- [BaseApiController.java:1-21](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java#L1-L21)
- [HealthController.java:13-25](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/HealthController.java#L13-L25)
- [SkillSearchController.java:18-28](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillSearchController.java#L18-L28)
- [SkillSearchAppService.java:31-54](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillSearchAppService.java#L31-L54)
- [SearchResult.java:1-13](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchResult.java#L1-L13)
- [SkillSearchDocument.java:1-18](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java#L1-L18)
- [RateLimit.java:13-18](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java#L13-L18)
- [RateLimitInterceptor.java:22-84](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java#L22-L84)
- [WebMvcRateLimitConfig.java:14-34](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/WebMvcRateLimitConfig.java#L14-L34)

## 性能与限流
- 限流策略
  - 匿名用户：默认 20 次/分钟（可通过 @RateLimit.anonymous 覆盖）
  - 已登录用户：默认 60 次/分钟（可通过 @RateLimit.authenticated 覆盖）
  - 生效范围：/api/** 路径下的所有端点
- 限流实现
  - Redis 滑动窗口（生产环境）
  - 内存滑动窗口（测试环境）
- 异常处理
  - 触达限流阈值时返回 429，响应体为 ApiResponse<null>，msg 指示“超出频率限制”
- 前端建议
  - 对频繁请求进行本地缓存与去抖
  - 对下载类接口设置合理的重试与超时

```mermaid
flowchart TD
Start(["进入 /api/**"]) --> CheckAuth["识别是否已认证"]
CheckAuth --> Limits["按类别与身份选择限流阈值"]
Limits --> Acquire{"尝试获取配额"}
Acquire --> |允许| Proceed["继续处理请求"]
Acquire --> |拒绝| Block["返回 429 并记录指标"]
Proceed --> End(["完成"])
Block --> End
```

图表来源
- [RateLimit.java:13-18](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java#L13-L18)
- [RateLimitInterceptor.java:60-84](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java#L60-L84)
- [WebMvcRateLimitConfig.java:22-26](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/WebMvcRateLimitConfig.java#L22-L26)

章节来源
- [RateLimit.java:13-18](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java#L13-L18)
- [RateLimitInterceptor.java:60-84](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java#L60-L84)
- [WebMvcRateLimitConfig.java:22-26](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/WebMvcRateLimitConfig.java#L22-L26)

## 故障排查指南
- 健康检查失败
  - 现象：/api/v1/health 返回非 200
  - 排查：确认后端进程存活、探针路径正确
- 搜索异常
  - 现象：返回 ApiResponse.code 非 0
  - 排查：查看 msg 获取具体错误描述；检查 q/namespace/label 参数合法性
- 429 频繁出现
  - 现象：限流拦截器返回 429
  - 排查：降低请求频率、区分匿名与登录用户配额、增加本地缓存
- 前端解包失败
  - 现象：fetchJson 抛出 ApiError
  - 排查：确认响应为 JSON 且包含 code/msg/data；检查 Accept-Language 与 CSRF 头

章节来源
- [client.ts:205-239](file://web/src/api/client.ts#L205-L239)
- [ApiResponse.java:1-12](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponse.java#L1-L12)
- [RateLimitInterceptor.java:74-81](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java#L74-L81)

## 结论
公共 API 以统一响应模型与限流机制保障稳定性，结合前端 OpenAPI 客户端简化集成。建议在生产环境中合理规划缓存与重试策略，避免触发匿名限流；同时关注搜索与下载类接口的性能与并发控制。

## 附录：端点清单与示例

### 端点总览
- GET /api/v1/health
- GET /api/web/skills
- GET /api/v1/skills/{namespace}/{slug}
- GET /api/v1/skills/{namespace}/{slug}/versions
- GET /api/v1/skills/{namespace}/{slug}/versions/{version}
- GET /api/v1/skills/{namespace}/{slug}/versions/{version}/files
- GET /api/v1/skills/{namespace}/{slug}/download
- GET /api/v1/skills/{namespace}/{slug}/versions/{version}/download
- GET /api/v1/skills/{namespace}/{slug}/resolve
- GET /api/v1/namespaces
- GET /api/v1/namespaces/{slug}

章节来源
- [public.md（英文）:9-68](file://document/i18n/en/docusaurus-plugin-content-docs/current/04-developer/api/public.md#L9-L68)
- [public.md（中文）:9-68](file://document/docs/04-developer/api/public.md#L9-L68)
- [schema.d.ts:2631](file://web/src/api/generated/schema.d.ts#L2631)

### curl 示例
- 健康检查
  - curl -sS http://host/api/v1/health
- 技能搜索
  - curl "http://host/api/web/skills?q=AI&namespace=team-a&page=0&size=20"
- 下载技能
  - curl -L "http://host/api/v1/skills/team-a/my-skill/versions/v1.0/download" -o skill.zip

章节来源
- [HealthController.java:21-24](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/HealthController.java#L21-L24)
- [SkillSearchController.java:30-54](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillSearchController.java#L30-L54)
- [schema.d.ts:7615-7662](file://web/src/api/generated/schema.d.ts#L7615-L7662)

### JavaScript 调用示例
- 健康检查
  - await fetch('/api/v1/health')
- 技能搜索
  - const res = await fetch('/api/web/skills?q=AI&page=0&size=20')
  - const { code, msg, data } = await res.json()
- 下载技能
  - const resp = await fetch('/api/v1/skills/team-a/my-skill/versions/v1.0/download')
  - const blob = await resp.blob()

章节来源
- [client.ts:205-239](file://web/src/api/client.ts#L205-L239)
- [schema.d.ts:7615-7662](file://web/src/api/generated/schema.d.ts#L7615-L7662)