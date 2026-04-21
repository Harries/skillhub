# API集成

<cite>
**本文引用的文件**
- [web/src/api/client.ts](file://web/src/api/client.ts)
- [web/src/api/types.ts](file://web/src/api/types.ts)
- [web/src/api/generated/schema.d.ts](file://web/src/api/generated/schema.d.ts)
- [web/src/shared/lib/api-error.ts](file://web/src/shared/lib/api-error.ts)
- [web/public/runtime-config.js](file://web/public/runtime-config.js)
- [web/vite.config.ts](file://web/vite.config.ts)
- [web/src/features/auth/use-auth.ts](file://web/src/features/auth/use-auth.ts)
- [web/src/features/skill/use-skill-detail.ts](file://web/src/features/skill/use-skill-detail.ts)
- [web/src/features/governance/use-governance.ts](file://web/src/features/governance/use-governance.ts)
- [web/src/features/notification/use-notifications.ts](file://web/src/features/notification/use-notifications.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向SkillHub前端的API集成功能，系统性阐述基于OpenAPI客户端的类型安全调用方式、请求拦截与响应处理、错误处理策略、客户端配置选项（超时、CSRF、国际化语言头）、以及最佳实践（批量请求、并发控制、请求去重）。同时提供API版本管理、向后兼容与废弃API迁移建议，帮助开发者在保证类型安全与用户体验的前提下高效集成后端能力。

## 项目结构
前端API层采用“OpenAPI类型 + 手写封装”的混合模式：
- 类型安全来源：通过OpenAPI生成的类型定义，确保请求/响应结构与后端契约一致。
- 运行时客户端：基于openapi-fetch创建的客户端实例，统一处理基础URL、CSRF、语言头等横切关注点。
- 功能分组：按领域模块拆分为认证、账户、技能生命周期、标签、命名空间、令牌、治理、通知、管理员等API分组。
- 错误处理：统一的ApiError类与全局错误处理函数，结合Toast提示与路由跳转实现用户可见的反馈。

```mermaid
graph TB
subgraph "前端"
C["OpenAPI客户端<br/>client.ts"]
T["类型定义<br/>types.ts"]
G["生成Schema类型<br/>generated/schema.d.ts"]
E["错误处理<br/>shared/lib/api-error.ts"]
RC["运行时配置<br/>public/runtime-config.js"]
V["开发代理配置<br/>vite.config.ts"]
end
subgraph "后端"
B["SkillHub后端服务"]
end
C --> G
C --> T
C --> RC
C --> E
C --> B
V --> B
```

**图表来源**
- [web/src/api/client.ts:1-1275](file://web/src/api/client.ts#L1-L1275)
- [web/src/api/types.ts:1-455](file://web/src/api/types.ts#L1-L455)
- [web/src/api/generated/schema.d.ts:1-9713](file://web/src/api/generated/schema.d.ts#L1-L9713)
- [web/src/shared/lib/api-error.ts:1-88](file://web/src/shared/lib/api-error.ts#L1-L88)
- [web/public/runtime-config.js:1-10](file://web/public/runtime-config.js#L1-L10)
- [web/vite.config.ts:1-33](file://web/vite.config.ts#L1-L33)

**章节来源**
- [web/src/api/client.ts:1-1275](file://web/src/api/client.ts#L1-L1275)
- [web/src/api/types.ts:1-455](file://web/src/api/types.ts#L1-L455)
- [web/src/api/generated/schema.d.ts:1-9713](file://web/src/api/generated/schema.d.ts#L1-L9713)
- [web/src/shared/lib/api-error.ts:1-88](file://web/src/shared/lib/api-error.ts#L1-L88)
- [web/public/runtime-config.js:1-10](file://web/public/runtime-config.js#L1-L10)
- [web/vite.config.ts:1-33](file://web/vite.config.ts#L1-L33)

## 核心组件
- OpenAPI客户端与基础配置
  - 基于openapi-fetch创建客户端实例，支持动态设置baseUrl（来自运行时配置），并提供类型安全的路径参数与请求体/响应类型。
  - 统一的fetch包装器fetchJson，负责：
    - 自动注入Accept-Language与CSRF头（X-XSRF-TOKEN）。
    - 超时控制（AbortController + timeoutMs）。
    - 业务响应解包（约定的Envelope结构），对非2xx或code!=0进行ApiError抛出。
    - 网络错误捕获（DOMException AbortError映射为超时错误）。
- API分组封装
  - 认证与账户：登录、注册、改密、登出、会话引导、直接登录、账号合并等。
  - 技能生命周期：归档/取消归档、删除、版本发布/撤回、提交评审等。
  - 标签与命名空间：可见标签列表、技能标签管理、命名空间创建/冻结/解冻/归档/恢复、成员管理等。
  - 令牌管理：分页查询、创建、更新过期时间、删除。
  - 治理与通知：治理摘要、收件箱、活动、通知、未读计数、偏好设置等。
  - 管理后台：用户管理、审计日志、技能隐藏/撤销、资料审核等。
- 错误处理
  - ApiError类承载HTTP状态码、服务端消息与消息键，支持i18n本地化。
  - 全局handleApiError根据状态码分类处理（网络错误、未授权、禁止、未找到、服务器错误等），并触发Toast提示与必要的页面跳转。
- 运行时配置
  - 支持apiBaseUrl、appBaseUrl、认证直连与会话引导开关及提供商等配置项，通过window对象注入并在构建时或运行时生效。
- 开发代理
  - Vite开发服务器配置了/api与/oauth2代理，便于前后端联调。

**章节来源**
- [web/src/api/client.ts:1-1275](file://web/src/api/client.ts#L1-L1275)
- [web/src/shared/lib/api-error.ts:1-88](file://web/src/shared/lib/api-error.ts#L1-L88)
- [web/public/runtime-config.js:1-10](file://web/public/runtime-config.js#L1-L10)
- [web/vite.config.ts:1-33](file://web/vite.config.ts#L1-L33)

## 架构总览
下图展示了前端API调用从发起到响应处理的关键流程，包括类型安全、拦截与处理、错误映射与国际化提示。

```mermaid
sequenceDiagram
participant Hook as "业务Hook"
participant Client as "OpenAPI客户端<br/>client.ts"
participant Envelope as "响应解包<br/>fetchJson"
participant Backend as "后端服务"
participant ErrorHandler as "错误处理<br/>api-error.ts"
Hook->>Client : 发起类型安全API调用
Client->>Client : 注入Accept-Language与CSRF头
Client->>Client : 超时控制(AbortController)
Client->>Backend : 发送HTTP请求
Backend-->>Client : 返回Envelope格式响应
Client->>Envelope : 解析JSON并校验code
alt 成功(code==0)
Envelope-->>Hook : 返回data
else 失败(HTTP非2xx或code!=0)
Envelope->>ErrorHandler : 抛出ApiError
ErrorHandler-->>Hook : Toast提示+路由处理
end
```

**图表来源**
- [web/src/api/client.ts:205-239](file://web/src/api/client.ts#L205-L239)
- [web/src/shared/lib/api-error.ts:47-87](file://web/src/shared/lib/api-error.ts#L47-L87)

**章节来源**
- [web/src/api/client.ts:1-1275](file://web/src/api/client.ts#L1-L1275)
- [web/src/shared/lib/api-error.ts:1-88](file://web/src/shared/lib/api-error.ts#L1-L88)

## 详细组件分析

### OpenAPI客户端与类型安全
- 客户端初始化
  - 基于openapi-fetch创建，类型来源于生成的schema.d.ts中的paths与components。
  - 支持动态baseUrl，优先使用运行时配置，否则走相对路径。
- 请求拦截与响应处理
  - 自动注入Accept-Language与CSRF头；必要时先拉取一次认证提供商以确保CSRF令牌可用。
  - 超时控制：通过RequestWithTimeout.timeoutMs创建AbortController并在指定毫秒后中止请求。
  - 响应解包：期望后端返回Envelope结构（含code/msg/data），仅当code为0且HTTP 2xx时视为成功。
- 业务封装
  - 各功能域API均以函数形式导出，内部复用fetchJson，确保一致的错误与国际化体验。

```mermaid
flowchart TD
Start(["发起API调用"]) --> BuildHeaders["构建请求头<br/>Accept-Language + CSRF"]
BuildHeaders --> Timeout["设置超时信号<br/>AbortController"]
Timeout --> Send["发送HTTP请求"]
Send --> Parse["解析JSON响应"]
Parse --> CheckCode{"HTTP 2xx 且 code==0?"}
CheckCode --> |是| Success["返回data给调用方"]
CheckCode --> |否| ThrowErr["抛出ApiError"]
ThrowErr --> Handle["全局错误处理<br/>Toast + 路由跳转"]
Success --> End(["结束"])
Handle --> End
```

**图表来源**
- [web/src/api/client.ts:205-239](file://web/src/api/client.ts#L205-L239)
- [web/src/shared/lib/api-error.ts:47-87](file://web/src/shared/lib/api-error.ts#L47-L87)

**章节来源**
- [web/src/api/client.ts:1-1275](file://web/src/api/client.ts#L1-L1275)
- [web/src/api/generated/schema.d.ts:1-9713](file://web/src/api/generated/schema.d.ts#L1-L9713)

### 错误处理策略
- ApiError类
  - 保存HTTP状态码、服务端消息与消息键，支持i18n本地化显示。
- 分类处理
  - 状态码0：网络错误（如Fetch异常）。
  - 401：未授权，区分账户禁用场景并重定向至登录页。
  - 403：禁止访问。
  - 404：资源不存在。
  - 5xx：服务器错误。
  - 其他：展示服务端消息或未知错误。
- 用户反馈
  - 通过Toast展示本地化消息，确保跨语言一致性。

```mermaid
flowchart TD
A["捕获ApiError"] --> B{"status == 0?"}
B --> |是| Net["网络错误Toast"]
B --> |否| C{"status == 401?"}
C --> |是 且 账户禁用| D["重定向登录(带禁用原因)"]
C --> |是| E["重定向登录"]
C --> |否| F{"status == 403/404/5xx?"}
F --> |403| Forbidden["禁止访问Toast"]
F --> |404| NotFound["未找到Toast"]
F --> |5xx| Server["服务器错误Toast"]
F --> |其他| Other["展示服务端消息或未知错误"]
```

**图表来源**
- [web/src/shared/lib/api-error.ts:47-87](file://web/src/shared/lib/api-error.ts#L47-L87)

**章节来源**
- [web/src/shared/lib/api-error.ts:1-88](file://web/src/shared/lib/api-error.ts#L1-L88)

### API客户端配置选项
- 基础URL与国际化
  - baseUrl：来自运行时配置，若为空则使用相对路径。
  - Accept-Language：自动从i18n解析当前语言并注入请求头。
- CSRF保护
  - 自动从Cookie提取XSRF-TOKEN，缺失时先请求认证提供商接口刷新令牌。
- 超时控制
  - 通过RequestWithTimeout.timeoutMs传入自定义超时时间，内部使用AbortController实现可取消请求。
- 代理与联调
  - 开发环境通过Vite代理/api与/oauth2到后端服务，便于前后端联调。

**章节来源**
- [web/src/api/client.ts:73-125](file://web/src/api/client.ts#L73-L125)
- [web/public/runtime-config.js:1-10](file://web/public/runtime-config.js#L1-L10)
- [web/vite.config.ts:21-30](file://web/vite.config.ts#L21-L30)

### API调用最佳实践
- 批量请求优化
  - 合理使用分页参数（page/size），避免一次性请求过多数据。
  - 在需要全量数据的场景（如获取所有收藏），可采用分页循环聚合，但需注意总条目与每页大小的边界判断。
- 并发控制
  - 对于独立且不相互依赖的请求，使用Promise.all并发执行，减少总等待时间。
  - 对于可能产生竞态或幂等性要求高的操作，谨慎并发，必要时引入队列或锁。
- 请求去重
  - 对相同参数的请求进行缓存（内存或LRU），在有效期内复用结果，避免重复网络开销。
- 幂等性与重试
  - 对GET/HEAD/PUT/DELETE等幂等请求可考虑轻量重试（指数退避+抖动），对POST等非幂等请求谨慎重试。
- 超时与中止
  - 为长耗时请求设置合理timeoutMs，结合AbortController在组件卸载时主动中止，防止内存泄漏与无意义的网络请求。

**章节来源**
- [web/src/api/client.ts:177-203](file://web/src/api/client.ts#L177-L203)
- [web/src/features/governance/use-governance.ts](file://web/src/features/governance/use-governance.ts)
- [web/src/features/notification/use-notifications.ts](file://web/src/features/notification/use-notifications.ts)

### 版本管理、兼容性与迁移
- 版本前缀与路径
  - 前端存在/api/v1与/web前缀路径，分别对应通用REST与特定Web域接口。迁移时应优先保留/api/v1作为稳定版本入口。
- 向后兼容
  - 新增字段采用可选，避免破坏既有调用；变更字段名或类型时，优先提供双字段过渡期。
- 废弃API迁移
  - 为即将废弃的端点提供明确的迁移指引与替代方案，前端在调用处添加注释与迁移计划，逐步替换。
- 类型同步
  - 生成的schema.d.ts与后端OpenAPI定义保持同步，前端在CI中校验生成脚本与类型一致性。

**章节来源**
- [web/src/api/generated/schema.d.ts:1-9713](file://web/src/api/generated/schema.d.ts#L1-L9713)
- [web/src/api/client.ts:1-1275](file://web/src/api/client.ts#L1-L1275)

## 依赖关系分析
- 类型依赖
  - client.ts依赖types.ts中的业务类型与generated/schema.d.ts中的OpenAPI路径类型。
- 运行时依赖
  - 通过runtime-config.js注入的配置影响baseUrl与认证行为。
- 错误处理依赖
  - api-error.ts被各API分组捕获并统一处理，形成一致的用户反馈。
- 开发依赖
  - vite.config.ts的代理配置简化前后端联调。

```mermaid
graph LR
Schema["generated/schema.d.ts"] --> Client["client.ts"]
Types["types.ts"] --> Client
Client --> Error["shared/lib/api-error.ts"]
RC["runtime-config.js"] --> Client
Vite["vite.config.ts"] --> Client
```

**图表来源**
- [web/src/api/client.ts:1-1275](file://web/src/api/client.ts#L1-L1275)
- [web/src/api/types.ts:1-455](file://web/src/api/types.ts#L1-L455)
- [web/src/api/generated/schema.d.ts:1-9713](file://web/src/api/generated/schema.d.ts#L1-L9713)
- [web/src/shared/lib/api-error.ts:1-88](file://web/src/shared/lib/api-error.ts#L1-L88)
- [web/public/runtime-config.js:1-10](file://web/public/runtime-config.js#L1-L10)
- [web/vite.config.ts:1-33](file://web/vite.config.ts#L1-L33)

**章节来源**
- [web/src/api/client.ts:1-1275](file://web/src/api/client.ts#L1-L1275)
- [web/src/api/types.ts:1-455](file://web/src/api/types.ts#L1-L455)
- [web/src/api/generated/schema.d.ts:1-9713](file://web/src/api/generated/schema.d.ts#L1-L9713)
- [web/src/shared/lib/api-error.ts:1-88](file://web/src/shared/lib/api-error.ts#L1-L88)
- [web/public/runtime-config.js:1-10](file://web/public/runtime-config.js#L1-L10)
- [web/vite.config.ts:1-33](file://web/vite.config.ts#L1-L33)

## 性能考量
- 网络层
  - 合理设置超时时间，避免长时间占用连接；对高频请求启用请求去重与缓存。
- 前端渲染
  - 对长列表采用虚拟滚动与分页加载，减少DOM压力。
- 并发与批处理
  - 将多个独立请求合并为并发任务，缩短首屏时间；对需要顺序依赖的请求，使用串行链式调用并记录失败节点以便重试。
- 缓存策略
  - 对静态或低频变更的数据（如标签、可见标签列表）采用短期缓存；对用户上下文数据（如个人技能、通知）采用弱缓存并结合失效策略。

## 故障排查指南
- 常见问题定位
  - 网络错误：检查代理配置、CORS与防火墙；确认超时设置是否过短。
  - 未授权：确认CSRF令牌是否正确注入；检查登录状态与会话引导配置。
  - 404/403：核对路径前缀与权限范围；确认目标资源是否存在。
  - 服务器错误：查看后端日志与追踪ID，前端可通过请求头携带的requestId辅助定位。
- 排查步骤
  - 打开浏览器开发者工具Network面板，观察请求头（Accept-Language、X-XSRF-TOKEN）与响应体（Envelope）。
  - 在Console中查看ApiError的serverMessage与serverMessageKey，结合i18n键值定位文案来源。
  - 若涉及认证流程，检查runtime-config.js中的认证直连与会话引导配置是否符合预期。

**章节来源**
- [web/src/shared/lib/api-error.ts:1-88](file://web/src/shared/lib/api-error.ts#L1-L88)
- [web/public/runtime-config.js:1-10](file://web/public/runtime-config.js#L1-L10)
- [web/vite.config.ts:21-30](file://web/vite.config.ts#L21-L30)

## 结论
SkillHub前端API集成以OpenAPI类型安全为基础，结合统一的客户端封装与错误处理机制，实现了高一致性与可维护性的调用体验。通过合理的超时、CSRF、国际化与缓存策略，配合批量请求优化、并发控制与请求去重等最佳实践，可在保证性能的同时提升用户感知质量。版本管理与迁移策略确保了长期演进中的稳定性与可追溯性。

## 附录
- 关键调用示例（路径）
  - 获取当前用户：[web/src/api/client.ts:281-296](file://web/src/api/client.ts#L281-L296)
  - 登录/注册/改密：[web/src/api/client.ts:329-377](file://web/src/api/client.ts#L329-L377)
  - 技能生命周期操作：[web/src/api/client.ts:446-531](file://web/src/api/client.ts#L446-L531)
  - 标签与命名空间管理：[web/src/api/client.ts:537-724](file://web/src/api/client.ts#L537-L724)
  - 令牌管理：[web/src/api/client.ts:726-797](file://web/src/api/client.ts#L726-L797)
  - 治理与通知：[web/src/api/client.ts:932-976](file://web/src/api/client.ts#L932-L976)
  - 管理后台：[web/src/api/client.ts:1044-1223](file://web/src/api/client.ts#L1044-L1223)
  - 通知与偏好设置：[web/src/api/client.ts:1225-1274](file://web/src/api/client.ts#L1225-L1274)
- 业务Hook参考
  - 认证：[web/src/features/auth/use-auth.ts](file://web/src/features/auth/use-auth.ts)
  - 技能详情：[web/src/features/skill/use-skill-detail.ts](file://web/src/features/skill/use-skill-detail.ts)
  - 治理与通知：[web/src/features/governance/use-governance.ts](file://web/src/features/governance/use-governance.ts)
  - 通知列表：[web/src/features/notification/use-notifications.ts](file://web/src/features/notification/use-notifications.ts)