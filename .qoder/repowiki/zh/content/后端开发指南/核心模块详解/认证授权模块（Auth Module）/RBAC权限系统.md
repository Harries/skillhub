# RBAC权限系统

<cite>
**本文档引用的文件**
- [RbacService.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RbacService.java)
- [PlatformRoleDefaults.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/PlatformRoleDefaults.java)
- [Permission.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/Permission.java)
- [Role.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/Role.java)
- [RolePermission.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/RolePermission.java)
- [UserRoleBinding.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/UserRoleBinding.java)
- [UserRoleBindingRepository.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/UserRoleBindingRepository.java)
- [authorization.md](file://document/i18n/en/docusaurus-plugin-content-docs/current/02-administration/security/authorization.md)
- [AuditLogService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向RBAC权限系统的技术文档，聚焦平台级角色与权限模型的设计与实现，涵盖角色定义、权限分配、用户绑定机制、默认角色与继承关系、权限实体设计、动态权限计算与缓存策略、角色权限映射示例、权限检查最佳实践，以及权限粒度控制与安全审计的实现细节。文档同时结合官方文档对平台角色默认值与行为进行说明，并提供可视化图示帮助理解。

## 项目结构
RBAC权限系统主要位于后端模块中，采用分层组织：
- 实体层：角色、权限、角色-权限关联、用户-角色绑定等持久化实体
- 仓储层：用户-角色绑定的JPA仓库接口
- 服务层：RBAC服务负责用户角色与权限的解析与校验
- 文档层：官方文档对平台角色默认值、行为边界与实现细节进行说明

```mermaid
graph TB
subgraph "认证与授权模块"
RBAC["RbacService<br/>用户角色与权限解析"]
Defaults["PlatformRoleDefaults<br/>默认角色注入"]
Repo["UserRoleBindingRepository<br/>用户-角色绑定仓储"]
end
subgraph "领域模型"
Role["Role<br/>角色实体"]
Perm["Permission<br/>权限实体"]
RP["RolePermission<br/>角色-权限关联"]
URB["UserRoleBinding<br/>用户-角色绑定"]
end
subgraph "审计与日志"
AuditSvc["AuditLogService<br/>审计日志记录"]
end
RBAC --> Repo
RBAC --> Defaults
Repo --> URB
URB --> Role
RP --> Perm
RBAC --> RP
RBAC --> Perm
AuditSvc --> RBAC
```

图表来源
- [RbacService.java:1-71](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RbacService.java#L1-L71)
- [PlatformRoleDefaults.java:1-28](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/PlatformRoleDefaults.java#L1-L28)
- [UserRoleBindingRepository.java:1-21](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/UserRoleBindingRepository.java#L1-L21)
- [Role.java:1-38](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/Role.java#L1-L38)
- [Permission.java:1-25](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/Permission.java#L1-L25)
- [RolePermission.java:1-41](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/RolePermission.java#L1-L41)
- [UserRoleBinding.java:1-41](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/UserRoleBinding.java#L1-L41)
- [AuditLogService.java:1-46](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java#L1-L46)

章节来源
- [RbacService.java:1-71](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RbacService.java#L1-L71)
- [authorization.md:1-65](file://document/i18n/en/docusaurus-plugin-content-docs/current/02-administration/security/authorization.md#L1-L65)

## 核心组件
- 角色实体：描述角色标识、名称、系统标记与创建时间
- 权限实体：描述权限标识、名称与分组
- 角色-权限关联：多对多中间表，建立角色到权限的映射
- 用户-角色绑定：用户到角色的直接绑定，支持唯一约束
- 用户-角色绑定仓储：提供按用户、角色代码等维度的查询能力
- RBAC服务：解析用户角色集合与权限集合，支持权限与角色校验
- 默认角色注入：当用户没有显式平台角色时，自动注入默认用户角色

章节来源
- [Role.java:1-38](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/Role.java#L1-L38)
- [Permission.java:1-25](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/Permission.java#L1-L25)
- [RolePermission.java:1-41](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/RolePermission.java#L1-L41)
- [UserRoleBinding.java:1-41](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/UserRoleBinding.java#L1-L41)
- [UserRoleBindingRepository.java:1-21](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/UserRoleBindingRepository.java#L1-L21)
- [RbacService.java:1-71](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RbacService.java#L1-L71)
- [PlatformRoleDefaults.java:1-28](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/PlatformRoleDefaults.java#L1-L28)

## 架构总览
RBAC服务通过仓储获取用户的角色绑定，再根据绑定的角色ID集合查询对应权限码集合；若用户拥有超级管理员角色，则直接返回全部权限码。默认角色注入确保未显式绑定任何平台角色的用户也能获得基础“普通用户”角色。

```mermaid
sequenceDiagram
participant C as "调用方"
participant Svc as "RbacService"
participant Repo as "UserRoleBindingRepository"
participant EM as "EntityManager"
participant DB as "数据库"
C->>Svc : "getUserPermissions(userId)"
Svc->>Repo : "findByUserId(userId)"
Repo-->>Svc : "List<UserRoleBinding>"
Svc->>Svc : "提取角色ID集合"
alt "包含超级管理员"
Svc->>EM : "查询全部权限码"
EM-->>Svc : "Set<String>(权限码)"
else "非超级管理员"
Svc->>EM : "按角色ID集合查询权限码"
EM-->>Svc : "Set<String>(权限码)"
end
Svc-->>C : "返回权限码集合"
```

图表来源
- [RbacService.java:41-61](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RbacService.java#L41-L61)
- [UserRoleBindingRepository.java:14-16](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/UserRoleBindingRepository.java#L14-L16)

章节来源
- [RbacService.java:1-71](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RbacService.java#L1-L71)
- [authorization.md:37-42](file://document/i18n/en/docusaurus-plugin-content-docs/current/02-administration/security/authorization.md#L37-L42)

## 详细组件分析

### 角色与权限实体设计
- 角色实体包含唯一标识、代码、名称、系统标记与创建时间，用于区分系统内置角色与业务角色
- 权限实体包含唯一标识、权限码、名称与分组，权限码作为权限的全局唯一标识
- 角色-权限关联为复合主键的中间表，支持多角色多权限的灵活映射
- 用户-角色绑定为用户到角色的直接映射，具备唯一性约束，防止重复绑定

```mermaid
erDiagram
ROLE {
bigint id PK
string code UK
string name
boolean system
timestamp created_at
}
PERMISSION {
bigint id PK
string code UK
string name
string group_code
}
ROLE_PERMISSION {
bigint role_id PK
bigint permission_id PK
}
USER_ROLE_BINDING {
bigint id PK
string user_id
bigint role_id FK
timestamp created_at
}
ROLE ||--o{ ROLE_PERMISSION : "拥有"
PERMISSION ||--o{ ROLE_PERMISSION : "被授予"
ROLE ||--o{ USER_ROLE_BINDING : "被绑定"
USER_ROLE_BINDING ||--|| ROLE : "指向"
```

图表来源
- [Role.java:1-38](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/Role.java#L1-L38)
- [Permission.java:1-25](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/Permission.java#L1-L25)
- [RolePermission.java:1-41](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/RolePermission.java#L1-L41)
- [UserRoleBinding.java:1-41](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/UserRoleBinding.java#L1-L41)

章节来源
- [Role.java:1-38](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/Role.java#L1-L38)
- [Permission.java:1-25](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/Permission.java#L1-L25)
- [RolePermission.java:1-41](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/RolePermission.java#L1-L41)
- [UserRoleBinding.java:1-41](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/UserRoleBinding.java#L1-L41)

### 用户角色绑定与默认值
- 用户-角色绑定仓储提供按用户ID、角色代码等条件的批量查询与删除能力
- 默认角色注入逻辑在用户没有任何显式平台角色时，自动添加“普通用户”角色，保证最小可用权限集
- 平台角色默认值与行为在官方文档中有明确说明，包括超级管理员、技能管理员、用户管理员、审计员与默认用户角色

```mermaid
flowchart TD
Start(["开始"]) --> LoadBindings["加载用户角色绑定"]
LoadBindings --> HasExplicit{"存在显式平台角色？"}
HasExplicit --> |是| Normalize["保留显式角色集合"]
HasExplicit --> |否| InjectDefault["注入默认用户角色"]
Normalize --> Done(["结束"])
InjectDefault --> Done
```

图表来源
- [PlatformRoleDefaults.java:17-26](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/PlatformRoleDefaults.java#L17-L26)
- [RbacService.java:35-39](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RbacService.java#L35-L39)

章节来源
- [UserRoleBindingRepository.java:14-20](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/UserRoleBindingRepository.java#L14-L20)
- [PlatformRoleDefaults.java:1-28](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/PlatformRoleDefaults.java#L1-L28)
- [authorization.md:31-35](file://document/i18n/en/docusaurus-plugin-content-docs/current/02-administration/security/authorization.md#L31-L35)

### 动态权限计算与缓存策略
- 动态权限计算：RBAC服务根据用户绑定的角色ID集合，查询角色-权限映射以得到权限码集合；若包含超级管理员角色则直接返回全量权限码
- 缓存策略：当前实现未见专用缓存层，权限计算依赖数据库查询。建议在高并发场景下引入本地缓存或分布式缓存，结合失效策略与一致性保障

```mermaid
sequenceDiagram
participant Svc as "RbacService"
participant Repo as "UserRoleBindingRepository"
participant EM as "EntityManager"
Svc->>Repo : "findByUserId(userId)"
Repo-->>Svc : "List<UserRoleBinding>"
Svc->>Svc : "提取角色ID集合"
alt "包含超级管理员"
Svc->>EM : "查询全部权限码"
EM-->>Svc : "Set<String>"
else "非超级管理员"
Svc->>EM : "按角色ID集合查询权限码"
EM-->>Svc : "Set<String>"
end
```

图表来源
- [RbacService.java:41-61](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RbacService.java#L41-L61)

章节来源
- [RbacService.java:1-71](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RbacService.java#L1-L71)

### 权限检查最佳实践
- 在进入业务处理前，先进行权限检查，避免不必要的资源消耗
- 对于高频路径，建议结合缓存与批量查询优化，减少数据库往返
- 对于超级管理员短路逻辑，应保持在权限检查流程的早期阶段，以提升性能
- 对权限码的使用应统一管理，避免硬编码，便于审计与变更

章节来源
- [authorization.md:37-42](file://document/i18n/en/docusaurus-plugin-content-docs/current/02-administration/security/authorization.md#L37-L42)

### 角色权限映射示例
- 超级管理员：拥有全部权限码，可访问平台内所有受控端点
- 技能管理员：可访问技能治理相关管理端点，可隐藏/取消隐藏技能、撤销版本、处理报告与评审任务
- 用户管理员：可访问用户管理端点，可列表用户、审批用户、启用/禁用用户、变更平台角色
- 审计员：仅具备只读审计访问权限，可查看审计日志与指标数据
- 默认用户：未显式绑定任何平台角色时，自动注入“普通用户”，具备基本登录后的最小权限

章节来源
- [authorization.md:18-42](file://document/i18n/en/docusaurus-plugin-content-docs/current/02-administration/security/authorization.md#L18-L42)

### 权限粒度控制与安全审计
- 权限粒度：权限实体包含权限码与分组字段，便于按功能域或模块进行细粒度控制
- 安全审计：审计服务负责记录管理员与安全相关的关键操作，包含操作者、目标类型、目标ID、请求ID、客户端IP、User-Agent与详情等字段，便于事后追溯

章节来源
- [Permission.java:12-19](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/Permission.java#L12-L19)
- [AuditLogService.java:23-44](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java#L23-L44)

## 依赖关系分析
RBAC服务依赖用户-角色绑定仓储与JPA实体管理器进行权限展开；默认角色注入工具类为角色集合提供兜底；权限实体与角色-权限关联共同构成权限映射的核心数据结构。

```mermaid
classDiagram
class RbacService {
+getUserRoleCodes(userId)
+getUserPermissions(userId)
+hasPermission(userId, code)
+hasRole(userId, code)
}
class PlatformRoleDefaults {
+withDefaultUserRole(roles)
}
class UserRoleBindingRepository {
+findByUserId(userId)
+findByUserIdIn(ids)
+findByRole_Code(code)
+deleteByUserId(userId)
}
class Role
class Permission
class RolePermission
class UserRoleBinding
RbacService --> UserRoleBindingRepository : "使用"
RbacService --> PlatformRoleDefaults : "使用"
UserRoleBindingRepository --> UserRoleBinding : "查询"
UserRoleBinding --> Role : "关联"
Role --> RolePermission : "拥有"
RolePermission --> Permission : "授予"
```

图表来源
- [RbacService.java:1-71](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RbacService.java#L1-L71)
- [PlatformRoleDefaults.java:1-28](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/PlatformRoleDefaults.java#L1-L28)
- [UserRoleBindingRepository.java:1-21](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/UserRoleBindingRepository.java#L1-L21)
- [UserRoleBinding.java:1-41](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/UserRoleBinding.java#L1-L41)
- [RolePermission.java:1-41](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/RolePermission.java#L1-L41)
- [Permission.java:1-25](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/Permission.java#L1-L25)
- [Role.java:1-38](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/Role.java#L1-L38)

章节来源
- [RbacService.java:1-71](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RbacService.java#L1-L71)
- [UserRoleBindingRepository.java:1-21](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/UserRoleBindingRepository.java#L1-L21)

## 性能考虑
- 数据库查询：权限展开依赖JPA查询，建议在用户角色数量有限的前提下保持良好性能
- 缓存策略：对于高频权限检查，可在应用层引入缓存（如本地缓存或Redis），并设置合理的TTL与失效策略
- 批量查询：对多用户权限查询可采用批量查询与合并策略，减少数据库压力
- 超级管理员短路：在权限检查早期识别超级管理员，避免后续昂贵的权限展开查询

## 故障排查指南
- 无权限问题：确认用户是否具有超级管理员角色；若无，检查角色-权限映射是否正确配置
- 默认角色缺失：若用户未显式绑定任何平台角色，应确认默认用户角色已正确注入
- 绑定冲突：检查用户-角色绑定是否存在重复或冲突，确保唯一性约束生效
- 审计缺失：确认审计服务是否正常记录关键操作，核对审计日志字段完整性

章节来源
- [authorization.md:37-42](file://document/i18n/en/docusaurus-plugin-content-docs/current/02-administration/security/authorization.md#L37-L42)
- [AuditLogService.java:23-44](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/audit/AuditLogService.java#L23-L44)

## 结论
本RBAC权限系统通过清晰的角色、权限与绑定模型，实现了平台级权限的动态解析与校验。默认角色注入确保了最小可用权限集，而超级管理员的短路逻辑提升了权限检查效率。建议在生产环境中引入缓存与批量查询优化，并完善权限粒度与审计日志，以满足高并发与合规要求。

## 附录
- 平台角色与默认值说明参见官方文档
- 权限实体的分组字段可用于进一步细化权限域划分

章节来源
- [authorization.md:18-65](file://document/i18n/en/docusaurus-plugin-content-docs/current/02-administration/security/authorization.md#L18-L65)