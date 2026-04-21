# 命名空间管理API

<cite>
**本文档引用的文件**
- [NamespaceController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NamespaceController.java)
- [NamespacePortalCommandAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalCommandAppService.java)
- [NamespacePortalQueryAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalQueryAppService.java)
- [NamespaceService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceService.java)
- [NamespaceAccessPolicy.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceAccessPolicy.java)
- [NamespaceMemberService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceMemberService.java)
- [NamespaceGovernanceService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceGovernanceService.java)
- [NamespaceRole.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespce/NamespaceRole.java)
- [NamespaceRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/NamespaceRequest.java)
- [NamespaceResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/NamespaceResponse.java)
- [MemberResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/MemberResponse.java)
- [MyNamespaceResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/MyNamespaceResponse.java)
- [MemberRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/MemberRequest.java)
- [UpdateMemberRoleRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/UpdateMemberRoleRequest.java)
- [AuthContextFilter.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/AuthContextFilter.java)
- [VisibilityChecker.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/VisibilityChecker.java)
- [ReviewPermissionChecker.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/ReviewPermissionChecker.java)
- [SkillQueryService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillQueryService.java)
- [SkillTagService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillTagService.java)
- [SecurityAuditController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SecurityAuditController.java)
- [namespace.md](file://docs/skillhub/guide/namespace.md)
- [namespaces.md](file://document/i18n/en/docusaurus-plugin-content-docs/current/03-user-guide/collaboration/namespaces.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件系统化梳理命名空间管理API，覆盖团队/组织空间的创建、配置、成员管理、生命周期治理（冻结/解冻/归档/恢复）等能力，并详细说明权限控制、成员邀请与角色分配、命名空间与技能可见性/权限继承的关系、访问控制策略、安全验证与审计日志等。文档同时提供接口清单、参数说明、响应格式、请求示例、权限要求与错误处理方案。

## 项目结构
命名空间管理API位于后端应用层，采用控制器-应用服务-领域服务分层设计：
- 控制器层：对外暴露REST接口，负责参数校验、鉴权上下文注入与响应封装
- 应用服务层：编排业务流程，协调领域服务与仓储操作
- 领域服务层：实现业务规则与权限策略，如命名空间生命周期与成员变更规则、可见性检查等

```mermaid
graph TB
subgraph "控制器层"
NC["NamespaceController<br/>REST接口"]
end
subgraph "应用服务层"
QAS["NamespacePortalQueryAppService<br/>查询应用服务"]
CAS["NamespacePortalCommandAppService<br/>命令应用服务"]
end
subgraph "领域服务层"
NS["NamespaceService<br/>命名空间服务"]
NMS["NamespaceMemberService<br/>成员服务"]
NG["NamespaceGovernanceService<br/>治理服务"]
NAP["NamespaceAccessPolicy<br/>访问策略"]
VC["VisibilityChecker<br/>可见性检查"]
end
subgraph "数据访问层"
NR["NamespaceRepository"]
NMR["NamespaceMemberRepository"]
end
NC --> QAS
NC --> CAS
NC --> NG
QAS --> NS
CAS --> NS
CAS --> NMS
CAS --> NG
NS --> NAP
NS --> NR
NMS --> NMR
NG --> NR
VC --> NS
```

图表来源
- [NamespaceController.java:36-186](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NamespaceController.java#L36-L186)
- [NamespacePortalQueryAppService.java:32-102](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalQueryAppService.java#L32-L102)
- [NamespacePortalCommandAppService.java:27-173](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalCommandAppService.java#L27-L173)
- [NamespaceService.java:14-142](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceService.java#L14-L142)
- [NamespaceMemberService.java:30-76](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceMemberService.java#L30-L76)
- [NamespaceGovernanceService.java:31-111](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceGovernanceService.java#L31-L111)
- [NamespaceAccessPolicy.java:10-53](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceAccessPolicy.java#L10-L53)

章节来源
- [NamespaceController.java:36-186](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NamespaceController.java#L36-L186)
- [NamespacePortalQueryAppService.java:32-102](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalQueryAppService.java#L32-L102)
- [NamespacePortalCommandAppService.java:27-173](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalCommandAppService.java#L27-L173)

## 核心组件
- 命名空间控制器：提供命名空间发现、详情、创建、更新、成员管理、成员候选查询、生命周期治理等REST接口
- 查询应用服务：负责列表、我的命名空间、详情、成员列表等只读场景
- 命令应用服务：负责创建、更新、成员增删改、角色变更、生命周期治理等写入场景
- 领域服务：
  - 命名空间服务：命名空间创建、更新、读取、成员权限断言、只读/不可变断言
  - 成员服务：成员添加、移除、角色更新、角色断言
  - 治理服务：冻结/解冻/归档/恢复命名空间，记录审计
  - 访问策略：基于类型与状态判断可执行的操作
  - 可见性检查：结合命名空间角色与技能可见性决定访问范围

章节来源
- [NamespaceController.java:36-186](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NamespaceController.java#L36-L186)
- [NamespacePortalQueryAppService.java:32-102](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalQueryAppService.java#L32-L102)
- [NamespacePortalCommandAppService.java:27-173](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalCommandAppService.java#L27-L173)
- [NamespaceService.java:14-142](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceService.java#L14-L142)
- [NamespaceMemberService.java:30-76](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceMemberService.java#L30-L76)
- [NamespaceGovernanceService.java:31-111](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceGovernanceService.java#L31-L111)
- [NamespaceAccessPolicy.java:10-53](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceAccessPolicy.java#L10-L53)

## 架构总览
命名空间管理API遵循“控制器-应用服务-领域服务-仓储”的分层架构，通过鉴权过滤器在请求进入时注入用户身份与命名空间角色上下文，确保后续业务逻辑按平台角色与命名空间角色进行授权决策。

```mermaid
sequenceDiagram
participant C as "客户端"
participant F as "AuthContextFilter<br/>鉴权过滤器"
participant K as "NamespaceController"
participant Q as "NamespacePortalQueryAppService"
participant Cm as "NamespacePortalCommandAppService"
participant G as "GovernanceWorkflowAppService"
participant NS as "NamespaceService"
participant NMS as "NamespaceMemberService"
participant NG as "NamespaceGovernanceService"
C->>F : 请求进入
F->>F : 注入userId与userNsRoles
F->>K : 转发到控制器
alt 查询类接口
K->>Q : 调用查询应用服务
Q->>NS : 读取命名空间/成员信息
else 写入/治理类接口
K->>Cm : 调用命令应用服务
Cm->>NS : 校验权限/状态
Cm->>NMS : 执行成员变更
K->>G : 或直接调用治理服务
G->>NG : 执行生命周期治理
end
K-->>C : 返回统一响应
```

图表来源
- [AuthContextFilter.java:54-85](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/AuthContextFilter.java#L54-L85)
- [NamespaceController.java:36-186](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NamespaceController.java#L36-L186)
- [NamespacePortalQueryAppService.java:32-102](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalQueryAppService.java#L32-L102)
- [NamespacePortalCommandAppService.java:27-173](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalCommandAppService.java#L27-L173)
- [NamespaceGovernanceService.java:31-111](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceGovernanceService.java#L31-L111)

## 详细组件分析

### 接口总览与权限矩阵
- 命名空间发现与详情
  - GET /api/v1/namespaces：分页列出活跃命名空间
  - GET /api/v1/me/namespaces：列出当前用户有角色的命名空间及能力
  - GET /api/v1/namespaces/{slug}：获取命名空间详情（归档命名空间仅对成员可见）
- 命名空间创建与更新
  - POST /api/v1/namespaces：创建团队命名空间（需平台管理员或技能管理员）
  - PUT /api/v1/namespaces/{slug}：更新命名空间配置（需管理员/拥有者）
- 生命周期治理
  - POST /api/v1/namespaces/{slug}/freeze：冻结（需管理员/拥有者）
  - POST /api/v1/namespaces/{slug}/unfreeze：解冻（需管理员/拥有者）
  - POST /api/v1/namespaces/{slug}/archive：归档（需拥有者）
  - POST /api/v1/namespaces/{slug}/restore：恢复（需拥有者）
- 成员管理
  - GET /api/v1/namespaces/{slug}/members：分页列出成员（需成员）
  - GET /api/v1/namespaces/{slug}/member-candidates：搜索成员候选（需成员）
  - POST /api/v1/namespaces/{slug}/members：添加成员（需管理员/拥有者）
  - DELETE /api/v1/namespaces/{slug}/members/{userId}：移除成员（需管理员/拥有者）
  - PUT /api/v1/namespaces/{slug}/members/{userId}/role：调整成员角色（需管理员/拥有者）

章节来源
- [NamespaceController.java:57-186](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NamespaceController.java#L57-L186)

### 权限与角色模型
- 平台角色
  - SUPER_ADMIN：超级管理员
  - SKILL_ADMIN：技能管理员
- 命名空间角色
  - OWNER：拥有者
  - ADMIN：管理员
  - MEMBER：成员
- 角色继承与可见性
  - 技能可见性检查会结合命名空间角色（ADMIN/OWNER/MEMBER）与技能可见性策略判定访问权限
  - 某些治理能力（如提交评审、推广）依赖命名空间角色或平台角色

章节来源
- [NamespaceRole.java:3-5](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceRole.java#L3-L5)
- [VisibilityChecker.java:31-33](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/VisibilityChecker.java#L31-L33)
- [ReviewPermissionChecker.java:36-49](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/ReviewPermissionChecker.java#L36-L49)
- [SkillQueryService.java:632-640](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillQueryService.java#L632-L640)

### 创建命名空间
- 接口：POST /api/v1/namespaces
- 请求体：NamespaceRequest（包含slug、displayName、description）
- 权限：需要平台角色为SUPER_ADMIN或SKILL_ADMIN
- 行为：校验slug唯一性，创建TEAM类型命名空间并授予创建者OWNER角色
- 响应：NamespaceResponse

章节来源
- [NamespaceController.java:77-83](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NamespaceController.java#L77-L83)
- [NamespacePortalCommandAppService.java:47-63](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalCommandAppService.java#L47-L63)
- [NamespaceService.java:32-49](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceService.java#L32-L49)
- [NamespaceRequest.java:6-17](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/NamespaceRequest.java#L6-L17)
- [NamespaceResponse.java:21-35](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/NamespaceResponse.java#L21-L35)

### 更新命名空间配置
- 接口：PUT /api/v1/namespaces/{slug}
- 请求体：NamespaceRequest（可选字段：displayName、description、avatarUrl）
- 权限：管理员或拥有者；且命名空间非不可变且可写
- 行为：断言不可变与可写，更新字段后保存
- 响应：NamespaceResponse

章节来源
- [NamespaceController.java:85-92](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NamespaceController.java#L85-L92)
- [NamespacePortalCommandAppService.java:65-76](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalCommandAppService.java#L65-L76)
- [NamespaceService.java:54-74](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceService.java#L54-L74)

### 生命周期治理（冻结/解冻/归档/恢复）
- 冻结：POST /api/v1/namespaces/{slug}/freeze
  - 权限：管理员或拥有者；命名空间为TEAM且ACTIVE
  - 审计：记录操作IP与UA
- 解冻：POST /api/v1/namespaces/{slug}/unfreeze
  - 权限：管理员或拥有者；命名空间为TEAM且FROZEN
- 归档：POST /api/v1/namespaces/{slug}/archive
  - 权限：拥有者；命名空间为TEAM且非ARCHIVED
- 恢复：POST /api/v1/namespaces/{slug}/restore
  - 权限：拥有者；命名空间为TEAM且ARCHIVED

章节来源
- [NamespaceController.java:94-140](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NamespaceController.java#L94-L140)
- [NamespacePortalCommandAppService.java:78-132](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalCommandAppService.java#L78-L132)
- [NamespaceAccessPolicy.java:29-51](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceAccessPolicy.java#L29-L51)
- [NamespaceGovernanceService.java:31-111](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceGovernanceService.java#L31-L111)

### 成员管理
- 列出成员：GET /api/v1/namespaces/{slug}/members
  - 权限：成员；仅允许成员查看成员列表
  - 响应：分页成员列表（含用户显示名与邮箱）
- 搜索成员候选：GET /api/v1/namespaces/{slug}/member-candidates
  - 权限：成员
- 添加成员：POST /api/v1/namespaces/{slug}/members
  - 请求体：MemberRequest（userId、role），role不可直接设为OWNER
  - 权限：管理员或拥有者
- 移除成员：DELETE /api/v1/namespaces/{slug}/members/{userId}
  - 权限：管理员或拥有者
- 更新成员角色：PUT /api/v1/namespaces/{slug}/members/{userId}/role
  - 请求体：UpdateMemberRoleRequest（role），role不可直接设为OWNER
  - 权限：管理员或拥有者

章节来源
- [NamespaceController.java:142-186](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NamespaceController.java#L142-L186)
- [NamespacePortalQueryAppService.java:84-101](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalQueryAppService.java#L84-L101)
- [NamespacePortalCommandAppService.java:134-167](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalCommandAppService.java#L134-L167)
- [MemberRequest.java:6-12](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/MemberRequest.java#L6-L12)
- [UpdateMemberRoleRequest.java:6-9](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/UpdateMemberRoleRequest.java#L6-L9)
- [MemberResponse.java:19-44](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/MemberResponse.java#L19-L44)
- [NamespaceMemberService.java:30-76](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceMemberService.java#L30-L76)

### 访问控制与权限继承
- 命名空间不可变：GLOBAL类型命名空间不可变
- 可写条件：TEAM类型且ACTIVE
- 成员管理：需管理员或拥有者
- 治理能力：
  - 冻结/解冻：管理员或拥有者（状态满足）
  - 归档/恢复：拥有者（状态满足）
- 技能可见性继承：命名空间角色影响技能可见性与访问（ADMIN/OWNER/MEMBER）
- 平台角色补充：SUPER_ADMIN、SKILL_ADMIN可绕过部分限制

章节来源
- [NamespaceAccessPolicy.java:12-51](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceAccessPolicy.java#L12-L51)
- [NamespaceService.java:108-140](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceService.java#L108-L140)
- [VisibilityChecker.java:31-33](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/VisibilityChecker.java#L31-L33)
- [ReviewPermissionChecker.java:36-49](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/ReviewPermissionChecker.java#L36-L49)

### 安全验证与审计日志
- 鉴权上下文：AuthContextFilter在请求进入时注入userId与userNsRoles
- 审计上下文：治理接口接收AuditRequestContext（包含clientIp与userAgent），治理服务记录审计事件
- 安全审计：安全审计控制器根据平台角色与命名空间角色判断是否可查看审计

章节来源
- [AuthContextFilter.java:54-85](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/AuthContextFilter.java#L54-L85)
- [NamespaceController.java:94-140](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NamespaceController.java#L94-L140)
- [SecurityAuditController.java:95-107](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SecurityAuditController.java#L95-L107)

## 依赖关系分析

```mermaid
classDiagram
class NamespaceController {
+listNamespaces()
+listMyNamespaces()
+getNamespace()
+createNamespace()
+updateNamespace()
+freezeNamespace()
+unfreezeNamespace()
+archiveNamespace()
+restoreNamespace()
+listMembers()
+searchMemberCandidates()
+addMember()
+removeMember()
+updateMemberRole()
}
class NamespacePortalQueryAppService {
+listNamespaces()
+listMyNamespaces()
+getNamespace()
+listMembers()
}
class NamespacePortalCommandAppService {
+createNamespace()
+updateNamespace()
+freezeNamespace()
+unfreezeNamespace()
+archiveNamespace()
+restoreNamespace()
+addMember()
+removeMember()
+updateMemberRole()
}
class NamespaceService {
+createNamespace()
+updateNamespace()
+getNamespaceBySlug()
+getNamespaceBySlugForRead()
+assertAdminOrOwner()
+assertMember()
}
class NamespaceMemberService {
+addMember()
+removeMember()
+updateMemberRole()
}
class NamespaceGovernanceService {
+freezeNamespace()
+unfreezeNamespace()
+archiveNamespace()
+restoreNamespace()
}
class NamespaceAccessPolicy {
+isImmutable()
+canMutateSettings()
+canManageMembers()
+canFreeze()
+canUnfreeze()
+canArchive()
+canRestore()
}
NamespaceController --> NamespacePortalQueryAppService
NamespaceController --> NamespacePortalCommandAppService
NamespaceController --> NamespaceGovernanceService
NamespacePortalQueryAppService --> NamespaceService
NamespacePortalCommandAppService --> NamespaceService
NamespacePortalCommandAppService --> NamespaceMemberService
NamespacePortalCommandAppService --> NamespaceGovernanceService
NamespaceService --> NamespaceAccessPolicy
```

图表来源
- [NamespaceController.java:36-186](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NamespaceController.java#L36-L186)
- [NamespacePortalQueryAppService.java:32-102](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalQueryAppService.java#L32-L102)
- [NamespacePortalCommandAppService.java:27-173](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalCommandAppService.java#L27-L173)
- [NamespaceService.java:14-142](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceService.java#L14-L142)
- [NamespaceMemberService.java:30-76](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceMemberService.java#L30-L76)
- [NamespaceGovernanceService.java:31-111](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceGovernanceService.java#L31-L111)
- [NamespaceAccessPolicy.java:10-53](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceAccessPolicy.java#L10-L53)

## 性能考虑
- 分页查询：成员列表与命名空间列表均支持分页参数，建议前端传入合理page与size以避免大结果集
- 批量查询：成员列表会批量加载用户账户信息，减少多次数据库往返
- 只读事务：查询应用服务使用只读事务，降低锁竞争
- 审计开销：治理操作记录审计事件，建议在高并发场景下关注审计表写入性能

## 故障排除指南
- 403 Forbidden
  - 无成员权限：访问成员列表或治理接口但非成员
  - 非管理员/拥有者：尝试冻结/解冻/归档/恢复或成员变更
  - 平台角色不足：创建命名空间需SUPER_ADMIN或SKILL_ADMIN
- 400 Bad Request
  - 命名空间不存在或已归档被隐藏：通过slug读取详情时
  - slug重复：创建命名空间时slug已存在
  - 状态转换无效：非预期状态下的治理操作
  - 不可变/只读：对GLOBAL或非ACTIVE命名空间执行不被允许的操作
- 404 Not Found
  - 命名空间不存在或被归档隐藏
- 409 Conflict
  - 成员已存在：重复添加同一用户
  - 角色设置非法：直接将成员角色设为OWNER
- 建议排查步骤
  - 确认请求头中携带有效认证信息
  - 核对当前用户在目标命名空间的角色
  - 检查命名空间状态与类型是否满足操作条件
  - 查看审计日志定位具体操作人与时间

章节来源
- [NamespaceService.java:108-140](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceService.java#L108-L140)
- [NamespaceMemberService.java:30-76](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceMemberService.java#L30-L76)
- [NamespaceGovernanceService.java:52-111](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/NamespaceGovernanceService.java#L52-L111)
- [NamespacePortalCommandAppService.java:134-167](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalCommandAppService.java#L134-L167)

## 结论
命名空间管理API通过清晰的分层架构与严格的权限策略，提供了从创建、配置到成员管理与生命周期治理的完整能力。结合命名空间角色与平台角色的继承与补充，实现了细粒度的访问控制与可见性管理。配合审计日志与安全验证机制，保障了操作的可追溯与安全性。

## 附录

### API定义与示例

- 创建命名空间
  - 方法：POST
  - 路径：/api/v1/namespaces
  - 请求体：NamespaceRequest
    - slug：字符串，2-64字符
    - displayName：字符串，最大128字符
    - description：字符串，最大512字符
  - 权限：SUPER_ADMIN或SKILL_ADMIN
  - 响应：NamespaceResponse

- 更新命名空间
  - 方法：PUT
  - 路径：/api/v1/namespaces/{slug}
  - 请求体：NamespaceRequest（可选字段）
  - 权限：管理员或拥有者
  - 响应：NamespaceResponse

- 冻结命名空间
  - 方法：POST
  - 路径：/api/v1/namespaces/{slug}/freeze
  - 请求体：可选，包含reason
  - 权限：管理员或拥有者；命名空间为TEAM且ACTIVE
  - 响应：NamespaceResponse

- 解冻命名空间
  - 方法：POST
  - 路径：/api/v1/namespaces/{slug}/unfreeze
  - 权限：管理员或拥有者；命名空间为TEAM且FROZEN
  - 响应：NamespaceResponse

- 归档命名空间
  - 方法：POST
  - 路径：/api/v1/namespaces/{slug}/archive
  - 请求体：可选，包含reason
  - 权限：拥有者；命名空间为TEAM且非ARCHIVED
  - 响应：NamespaceResponse

- 恢复命名空间
  - 方法：POST
  - 路径：/api/v1/namespaces/{slug}/restore
  - 权限：拥有者；命名空间为TEAM且ARCHIVED
  - 响应：NamespaceResponse

- 列出成员
  - 方法：GET
  - 路径：/api/v1/namespaces/{slug}/members?page&size
  - 权限：成员
  - 响应：分页成员列表（MemberResponse）

- 搜索成员候选
  - 方法：GET
  - 路径：/api/v1/namespaces/{slug}/member-candidates?search&size
  - 权限：成员
  - 响应：候选用户列表

- 添加成员
  - 方法：POST
  - 路径：/api/v1/namespaces/{slug}/members
  - 请求体：MemberRequest（userId、role），role不可为OWNER
  - 权限：管理员或拥有者
  - 响应：MemberResponse

- 移除成员
  - 方法：DELETE
  - 路径：/api/v1/namespaces/{slug}/members/{userId}
  - 权限：管理员或拥有者
  - 响应：MessageResponse

- 更新成员角色
  - 方法：PUT
  - 路径：/api/v1/namespaces/{slug}/members/{userId}/role
  - 请求体：UpdateMemberRoleRequest（role），role不可为OWNER
  - 权限：管理员或拥有者
  - 响应：MemberResponse

章节来源
- [NamespaceController.java:57-186](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/NamespaceController.java#L57-L186)
- [NamespacePortalCommandAppService.java:47-167](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalCommandAppService.java#L47-L167)
- [NamespacePortalQueryAppService.java:52-101](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/NamespacePortalQueryAppService.java#L52-L101)
- [NamespaceRequest.java:6-17](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/NamespaceRequest.java#L6-L17)
- [MemberRequest.java:6-12](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/MemberRequest.java#L6-L12)
- [UpdateMemberRoleRequest.java:6-9](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/UpdateMemberRoleRequest.java#L6-L9)
- [NamespaceResponse.java:21-35](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/NamespaceResponse.java#L21-L35)
- [MemberResponse.java:19-44](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/MemberResponse.java#L19-L44)
- [MyNamespaceResponse.java:29-50](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/MyNamespaceResponse.java#L29-L50)

### 命名空间与技能关联、权限继承机制
- 技能可见性检查会结合命名空间角色（ADMIN/OWNER/MEMBER）与技能可见性策略
- 某些治理能力（如提交评审、推广）依赖命名空间角色或平台角色
- 拥有者与管理员在命名空间内对技能具有更高的管理权限

章节来源
- [VisibilityChecker.java:31-33](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/VisibilityChecker.java#L31-L33)
- [ReviewPermissionChecker.java:36-49](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/review/ReviewPermissionChecker.java#L36-L49)
- [SkillQueryService.java:632-640](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillQueryService.java#L632-L640)
- [SkillTagService.java:140-147](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillTagService.java#L140-L147)

### 访问控制策略与安全验证
- 鉴权上下文注入：AuthContextFilter在请求进入时注入userId与userNsRoles
- 审计上下文：治理接口接收AuditRequestContext并记录审计事件
- 安全审计：安全审计控制器根据平台角色与命名空间角色判断是否可查看审计

章节来源
- [AuthContextFilter.java:54-85](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/filter/AuthContextFilter.java#L54-L85)
- [SecurityAuditController.java:95-107](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SecurityAuditController.java#L95-L107)