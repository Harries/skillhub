# 服务层（Services）

<cite>
**本文引用的文件**
- [AdminUserAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminUserAppService.java)
- [GovernanceWorkbenchAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkbenchAppService.java)
- [LabelAdminAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/LabelAdminAppService.java)
- [MySkillAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/MySkillAppService.java)
- [GovernanceWorkflowAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkflowAppService.java)
- [package-info.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/package-info.java)
- [01-system-architecture.md](file://docs/01-system-architecture.md)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [组件详解](#组件详解)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 引言
本文件聚焦于服务层（Services）的技术文档，系统性解析应用服务的设计模式与实现要点，覆盖管理员服务、治理工作台与治理工作流、标签管理、我的技能等核心业务逻辑封装。文档重点阐述：
- 服务层的职责边界：作为控制器面向用例的工作流所有者，协调领域服务、仓库端口与应用查询仓库
- 事务管理与异常处理：基于 Spring 声明式事务与统一领域异常模型
- 业务规则实现：权限校验、状态流转、可见性与排序规则
- 服务间依赖与协作：门面式组合与委派模式
- 测试策略与性能优化建议

## 项目结构
服务层位于后端模块 skillhub-app 的 service 包中，采用“应用服务”作为工作流所有者，负责编排领域服务与仓库端口，避免在应用服务中长期沉淀重复的读模型组装逻辑。

```mermaid
graph TB
subgraph "应用服务层"
AUS["AdminUserAppService<br/>管理员用户管理"]
GWA["GovernanceWorkbenchAppService<br/>治理工作台聚合"]
LAA["LabelAdminAppService<br/>标签管理"]
MSK["MySkillAppService<br/>我的技能聚合"]
GWFS["GovernanceWorkflowAppService<br/>治理工作流门面"]
end
subgraph "领域与仓储"
D1["领域服务/仓库接口"]
D2["查询仓库"]
end
AUS --> D1
GWA --> D1
GWA --> D2
LAA --> D1
MSK --> D1
MSK --> D2
GWFS --> GWA
GWFS --> MSK
```

图示来源
- [package-info.java:1-11](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/package-info.java#L1-L11)

章节来源
- [package-info.java:1-11](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/package-info.java#L1-L11)
- [01-system-architecture.md:210-239](file://docs/01-system-architecture.md#L210-L239)

## 核心组件
- 管理员用户服务：负责用户列表、角色与状态变更，含权限校验与状态约束
- 治理工作台服务：聚合评审、推广、举报、审计等复合读模型，输出仪表盘摘要、收件箱与活动
- 标签管理服务：标签定义的增删改查、排序更新、翻译与审计日志记录；支持事务提交后的异步重建
- 我的技能服务：按生命周期过滤与汇总技能信息，支持“我收藏的技能”列表
- 治理工作流门面：统一治理相关操作的入口，委派到具体门户应用服务

章节来源
- [AdminUserAppService.java:32-168](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminUserAppService.java#L32-L168)
- [GovernanceWorkbenchAppService.java:28-200](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkbenchAppService.java#L28-L200)
- [LabelAdminAppService.java:22-176](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/LabelAdminAppService.java#L22-L176)
- [MySkillAppService.java:16-149](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/MySkillAppService.java#L16-L149)
- [GovernanceWorkflowAppService.java:18-290](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkflowAppService.java#L18-L290)

## 架构总览
服务层遵循“应用服务作为工作流所有者”的原则，协调领域服务与查询仓库，避免在应用服务中重复实现多源聚合与投影逻辑。当读模型组装复杂且被多处复用时，应迁移到应用查询仓库。

```mermaid
graph TB
C["控制器"] --> AS["应用服务"]
AS --> DS["领域服务/仓库端口"]
AS --> QR["应用查询仓库"]
AS --> LOG["审计/日志"]
AS --> TX["事务管理"]
```

图示来源
- [01-system-architecture.md:210-239](file://docs/01-system-architecture.md#L210-L239)

## 组件详解

### 管理员用户服务（AdminUserAppService）
职责与设计要点
- 列表查询：支持关键词、状态筛选与分页，合并用户角色信息
- 角色变更：删除既有绑定，按需保存新的角色绑定；超级管理员分配受平台角色限制
- 状态变更：仅允许在可管理状态之间切换
- 异常处理：使用统一领域异常模型，对非法输入与权限不足进行明确报错
- 事务管理：读操作只读事务，写操作读写事务

```mermaid
classDiagram
class AdminUserAppService {
+listUsers(search,status,page,size) PageResponse
+updateUserRole(userId,roleCode,actorRoles) AdminUserMutationResponse
+updateUserStatus(userId,status) AdminUserMutationResponse
-parseManageableStatus(status) UserStatus
-normalizeRoleCode(roleCode) String
-loadRolesByUserId(userIds) Map
-withDefaultUserRole(roles) Set
-loadUser(userId) UserAccount
}
```

图示来源
- [AdminUserAppService.java:32-168](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminUserAppService.java#L32-L168)

章节来源
- [AdminUserAppService.java:57-109](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminUserAppService.java#L57-L109)
- [AdminUserAppService.java:111-132](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminUserAppService.java#L111-L132)
- [AdminUserAppService.java:134-166](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminUserAppService.java#L134-L166)

### 治理工作台服务（GovernanceWorkbenchAppService）
职责与设计要点
- 摘要统计：根据调用者平台角色与命名空间角色，计算待办数量（评审、推广、举报、未读通知）
- 收件箱聚合：按类型组合评审、推广、举报待办，统一时间轴排序与分页
- 活动日志：基于审计日志筛选特定动作，转换为治理活动项
- 权限控制：不同角色可见范围不同，平台审计员可读活动

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant GW as "GovernanceWorkbenchAppService"
participant Repo as "各仓库"
participant QR as "GovernanceQueryRepository"
Caller->>GW : 获取治理摘要(userId, roles)
GW->>Repo : 查询评审/推广/举报计数
GW-->>Caller : GovernanceSummaryResponse
Caller->>GW : 列收件箱(type, page, size)
alt 包含评审
GW->>Repo : 查询待办评审
GW->>QR : 转换为收件箱项
end
alt 平台治理角色且包含推广
GW->>Repo : 查询待办推广
GW->>QR : 转换为收件箱项
end
alt 平台治理角色且包含举报
GW->>Repo : 查询待办举报
GW->>QR : 转换为收件箱项
end
GW-->>Caller : 分页收件箱结果
```

图示来源
- [GovernanceWorkbenchAppService.java:80-137](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkbenchAppService.java#L80-L137)
- [GovernanceWorkbenchAppService.java:143-172](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkbenchAppService.java#L143-L172)

章节来源
- [GovernanceWorkbenchAppService.java:76-137](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkbenchAppService.java#L76-L137)
- [GovernanceWorkbenchAppService.java:174-198](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkbenchAppService.java#L174-L198)

### 标签管理服务（LabelAdminAppService）
职责与设计要点
- 标签 CRUD：创建、更新、删除标签定义，支持多语言翻译
- 排序更新：批量更新标签排序
- 审计日志：记录标签相关操作的审计事件
- 事务后同步：在事务提交后触发搜索索引重建，避免阻塞主事务
- 权限校验：通过 RBAC 服务获取平台角色，用于操作授权

```mermaid
flowchart TD
Start(["开始"]) --> Op{"操作类型"}
Op --> |创建| Create["创建标签定义"]
Op --> |更新| Update["更新标签定义"]
Op --> |删除| Delete["删除标签定义"]
Op --> |排序| Sort["批量更新排序"]
Create --> AuditC["记录审计日志"]
Update --> CheckAffect["收集受影响技能ID"]
CheckAffect --> AfterCommitU["事务提交后重建搜索"]
Delete --> CheckAffect
AfterCommitU --> AuditU["记录审计日志"]
Sort --> AuditS["记录审计日志"]
AuditC --> End(["结束"])
AuditU --> End
AuditS --> End
```

图示来源
- [LabelAdminAppService.java:49-120](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/LabelAdminAppService.java#L49-L120)
- [LabelAdminAppService.java:163-174](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/LabelAdminAppService.java#L163-L174)

章节来源
- [LabelAdminAppService.java:43-120](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/LabelAdminAppService.java#L43-L120)
- [LabelAdminAppService.java:146-161](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/LabelAdminAppService.java#L146-L161)

### 我的技能服务（MySkillAppService）
职责与设计要点
- 技能列表：支持按生命周期过滤（全部、待审、已发布、拒绝、归档、隐藏），结合生命周期投影与版本信息
- 收藏列表：按收藏时间倒序，组装技能摘要
- 权限与可见性：隐藏技能仅超级管理员可见；归档技能不参与部分过滤

```mermaid
flowchart TD
S(["进入列表"]) --> Parse["解析过滤器"]
Parse --> FilterType{"过滤类型"}
FilterType --> |全部| FetchAll["按拥有者查询技能"]
FilterType --> |其他| LoadSkills["加载全部技能"]
LoadSkills --> Match["按生命周期匹配"]
Match --> Slice["分页切片"]
FetchAll --> Slice
Slice --> Summarize["查询仓库组装摘要"]
Summarize --> R(["返回分页结果"])
```

图示来源
- [MySkillAppService.java:51-91](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/MySkillAppService.java#L51-L91)
- [MySkillAppService.java:93-136](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/MySkillAppService.java#L93-L136)

章节来源
- [MySkillAppService.java:23-49](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/MySkillAppService.java#L23-L49)
- [MySkillAppService.java:138-147](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/MySkillAppService.java#L138-L147)

### 治理工作流门面（GovernanceWorkflowAppService）
职责与设计要点
- 评审流程：提交、审批、拒绝、撤回、列表、详情、下载包与文件内容读取
- 推广流程：提交、审批、拒绝、列表、详情
- 技能生命周期：归档/解档、版本删除、撤回评审、重新发布、提交评审、确认发布
- 命名空间生命周期：冻结/解冻、归档/恢复
- 协作模式：门面式委派到具体门户应用服务，保持单一职责与清晰边界

```mermaid
classDiagram
class GovernanceWorkflowAppService {
+submitReview(...)
+approveReview(...)
+rejectReview(...)
+withdrawReviewTask(...)
+listReviews(...)
+listPendingReviews(...)
+listMyReviewSubmissions(...)
+getReviewDetail(...)
+getReviewSkillDetail(...)
+downloadReviewPackage(...)
+getReviewFileContent(...)
+submitPromotion(...)
+approvePromotion(...)
+rejectPromotion(...)
+listPromotions(...)
+listPendingPromotions(...)
+getPromotionDetail(...)
+archiveSkill(...)
+unarchiveSkill(...)
+deleteVersion(...)
+withdrawReviewVersion(...)
+rereleaseVersion(...)
+freezeNamespace(...)
+unfreezeNamespace(...)
+archiveNamespace(...)
+restoreNamespace(...)
+submitForReview(...)
+confirmPublish(...)
}
GovernanceWorkflowAppService --> ReviewPortalAppService
GovernanceWorkflowAppService --> ReviewSkillDetailAppService
GovernanceWorkflowAppService --> PromotionPortalAppService
GovernanceWorkflowAppService --> SkillLifecycleAppService
GovernanceWorkflowAppService --> NamespacePortalCommandAppService
```

图示来源
- [GovernanceWorkflowAppService.java:27-45](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkflowAppService.java#L27-L45)

章节来源
- [GovernanceWorkflowAppService.java:47-288](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkflowAppService.java#L47-L288)

## 依赖关系分析
- 低耦合高内聚：各应用服务围绕单一用例职责，依赖领域服务与仓库端口
- 门面与委派：治理工作流门面聚合多个门户应用服务，统一对外暴露
- 查询分离：复杂读模型组装下沉至应用查询仓库，避免在应用服务中重复实现
- 事务边界：读操作使用只读事务，写操作使用读写事务，确保一致性与隔离性

```mermaid
graph LR
A["AdminUserAppService"] --> D1["领域/仓库接口"]
B["GovernanceWorkbenchAppService"] --> D1
B --> Q1["GovernanceQueryRepository"]
C["LabelAdminAppService"] --> D1
D["MySkillAppService"] --> D1
D --> Q2["MySkillQueryRepository"]
E["GovernanceWorkflowAppService"] --> B
E --> D
```

图示来源
- [AdminUserAppService.java:41-55](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminUserAppService.java#L41-L55)
- [GovernanceWorkbenchAppService.java:55-74](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkbenchAppService.java#L55-L74)
- [LabelAdminAppService.java:25-41](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/LabelAdminAppService.java#L25-L41)
- [MySkillAppService.java:32-49](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/MySkillAppService.java#L32-L49)
- [GovernanceWorkflowAppService.java:29-44](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkflowAppService.java#L29-L44)

## 性能考量
- 批量查询与去重：在“我的技能”收藏列表中，先去重再回查技能实体，减少重复查询
- 分页与切片：对大列表采用分页与切片，避免一次性装载过多对象
- 事务后同步：标签更新后使用事务提交后的同步机制重建搜索索引，降低主事务压力
- 复合读模型下沉：治理工作台的多源聚合通过查询仓库完成，减少应用服务中的多次查询与拼接

## 故障排查指南
- 权限不足：管理员角色分配与状态变更会进行平台角色校验，若抛出禁止异常，检查调用者是否具备相应平台角色
- 输入非法：状态与角色代码解析失败会抛出错误，检查传入字符串格式与枚举值
- 资源不存在：用户或标签查询不到时抛出资源不存在异常，核对 ID/Slug 是否正确
- 事务一致性：写操作均在事务中执行，若出现数据不一致，检查事务传播与异常回滚配置

章节来源
- [AdminUserAppService.java:82-109](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminUserAppService.java#L82-L109)
- [AdminUserAppService.java:111-125](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/AdminUserAppService.java#L111-L125)
- [LabelAdminAppService.java:92-103](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/LabelAdminAppService.java#L92-L103)

## 结论
服务层通过“应用服务作为工作流所有者”的设计，实现了清晰的职责划分与良好的可维护性。配合声明式事务、统一异常模型与查询仓库下沉策略，既保证了业务规则的严谨性，也兼顾了性能与扩展性。治理工作流门面进一步提升了跨域操作的一致性与易用性。

## 附录
- 服务层最佳实践
  - 优先表达“做什么”而非“怎么做”，将多源聚合下沉到查询仓库
  - 写操作使用事务，读操作使用只读事务
  - 对外暴露统一的门面服务，内部委派到具体应用服务
  - 使用审计日志记录关键操作，便于追踪与合规