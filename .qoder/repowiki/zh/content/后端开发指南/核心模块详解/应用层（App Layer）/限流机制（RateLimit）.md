# 限流机制（RateLimit）

<cite>
**本文引用的文件**
- [RateLimit.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java)
- [RateLimiter.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimiter.java)
- [InMemorySlidingWindowRateLimiter.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/InMemorySlidingWindowRateLimiter.java)
- [RedisSlidingWindowRateLimiter.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RedisSlidingWindowRateLimiter.java)
- [RateLimitInterceptor.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java)
- [AnonymousDownloadIdentityService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/AnonymousDownloadIdentityService.java)
- [ClientIpResolver.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/ClientIpResolver.java)
- [WebMvcRateLimitConfig.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/WebMvcRateLimitConfig.java)
- [DownloadRateLimitProperties.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/DownloadRateLimitProperties.java)
- [ratelimit.lua](file://server/skillhub-app/src/main/resources/ratelimit.lua)
- [SkillHubMetrics.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java)
- [AuthController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java)
- [LocalAuthController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/LocalAuthController.java)
- [AuthRateLimitControllerTest.java](file://server/skillhub-app/src/test/java/com/iftel/skillhub/controller/AuthRateLimitControllerTest.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [组件详解](#组件详解)
6. [依赖关系分析](#依赖关系分析)
7. [性能与调优](#性能与调优)
8. [监控与可观测性](#监控与可观测性)
9. [故障排查指南](#故障排查指南)
10. [结论](#结论)

## 简介
本文件系统化阐述应用层限流机制（RateLimit）的设计与实现，覆盖滑动窗口算法、内存与Redis两种实现、拦截器机制、配置管理、规则定义、分布式一致性保障、以及在系统保护与资源管理中的作用。文档同时提供可操作的监控、调试与故障处理建议，并给出性能调优要点。

## 项目结构
限流相关代码集中在后端模块的“限流”包中，配合Spring MVC拦截器、配置类、Lua脚本与指标埋点共同构成完整的限流体系。

```mermaid
graph TB
subgraph "限流核心"
RL["接口 RateLimiter"]
IM["内存实现 InMemorySlidingWindowRateLimiter"]
RD["Redis实现 RedisSlidingWindowRateLimiter"]
LUA["Lua脚本 ratelimit.lua"]
end
subgraph "拦截与配置"
INT["拦截器 RateLimitInterceptor"]
CFG["MVC配置 WebMvcRateLimitConfig"]
ANON["匿名下载身份服务 AnonymousDownloadIdentityService"]
IP["客户端IP解析 ClientIpResolver"]
end
subgraph "规则与指标"
ANN["注解 RateLimit"]
METRICS["指标 SkillHubMetrics"]
PROPS["下载限流配置 DownloadRateLimitProperties"]
end
subgraph "业务控制器"
AUTH["AuthController"]
LOCAL["LocalAuthController"]
end
ANN --> INT
INT --> RL
RL --> IM
RL --> RD
RD --> LUA
INT --> ANON
INT --> IP
CFG --> INT
METRICS --> INT
PROPS --> ANON
AUTH --> ANN
LOCAL --> ANN
```

图示来源
- [RateLimiter.java:1-9](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimiter.java#L1-L9)
- [InMemorySlidingWindowRateLimiter.java:1-44](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/InMemorySlidingWindowRateLimiter.java#L1-L44)
- [RedisSlidingWindowRateLimiter.java:1-49](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RedisSlidingWindowRateLimiter.java#L1-L49)
- [ratelimit.lua:1-26](file://server/skillhub-app/src/main/resources/ratelimit.lua#L1-L26)
- [RateLimitInterceptor.java:1-144](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java#L1-L144)
- [WebMvcRateLimitConfig.java:1-35](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/WebMvcRateLimitConfig.java#L1-L35)
- [AnonymousDownloadIdentityService.java:1-136](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/AnonymousDownloadIdentityService.java#L1-L136)
- [ClientIpResolver.java:1-58](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/ClientIpResolver.java#L1-L58)
- [RateLimit.java:1-19](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java#L1-L19)
- [SkillHubMetrics.java:1-63](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java#L1-L63)
- [DownloadRateLimitProperties.java:1-39](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/DownloadRateLimitProperties.java#L1-L39)
- [AuthController.java:140-200](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L140-L200)
- [LocalAuthController.java:50-129](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/LocalAuthController.java#L50-L129)

章节来源
- [WebMvcRateLimitConfig.java:22-33](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/WebMvcRateLimitConfig.java#L22-L33)

## 核心组件
- 注解：用于在控制器方法上声明限流规则，支持区分认证用户与匿名用户的限额及窗口。
- 拦截器：统一解析请求身份、拼装限流键、调用限流器并处理拒绝响应。
- 限流器接口与实现：抽象出统一能力；内存实现用于测试；Redis实现用于生产，基于有序集合与Lua脚本保证原子性。
- 匿名下载身份服务：为匿名下载场景生成稳定的身份标识，结合IP与签名Cookie，确保跨会话一致。
- 客户端IP解析：从代理头中提取真实客户端IP。
- 配置与指标：MVC拦截路径、下载匿名Cookie名称/有效期/密钥等配置项；限流超限时的指标上报。

章节来源
- [RateLimit.java:8-19](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java#L8-L19)
- [RateLimitInterceptor.java:18-84](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java#L18-L84)
- [RateLimiter.java:3-9](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimiter.java#L3-L9)
- [InMemorySlidingWindowRateLimiter.java:10-44](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/InMemorySlidingWindowRateLimiter.java#L10-L44)
- [RedisSlidingWindowRateLimiter.java:13-49](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RedisSlidingWindowRateLimiter.java#L13-L49)
- [AnonymousDownloadIdentityService.java:19-136](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/AnonymousDownloadIdentityService.java#L19-L136)
- [ClientIpResolver.java:8-58](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/ClientIpResolver.java#L8-L58)
- [WebMvcRateLimitConfig.java:10-33](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/WebMvcRateLimitConfig.java#L10-L33)
- [DownloadRateLimitProperties.java:7-39](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/DownloadRateLimitProperties.java#L7-L39)
- [SkillHubMetrics.java:50-55](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java#L50-L55)

## 架构总览
限流在请求生命周期中的位置如下：

```mermaid
sequenceDiagram
participant C as "客户端"
participant M as "Spring MVC"
participant I as "RateLimitInterceptor"
participant R as "RateLimiter"
participant D as "Redis(生产)/内存(测试)"
participant S as "业务控制器"
C->>M : "HTTP 请求"
M->>I : "进入拦截器(preHandle)"
I->>I : "解析用户身份/请求资源后缀"
I->>R : "tryAcquire(key, limit, window)"
alt "Redis实现"
R->>D : "执行Lua脚本(ZADD/ZREMRANGEBYSCORE)"
D-->>R : "返回允许/拒绝"
else "内存实现"
R->>D : "队列去重过期/计数"
D-->>R : "返回允许/拒绝"
end
alt "允许"
I-->>M : "放行"
M->>S : "调用控制器方法"
S-->>C : "正常响应"
else "拒绝"
I-->>C : "429 响应 + 指标上报"
end
```

图示来源
- [RateLimitInterceptor.java:46-84](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java#L46-L84)
- [RedisSlidingWindowRateLimiter.java:34-49](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RedisSlidingWindowRateLimiter.java#L34-L49)
- [InMemorySlidingWindowRateLimiter.java:19-33](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/InMemorySlidingWindowRateLimiter.java#L19-L33)
- [ratelimit.lua:12-25](file://server/skillhub-app/src/main/resources/ratelimit.lua#L12-L25)

## 组件详解

### 1) 限流规则定义与注解
- 通过方法级注解声明分类、认证用户配额、匿名用户配额与时间窗口。
- 控制器方法上直接标注，拦截器在preHandle阶段读取并生效。

章节来源
- [RateLimit.java:8-19](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java#L8-L19)
- [AuthController.java:143-158](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/AuthController.java#L143-L158)
- [LocalAuthController.java:56-88](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/LocalAuthController.java#L56-L88)

### 2) 拦截器机制
- 身份判定：从请求属性中读取用户ID以判断是否认证。
- 限流键拼装：按“分类:类型:主体:资源后缀”组织键，支持按命名空间/技能/版本/标签粒度区分。
- 匿名下载双因子：对匿名下载，同时校验IP与Cookie两把“尺子”，提升抗爬/防刷能力。
- 拒绝处理：返回429，写入JSON错误体，并上报指标。

章节来源
- [RateLimitInterceptor.java:46-144](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java#L46-L144)

### 3) 滑动窗口算法与实现
- 内存实现：使用并发队列记录毫秒级时间戳，窗口到期时清理过期元素，比较当前长度与上限决定是否允许。
- Redis实现：使用有序集合存储请求时间戳，Lua脚本原子地清理过期项、计数并插入当前时间戳，设置TTL，返回允许/拒绝。

```mermaid
flowchart TD
Start(["进入 tryAcquire"]) --> BuildKey["构建键值<br/>分类/用户/IP/资源后缀"]
BuildKey --> Mode{"实现模式？"}
Mode --> |内存| IMQ["队列去重过期"]
Mode --> |Redis| RED["执行Lua脚本"]
IMQ --> IMCheck{"当前数量 < 限额？"}
IMCheck --> |是| IMAdd["加入当前时间戳"]
IMCheck --> |否| IMReject["拒绝"]
RED --> RMClean["ZREMRANGEBYSCORE 清理过期"]
RMClean --> RCnt["ZCARD 计数"]
RCnt --> RCheck{"计数 < 限额？"}
RCheck --> |是| RAdd["ZADD 插入当前时间戳<br/>EXPIRE 设置过期"]
RCheck --> |否| RReject["拒绝"]
IMAdd --> Allow["允许"]
IMReject --> Deny["拒绝"]
RAdd --> Allow
RReject --> Deny
Allow --> End(["返回"])
Deny --> End
```

图示来源
- [InMemorySlidingWindowRateLimiter.java:19-43](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/InMemorySlidingWindowRateLimiter.java#L19-L43)
- [RedisSlidingWindowRateLimiter.java:34-49](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RedisSlidingWindowRateLimiter.java#L34-L49)
- [ratelimit.lua:12-25](file://server/skillhub-app/src/main/resources/ratelimit.lua#L12-L25)

### 4) 分布式一致性与原子性
- 生产环境使用Redis实现，Lua脚本保证清理、计数、插入与过期设置的原子性，避免竞态条件导致的超额。
- 测试环境使用内存实现，便于单机验证与快速回放。

章节来源
- [RedisSlidingWindowRateLimiter.java:13-49](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RedisSlidingWindowRateLimiter.java#L13-L49)
- [ratelimit.lua:12-25](file://server/skillhub-app/src/main/resources/ratelimit.lua#L12-L25)

### 5) 匿名下载身份与反爬策略
- 生成稳定的匿名身份：结合客户端IP与签名Cookie，分别计算哈希作为限流键的一部分。
- Cookie安全：版本号+随机ID+HMAC-SHA256签名，支持校验与续签；仅在HTTPS或X-Forwarded-Proto指示HTTPS时标记安全。
- 多维限制：同一IP下，不同Cookie对应不同身份，降低共享网络下的误伤。

章节来源
- [AnonymousDownloadIdentityService.java:38-136](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/AnonymousDownloadIdentityService.java#L38-L136)
- [DownloadRateLimitProperties.java:7-39](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/DownloadRateLimitProperties.java#L7-L39)

### 6) 客户端IP解析
- 支持Forwarded/X-Forwarded-For/X-Real-IP等常见代理头，优先提取第一个候选地址。
- 对IPv6方括号、Zone索引等进行规范化处理，兜底使用远端地址。

章节来源
- [ClientIpResolver.java:14-56](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/ClientIpResolver.java#L14-L56)

### 7) MVC拦截与路径匹配
- 在“/api/**”路径范围内注册拦截器，确保所有后端API受控。
- 异步超时配置：与SSE发射器超时保持一致，避免连接被强制中断。

章节来源
- [WebMvcRateLimitConfig.java:22-33](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/WebMvcRateLimitConfig.java#L22-L33)

### 8) 令牌桶算法说明
- 当前实现采用滑动窗口（基于时间窗口内的请求数量），未使用独立的令牌桶数据结构与速率控制。
- 若需引入令牌桶，请在限流器接口扩展相应方法，并在Redis实现中维护令牌桶状态（如剩余令牌、填充速率、上次填充时间）。

章节来源
- [RateLimiter.java:3-9](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimiter.java#L3-L9)
- [RedisSlidingWindowRateLimiter.java:34-49](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RedisSlidingWindowRateLimiter.java#L34-L49)

## 依赖关系分析

```mermaid
classDiagram
class RateLimiter {
+tryAcquire(key, limit, windowSeconds) boolean
}
class InMemorySlidingWindowRateLimiter {
-requests : ConcurrentHashMap
+tryAcquire(...)
}
class RedisSlidingWindowRateLimiter {
-redisTemplate
-rateLimitScript
+tryAcquire(...)
}
class RateLimitInterceptor {
-rateLimiter : RateLimiter
-clientIpResolver : ClientIpResolver
-anonymousDownloadIdentityService : AnonymousDownloadIdentityService
-apiResponseFactory
-objectMapper
-metrics : SkillHubMetrics
+preHandle(...)
}
class AnonymousDownloadIdentityService {
-properties : DownloadRateLimitProperties
-clientIpResolver : ClientIpResolver
+resolve(...)
}
class ClientIpResolver
class DownloadRateLimitProperties
class WebMvcRateLimitConfig
class SkillHubMetrics
RateLimitInterceptor --> RateLimiter : "依赖"
RateLimitInterceptor --> ClientIpResolver : "依赖"
RateLimitInterceptor --> AnonymousDownloadIdentityService : "依赖"
RateLimitInterceptor --> SkillHubMetrics : "上报指标"
RedisSlidingWindowRateLimiter --> DownloadRateLimitProperties : "读取Cookie配置"
WebMvcRateLimitConfig --> RateLimitInterceptor : "注册拦截器"
```

图示来源
- [RateLimiter.java:3-9](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimiter.java#L3-L9)
- [InMemorySlidingWindowRateLimiter.java:10-44](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/InMemorySlidingWindowRateLimiter.java#L10-L44)
- [RedisSlidingWindowRateLimiter.java:13-49](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RedisSlidingWindowRateLimiter.java#L13-L49)
- [RateLimitInterceptor.java:22-44](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java#L22-L44)
- [AnonymousDownloadIdentityService.java:23-36](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/AnonymousDownloadIdentityService.java#L23-L36)
- [ClientIpResolver.java:11-12](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/ClientIpResolver.java#L11-L12)
- [WebMvcRateLimitConfig.java:13-20](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/WebMvcRateLimitConfig.java#L13-L20)
- [DownloadRateLimitProperties.java:7-39](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/DownloadRateLimitProperties.java#L7-L39)
- [SkillHubMetrics.java:50-55](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java#L50-L55)

## 性能与调优
- 窗口与配额权衡
  - 窗口越短，瞬时峰值越敏感；配额越高，吞吐越大但风险上升。建议根据业务峰值与SLA评估。
- 键设计与热点
  - 下载场景按命名空间/技能/版本/标签细分，有助于降低热点；但键过多可能增加Redis存储压力。建议定期清理长期未访问的键。
- Redis优化
  - 使用Lua脚本原子化操作，减少往返；合理设置TTL避免无限增长；必要时开启内存淘汰策略。
- 内存实现
  - 仅适用于测试；生产务必使用Redis实现以获得分布式一致性。
- 异步超时
  - MVC异步超时应高于SSE发射器超时，避免事件源连接被频繁打断。

章节来源
- [WebMvcRateLimitConfig.java:28-33](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/WebMvcRateLimitConfig.java#L28-L33)
- [RedisSlidingWindowRateLimiter.java:34-49](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RedisSlidingWindowRateLimiter.java#L34-L49)

## 监控与可观测性
- 指标
  - 限流触发计数：按类别聚合，便于定位热点端点与异常流量。
- 响应
  - 拒绝时返回标准错误体与429状态码，便于前端与网关识别与降级。
- 验证
  - 单元测试通过Mock限流器返回拒绝，断言429与错误码。

章节来源
- [SkillHubMetrics.java:50-55](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java#L50-L55)
- [RateLimitInterceptor.java:74-81](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java#L74-L81)
- [AuthRateLimitControllerTest.java:52-64](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/controller/AuthRateLimitControllerTest.java#L52-L64)

## 故障排查指南
- 现象：大量429
  - 排查要点：确认是否误将匿名下载双因子均触发；检查分类键是否过细导致命中率低；核对窗口与配额是否过严。
- 现象：偶发超限
  - 排查要点：检查Redis脚本执行是否成功；确认系统时间同步；核对键过期策略是否生效。
- 现象：测试通过但生产失败
  - 排查要点：确认运行Profile是否切换到Redis实现；核对Redis连接与权限；确认Lua脚本加载路径。
- 现象：匿名下载身份不稳定
  - 排查要点：确认Cookie名称/密钥配置一致；检查签名算法与编码；确认浏览器支持HttpOnly/Secure/SameSite设置。

章节来源
- [RedisSlidingWindowRateLimiter.java:27-32](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RedisSlidingWindowRateLimiter.java#L27-L32)
- [AnonymousDownloadIdentityService.java:62-78](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/AnonymousDownloadIdentityService.java#L62-L78)
- [DownloadRateLimitProperties.java:11-13](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/DownloadRateLimitProperties.java#L11-L13)

## 结论
该限流方案以注解驱动、拦截器统一接入、Redis/Lua原子化实现为核心，兼顾了易用性与分布式一致性。通过分类、认证/匿名差异化配额、资源粒度细分与匿名下载双因子策略，有效保护系统资源并提升稳定性。建议在生产中持续观测限流指标，动态调整窗口与配额，并结合监控告警与压测结果进行容量规划与优化。