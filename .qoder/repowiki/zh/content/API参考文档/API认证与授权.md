# API认证与授权

<cite>
**本文引用的文件**
- [认证与授权设计](file://docs/03-authentication-design.md)
- [安全架构](file://document/docs/04-developer/architecture/security.md)
- [认证配置](file://document/i18n/en/docusaurus-plugin-content-docs/current/02-administration/security/authentication.md)
- [授权管理](file://document/i18n/en/docusaurus-plugin-content-docs/current/02-administration/security/authorization.md)
- [RBAC服务](file://server/skillhub-auth/src/main/java/com/iflytek/credential.md)
- [API令牌服务](file://server/skillhub-auth/src/main/java/com/iflytek/credential.md)
- [用户账户实体](file://server/skillhub-domain/src/main/java/com/iflytek/credential.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向SkillHub的API认证与授权体系，系统性说明以下内容：
- API级别的认证机制：Bearer Token、API Token、OAuth2（授权码与设备流）
- 认证流程、令牌刷新与会话管理
- 权限模型：RBAC平台角色与命名空间角色、资源级访问控制
- API密钥管理、权限范围定义与安全最佳实践
- 认证失败处理、错误码与故障排除
- 不同认证方式的实现示例与集成指引

## 项目结构
认证与授权相关的设计与实现分布在文档与后端模块中：
- 文档层：认证与授权设计、安全架构、认证配置、授权管理
- 后端模块：RBAC服务、API令牌服务、用户账户实体等

```mermaid
graph TB
subgraph "文档"
D1["认证与授权设计"]
D2["安全架构"]
D3["认证配置"]
D4["授权管理"]
end
subgraph "后端模块"
M1["RBAC服务"]
M2["API令牌服务"]
M3["用户账户实体"]
end
D1 --> M1
D1 --> M2
D1 --> M3
D2 --> M1
D2 --> M2
D3 --> M2
D4 --> M1
```

**图表来源**
- [认证与授权设计:1-645](file://docs/03-authentication-design.md#L1-L645)
- [安全架构:1-72](file://document/docs/04-developer/architecture/security.md#L1-L72)

**章节来源**
- [认证与授权设计:1-645](file://docs/03-authentication-design.md#L1-L645)
- [安全架构:1-72](file://document/docs/04-developer/architecture/security.md#L1-L72)

## 核心组件
- OAuth2登录与会话：基于Spring Security OAuth2 Client，支持GitHub授权码模式；统一会话建立与安全上下文注入。
- 准入策略：AccessPolicy基于OAuth声明（claims）进行准入判定，支持白名单/邮箱域/主体白名单等策略。
- RBAC授权：平台角色（超级管理员、技能管理员、用户管理员、审计员）与命名空间角色（拥有者、管理员、成员）共同参与权限判定。
- API令牌：API Token作为Bearer Token的承载形式，支持创建、轮换、吊销与到期管理。
- 会话管理：Spring Session + Redis，支持多Pod分布式共享；提供角色版本号机制保障角色变更即时生效。

**章节来源**
- [认证与授权设计:10-44](file://docs/03-authentication-design.md#L10-L44)
- [认证与授权设计:369-415](file://docs/03-authentication-design.md#L369-L415)
- [认证与授权设计:428-454](file://docs/03-authentication-design.md#L428-L454)
- [安全架构:9-27](file://document/docs/04-developer/architecture/security.md#L9-L27)

## 架构总览
SkillHub的认证与授权采用分层设计：
- 第一层：OAuth2登录（授权码模式），可扩展至多Provider
- 第二层：准入策略（AccessPolicy），在认证成功后进行
- 第三层：身份映射（identity binding），将外部主体映射为平台用户
- 第四层：会话/令牌（Spring Session + Redis，CLI设备流 + Bearer Token）
- 第五层：授权（RBAC + 资源级判定）

```mermaid
graph TB
A["浏览器/CLI"] --> B["OAuth2登录<br/>授权码/设备流"]
B --> C["准入策略<br/>AccessPolicy.evaluate()"]
C --> D["身份映射<br/>identity_binding"]
D --> E["会话/令牌<br/>Spring Session + Redis<br/>Bearer Token"]
E --> F["授权<br/>RBAC + 资源级判定"]
```

**图表来源**
- [认证与授权设计:10-44](file://docs/03-authentication-design.md#L10-L44)
- [认证与授权设计:103-143](file://docs/03-authentication-design.md#L103-L143)

## 详细组件分析

### OAuth2认证与会话
- 流程要点
  - 前端跳转至授权端点发起OAuth2授权码流程
  - 回调后由Spring Security自动换取访问令牌并拉取用户信息
  - 自定义OAuth2UserService提取标准化claims并执行准入策略
  - 准入通过后进行身份映射（绑定或创建用户），随后统一通过PlatformSessionService建立会话
- 统一会话约束
  - 统一写入platformPrincipal与SecurityContext
  - 通过HttpSession持久化，确保Spring Session Redis接管
  - 交互式登录默认调用changeSessionId以降低会话固定风险
- 扩展点
  - Session Bootstrap：显式触发“读取外部会话并换取平台会话”，默认关闭
  - Direct Authentication：企业SSO直连认证抽象，支持扩展新的Provider

```mermaid
sequenceDiagram
participant U as "用户"
participant FE as "前端"
participant SEC as "Spring Security"
participant OP as "OAuth2提供商"
participant MAP as "身份映射"
participant SESS as "会话服务"
U->>FE : "点击登录"
FE->>SEC : "跳转授权端点"
SEC->>OP : "用户授权"
OP-->>SEC : "回调携带授权码"
SEC->>OP : "换取访问令牌/用户信息"
SEC->>MAP : "提取标准化claims并执行准入策略"
MAP-->>SEC : "准入结果(ALLOW/DENY/PENDING)"
SEC->>SESS : "统一建立会话(含changeSessionId)"
SESS-->>FE : "重定向到前端页面"
```

**图表来源**
- [认证与授权设计:103-143](file://docs/03-authentication-design.md#L103-L143)
- [认证与授权设计:145-163](file://docs/03-authentication-design.md#L145-L163)

**章节来源**
- [认证与授权设计:103-143](file://docs/03-authentication-design.md#L103-L143)
- [认证与授权设计:145-163](file://docs/03-authentication-design.md#L145-L163)
- [认证与授权设计:165-215](file://docs/03-authentication-design.md#L165-L215)

### 准入策略（AccessPolicy）
- claims结构：provider、subject、email、emailVerified、providerLogin、extra
- 策略类型：OPEN、PROVIDER_ALLOWLIST、EMAIL_DOMAIN、SUBJECT_WHITELIST
- 处理逻辑：DENY抛出OAuth2AccessDeniedException；PENDING_APPROVAL创建PENDING用户并抛出AccountPendingException；ALLOW继续身份映射
- 安全边界：PENDING/DISABLED用户不建立业务会话，杜绝“待审批账号已认证”的风险

```mermaid
flowchart TD
Start(["开始"]) --> Extract["提取OAuth Claims"]
Extract --> Eval["AccessPolicy.evaluate(claims)"]
Eval --> Decision{"准入决策"}
Decision --> |DENY| Deny["抛出OAuth2AccessDeniedException<br/>重定向到/access-denied"]
Decision --> |PENDING_APPROVAL| Pending["创建PENDING用户<br/>抛出AccountPendingException<br/>重定向到/pending-approval"]
Decision --> |ALLOW| Bind["身份映射/创建用户"]
Deny --> End(["结束"])
Pending --> End
Bind --> End
```

**图表来源**
- [认证与授权设计:46-101](file://docs/03-authentication-design.md#L46-L101)
- [认证与授权设计:92-98](file://docs/03-authentication-design.md#L92-L98)

**章节来源**
- [认证与授权设计:46-101](file://docs/03-authentication-design.md#L46-L101)
- [认证与授权设计:92-98](file://docs/03-authentication-design.md#L92-L98)

### RBAC授权与资源级访问控制
- 平台角色：SUPER_ADMIN（全权限）、SKILL_ADMIN（技能治理）、USER_ADMIN（用户治理）、AUDITOR（审计只读）
- 命名空间角色：OWNER（拥有者）、ADMIN（管理员）、MEMBER（成员）
- 判定逻辑：DISABLED用户拒绝所有操作；查询平台角色集合；若为SUPER_ADMIN短路放行；涉及命名空间资源时查询namespace_member.role并检查namespace状态；合并平台权限与命名空间角色后判定
- 权限矩阵覆盖Public、Authenticated、CLI、Admin、Namespace、Compatibility等API类别

```mermaid
flowchart TD
S(["请求进入"]) --> CheckUser["检查用户状态(DISABLED?)"]
CheckUser --> |是| DenyAll["拒绝所有操作"]
CheckUser --> |否| LoadRoles["加载平台角色集合"]
LoadRoles --> Super{"是否SUPER_ADMIN?"}
Super --> |是| AllowAll["短路放行(全权限)"]
Super --> |否| NSCheck["是否涉及命名空间资源?"]
NSCheck --> |否| MergePerms["合并平台权限并判定"]
NSCheck --> |是| LoadNS["查询namespace_member.role并检查namespace状态"]
LoadNS --> MergePerms
MergePerms --> Result{"满足所需权限?"}
Result --> |是| Allow["授权通过"]
Result --> |否| Deny["拒绝访问"]
```

**图表来源**
- [认证与授权设计:388-396](file://docs/03-authentication-design.md#L388-L396)
- [授权管理:11-42](file://document/i18n/en/docusaurus-plugin-content-docs/current/02-administration/security/authorization.md#L11-L42)

**章节来源**
- [认证与授权设计:369-415](file://docs/03-authentication-design.md#L369-L415)
- [授权管理:11-65](file://document/i18n/en/docusaurus-plugin-content-docs/current/02-administration/security/authorization.md#L11-L65)

### API令牌（Bearer Token）与令牌管理
- 令牌生成：随机字节生成原始令牌，前缀固定，仅首次明文展示，存储时保存SHA-256哈希
- 作用域：skill:read、skill:publish、skill:delete、token:manage（一期为动作级粗粒度）
- 生命周期：支持创建、轮换（旋转）、吊销、到期时间更新；轮换时先吊销同名活跃令牌再发放新令牌
- 校验：从Authorization头提取令牌→哈希比对→加载关联用户→检查用户状态→更新最近使用时间

```mermaid
classDiagram
class ApiTokenService {
+createToken(userId, name, scopeJson, expiresAt)
+rotateToken(userId, name, scopeJson, expiresAt)
+validateToken(rawToken)
+revokeToken(tokenId, userId)
+updateExpiration(tokenId, userId, expiresAt)
+listActiveTokens(userId, page, size)
+touchLastUsed(token)
}
class ApiToken {
+userId
+name
+prefix
+tokenHash
+scopeJson
+expiresAt
+revokedAt
+lastUsedAt
}
ApiTokenService --> ApiToken : "管理"
```

**图表来源**
- [API令牌服务:1-220](file://server/skillhub-auth/src/main/java/com/iflytek/credential.md#L1-L220)

**章节来源**
- [认证与授权设计:351-368](file://docs/03-authentication-design.md#L351-L368)
- [API令牌服务:1-220](file://server/skillhub-auth/src/main/java/com/iflytek/credential.md#L1-L220)

### 会话管理与角色缓存一致性
- 存储：Spring Session + Redis（多Pod必需）
- 过期：默认8小时，Redis TTL自动清理
- 内容：userId、displayName、oauthProvider、currentNamespaceId、platformRoles、roleVersion
- 角色缓存一致性：每次请求读取Session中的roleVersion并与Redis中的user:{userId}:roleVersion比对，不一致则重新加载角色并更新Session

```mermaid
sequenceDiagram
participant APP as "应用服务"
participant SESS as "会话存储"
participant REDIS as "Redis"
participant DB as "数据库"
APP->>SESS : "读取roleVersion"
SESS-->>APP : "返回Session中的roleVersion"
APP->>REDIS : "读取user : {userId} : roleVersion"
REDIS-->>APP : "返回Redis中的roleVersion"
alt 版本一致
APP->>SESS : "直接使用platformRoles"
else 版本不一致
APP->>DB : "重新加载用户角色"
DB-->>APP : "返回角色集合"
APP->>SESS : "更新platformRoles与roleVersion"
end
```

**图表来源**
- [认证与授权设计:428-454](file://docs/03-authentication-design.md#L428-L454)

**章节来源**
- [认证与授权设计:428-454](file://docs/03-authentication-design.md#L428-L454)

### CSRF防护
- 采用Cookie-to-Header模式：后端设置XSRF-TOKEN Cookie（HttpOnly=false），前端从Cookie读取并放入请求头X-XSRF-TOKEN
- CLI API与兼容层豁免CSRF（使用Bearer Token，无Cookie）

**章节来源**
- [认证与授权设计:455-462](file://docs/03-authentication-design.md#L455-L462)

## 依赖分析
- 组件耦合
  - RBAC服务依赖用户角色绑定仓储与EntityManager，负责平台角色与权限解析
  - API令牌服务依赖令牌仓储与Clock，负责令牌生命周期管理
  - 用户账户实体承载用户状态与合并信息，影响会话与授权判定
- 外部依赖
  - Spring Security OAuth2 Client用于OAuth2登录
  - Spring Session + Redis用于分布式会话存储
  - 前端通过统一响应结构与Hook进行权限判定与路由守卫

```mermaid
graph LR
RBAC["RBAC服务"] --> URBR["用户角色绑定仓储"]
RBAC --> EM["EntityManager"]
AT["API令牌服务"] --> ATR["API令牌仓储"]
AT --> CLK["Clock"]
UA["用户账户实体"] --> RBAC
UA --> AT
```

**图表来源**
- [RBAC服务:1-71](file://server/skillhub-auth/src/main/java/com/iflytek/credential.md#L1-L71)
- [API令牌服务:1-220](file://server/skillhub-auth/src/main/java/com/iflytek/credential.md#L1-L220)
- [用户账户实体:1-72](file://server/skillhub-domain/src/main/java/com/iflytek/credential.md#L1-L72)

**章节来源**
- [RBAC服务:1-71](file://server/skillhub-auth/src/main/java/com/iflytek/credential.md#L1-L71)
- [API令牌服务:1-220](file://server/skillhub-auth/src/main/java/com/iflytek/credential.md#L1-L220)
- [用户账户实体:1-72](file://server/skillhub-domain/src/main/java/com/iflytek/credential.md#L1-L72)

## 性能考虑
- 会话与角色缓存一致性：通过roleVersion避免频繁数据库查询，同时保证角色变更的即时生效
- 令牌校验：仅进行哈希比对与有效期检查，避免复杂计算
- 分布式会话：Redis存储天然支持水平扩展，适合多Pod部署
- CSRF校验：仅在需要的端点启用，CLI与兼容层豁免以减少开销

## 故障排除指南
- OAuth2登录失败
  - DENY：检查AccessPolicy配置与claims内容，确认邮箱已验证、域名匹配或主体在白名单
  - PENDING_APPROVAL：等待管理员审批，审批后用户下次登录方可建立业务会话
- 会话问题
  - 会话丢失：确认Spring Session与Redis配置正确，检查会话过期时间
  - 角色未生效：检查Redis中user:{userId}:roleVersion是否递增，客户端是否重新加载了角色
- API令牌问题
  - 无法创建：检查令牌名称是否重复或长度超限
  - 校验失败：确认Authorization头格式为Bearer Token，令牌未过期且未被吊销
  - 令牌轮换冲突：重复登录时使用rotateToken避免同名令牌冲突
- 权限不足
  - 确认平台角色与命名空间角色组合是否满足所需权限
  - 涉及命名空间资源时，检查namespace状态（如FROZEN）与成员关系

**章节来源**
- [认证与授权设计:92-98](file://docs/03-authentication-design.md#L92-L98)
- [认证与授权设计:428-454](file://docs/03-authentication-design.md#L428-L454)
- [认证与授权设计:351-368](file://docs/03-authentication-design.md#L351-L368)

## 结论
SkillHub的认证与授权体系以OAuth2为基础，结合准入策略、统一会话与RBAC授权，形成完整的安全闭环。API令牌作为Bearer Token的承载形式，满足CLI与自动化场景需求。通过角色版本号机制与分布式会话存储，系统在安全性与可扩展性之间取得平衡。建议在生产环境中严格遵循最小权限原则，完善令牌生命周期管理与审计日志，持续优化权限矩阵与策略配置。

## 附录
- 认证配置要点
  - GitHub OAuth：配置client-id与client-secret环境变量
  - 多Provider扩展：在application.yml中添加registration配置，前端通过/providers自动发现
  - 本地账户登录：开发环境支持，生产默认关闭
  - 企业SSO集成：通过扩展点支持SAML/OIDC
- 授权管理要点
  - 平台角色：通过管理员界面分配，注意SUPER_ADMIN不可被分配给普通用户
  - 命名空间角色：通过命名空间成员管理，OWNER自动拥有命名空间所有权
  - 权限矩阵：参考Public、Authenticated、CLI、Admin、Namespace、Compatibility等API类别对应的权限要求

**章节来源**
- [认证配置:1-37](file://document/i18n/en/docusaurus-plugin-content-docs/current/02-administration/security/authentication.md#L1-L37)
- [授权管理:1-65](file://document/i18n/en/docusaurus-plugin-content-docs/current/02-administration/security/authorization.md#L1-L65)