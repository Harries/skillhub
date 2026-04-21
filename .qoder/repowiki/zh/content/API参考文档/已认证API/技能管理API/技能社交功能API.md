# 技能社交功能API

<cite>
**本文档引用的文件**
- [SkillRating.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillRating.java)
- [SkillStar.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillStar.java)
- [SkillRatingService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillRatingService.java)
- [SkillStarService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillStarService.java)
- [SkillRatingRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillRatingRepository.java)
- [SkillStarRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillStarRepository.java)
- [SkillRatedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/event/SkillRatedEvent.java)
- [SkillStarredEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/event/SkillStarredEvent.java)
- [SkillUnstarredEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/event/SkillUnstarredEvent.java)
- [V3__phase3_review_social_tables.sql](file://server/skillhub-app/src/main/resources/db/migration/V3__phase3_review_social_tables.sql)
- [V20__social_and_skill_report_timestamptz.sql](file://server/skillhub-app/src/main/resources/db/migration/V20__social_and_skill_report_timestamptz.sql)
- [rating-input.tsx](file://web/src/features/social/rating-input.tsx)
- [star-button.tsx](file://web/src/features/social/star-button.tsx)
- [use-rating.ts](file://web/src/features/social/use-rating.ts)
- [use-star.ts](file://web/src/features/social/use-star.ts)
- [social.md](file://docs/skillhub/guide/social.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构概览](#架构概览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介

SkillHub的技能社交功能API为用户提供了一个完整的技能分享和评价生态系统。该系统支持技能收藏、评分、评论等社交互动功能，同时提供了丰富的数据分析和个性化推荐能力。

本系统的核心目标是：
- 提供直观易用的技能社交交互体验
- 建立基于用户行为的技能质量评估体系
- 支持社区驱动的内容发现和推荐
- 实现可扩展的社交关系管理和通知机制

## 项目结构

SkillHub采用分层架构设计，社交功能分布在多个层次中：

```mermaid
graph TB
subgraph "前端层"
WebUI[Web界面]
Hooks[React Hooks]
Components[UI组件]
end
subgraph "应用服务层"
APIService[API服务]
SocialService[社交服务]
EventService[事件服务]
end
subgraph "领域模型层"
RatingEntity[评分实体]
StarEntity[收藏实体]
Events[社交事件]
end
subgraph "基础设施层"
Database[(数据库)]
Redis[(缓存)]
Notification[通知系统]
end
WebUI --> Hooks
Hooks --> APIService
APIService --> SocialService
SocialService --> RatingEntity
SocialService --> StarEntity
SocialService --> Events
RatingEntity --> Database
StarEntity --> Database
Events --> Notification
```

**图表来源**
- [SkillRatingService.java:1-59](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillRatingService.java#L1-L59)
- [SkillStarService.java:1-58](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillStarService.java#L1-L58)

**章节来源**
- [social.md](file://docs/skillhub/guide/social.md)

## 核心组件

### 数据模型设计

系统采用简洁而高效的数据模型设计，确保社交功能的性能和可扩展性：

```mermaid
erDiagram
SKILL_RATING {
bigint id PK
bigint skill_id FK
varchar user_id FK
smallint score
timestamp created_at
timestamp updated_at
}
SKILL_STAR {
bigint id PK
bigint skill_id FK
varchar user_id FK
timestamp created_at
}
SKILL {
bigint id PK
varchar name
text description
varchar owner_id
timestamp created_at
}
USER {
varchar id PK
varchar username
varchar email
timestamp created_at
}
SKILL_RATING ||--|| SKILL : "belongs_to"
SKILL_RATING ||--|| USER : "rated_by"
SKILL_STAR ||--|| SKILL : "starred_by"
SKILL_STAR ||--|| USER : "starred_by"
```

**图表来源**
- [SkillRating.java:8-64](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillRating.java#L8-L64)
- [SkillStar.java:7-41](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillStar.java#L7-L41)

### 评分系统

评分系统支持1-5分的星级评分，具有以下特性：
- 数据完整性约束（1-5分范围验证）
- 用户唯一性约束（每个用户只能对同一技能评分一次）
- 时间戳自动管理
- 幂等性保证

### 收藏系统

收藏系统提供技能的个人收藏功能：
- 用户与技能的多对一关系
- 自动去重机制
- 创建时间追踪
- 支持批量操作

**章节来源**
- [SkillRating.java:1-64](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillRating.java#L1-L64)
- [SkillStar.java:1-41](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillStar.java#L1-L41)

## 架构概览

SkillHub的社交功能采用事件驱动架构，实现了松耦合的设计模式：

```mermaid
sequenceDiagram
participant Client as 客户端
participant API as API网关
participant Service as 社交服务
participant Repo as 数据访问层
participant DB as 数据库
participant Event as 事件总线
participant Notification as 通知系统
Client->>API : 发送评分请求
API->>Service : 验证用户身份
Service->>Repo : 检查现有评分
Repo->>DB : 查询评分记录
DB-->>Repo : 返回查询结果
Repo-->>Service : 返回评分状态
Service->>Repo : 保存新评分
Repo->>DB : 插入评分记录
DB-->>Repo : 确认保存
Repo-->>Service : 返回保存结果
Service->>Event : 发布评分事件
Event->>Notification : 推送通知
Service-->>API : 返回成功响应
API-->>Client : 返回评分结果
```

**图表来源**
- [SkillRatingService.java:31-45](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillRatingService.java#L31-L45)
- [SkillStarService.java:28-36](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillStarService.java#L28-L36)

## 详细组件分析

### 评分服务组件

评分服务是社交功能的核心组件，负责处理所有评分相关的业务逻辑：

```mermaid
classDiagram
class SkillRatingService {
-SkillRatingRepository ratingRepository
-SkillRepository skillRepository
-ApplicationEventPublisher eventPublisher
+rate(skillId, userId, score) void
+getUserRating(skillId, userId) Optional~Short~
-ensureSkillExists(skillId) void
}
class SkillRatingRepository {
<<interface>>
+save(rating) SkillRating
+findBySkillIdAndUserId(skillId, userId) Optional~SkillRating~
+averageScoreBySkillId(skillId) double
+countBySkillId(skillId) int
+deleteBySkillId(skillId) void
}
class SkillRating {
-Long id
-Long skillId
-String userId
-Short score
-Instant createdAt
-Instant updatedAt
+updateScore(newScore) void
+prePersist() void
+preUpdate() void
}
SkillRatingService --> SkillRatingRepository : 使用
SkillRatingService --> SkillRating : 创建/更新
SkillRatingRepository --> SkillRating : 返回
```

**图表来源**
- [SkillRatingService.java:18-59](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillRatingService.java#L18-L59)
- [SkillRatingRepository.java:8-15](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillRatingRepository.java#L8-L15)
- [SkillRating.java:32-43](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillRating.java#L32-L43)

#### 评分流程控制

评分操作遵循严格的业务规则和错误处理机制：

```mermaid
flowchart TD
Start([开始评分]) --> ValidateScore["验证评分值(1-5)"]
ValidateScore --> ScoreValid{"评分有效?"}
ScoreValid --> |否| ThrowError["抛出异常"]
ScoreValid --> |是| CheckSkill["检查技能是否存在"]
CheckSkill --> SkillExists{"技能存在?"}
SkillExists --> |否| ThrowNotFound["抛出未找到异常"]
SkillExists --> |是| CheckExisting["检查用户是否已评分"]
CheckExisting --> HasExisting{"已有评分?"}
HasExisting --> |是| UpdateRating["更新现有评分"]
HasExisting --> |否| CreateRating["创建新评分"]
UpdateRating --> SaveChanges["保存更改"]
CreateRating --> SaveChanges
SaveChanges --> PublishEvent["发布评分事件"]
PublishEvent --> Success([完成])
ThrowError --> End([结束])
ThrowNotFound --> End
```

**图表来源**
- [SkillRatingService.java:32-45](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillRatingService.java#L32-L45)

**章节来源**
- [SkillRatingService.java:1-59](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillRatingService.java#L1-L59)

### 收藏服务组件

收藏服务提供技能的个人收藏管理功能：

```mermaid
classDiagram
class SkillStarService {
-SkillStarRepository starRepository
-SkillRepository skillRepository
-ApplicationEventPublisher eventPublisher
+star(skillId, userId) void
+unstar(skillId, userId) void
+isStarred(skillId, userId) boolean
-ensureSkillExists(skillId) void
}
class SkillStarRepository {
<<interface>>
+save(star) SkillStar
+findBySkillIdAndUserId(skillId, userId) Optional~SkillStar~
+delete(star) void
+deleteBySkillId(skillId) void
+findByUserId(userId, pageable) Page~SkillStar~
+countBySkillId(skillId) long
}
class SkillStar {
-Long id
-Long skillId
-String userId
-Instant createdAt
+prePersist() void
}
SkillStarService --> SkillStarRepository : 使用
SkillStarService --> SkillStar : 创建/删除
SkillStarRepository --> SkillStar : 返回
```

**图表来源**
- [SkillStarService.java:15-58](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillStarService.java#L15-L58)
- [SkillStarRepository.java:10-18](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillStarRepository.java#L10-L18)
- [SkillStar.java:25-33](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillStar.java#L25-L33)

#### 收藏状态管理

收藏操作实现了幂等性设计，确保操作的安全性和一致性：

```mermaid
stateDiagram-v2
[*] --> 未收藏
未收藏 --> 已收藏 : 执行收藏
已收藏 --> 未收藏 : 取消收藏
已收藏 --> 已收藏 : 重复收藏(幂等)
未收藏 --> 未收藏 : 重复取消收藏(幂等)
state 已收藏 {
[*] --> 收藏中
收藏中 --> 收藏完成 : 保存成功
收藏完成 --> [*]
}
state 未收藏 {
[*] --> 取消中
取消中 --> 取消完成 : 删除成功
取消完成 --> [*]
}
```

**图表来源**
- [SkillStarService.java:28-45](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillStarService.java#L28-L45)

**章节来源**
- [SkillStarService.java:1-58](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillStarService.java#L1-L58)

### 事件驱动架构

系统采用事件驱动架构，实现了社交行为的实时响应：

```mermaid
graph LR
subgraph "事件源"
RatingEvent[评分事件]
StarEvent[收藏事件]
UnstarEvent[取消收藏事件]
end
subgraph "事件处理器"
NotificationHandler[通知处理器]
AnalyticsHandler[分析处理器]
RecommendationHandler[推荐处理器]
ActivityFeedHandler[动态处理器]
end
subgraph "外部系统"
EmailService[邮件服务]
PushService[推送服务]
SearchIndex[搜索索引]
RankingSystem[排名系统]
end
RatingEvent --> NotificationHandler
StarEvent --> NotificationHandler
UnstarEvent --> NotificationHandler
NotificationHandler --> EmailService
NotificationHandler --> PushService
RatingEvent --> AnalyticsHandler
StarEvent --> AnalyticsHandler
AnalyticsHandler --> SearchIndex
AnalyticsHandler --> RankingSystem
ActivityFeedHandler --> ActivityFeed[活动动态]
```

**图表来源**
- [SkillRatedEvent.java:1-4](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/event/SkillRatedEvent.java#L1-L4)
- [SkillStarredEvent.java:1-4](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/event/SkillStarredEvent.java#L1-L4)
- [SkillUnstarredEvent.java:1-4](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/event/SkillUnstarredEvent.java#L1-L4)

**章节来源**
- [SkillRatedEvent.java:1-4](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/event/SkillRatedEvent.java#L1-L4)
- [SkillStarredEvent.java:1-4](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/event/SkillStarredEvent.java#L1-L4)
- [SkillUnstarredEvent.java:1-4](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/event/SkillUnstarredEvent.java#L1-L4)

## 依赖关系分析

### 数据库迁移历史

系统通过版本化的数据库迁移管理社交功能的数据库结构：

```mermaid
graph TD
V1[初始版本] --> V3["V3__phase3_review_social_tables.sql<br/>创建社交表结构"]
V3 --> V20["V20__social_and_skill_report_timestamptz.sql<br/>时间戳时区优化"]
V3 --> SocialTables["社交表结构"]
SocialTables --> RatingTable["skill_rating 表"]
SocialTables --> StarTable["skill_star 表"]
RatingTable --> RatingColumns["id, skill_id, user_id, score,<br/>created_at, updated_at"]
StarTable --> StarColumns["id, skill_id, user_id, created_at"]
V20 --> TimestampOptimization["时间戳时区优化"]
```

**图表来源**
- [V3__phase3_review_social_tables.sql](file://server/skillhub-app/src/main/resources/db/migration/V3__phase3_review_social_tables.sql)
- [V20__social_and_skill_report_timestamptz.sql](file://server/skillhub-app/src/main/resources/db/migration/V20__social_and_skill_report_timestamptz.sql)

### 前端集成组件

前端通过React Hooks实现社交功能的用户交互：

```mermaid
graph TB
subgraph "前端社交组件"
RatingInput[RatingInput]
StarButton[StarButton]
RatingHook[useRating]
StarHook[useStar]
end
subgraph "认证系统"
AuthHook[useAuth]
LoginDialog[登录对话框]
end
subgraph "状态管理"
QueryClient[React Query]
CacheManager[缓存管理器]
end
RatingInput --> RatingHook
StarButton --> StarHook
RatingHook --> AuthHook
StarHook --> AuthHook
RatingInput --> QueryClient
StarButton --> QueryClient
RatingHook --> CacheManager
StarHook --> CacheManager
AuthHook --> LoginDialog
```

**图表来源**
- [rating-input.tsx:1-66](file://web/src/features/social/rating-input.tsx#L1-L66)
- [star-button.tsx:1-50](file://web/src/features/social/star-button.tsx#L1-L50)
- [use-rating.ts](file://web/src/features/social/use-rating.ts)
- [use-star.ts](file://web/src/features/social/use-star.ts)

**章节来源**
- [rating-input.tsx:1-66](file://web/src/features/social/rating-input.tsx#L1-L66)
- [star-button.tsx:1-50](file://web/src/features/social/star-button.tsx#L1-L50)

## 性能考虑

### 数据库优化策略

系统采用了多项数据库优化技术以确保高并发场景下的性能表现：

- **索引优化**: 在`skill_id`和`user_id`字段上建立复合索引，支持快速查询
- **分区策略**: 对时间相关字段进行分区，优化历史数据查询
- **连接池配置**: 合理配置数据库连接池大小，避免连接争用
- **查询优化**: 使用原生SQL查询统计信息，减少ORM开销

### 缓存策略

```mermaid
graph LR
subgraph "缓存层"
UserCache[用户缓存]
SkillCache[技能缓存]
StatCache[统计数据缓存]
end
subgraph "计算层"
RatingCalc[评分计算]
StarCalc[收藏统计]
TrendCalc[趋势分析]
end
subgraph "存储层"
Database[(数据库)]
Redis[(Redis缓存)]
end
UserCache --> Redis
SkillCache --> Redis
StatCache --> Redis
RatingCalc --> StatCache
StarCalc --> StatCache
TrendCalc --> StatCache
StatCache --> Database
Database --> StatCache
```

### 异步处理

对于耗时的操作，系统采用异步处理机制：

- **事件异步化**: 社交事件通过消息队列异步处理
- **批处理优化**: 大量数据操作采用批处理方式
- **后台任务**: 统计计算和数据分析在后台执行

## 故障排除指南

### 常见问题诊断

#### 评分功能异常

当用户遇到评分功能异常时，可以按以下步骤排查：

1. **检查用户认证状态**
   - 确认用户已登录
   - 验证用户权限
   - 检查会话有效性

2. **验证评分参数**
   - 确认评分值在1-5范围内
   - 检查技能ID有效性
   - 验证用户ID格式

3. **数据库连接检查**
   - 确认数据库连接正常
   - 检查表结构完整性
   - 验证索引状态

#### 收藏功能问题

收藏功能异常的排查流程：

1. **幂等性检查**
   - 确认重复收藏不会产生错误
   - 验证取消收藏的正确性
   - 检查状态同步

2. **权限验证**
   - 确认用户有访问技能的权限
   - 检查技能可见性设置
   - 验证用户角色

3. **缓存一致性**
   - 清理相关缓存
   - 验证缓存更新
   - 检查缓存过期时间

**章节来源**
- [SkillRatingService.java:34-36](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillRatingService.java#L34-L36)
- [SkillStarService.java:31-33](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SkillStarService.java#L31-L33)

### 错误处理机制

系统实现了完善的错误处理机制：

```mermaid
flowchart TD
Request[请求到达] --> Validate[参数验证]
Validate --> Valid{验证通过?}
Valid --> |否| BadRequest[返回400错误]
Valid --> |是| Process[处理业务逻辑]
Process --> Success{处理成功?}
Success --> |否| DomainError[领域异常]
Success --> |是| Ok[返回200成功]
DomainError --> NotFound[404未找到]
DomainError --> Conflict[409冲突]
DomainError --> Forbidden[403禁止]
DomainError --> InternalError[500内部错误]
BadRequest --> End[结束]
NotFound --> End
Conflict --> End
Forbidden --> End
InternalError --> End
Ok --> End
```

## 结论

SkillHub的技能社交功能API提供了一个完整、可扩展的社交互动平台。通过精心设计的数据模型、事件驱动架构和完善的错误处理机制，系统能够支持大规模的社交互动需求。

主要优势包括：
- **高性能**: 通过缓存和异步处理实现高并发支持
- **可扩展性**: 模块化设计支持功能扩展和性能优化
- **可靠性**: 完善的错误处理和监控机制
- **用户体验**: 直观的前端交互和实时反馈

未来的发展方向包括：
- 增强推荐算法的智能化程度
- 扩展社交关系网络分析
- 优化移动端性能和体验
- 加强内容审核和反作弊机制

## 附录

### API设计最佳实践

#### 权限控制设计

系统采用多层次的权限控制机制：

1. **资源级权限**: 每个技能都有明确的所有者和访问控制
2. **操作级权限**: 不同的社交操作有不同的权限要求
3. **租户隔离**: 支持多租户环境下的数据隔离

#### 防刷机制

系统实现了多重防刷保护：

- **频率限制**: 对高频操作进行速率限制
- **行为分析**: 识别异常使用模式
- **验证码**: 关键操作需要额外验证
- **审计日志**: 记录所有敏感操作

#### 批量操作支持

系统支持高效的批量操作：

- **批量评分**: 支持一次性对多个技能评分
- **批量收藏**: 支持批量收藏多个技能
- **批量统计**: 支持批量获取统计数据
- **事务处理**: 确保批量操作的一致性