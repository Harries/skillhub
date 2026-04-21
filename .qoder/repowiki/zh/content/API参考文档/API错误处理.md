# API错误处理

<cite>
**本文引用的文件**
- [GlobalExceptionHandler.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java)
- [LocalizedException.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/LocalizedException.java)
- [LocalizedMessage.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/LocalizedMessage.java)
- [LocalizedDomainException.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/LocalizedDomainException.java)
- [AuthFlowException.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/exception/AuthFlowException.java)
- [ApiResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponse.java)
- [ApiResponseFactory.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java)
- [SensitiveLogSanitizer.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/security/SensitiveLogSanitizer.java)
- [SkillHubMetrics.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java)
- [api-error.ts](file://web/src/shared/lib/api-error.ts)
- [config.ts](file://web/src/i18n/config.ts)
- [prometheus.yml](file://monitoring/prometheus.yml)
- [monitoring-guide.md](file://scanner/docs/monitoring-guide.md)
- [OAuth2LoginFailureHandler.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/oauth/OAuth2LoginFailureHandler.java)
- [IdempotencyInterceptor.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/IdempotencyInterceptor.java)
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
本文件系统化梳理 SkillHub 后端的 API 错误处理体系，覆盖错误码设计、统一响应格式、异常分发与渲染、日志脱敏与安全、指标与告警、以及前端错误处理与重试策略建议。目标是帮助开发者与运维人员快速理解并正确使用错误处理机制，提升系统的可观测性与用户体验。

## 项目结构
围绕 API 错误处理的关键模块分布如下：
- 异常与错误模型：应用层、领域层、认证层的异常基类与共享接口
- 全局异常处理器：统一捕获与渲染
- 响应模型与工厂：统一的 JSON 包装结构与本地化消息解析
- 安全与日志：敏感信息脱敏与日志输出
- 指标与监控：Micrometer 指标与 Prometheus 配置
- 前端错误处理：本地化与错误分类、UI 提示

```mermaid
graph TB
subgraph "后端"
A["全局异常处理器<br/>GlobalExceptionHandler"]
B["应用异常基类<br/>LocalizedException"]
C["领域异常接口<br/>LocalizedMessage"]
D["领域异常基类<br/>LocalizedDomainException"]
E["认证异常<br/>AuthFlowException"]
F["响应模型<br/>ApiResponse"]
G["响应工厂<br/>ApiResponseFactory"]
H["日志脱敏<br/>SensitiveLogSanitizer"]
I["指标度量<br/>SkillHubMetrics"]
end
subgraph "前端"
J["API错误封装<br/>api-error.ts"]
K["国际化配置<br/>config.ts"]
end
A --> B
A --> C
A --> D
A --> E
A --> F
A --> G
A --> H
A --> I
J --> K
```

图表来源
- [GlobalExceptionHandler.java:1-172](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L1-L172)
- [LocalizedException.java:1-32](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/LocalizedException.java#L1-L32)
- [LocalizedMessage.java:1-12](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/LocalizedMessage.java#L1-L12)
- [LocalizedDomainException.java:1-26](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/LocalizedDomainException.java#L1-L26)
- [AuthFlowException.java:1-44](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/exception/AuthFlowException.java#L1-L44)
- [ApiResponse.java:1-12](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponse.java#L1-L12)
- [ApiResponseFactory.java:1-36](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java#L1-L36)
- [SensitiveLogSanitizer.java:1-48](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/security/SensitiveLogSanitizer.java#L1-L48)
- [SkillHubMetrics.java:1-63](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java#L1-L63)
- [api-error.ts:1-40](file://web/src/shared/lib/api-error.ts#L1-L40)
- [config.ts:1-30](file://web/src/i18n/config.ts#L1-L30)

章节来源
- [GlobalExceptionHandler.java:1-172](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L1-L172)
- [ApiResponseFactory.java:1-36](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java#L1-L36)

## 核心组件
- 统一响应模型：所有 API 响应以统一的数据载体返回，包含状态码、消息、数据、时间戳与请求 ID。
- 本地化错误码：通过消息键与参数实现多语言错误提示，避免直接暴露内部细节。
- 全局异常处理器：集中捕获各类异常，按类型映射为合适的 HTTP 状态码与错误码，并记录日志与指标。
- 日志脱敏：对查询参数中的敏感键进行脱敏，降低日志泄露风险。
- 指标与监控：关键错误与异常路径打点，结合 Prometheus/Micrometer 实现可观测性。

章节来源
- [ApiResponse.java:1-12](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponse.java#L1-L12)
- [ApiResponseFactory.java:1-36](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java#L1-L36)
- [GlobalExceptionHandler.java:1-172](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L1-L172)
- [SensitiveLogSanitizer.java:1-48](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/security/SensitiveLogSanitizer.java#L1-L48)
- [SkillHubMetrics.java:1-63](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java#L1-L63)

## 架构总览
下图展示从异常发生到最终响应返回的端到端流程，包括本地化渲染、日志记录、指标上报与 SSE 超时的特殊处理。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Handler as "全局异常处理器"
participant Factory as "响应工厂"
participant Sanitizer as "日志脱敏器"
participant Metrics as "指标度量"
Client->>Handler : 触发异常(如参数校验失败/鉴权失败/存储访问异常)
Handler->>Handler : 分类匹配异常类型
alt SSE 超时
Handler-->>Client : 204 No Content(空体)
else 其他超时
Handler->>Sanitizer : 脱敏请求目标
Handler->>Factory : 渲染本地化错误响应
Handler->>Metrics : 记录失败指标
Handler-->>Client : 408/403/503 等 + 错误包
end
note over Handler,Client : 统一记录日志(含请求ID、方法、路径、用户ID、错误码)
```

图表来源
- [GlobalExceptionHandler.java:115-140](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L115-L140)
- [ApiResponseFactory.java:27-34](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java#L27-L34)
- [SensitiveLogSanitizer.java:21-28](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/security/SensitiveLogSanitizer.java#L21-L28)
- [SkillHubMetrics.java:57-62](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java#L57-L62)

## 详细组件分析

### 全局异常处理器（GlobalExceptionHandler）
职责与行为要点：
- 应用层本地化异常：将应用层异常映射为对应 HTTP 状态码与错误码，统一渲染。
- 领域层本地化异常：领域异常持有 HTTP 状态码，处理器直接使用。
- 认证层异常：认证流程异常携带状态码与消息键，统一渲染。
- 参数校验异常：提取首个字段或全局错误消息，渲染为本地化或原始消息。
- 权限相关异常：统一映射为 403 Forbidden。
- 存储访问异常：记录警告日志并返回 503 Service Unavailable，同时上报指标。
- 异步请求超时：SSE 请求返回 204 No Content；其他请求返回 408 Request Timeout 并渲染错误包。
- 未捕获异常：记录错误日志并返回 500 Internal Server Error。
- 日志与指标：记录请求上下文（请求 ID、方法、路径、用户 ID、错误码），并按场景打点。

```mermaid
flowchart TD
Start(["进入异常处理"]) --> Type{"异常类型？"}
Type --> |应用本地化异常| RenderApp["渲染应用错误包"]
Type --> |领域本地化异常| RenderDomain["渲染领域错误包"]
Type --> |认证异常| RenderAuth["渲染认证错误包"]
Type --> |参数校验| RenderValidation["渲染校验错误包"]
Type --> |权限不足| Forbidden["403 错误包"]
Type --> |存储访问| StorageErr["503 错误包 + 指标"]
Type --> |异步超时| TimeoutCheck{"是否 SSE？"}
TimeoutCheck --> |是| NoContent["204 No Content"]
TimeoutCheck --> |否| TimeoutErr["408 错误包"]
Type --> |其他异常| GlobalErr["500 错误包"]
RenderApp --> Log["记录日志"]
RenderDomain --> Log
RenderAuth --> Log
RenderValidation --> Log
Forbidden --> Log
StorageErr --> Log
TimeoutErr --> Log
NoContent --> End(["结束"])
GlobalErr --> Log
Log --> End
```

图表来源
- [GlobalExceptionHandler.java:46-140](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L46-L140)

章节来源
- [GlobalExceptionHandler.java:1-172](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L1-L172)

### 错误码与本地化
- 错误码来源：异常对象提供消息键与可选参数；响应工厂根据当前区域解析为本地化文本。
- 常见错误码键（示例）：验证失败、请求超时、内部错误、存储不可用、禁止访问等。
- 前端本地化：前端通过 i18n 初始化与资源加载，优先显示本地化消息；若资源缺失则回退到服务器消息或原始键。

```mermaid
classDiagram
class LocalizedMessage {
+messageCode() String
+messageArgs() Object[]
}
class LocalizedException {
+status() HttpStatus
}
class LocalizedDomainException {
+statusCode() int
}
class AuthFlowException {
+getStatus() HttpStatus
+getMessageCode() String
+getMessageArgs() Object[]
}
class ApiResponseFactory {
+ok(messageCode, data, args) ApiResponse
+error(code, messageCode, args) ApiResponse
+errorMessage(code, msg) ApiResponse
}
LocalizedException ..|> LocalizedMessage
LocalizedDomainException ..|> LocalizedMessage
AuthFlowException ..|> LocalizedMessage
GlobalExceptionHandler --> LocalizedMessage : "渲染"
GlobalExceptionHandler --> ApiResponseFactory : "生成响应"
```

图表来源
- [LocalizedMessage.java:1-12](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/LocalizedMessage.java#L1-L12)
- [LocalizedException.java:1-32](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/LocalizedException.java#L1-L32)
- [LocalizedDomainException.java:1-26](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/LocalizedDomainException.java#L1-L26)
- [AuthFlowException.java:1-44](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/exception/AuthFlowException.java#L1-L44)
- [ApiResponseFactory.java:1-36](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java#L1-L36)
- [GlobalExceptionHandler.java:46-59](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L46-L59)

章节来源
- [ApiResponseFactory.java:1-36](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java#L1-L36)
- [config.ts:1-30](file://web/src/i18n/config.ts#L1-L30)

### 响应格式与序列化
- 统一响应结构：包含业务状态码、消息、数据、时间戳与请求 ID。
- 成功响应：业务状态码为 0，消息来自本地化资源。
- 失败响应：业务状态码为非 0 的错误码，消息来自本地化资源或原始字符串。

章节来源
- [ApiResponse.java:1-12](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponse.java#L1-L12)
- [ApiResponseFactory.java:22-34](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java#L22-L34)

### 日志脱敏与安全管理
- 脱敏策略：对查询参数中的敏感键（如密码、令牌、授权头等）进行标记脱敏，避免日志泄露。
- 脱敏范围：请求 URI + 查询串；对请求头中的敏感值亦有防护思路（需在调用处配合）。

章节来源
- [SensitiveLogSanitizer.java:1-48](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/security/SensitiveLogSanitizer.java#L1-L48)
- [GlobalExceptionHandler.java:130-137](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L130-L137)

### 指标与监控
- 指标维度：操作类型、结果、分类等标签化统计，便于聚合与告警。
- 关键指标：
  - 认证登录计数（本地/第三方）
  - 技能发布计数（命名空间、状态）
  - 下载投递模式与回退统计
  - 速率限制触发次数
  - 对象存储访问失败次数
- 监控配置：Prometheus 抓取 Actuator 暴露的 Micrometer 指标端点。

章节来源
- [SkillHubMetrics.java:1-63](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java#L1-L63)
- [prometheus.yml:1-10](file://monitoring/prometheus.yml#L1-L10)

### 前端错误处理与本地化
- 错误封装：统一的 ApiError 类型，保留状态码、服务端消息与消息键，支持本地化解析。
- 本地化策略：优先使用 i18n 资源；若资源不存在则回退到服务端消息或原始键。
- 特殊场景：账户禁用等特定错误键的识别与分支处理，用于引导用户执行下一步操作。

章节来源
- [api-error.ts:1-40](file://web/src/shared/lib/api-error.ts#L1-L40)
- [config.ts:1-30](file://web/src/i18n/config.ts#L1-L30)

### 常见错误场景与处理建议
- 网络错误与超时
  - SSE 超时：返回 204 No Content，保持连接；非 SSE 超时：返回 408 Request Timeout。
  - 建议：客户端在 SSE 场景忽略 204，其他场景按指数退避重试。
- 认证失败
  - OAuth 登录失败：统一归口到失败处理器，按策略重定向至相应页面。
  - 建议：前端在登录页展示本地化错误提示，避免泄露具体失败原因。
- 权限不足
  - 返回 403 Forbidden；记录日志并打点。
  - 建议：前端区分“未登录”与“无权限”，分别引导登录或联系管理员。
- 业务逻辑错误
  - 参数校验失败：返回 400，优先使用本地化消息；若无可用消息则回退到通用错误码。
  - 建议：前端将字段级错误映射到表单控件，提升修复效率。
- 存储访问异常
  - 返回 503 Service Unavailable；记录警告日志并上报指标。
  - 建议：前端提示稍后重试或切换镜像源；后端检查对象存储健康度与配额。

章节来源
- [GlobalExceptionHandler.java:61-113](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L61-L113)
- [OAuth2LoginFailureHandler.java:1-38](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/oauth/OAuth2LoginFailureHandler.java#L1-L38)

### 重复请求保护与幂等
- 幂等拦截器：基于请求头中的请求 ID 与 Redis 标记，拒绝重复的变更请求，避免副作用。
- 建议：客户端在幂等写入场景设置稳定的请求 ID，并在 409/412 等场景下重试。

章节来源
- [IdempotencyInterceptor.java:32-65](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/IdempotencyInterceptor.java#L32-L65)

## 依赖分析
- 组件耦合
  - 全局异常处理器依赖响应工厂、日志脱敏器与指标度量，职责清晰。
  - 异常模型跨模块共享（应用、领域、认证），减少重复实现。
- 外部依赖
  - Micrometer 用于指标采集；Prometheus 用于抓取与告警。
  - i18n 资源用于前后端本地化。

```mermaid
graph LR
Handler["GlobalExceptionHandler"] --> Factory["ApiResponseFactory"]
Handler --> Sanitizer["SensitiveLogSanitizer"]
Handler --> Metrics["SkillHubMetrics"]
Handler --> Resp["ApiResponse"]
Front["前端错误处理"] --> I18n["i18n 配置"]
```

图表来源
- [GlobalExceptionHandler.java:34-44](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L34-L44)
- [ApiResponseFactory.java:1-36](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java#L1-L36)
- [api-error.ts:1-40](file://web/src/shared/lib/api-error.ts#L1-L40)
- [config.ts:1-30](file://web/src/i18n/config.ts#L1-L30)

## 性能考虑
- 异常路径的开销控制：避免在异常处理中进行昂贵操作；必要时延迟或异步处理。
- 日志与指标：仅在必要时记录详细上下文；对高频异常采用采样或阈值控制。
- 前端渲染：本地化资源预加载，减少首屏等待；错误消息尽量短小明确。

## 故障排查指南
- 如何定位一次失败请求
  - 查看后端日志中的请求 ID、HTTP 方法、路径与用户 ID，结合错误码定位问题。
  - 若涉及敏感参数，确认日志已被脱敏。
- 指标与告警
  - 使用 Prometheus 查询相关指标，观察错误率、超时率与存储失败次数。
  - 参考扫描服务告警规则示例，建立自定义告警。
- 常见症状与对策
  - SSE 连接频繁断开：检查是否为超时导致的 204；优化客户端心跳与重连策略。
  - 503 存储不可用：检查对象存储服务健康度与配额；前端提示用户稍后重试。
  - 400 参数错误：核对请求体与字段约束；前端展示具体字段错误。

章节来源
- [GlobalExceptionHandler.java:142-152](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L142-L152)
- [monitoring-guide.md:145-201](file://scanner/docs/monitoring-guide.md#L145-L201)

## 结论
SkillHub 的 API 错误处理通过统一的异常模型、响应格式与全局处理器实现了高内聚、低耦合的错误处理闭环。配合日志脱敏、指标打点与前端本地化，既保障了安全性与可观测性，也提升了用户体验。建议在新增异常类型时遵循现有约定，确保错误码与消息键的一致性与可维护性。

## 附录

### 错误响应格式定义
- 字段
  - code：业务状态码（成功为 0，失败为非 0 错误码）
  - msg：本地化后的错误消息
  - data：错误场景下的数据（通常为 null）
  - timestamp：响应时间戳
  - requestId：请求唯一标识

章节来源
- [ApiResponse.java:1-12](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponse.java#L1-L12)