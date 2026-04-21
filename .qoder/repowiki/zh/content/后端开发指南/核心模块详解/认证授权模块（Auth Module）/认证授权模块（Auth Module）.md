# 认证授权模块（Auth Module）

<cite>
**本文引用的文件**
- [RBACService.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RBACService.java)
- [LocalAuthService.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/local/LocalAuthService.java)
- [DeviceAuthService.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/device/DeviceAuthService.java)
- [ApiTokenService.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java)
- [AccountMergeService.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeService.java)
- [ApiToken.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/ApiToken.java)
- [ApiTokenRepository.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/ApiTokenRepository.java)
- [UserRoleBinding.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/UserRoleBinding.java)
- [README 文档：认证设计](file://docs/03-authentication-design.md)
- [文档：认证与授权](file://document/i18n/en/docusaurus-plugin-content-docs/current/04-developer/architecture/security.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向认证授权模块（Auth Module），系统性梳理平台的认证与授权能力，覆盖以下主题：
- OAuth2 集成：第三方登录、令牌交换与用户信息获取（以现有代码为依据，结合设计文档进行说明）
- 基于角色的访问控制（RBAC）：角色定义、权限分配与访问控制策略
- 本地认证（Local Auth）：用户名/邮箱注册、密码校验、登录验证与会话建立
- 设备认证（Device Auth）：授权码流程与令牌刷新机制
- 访问策略（Access Policy）：白名单、域名限制与路由安全配置（以设计文档为准）
- API 令牌（API Token）：生成、轮换、作用域控制与生命周期管理
- 会话管理（Session）：生命周期、安全存储与并发控制（以设计文档为准）
- 账户合并（Account Merge）：策略与数据迁移机制
- 安全最佳实践与配置示例

## 项目结构
认证授权模块位于后端子工程中，采用按功能域分层组织：
- rbac：RBAC 权限解析与查询
- local：本地账号注册、登录、改密与安全策略
- device：设备授权码流程与令牌发放
- token：API 令牌的生成、轮换、校验与管理
- merge：账户合并请求与数据迁移
- entity/repository：持久化实体与仓储接口
- policy/identity/oauth 等：访问策略、身份绑定与 OAuth2 集成（以设计文档为准）

```mermaid
graph TB
subgraph "认证授权模块Auth"
RBAC["RBACService<br/>角色与权限解析"]
Local["LocalAuthService<br/>本地认证与登录"]
Device["DeviceAuthService<br/>设备授权码流程"]
Token["ApiTokenService<br/>API 令牌服务"]
Merge["AccountMergeService<br/>账户合并"]
RepoToken["ApiTokenRepository"]
EntityToken["ApiToken 实体"]
EntityBinding["UserRoleBinding 实体"]
end
RBAC --> EntityBinding
Local --> RepoToken
Device --> Token
Token --> RepoToken
Merge --> RepoToken
Merge --> EntityToken
Merge --> EntityBinding
```

图表来源
- [RBACService.java:1-71](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RBACService.java#L1-L71)
- [LocalAuthService.java:1-240](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/local/LocalAuthService.java#L1-L240)
- [DeviceAuthService.java:1-165](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/device/DeviceAuthService.java#L1-L165)
- [ApiTokenService.java:1-220](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L1-L220)
- [AccountMergeService.java:1-289](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeService.java#L1-L289)
- [ApiTokenRepository.java:1-23](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/ApiTokenRepository.java#L1-L23)
- [ApiToken.java:1-88](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/ApiToken.java#L1-L88)
- [UserRoleBinding.java:1-41](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/UserRoleBinding.java#L1-L41)

章节来源
- [RBACService.java:1-71](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RBACService.java#L1-L71)
- [LocalAuthService.java:1-240](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/local/LocalAuthService.java#L1-L240)
- [DeviceAuthService.java:1-165](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/device/DeviceAuthService.java#L1-L165)
- [ApiTokenService.java:1-220](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L1-L220)
- [AccountMergeService.java:1-289](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeService.java#L1-L289)
- [ApiTokenRepository.java:1-23](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/ApiTokenRepository.java#L1-L23)
- [ApiToken.java:1-88](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/ApiToken.java#L1-L88)
- [UserRoleBinding.java:1-41](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/UserRoleBinding.java#L1-L41)

## 核心组件
- RBAC 权限解析：从用户角色集合展开到权限集合，支持超级管理员全局放行与角色-权限映射查询
- 本地认证：用户名/邮箱规范化与校验、密码策略、失败锁定、登录成功构建平台主体
- 设备授权：设备码/用户码生成、授权状态流转、一次性兑换 API 令牌
- API 令牌：一次性返回明文令牌、哈希存储、轮换与撤销、到期与使用时间追踪
- 账户合并：多阶段请求、二次确认、身份绑定、令牌、角色、命名空间成员与本地凭证迁移

章节来源
- [RBACService.java:35-70](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RBACService.java#L35-L70)
- [LocalAuthService.java:68-137](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/local/LocalAuthService.java#L68-L137)
- [DeviceAuthService.java:51-148](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/device/DeviceAuthService.java#L51-L148)
- [ApiTokenService.java:51-104](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L51-L104)
- [AccountMergeService.java:81-167](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeService.java#L81-L167)

## 架构总览
下图展示认证授权模块内部组件交互与外部依赖（Redis、数据库、密码编码器等）：

```mermaid
graph TB
Client["客户端/浏览器/CLI"]
Local["LocalAuthService"]
Device["DeviceAuthService"]
TokenSvc["ApiTokenService"]
RBAC["RBACService"]
Redis["Redis 缓存"]
DB[("数据库")]
Crypto["密码编码器"]
Client --> Local
Client --> Device
Device --> Redis
Device --> TokenSvc
Local --> Crypto
Local --> DB
TokenSvc --> DB
RBAC --> DB
```

图表来源
- [LocalAuthService.java:111-137](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/local/LocalAuthService.java#L111-L137)
- [DeviceAuthService.java:39-45](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/device/DeviceAuthService.java#L39-L45)
- [ApiTokenService.java:41-44](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L41-L44)
- [RBACService.java:25-33](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RBACService.java#L25-L33)

## 详细组件分析

### RBAC 权限系统
- 角色与权限映射：通过用户角色绑定查询角色 ID 集合，再映射到权限集合；若存在超级管理员角色则放行全部权限
- 默认角色：为用户附加默认角色，确保最小权限可用
- 查询路径：直接使用 JPA 查询角色-权限关联表，避免跨模块读模型

```mermaid
classDiagram
class RbacService {
+getUserRoleCodes(userId) Set~String~
+getUserPermissions(userId) Set~String~
+hasPermission(userId, code) boolean
+hasRole(userId, code) boolean
}
class UserRoleBinding {
+id : Long
+userId : String
+role : Role
+createdAt : Instant
}
RbacService --> UserRoleBinding : "查询用户角色绑定"
```

图表来源
- [RBACService.java:25-70](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RBACService.java#L25-L70)
- [UserRoleBinding.java:10-40](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/UserRoleBinding.java#L10-L40)

章节来源
- [RBACService.java:35-70](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RBACService.java#L35-L70)
- [UserRoleBinding.java:10-40](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/UserRoleBinding.java#L10-L40)

### 本地认证（Local Auth）
- 注册：用户名/邮箱规范化与校验、密码策略校验、创建用户与凭证记录、加入全局命名空间
- 登录：大小写与空白处理、账户状态检查、失败次数与锁定、密码匹配、成功后重置失败计数
- 改密：当前密码校验、新密码策略校验、更新哈希并解锁
- 安全要点：恒定时延比较、失败锁定阈值与时长、账户状态限制

```mermaid
sequenceDiagram
participant C as "客户端"
participant L as "LocalAuthService"
participant U as "UserAccountRepository"
participant Cred as "LocalCredentialRepository"
participant Role as "UserRoleBindingRepository"
participant NS as "GlobalNamespaceMembershipService"
C->>L : "注册(用户名, 密码, 邮箱)"
L->>L : "规范化与校验"
L->>Cred : "检查用户名/邮箱是否已存在"
L->>U : "创建用户并设置状态"
L->>Cred : "保存加密后的密码"
L->>NS : "确保全局命名空间成员"
L-->>C : "返回平台主体(含默认角色)"
C->>L : "登录(用户名, 密码)"
L->>Cred : "按用户名查找凭证"
L->>U : "加载用户并校验状态"
L->>L : "检查锁定与失败次数"
L->>L : "密码匹配(恒定时延)"
L->>Cred : "成功则清零失败计数"
L-->>C : "返回平台主体"
```

图表来源
- [LocalAuthService.java:68-137](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/local/LocalAuthService.java#L68-L137)
- [LocalAuthService.java:162-175](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/local/LocalAuthService.java#L162-L175)

章节来源
- [LocalAuthService.java:68-137](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/local/LocalAuthService.java#L68-L137)
- [LocalAuthService.java:177-204](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/local/LocalAuthService.java#L177-L204)

### 设备认证（Device Auth）
- 流程：生成设备码与用户码、用户在浏览器完成授权、轮询换取 API 令牌
- 存储：设备码与用户码通过 Redis 键空间存储，状态机为 PENDING/AUTHORIZED/USED
- 并发：使用 Redis 原子操作防止重复兑换
- 令牌：兑换成功后调用 API 令牌服务生成一次性令牌

```mermaid
sequenceDiagram
participant CLI as "CLI 客户端"
participant Dev as "DeviceAuthService"
participant RT as "RedisTemplate"
participant ATS as "ApiTokenService"
CLI->>Dev : "申请设备码"
Dev->>RT : "写入设备码/用户码键值"
Dev-->>CLI : "返回设备码与用户码/验证地址"
CLI->>Dev : "轮询设备码状态"
Dev->>RT : "读取状态(PENDING/AUTHORIZED/USED)"
Dev-->>CLI : "返回等待或错误"
CLI->>Dev : "提交用户码完成授权"
Dev->>RT : "更新状态为 AUTHORIZED"
CLI->>Dev : "再次轮询"
Dev->>RT : "原子尝试CLAIM"
Dev->>ATS : "调用rotateToken生成一次性令牌"
Dev->>RT : "标记状态为 USED 并清理用户码"
Dev-->>CLI : "返回一次性令牌"
```

图表来源
- [DeviceAuthService.java:51-148](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/device/DeviceAuthService.java#L51-L148)
- [ApiTokenService.java:86-104](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L86-L104)

章节来源
- [DeviceAuthService.java:51-148](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/device/DeviceAuthService.java#L51-L148)

### API 令牌（API Token）
- 生成：一次性返回原始令牌字符串，同时保存哈希与前缀；名称去空白并长度校验
- 轮换：按名称撤销旧令牌后再创建新令牌，避免同名冲突
- 校验：基于哈希检索并校验有效期与撤销状态
- 生命周期：创建时间、最后使用时间、过期时间与撤销时间
- 列表与更新：分页列出有效令牌，更新过期时间

```mermaid
flowchart TD
Start(["开始"]) --> Create["创建令牌(名称, 作用域, 过期时间)"]
Create --> Hash["计算 SHA-256 哈希"]
Hash --> Save["持久化(哈希/前缀/作用域/过期)"]
Save --> Return["返回(原始令牌, 实体)"]
Return --> Use["使用令牌进行鉴权"]
Use --> Touch["更新最后使用时间"]
Touch --> End(["结束"])
subgraph "轮换流程"
RotateStart["轮换令牌(名称, 作用域, 过期)"]
RotateStart --> Revoke["按名称撤销旧令牌"]
Revoke --> Create
end
```

图表来源
- [ApiTokenService.java:51-104](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L51-L104)
- [ApiTokenService.java:109-154](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L109-L154)
- [ApiToken.java:62-87](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/ApiToken.java#L62-L87)

章节来源
- [ApiTokenService.java:51-104](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L51-L104)
- [ApiTokenService.java:109-154](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L109-L154)
- [ApiTokenRepository.java:15-22](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/ApiTokenRepository.java#L15-L22)
- [ApiToken.java:11-87](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/ApiToken.java#L11-L87)

### 账户合并（Account Merge）
- 请求发起：生成一次性验证码，校验主账户与次级账户状态与冲突条件
- 验证：校验验证码、过期时间与请求状态
- 确认：执行数据迁移（身份绑定、API 令牌、用户角色、命名空间成员、本地凭证），更新主账户邮箱，标记次级账户为已合并

```mermaid
flowchart TD
MStart["发起合并请求"] --> Resolve["解析次级账户"]
Resolve --> Validate["校验配对规则与冲突"]
Validate --> Request["创建合并请求(带验证码与过期)"]
Request --> Verify["主账户验证验证码"]
Verify --> Confirm["主账户确认合并"]
Confirm --> Migrate["迁移数据: 绑定/令牌/角色/成员/凭证"]
Migrate --> Update["更新主账户邮箱(如缺失)"]
Update --> Mark["标记次级账户为已合并"]
Mark --> Done["完成"]
```

图表来源
- [AccountMergeService.java:81-167](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeService.java#L81-L167)
- [AccountMergeService.java:209-277](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeService.java#L209-L277)

章节来源
- [AccountMergeService.java:81-167](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeService.java#L81-L167)
- [AccountMergeService.java:209-277](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeService.java#L209-L277)

### OAuth2 集成（第三方登录、令牌交换与用户信息）
- 本节基于现有代码与设计文档进行说明。实际 OAuth2 实现涉及：
  - 第三方登录：回调接收授权码，交换访问令牌并拉取用户信息
  - 用户信息获取：根据第三方用户标识与属性建立或绑定身份
  - 令牌交换：将第三方令牌映射为平台内部会话或 API 令牌
- 具体实现细节请参考设计文档与相关控制器/服务。

章节来源
- [README 文档：认证设计](file://docs/03-authentication-design.md)

### 访问策略（Access Policy）
- 白名单与域名限制：通过统一的访问策略服务对路由与资源访问进行白名单控制与来源域名校验
- 路由安全配置：结合网关/中间件对未授权或越权请求进行拦截与拒绝
- 与 RBAC 协作：在进入业务逻辑前进行策略与权限双重校验

章节来源
- [README 文档：认证设计](file://docs/03-authentication-design.md)

### 会话管理（Session）
- 生命周期：从登录/授权到令牌轮换/撤销的完整生命周期
- 安全存储：令牌仅以哈希形式持久化，不落盘明文；设备授权码通过 Redis 临时存储
- 并发控制：Redis 原子操作保证兑换幂等；登录失败锁定避免暴力破解
- 与前端协作：前端负责安全存储与传输（如 HttpOnly Cookie 或安全存储区）

章节来源
- [README 文档：认证设计](file://docs/03-authentication-design.md)
- [DeviceAuthService.java:113-148](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/device/DeviceAuthService.java#L113-L148)
- [ApiTokenService.java:109-154](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L109-L154)

## 依赖分析
- 内部依赖
  - RBACService 依赖用户角色绑定仓储与 EntityManager
  - LocalAuthService 依赖凭证、用户账户、角色绑定、命名空间服务与密码策略
  - DeviceAuthService 依赖 RedisTemplate 与 API 令牌服务
  - ApiTokenService 依赖 ApiTokenRepository 与 Clock
  - AccountMergeService 依赖多个仓储与密码编码器
- 外部依赖
  - Redis：设备授权码状态与 CLAIM 标记
  - 数据库：用户、凭证、令牌、角色绑定等持久化
  - 密码编码器：BCrypt 对密码进行哈希与匹配

```mermaid
graph LR
LocalAuthService --> ApiTokenRepository
DeviceAuthService --> ApiTokenService
ApiTokenService --> ApiTokenRepository
RBACService --> UserRoleBindingRepository
AccountMergeService --> ApiTokenRepository
AccountMergeService --> UserRoleBindingRepository
```

图表来源
- [LocalAuthService.java:40-62](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/local/LocalAuthService.java#L40-L62)
- [DeviceAuthService.java:39-45](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/device/DeviceAuthService.java#L39-L45)
- [ApiTokenService.java:41-44](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L41-L44)
- [RBACService.java:25-33](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RBACService.java#L25-L33)
- [AccountMergeService.java:59-77](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeService.java#L59-L77)

章节来源
- [LocalAuthService.java:40-62](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/local/LocalAuthService.java#L40-L62)
- [DeviceAuthService.java:39-45](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/device/DeviceAuthService.java#L39-L45)
- [ApiTokenService.java:41-44](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L41-L44)
- [RBACService.java:25-33](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/RBACService.java#L25-L33)
- [AccountMergeService.java:59-77](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeService.java#L59-L77)

## 性能考虑
- 查询优化
  - RBAC 权限展开使用一次批量查询角色 ID 集合，再一次性查询权限集合，减少往返
  - API 令牌校验基于哈希索引，避免明文扫描
- 缓存与状态
  - 设备授权码状态通过 Redis 短 TTL 存储，降低数据库压力
- 并发与幂等
  - 使用 Redis 原子操作保证兑换幂等，避免重复发放
- 安全与成本
  - 恒定时延比较与失败锁定降低侧信道风险与暴力破解成本

## 故障排查指南
- 登录失败锁定
  - 现象：登录时报“账户被锁定”或“凭据无效”
  - 排查：检查失败次数阈值与锁定时长，确认账户状态非禁用/待激活/已合并
- 设备授权码无效
  - 现象：轮询返回“设备码无效/已使用/过期”
  - 排查：确认设备码/用户码键是否存在且状态为 AUTHORIZED；检查 Redis TTL 与 CLAIM 标记
- API 令牌校验失败
  - 现象：401 未授权
  - 排查：确认令牌哈希是否正确、是否过期或已被撤销；检查作用域与有效期
- 账户合并异常
  - 现象：合并请求冲突或状态不符
  - 排查：确认验证码是否过期、请求状态是否为 PENDING/VERIFIED；检查本地凭证冲突与命名空间角色合并规则

章节来源
- [LocalAuthService.java:177-204](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/local/LocalAuthService.java#L177-L204)
- [DeviceAuthService.java:99-148](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/device/DeviceAuthService.java#L99-L148)
- [ApiTokenService.java:109-112](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L109-L112)
- [AccountMergeService.java:112-132](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/merge/AccountMergeService.java#L112-L132)

## 结论
认证授权模块围绕“本地认证 + 设备授权 + API 令牌 + RBAC + 账户合并”的闭环设计，既满足 Web 与 CLI 场景的登录需求，又通过严格的令牌生命周期与并发控制保障安全性。配合访问策略与设计文档中的 OAuth2 集成，可实现从第三方登录到细粒度权限控制的完整链路。

## 附录
- 安全最佳实践
  - 强制 HTTPS 传输与安全存储
  - 最小权限原则与定期审计令牌与角色
  - 严格校验输入参数与使用恒定时延比较
  - 合理设置令牌过期与轮换策略
- 配置示例（基于现有代码与设计文档）
  - 设备授权验证地址：通过配置项注入
  - API 令牌前缀与长度：固定格式与长度限制
  - 登录失败锁定阈值与时长：可按需调整
  - OAuth2 回调与用户信息字段映射：参考设计文档

章节来源
- [DeviceAuthService.java:41-44](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/device/DeviceAuthService.java#L41-L44)
- [ApiTokenService.java:34-37](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L34-L37)
- [LocalAuthService.java:33-34](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/local/LocalAuthService.java#L33-L34)
- [README 文档：认证设计](file://docs/03-authentication-design.md)