# 命名空间领域（Namespace Domain）

<cite>
**本文引用的文件**
- [Namespace.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/Namespace.java)
- [NamespaceMember.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceMember.java)
- [NamespaceGovernanceService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceGovernanceService.java)
- [GlobalNamespaceMembershipService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/GlobalNamespaceMembershipService.java)
- [NamespaceAccessPolicy.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceAccessPolicy.java)
- [NamespaceRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceRepository.java)
- [NamespaceMemberRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceMemberRepository.java)
- [BootstrapAdminInitializer.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/bootstrap/BootstrapAdminInitializer.java)
- [LocalDevDataInitializer.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/bootstrap/LocalDevDataInitializer.java)
- [NamespaceController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NamespaceController.java)
- [NamespacePortalCommandAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalCommandAppService.java)
- [NamespacePortalQueryAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalQueryAppService.java)
- [NamespaceMemberCandidateService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespaceMemberCandidateService.java)
- [NamespaceCandidateUserResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/NamespaceCandidateUserResponse.java)
- [NamespaceRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/NamespaceRequest.java)
- [NamespaceResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/NamespaceResponse.java)
- [MyNamespaceResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/MyNamespaceResponse.java)
- [NamespaceLifecycleRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/NamespaceLifecycleRequest.java)
- [GovernanceController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java)
- [GovernanceWorkbenchAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkbenchAppService.java)
- [GovernanceWorkflowAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkflowAppService.java)
- [JpaGovernanceQueryRepository.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/repository/JpaGovernanceQueryRepository.java)
- [GovernanceNotificationService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/governance/GovernanceNotificationService.java)
- [AuditLogService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java)
- [DomainBadRequestException.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/DomainBadRequestException.java)
- [DomainForbiddenException.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/DomainForbiddenException.java)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 引言
本文件系统性梳理SkillHub命名空间领域（Namespace Domain）的设计与实现，覆盖实体模型、状态管理、访问控制、成员与角色、全局成员服务、治理流程、候选查询与权限检查等关键能力，并结合代码级图示与路径引用，帮助读者快速理解并高效扩展该领域。

## 项目结构
命名空间领域主要由以下层次构成：
- 领域模型层：命名空间实体、成员实体、访问策略接口与枚举类型
- 领域服务层：治理服务、全局成员服务、候选查询服务
- 应用服务层：门户命令/查询应用服务、控制器
- 基础设施层：仓储接口、审计日志服务、异常定义

```mermaid
graph TB
subgraph "应用层"
NC["NamespaceController"]
NPCAS["NamespacePortalCommandAppService"]
NPQAS["NamespacePortalQueryAppService"]
NMC["NamespaceMemberCandidateService"]
GC["GovernanceController"]
end
subgraph "领域服务层"
NG["NamespaceGovernanceService"]
GNMS["GlobalNamespaceMembershipService"]
GAP["NamespaceAccessPolicy"]
end
subgraph "领域模型层"
NS["Namespace 实体"]
NM["NamespaceMember 实体"]
NR["NamespaceRepository"]
NMR["NamespaceMemberRepository"]
end
subgraph "基础设施层"
AL["AuditLogService"]
EX1["DomainBadRequestException"]
EX2["DomainForbiddenException"]
end
NC --> NPCAS
NC --> NPQAS
NC --> NMC
GC --> NG
NPCAS --> NG
NPQAS --> NR
NMC --> NMR
NG --> NR
NG --> NMR
NG --> GAP
NG --> AL
GNMS --> NR
GNMS --> NMR
NR --> NS
NMR --> NM
NG --> EX1
NG --> EX2
```

图表来源
- [NamespaceController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NamespaceController.java)
- [NamespacePortalCommandAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalCommandAppService.java)
- [NamespacePortalQueryAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalQueryAppService.java)
- [NamespaceMemberCandidateService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespaceMemberCandidateService.java)
- [GovernanceController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/GovernanceController.java)
- [NamespaceGovernanceService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceGovernanceService.java)
- [GlobalNamespaceMembershipService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/GlobalNamespaceMembershipService.java)
- [NamespaceAccessPolicy.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceAccessPolicy.java)
- [Namespace.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/Namespace.java)
- [NamespaceMember.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceMember.java)
- [NamespaceRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceRepository.java)
- [NamespaceMemberRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceMemberRepository.java)
- [AuditLogService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java)
- [DomainBadRequestException.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/DomainBadRequestException.java)
- [DomainForbiddenException.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/DomainForbiddenException.java)

章节来源
- [Namespace.java:1-78](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/Namespace.java#L1-L78)
- [NamespaceMember.java:1-60](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceMember.java#L1-L60)
- [NamespaceGovernanceService.java:1-147](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceGovernanceService.java#L1-L147)
- [GlobalNamespaceMembershipService.java:1-34](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/GlobalNamespaceMembershipService.java#L1-L34)

## 核心组件
- 命名空间实体：包含标识、唯一slug、显示名、状态、类型、头像、描述、创建者及时间戳等字段，提供持久化前后置钩子以维护更新时间。
- 成员实体：记录用户在命名空间内的角色，具备唯一约束（命名空间+用户），并维护创建/更新时间。
- 访问策略接口：定义生命周期治理动作的授权判定（冻结/解冻/归档/恢复）与不可变命名空间保护。
- 治理服务：封装状态转换、权限校验、审计日志记录，确保治理流程可追溯且受控。
- 全局成员服务：为新激活用户自动加入内置“global”命名空间，保证全局可见性与基础权限。
- 候选查询服务：支持按条件检索命名空间成员候选，用于邀请或添加成员场景。
- 控制器与应用服务：对外暴露命名空间的创建、查询、治理等能力；封装DTO与响应对象。

章节来源
- [Namespace.java:14-29](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/Namespace.java#L14-L29)
- [NamespaceMember.java:15-23](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceMember.java#L15-L23)
- [NamespaceAccessPolicy.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceAccessPolicy.java)
- [NamespaceGovernanceService.java:31-126](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceGovernanceService.java#L31-L126)
- [GlobalNamespaceMembershipService.java:23-32](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/GlobalNamespaceMembershipService.java#L23-L32)
- [NamespaceMemberCandidateService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespaceMemberCandidateService.java)
- [NamespaceController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NamespaceController.java)
- [NamespacePortalCommandAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalCommandAppService.java)
- [NamespacePortalQueryAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalQueryAppService.java)

## 架构总览
命名空间领域遵循分层架构：应用层负责编排与接口暴露，领域层专注业务规则与不变量，仓储层屏蔽数据访问细节。治理流程通过访问策略与审计服务共同保障安全性与可追溯性。

```mermaid
sequenceDiagram
participant C as "客户端"
participant Ctrl as "NamespaceController"
participant Cmd as "NamespacePortalCommandAppService"
participant Gov as "NamespaceGovernanceService"
participant Policy as "NamespaceAccessPolicy"
participant Repo as "NamespaceRepository"
participant MemRepo as "NamespaceMemberRepository"
participant Audit as "AuditLogService"
C->>Ctrl : "提交治理请求"
Ctrl->>Cmd : "委派治理操作"
Cmd->>Gov : "执行状态转换"
Gov->>Repo : "按slug加载命名空间"
Gov->>MemRepo : "查询用户角色"
Gov->>Policy : "校验治理权限"
Policy-->>Gov : "返回授权结果"
alt "授权通过"
Gov->>Repo : "保存新状态"
Gov->>Audit : "记录审计日志"
Audit-->>Gov : "完成"
Gov-->>Cmd : "返回更新后的命名空间"
Cmd-->>Ctrl : "返回成功响应"
else "授权失败或状态非法"
Gov-->>Cmd : "抛出异常"
Cmd-->>Ctrl : "异常传播"
end
```

图表来源
- [NamespaceController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NamespaceController.java)
- [NamespacePortalCommandAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalCommandAppService.java)
- [NamespaceGovernanceService.java:31-126](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceGovernanceService.java#L31-L126)
- [NamespaceAccessPolicy.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceAccessPolicy.java)
- [NamespaceRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceRepository.java)
- [NamespaceMemberRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceMemberRepository.java)
- [AuditLogService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java)

## 详细组件分析

### 命名空间实体模型
- 字段与约束：slug唯一且长度限制、状态默认值、类型枚举、头像URL、描述、创建者与时间戳。
- 生命周期钩子：持久化前设置createdAt与updatedAt；更新前刷新updatedAt。
- 设计要点：使用字符串枚举存储状态与类型，便于跨模块一致表达；统一UTC时间戳便于审计与对账。

```mermaid
classDiagram
class Namespace {
+Long id
+String slug
+String displayName
+NamespaceStatus status
+String description
+NamespaceType type
+String avatarUrl
+String createdBy
+Instant createdAt
+Instant updatedAt
}
class NamespaceMember {
+Long id
+Long namespaceId
+String userId
+NamespaceRole role
+Instant createdAt
+Instant updatedAt
}
class NamespaceRepository
class NamespaceMemberRepository
class NamespaceAccessPolicy
class NamespaceGovernanceService
class GlobalNamespaceMembershipService
NamespaceGovernanceService --> NamespaceRepository : "依赖"
NamespaceGovernanceService --> NamespaceMemberRepository : "依赖"
NamespaceGovernanceService --> NamespaceAccessPolicy : "依赖"
GlobalNamespaceMembershipService --> NamespaceRepository : "依赖"
GlobalNamespaceMembershipService --> NamespaceMemberRepository : "依赖"
NamespaceMember --> Namespace : "多对一"
```

图表来源
- [Namespace.java:10-49](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/Namespace.java#L10-L49)
- [NamespaceMember.java:10-37](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceMember.java#L10-L37)
- [NamespaceRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceRepository.java)
- [NamespaceMemberRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceMemberRepository.java)
- [NamespaceAccessPolicy.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceAccessPolicy.java)
- [NamespaceGovernanceService.java:16-29](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceGovernanceService.java#L16-L29)
- [GlobalNamespaceMembershipService.java:17-21](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/GlobalNamespaceMembershipService.java#L17-L21)

章节来源
- [Namespace.java:14-49](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/Namespace.java#L14-L49)
- [NamespaceMember.java:15-37](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceMember.java#L15-L37)

### 状态管理与生命周期治理
- 支持的状态：ACTIVE、FROZEN、ARCHIVED。
- 可执行的治理动作：freeze、unfreeze、archive、restore。
- 权限判定：基于调用者在目标命名空间的角色与访问策略接口决定是否允许。
- 审计记录：所有治理动作均记录到审计日志，包含操作人、IP、UA、原因等上下文。

```mermaid
flowchart TD
Start(["开始治理"]) --> Load["按slug加载命名空间"]
Load --> CheckImmutable{"是否为不可变命名空间"}
CheckImmutable --> |是| ThrowImmutable["抛出不可变错误"]
CheckImmutable --> |否| RequireRole["查询调用者角色"]
RequireRole --> RoleFound{"是否找到角色"}
RoleFound --> |否| ThrowNoMember["抛出无成员错误"]
RoleFound --> |是| CheckPolicy["访问策略校验"]
CheckPolicy --> PolicyAllow{"策略允许？"}
PolicyAllow --> |否| ThrowForbidden["抛出禁止错误"]
PolicyAllow --> |是| ValidateState["校验当前状态与目标动作"]
ValidateState --> Save["保存新状态"]
Save --> Audit["记录审计日志"]
Audit --> Done(["结束"])
ThrowImmutable --> Done
ThrowNoMember --> Done
ThrowForbidden --> Done
```

图表来源
- [NamespaceGovernanceService.java:31-126](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceGovernanceService.java#L31-L126)
- [DomainBadRequestException.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/DomainBadRequestException.java)
- [DomainForbiddenException.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/DomainForbiddenException.java)
- [AuditLogService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java)

章节来源
- [NamespaceGovernanceService.java:31-147](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceGovernanceService.java#L31-L147)

### 访问控制策略与权限继承
- 访问策略接口：定义canFreeze/canUnfreeze/canArchive/canRestore与isImmutable等判定方法。
- 角色要求：治理动作通常需要特定角色（如拥有者/管理员），由requireRole从成员表查询。
- 不可变命名空间：系统保留命名空间（如“global”）不可被治理或删除，防止破坏全局一致性。

章节来源
- [NamespaceAccessPolicy.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceAccessPolicy.java)
- [NamespaceGovernanceService.java:113-126](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceGovernanceService.java#L113-L126)

### 成员管理机制与角色分配
- 唯一约束：同一命名空间内用户仅能存在一条成员记录。
- 角色枚举：支持多种角色（例如MEMBER、OWNER等），不同角色对应不同治理权限。
- 自动加入：新激活用户自动成为“global”命名空间成员，确保其具备全局可见性与基础权限。

```mermaid
sequenceDiagram
participant Boot as "BootstrapAdminInitializer/LocalDevDataInitializer"
participant Repo as "NamespaceRepository"
participant MemRepo as "NamespaceMemberRepository"
participant GNMS as "GlobalNamespaceMembershipService"
Boot->>Repo : "查询slug='global'的命名空间"
Repo-->>Boot : "返回global命名空间"
Boot->>MemRepo : "查询用户是否已为global成员"
alt "不存在"
Boot->>GNMS : "ensureMember(userId)"
GNMS->>MemRepo : "保存MEMBER角色记录"
else "已存在"
Boot-->>Boot : "无需处理"
end
```

图表来源
- [BootstrapAdminInitializer.java:102-106](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/bootstrap/BootstrapAdminInitializer.java#L102-L106)
- [LocalDevDataInitializer.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/bootstrap/LocalDevDataInitializer.java)
- [GlobalNamespaceMembershipService.java:23-32](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/GlobalNamespaceMembershipService.java#L23-L32)
- [NamespaceRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceRepository.java)
- [NamespaceMemberRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceMemberRepository.java)

章节来源
- [NamespaceMember.java:8-9](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceMember.java#L8-L9)
- [GlobalNamespaceMembershipService.java:23-32](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/GlobalNamespaceMembershipService.java#L23-L32)
- [BootstrapAdminInitializer.java:102-106](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/bootstrap/BootstrapAdminInitializer.java#L102-L106)

### 全局命名空间成员服务
- 目标：确保每个活跃用户都属于“global”命名空间。
- 行为：若不存在则创建MEMBER角色记录；若已存在则跳过。
- 事务性：在单个事务中完成查询与保存，避免并发竞态。

章节来源
- [GlobalNamespaceMembershipService.java:23-32](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/GlobalNamespaceMembershipService.java#L23-L32)

### 命名空间治理服务与权限检查
- 责任边界：集中处理治理动作、权限校验、状态变更与审计。
- 错误处理：针对状态不合法、无成员身份、权限不足分别抛出明确异常。
- 审计：统一格式记录操作上下文，便于合规与追踪。

章节来源
- [NamespaceGovernanceService.java:31-147](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceGovernanceService.java#L31-L147)

### 候选查询与成员管理
- 候选查询：根据命名空间与查询条件返回潜在成员列表，用于邀请或添加成员。
- DTO映射：使用NamespaceCandidateUserResponse等DTO承载查询结果。
- 批量操作：建议在应用层聚合请求，减少数据库往返；在仓储层支持批量插入/查询以提升吞吐。

章节来源
- [NamespaceMemberCandidateService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespaceMemberCandidateService.java)
- [NamespaceCandidateUserResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/NamespaceCandidateUserResponse.java)

### 控制器与应用服务
- 控制器：封装HTTP接口，接收请求参数（如NamespaceRequest、NamespaceLifecycleRequest），调用应用服务。
- 应用服务：组合领域服务与仓储，编排业务流程；查询类应用服务对接NamespacePortalQueryAppService；命令类应用服务对接NamespacePortalCommandAppService。
- 响应对象：使用NamespaceResponse、MyNamespaceResponse等DTO输出结果。

章节来源
- [NamespaceController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NamespaceController.java)
- [NamespacePortalCommandAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalCommandAppService.java)
- [NamespacePortalQueryAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalQueryAppService.java)
- [NamespaceRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/NamespaceRequest.java)
- [NamespaceResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/NamespaceResponse.java)
- [MyNamespaceResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/MyNamespaceResponse.java)
- [NamespaceLifecycleRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/NamespaceLifecycleRequest.java)

## 依赖分析
- 组件耦合：治理服务依赖仓储与访问策略；全局成员服务依赖仓储；控制器依赖应用服务；应用服务依赖领域服务与仓储。
- 外部依赖：异常类型与审计服务作为横切关注点注入各层。
- 循环依赖：当前结构未见循环依赖迹象，职责清晰。

```mermaid
graph LR
NC["NamespaceController"] --> NPCAS["NamespacePortalCommandAppService"]
NC --> NPQAS["NamespacePortalQueryAppService"]
NPCAS --> NG["NamespaceGovernanceService"]
NPQAS --> NR["NamespaceRepository"]
NG --> NMR["NamespaceMemberRepository"]
NG --> GAP["NamespaceAccessPolicy"]
GNMS["GlobalNamespaceMembershipService"] --> NR
GNMS --> NMR
NG --> AL["AuditLogService"]
NG --> EX1["DomainBadRequestException"]
NG --> EX2["DomainForbiddenException"]
```

图表来源
- [NamespaceController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NamespaceController.java)
- [NamespacePortalCommandAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalCommandAppService.java)
- [NamespacePortalQueryAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalQueryAppService.java)
- [NamespaceGovernanceService.java:16-29](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceGovernanceService.java#L16-L29)
- [GlobalNamespaceMembershipService.java:17-21](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/GlobalNamespaceMembershipService.java#L17-L21)
- [NamespaceAccessPolicy.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceAccessPolicy.java)
- [NamespaceRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceRepository.java)
- [NamespaceMemberRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceMemberRepository.java)
- [AuditLogService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java)
- [DomainBadRequestException.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/DomainBadRequestException.java)
- [DomainForbiddenException.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/DomainForbiddenException.java)

章节来源
- [NamespaceGovernanceService.java:16-29](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceGovernanceService.java#L16-L29)
- [GlobalNamespaceMembershipService.java:17-21](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/GlobalNamespaceMembershipService.java#L17-L21)

## 性能考量
- slug唯一索引：命名空间slug唯一约束可有效支撑按slug快速定位，降低查询成本。
- 成员唯一约束：命名空间+用户唯一约束避免重复成员记录，减少冗余扫描。
- 批量操作优化：应用层聚合请求，仓储层支持批量插入/查询，减少网络往返与锁竞争。
- 缓存策略：对常用查询（如“global”命名空间、用户所属命名空间列表）引入只增式缓存，降低热点查询压力。
- 并发控制：治理操作采用事务包裹，结合数据库唯一约束与乐观锁，确保一致性与高可用。

## 故障排查指南
- 常见错误类型
  - 状态转换非法：当命名空间状态与目标动作不匹配时抛出“状态转换无效”异常。
  - 权限不足：调用者非命名空间成员或角色不满足策略要求时抛出“禁止访问”异常。
  - 不可变命名空间：对系统保留命名空间进行治理时抛出“系统不可变”异常。
- 排查步骤
  - 确认调用者是否为目标命名空间成员，以及其角色是否满足策略。
  - 核对命名空间当前状态与目标动作是否匹配。
  - 检查审计日志，定位具体操作人、IP、UA与原因。
  - 对高频查询引入缓存并监控命中率，识别热点键与冷数据。

章节来源
- [DomainBadRequestException.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/DomainBadRequestException.java)
- [DomainForbiddenException.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/shared/exception/DomainForbiddenException.java)
- [NamespaceGovernanceService.java:40-44](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceGovernanceService.java#L40-L44)
- [NamespaceGovernanceService.java:116-118](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceGovernanceService.java#L116-L118)

## 结论
命名空间领域通过清晰的实体模型、严格的访问策略与完善的治理流程，实现了对命名空间生命周期的可控管理。配合全局成员服务与候选查询能力，既保证了系统的全局一致性，又提升了成员管理的易用性。未来可在缓存与批量操作方面进一步优化，以应对更大规模的并发与数据体量。

## 附录
- 术语
  - 命名空间：组织资源与成员的逻辑容器，支持团队/项目等不同类型。
  - 成员：绑定用户与命名空间的关系，携带角色信息。
  - 治理：对命名空间状态进行冻结、解冻、归档、恢复等操作。
  - 访问策略：定义治理动作的授权规则与不可变保护。
- 最佳实践
  - 在创建命名空间时严格校验slug唯一性与合法性。
  - 使用事务包裹治理操作，确保状态一致性。
  - 对高频查询引入缓存，定期清理过期数据。
  - 审计日志保留完整上下文，满足合规要求。