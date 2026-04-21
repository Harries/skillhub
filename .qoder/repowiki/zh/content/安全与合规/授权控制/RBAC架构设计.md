# RBAC架构设计

<cite>
**本文引用的文件**
- [RbacService.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RbacService.java)
- [PlatformRoleDefaults.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/PlatformRoleDefaults.java)
- [PlatformPrincipal.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/PlatformPrincipal.java)
- [Permission.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/Permission.java)
- [Role.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/Role.java)
- [RolePermission.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/RolePermission.java)
- [UserRoleBinding.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/UserRoleBinding.java)
- [UserRoleBindingRepository.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/UserRoleBindingRepository.java)
- [AdminUserRoleUpdateRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/AdminUserRoleUpdateRequest.java)
- [UpdateMemberRoleRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/UpdateMemberRoleRequest.java)
- [NamespaceRole.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceRole.java)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 引言
本文件系统性阐述SkillHub平台的RBAC（基于角色的访问控制）架构设计与实现，重点覆盖以下方面：
- 角色与权限模型：角色定义、权限分配与多对多映射、默认角色与超级管理员特权。
- RbacService核心能力：用户角色解析、权限集合计算、权限与角色校验、动态权限更新路径。
- 平台默认角色与权限边界：默认用户角色、超级管理员特权、命名空间角色扩展。
- 角色-权限映射与传递：通过中间表实现的多对多关系与权限展开逻辑。
- 最佳实践：角色层次设计、权限最小化、冲突规避策略。
- 配置与示例：通过DTO与领域枚举进行角色变更与权限校验的参考路径。

## 项目结构
RBAC相关代码集中在后端模块中，采用分层组织：
- 实体层：角色、权限、角色-权限关联、用户-角色绑定。
- 仓储层：用户-角色绑定的JPA仓库接口。
- 服务层：RbacService负责权限解析与校验；PlatformRoleDefaults提供默认角色保障；PlatformPrincipal承载认证主体的角色集合。
- 应用层：管理员与成员角色更新请求DTO，用于外部调用时的角色变更入口。

```mermaid
graph TB
subgraph "认证与授权模块"
RBAC["RbacService<br/>权限解析与校验"]
PRD["PlatformRoleDefaults<br/>默认角色保障"]
PP["PlatformPrincipal<br/>认证主体"]
end
subgraph "实体与仓储"
ROLE["Role<br/>角色"]
PERM["Permission<br/>权限"]
RP["RolePermission<br/>角色-权限映射"]
URB["UserRoleBinding<br/>用户-角色绑定"]
URBR["UserRoleBindingRepository<br/>用户-角色绑定仓库"]
end
subgraph "应用层"
ADMIN_REQ["AdminUserRoleUpdateRequest<br/>管理员角色更新"]
MEMBER_REQ["UpdateMemberRoleRequest<br/>成员角色更新"]
NS_ROLE["NamespaceRole<br/>命名空间角色枚举"]
end
RBAC --> URBR
RBAC --> RP
RBAC --> PERM
RBAC --> ROLE
PRD --> RBAC
PP --> RBAC
URBR --> URB
URB --> ROLE
RP --> PERM
ADMIN_REQ --> URBR
MEMBER_REQ --> URBR
NS_ROLE --> ROLE
```

图表来源
- [RbacService.java:25-70](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RbacService.java#L25-L70)
- [PlatformRoleDefaults.java:10-27](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/PlatformRoleDefaults.java#L10-L27)
- [PlatformPrincipal.java:9-16](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/PlatformPrincipal.java#L9-L16)
- [Permission.java:5-24](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/Permission.java#L5-L24)
- [Role.java:7-37](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/Role.java#L7-L37)
- [RolePermission.java:7-40](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/RolePermission.java#L7-L40)
- [UserRoleBinding.java:7-40](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/UserRoleBinding.java#L7-L40)
- [UserRoleBindingRepository.java:14-20](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/UserRoleBindingRepository.java#L14-L20)
- [AdminUserRoleUpdateRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/AdminUserRoleUpdateRequest.java)
- [UpdateMemberRoleRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/UpdateMemberRoleRequest.java)
- [NamespaceRole.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceRole.java)

章节来源
- [RbacService.java:14-23](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RbacService.java#L14-L23)
- [UserRoleBindingRepository.java:10-20](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/UserRoleBindingRepository.java#L10-L20)

## 核心组件
- RbacService：从持久化绑定中解析用户角色与权限，支持快速查询与权限校验，并内置超级管理员特权。
- PlatformRoleDefaults：确保用户至少拥有默认用户角色，避免空角色集导致的权限缺失。
- PlatformPrincipal：跨会话、OAuth与API Token场景共享的认证主体，携带用户角色集合。
- 实体与映射：Role、Permission、RolePermission、UserRoleBinding构成完整的RBAC数据模型。
- 仓储：UserRoleBindingRepository提供按用户、角色代码等维度的查询与批量删除能力。
- 应用层DTO：AdminUserRoleUpdateRequest与UpdateMemberRoleRequest为角色变更提供输入契约。

章节来源
- [RbacService.java:25-70](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RbacService.java#L25-L70)
- [PlatformRoleDefaults.java:10-27](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/PlatformRoleDefaults.java#L10-L27)
- [PlatformPrincipal.java:9-16](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/PlatformPrincipal.java#L9-L16)
- [UserRoleBindingRepository.java:14-20](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/UserRoleBindingRepository.java#L14-L20)

## 架构总览
RBAC在SkillHub中的运行流程如下：
- 用户登录后，系统根据用户ID加载其角色绑定，解析出角色代码集合。
- 若存在超级管理员角色，则授予全部权限；否则通过角色-权限映射查询权限集合。
- 权限校验以Set.contains方式执行，O(1)时间复杂度完成。
- 默认角色保障确保匿名或新用户具备基础权限边界。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Service as "RbacService"
participant Repo as "UserRoleBindingRepository"
participant EM as "EntityManager"
participant DB as "数据库"
Client->>Service : "hasPermission(userId, code)"
Service->>Repo : "findByUserId(userId)"
Repo-->>Service : "List<UserRoleBinding>"
Service->>Service : "解析角色ID集合"
alt "包含超级管理员角色"
Service->>EM : "查询所有权限code"
EM->>DB : "SELECT p.code FROM Permission"
DB-->>EM : "权限集合"
EM-->>Service : "权限集合"
else "普通用户"
Service->>EM : "按角色ID查询权限code"
EM->>DB : "SELECT p.code FROM RolePermission JOIN Permission"
DB-->>EM : "权限集合"
EM-->>Service : "权限集合"
end
Service-->>Client : "true/false"
```

图表来源
- [RbacService.java:41-65](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RbacService.java#L41-L65)
- [UserRoleBindingRepository.java:14-16](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/UserRoleBindingRepository.java#L14-L16)

## 详细组件分析

### RbacService：权限解析与校验
- 职责
  - 解析用户角色代码集合：合并持久化绑定与默认用户角色。
  - 计算用户权限集合：若含超级管理员则返回全权限，否则按角色ID集合查询映射权限。
  - 提供权限与角色校验方法，便于在业务层快速判断。
- 关键点
  - 超级管理员特权：一旦检测到该角色，直接查询全量权限并返回。
  - 性能优化：使用Set存储权限与角色，查询为O(1)。
  - 模块内直接查询：在认证模块内保留少量直接JPA查询，作为本地授权基础设施的合理例外。
- 使用建议
  - 在网关或控制器层调用hasPermission进行快速判定。
  - 在批量操作前先调用getUserPermissions获取权限集合，减少重复查询。

```mermaid
classDiagram
class RbacService {
+getUserRoleCodes(userId) : Set~String~
+getUserPermissions(userId) : Set~String~
+hasPermission(userId, code) : boolean
+hasRole(userId, code) : boolean
}
class UserRoleBindingRepository {
+findByUserId(userId) : UserRoleBinding[]
+findByUserIdIn(userIds) : UserRoleBinding[]
+findByRole_Code(roleCode) : UserRoleBinding[]
+findByRole_CodeIn(roleCodes) : UserRoleBinding[]
+deleteByUserId(userId) : long
}
class EntityManager {
+createQuery(query, resultClass) : Query
}
RbacService --> UserRoleBindingRepository : "读取绑定"
RbacService --> EntityManager : "查询权限"
```

图表来源
- [RbacService.java:25-70](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RbacService.java#L25-L70)
- [UserRoleBindingRepository.java:14-20](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/UserRoleBindingRepository.java#L14-L20)

章节来源
- [RbacService.java:35-70](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RbacService.java#L35-L70)

### PlatformRoleDefaults：默认角色保障
- 职责
  - 确保用户至少拥有默认用户角色，避免空角色集。
  - 对空集合自动注入默认角色，保证权限边界清晰。
- 设计要点
  - 使用TreeSet保证角色集合有序且不可变副本。
  - 与RbacService配合，统一在解析阶段注入默认角色。

```mermaid
flowchart TD
Start(["开始"]) --> Load["加载用户已有角色集合"]
Load --> Empty{"是否为空？"}
Empty --> |是| AddDefault["添加默认用户角色"]
Empty --> |否| Keep["保持原集合"]
AddDefault --> Return["返回只读集合"]
Keep --> Return
Return --> End(["结束"])
```

图表来源
- [PlatformRoleDefaults.java:17-26](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/PlatformRoleDefaults.java#L17-L26)

章节来源
- [PlatformRoleDefaults.java:10-27](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/PlatformRoleDefaults.java#L10-L27)

### PlatformPrincipal：认证主体
- 职责
  - 封装认证后的用户身份信息与平台角色集合，支持跨会话与多种认证流共享。
- 字段
  - 用户ID、显示名、邮箱、头像、OAuth提供商、平台角色集合。

章节来源
- [PlatformPrincipal.java:9-16](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/PlatformPrincipal.java#L9-L16)

### 数据模型与映射关系
- 角色-权限映射
  - 多对多关系通过RolePermission中间表实现，主键由roleId与permissionId组成。
- 用户-角色绑定
  - 用户可绑定多个角色，唯一约束(user_id, role_id)防止重复绑定。
- 角色-权限展开
  - 通过IN子句按角色ID集合查询对应权限code，形成权限闭包。

```mermaid
erDiagram
ROLE {
bigint id PK
varchar code UK
varchar name
boolean system
timestamp created_at
}
PERMISSION {
bigint id PK
varchar code UK
varchar name
varchar group_code
}
ROLE_PERMISSION {
bigint role_id PK
bigint permission_id PK
}
USER_ROLE_BINDING {
bigint id PK
varchar user_id
bigint role_id FK
timestamp created_at
}
ROLE ||--o{ USER_ROLE_BINDING : "绑定"
PERMISSION ||--o{ ROLE_PERMISSION : "授权"
ROLE ||--o{ ROLE_PERMISSION : "拥有"
```

图表来源
- [Role.java:7-37](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/Role.java#L7-L37)
- [Permission.java:5-24](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/Permission.java#L5-L24)
- [RolePermission.java:7-40](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/RolePermission.java#L7-L40)
- [UserRoleBinding.java:7-40](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/UserRoleBinding.java#L7-L40)

章节来源
- [RolePermission.java:10-20](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/RolePermission.java#L10-L20)
- [UserRoleBinding.java:8-19](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/UserRoleBinding.java#L8-L19)

### 角色-权限映射与权限传递
- 映射设计
  - 角色与权限为多对多关系，通过RolePermission中间表维护。
- 权限传递
  - 用户通过用户-角色绑定获得多个角色，进而获得这些角色所拥有的全部权限。
- 超级管理员特权
  - 若用户包含超级管理员角色，系统将返回全量权限集合，绕过常规映射查询。

章节来源
- [RbacService.java:49-55](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RbacService.java#L49-L55)

### 平台默认角色与权限边界
- 默认用户角色
  - 当用户没有任何角色时，自动注入默认用户角色，确保基本权限边界。
- 超级管理员
  - 超级管理员角色拥有全量权限，适用于系统级管理任务。
- 命名空间角色
  - 命名空间域内定义了专用角色枚举，用于命名空间级别的权限划分。

章节来源
- [PlatformRoleDefaults.java:12-26](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/PlatformRoleDefaults.java#L12-L26)
- [RbacService.java:50-55](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RbacService.java#L50-L55)
- [NamespaceRole.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceRole.java)

### 角色变更与动态权限更新
- 管理员与成员角色更新
  - 通过AdminUserRoleUpdateRequest与UpdateMemberRoleRequest定义角色变更输入。
  - 变更后，RbacService将在下次权限校验时生效，体现“动态权限更新”的特性。
- 批量操作
  - UserRoleBindingRepository提供按用户ID集合与角色代码集合的查询能力，便于批量权限治理。

章节来源
- [AdminUserRoleUpdateRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/AdminUserRoleUpdateRequest.java)
- [UpdateMemberRoleRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/UpdateMemberRoleRequest.java)
- [UserRoleBindingRepository.java:14-19](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/UserRoleBindingRepository.java#L14-L19)

## 依赖关系分析
- 组件耦合
  - RbacService依赖UserRoleBindingRepository与EntityManager，承担权限解析职责。
  - PlatformRoleDefaults与RbacService弱耦合，仅在角色集合层面协作。
  - PlatformPrincipal不参与权限计算，仅承载角色集合。
- 外部依赖
  - JPA/Hibernate用于实体映射与查询。
  - Spring Data JPA提供仓储接口的实现与扩展。

```mermaid
graph LR
RbacService --> UserRoleBindingRepository
RbacService --> EntityManager
PlatformRoleDefaults --> RbacService
PlatformPrincipal --> RbacService
UserRoleBindingRepository --> UserRoleBinding
UserRoleBinding --> Role
RolePermission --> Permission
```

图表来源
- [RbacService.java:25-33](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RbacService.java#L25-L33)
- [UserRoleBindingRepository.java:14-20](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/UserRoleBindingRepository.java#L14-L20)
- [UserRoleBinding.java:18-20](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/UserRoleBinding.java#L18-L20)
- [RolePermission.java:7-17](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/RolePermission.java#L7-L17)

## 性能考量
- 查询路径
  - 用户权限查询包含两步：用户-角色绑定查询与角色-权限映射查询，整体为线性复杂度。
  - 超级管理员路径直接查询全量权限，适合高优先级管理操作。
- 缓存建议
  - 在高频权限校验场景下，可在应用层缓存用户权限集合，结合用户角色变更事件进行失效。
- 批量处理
  - 使用UserRoleBindingRepository提供的批量查询接口，减少多次往返数据库的开销。

## 故障排查指南
- 常见问题
  - 用户无任何角色导致权限校验失败：确认PlatformRoleDefaults是否正确注入默认角色。
  - 超级管理员仍无法执行某些操作：检查是否存在系统级权限覆盖或业务层额外校验。
  - 权限未生效：确认角色-权限映射是否正确写入RolePermission表，以及用户-角色绑定是否持久化成功。
- 排查步骤
  - 核对用户-角色绑定：通过UserRoleBindingRepository.findByUserId(userId)确认绑定状态。
  - 核对角色-权限映射：确认RolePermission中是否存在对应角色ID的权限记录。
  - 核对默认角色：确认PlatformRoleDefaults是否被调用，避免空角色集。

章节来源
- [PlatformRoleDefaults.java:17-26](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/PlatformRoleDefaults.java#L17-L26)
- [UserRoleBindingRepository.java:14-16](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/UserRoleBindingRepository.java#L14-L16)

## 结论
SkillHub的RBAC架构以简洁的数据模型与明确的职责分工实现了灵活而高效的权限控制：
- 角色-权限多对多映射清晰，支持细粒度权限分配与动态更新。
- 默认角色保障与超级管理员特权共同构建了安全边界与运维便利性。
- RbacService提供高性能的权限解析与校验能力，适配高并发场景。
- 建议在生产环境中结合缓存与审计日志，进一步提升可用性与可观测性。

## 附录
- 角色设计最佳实践
  - 层次结构：优先使用角色继承（通过多角色组合）而非深层嵌套，简化权限展开。
  - 权限最小化：每个角色仅包含完成工作所需的最小权限集合。
  - 冲突规避：避免同一资源的互斥权限同时赋予不同角色；通过命名空间角色细化权限范围。
  - 动态更新：通过AdminUserRoleUpdateRequest与UpdateMemberRoleRequest进行集中式角色变更，确保一致性。
- 配置与示例
  - 默认用户角色：通过PlatformRoleDefaults.DEFAULT_USER_ROLE常量定义。
  - 超级管理员：通过角色代码识别，触发全权限路径。
  - 命名空间角色：参考NamespaceRole枚举，限定在命名空间域内的权限范围。

章节来源
- [PlatformRoleDefaults.java:12-12](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/PlatformRoleDefaults.java#L12-L12)
- [RbacService.java:50-55](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RbacService.java#L50-L55)
- [NamespaceRole.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceRole.java)