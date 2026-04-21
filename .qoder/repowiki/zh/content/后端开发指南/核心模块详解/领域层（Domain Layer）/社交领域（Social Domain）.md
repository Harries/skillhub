# 社交领域（Social Domain）

<cite>
**本文引用的文件**
- [SkillhubApplication.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/SkillhubApplication.java)
- [RatingService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/RatingService.java)
- [BookmarkService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/BookmarkService.java)
- [SocialEventPublisher.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SocialEventPublisher.java)
- [SocialEventListener.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SocialEventListener.java)
- [RatingEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/RatingEvent.java)
- [BookmarkEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/BookmarkEvent.java)
- [RatingRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/RatingRepository.java)
- [BookmarkRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/BookmarkRepository.java)
- [RatingValidator.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/RatingValidator.java)
- [IdempotencyKeyGenerator.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/idempotency/IdempotencyKeyGenerator.java)
- [IdempotencyInterceptor.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/idempotency/IdempotencyInterceptor.java)
- [JPAConfiguration.java](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/JPAConfiguration.java)
- [RedisConfiguration.java](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/RedisConfiguration.java)
- [social.md](file://docs/skillhub/guide/social.md)
- [ratings.md](file://document/docs/03-user-guide/discovery/ratings.md)
- [use-rating.ts](file://web/src/features/social/use-rating.ts)
- [use-star.ts](file://web/src/features/social/use-star.ts)
- [RatingInput.tsx](file://web/src/features/social/rating-input.tsx)
- [StarButton.tsx](file://web/src/features/social/star-button.tsx)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录](#附录)

## 引言
本文件面向社交领域（Social Domain）的技术文档，聚焦于技能评分模型、收藏机制与互动事件系统的设计与实现。文档从系统架构、组件职责、数据一致性与并发控制、事件发布与监听、状态同步、统计计算与推荐基础实现等方面进行深入解析，并提供评分验证、收藏去重与事件幂等性的技术细节，以及设计原则、用户体验优化与性能监控方案。

## 项目结构
社交领域位于后端领域层（skillhub-domain），通过事件驱动的方式与基础设施层（skillhub-infra）协作，前端通过React Hook与UI组件与后端交互。整体采用分层架构：应用层负责编排；领域层封装业务规则；基础设施层提供持久化与缓存支持；通知层负责事件分发与前端推送。

```mermaid
graph TB
subgraph "应用层"
APP["SkillhubApplication<br/>应用入口"]
end
subgraph "领域层"
RSVC["RatingService<br/>评分服务"]
BSVC["BookmarkService<br/>收藏服务"]
SEVP["SocialEventPublisher<br/>社交事件发布器"]
SEVL["SocialEventListener<br/>社交事件监听器"]
REPO_R["RatingRepository<br/>评分仓储"]
REPO_B["BookmarkRepository<br/>收藏仓储"]
VAL["RatingValidator<br/>评分校验器"]
end
subgraph "基础设施层"
JPA["JPAConfiguration<br/>JPA配置"]
REDIS["RedisConfiguration<br/>Redis配置"]
end
subgraph "前端"
HOOK_R["use-rating.ts<br/>评分Hook"]
HOOK_S["use-star.ts<br/>星标Hook"]
UI_R["RatingInput.tsx<br/>评分输入UI"]
UI_S["StarButton.tsx<br/>星标按钮UI"]
end
APP --> RSVC
APP --> BSVC
RSVC --> REPO_R
BSVC --> REPO_B
RSVC --> SEVP
BSVC --> SEVP
SEVP --> SEVL
RSVC --> VAL
RSVC --> JPA
BSVC --> JPA
SEVP --> REDIS
HOOK_R --> UI_R
HOOK_S --> UI_S
```

图表来源
- [SkillhubApplication.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/SkillhubApplication.java)
- [RatingService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/RatingService.java)
- [BookmarkService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/BookmarkService.java)
- [SocialEventPublisher.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SocialEventPublisher.java)
- [SocialEventListener.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SocialEventListener.java)
- [RatingRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/RatingRepository.java)
- [BookmarkRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/BookmarkRepository.java)
- [RatingValidator.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/RatingValidator.java)
- [JPAConfiguration.java](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/JPAConfiguration.java)
- [RedisConfiguration.java](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/RedisConfiguration.java)
- [use-rating.ts](file://web/src/features/social/use-rating.ts)
- [use-star.ts](file://web/src/features/social/use-star.ts)
- [RatingInput.tsx](file://web/src/features/social/rating-input.tsx)
- [StarButton.tsx](file://web/src/features/social/star-button.tsx)

章节来源
- [SkillhubApplication.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/SkillhubApplication.java)
- [social.md](file://docs/skillhub/guide/social.md)

## 核心组件
- 评分服务（RatingService）：负责评分的创建、更新、删除与查询，执行评分验证与幂等性控制，发布评分事件以触发统计与推荐更新。
- 收藏服务（BookmarkService）：负责收藏与取消收藏，维护收藏去重策略，发布收藏事件以同步社交统计。
- 事件发布器（SocialEventPublisher）：统一发布评分事件与收藏事件，确保事件格式一致与可追踪。
- 事件监听器（SocialEventListener）：订阅并处理评分/收藏事件，更新统计指标与缓存，触发后续流程。
- 仓储层（RatingRepository、BookmarkRepository）：提供评分与收藏的数据访问接口，配合事务与索引保障一致性。
- 校验器（RatingValidator）：对评分输入进行合法性校验，防止异常评分影响统计。
- 幂等性组件（IdempotencyKeyGenerator、IdempotencyInterceptor）：通过请求键避免重复提交导致的重复评分或收藏。
- 基础设施（JPAConfiguration、RedisConfiguration）：提供数据库与缓存配置，支撑高并发下的读写分离与热点缓存。

章节来源
- [RatingService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/RatingService.java)
- [BookmarkService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/BookmarkService.java)
- [SocialEventPublisher.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SocialEventPublisher.java)
- [SocialEventListener.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SocialEventListener.java)
- [RatingRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/RatingRepository.java)
- [BookmarkRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/BookmarkRepository.java)
- [RatingValidator.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/RatingValidator.java)
- [IdempotencyKeyGenerator.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/idempotency/IdempotencyKeyGenerator.java)
- [IdempotencyInterceptor.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/idempotency/IdempotencyInterceptor.java)
- [JPAConfiguration.java](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/JPAConfiguration.java)
- [RedisConfiguration.java](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/RedisConfiguration.java)

## 架构总览
社交领域采用事件驱动架构，评分与收藏操作通过服务层完成业务处理，随后发布事件到消息通道（Redis），由监听器异步更新统计与缓存，最终反馈给前端。该模式实现了业务与统计解耦，提升系统的可扩展性与可靠性。

```mermaid
sequenceDiagram
participant FE as "前端UI<br/>use-rating.ts"
participant SVC as "评分服务<br/>RatingService"
participant PUB as "事件发布器<br/>SocialEventPublisher"
participant LIST as "事件监听器<br/>SocialEventListener"
participant STAT as "统计/缓存<br/>Redis/JPA"
FE->>SVC : "提交评分请求"
SVC->>SVC : "幂等性校验"
SVC->>SVC : "评分校验"
SVC->>PUB : "发布评分事件"
PUB-->>LIST : "事件投递"
LIST->>STAT : "更新评分统计/缓存"
STAT-->>FE : "状态同步SSE/轮询"
```

图表来源
- [use-rating.ts](file://web/src/features/social/use-rating.ts)
- [RatingService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/RatingService.java)
- [SocialEventPublisher.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SocialEventPublisher.java)
- [SocialEventListener.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SocialEventListener.java)
- [RedisConfiguration.java](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/RedisConfiguration.java)

## 详细组件分析

### 评分服务（RatingService）
- 职责
  - 接收评分请求，执行幂等性与评分校验。
  - 持久化评分记录，维护用户对技能的唯一评分。
  - 发布评分事件，触发统计与推荐更新。
- 数据一致性
  - 使用数据库事务包裹评分写入与事件发布，确保原子性。
  - 通过唯一约束或去重逻辑避免重复评分。
- 并发控制
  - 幂等性拦截器基于请求键去重，防止重复提交。
  - Redis分布式锁用于热点资源的互斥更新。
- 事件发布
  - 统一使用评分事件对象，包含评分维度、上下文信息，便于监听器处理。

```mermaid
classDiagram
class RatingService {
+submitRating(userId, skillId, score)
+deleteRating(userId, skillId)
+getRating(userId, skillId)
-validateRating()
-checkIdempotency()
}
class RatingValidator {
+validate(input)
}
class SocialEventPublisher {
+publishRating(event)
}
class RatingRepository {
+save(rating)
+findByUserAndSkill()
+deleteByUserAndSkill()
}
RatingService --> RatingValidator : "校验"
RatingService --> SocialEventPublisher : "发布事件"
RatingService --> RatingRepository : "持久化"
```

图表来源
- [RatingService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/RatingService.java)
- [RatingValidator.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/RatingValidator.java)
- [SocialEventPublisher.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SocialEventPublisher.java)
- [RatingRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/RatingRepository.java)

章节来源
- [RatingService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/RatingService.java)
- [RatingValidator.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/RatingValidator.java)
- [RatingRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/RatingRepository.java)
- [IdempotencyInterceptor.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/idempotency/IdempotencyInterceptor.java)

### 收藏服务（BookmarkService）
- 职责
  - 提供收藏与取消收藏能力，维护收藏去重策略。
  - 发布收藏事件，同步社交统计与推荐。
- 数据一致性
  - 使用唯一索引或业务去重策略，避免重复收藏。
  - 事务保证收藏记录与事件的一致性。
- 并发控制
  - 幂等性键避免重复收藏/取消收藏。
  - 热点收藏的分布式锁保护。
- 事件发布
  - 使用收藏事件对象，携带收藏上下文，供监听器处理。

```mermaid
classDiagram
class BookmarkService {
+toggleBookmark(userId, skillId)
+isBookmarked(userId, skillId)
-deduplicate()
-checkIdempotency()
}
class SocialEventPublisher {
+publishBookmark(event)
}
class BookmarkRepository {
+save(bookmark)
+deleteByUserAndSkill()
+existsByUserAndSkill()
}
BookmarkService --> SocialEventPublisher : "发布事件"
BookmarkService --> BookmarkRepository : "持久化"
```

图表来源
- [BookmarkService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/BookmarkService.java)
- [SocialEventPublisher.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SocialEventPublisher.java)
- [BookmarkRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/BookmarkRepository.java)

章节来源
- [BookmarkService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/BookmarkService.java)
- [BookmarkRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/BookmarkRepository.java)
- [IdempotencyInterceptor.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/idempotency/IdempotencyInterceptor.java)

### 事件系统（发布与监听）
- 事件定义
  - 评分事件：包含评分维度、用户ID、技能ID、时间戳等。
  - 收藏事件：包含收藏/取消收藏动作、用户ID、技能ID等。
- 发布机制
  - 服务层在成功处理后调用发布器，统一序列化事件并投递至消息通道。
- 监听与状态同步
  - 监听器消费事件，更新评分统计、收藏计数、热门度等指标，并刷新缓存。
- 幂等性
  - 事件内容包含幂等键，监听器按键去重处理，确保重复事件不产生副作用。

```mermaid
sequenceDiagram
participant SVC as "服务层"
participant PUBLISHER as "事件发布器"
participant MQ as "消息队列/Redis"
participant LISTENER as "事件监听器"
participant CACHE as "缓存/统计"
SVC->>PUBLISHER : "发布事件"
PUBLISHER->>MQ : "序列化并投递"
MQ-->>LISTENER : "事件拉取"
LISTENER->>CACHE : "更新统计/缓存"
LISTENER-->>SVC : "确认处理完成"
```

图表来源
- [RatingEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/RatingEvent.java)
- [BookmarkEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/BookmarkEvent.java)
- [SocialEventPublisher.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SocialEventPublisher.java)
- [SocialEventListener.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SocialEventListener.java)

章节来源
- [SocialEventPublisher.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SocialEventPublisher.java)
- [SocialEventListener.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SocialEventListener.java)
- [RatingEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/RatingEvent.java)
- [BookmarkEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/BookmarkEvent.java)

### 评分验证与收藏去重
- 评分验证
  - 输入范围校验、类型校验、业务规则校验（如评分间隔、频率限制）。
- 收藏去重
  - 基于用户ID与技能ID的唯一性约束，或在业务层进行存在性检查与去重。
- 幂等性
  - 请求级幂等键与事件级幂等键双重保障，避免重复提交与重复处理。

```mermaid
flowchart TD
Start(["开始"]) --> Validate["评分/收藏参数校验"]
Validate --> Valid{"参数有效?"}
Valid --> |否| Reject["拒绝请求并返回错误"]
Valid --> |是| Idempotent["幂等性检查"]
Idempotent --> Duplicate{"是否重复?"}
Duplicate --> |是| Dedup["去重处理并返回现有结果"]
Duplicate --> |否| Persist["持久化记录"]
Persist --> Publish["发布事件"]
Publish --> Done(["结束"])
Reject --> Done
Dedup --> Done
```

图表来源
- [RatingValidator.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/RatingValidator.java)
- [IdempotencyKeyGenerator.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/idempotency/IdempotencyKeyGenerator.java)
- [RatingService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/RatingService.java)
- [BookmarkService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/BookmarkService.java)

章节来源
- [RatingValidator.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/RatingValidator.java)
- [IdempotencyKeyGenerator.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/idempotency/IdempotencyKeyGenerator.java)

### 前端交互与状态同步
- React Hook
  - use-rating.ts：封装评分提交、加载与错误处理。
  - use-star.ts：封装收藏切换与状态管理。
- UI组件
  - RatingInput.tsx：评分输入与展示。
  - StarButton.tsx：收藏按钮与状态切换。
- 状态同步
  - 通过SSE或轮询接收后端推送的统计更新，保持UI实时一致。

```mermaid
sequenceDiagram
participant UI as "RatingInput/StarButton"
participant HOOK as "use-rating/use-star"
participant API as "后端API"
participant SSE as "SSE/轮询"
UI->>HOOK : "用户交互"
HOOK->>API : "发起评分/收藏请求"
API-->>HOOK : "返回处理结果"
API-->>SSE : "推送统计更新"
SSE-->>HOOK : "接收并更新本地状态"
HOOK-->>UI : "渲染最新状态"
```

图表来源
- [use-rating.ts](file://web/src/features/social/use-rating.ts)
- [use-star.ts](file://web/src/features/social/use-star.ts)
- [RatingInput.tsx](file://web/src/features/social/rating-input.tsx)
- [StarButton.tsx](file://web/src/features/social/star-button.tsx)

章节来源
- [use-rating.ts](file://web/src/features/social/use-rating.ts)
- [use-star.ts](file://web/src/features/social/use-star.ts)
- [RatingInput.tsx](file://web/src/features/social/rating-input.tsx)
- [StarButton.tsx](file://web/src/features/social/star-button.tsx)

## 依赖关系分析
- 组件耦合
  - 服务层依赖仓储层与事件发布器，低耦合高内聚。
  - 事件发布器与监听器通过抽象事件接口解耦。
- 外部依赖
  - JPA提供关系型数据存储，Redis提供高性能缓存与事件通道。
- 循环依赖
  - 通过接口与事件解耦避免循环依赖风险。

```mermaid
graph LR
RSVC["RatingService"] --> REPO_R["RatingRepository"]
BSVC["BookmarkService"] --> REPO_B["BookmarkRepository"]
RSVC --> SEVP["SocialEventPublisher"]
BSVC --> SEVP
SEVP --> SEVL["SocialEventListener"]
RSVC --> JPA["JPAConfiguration"]
BSVC --> JPA
SEVP --> REDIS["RedisConfiguration"]
```

图表来源
- [RatingService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/RatingService.java)
- [BookmarkService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/BookmarkService.java)
- [RatingRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/RatingRepository.java)
- [BookmarkRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/BookmarkRepository.java)
- [SocialEventPublisher.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SocialEventPublisher.java)
- [SocialEventListener.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SocialEventListener.java)
- [JPAConfiguration.java](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/JPAConfiguration.java)
- [RedisConfiguration.java](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/RedisConfiguration.java)

章节来源
- [JPAConfiguration.java](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/JPAConfiguration.java)
- [RedisConfiguration.java](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/RedisConfiguration.java)

## 性能考虑
- 读写分离与缓存
  - 热点评分与收藏统计缓存于Redis，降低数据库压力。
  - 写入路径使用事务与批量提交，减少锁竞争。
- 并发优化
  - 幂等性拦截器与分布式锁结合，避免热点资源争用。
  - 事件异步化处理，缩短请求响应时间。
- 监控与可观测性
  - 记录事件处理耗时、失败率与重试次数，建立告警阈值。
  - 对评分与收藏的关键指标进行埋点，支持趋势分析。

## 故障排除指南
- 评分/收藏无效
  - 检查评分校验器配置与输入范围。
  - 确认幂等性键生成与拦截器生效。
- 事件未被处理
  - 核查事件发布器序列化与投递路径。
  - 检查监听器是否正常消费与确认处理。
- 缓存不一致
  - 验证事件监听器的缓存更新逻辑与过期策略。
  - 使用缓存命中率与延迟指标定位问题。

章节来源
- [RatingValidator.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/RatingValidator.java)
- [IdempotencyInterceptor.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/idempotency/IdempotencyInterceptor.java)
- [SocialEventPublisher.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SocialEventPublisher.java)
- [SocialEventListener.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SocialEventListener.java)

## 结论
社交领域通过清晰的服务边界、严格的幂等性与校验机制、事件驱动的异步处理与完善的缓存策略，实现了评分、收藏与社交统计的高可用与高性能。建议持续完善推荐算法的基线指标与评估体系，加强前端状态同步与用户体验优化，并完善监控与告警体系以保障线上稳定性。

## 附录
- 用户指南参考
  - 社交功能使用说明与最佳实践
  - 评分与收藏的用户交互流程
- 开发者参考
  - 事件定义与发布规范
  - 幂等性与一致性设计原则
  - 前端Hook与UI组件的集成方式

章节来源
- [social.md](file://docs/skillhub/guide/social.md)
- [ratings.md](file://document/docs/03-user-guide/discovery/ratings.md)