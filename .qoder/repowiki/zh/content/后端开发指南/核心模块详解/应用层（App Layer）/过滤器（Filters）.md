# 过滤器（Filters）

<cite>
**本文引用的文件**
- [AuthContextFilter.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/AuthContextFilter.java)
- [RequestIdFilter.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestIdFilter.java)
- [RequestLoggingFilter.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestLoggingFilter.java)
- [IdempotencyInterceptor.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/IdempotencyInterceptor.java)
- [AuthContextFilterTest.java](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/filter/AuthContextFilterTest.java)
- [RequestIdFilterTest.java](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/filter/RequestIdFilterTest.java)
- [RequestLoggingFilterTest.java](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/filter/RequestLoggingFilterTest.java)
- [IdempotencyInterceptorTest.java](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/filter/IdempotencyInterceptorTest.java)
- [SecurityConfig.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/config/SecurityConfig.java)
- [ClawHubRegistrySecurityConfig.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/compat/ClawHubRegistrySecurityConfig.java)
- [MockAuthFilter.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/mock/MockAuthFilter.java)
- [PlatformSessionService.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/session/PlatformSessionService.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [组件详解](#组件详解)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件系统化梳理并深入解析 Spring MVC 过滤器链在 SkillHub 后端中的实现与应用，重点覆盖以下能力：
- 认证上下文过滤：从安全上下文与会话中提取平台主体，注入用户维度的角色与状态校验，为控制器层提供统一的请求上下文。
- 幂等性拦截：基于请求标识（X-Request-Id）对变更类请求进行重复防护，结合 Redis 与 PostgreSQL 实现快速缓存与持久化双重保障。
- 请求 ID 跟踪：为每个请求生成或透传请求 ID，并通过 MDC 注入日志上下文，便于全链路追踪。
- 请求日志记录：对请求路径、状态码、耗时、客户端 UA、请求体等关键信息进行精简日志输出，避免敏感信息泄露。

同时，文档阐述过滤器的执行顺序、拦截规则、异常处理机制以及在请求生命周期中的作用与影响，并提供配置选项、调试技巧、性能优化与安全最佳实践。

## 项目结构
本项目后端采用多模块结构，过滤器相关代码主要位于 skillhub-app 模块的 filter 包；认证与会话管理位于 skillhub-auth 模块；安全配置在两个模块均有体现，分别用于不同场景的安全链路。

```mermaid
graph TB
subgraph "skillhub-app"
F1["AuthContextFilter<br/>认证上下文注入"]
F2["RequestIdFilter<br/>请求ID注入"]
F3["RequestLoggingFilter<br/>请求日志记录"]
F4["IdempotencyInterceptor<br/>幂等性拦截"]
C1["SecurityConfig<br/>通用安全链配置"]
C2["ClawHubRegistrySecurityConfig<br/>兼容链配置"]
end
subgraph "skillhub-auth"
A1["ApiTokenAuthenticationFilter<br/>令牌认证"]
A2["ApiTokenScopeFilter<br/>令牌范围控制"]
A3["MockAuthFilter<br/>模拟认证"]
S1["PlatformSessionService<br/>会话持久化"]
end
A1 --> |"添加到链"| C1
A2 --> |"添加到链"| C1
A3 --> |"条件添加到链"| C1
F2 --> |"最先执行"| F1
F1 --> |"按策略决定是否继续"| F3
F3 --> |"变更类请求前"| F4
C1 --> |"构建过滤器链"| F1
C2 --> |"构建独立过滤器链"| F1
```

图表来源
- [SecurityConfig.java:94-153](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/config/SecurityConfig.java#L94-L153)
- [ClawHubRegistrySecurityConfig.java:39-52](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/compat/ClawHubRegistrySecurityConfig.java#L39-L52)
- [AuthContextFilter.java:30-85](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/AuthContextFilter.java#L30-L85)
- [RequestIdFilter.java:20-44](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestIdFilter.java#L20-L44)
- [RequestLoggingFilter.java:23-56](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestLoggingFilter.java#L23-L56)
- [IdempotencyInterceptor.java:26-106](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/IdempotencyInterceptor.java#L26-L106)

章节来源
- [SecurityConfig.java:94-153](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/config/SecurityConfig.java#L94-L153)
- [ClawHubRegistrySecurityConfig.java:39-52](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/compat/ClawHubRegistrySecurityConfig.java#L39-L52)

## 核心组件
- 认证上下文过滤器（AuthContextFilter）
  - 功能：从安全上下文或会话中解析平台主体，注入用户 ID 与命名空间角色映射；当启用“强制活跃用户检查”且用户非活跃时，清除认证上下文并返回未授权响应。
  - 关键点：通过路由安全策略注册表决定是否投影请求上下文；使用用户账户仓库与命名空间成员仓库加载用户状态与角色。
- 请求 ID 过滤器（RequestIdFilter）
  - 功能：确保每个请求具备请求 ID（X-Request-Id），若缺失则生成 UUID；将请求 ID 写入响应头并放入 MDC，便于日志关联。
  - 关键点：最高优先级执行，保证后续过滤器与拦截器可直接读取请求 ID。
- 请求日志过滤器（RequestLoggingFilter）
  - 功能：对请求 URI、查询串、状态码、耗时、远端地址、内容类型、UA、请求体等进行日志记录；支持跳过特定前缀（如 actuator、静态资源）。
  - 关键点：使用内容缓存包装器以复用请求/响应体；限制请求体最大长度并截断，避免日志膨胀。
- 幂等性拦截器（IdempotencyInterceptor）
  - 功能：对变更类请求（POST/PUT/DELETE）基于 X-Request-Id 去重；先查 Redis 快速路径，失败回退至 PostgreSQL；完成后更新状态并同步到 Redis。
  - 关键点：在 preHandle 中创建处理标记或拒绝重复请求；在 afterCompletion 中落库并写入 Redis。

章节来源
- [AuthContextFilter.java:30-125](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/AuthContextFilter.java#L30-L125)
- [RequestIdFilter.java:20-44](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestIdFilter.java#L20-L44)
- [RequestLoggingFilter.java:23-114](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestLoggingFilter.java#L23-L114)
- [IdempotencyInterceptor.java:26-147](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/IdempotencyInterceptor.java#L26-L147)

## 架构总览
下图展示请求在过滤器链中的典型流转与各组件职责：

```mermaid
sequenceDiagram
participant Client as "客户端"
participant ReqId as "RequestIdFilter"
participant Sec as "SecurityConfig/链"
participant Auth as "AuthContextFilter"
participant Log as "RequestLoggingFilter"
participant Idem as "IdempotencyInterceptor"
participant Ctrl as "控制器"
Client->>ReqId : 发起请求
ReqId->>ReqId : 生成或透传 X-Request-Id<br/>写入响应头与MDC
ReqId-->>Sec : 继续过滤器链
Sec->>Auth : 执行认证上下文投影
Auth->>Auth : 解析平台主体/校验用户状态
Auth-->>Log : 继续过滤器链
Log->>Log : 缓存请求/响应体<br/>记录请求日志
Log-->>Idem : 继续过滤器链
Idem->>Idem : 变更类请求去重Redis+PG
Idem-->>Ctrl : 放行或返回重复请求错误
Ctrl-->>Idem : 处理完成
Idem->>Idem : 更新幂等记录与Redis状态
Idem-->>Log : 返回响应
Log->>Log : 输出耗时与状态日志
Log-->>Client : 返回响应
```

图表来源
- [RequestIdFilter.java:27-43](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestIdFilter.java#L27-L43)
- [AuthContextFilter.java:54-85](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/AuthContextFilter.java#L54-L85)
- [RequestLoggingFilter.java:34-56](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestLoggingFilter.java#L34-L56)
- [IdempotencyInterceptor.java:52-106](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/IdempotencyInterceptor.java#L52-L106)
- [SecurityConfig.java:94-153](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/config/SecurityConfig.java#L94-L153)

## 组件详解

### 认证上下文过滤器（AuthContextFilter）
- 执行时机：在路由安全策略允许的情况下，从安全上下文或会话中解析平台主体，注入请求属性（userId、userNsRoles）。
- 用户状态校验：当启用“强制活跃用户检查”且用户不存在或非活跃时，清除安全上下文与会话，返回未授权响应。
- 依赖注入：命名空间成员仓库、用户账户仓库、响应封装工厂、对象映射器、路由安全策略注册表。
- 异常处理：在用户被禁用时直接终止后续链路，避免越权访问。

```mermaid
flowchart TD
Start(["进入过滤器"]) --> CheckPolicy["检查是否应投影请求上下文"]
CheckPolicy --> |否| PassThrough["直接放行"]
CheckPolicy --> |是| ResolvePrincipal["解析平台主体"]
ResolvePrincipal --> PrincipalNull{"主体为空？"}
PrincipalNull --> |是| Continue["继续放行"]
PrincipalNull --> |否| CheckActive["检查用户是否活跃"]
CheckActive --> Active{"活跃？"}
Active --> |否| ClearCtx["清理安全上下文与会话"] --> Return401["返回未授权响应"] --> End(["结束"])
Active --> |是| InjectAttrs["注入 userId 与 userNsRoles"] --> Continue
Continue --> End
```

图表来源
- [AuthContextFilter.java:54-105](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/AuthContextFilter.java#L54-L105)

章节来源
- [AuthContextFilter.java:30-125](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/AuthContextFilter.java#L30-L125)
- [AuthContextFilterTest.java:66-119](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/filter/AuthContextFilterTest.java#L66-L119)

### 请求 ID 过滤器（RequestIdFilter）
- 执行顺序：最高优先级，确保后续组件均可读取请求 ID。
- 行为：若请求头未携带 X-Request-Id，则生成 UUID 并写入响应头；同时将请求 ID 放入 MDC，finally 中清理。
- 配置项：无额外配置，通过注解 Order 控制优先级。

```mermaid
flowchart TD
Enter(["进入过滤器"]) --> ReadHeader["读取 X-Request-Id"]
ReadHeader --> HasId{"是否存在且非空？"}
HasId --> |是| KeepId["保留原值"]
HasId --> |否| GenId["生成UUID作为请求ID"]
KeepId --> SetHeader["设置响应头 X-Request-Id"]
GenId --> SetHeader
SetHeader --> PutMDC["放入MDC"]
PutMDC --> Next["调用下一个过滤器"]
Next --> Finally["finally 清理MDC"]
Finally --> Exit(["结束"])
```

图表来源
- [RequestIdFilter.java:27-43](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestIdFilter.java#L27-L43)

章节来源
- [RequestIdFilter.java:20-44](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestIdFilter.java#L20-L44)
- [RequestIdFilterTest.java:22-36](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/filter/RequestIdFilterTest.java#L22-L36)

### 请求日志过滤器（RequestLoggingFilter）
- 执行顺序：紧随请求 ID 过滤器之后，优先级略低。
- 行为：对请求/响应进行缓存包装，记录方法、URL、状态码、耗时、远端地址、内容类型、UA、请求体（截断）；跳过 actuator、favicon、静态资源等前缀。
- 性能注意：仅缓存必要字段，避免大体积日志；不记录响应体，防止敏感信息泄露。

```mermaid
flowchart TD
Enter(["进入过滤器"]) --> SkipCheck["检查是否跳过URI前缀"]
SkipCheck --> |是| Pass["直接放行"]
SkipCheck --> |否| Wrap["包装请求/响应以缓存体"]
Wrap --> StartTimer["记录开始时间"]
StartTimer --> Chain["调用过滤器链"]
Chain --> CalcDuration["计算耗时"]
CalcDuration --> LogInfo["拼装并记录日志"]
LogInfo --> CopyResp["将缓存响应体复制回输出流"]
CopyResp --> Exit(["结束"])
```

图表来源
- [RequestLoggingFilter.java:34-56](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestLoggingFilter.java#L34-L56)

章节来源
- [RequestLoggingFilter.java:23-114](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestLoggingFilter.java#L23-L114)
- [RequestLoggingFilterTest.java:37-63](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/filter/RequestLoggingFilterTest.java#L37-L63)

### 幂等性拦截器（IdempotencyInterceptor）
- 执行阶段：实现 HandlerInterceptor，在 preHandle 拦截变更类请求，afterCompletion 完成后落库并更新 Redis。
- 去重逻辑：仅对 POST/PUT/DELETE 生效；若 X-Request-Id 缺失则放行；先查 Redis，命中 COMPLETED 则直接返回重复请求错误；否则回退到 PostgreSQL 查询；首次请求创建 PROCESSING 标记并写入 Redis。
- 结果记录：根据控制器执行结果更新状态为 COMPLETED 或 FAILED，并持久化响应状态码。

```mermaid
flowchart TD
Start(["preHandle 入口"]) --> MethodCheck{"是否变更类请求？"}
MethodCheck --> |否| Allow["放行"] --> End(["结束"])
MethodCheck --> |是| ReadHeader["读取 X-Request-Id"]
ReadHeader --> HasRID{"是否存在？"}
HasRID --> |否| Allow --> End
HasRID --> |是| CheckRedis["Redis 查询状态"]
CheckRedis --> IsCompleted{"是否已COMPLETED？"}
IsCompleted --> |是| ReturnDup["返回重复请求错误"] --> End
IsCompleted --> |否| Fallback["查询 PostgreSQL"]
Fallback --> Found{"是否已存在记录？"}
Found --> |是| StatusCheck{"记录状态是否COMPLETED？"}
StatusCheck --> |是| ReturnDup --> End
StatusCheck --> |否| Proceed["继续控制器处理"] --> End
Found --> |否| CreateRec["创建PROCESSING记录并写入Redis"] --> Proceed
```

图表来源
- [IdempotencyInterceptor.java:52-106](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/IdempotencyInterceptor.java#L52-L106)

章节来源
- [IdempotencyInterceptor.java:26-147](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/IdempotencyInterceptor.java#L26-L147)
- [IdempotencyInterceptorTest.java:59-131](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/filter/IdempotencyInterceptorTest.java#L59-L131)

## 依赖关系分析
- 过滤器链构建
  - 通用安全配置（SecurityConfig）通过 addFilterBefore/addFilterAfter 将令牌认证与范围控制过滤器插入链中；MockAuthFilter 条件性插入，用于开发环境模拟认证。
  - 兼容链（ClawHubRegistrySecurityConfig）为特定路径组提供无状态链路，不启用会话与安全上下文缓存。
- 组件耦合
  - AuthContextFilter 依赖路由安全策略注册表以决定是否投影上下文，降低对具体路由的耦合。
  - IdempotencyInterceptor 依赖 Redis 与 PostgreSQL 两套存储，形成快速路径与持久化双保险。
- 会话与上下文
  - PlatformSessionService 在会话中持久化平台主体与安全上下文，供 AuthContextFilter 从会话读取。

```mermaid
graph LR
SecCfg["SecurityConfig"] --> ATFAuth["ApiTokenAuthenticationFilter"]
SecCfg --> ATFScope["ApiTokenScopeFilter"]
SecCfg --> MockAuth["MockAuthFilter(可选)"]
ReqId["RequestIdFilter"] --> Auth["AuthContextFilter"]
Auth --> Log["RequestLoggingFilter"]
Log --> Idem["IdempotencyInterceptor"]
Idem --> Repo["IdempotencyRecordRepository"]
Idem --> Redis["StringRedisTemplate"]
```

图表来源
- [SecurityConfig.java:144-150](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/config/SecurityConfig.java#L144-L150)
- [ClawHubRegistrySecurityConfig.java:39-52](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/compat/ClawHubRegistrySecurityConfig.java#L39-L52)
- [AuthContextFilter.java:30-52](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/AuthContextFilter.java#L30-L52)
- [IdempotencyInterceptor.java:33-46](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/IdempotencyInterceptor.java#L33-L46)
- [PlatformSessionService.java:56-74](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/session/PlatformSessionService.java#L56-L74)

章节来源
- [SecurityConfig.java:94-153](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/config/SecurityConfig.java#L94-L153)
- [ClawHubRegistrySecurityConfig.java:39-52](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/compat/ClawHubRegistrySecurityConfig.java#L39-L52)
- [MockAuthFilter.java:30-56](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/mock/MockAuthFilter.java#L30-L56)
- [PlatformSessionService.java:56-74](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/session/PlatformSessionService.java#L56-L74)

## 性能考量
- 日志开销控制
  - RequestLoggingFilter 对请求体进行截断与字符集安全处理，避免超长日志导致 IO 压力；不记录响应体，减少内存与序列化成本。
- 幂等性存储选择
  - IdempotencyInterceptor 优先使用 Redis（PROCESSING/COMPLETED 快速判定），失败时回退 PostgreSQL；建议合理设置 TTL 与连接池参数，避免热点键竞争。
- 过滤器顺序优化
  - RequestIdFilter 最高优先级，确保下游组件无需重复生成 ID；RequestLoggingFilter 紧随其后，避免对非关键路径产生额外负担。
- 会话与上下文
  - AuthContextFilter 仅在需要时加载用户状态与角色映射，避免对匿名或公开路由造成不必要的数据库访问。

## 故障排查指南
- 请求 ID 未生成或未透传
  - 确认 RequestIdFilter 是否处于最高优先级；检查客户端是否正确传递 X-Request-Id；查看响应头与 MDC 是否包含请求 ID。
  - 参考测试用例验证行为。
- 重复请求被拒绝
  - 检查 X-Request-Id 是否一致；确认 Redis 是否可用；查看幂等记录状态是否为 COMPLETED；核对 afterCompletion 是否正常更新。
- 用户被拒绝访问
  - 若用户被禁用，AuthContextFilter 会清除会话并返回未授权；检查用户状态与路由安全策略是否匹配。
- 日志缺失或过大
  - 确认 RequestLoggingFilter 的跳过前缀配置；检查日志级别与输出目标；关注请求体截断阈值。

章节来源
- [RequestIdFilterTest.java:22-36](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/filter/RequestIdFilterTest.java#L22-L36)
- [IdempotencyInterceptorTest.java:73-90](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/filter/IdempotencyInterceptorTest.java#L73-L90)
- [AuthContextFilterTest.java:66-92](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/filter/AuthContextFilterTest.java#L66-L92)
- [RequestLoggingFilterTest.java:37-63](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/filter/RequestLoggingFilterTest.java#L37-L63)

## 结论
本项目通过一组职责清晰的过滤器与拦截器，实现了从请求 ID 注入、日志记录、认证上下文投影到幂等性的完整链路。其设计强调：
- 明确的执行顺序与边界（优先级与拦截范围）
- 可靠的幂等性保障（Redis+PG 双通道）
- 低侵入的上下文注入与安全策略解耦
- 可观测性与性能平衡（日志截断、最小化缓存）

建议在生产环境中结合监控指标（请求耗时、重复请求率、Redis 命中率）持续优化，并严格遵循安全最佳实践（最小权限、CSRF 策略、会话安全）。

## 附录
- 配置与扩展
  - RequestIdFilter：通过注解 Order 控制优先级，无需额外配置。
  - RequestLoggingFilter：可通过调整跳过前缀集合与日志级别控制输出量。
  - AuthContextFilter：可通过开关强制活跃用户检查；路由策略由 RouteSecurityPolicyRegistry 决定。
  - IdempotencyInterceptor：可调整 Redis TTL、PG 回退策略与错误降级处理。
- 调试技巧
  - 使用测试用例覆盖关键分支（重复请求、无请求 ID、GET 请求、会话失效等）。
  - 在开发环境启用 MockAuthFilter 快速注入用户身份，验证上下文注入与权限控制。
  - 结合 MDC 与请求 ID 进行端到端链路追踪，定位慢请求与异常。