# 领域层（Domain Layer）

<cite>
**本文引用的文件**
- [Skill.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/Skill.java)
- [Namespace.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/Namespace.java)
- [SkillVisibility.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillVisibility.java)
- [SkillStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillStatus.java)
- [NamespaceStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceStatus.java)
- [NamespaceType.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceType.java)
- [SkillRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillRepository.java)
- [NamespaceRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceRepository.java)
- [SkillService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillService.java)
- [NamespaceService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceService.java)
- [AuditLog.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLog.java)
- [AuditService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditService.java)
- [SecurityScan.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityScan.java)
- [SecurityService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityService.java)
- [Label.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/Label.java)
- [LabelService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelService.java)
- [SocialRating.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SocialRating.java)
- [SocialStar.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SocialStar.java)
- [SocialService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SocialService.java)
- [Review.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/Review.java)
- [ReviewWorkflow.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/ReviewWorkflow.java)
- [ReviewService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/ReviewService.java)
- [Report.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/Report.java)
- [ReportService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/ReportService.java)
- [User.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/User.java)
- [UserRole.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserRole.java)
- [UserRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserRepository.java)
- [UserService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserService.java)
</cite>

## 目录
1. 引言
2. 项目结构
3. 核心组件
4. 架构总览
5. 详细组件分析
6. 依赖分析
7. 性能考虑
8. 故障排除指南
9. 结论
10. 附录

## 引言
本文件聚焦于 SkillHub 的领域层（Domain Layer），系统性梳理技能（Skill）、命名空间（Namespace）、用户（User）、标签（Label）、社交（Social）、审核（Review）、举报（Report）、审计（Audit）与安全扫描（Security）等核心领域的实体模型、状态管理与生命周期；阐明命名空间的权限控制、成员管理与治理机制；解释用户账户管理、权限体系与配置策略；阐述标签分类体系、本地化与搜索优化；说明社交评分、收藏与互动机制；并给出审核与举报工作流设计、审计日志与合规要求以及安全扫描的威胁检测与风险评估方案。文档同时总结领域模型的设计原则与业务规则实现。

## 项目结构
领域层位于后端模块 skillhub-domain 中，采用按领域分层的包组织方式：skill、namespace、user、label、social、review、report、audit、security 等，每个领域包含实体、仓库接口、服务类与相关枚举、异常与事件等配套组件。该结构清晰分离了各业务域的职责，便于维护与扩展。

```mermaid
graph TB
subgraph "领域层Domain Layer"
SK["skill 包<br/>技能实体与服务"]
NS["namespace 包<br/>命名空间实体与服务"]
US["user 包<br/>用户实体与服务"]
LB["label 包<br/>标签实体与服务"]
SO["social 包<br/>社交评分与收藏"]
RV["review 包<br/>审核与评审工作流"]
RP["report 包<br/>举报处理"]
AT["audit 包<br/>审计日志"]
SC["security 包<br/>安全扫描"]
end
SK --- NS
SK --- LB
NS --- US
NS --- RV
US --- LB
US --- SO
SK --- SO
SK --- RV
SK --- RP
SK --- AT
SK --- SC
```

图示来源
- [Skill.java:1-230](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/Skill.java#L1-L230)
- [Namespace.java:1-78](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/Namespace.java#L1-L78)

章节来源
- [Skill.java:1-230](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/Skill.java#L1-L230)
- [Namespace.java:1-78](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/Namespace.java#L1-L78)

## 核心组件
本节概述各领域核心实体与服务类，重点说明其属性、状态与行为边界，并指出与数据库持久化、服务编排及外部依赖的关系。

- 技能（Skill）
  - 关键属性：命名空间标识、唯一 slug、显示名、摘要、所有者 ID、可见性、状态、下载计数、星标数、平均评分、评分人数、隐藏标记与审计字段等。
  - 生命周期：创建时设置创建时间与更新时间；更新时刷新更新时间；支持状态变更（如 ACTIVE/INACTIVE/HIDDEN）与可见性控制。
  - 仓库与服务：通过 SkillRepository 进行数据访问；SkillService 负责业务规则与流程编排。

- 命名空间（Namespace）
  - 关键属性：唯一 slug、显示名、类型（团队/个人）、状态、头像、描述与审计字段。
  - 生命周期：创建与更新自动记录时间戳；状态可变（ACTIVE/INACTIVE/LOCKED）。
  - 仓库与服务：NamespaceRepository 与 NamespaceService 提供命名空间的治理能力。

- 用户（User）
  - 关键属性：身份标识、角色（管理员/普通用户）、配置项与审计字段。
  - 权限体系：基于角色的访问控制（RBAC），角色枚举定义权限边界。
  - 仓库与服务：UserRepository 与 UserService 实现账户管理与权限校验。

- 标签（Label）
  - 关键属性：分类维度、本地化键值、搜索索引友好字段。
  - 作用：为技能建立多维分类，支撑搜索与发现。

- 社交（Social）
  - 关键实体：评分（SocialRating）、收藏（SocialStar）。
  - 行为：评分与收藏的原子化操作、去重与统计更新。

- 审核（Review）
  - 关键实体：Review、ReviewWorkflow。
  - 流程：提交、初审、复审、归档或退回，支持评论与附件。

- 举报（Report）
  - 关键实体：Report。
  - 处理：接收、登记、转派、处置与反馈。

- 审计（Audit）
  - 关键实体：AuditLog。
  - 要求：完整记录关键操作的时间、主体、客体与结果，满足合规追溯。

- 安全扫描（Security）
  - 关键实体：SecurityScan。
  - 能力：威胁检测、风险评估、扫描结果与处置建议。

章节来源
- [Skill.java:1-230](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/Skill.java#L1-L230)
- [Namespace.java:1-78](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/Namespace.java#L1-L78)
- [User.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/User.java)
- [Label.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/Label.java)
- [SocialRating.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SocialRating.java)
- [SocialStar.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SocialStar.java)
- [Review.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/Review.java)
- [ReviewWorkflow.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/ReviewWorkflow.java)
- [Report.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/Report.java)
- [AuditLog.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLog.java)
- [SecurityScan.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityScan.java)

## 架构总览
领域层采用“实体 + 仓库接口 + 服务类”的经典分层模式，服务类协调业务规则与跨领域协作，仓库接口抽象数据持久化细节，枚举与常量统一语义与取值范围。下图展示核心领域之间的交互关系与数据流向。

```mermaid
graph TB
subgraph "技能域"
S["Skill 实体"]
SR["SkillRepository"]
SS["SkillService"]
end
subgraph "命名空间域"
N["Namespace 实体"]
NR["NamespaceRepository"]
NSvc["NamespaceService"]
end
subgraph "用户域"
U["User 实体"]
UR["UserRepository"]
USvc["UserService"]
end
subgraph "标签域"
L["Label 实体"]
LSvc["LabelService"]
end
subgraph "社交域"
Rtg["SocialRating 实体"]
Star["SocialStar 实体"]
SoSvc["SocialService"]
end
subgraph "审核域"
Rev["Review 实体"]
Rwf["ReviewWorkflow"]
RSvc["ReviewService"]
end
subgraph "举报域"
Rep["Report 实体"]
RSvc2["ReportService"]
end
subgraph "审计域"
AL["AuditLog 实体"]
ASvc["AuditService"]
end
subgraph "安全域"
SecScan["SecurityScan 实体"]
SecSvc["SecurityService"]
end
SS --> SR
NSvc --> NR
USvc --> UR
SS --> LSvc
SS --> SoSvc
SS --> RSvc
SS --> RSvc2
SS --> ASvc
SS --> SecSvc
NSvc --> USvc
RSvc --> Rwf
```

图示来源
- [Skill.java:1-230](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/Skill.java#L1-L230)
- [Namespace.java:1-78](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/Namespace.java#L1-L78)
- [User.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/User.java)
- [Label.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/Label.java)
- [SocialRating.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SocialRating.java)
- [SocialStar.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SocialStar.java)
- [Review.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/Review.java)
- [ReviewWorkflow.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/ReviewWorkflow.java)
- [Report.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/Report.java)
- [AuditLog.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLog.java)
- [SecurityScan.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityScan.java)

## 详细组件分析

### 技能（Skill）领域
- 实体模型
  - 属性覆盖：命名空间关联、slug 唯一性、显示名、摘要、所有者、源技能、可见性与状态、版本与统计数据、隐藏标记与审计字段。
  - 状态管理：可见性（公开/私有/受限）、状态（激活/停用/隐藏）与生命周期（创建/更新时间）。
  - 数据一致性：通过 JPA 注解与预保存/更新回调确保时间戳一致。

- 生命周期与业务规则
  - 创建：初始化状态为 ACTIVE，可见性默认公开，下载计数与星标数初始为 0。
  - 更新：仅更新时间戳，避免误改创建时间；支持隐藏与恢复。
  - 统计：评分平均值与计数、星标数与下载计数由社交与版本发布流程维护。

- 仓库与服务
  - SkillRepository：提供按命名空间、slug、状态、可见性等查询能力。
  - SkillService：封装技能发布、版本管理、可见性切换、隐藏与恢复、统计更新等业务逻辑。

```mermaid
classDiagram
class Skill {
+Long id
+Long namespaceId
+String slug
+String displayName
+String summary
+String ownerId
+Long sourceSkillId
+SkillVisibility visibility
+SkillStatus status
+Long latestVersionId
+Long downloadCount
+boolean hidden
+Instant hiddenAt
+String hiddenBy
+Integer starCount
+BigDecimal ratingAvg
+Integer ratingCount
+String createdBy
+Instant createdAt
+String updatedBy
+Instant updatedAt
}
class SkillVisibility
class SkillStatus
class SkillRepository
class SkillService
Skill --> SkillVisibility : "使用"
Skill --> SkillStatus : "使用"
SkillService --> SkillRepository : "依赖"
```

图示来源
- [Skill.java:1-230](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/Skill.java#L1-L230)
- [SkillVisibility.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillVisibility.java)
- [SkillStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillStatus.java)
- [SkillRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillRepository.java)
- [SkillService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillService.java)

章节来源
- [Skill.java:1-230](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/Skill.java#L1-L230)
- [SkillRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillRepository.java)
- [SkillService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillService.java)

### 命名空间（Namespace）领域
- 实体模型
  - 属性覆盖：slug 唯一性、显示名、类型（团队/个人）、状态（活跃/停用/锁定）、头像、描述与审计字段。
  - 治理边界：命名空间作为技能的所有权与权限边界，承载成员管理与策略配置。

- 生命周期与治理
  - 创建：记录创建人与时间，状态默认 ACTIVE。
  - 更新：刷新更新时间；状态变更需遵循治理流程。
  - 成员管理：通过成员角色与权限映射到 RBAC 策略。

- 仓库与服务
  - NamespaceRepository：提供按 slug、状态、类型等查询与治理操作。
  - NamespaceService：负责命名空间创建、状态变更、成员邀请与权限回收等治理动作。

```mermaid
classDiagram
class Namespace {
+Long id
+String slug
+String displayName
+String description
+NamespaceType type
+NamespaceStatus status
+String avatarUrl
+String createdBy
+Instant createdAt
+Instant updatedAt
}
class NamespaceStatus
class NamespaceType
class NamespaceRepository
class NamespaceService
Namespace --> NamespaceStatus : "使用"
Namespace --> NamespaceType : "使用"
NamespaceService --> NamespaceRepository : "依赖"
```

图示来源
- [Namespace.java:1-78](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/Namespace.java#L1-L78)
- [NamespaceStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceStatus.java)
- [NamespaceType.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceType.java)
- [NamespaceRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceRepository.java)
- [NamespaceService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceService.java)

章节来源
- [Namespace.java:1-78](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/Namespace.java#L1-L78)
- [NamespaceRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceRepository.java)
- [NamespaceService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceService.java)

### 用户（User）领域
- 实体模型
  - 属性覆盖：身份标识、角色（管理员/普通用户）、配置项与审计字段。
  - 权限体系：基于角色的访问控制（RBAC），角色枚举定义最小权限集合。

- 账户管理与配置
  - 账户生命周期：注册、登录、资料更新、密码重置、禁用与注销。
  - 权限策略：根据用户角色与命名空间成员身份授予资源访问权限。

- 仓库与服务
  - UserRepository：提供按身份标识、角色、状态等查询与账户操作。
  - UserService：负责账户创建、角色分配、权限校验与配置同步。

```mermaid
classDiagram
class User {
+String id
+String email
+String displayName
+UserRole role
+boolean enabled
+String createdBy
+Instant createdAt
+Instant updatedAt
}
class UserRole
class UserRepository
class UserService
User --> UserRole : "使用"
UserService --> UserRepository : "依赖"
```

图示来源
- [User.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/User.java)
- [UserRole.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserRole.java)
- [UserRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserRepository.java)
- [UserService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserService.java)

章节来源
- [User.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/User.java)
- [UserRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserRepository.java)
- [UserService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserService.java)

### 标签（Label）系统
- 分类体系
  - 多维标签：覆盖技能类别、语言、平台、用途等维度，支持组合筛选与交叉分析。
  - 本地化：标签键值支持多语言，前端按区域选择展示。

- 搜索优化
  - 索引友好：标签名称与键值参与全文索引与过滤索引，提升检索性能。
  - 动态更新：标签变更触发技能索引重建，保证搜索结果一致性。

- 仓库与服务
  - LabelService：提供标签创建、更新、删除与查询，支持批量导入与导出。

```mermaid
flowchart TD
Start(["标签变更入口"]) --> Validate["验证标签键值与本地化"]
Validate --> CreateOrUpdate["创建或更新标签"]
CreateOrUpdate --> Index["更新搜索索引"]
Index --> Notify["通知订阅者可选"]
Notify --> End(["完成"])
```

图示来源
- [Label.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/Label.java)
- [LabelService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelService.java)

章节来源
- [Label.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/Label.java)
- [LabelService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelService.java)

### 社交（Social）领域
- 评分与收藏
  - 评分（SocialRating）：单用户对技能的评分，支持去重与更新。
  - 收藏（SocialStar）：单用户对技能的收藏，支持取消收藏与批量导出。

- 互动机制
  - 统计更新：评分与收藏变化后，Skill 实体的平均分、评分人数与星标数同步更新。
  - 限流与幂等：防止重复评分与收藏，保障数据一致性。

- 服务编排
  - SocialService：封装评分与收藏的原子化操作，协调仓库与统计更新。

```mermaid
sequenceDiagram
participant U as "用户"
participant Svc as "SocialService"
participant Repo as "仓库"
participant Stat as "统计更新"
U->>Svc : "提交评分/收藏"
Svc->>Repo : "检查是否已存在"
alt 已存在
Repo-->>Svc : "返回现有记录"
Svc->>Repo : "更新/删除记录"
else 不存在
Repo-->>Svc : "无记录"
Svc->>Repo : "创建新记录"
end
Svc->>Stat : "更新技能统计"
Stat-->>Svc : "完成"
Svc-->>U : "成功响应"
```

图示来源
- [SocialRating.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SocialRating.java)
- [SocialStar.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SocialStar.java)
- [SocialService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SocialService.java)

章节来源
- [SocialRating.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SocialRating.java)
- [SocialStar.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SocialStar.java)
- [SocialService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SocialService.java)

### 审核（Review）与举报（Report）工作流
- 审核（Review）
  - 实体：Review 记录评审意见、附件、状态与处理人。
  - 工作流：ReviewWorkflow 定义提交、初审、复审、归档或退回的流转规则。
  - 服务：ReviewService 协调评审任务分配、状态推进与结果归档。

- 举报（Report）
  - 实体：Report 记录举报原因、证据与处理进度。
  - 服务：ReportService 接收举报、登记、转派与处置闭环。

```mermaid
stateDiagram-v2
[*] --> 待处理
待处理 --> 处理中 : "分配处理人"
处理中 --> 已通过 : "审核通过"
处理中 --> 已拒绝 : "审核拒绝"
已通过 --> 已归档 : "关闭"
已拒绝 --> 已归档 : "关闭"
```

图示来源
- [Review.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/Review.java)
- [ReviewWorkflow.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/ReviewWorkflow.java)
- [ReviewService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/ReviewService.java)
- [Report.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/Report.java)
- [ReportService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/ReportService.java)

章节来源
- [Review.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/Review.java)
- [ReviewWorkflow.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/ReviewWorkflow.java)
- [ReviewService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/ReviewService.java)
- [Report.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/Report.java)
- [ReportService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/ReportService.java)

### 审计（Audit）日志与合规
- 实体：AuditLog 记录操作主体、客体、动作、参数与结果。
- 要求：完整、不可抵赖、可追溯；支持合规审计与内部风控。
- 服务：AuditService 负责日志生成、落库与检索。

```mermaid
sequenceDiagram
participant Svc as "业务服务"
participant Log as "AuditLog"
participant Store as "存储"
Svc->>Log : "构造审计日志"
Log->>Store : "持久化日志"
Store-->>Svc : "确认写入"
```

图示来源
- [AuditLog.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLog.java)
- [AuditService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditService.java)

章节来源
- [AuditLog.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLog.java)
- [AuditService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditService.java)

### 安全扫描（Security）威胁检测与风险评估
- 实体：SecurityScan 记录扫描任务、发现项、严重级别与处置建议。
- 能力：威胁检测、风险评估、扫描报告与处置闭环。
- 服务：SecurityService 协调扫描执行、结果聚合与告警。

```mermaid
flowchart TD
Start(["开始扫描"]) --> Scan["执行扫描规则"]
Scan --> Findings["提取发现项"]
Findings --> Assess["风险评估"]
Assess --> Report["生成扫描报告"]
Report --> Action["处置建议与跟踪"]
Action --> End(["结束"])
```

图示来源
- [SecurityScan.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityScan.java)
- [SecurityService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityService.java)

章节来源
- [SecurityScan.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityScan.java)
- [SecurityService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityService.java)

## 依赖分析
领域层内部依赖清晰，各领域通过服务接口耦合，避免直接跨领域耦合。SkillService 与 NamespaceService、UserService、LabelService、SocialService、ReviewService、ReportService、AuditService、SecurityService 存在协作关系，形成以 Skill 为中心的生态闭环。

```mermaid
graph LR
SSvc["SkillService"] --> NSvc["NamespaceService"]
SSvc --> USvc["UserService"]
SSvc --> LSvc["LabelService"]
SSvc --> SoSvc["SocialService"]
SSvc --> RSvc["ReviewService"]
SSvc --> RSvc2["ReportService"]
SSvc --> ASvc["AuditService"]
SSvc --> SecSvc["SecurityService"]
```

图示来源
- [SkillService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillService.java)
- [NamespaceService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceService.java)
- [UserService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserService.java)
- [LabelService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelService.java)
- [SocialService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SocialService.java)
- [ReviewService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/ReviewService.java)
- [ReportService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/ReportService.java)
- [AuditService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditService.java)
- [SecurityService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityService.java)

章节来源
- [SkillService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillService.java)
- [NamespaceService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceService.java)
- [UserService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserService.java)
- [LabelService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelService.java)
- [SocialService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/social/SocialService.java)
- [ReviewService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/ReviewService.java)
- [ReportService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/ReportService.java)
- [AuditService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditService.java)
- [SecurityService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityService.java)

## 性能考虑
- 查询优化
  - 为常用查询（命名空间、slug、状态、可见性）建立复合索引，减少全表扫描。
  - 使用分页与投影查询，避免一次性加载大字段（如摘要、正文）。

- 统计更新
  - 评分与收藏采用批量更新与缓存策略，降低热点更新带来的写放大。
  - 定期汇总统计，避免每次读取都进行复杂计算。

- 搜索与标签
  - 标签与技能建立二级索引，结合前缀匹配与模糊搜索，平衡召回与性能。
  - 对高频查询建立物化视图或缓存，缩短响应时间。

- 审计与安全
  - 审计日志异步写入，避免阻塞主业务链路。
  - 安全扫描结果缓存与增量更新，减少重复扫描成本。

## 故障排除指南
- 常见问题
  - 重复评分/收藏：检查幂等键与去重逻辑，确保唯一约束生效。
  - 审核流程卡住：核查 ReviewWorkflow 状态机与处理人分配，查看 Audit 日志定位阻塞点。
  - 举报未处理：检查 ReportService 的任务调度与通知机制，确认处理人是否收到提醒。
  - 安全扫描失败：检查扫描规则与阈值配置，关注 SecurityService 的错误日志。

- 排查步骤
  - 启用领域服务的日志级别，捕获关键操作上下文。
  - 使用 AuditService 查询相关操作轨迹，回溯问题发生时间线。
  - 对热点指标（评分、收藏、下载）进行采样与压测，识别性能瓶颈。

章节来源
- [AuditService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditService.java)
- [SecurityService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityService.java)
- [ReviewService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/ReviewService.java)
- [ReportService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/report/ReportService.java)

## 结论
领域层通过清晰的实体模型、稳健的状态管理与严格的生命周期控制，构建了技能生态的核心能力。命名空间作为治理与权限边界，配合用户角色体系实现了细粒度的访问控制；标签、社交、审核、举报、审计与安全扫描共同构成了完整的运营与合规体系。遵循本文的设计原则与最佳实践，可在保证一致性与可追溯性的前提下，持续演进与扩展领域能力。

## 附录
- 设计原则
  - 单一职责：每个领域只负责自身的业务边界。
  - 开闭原则：通过接口与抽象扩展新功能，不修改既有实现。
  - 依赖倒置：服务依赖抽象而非具体实现，降低耦合。
  - 幂等与一致性：关键操作具备幂等性，确保并发安全。
  - 可观测性：贯穿审计与日志，满足合规与故障排查需求。

- 业务规则
  - 技能可见性与状态联动：隐藏状态下不可被发现，但保留历史数据。
  - 命名空间成员权限：仅成员可编辑其命名空间下的技能，管理员拥有全局权限。
  - 标签本地化：标签键值与名称需保持多语言一致性，避免歧义。
  - 社交统计：评分与收藏必须与用户行为一一对应，防止刷量。
  - 审核与举报：建立双轨制监督，确保公平与透明。
  - 审计与安全：所有关键操作均需记录，安全扫描需定期执行并闭环处置。