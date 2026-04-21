# Provider配置

<cite>
**本文引用的文件**
- [web/src/app/providers.tsx](file://web/src/app/providers.tsx)
- [web/src/main.tsx](file://web/src/main.tsx)
- [web/src/bootstrap.ts](file://web/src/bootstrap.ts)
- [web/src/shared/lib/api-error.ts](file://web/src/shared/lib/api-error.ts)
- [web/src/app/router.tsx](file://web/src/app/router.tsx)
- [web/src/features/auth/use-auth.ts](file://web/src/features/auth/use-auth.ts)
- [web/src/shared/lib/auth-route.ts](file://web/src/shared/lib/auth-route.ts)
- [web/src/shared/components/role-guard.tsx](file://web/src/shared/components/role-guard.tsx)
- [web/src/features/auth/session-bootstrap-entry.tsx](file://web/src/features/auth/session-bootstrap-entry.tsx)
- [web/src/shared/lib/role-guard.ts](file://web/src/shared/lib/role-guard.ts)
- [web/src/shared/lib/toast.ts](file://web/src/shared/lib/toast.ts)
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
本文件聚焦SkillHub前端应用的Provider配置与根组件体系，系统性阐述以下主题：
- TanStack Query客户端配置：默认查询选项、缓存策略、重试机制与全局错误处理
- 全局错误处理：统一的API错误分类、国际化提示与自动跳转逻辑
- 认证状态管理：用户会话查询、轮询刷新、窗口焦点与网络重连策略
- 权限控制：路由守卫与角色权限检查、条件渲染与回退策略
- Provider组合模式：上下文传递、状态提升与最佳实践
- 性能监控、调试工具与开发环境配置建议

## 项目结构
SkillHub前端以“根组件+Provider体系”为核心，围绕以下关键文件组织：
- 应用入口与引导：bootstrap.ts负责运行时配置加载；main.tsx挂载根组件
- 根组件与Provider：providers.tsx集中配置TanStack Query、Router与全局Toaster
- 路由与权限：router.tsx定义路由树、认证守卫与角色保护
- 认证与权限工具：use-auth.ts提供会话查询；auth-route.ts与role-guard.ts实现路由与客户端侧权限控制
- 错误处理：api-error.ts统一处理HTTP状态码与国际化提示

```mermaid
graph TB
subgraph "启动阶段"
BS["bootstrap.ts<br/>加载运行时配置"]
MAIN["main.tsx<br/>挂载根组件"]
end
subgraph "根组件与Provider"
PROVIDERS["providers.tsx<br/>QueryClientProvider/RouterProvider/Toaster"]
ROUTER["router.tsx<br/>路由树与守卫"]
end
subgraph "认证与权限"
USEAUTH["use-auth.ts<br/>会话查询钩子"]
AUTHROUTE["auth-route.ts<br/>requireAuth工厂"]
ROLEGUARD["role-guard.tsx<br/>客户端角色守卫"]
ROLEUTIL["role-guard.ts<br/>权限判断工具"]
end
subgraph "错误处理"
APIERR["api-error.ts<br/>ApiError/错误分类/跳转逻辑"]
TOAST["toast.ts<br/>全局通知"]
end
BS --> MAIN --> PROVIDERS
PROVIDERS --> ROUTER
ROUTER --> USEAUTH
ROUTER --> AUTHROUTE
ROUTER --> ROLEGUARD
ROLEGUARD --> ROLEUTIL
PROVIDERS --> APIERR
APIERR --> TOAST
```

图表来源
- [web/src/bootstrap.ts:1-40](file://web/src/bootstrap.ts#L1-L40)
- [web/src/main.tsx:1-15](file://web/src/main.tsx#L1-L15)
- [web/src/app/providers.tsx:1-56](file://web/src/app/providers.tsx#L1-L56)
- [web/src/app/router.tsx:1-447](file://web/src/app/router.tsx#L1-L447)
- [web/src/features/auth/use-auth.ts:1-35](file://web/src/features/auth/use-auth.ts#L1-L35)
- [web/src/shared/lib/auth-route.ts:1-25](file://web/src/shared/lib/auth-route.ts#L1-L25)
- [web/src/shared/components/role-guard.tsx:1-73](file://web/src/shared/components/role-guard.tsx#L1-L73)
- [web/src/shared/lib/role-guard.ts:1-25](file://web/src/shared/lib/role-guard.ts#L1-L25)
- [web/src/shared/lib/api-error.ts:1-88](file://web/src/shared/lib/api-error.ts#L1-L88)
- [web/src/shared/lib/toast.ts](file://web/src/shared/lib/toast.ts)

章节来源
- [web/src/bootstrap.ts:1-40](file://web/src/bootstrap.ts#L1-L40)
- [web/src/main.tsx:1-15](file://web/src/main.tsx#L1-L15)
- [web/src/app/providers.tsx:1-56](file://web/src/app/providers.tsx#L1-L56)
- [web/src/app/router.tsx:1-447](file://web/src/app/router.tsx#L1-L447)

## 核心组件
本节深入解析Provider体系中的关键组件及其职责。

- TanStack Query客户端（QueryClient）
  - 默认查询选项：staleTime、refetchOnWindowFocus等
  - 自定义QueryCache/MutationCache：统一错误处理与跳过全局错误的策略
  - 重试机制：对401/403/404不重试，其他错误最多重试一次
- RouterProvider
  - 集成TanStack Router，提供路由树、懒加载、搜索参数规范化与守卫
- 全局Toaster
  - 统一展示API错误与业务提示

章节来源
- [web/src/app/providers.tsx:13-46](file://web/src/app/providers.tsx#L13-L46)

## 架构总览
下图展示了从应用启动到路由守卫与权限控制的整体流程：

```mermaid
sequenceDiagram
participant Browser as "浏览器"
participant Bootstrap as "bootstrap.ts"
participant Main as "main.tsx"
participant Providers as "providers.tsx"
participant Router as "router.tsx"
participant AuthHook as "use-auth.ts"
participant RequireAuth as "auth-route.ts"
participant RoleGuard as "role-guard.tsx"
Browser->>Bootstrap : 加载运行时配置脚本
Bootstrap-->>Main : 配置可用后导入主模块
Main->>Providers : 渲染根组件
Providers->>Router : 初始化路由并启用懒加载
Router->>RequireAuth : beforeLoad调用requireAuth
RequireAuth->>AuthHook : 获取当前用户
AuthHook-->>RequireAuth : 返回用户或空
alt 未登录
RequireAuth-->>Router : 重定向至登录页(携带returnTo)
else 已登录
Router-->>RoleGuard : 进入受保护页面
RoleGuard->>AuthHook : 检查用户角色
AuthHook-->>RoleGuard : 返回平台角色
alt 角色允许
RoleGuard-->>Router : 渲染子组件
else 角色不允许
RoleGuard-->>Browser : 提示并回退或跳转仪表盘
end
end
```

图表来源
- [web/src/bootstrap.ts:30-39](file://web/src/bootstrap.ts#L30-L39)
- [web/src/main.tsx:12-14](file://web/src/main.tsx#L12-L14)
- [web/src/app/providers.tsx:48-55](file://web/src/app/providers.tsx#L48-L55)
- [web/src/app/router.tsx:155-155](file://web/src/app/router.tsx#L155-L155)
- [web/src/features/auth/use-auth.ts:24-34](file://web/src/features/auth/use-auth.ts#L24-L34)
- [web/src/shared/lib/auth-route.ts:13-24](file://web/src/shared/lib/auth-route.ts#L13-L24)
- [web/src/shared/components/role-guard.tsx:21-72](file://web/src/shared/components/role-guard.tsx#L21-L72)

## 详细组件分析

### TanStack Query客户端配置与缓存策略
- 默认查询选项
  - staleTime：数据在30秒内视为新鲜，避免频繁请求
  - refetchOnWindowFocus：关闭窗口焦点触发的自动刷新，降低资源消耗
  - retry：对非401/403/404错误最多重试一次
- 缓存与错误处理
  - QueryCache.onError：当查询未标记跳过全局错误处理器时，统一调用handleApiError
  - MutationCache.onError：仅在未自定义onError时，自动调用handleApiError
  - skipGlobalErrorHandler元数据：可在特定查询/变更中跳过全局错误处理
- 会话查询优化
  - use-auth.ts中的getAuthQueryOptions设置：staleTime为0、启用refetchOnWindowFocus/Reconnect、每分钟轮询，确保角色UI与路由与服务端会话保持一致

```mermaid
flowchart TD
Start(["发起查询"]) --> SetDefaults["应用默认查询选项<br/>staleTime/refetchOnWindowFocus/retry"]
SetDefaults --> ExecQuery["执行查询函数"]
ExecQuery --> Result{"结果状态"}
Result --> |成功| Cache["写入/更新缓存"]
Result --> |失败| CheckSkip{"是否跳过全局错误处理器?"}
CheckSkip --> |是| End(["结束"])
CheckSkip --> |否| HandleErr["调用handleApiError(error)"]
HandleErr --> End
Cache --> End
```

图表来源
- [web/src/app/providers.tsx:13-46](file://web/src/app/providers.tsx#L13-L46)
- [web/src/features/auth/use-auth.ts:11-22](file://web/src/features/auth/use-auth.ts#L11-L22)

章节来源
- [web/src/app/providers.tsx:13-46](file://web/src/app/providers.tsx#L13-L46)
- [web/src/features/auth/use-auth.ts:11-22](file://web/src/features/auth/use-auth.ts#L11-L22)

### 全局错误处理与国际化提示
- ApiError类：封装HTTP状态码、服务器消息与本地化键值
- handleApiError：
  - 网络异常（status=0）：提示网络错误
  - 401账户禁用：重定向至带原因参数的登录页
  - 401未授权：提示未授权并重定向登录
  - 403禁止访问：提示禁止访问
  - 404未找到：提示未找到
  - 5xx服务器错误：提示服务器错误
  - 其他错误：优先显示服务器消息，否则未知错误
- 国际化：通过i18n.t解析消息键，支持多语言提示

```mermaid
flowchart TD
Enter(["收到错误"]) --> IsApiError{"是否ApiError实例?"}
IsApiError --> |否| ToastUnknown["toast.error(未知错误)"] --> End(["结束"])
IsApiError --> |是| CheckStatus["读取status"]
CheckStatus --> Status0{"status==0?"}
Status0 --> |是| ToastNetwork["toast.error(网络错误)"] --> End
Status0 --> |否| Status401{"status==401?"}
Status401 --> |是| Disabled{"是否账户禁用?"}
Disabled --> |是| RedirectDisabled["重定向登录(带禁用原因)"] --> End
Disabled --> |否| Toast401["toast.error(未授权)"] --> RedirectLogin["重定向登录"] --> End
Status401 --> |否| Status403{"status==403?"}
Status403 --> |是| Toast403["toast.error(禁止访问)"] --> End
Status403 --> |否| Status404{"status==404?"}
Status404 --> |是| Toast404["toast.error(未找到)"] --> End
Status404 --> |否| Status500{"status>=500?"}
Status500 --> |是| Toast500["toast.error(服务器错误)"] --> End
Status500 --> |否| ShowServerMsg["toast.error(服务器消息或未知)"] --> End
```

图表来源
- [web/src/shared/lib/api-error.ts:47-87](file://web/src/shared/lib/api-error.ts#L47-L87)

章节来源
- [web/src/shared/lib/api-error.ts:14-26](file://web/src/shared/lib/api-error.ts#L14-L26)
- [web/src/shared/lib/api-error.ts:47-87](file://web/src/shared/lib/api-error.ts#L47-L87)

### 认证状态管理与会话轮询
- use-auth.ts
  - getAuthQueryOptions：查询键['auth','me']，staleTime=0，启用refetchOnWindowFocus/Reconnect，每60秒轮询
  - useAuth：返回user/isAuthenticated/hasRole/error，并暴露平台角色检查
- 会话引导（可选）
  - session-bootstrap-entry.tsx：基于运行时配置尝试企业SSO自动引导；失败不影响其他登录方式
  - 支持手动触发与错误提示，且仅在页面生命周期内尝试一次

```mermaid
sequenceDiagram
participant Page as "页面组件"
participant Hook as "use-auth.ts"
participant Query as "QueryClient"
participant API as "authApi.getMe"
Page->>Hook : 调用useAuth()
Hook->>Query : 发起查询(查询键['auth','me'])
Query->>API : 拉取当前用户
API-->>Query : 返回用户信息或空
Query-->>Hook : 返回data/error/isLoading
Hook-->>Page : 提供user/isAuthenticated/hasRole
Note over Query : 每60秒轮询；窗口焦点/网络重连时刷新
```

图表来源
- [web/src/features/auth/use-auth.ts:11-34](file://web/src/features/auth/use-auth.ts#L11-L34)

章节来源
- [web/src/features/auth/use-auth.ts:11-34](file://web/src/features/auth/use-auth.ts#L11-L34)
- [web/src/features/auth/session-bootstrap-entry.tsx:16-38](file://web/src/features/auth/session-bootstrap-entry.tsx#L16-L38)

### 认证路由守卫与角色权限检查
- 路由守卫（requireAuth）
  - 通过router.tsx的beforeLoad调用createRequireAuth(getCurrentUser)生成
  - 未获取到用户时，重定向至登录页并携带returnTo参数
- 客户端角色守卫（RoleGuard）
  - 在认证完成后进行角色校验
  - 不允许访问时：提示“无权限”，根据历史栈决定回退或跳转仪表盘
  - 登录态缺失时：自动重定向登录
- 权限工具
  - canAccessRoute：用户角色与所需角色集合的交集判断
  - shouldRedirectToLogin/shouldNavigateBackOnForbidden：守卫行为决策

```mermaid
flowchart TD
Enter(["进入受保护路由"]) --> RequireAuth["requireAuth: 获取当前用户"]
RequireAuth --> HasUser{"已获取用户?"}
HasUser --> |否| RedirectLogin["重定向登录(returnTo)"] --> End(["结束"])
HasUser --> |是| RoleGuard["RoleGuard: 校验平台角色"]
RoleGuard --> Allowed{"角色允许?"}
Allowed --> |是| Render["渲染子组件"] --> End
Allowed --> |否| Forbidden["提示无权限"]
Forbidden --> HistoryCheck{"历史栈长度>1?"}
HistoryCheck --> |是| GoBack["history.back()"] --> End
HistoryCheck --> |否| ToDashboard["导航至仪表盘"] --> End
```

图表来源
- [web/src/app/router.tsx:155-155](file://web/src/app/router.tsx#L155-L155)
- [web/src/shared/lib/auth-route.ts:13-24](file://web/src/shared/lib/auth-route.ts#L13-L24)
- [web/src/shared/components/role-guard.tsx:21-72](file://web/src/shared/components/role-guard.tsx#L21-L72)
- [web/src/shared/lib/role-guard.ts:1-25](file://web/src/shared/lib/role-guard.ts#L1-L25)

章节来源
- [web/src/app/router.tsx:155-155](file://web/src/app/router.tsx#L155-L155)
- [web/src/shared/lib/auth-route.ts:13-24](file://web/src/shared/lib/auth-route.ts#L13-L24)
- [web/src/shared/components/role-guard.tsx:21-72](file://web/src/shared/components/role-guard.tsx#L21-L72)
- [web/src/shared/lib/role-guard.ts:1-25](file://web/src/shared/lib/role-guard.ts#L1-L25)

### Provider组合模式与上下文传递
- Provider组合
  - QueryClientProvider包裹整个应用，保证所有页面共享同一QueryCache与MutationCache
  - RouterProvider注入路由上下文，配合懒加载与守卫
  - Toaster提供全局通知能力
- 上下文传递
  - QueryClient内部缓存与错误处理上下文贯穿全应用
  - Router上下文用于路由守卫、重定向与参数规范化
- 状态提升
  - use-auth.ts将用户状态提升至根组件层，便于各页面共享与复用
  - RoleGuard在路由边缘进行权限判定，页面组件可假设具备最低权限

章节来源
- [web/src/app/providers.tsx:48-55](file://web/src/app/providers.tsx#L48-L55)
- [web/src/features/auth/use-auth.ts:24-34](file://web/src/features/auth/use-auth.ts#L24-L34)

## 依赖关系分析
- 启动链路
  - bootstrap.ts确保运行时配置可用后再导入main.tsx
  - main.tsx仅负责挂载App，实际逻辑在providers.tsx
- Provider依赖
  - providers.tsx依赖router.tsx提供的路由树
  - router.tsx依赖use-auth.ts与auth-route.ts实现认证守卫
  - RoleGuard依赖use-auth.ts与role-guard.ts进行权限判定
- 错误处理依赖
  - QueryCache/MutationCache依赖api-error.ts进行统一错误处理
  - api-error.ts依赖toast.ts进行提示

```mermaid
graph LR
BOOT["bootstrap.ts"] --> MAIN["main.tsx"]
MAIN --> APP["providers.tsx"]
APP --> ROUTER["router.tsx"]
ROUTER --> USEAUTH["use-auth.ts"]
ROUTER --> AUTHROUTE["auth-route.ts"]
ROUTER --> ROLEGUARD["role-guard.tsx"]
ROLEGUARD --> ROLEUTIL["role-guard.ts"]
APP --> APIERR["api-error.ts"]
APIERR --> TOAST["toast.ts"]
```

图表来源
- [web/src/bootstrap.ts:30-39](file://web/src/bootstrap.ts#L30-L39)
- [web/src/main.tsx:12-14](file://web/src/main.tsx#L12-L14)
- [web/src/app/providers.tsx:48-55](file://web/src/app/providers.tsx#L48-L55)
- [web/src/app/router.tsx:155-155](file://web/src/app/router.tsx#L155-L155)
- [web/src/features/auth/use-auth.ts:24-34](file://web/src/features/auth/use-auth.ts#L24-L34)
- [web/src/shared/lib/auth-route.ts:13-24](file://web/src/shared/lib/auth-route.ts#L13-L24)
- [web/src/shared/components/role-guard.tsx:21-72](file://web/src/shared/components/role-guard.tsx#L21-L72)
- [web/src/shared/lib/role-guard.ts:1-25](file://web/src/shared/lib/role-guard.ts#L1-L25)
- [web/src/shared/lib/api-error.ts:47-87](file://web/src/shared/lib/api-error.ts#L47-L87)
- [web/src/shared/lib/toast.ts](file://web/src/shared/lib/toast.ts)

章节来源
- [web/src/bootstrap.ts:30-39](file://web/src/bootstrap.ts#L30-L39)
- [web/src/main.tsx:12-14](file://web/src/main.tsx#L12-L14)
- [web/src/app/providers.tsx:48-55](file://web/src/app/providers.tsx#L48-L55)
- [web/src/app/router.tsx:155-155](file://web/src/app/router.tsx#L155-L155)

## 性能考虑
- 查询新鲜度与刷新策略
  - 默认staleTime=30秒，减少不必要的重复请求
  - 关闭refetchOnWindowFocus，避免标签切换带来的额外开销
  - 对认证查询使用staleTime=0并开启轮询，确保权限一致性
- 重试策略
  - 非401/403/404错误最多重试一次，防止无限重试导致资源浪费
- 懒加载与骨架屏
  - 路由懒加载配合Suspense统一骨架屏，改善首屏与路由切换体验
- 通知与错误处理
  - 全局toast避免重复弹窗，减少DOM操作
  - Query/Mutation缓存错误处理，避免重复上报

## 故障排查指南
- 常见问题定位
  - 401/403/404错误：确认QueryClient重试策略与handleApiError分支
  - 会话不同步：检查use-auth.ts的轮询间隔与refetch策略
  - 路由守卫失效：核对router.tsx中beforeLoad与requireAuth配置
  - 客户端角色守卫无效：检查RoleGuard的allowedRoles与canAccessRoute
- 排错步骤
  - 打开浏览器开发者工具，观察Network面板中的查询与变更请求
  - 在Console中查看handleApiError的分支与toast提示
  - 使用React DevTools检查useAuth返回的状态与RoleGuard的渲染路径
- 参考实现位置
  - QueryClient与错误处理：[web/src/app/providers.tsx:13-46](file://web/src/app/providers.tsx#L13-L46)
  - 会话查询与轮询：[web/src/features/auth/use-auth.ts:11-22](file://web/src/features/auth/use-auth.ts#L11-L22)
  - 路由守卫与重定向：[web/src/shared/lib/auth-route.ts:13-24](file://web/src/shared/lib/auth-route.ts#L13-L24)
  - 客户端角色守卫：[web/src/shared/components/role-guard.tsx:21-72](file://web/src/shared/components/role-guard.tsx#L21-L72)

章节来源
- [web/src/app/providers.tsx:13-46](file://web/src/app/providers.tsx#L13-L46)
- [web/src/features/auth/use-auth.ts:11-22](file://web/src/features/auth/use-auth.ts#L11-L22)
- [web/src/shared/lib/auth-route.ts:13-24](file://web/src/shared/lib/auth-route.ts#L13-L24)
- [web/src/shared/components/role-guard.tsx:21-72](file://web/src/shared/components/role-guard.tsx#L21-L72)

## 结论
SkillHub的Provider配置以TanStack Query为核心，结合Router与全局Toaster，构建了统一的缓存、错误处理与导航上下文。认证与权限控制采用“服务端守卫+客户端补充”的双层策略：服务端通过路由守卫确保访问控制，客户端在边缘进行角色校验与条件渲染，既保证安全又提升用户体验。通过合理的staleTime、重试与轮询策略，系统在性能与一致性之间取得平衡。建议在开发与生产环境中持续关注查询缓存命中率、错误分类覆盖率与权限判定的准确性，以维持稳定的服务质量。

## 附录
- 开发环境配置建议
  - 启动顺序：确保bootstrap.ts在main.tsx之前完成运行时配置加载
  - 调试工具：结合React DevTools与TanStack Router Devtools进行状态与路由调试
  - 性能监控：在QueryClient中增加查询统计与错误计数，辅助定位热点与异常
- 最佳实践清单
  - 在需要实时权限的页面使用use-auth.ts的轮询策略
  - 对于敏感操作使用MutationCache的自定义onError覆盖全局处理
  - 为每个受保护路由添加beforeLoad requireAuth
  - 使用RoleGuard在客户端侧进行细粒度权限校验与友好提示