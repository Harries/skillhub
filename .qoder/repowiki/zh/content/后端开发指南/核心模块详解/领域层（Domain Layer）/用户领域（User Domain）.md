# 用户领域（User Domain）

<cite>
**本文引用的文件**
- [UserProfileService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserProfileService.java)
- [ProfileReviewService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileReviewService.java)
- [UserAccount.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserAccount.java)
- [ProfileModerationService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileModerationService.java)
- [ProfileModerationConfig.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileModerationConfig.java)
- [ProfileFieldPolicyConfig.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileFieldPolicyConfig.java)
- [AuditLogService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java)
- [ProfileChangeRequest.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileChangeRequest.java)
- [ProfileChangeRequestRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileChangeRequestRepository.java)
- [UserAccountRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserAccountRepository.java)
- [UserStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserStatus.java)
- [ModerationResult.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ModerationResult.java)
- [ModerationDecision.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ModerationDecision.java)
- [ProfileChangeStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileChangeStatus.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件系统化梳理用户领域（User Domain）的设计与实现，聚焦以下目标：
- 用户账户模型与档案管理机制
- 个人资料审查服务、变更请求处理与审核决策流程
- 权限管理、状态控制与配置策略
- 档案审查服务的业务逻辑、审查任务管理与决策执行
- 用户状态转换、权限继承与配置验证的实现细节
- 设计原则、合规要求与隐私保护措施

## 项目结构
用户领域位于后端模块 skillhub-domain 中，采用按“领域”分层的组织方式：实体、仓库接口、领域服务与配置抽象共同构成用户域的核心。

```mermaid
graph TB
subgraph "用户领域Domain"
UA["UserAccount 实体"]
PCR["ProfileChangeRequest 实体"]
UAR["UserAccountRepository 接口"]
PCRR["ProfileChangeRequestRepository 接口"]
UPS["UserProfileService 领域服务"]
PRS["ProfileReviewService 领域服务"]
AMS["ProfileModerationService 接口"]
AMC["ProfileModerationConfig 接口"]
AFP["ProfileFieldPolicyConfig 接口"]
ALS["AuditLogService 审计日志服务"]
end
UPS --> UAR
UPS --> PCRR
UPS --> AMS
UPS --> AMC
UPS --> AFP
UPS --> ALS
PRS --> PCRR
PRS --> UAR
PRS --> ALS
UA -.-> UPS
PCR -.-> UPS
PCR -.-> PRS
```

图表来源
- [UserProfileService.java:22-45](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserProfileService.java#L22-L45)
- [ProfileReviewService.java:26-41](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileReviewService.java#L26-L41)
- [UserAccount.java:7-35](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserAccount.java#L7-L35)
- [ProfileChangeRequest.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileChangeRequest.java)
- [UserAccountRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserAccountRepository.java)
- [ProfileChangeRequestRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileChangeRequestRepository.java)
- [ProfileModerationService.java:12-22](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileModerationService.java#L12-L22)
- [ProfileModerationConfig.java:10-17](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileModerationConfig.java#L10-L17)
- [ProfileFieldPolicyConfig.java:11-16](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileFieldPolicyConfig.java#L11-L16)
- [AuditLogService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java)

章节来源
- [UserProfileService.java:12-21](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserProfileService.java#L12-L21)
- [ProfileReviewService.java:18-24](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileReviewService.java#L18-L24)

## 核心组件
- 用户账户模型：UserAccount 提供身份标识、显示名、头像、邮箱、状态、合并目标与时间戳字段。
- 变更请求模型：ProfileChangeRequest 记录用户档案变更的请求、旧值快照、状态、机器审核标记与原因等。
- 领域服务：
  - UserProfileService：负责个人资料更新的全链路编排（校验、机器审核、拆分立即生效/待审字段、应用变更、审计记录）。
  - ProfileReviewService：负责管理员对变更请求的审批/拒绝、状态流转与审计记录。
- 配置与策略：
  - ProfileModerationConfig：声明是否启用机器审核与人工审核。
  - ProfileFieldPolicyConfig：声明每个档案字段是否可编辑以及是否需要人工复核。
  - ProfileModerationService：可插拔的机器审核策略接口，默认开源实现为“总是通过”。

章节来源
- [UserAccount.java:7-35](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserAccount.java#L7-L35)
- [ProfileChangeRequest.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileChangeRequest.java)
- [UserProfileService.java:47-127](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserProfileService.java#L47-L127)
- [ProfileReviewService.java:59-124](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileReviewService.java#L59-L124)
- [ProfileModerationConfig.java:10-17](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileModerationConfig.java#L10-L17)
- [ProfileFieldPolicyConfig.java:11-16](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileFieldPolicyConfig.java#L11-L16)
- [ProfileModerationService.java:12-22](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileModerationService.java#L12-L22)

## 架构总览
用户域遵循“领域服务编排 + 配置解耦 + 审计贯穿”的设计原则，通过接口抽象隔离外部依赖，确保在不同部署形态（开源默认或SaaS增强）下保持一致的领域行为。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant UPS as "UserProfileService"
participant AMS as "ProfileModerationService"
participant PCRR as "ProfileChangeRequestRepository"
participant UAR as "UserAccountRepository"
participant ALS as "AuditLogService"
Client->>UPS : "提交个人资料变更"
UPS->>UAR : "加载用户账户"
alt 启用机器审核
UPS->>AMS : "调用机器审核"
AMS-->>UPS : "返回审核结果"
opt 被拒
UPS->>PCRR : "保存机器拒绝记录"
UPS-->>Client : "返回错误"
end
end
UPS->>UPS : "按字段策略拆分立即生效/待审"
alt 存在立即生效字段
UPS->>UAR : "应用变更"
UPS->>PCRR : "保存已批准记录"
UPS->>ALS : "记录审计日志"
end
alt 存在待审字段
UPS->>PCRR : "保存待审记录并取消旧待审"
end
UPS-->>Client : "返回变更结果"
```

图表来源
- [UserProfileService.java:64-127](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserProfileService.java#L64-L127)
- [ProfileModerationService.java:12-22](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileModerationService.java#L12-L22)
- [AuditLogService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java)

## 详细组件分析

### 用户账户模型（UserAccount）
- 关键属性：id、display_name、email、avatar_url、status、merged_to_user_id、created_at、updated_at。
- 状态：使用枚举类型 UserStatus 控制账户生命周期状态（如 ACTIVE）。
- 行为：持久化前自动填充创建/更新时间；提供便捷方法判断是否活跃。

```mermaid
classDiagram
class UserAccount {
+String id
+String displayName
+String email
+String avatarUrl
+UserStatus status
+String mergedToUserId
+Instant createdAt
+Instant updatedAt
+boolean isActive()
}
```

图表来源
- [UserAccount.java:7-71](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserAccount.java#L7-L71)
- [UserStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserStatus.java)

章节来源
- [UserAccount.java:7-71](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserAccount.java#L7-L71)

### 个人资料更新流程（UserProfileService）
- 输入：用户ID、变更字段映射、请求ID、客户端IP与UA。
- 流程要点：
  - 加载用户并构建旧值快照用于审计与回滚。
  - 若启用机器审核，则调用 ProfileModerationService 进行判定；若被拒则记录并抛错。
  - 基于 ProfileFieldPolicyConfig 将字段拆分为“立即生效”和“需人工复核”两类。
  - 对“立即生效”字段直接应用到 UserAccount 并记录审计日志。
  - 对“需人工复核”字段保存为 PENDING 状态的 ProfileChangeRequest，并取消该用户的旧待审请求。
  - 返回结果：全部已应用、部分待审或混合状态。

```mermaid
flowchart TD
Start(["开始"]) --> Load["加载用户并构建旧值快照"]
Load --> CheckMachine{"启用机器审核？"}
CheckMachine --> |是| CallMachine["调用机器审核"]
CallMachine --> MachineReject{"机器审核拒绝？"}
MachineReject --> |是| SaveMachineReject["保存机器拒绝记录"] --> ThrowErr["抛出错误"]
MachineReject --> |否| Split["按字段策略拆分立即生效/待审"]
CheckMachine --> |否| Split
Split --> ApplyImmediate{"存在立即生效字段？"}
ApplyImmediate --> |是| DoApply["应用到用户账户"] --> SaveApproved["保存已批准记录"] --> LogAudit["记录审计日志"] --> NextReview{"存在待审字段？"}
ApplyImmediate --> |否| NextReview
NextReview --> |是| SavePending["保存待审记录并取消旧待审"] --> Done(["结束"])
NextReview --> |否| Done
```

图表来源
- [UserProfileService.java:64-127](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserProfileService.java#L64-L127)

章节来源
- [UserProfileService.java:47-127](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserProfileService.java#L47-L127)

### 个人资料审查流程（ProfileReviewService）
- 列表查询：支持按状态分页查询变更请求，排序主字段随状态变化。
- 审批：校验请求处于 PENDING，将变更应用到 UserAccount，更新状态为 APPROVED，记录审计日志。
- 拒绝：校验请求处于 PENDING，更新状态为 REJECTED 并写入评论，记录审计日志。
- 异常：不存在或状态非 PENDING 时抛出相应异常。

```mermaid
sequenceDiagram
participant Admin as "管理员"
participant PRS as "ProfileReviewService"
participant PCRR as "ProfileChangeRequestRepository"
participant UAR as "UserAccountRepository"
participant ALS as "AuditLogService"
Admin->>PRS : "审批/拒绝变更请求"
PRS->>PCRR : "加载请求并校验状态"
alt 审批
PRS->>UAR : "加载用户并应用变更"
PRS->>PCRR : "更新状态为 APPROVED"
PRS->>ALS : "记录审批审计日志"
else 拒绝
PRS->>PCRR : "更新状态为 REJECTED 并写入评论"
PRS->>ALS : "记录拒绝审计日志"
end
PRS-->>Admin : "返回更新后的请求"
```

图表来源
- [ProfileReviewService.java:74-124](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileReviewService.java#L74-L124)

章节来源
- [ProfileReviewService.java:43-124](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileReviewService.java#L43-L124)

### 配置与策略
- ProfileModerationConfig：声明是否启用机器审核与人工审核，驱动 UserProfileService 的分支逻辑。
- ProfileFieldPolicyConfig：声明每个字段是否可编辑及是否需要人工复核，决定字段的立即生效或进入待审队列。
- ProfileModerationService：可插拔接口，默认开源实现为“总是通过”，SaaS 可替换为带敏感词检测等规则的实现。

```mermaid
classDiagram
class ProfileModerationConfig {
+boolean machineReview()
+boolean humanReview()
}
class ProfileFieldPolicyConfig {
+Map~String, FieldPolicy~ fieldPolicies()
+record FieldPolicy(boolean editable, boolean requiresReview)
}
class ProfileModerationService {
+ModerationResult moderate(userId, changes)
}
```

图表来源
- [ProfileModerationConfig.java:10-17](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileModerationConfig.java#L10-L17)
- [ProfileFieldPolicyConfig.java:11-16](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileFieldPolicyConfig.java#L11-L16)
- [ProfileModerationService.java:12-22](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileModerationService.java#L12-L22)

章节来源
- [ProfileModerationConfig.java:10-17](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileModerationConfig.java#L10-L17)
- [ProfileFieldPolicyConfig.java:11-16](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileFieldPolicyConfig.java#L11-L16)
- [ProfileModerationService.java:12-22](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileModerationService.java#L12-L22)

### 审计与日志
- UserProfileService 在应用立即生效变更时记录审计日志，包含变更详情与旧值快照。
- ProfileReviewService 在审批/拒绝时记录审计日志，包含操作类型、对象ID与附加信息（如拒绝评论）。
- 审计日志服务由 AuditLogService 统一提供，确保跨领域的一致性。

章节来源
- [UserProfileService.java:107-109](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserProfileService.java#L107-L109)
- [ProfileReviewService.java:91-121](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileReviewService.java#L91-L121)
- [AuditLogService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java)

### 状态与权限控制
- 用户状态：UserAccount 使用 UserStatus 控制账户状态（如 ACTIVE），可作为权限与访问控制的基础。
- 变更状态：ProfileChangeRequest 使用 ProfileChangeStatus（APPROVED、REJECTED、PENDING、CANCELLED）管理审查生命周期。
- 权限继承：当前代码未显式体现“角色/权限继承”逻辑，建议在上层（如认证与授权模块）结合用户状态与角色进行访问控制。

章节来源
- [UserAccount.java:23-25](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserAccount.java#L23-L25)
- [UserStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserStatus.java)
- [ProfileChangeRequest.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileChangeRequest.java)
- [ProfileChangeStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileChangeStatus.java)

## 依赖关系分析
- UserProfileService 依赖 UserAccountRepository、ProfileChangeRequestRepository、ProfileModerationService、ProfileModerationConfig、ProfileFieldPolicyConfig 与 AuditLogService。
- ProfileReviewService 依赖 ProfileChangeRequestRepository、UserAccountRepository 与 AuditLogService。
- 配置接口与策略接口解耦了领域服务与外部配置源，便于在不同环境切换实现。

```mermaid
graph LR
UPS["UserProfileService"] --> AMC["ProfileModerationConfig"]
UPS --> AFP["ProfileFieldPolicyConfig"]
UPS --> AMS["ProfileModerationService"]
UPS --> UAR["UserAccountRepository"]
UPS --> PCRR["ProfileChangeRequestRepository"]
UPS --> ALS["AuditLogService"]
PRS["ProfileReviewService"] --> PCRR
PRS --> UAR
PRS --> ALS
```

图表来源
- [UserProfileService.java:33-45](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserProfileService.java#L33-L45)
- [ProfileReviewService.java:35-41](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileReviewService.java#L35-L41)

章节来源
- [UserProfileService.java:26-45](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserProfileService.java#L26-L45)
- [ProfileReviewService.java:31-41](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileReviewService.java#L31-L41)

## 性能考量
- 事务边界：两个核心服务均以 @Transactional 包裹，确保变更原子性与一致性。
- 批量与分页：审查列表查询支持分页与排序，避免一次性加载过多数据。
- 序列化开销：JSON 序列化仅在审计日志与变更记录中使用，建议在高并发场景下关注序列化成本。
- 缓存建议：对于频繁读取的用户档案字段，可在上层引入缓存以降低数据库压力（建议在应用层实现）。

## 故障排查指南
- 机器审核拒绝：UserProfileService 在机器审核拒绝时会保存记录并抛出异常，检查 ModerationResult 的原因与配置开关。
- 字段策略不生效：确认 ProfileFieldPolicyConfig 的字段策略与实际变更字段匹配，且 ModerationConfig 的 humanReview 开关开启。
- 待审请求堆积：ProfileReviewService 会在新请求提交时取消旧的 PENDING 请求，检查是否存在异常导致未及时清理。
- 审计日志缺失：确认 AuditLogService 已正确注入并记录，检查日志输出与存储配置。

章节来源
- [UserProfileService.java:77-84](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/UserProfileService.java#L77-L84)
- [ProfileReviewService.java:128-135](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/user/ProfileReviewService.java#L128-L135)

## 结论
用户领域通过清晰的领域服务编排、可插拔的审核策略与严格的审计日志，实现了从“即时生效”到“人工复核”的灵活治理路径。配合状态机与配置抽象，既能满足开源默认的宽松模式，也能适配 SaaS 增强的严格模式。建议在后续迭代中完善权限继承与缓存策略，并持续优化审核规则与日志可观测性。

## 附录
- 设计原则
  - 领域内聚：用户相关逻辑集中在 user 包，职责单一。
  - 配置解耦：通过接口抽象隔离配置来源，便于多环境切换。
  - 审计贯穿：所有关键动作均记录审计日志，满足合规与追溯需求。
- 合规与隐私
  - 旧值快照用于审计与潜在回滚，符合最小必要与可追溯原则。
  - 审计日志包含请求ID、客户端IP与UA，便于追踪与取证。
  - 建议在生产环境对日志进行脱敏与分级存储，遵守数据保护法规。