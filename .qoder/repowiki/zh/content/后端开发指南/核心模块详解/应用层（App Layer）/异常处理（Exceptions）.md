# 异常处理（Exceptions）

<cite>
**本文引用的文件**
- [GlobalExceptionHandler.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java)
- [LocalizedException.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/LocalizedException.java)
- [LocalizedError.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/LocalizedError.java)
- [UnauthorizedException.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/UnauthorizedException.java)
- [LocalizedMessage.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/LocalizedMessage.java)
- [LocalizedDomainException.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/LocalizedDomainException.java)
- [ApiResponseFactory.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java)
- [ApiResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponse.java)
- [ApiAccessDeniedHandler.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/security/ApiAccessDeniedHandler.java)
- [SkillDeleteAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillDeleteAppService.java)
- [config.ts](file://web/src/i18n/config.ts)
- [error-display.ts](file://web/src/shared/lib/error-display.ts)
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
本文件系统性梳理 SkillHub 后端的异常处理机制，覆盖全局异常处理器、自定义异常类型、本地化错误处理与统一响应格式、异常分类与错误码约定、国际化支持、异常传播路径以及调试与最佳实践。目标是帮助开发者在不直接阅读源码的情况下，也能快速理解并正确使用异常处理体系。

## 项目结构
后端异常处理主要分布在以下模块：
- 全局异常处理器：位于应用层，负责捕获各类异常并统一输出平台 API 响应。
- 领域层本地化异常：领域层提供通用的本地化消息契约与异常基类，便于跨模块传递一致的错误信息。
- DTO 层响应工厂：统一生成标准的 API 错误响应体。
- 安全层访问拒绝处理：对鉴权/授权失败进行专门处理。
- 前端国际化配置：前端通过 i18n 初始化资源包，配合后端错误码实现 UI 层本地化展示。

```mermaid
graph TB
subgraph "应用层"
GEH["GlobalExceptionHandler<br/>全局异常处理器"]
UE["UnauthorizedException<br/>未授权异常"]
ARF["ApiResponseFactory<br/>响应工厂"]
end
subgraph "领域层"
LM["LocalizedMessage<br/>本地化消息契约"]
LDE["LocalizedDomainException<br/>领域本地化异常基类"]
end
subgraph "安全层"
AADH["ApiAccessDeniedHandler<br/>访问拒绝处理器"]
end
subgraph "前端"
I18N["i18n 配置<br/>config.ts"]
EDS["错误消息截断工具<br/>error-display.ts"]
end
GEH --> ARF
GEH --> LM
GEH --> LDE
UE --> GEH
AADH --> ARF
I18N --> EDS
```

图表来源
- [GlobalExceptionHandler.java:30-171](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L30-L171)
- [ApiResponseFactory.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java)
- [LocalizedMessage.java:7-11](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/LocalizedMessage.java#L7-L11)
- [LocalizedDomainException.java:6-26](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/LocalizedDomainException.java#L6-L26)
- [ApiAccessDeniedHandler.java:47-47](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/security/ApiAccessDeniedHandler.java#L47-L47)
- [config.ts:12-28](file://web/src/i18n/config.ts#L12-L28)
- [error-display.ts:1-18](file://web/src/shared/lib/error-display.ts#L1-L18)

章节来源
- [GlobalExceptionHandler.java:30-171](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L30-L171)
- [ApiResponseFactory.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java)
- [LocalizedMessage.java:7-11](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/LocalizedMessage.java#L7-L11)
- [LocalizedDomainException.java:6-26](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/LocalizedDomainException.java#L6-L26)
- [ApiAccessDeniedHandler.java:47-47](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/security/ApiAccessDeniedHandler.java#L47-L47)
- [config.ts:12-28](file://web/src/i18n/config.ts#L12-L28)
- [error-display.ts:1-18](file://web/src/shared/lib/error-display.ts#L1-L18)

## 核心组件
- 全局异常处理器：以 Spring @RestControllerAdvice 形式存在，集中捕获应用、认证、领域与基础设施等异常，并统一转换为平台 JSON API 错误响应。
- 本地化异常基类：应用层与领域层分别提供本地化异常契约与基类，确保异常携带可国际化的消息码与参数。
- 响应工厂：封装统一的错误响应体构造逻辑，保证前后端交互的一致性。
- 访问拒绝处理器：对 Spring Security 的访问拒绝场景进行专门处理，返回统一错误码。
- 前端国际化：初始化多语言资源，结合后端错误码在 UI 层渲染本地化提示。

章节来源
- [GlobalExceptionHandler.java:30-171](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L30-L171)
- [LocalizedException.java:8-31](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/LocalizedException.java#L8-L31)
- [LocalizedError.java:9-11](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/LocalizedError.java#L9-L11)
- [LocalizedMessage.java:7-11](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/LocalizedMessage.java#L7-L11)
- [LocalizedDomainException.java:6-26](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/LocalizedDomainException.java#L6-L26)
- [ApiResponseFactory.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java)
- [ApiAccessDeniedHandler.java:47-47](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/security/ApiAccessDeniedHandler.java#L47-L47)
- [config.ts:12-28](file://web/src/i18n/config.ts#L12-L28)

## 架构总览
下图展示了从控制器到异常处理器再到统一响应的调用链路，以及异常分类与错误码映射关系。

```mermaid
sequenceDiagram
participant C as "控制器"
participant S as "Spring MVC"
participant G as "全局异常处理器"
participant F as "响应工厂"
participant R as "客户端"
C->>S : "触发业务逻辑"
S-->>C : "抛出异常"
S->>G : "进入全局异常处理"
G->>G : "根据异常类型选择处理分支"
G->>F : "构造统一错误响应"
F-->>G : "返回响应体"
G-->>R : "HTTP 响应(含错误码与消息码)"
```

图表来源
- [GlobalExceptionHandler.java:46-140](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L46-L140)
- [ApiResponseFactory.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java)

## 详细组件分析

### 全局异常处理器（GlobalExceptionHandler）
- 职责：集中捕获并处理应用层、认证层、领域层与基础设施层的异常；记录日志并输出统一的 JSON API 错误响应。
- 关键处理分支：
  - 应用层本地化异常：将异常状态与消息码透传至响应工厂。
  - 领域层本地化异常：将异常状态码转换为 HTTP 状态后交由响应工厂。
  - 认证流程异常：将异常状态映射为 HTTP 状态。
  - 参数校验异常：提取首个字段或全局错误消息，若为空则回退为通用 badRequest 错误码。
  - 非法参数、禁止访问、存储访问失败、异步请求超时等：分别映射到对应错误码。
  - 未捕获异常：记录错误日志并返回内部错误。
- 日志与指标：记录请求上下文（如请求 ID、方法、路径、用户），并对存储访问失败进行指标计数。
- 用户识别：从请求主体中解析当前用户标识，匿名用户以特定标识表示。

```mermaid
flowchart TD
Start(["进入异常处理"]) --> Type{"异常类型？"}
Type --> |应用本地化异常| App["提取状态与消息码"]
Type --> |领域本地化异常| Dom["转换状态码后处理"]
Type --> |认证流程异常| Auth["提取状态并处理"]
Type --> |参数校验异常| Val["提取字段/全局错误或回退"]
Type --> |非法参数/禁止访问| Sec["按错误码处理"]
Type --> |存储访问异常| Sto["记录指标并告警"]
Type --> |异步请求超时| Timeout["SSE 路径特殊处理"]
Type --> |其他异常| Other["记录错误并返回内部错误"]
App --> Render["调用响应工厂生成错误响应"]
Dom --> Render
Auth --> Render
Val --> Render
Sec --> Render
Sto --> Render
Timeout --> Render
Other --> Render
Render --> End(["返回 HTTP 响应"])
```

图表来源
- [GlobalExceptionHandler.java:46-140](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L46-L140)

章节来源
- [GlobalExceptionHandler.java:30-171](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L30-L171)

### 自定义异常类型与分类
- 应用层本地化异常基类与接口
  - LocalizedError：定义了异常必须提供的消息码与参数，以及对应的 HTTP 状态。
  - LocalizedException：应用层异常的抽象基类，继承运行时异常并实现本地化契约。
  - UnauthorizedException：典型应用异常，明确映射为 401 未授权。
- 领域层本地化异常基类与接口
  - LocalizedMessage：领域层异常的本地化契约，要求提供消息码与参数。
  - LocalizedDomainException：领域层异常的抽象基类，继承运行时异常并实现本地化契约，同时暴露整型状态码。
- 分类与传播
  - 控制器或服务层抛出应用/领域本地化异常时，会被全局异常处理器识别并按状态码与消息码渲染。
  - 若出现非预期异常，将被兜底处理并记录错误日志。

```mermaid
classDiagram
class LocalizedMessage {
+messageCode() String
+messageArgs() Object[]
}
class LocalizedError {
+status() HttpStatus
}
class LocalizedDomainException {
+messageCode() String
+messageArgs() Object[]
+statusCode() int
}
class LocalizedException {
+messageCode() String
+messageArgs() Object[]
+status() HttpStatus
}
class UnauthorizedException {
+status() HttpStatus
}
LocalizedDomainException ..|> LocalizedMessage
LocalizedException ..|> LocalizedError
LocalizedError <|-- LocalizedDomainException
LocalizedException <|-- UnauthorizedException
```

图表来源
- [LocalizedError.java:9-11](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/LocalizedError.java#L9-L11)
- [LocalizedException.java:8-31](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/LocalizedException.java#L8-L31)
- [UnauthorizedException.java:8-18](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/UnauthorizedException.java#L8-L18)
- [LocalizedMessage.java:7-11](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/LocalizedMessage.java#L7-L11)
- [LocalizedDomainException.java:6-26](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/LocalizedDomainException.java#L6-L26)

章节来源
- [LocalizedError.java:9-11](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/LocalizedError.java#L9-L11)
- [LocalizedException.java:8-31](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/LocalizedException.java#L8-L31)
- [UnauthorizedException.java:8-18](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/UnauthorizedException.java#L8-L18)
- [LocalizedMessage.java:7-11](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/LocalizedMessage.java#L7-L11)
- [LocalizedDomainException.java:6-26](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/LocalizedDomainException.java#L6-L26)

### 统一响应格式与错误码
- 响应体构造：通过响应工厂将 HTTP 状态码与消息码（及参数）组合为统一的 API 错误响应体。
- 错误码约定（示例）：
  - 请求无效/参数校验失败：badRequest
  - 权限不足/禁止访问：forbidden
  - 未授权：unauthorized
  - 请求超时：request.timeout
  - 内部错误：internal
  - 存储不可用：storage.unavailable
- 前端展示：前端 i18n 初始化注册中英文资源包，UI 层根据错误码与当前语言显示本地化文案；同时提供错误消息长度截断工具，避免过长文本影响界面。

章节来源
- [ApiResponseFactory.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java)
- [ApiResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponse.java)
- [GlobalExceptionHandler.java:61-140](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L61-L140)
- [config.ts:12-28](file://web/src/i18n/config.ts#L12-L28)
- [error-display.ts:1-18](file://web/src/shared/lib/error-display.ts#L1-L18)

### 国际化支持
- 后端：异常消息码与参数由异常对象提供，全局异常处理器将其透传给响应工厂，最终由前端根据当前语言解析对应文案。
- 前端：i18n 初始化配置注册中英文资源包，检测顺序优先本地存储语言设置，其次浏览器语言，回退语言为英语；React 侧通过插件完成绑定，避免 HTML 转义，保证富文本渲染。

章节来源
- [config.ts:12-28](file://web/src/i18n/config.ts#L12-L28)

### 异常传播机制与最佳实践
- 传播路径：控制器/服务层抛出本地化异常 → Spring 拦截 → 全局异常处理器匹配分支 → 统一响应工厂 → 返回 HTTP 响应。
- 最佳实践：
  - 在业务层抛出应用/领域本地化异常，明确错误码与参数，避免直接抛出通用异常。
  - 对于鉴权/授权失败，使用专用异常或访问拒绝处理器，确保返回一致的错误码。
  - 对外部依赖（如对象存储）失败，抛出基础设施异常并记录指标，便于监控与告警。
  - 在日志中保留请求上下文（请求 ID、方法、路径、用户），便于问题定位。

章节来源
- [GlobalExceptionHandler.java:46-140](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L46-L140)
- [ApiAccessDeniedHandler.java:47-47](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/security/ApiAccessDeniedHandler.java#L47-L47)
- [SkillDeleteAppService.java:115-115](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillDeleteAppService.java#L115-L115)

## 依赖分析
- 全局异常处理器依赖：
  - 响应工厂：用于构造统一错误响应体。
  - 敏感日志清洗器：对请求路径等敏感信息进行脱敏处理。
  - 指标统计：对存储访问失败进行指标计数。
- 异常类型依赖：
  - 应用层异常实现本地化错误契约，领域层异常实现本地化消息契约，二者均被全局异常处理器识别。
- 前后端依赖：
  - 前端 i18n 资源包与后端错误码一一对应，UI 层根据当前语言解析文案。

```mermaid
graph LR
GEH["GlobalExceptionHandler"] --> ARF["ApiResponseFactory"]
GEH --> SAN["SensitiveLogSanitizer"]
GEH --> MET["SkillHubMetrics"]
GEH --> LE["LocalizedException"]
GEH --> LDE["LocalizedDomainException"]
GEH --> AFE["AuthFlowException"]
FE["前端 i18n"] --> UI["UI 展示"]
ARF --> RESP["统一响应体"]
RESP --> FE
```

图表来源
- [GlobalExceptionHandler.java:34-44](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L34-L44)
- [ApiResponseFactory.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java)
- [config.ts:12-28](file://web/src/i18n/config.ts#L12-L28)

章节来源
- [GlobalExceptionHandler.java:34-44](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L34-L44)
- [ApiResponseFactory.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java)
- [config.ts:12-28](file://web/src/i18n/config.ts#L12-L28)

## 性能考虑
- 异常处理路径应尽量轻量：避免在异常处理器中执行重逻辑，优先使用工厂与日志记录。
- 对存储访问失败进行指标计数，有助于及时发现基础设施瓶颈。
- SSE 超时场景返回空内容，减少不必要的响应体传输。

章节来源
- [GlobalExceptionHandler.java:115-126](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L115-L126)

## 故障排查指南
- 如何确认错误码是否正确：
  - 查看全局异常处理器的错误码映射分支，核对异常类型与对应的消息码。
  - 检查响应工厂的错误响应构造逻辑，确保状态码与消息码一致。
- 如何验证国际化：
  - 在前端 i18n 配置中确认资源包已注册，且回退语言设置合理。
  - 在 UI 层检查错误码与当前语言是否匹配。
- 如何定位未捕获异常：
  - 查看全局异常处理器的兜底分支，确认错误日志是否包含请求上下文（请求 ID、方法、路径、用户）。
- 如何处理鉴权/授权失败：
  - 使用访问拒绝处理器返回统一错误码，避免混用不同错误码。
- 如何处理存储访问失败：
  - 确认异常类型为基础设施异常，检查指标计数与告警策略。

章节来源
- [GlobalExceptionHandler.java:46-140](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L46-L140)
- [ApiAccessDeniedHandler.java:47-47](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/security/ApiAccessDeniedHandler.java#L47-L47)
- [config.ts:12-28](file://web/src/i18n/config.ts#L12-L28)

## 结论
该异常处理体系通过“异常分类 + 本地化消息码 + 统一响应工厂”的设计，实现了跨模块一致的错误表达与展示。全局异常处理器承担了集中治理职责，结合领域层本地化契约与前端 i18n，形成从前端到后端的完整错误闭环。遵循本文档的最佳实践与排查步骤，可在保证一致性的同时提升可观测性与用户体验。

## 附录
- 常见错误码参考（示例）
  - 请求无效/参数校验失败：badRequest
  - 权限不足/禁止访问：forbidden
  - 未授权：unauthorized
  - 请求超时：request.timeout
  - 内部错误：internal
  - 存储不可用：storage.unavailable
- 相关实现位置
  - 全局异常处理器：[GlobalExceptionHandler.java:46-140](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java#L46-L140)
  - 应用层本地化异常基类：[LocalizedException.java:8-31](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/LocalizedException.java#L8-L31)
  - 领域层本地化异常基类：[LocalizedDomainException.java:6-26](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/LocalizedDomainException.java#L6-L26)
  - 响应工厂：[ApiResponseFactory.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java)
  - 前端国际化配置：[config.ts:12-28](file://web/src/i18n/config.ts#L12-L28)