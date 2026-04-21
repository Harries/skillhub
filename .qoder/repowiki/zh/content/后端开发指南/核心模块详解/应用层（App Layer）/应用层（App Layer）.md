# 应用层（App Layer）

<cite>
**本文引用的文件**
- [BaseApiController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java)
- [AuthContextFilter.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/AuthContextFilter.java)
- [RequestIdFilter.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestIdFilter.java)
- [RequestLoggingFilter.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestLoggingFilter.java)
- [NotificationEventListener.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java)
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
本文件聚焦于应用层（App Layer）的技术实现与最佳实践，覆盖控制器（Controller）、服务层（Service）在应用层的封装方式、过滤器（Filter）链、监听器（Listener）与异步通知、指标监控与限流策略等主题。文档以可操作的方式呈现设计思想与实现要点，并通过图示帮助读者快速理解各组件之间的交互关系。

## 项目结构
应用层位于后端模块 skillhub-app 中，主要由以下层次构成：
- 控制器层：统一响应工厂封装、REST API 端点入口
- 过滤器链：请求 ID 注入、日志记录、认证上下文投影
- 事件监听：基于事务事件的异步通知分发
- 服务层：应用服务封装业务流程（在应用层进行编排与调用）

```mermaid
graph TB
subgraph "应用层App Layer"
Ctl["控制器层<br/>BaseApiController 及各业务控制器"]
Filt["过滤器链<br/>RequestIdFilter → RequestLoggingFilter → AuthContextFilter"]
EvL["事件监听<br/>NotificationEventListener"]
Svc["服务层应用服务<br/>由控制器调用"]
end
Client["客户端"] --> Filt
Filt --> Ctl
Ctl --> Svc
Svc --> EvL
```

图表来源
- [BaseApiController.java:1-21](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java#L1-L21)
- [RequestIdFilter.java:1-45](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestIdFilter.java#L1-L45)
- [RequestLoggingFilter.java:1-114](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestLoggingFilter.java#L1-L114)
- [AuthContextFilter.java:1-125](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/AuthContextFilter.java#L1-L125)
- [NotificationEventListener.java:1-225](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java#L1-L225)

章节来源
- [BaseApiController.java:1-21](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java#L1-L21)
- [RequestIdFilter.java:1-45](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestIdFilter.java#L1-L45)
- [RequestLoggingFilter.java:1-114](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestLoggingFilter.java#L1-L114)
- [AuthContextFilter.java:1-125](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/AuthContextFilter.java#L1-L125)
- [NotificationEventListener.java:1-225](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java#L1-L225)

## 核心组件
- 控制器基类：集中提供标准响应构造能力，避免重复样板代码
- 过滤器链：确保请求具备唯一标识、统一日志格式与认证上下文
- 事件监听：基于事务事件的异步通知，解耦领域事件与通知分发
- 服务层：应用服务负责业务编排与事务边界管理（在应用层进行调用）

章节来源
- [BaseApiController.java:17-20](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java#L17-L20)
- [RequestIdFilter.java:27-43](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestIdFilter.java#L27-L43)
- [RequestLoggingFilter.java:34-56](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestLoggingFilter.java#L34-L56)
- [AuthContextFilter.java:54-85](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/AuthContextFilter.java#L54-L85)
- [NotificationEventListener.java:48-49](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java#L48-L49)

## 架构总览
应用层通过过滤器链完成横切关注点（请求追踪、日志、认证上下文），控制器负责 REST API 的输入输出与响应标准化，服务层承载业务逻辑与事务管理，事件监听器在事务提交后异步派发通知。

```mermaid
sequenceDiagram
participant 客户端 as "客户端"
participant 请求ID过滤器 as "RequestIdFilter"
participant 日志过滤器 as "RequestLoggingFilter"
participant 认证上下文过滤器 as "AuthContextFilter"
participant 控制器 as "控制器"
participant 服务层 as "应用服务"
participant 事件监听 as "NotificationEventListener"
客户端->>请求ID过滤器 : 发起请求
请求ID过滤器->>请求ID过滤器 : 注入/透传 X-Request-Id
请求ID过滤器->>日志过滤器 : 继续过滤链
日志过滤器->>日志过滤器 : 缓存请求/响应体
日志过滤器->>认证上下文过滤器 : 继续过滤链
认证上下文过滤器->>认证上下文过滤器 : 投影用户ID与命名空间角色
认证上下文过滤器->>控制器 : 放行到控制器
控制器->>服务层 : 调用应用服务执行业务
服务层-->>事件监听 : 触发领域事件事务内
事件监听-->>事件监听 : 事务提交后异步派发通知
服务层-->>控制器 : 返回结果
控制器-->>客户端 : 标准化响应
日志过滤器->>日志过滤器 : 记录请求耗时与摘要
```

图表来源
- [RequestIdFilter.java:27-43](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestIdFilter.java#L27-L43)
- [RequestLoggingFilter.java:34-56](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestLoggingFilter.java#L34-L56)
- [AuthContextFilter.java:54-85](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/AuthContextFilter.java#L54-L85)
- [NotificationEventListener.java:48-49](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java#L48-L49)

## 详细组件分析

### 控制器（Controller）与响应标准化
- 设计要点
  - 基类集中提供响应工厂访问，控制器仅需关注业务数据组装与消息码
  - 通过统一的 ok(...) 方法返回标准化响应，便于前端与测试一致处理
- 实现路径
  - 响应工厂注入与 ok(...) 封装：[BaseApiController.java:13-19](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java#L13-L19)

```mermaid
classDiagram
class BaseApiController {
- responseFactory
+ ok(messageCode, data, args) ApiResponse
}
```

图表来源
- [BaseApiController.java:9-20](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java#L9-L20)

章节来源
- [BaseApiController.java:13-19](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java#L13-L19)

### 过滤器链（Filter Chain）
- 请求 ID 追踪
  - 在请求头缺失或为空时生成 UUID 并写回响应头；使用 MDC 传递请求上下文
  - 顺序最高优先级，保证后续组件可见请求 ID
  - 实现路径：[RequestIdFilter.java:27-43](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestIdFilter.java#L27-L43)
- 请求日志记录
  - 缓存请求/响应体，记录方法、URL、状态码、耗时、远端地址、UA、内容类型与请求体摘要
  - 对特定前缀（如健康检查、静态资源）跳过日志，降低噪音
  - 实现路径：[RequestLoggingFilter.java:34-56](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestLoggingFilter.java#L34-L56)
- 认证上下文投影
  - 仅对需要安全策略的路由进行上下文投影，提取用户 ID 与命名空间角色映射
  - 活跃用户校验：若用户非活跃则清除认证上下文并返回未授权
  - 实现路径：[AuthContextFilter.java:54-85](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/AuthContextFilter.java#L54-L85)

```mermaid
flowchart TD
Start(["进入过滤器链"]) --> ReqId["设置/透传请求ID"]
ReqId --> Log["缓存请求/响应体并记录摘要"]
Log --> Auth{"是否需要投影认证上下文？"}
Auth --> |否| Next["放行到控制器"]
Auth --> |是| CheckUser["校验用户是否活跃"]
CheckUser --> Active{"活跃？"}
Active --> |否| Unauth["清理认证上下文并返回未授权"]
Active --> |是| Proj["投影用户ID与命名空间角色"]
Proj --> Next
Unauth --> End(["结束"])
Next --> End
```

图表来源
- [RequestIdFilter.java:27-43](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestIdFilter.java#L27-L43)
- [RequestLoggingFilter.java:34-56](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestLoggingFilter.java#L34-L56)
- [AuthContextFilter.java:54-85](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/AuthContextFilter.java#L54-L85)

章节来源
- [RequestIdFilter.java:27-43](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestIdFilter.java#L27-L43)
- [RequestLoggingFilter.java:34-56](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestLoggingFilter.java#L34-L56)
- [AuthContextFilter.java:54-85](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/AuthContextFilter.java#L54-L85)

### 监听器（Listener）与异步通知
- 事件驱动的通知分发
  - 使用事务性事件监听，在事务提交后异步派发通知，避免阻塞业务主流程
  - 针对发布、评审、推广、举报等事件分别构建标题与正文，按接收者维度去重派发
  - 实现路径：[NotificationEventListener.java:48-49](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java#L48-L49)
- 关键流程示意

```mermaid
sequenceDiagram
participant 服务层 as "应用服务"
participant 事件总线 as "事务事件"
participant 监听器 as "NotificationEventListener"
participant 分发器 as "NotificationDispatcher"
服务层->>事件总线 : 发布领域事件
事件总线-->>监听器 : 事务提交后回调
监听器->>监听器 : 解析技能、版本、命名空间信息
监听器->>分发器 : 按接收者派发通知
分发器-->>监听器 : 派发完成
```

图表来源
- [NotificationEventListener.java:48-49](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java#L48-L49)

章节来源
- [NotificationEventListener.java:48-49](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java#L48-L49)

### 服务层（Service）与事务管理
- 业务编排与事务边界
  - 应用服务负责协调多个仓储与领域对象，定义清晰的事务边界
  - 通过事件发布实现跨模块解耦，监听器在事务完成后异步处理通知
- 异常处理建议
  - 在应用服务层捕获并转换为领域/业务异常，保持对外一致的错误语义
  - 对幂等性要求高的操作，结合幂等键与重复检测策略
- 事务事件最佳实践
  - 事件对象仅携带必要标识，避免在事件中直接持久化复杂状态
  - 监听器内部进行二次查询以获取最新状态，确保一致性

[本节为概念性说明，不直接分析具体文件，故无“章节来源”]

## 依赖分析
- 控制器依赖响应工厂，减少重复代码与提升一致性
- 过滤器链自上而下执行，职责分离：请求 ID → 日志 → 认证上下文
- 事件监听器依赖仓储与通知分发器，通过事务事件解耦

```mermaid
graph LR
RQ["RequestIdFilter"] --> RL["RequestLoggingFilter"]
RL --> AC["AuthContextFilter"]
AC --> CTL["控制器"]
CTL --> SVC["应用服务"]
SVC --> EVT["领域事件"]
EVT --> NEL["NotificationEventListener"]
```

图表来源
- [RequestIdFilter.java:27-43](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestIdFilter.java#L27-L43)
- [RequestLoggingFilter.java:34-56](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestLoggingFilter.java#L34-L56)
- [AuthContextFilter.java:54-85](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/AuthContextFilter.java#L54-L85)
- [NotificationEventListener.java:48-49](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java#L48-L49)

章节来源
- [RequestIdFilter.java:27-43](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestIdFilter.java#L27-L43)
- [RequestLoggingFilter.java:34-56](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestLoggingFilter.java#L34-L56)
- [AuthContextFilter.java:54-85](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/AuthContextFilter.java#L54-L85)
- [NotificationEventListener.java:48-49](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java#L48-L49)

## 性能考虑
- 过滤器链开销控制
  - 请求/响应体缓存与日志截断，避免大体积请求体影响日志性能
  - 跳过健康检查、静态资源等高频路径的日志记录
- 事务事件与异步派发
  - 将通知派发移至事务提交后，缩短主事务时间，提高吞吐
- 响应标准化
  - 统一响应结构，减少客户端解析成本与网络传输冗余

[本节为通用性能建议，不直接分析具体文件，故无“章节来源”]

## 故障排查指南
- 请求 ID 丢失
  - 检查请求头是否正确传递或是否被上游代理丢弃
  - 确认过滤器顺序与优先级设置
  - 参考路径：[RequestIdFilter.java:27-43](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestIdFilter.java#L27-L43)
- 日志缺失或过多
  - 核对日志过滤器的跳过前缀配置与日志级别
  - 参考路径：[RequestLoggingFilter.java:34-56](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestLoggingFilter.java#L34-L56)
- 认证上下文无效
  - 检查路由安全策略是否启用上下文投影
  - 核对用户状态与会话清理逻辑
  - 参考路径：[AuthContextFilter.java:54-85](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/AuthContextFilter.java#L54-L85)
- 通知未送达
  - 确认事务事件是否成功发布与监听器是否异步执行
  - 检查通知分发器与接收者解析逻辑
  - 参考路径：[NotificationEventListener.java:48-49](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java#L48-L49)

章节来源
- [RequestIdFilter.java:27-43](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestIdFilter.java#L27-L43)
- [RequestLoggingFilter.java:34-56](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/RequestLoggingFilter.java#L34-L56)
- [AuthContextFilter.java:54-85](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/AuthContextFilter.java#L54-L85)
- [NotificationEventListener.java:48-49](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/listener/NotificationEventListener.java#L48-L49)

## 结论
应用层通过“控制器响应标准化 + 过滤器链横切 + 事务事件异步通知”的组合，实现了高内聚、低耦合的服务编排与可观测性保障。建议在新增控制器时复用基类响应工厂，严格遵循过滤器链顺序与职责划分，并在服务层明确事务边界与事件发布策略，以获得更好的可维护性与扩展性。

## 附录
- 最佳实践清单
  - 控制器：统一使用响应工厂构造响应，避免直接拼装 JSON
  - 过滤器：保持职责单一，避免在日志中输出敏感字段
  - 事件监听：仅携带事件标识，监听器内部二次查询获取最新状态
  - 事务管理：明确事务边界，避免长事务阻塞
- 指标监控与限流
  - 指标监控：结合请求耗时、状态码分布、异常率等关键指标进行告警
  - 限流策略：建议在网关或过滤器层实现基于 IP/用户/令牌的速率限制，防止滥用与雪崩

[本节为通用建议，不直接分析具体文件，故无“章节来源”]