# API设计规范

<cite>
**本文引用的文件**
- [SkillhubApplication.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/SkillhubApplication.java)
- [BaseApiController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java)
- [ApiResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponse.java)
- [ApiResponseFactory.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java)
- [HealthController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/HealthController.java)
- [RouteSecurityPolicyRegistry.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java)
- [pom.xml（skillhub-app）](file://server/skillhub-app/pom.xml)
- [pom.xml（skillhub-auth）](file://server/skillhub-auth/pom.xml)
- [run-dev-app.sh](file://server/scripts/run-dev-app.sh)
- [swagger-ui界面](file://server/skillhub-app/src/main/resources/static/swagger-ui/index.html)
- [v3/api-docs端点](file://server/skillhub-app/src/main/resources/static/swagger-ui/index.html)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 引言
本规范面向SkillHub后端REST API的设计与实现，系统性阐述HTTP接口设计原则、URL路径规范、资源命名约定；统一请求/响应数据传输对象（DTO）的设计模式、字段定义与国际化消息映射；错误码体系与异常处理机制；认证授权策略、API版本控制与速率限制；请求拦截器/过滤器链与中间件；OpenAPI规范生成与API文档自动化；以及性能优化、缓存策略与监控指标。本文所有技术细节均基于仓库中现有实现进行归纳总结。

## 项目结构
后端采用多模块Maven工程组织，核心应用模块为skillhub-app，负责Web层、OpenAPI文档、Actuator监控等；认证模块skillhub-auth提供安全策略与路由权限注册；其他领域模块如skillhub-domain、skillhub-search、skillhub-notification、skillhub-storage等通过依赖注入在应用层协同工作。

```mermaid
graph TB
subgraph "应用层"
APP["skillhub-app<br/>Spring Boot 应用"]
SWAGGER["OpenAPI/Swagger UI"]
ACT["Actuator 指标"]
end
subgraph "认证与安全"
AUTH["skillhub-auth<br/>路由安全策略"]
end
subgraph "领域与基础设施"
DOMAIN["skillhub-domain"]
SEARCH["skillhub-search"]
NOTI["skillhub-notification"]
INFRA["skillhub-infra"]
STORAGE["skillhub-storage"]
end
APP --> AUTH
APP --> DOMAIN
APP --> SEARCH
APP --> NOTI
APP --> INFRA
APP --> STORAGE
APP --> SWAGGER
APP --> ACT
```

图表来源
- [pom.xml（skillhub-app）:16-54](file://server/skillhub-app/pom.xml#L16-L54)
- [pom.xml（skillhub-auth）:32-52](file://server/skillhub-auth/pom.xml#L32-L52)

章节来源
- [SkillhubApplication.java:12-18](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/SkillhubApplication.java#L12-L18)
- [pom.xml（skillhub-app）:16-54](file://server/skillhub-app/pom.xml#L16-L54)
- [pom.xml（skillhub-auth）:32-52](file://server/skillhub-auth/pom.xml#L32-L52)

## 核心组件
- 统一响应工厂与DTO
  - ApiResponse：标准化响应载体，包含状态码、消息、数据、时间戳与请求ID。
  - ApiResponseFactory：负责根据消息编码解析本地化消息，填充响应体与时间戳，并从MDC获取请求ID。
  - BaseApiController：控制器基类，集中提供ok方法以返回标准响应。
- 健康检查端点
  - HealthController：提供/health健康检查，返回统一响应格式。
- 认证授权策略
  - RouteSecurityPolicyRegistry：集中注册各路由的访问控制策略（允许匿名、需认证、角色限定等），并声明公开端点（如Swagger UI、健康检查、Well-Known等）。

章节来源
- [ApiResponse.java:5-11](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponse.java#L5-L11)
- [ApiResponseFactory.java:22-34](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java#L22-L34)
- [BaseApiController.java:17-19](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java#L17-L19)
- [HealthController.java:21-24](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/HealthController.java#L21-L24)
- [RouteSecurityPolicyRegistry.java:27-43](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java#L27-L43)

## 架构总览
SkillHub后端采用Spring Boot微服务风格，应用层通过OpenAPI/Swagger UI暴露API文档，Actuator导出Prometheus指标，认证模块集中管理路由级安全策略，领域模块通过依赖注入协作完成业务能力。

```mermaid
graph TB
C["客户端"] --> GW["网关/反向代理"]
GW --> APP["skillhub-app"]
APP --> AUTH["认证与安全策略"]
APP --> DOMAIN["领域服务"]
APP --> SEARCH["搜索服务"]
APP --> NOTI["通知服务"]
APP --> INFRA["基础设施"]
APP --> STORAGE["存储服务"]
APP --> SWAG["OpenAPI/Swagger UI"]
APP --> MET["Actuator/Prometheus"]
```

图表来源
- [pom.xml（skillhub-app）:30-33](file://server/skillhub-app/pom.xml#L30-L33)
- [pom.xml（skillhub-app）:23-28](file://server/skillhub-app/pom.xml#L23-L28)
- [RouteSecurityPolicyRegistry.java:27-43](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java#L27-L43)

## 详细组件分析

### 统一响应与DTO设计
- 设计原则
  - 固定结构：code、msg、data、timestamp、requestId。
  - 国际化消息：通过MessageSource按当前Locale解析messageCode。
  - 请求追踪：从MDC提取requestId，便于日志与链路追踪。
  - 类型安全：使用泛型ApiResponse<T>承载不同数据类型。
- 字段定义
  - code：整数错误码，成功通常为0，失败由工厂方法或显式错误方法设置。
  - msg：本地化后的提示文本。
  - data：任意数据载体，成功时承载业务数据，失败时为null。
  - timestamp：响应生成时间（UTC）。
  - requestId：请求唯一标识，用于跨服务追踪。
- 验证规则
  - 成功响应：code=0，msg应为成功消息编码对应文本。
  - 失败响应：code非0，msg为错误消息编码对应文本或直接传入的错误文本。
  - 时间戳与requestId：由工厂自动填充，确保一致性。

```mermaid
classDiagram
class ApiResponse {
+int code
+String msg
+T data
+Instant timestamp
+String requestId
}
class ApiResponseFactory {
+ok(messageCode, data, args) ApiResponse
+error(code, messageCode, args) ApiResponse
+errorMessage(code, msg) ApiResponse
}
class BaseApiController {
+ok(messageCode, data, args) ApiResponse
}
ApiResponseFactory --> ApiResponse : "构造"
BaseApiController --> ApiResponseFactory : "依赖"
```

图表来源
- [ApiResponse.java:5-11](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponse.java#L5-L11)
- [ApiResponseFactory.java:22-34](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java#L22-L34)
- [BaseApiController.java:17-19](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java#L17-L19)

章节来源
- [ApiResponse.java:5-11](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponse.java#L5-L11)
- [ApiResponseFactory.java:22-34](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java#L22-L34)
- [BaseApiController.java:17-19](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java#L17-L19)

### 认证授权与路由安全策略
- 策略注册
  - 公开端点：/api/v1/auth/direct/login、/api/v1/auth/local/**、/api/v1/auth/device/**、/api/v1/check、/actuator/health、/v3/api-docs/**、/swagger-ui/**、/.well-known/**。
  - 需认证端点：如星标/评分相关GET接口要求已认证。
  - 角色端点：/actuator/prometheus仅限SUPER_ADMIN、AUDITOR。
- 实施方式
  - 通过RouteSecurityPolicyRegistry集中声明，结合Spring Security实现。
  - Swagger UI与OpenAPI文档端点默认放行，便于开发者调试。

```mermaid
flowchart TD
A["请求到达"] --> B{"是否为公开端点？"}
B --> |是| C["直接放行"]
B --> |否| D{"是否需要认证？"}
D --> |是| E{"是否满足角色要求？"}
E --> |是| F["放行"]
E --> |否| G["拒绝访问"]
D --> |否| G
```

图表来源
- [RouteSecurityPolicyRegistry.java:27-43](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java#L27-L43)

章节来源
- [RouteSecurityPolicyRegistry.java:27-43](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java#L27-L43)

### OpenAPI规范与文档生成
- 依赖启用
  - springdoc-openapi-starter-webmvc-ui在skillhub-app中引入，自动暴露OpenAPI JSON与Swagger UI。
- 文档端点
  - v3/api-docs：OpenAPI JSON规范。
  - swagger-ui：交互式API文档界面。
- 自动化
  - 通过Maven插件与依赖配置，无需手写大量注解即可生成文档。

```mermaid
sequenceDiagram
participant Dev as "开发者"
participant App as "skillhub-app"
participant OpenAPI as "OpenAPI JSON"
participant UI as "Swagger UI"
Dev->>App : 访问 /v3/api-docs
App-->>Dev : 返回 OpenAPI JSON
Dev->>App : 访问 /swagger-ui
App-->>Dev : 返回 Swagger UI 页面
```

图表来源
- [pom.xml（skillhub-app）:30-33](file://server/skillhub-app/pom.xml#L30-L33)
- [swagger-ui界面](file://server/skillhub-app/src/main/resources/static/swagger-ui/index.html)
- [v3/api-docs端点](file://server/skillhub-app/src/main/resources/static/swagger-ui/index.html)

章节来源
- [pom.xml（skillhub-app）:30-33](file://server/skillhub-app/pom.xml#L30-L33)

### 健康检查与运行时信息
- 健康端点
  - GET /api/v1/health：返回统一响应，消息体包含“UP”。
- 运行时监控
  - Actuator启用，Prometheus指标注册，便于Kubernetes与监控系统采集。

```mermaid
sequenceDiagram
participant Probe as "探针/客户端"
participant Ctrl as "HealthController"
participant Resp as "ApiResponseFactory"
Probe->>Ctrl : GET /api/v1/health
Ctrl->>Resp : ok("response.success.health", MessageResponse("UP"))
Resp-->>Probe : ApiResponse{code=0, msg=本地化文本, data={text : "UP"}}
```

图表来源
- [HealthController.java:21-24](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/HealthController.java#L21-L24)
- [ApiResponseFactory.java:22-25](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java#L22-L25)

章节来源
- [HealthController.java:21-24](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/HealthController.java#L21-L24)
- [pom.xml（skillhub-app）:23-28](file://server/skillhub-app/pom.xml#L23-L28)

### 开发与部署脚本
- run-dev-app.sh
  - 打包应用并以JAR方式启动，默认激活profile为local，便于本地开发调试。

章节来源
- [run-dev-app.sh:10-18](file://server/scripts/run-dev-app.sh#L10-L18)

## 依赖分析
- 技术栈与模块耦合
  - skillhub-app依赖认证、领域、搜索、通知、基础设施与存储模块，形成清晰的分层与职责分离。
  - 认证模块独立于应用层，通过策略注册实现路由级安全控制。
- 外部依赖
  - OpenAPI/Swagger UI：springdoc-openapi-starter-webmvc-ui。
  - 监控：Micrometer + Prometheus。
  - Redis：Spring Session与Redisson用于会话与分布式能力。

```mermaid
graph LR
APP["skillhub-app"] --> AUTH["skillhub-auth"]
APP --> DOMAIN["skillhub-domain"]
APP --> SEARCH["skillhub-search"]
APP --> NOTI["skillhub-notification"]
APP --> INFRA["skillhub-infra"]
APP --> STORAGE["skillhub-storage"]
APP -.-> OPENAPI["springdoc-openapi"]
APP -.-> PROM["micrometer-registry-prometheus"]
APP -.-> REDIS["spring-session-data-redis / redisson"]
```

图表来源
- [pom.xml（skillhub-app）:30-33](file://server/skillhub-app/pom.xml#L30-L33)
- [pom.xml（skillhub-app）:23-28](file://server/skillhub-app/pom.xml#L23-L28)
- [pom.xml（skillhub-app）:74-84](file://server/skillhub-app/pom.xml#L74-L84)

章节来源
- [pom.xml（skillhub-app）:16-54](file://server/skillhub-app/pom.xml#L16-L54)
- [pom.xml（skillhub-auth）:32-52](file://server/skillhub-auth/pom.xml#L32-L52)

## 性能考虑
- 缓存策略
  - 使用Redis作为会话存储与分布式缓存基础，结合Redisson提升并发与可靠性。
- 指标与可观测性
  - 启用Actuator与Prometheus，导出JVM、应用与业务指标，便于容量规划与问题定位。
- 资源命名与URL规范
  - 采用层级化资源命名与REST风格路径，避免过深嵌套，保持语义清晰与可扩展性。
- 错误处理与重试
  - 统一错误码与消息，前端可据此做幂等与重试策略；对瞬时错误采用指数退避。

## 故障排查指南
- 健康检查
  - 通过/health确认服务存活与基本依赖可用。
- 日志与追踪
  - 通过requestId在日志中串联一次请求全链路调用。
- OpenAPI/Swagger
  - 通过/v3/api-docs与/swagger-ui核对接口契约与参数示例。
- 认证问题
  - 检查RouteSecurityPolicyRegistry中的路由策略，确认端点是否被正确放行或受保护。

章节来源
- [HealthController.java:21-24](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/HealthController.java#L21-L24)
- [RouteSecurityPolicyRegistry.java:27-43](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java#L27-L43)

## 结论
本规范基于SkillHub现有实现，建立了统一的API设计与实现框架：标准化响应、集中式认证授权策略、OpenAPI文档自动化、健康检查与监控指标。建议在后续迭代中补充速率限制、幂等性保障与更细粒度的错误码体系，以进一步完善生产级API治理。

## 附录

### HTTP接口设计原则与URL路径规范
- 路径层级
  - 采用/版本/资源/资源ID/子资源/子资源ID的层级结构，保持REST风格与可读性。
- 动词与动作
  - 使用标准HTTP动词表达动作，如GET查询、POST创建、PUT更新、DELETE删除。
- 查询参数
  - 使用查询参数进行筛选、排序与分页，参数名语义明确且遵循小驼峰命名。
- 版本控制
  - 通过URL前缀进行版本隔离，如/api/v1，便于平滑演进与向后兼容。

### 资源命名约定
- 单复数
  - 资源使用复数形式，如/skills、/namespaces。
- 命名一致性
  - 采用小驼峰或短横线分隔，保持跨模块一致。
- 子资源
  - 子资源通过斜杠连接，如/skills/{skillId}/versions。

### DTO设计模式与验证规则
- 设计模式
  - 使用不可变记录类（record）承载响应数据，保证线程安全与简洁性。
  - 通过ApiResponseFactory集中处理消息解析与响应组装。
- 验证规则
  - 成功：code=0；失败：code≠0。
  - 消息：优先使用messageCode，支持国际化；必要时可直接传入错误文本。
  - 时间戳与requestId：由工厂自动填充，确保一致性与可追踪性。

### 错误码体系与异常处理
- 错误码
  - 成功：0；失败：正整数或负整数，具体范围与含义由业务模块约定并在API文档中明确。
- 异常处理
  - 建议在控制器层捕获业务异常并转换为统一错误响应，保留原始异常以便日志追踪。
- 国际化
  - 通过MessageSource与Locale上下文实现消息本地化，确保多语言环境一致体验。

### 认证授权机制
- 登录与会话
  - 支持多种登录方式（直登、本地、设备），会话持久化与分布式共享基于Redis。
- 授权策略
  - 通过RouteSecurityPolicyRegistry集中声明路由级访问控制，公开端点与受保护端点清晰分离。
- 角色与权限
  - 对敏感端点（如Prometheus指标）限定角色，确保运维与审计安全。

### API版本控制策略
- 版本前缀
  - 采用/api/v1作为当前版本入口，未来升级至/api/v2时保持向后兼容或提供迁移指引。
- 文档同步
  - OpenAPI JSON与Swagger UI随版本同步更新，确保契约一致性。

### 速率限制实现
- 建议方案
  - 在网关或应用层集成限流组件（如基于Redis的令牌桶），针对不同端点设置QPS阈值。
  - 将限流状态纳入响应头（如X-RateLimit-Limit、X-RateLimit-Remaining），便于客户端感知与退避。

### 请求拦截器、过滤器链与中间件
- 拦截器
  - 可在Spring MVC拦截器中注入请求ID、日志上下文与安全校验。
- 过滤器链
  - 通过Servlet Filter实现CORS、跨站防护与请求预处理。
- 中间件
  - 在Spring WebFlux场景下可使用WebFilter；在当前同步阻塞实现中，建议通过拦截器与过滤器组合满足需求。

### OpenAPI规范文档生成与API文档自动化
- 生成与暴露
  - 通过springdoc-openapi-starter-webmvc-ui自动扫描控制器生成OpenAPI JSON与Swagger UI。
- 文档维护
  - 保持控制器注解与实际实现一致，避免契约漂移；定期校验/v3/api-docs与/swagger-ui。

### 客户端SDK开发指南
- 生成与集成
  - 基于OpenAPI JSON生成客户端SDK（如使用openapi-generator），封装统一错误处理与重试逻辑。
- 幂等性
  - 对写操作提供幂等键与去重策略，结合服务端幂等性表单或业务ID实现。
- 本地化
  - SDK内部支持多语言消息解析，与后端MessageSource保持一致。