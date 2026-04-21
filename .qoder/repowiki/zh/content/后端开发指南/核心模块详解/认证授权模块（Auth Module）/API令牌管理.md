# API令牌管理

<cite>
**本文引用的文件**
- [ApiTokenService.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java)
- [ApiToken.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/ApiToken.java)
- [ApiTokenAuthenticationFilter.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java)
- [ApiTokenScopeService.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeService.java)
- [ApiTokenScopeFilter.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeFilter.java)
- [RouteSecurityPolicyRegistry.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java)
- [ApiTokenRepository.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/ApiTokenRepository.java)
- [TokenController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java)
- [TokenCreateRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/TokenCreateRequest.java)
- [create-token-dialog.tsx](file://web/src/features/token/create-token-dialog.tsx)
- [token-list.tsx](file://web/src/features/token/token-list.tsx)
- [token-expiration.ts](file://web/src/features/token/token-expiration.ts)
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
本文件系统性地解析SkillHub的API令牌管理系统，覆盖令牌生成、验证与管理、认证过滤器、作用域授权、实体数据模型、轮换与撤销机制，以及前后端使用示例与最佳实践。目标是帮助开发者与运维人员快速理解并正确使用API令牌能力。

## 项目结构
围绕API令牌管理的关键代码分布在以下模块与包中：
- 后端认证模块（skillhub-auth）：令牌服务、实体、过滤器、策略注册表、仓库
- 后端应用模块（skillhub-app）：令牌控制器与DTO
- 前端（web）：令牌创建与列表UI组件及过期时间处理逻辑

```mermaid
graph TB
subgraph "后端认证模块(skillhub-auth)"
A1["ApiTokenService<br/>令牌服务"]
A2["ApiToken<br/>实体"]
A3["ApiTokenAuthenticationFilter<br/>认证过滤器"]
A4["ApiTokenScopeService<br/>作用域服务"]
A5["ApiTokenScopeFilter<br/>作用域过滤器"]
A6["RouteSecurityPolicyRegistry<br/>路由策略注册表"]
A7["ApiTokenRepository<br/>仓库接口"]
end
subgraph "后端应用模块(skillhub-app)"
B1["TokenController<br/>令牌控制器"]
B2["TokenCreateRequest<br/>创建请求DTO"]
end
subgraph "前端(web)"
C1["create-token-dialog.tsx<br/>创建令牌对话框"]
C2["token-list.tsx<br/>令牌列表"]
C3["token-expiration.ts<br/>过期时间计算"]
end
B1 --> A1
A1 --> A7
A3 --> A1
A3 --> A4
A4 --> A6
A5 --> A4
C1 --> B1
C2 --> B1
C3 --> C1
C3 --> C2
```

图表来源
- [ApiTokenService.java:32-220](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L32-L220)
- [ApiToken.java:11-87](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/ApiToken.java#L11-L87)
- [ApiTokenAuthenticationFilter.java:31-94](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java#L31-L94)
- [ApiTokenScopeService.java:17-78](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeService.java#L17-L78)
- [ApiTokenScopeFilter.java:24-86](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeFilter.java#L24-L86)
- [RouteSecurityPolicyRegistry.java:16-212](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java#L16-L212)
- [ApiTokenRepository.java:15-22](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/ApiTokenRepository.java#L15-L22)
- [TokenController.java:25-109](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java#L25-L109)
- [TokenCreateRequest.java:8-14](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/TokenCreateRequest.java#L8-L14)
- [create-token-dialog.tsx:41-278](file://web/src/features/token/create-token-dialog.tsx#L41-L278)
- [token-list.tsx:43-332](file://web/src/features/token/token-list.tsx#L43-L332)
- [token-expiration.ts:1-26](file://web/src/features/token/token-expiration.ts#L1-L26)

章节来源
- [ApiTokenService.java:32-220](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L32-L220)
- [TokenController.java:25-109](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java#L25-L109)

## 核心组件
- 令牌服务（ApiTokenService）
  - 负责令牌创建、轮换、校验、撤销、过期更新、活跃令牌查询与最后使用时间更新
  - 使用SHA-256对原始令牌进行哈希存储，支持Base64 URL安全编码的令牌值
- 令牌实体（ApiToken）
  - 持有用户ID、名称、令牌前缀、哈希、作用域JSON、过期时间、最后使用时间、撤销时间等字段
  - 提供有效性判断（未撤销且未过期）
- 认证过滤器（ApiTokenAuthenticationFilter）
  - 从Authorization头提取Bearer令牌，调用服务校验，加载用户角色与令牌作用域，注入Spring Security上下文
- 作用域服务（ApiTokenScopeService）
  - 解析作用域JSON为集合，结合路由策略注册表判定是否允许访问当前HTTP方法+路径
- 作用域过滤器（ApiTokenScopeFilter）
  - 在认证完成后，基于已注入的SCOPE_权限与策略注册表执行细粒度授权
- 路由策略注册表（RouteSecurityPolicyRegistry）
  - 统一维护API路径与所需作用域的映射，支持通配符匹配与HTTP方法约束
- 令牌仓库（ApiTokenRepository）
  - JPA接口，提供按用户、哈希、名称等条件的查询与分页
- 控制器与DTO（TokenController、TokenCreateRequest）
  - 提供令牌创建、列表、撤销、更新过期的REST接口
- 前端组件
  - 创建令牌对话框、令牌列表表格、过期时间选择与本地化格式化

章节来源
- [ApiTokenService.java:32-220](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L32-L220)
- [ApiToken.java:11-87](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/ApiToken.java#L11-L87)
- [ApiTokenAuthenticationFilter.java:31-94](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java#L31-L94)
- [ApiTokenScopeService.java:17-78](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeService.java#L17-L78)
- [ApiTokenScopeFilter.java:24-86](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeFilter.java#L24-L86)
- [RouteSecurityPolicyRegistry.java:16-212](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java#L16-L212)
- [ApiTokenRepository.java:15-22](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/ApiTokenRepository.java#L15-L22)
- [TokenController.java:25-109](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java#L25-L109)
- [TokenCreateRequest.java:8-14](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/TokenCreateRequest.java#L8-L14)
- [create-token-dialog.tsx:41-278](file://web/src/features/token/create-token-dialog.tsx#L41-L278)
- [token-list.tsx:43-332](file://web/src/features/token/token-list.tsx#L43-L332)
- [token-expiration.ts:1-26](file://web/src/features/token/token-expiration.ts#L1-L26)

## 架构总览
下图展示令牌生命周期与认证授权流程：

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Ctrl as "TokenController"
participant Svc as "ApiTokenService"
participant Repo as "ApiTokenRepository"
participant AuthF as "ApiTokenAuthenticationFilter"
participant ScopeSvc as "ApiTokenScopeService"
participant Policy as "RouteSecurityPolicyRegistry"
participant ScopeF as "ApiTokenScopeFilter"
Client->>Ctrl : "POST /api/v1/tokens"
Ctrl->>Svc : "rotateToken(userId, name, scopeJson, expiresAt)"
Svc->>Repo : "按名称查找并撤销旧令牌(可选)"
Svc->>Svc : "生成随机字节并编码为原始令牌"
Svc->>Svc : "计算SHA-256哈希"
Svc->>Repo : "保存新令牌"
Repo-->>Svc : "返回实体"
Svc-->>Ctrl : "返回{rawToken, entity}"
Ctrl-->>Client : "一次性显示原始令牌"
Client->>AuthF : "携带Authorization : Bearer sk_... 请求受保护接口"
AuthF->>Svc : "validateToken(rawToken)"
Svc->>Repo : "findByTokenHash"
Repo-->>Svc : "ApiToken"
Svc-->>AuthF : "有效令牌"
AuthF->>AuthF : "加载用户角色与默认角色"
AuthF->>ScopeSvc : "parseScopes(scopeJson)"
ScopeSvc-->>AuthF : "Set<scope>"
AuthF->>AuthF : "构建PlatformPrincipal与Authority"
AuthF->>Repo : "touchLastUsed(token)"
AuthF->>ScopeF : "进入作用域过滤器"
ScopeF->>ScopeSvc : "authorize(method, uri, tokenScopes)"
ScopeSvc->>Policy : "匹配策略并检查requiredScope"
Policy-->>ScopeSvc : "allow/missingScope/unsupported"
ScopeSvc-->>ScopeF : "AuthorizationDecision"
ScopeF-->>Client : "允许或拒绝访问"
```

图表来源
- [TokenController.java:38-62](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java#L38-L62)
- [ApiTokenService.java:86-104](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L86-L104)
- [ApiTokenAuthenticationFilter.java:51-85](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java#L51-L85)
- [ApiTokenScopeService.java:53-63](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeService.java#L53-L63)
- [RouteSecurityPolicyRegistry.java:119-135](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java#L119-L135)
- [ApiTokenScopeFilter.java:35-67](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeFilter.java#L35-L67)

## 详细组件分析

### 令牌服务（ApiTokenService）
- 生成与轮换
  - 生成随机字节，URL安全Base64编码，添加固定前缀；同时计算SHA-256哈希
  - 支持“轮换”：先撤销同名活跃令牌再创建新令牌，避免重复名称冲突
- 校验与生命周期
  - 通过哈希查找令牌并校验有效性（未撤销且未过期）
- 管理操作
  - 撤销：仅对当前用户拥有的令牌生效，忽略不存在或外域令牌
  - 更新过期：仅允许对未撤销的令牌修改过期时间
  - 列表：按用户筛选活跃令牌，支持分页
  - 最后使用时间：每次成功认证后更新
- 数据校验
  - 名称非空、长度限制、同用户下同名不可重复
  - 过期时间必须为未来时间，支持多种时间格式解析

```mermaid
flowchart TD
Start(["开始"]) --> Gen["生成随机字节并编码为原始令牌"]
Gen --> Hash["计算SHA-256哈希"]
Hash --> Save["保存到数据库"]
Save --> Done(["结束"])
subgraph "轮换流程"
RStart["收到轮换请求"] --> FindOld["按用户+名称查找活跃令牌"]
FindOld --> HasOld{"存在活跃令牌?"}
HasOld --> |是| RevokeOld["设置revoked_at并保存"]
HasOld --> |否| Skip["跳过撤销"]
RevokeOld --> CreateNew["创建新令牌"]
Skip --> CreateNew
CreateNew --> REnd(["结束"])
end
```

图表来源
- [ApiTokenService.java:61-104](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L61-L104)
- [ApiTokenService.java:109-126](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L109-L126)
- [ApiTokenService.java:131-138](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L131-L138)

章节来源
- [ApiTokenService.java:32-220](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L32-L220)

### 令牌实体（ApiToken）
- 字段设计
  - 主键、主体类型/ID、用户ID、名称、令牌前缀、唯一哈希、作用域JSON、过期/最后使用/撤销/创建时间戳
- 有效性判定
  - 未撤销且未过期即视为有效
- JSON作用域
  - 以JSON字符串形式存储，便于灵活扩展与策略解析

```mermaid
erDiagram
API_TOKEN {
bigint id PK
varchar subject_type
varchar subject_id
varchar user_id
varchar name
varchar token_prefix
varchar token_hash UK
jsonb scope_json
timestamp expires_at
timestamp last_used_at
timestamp revoked_at
timestamp created_at
}
```

图表来源
- [ApiToken.java:11-87](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/ApiToken.java#L11-L87)

章节来源
- [ApiToken.java:11-87](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/ApiToken.java#L11-L87)

### 认证过滤器（ApiTokenAuthenticationFilter）
- 请求拦截
  - 仅对/api/v1/与/api/web/路径生效
- 认证流程
  - 提取Bearer令牌，调用服务校验
  - 加载用户并检查激活状态
  - 读取用户角色绑定，合并默认角色
  - 解析令牌作用域，构建PlatformPrincipal与Authority（ROLE_* 与 SCOPE_*）
  - 写入SecurityContext，并更新最后使用时间

```mermaid
sequenceDiagram
participant F as "ApiTokenAuthenticationFilter"
participant S as "ApiTokenService"
participant U as "UserAccountRepository"
participant RB as "UserRoleBindingRepository"
participant SS as "ApiTokenScopeService"
F->>F : "读取Authorization头"
F->>S : "validateToken(rawToken)"
S-->>F : "返回ApiToken(若有效)"
F->>U : "根据userId加载用户"
U-->>F : "UserAccount"
F->>RB : "加载用户角色"
RB-->>F : "RoleBindings"
F->>SS : "parseScopes(scopeJson)"
SS-->>F : "Set<scope>"
F->>F : "构建Principal与Authority"
F->>S : "touchLastUsed(token)"
F-->>F : "继续过滤链"
```

图表来源
- [ApiTokenAuthenticationFilter.java:51-85](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java#L51-L85)
- [ApiTokenScopeService.java:31-51](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeService.java#L31-L51)

章节来源
- [ApiTokenAuthenticationFilter.java:31-94](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java#L31-L94)

### 作用域服务与过滤器（ApiTokenScopeService / ApiTokenScopeFilter）
- 作用域解析
  - 将JSON数组解析为去重后的Set，自动去除空白与重复项
- 授权决策
  - 委托给RouteSecurityPolicyRegistry，依据HTTP方法与路径匹配策略
  - 允许、缺少作用域、不支持三种结果
- 作用域过滤器
  - 仅对API令牌认证生效
  - 从已注入的Authority中提取SCOPE_*，与策略比对
  - 不满足时通过AccessDeniedHandler返回错误

```mermaid
flowchart TD
A["收到请求"] --> B["从SecurityContext提取Authority中的SCOPE_*"]
B --> C["ApiTokenScopeService.authorize(method, uri, scopes)"]
C --> D{"策略匹配?"}
D --> |允许| E["放行"]
D --> |缺少作用域| F["抛出AccessDeniedException"]
D --> |不支持| G["抛出AccessDeniedException"]
```

图表来源
- [ApiTokenScopeFilter.java:35-67](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeFilter.java#L35-L67)
- [ApiTokenScopeService.java:53-63](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeService.java#L53-L63)
- [RouteSecurityPolicyRegistry.java:119-135](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java#L119-L135)

章节来源
- [ApiTokenScopeService.java:17-78](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeService.java#L17-L78)
- [ApiTokenScopeFilter.java:24-86](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeFilter.java#L24-L86)
- [RouteSecurityPolicyRegistry.java:16-212](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java#L16-L212)

### 路由策略注册表（RouteSecurityPolicyRegistry）
- 统一的API路径与作用域映射
  - 允许类：如健康检查、公开搜索、下载等
  - 需要特定作用域：如发布技能（skill:publish）、删除技能（skill:delete）、令牌管理（token:manage）
  - 角色保护：如超级管理员或审计员
- 匹配规则
  - 支持Ant风格通配符与HTTP方法约束
  - 对于非API路径，默认允许
- CSRF豁免
  - 携带Bearer令牌或API路径请求默认豁免CSRF

章节来源
- [RouteSecurityPolicyRegistry.java:18-111](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java#L18-L111)
- [RouteSecurityPolicyRegistry.java:137-149](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java#L137-L149)

### 令牌控制器与前端交互
- 控制器
  - 创建：支持自定义作用域列表（默认回退为常用作用域），返回一次性原始令牌
  - 列表：分页返回活跃令牌摘要
  - 撤销：按ID撤销
  - 更新过期：按ID与用户更新过期时间
- 前端
  - 创建对话框：输入名称、选择过期模式、提交后一次性显示原始令牌
  - 令牌列表：展示名称、前缀、创建/最后使用/过期时间，支持编辑过期与删除
  - 过期时间工具：支持“永久/7天/30天/90天/自定义”，并做本地时间校验与格式化

```mermaid
sequenceDiagram
participant FE as "前端组件"
participant API as "TokenController"
participant S as "ApiTokenService"
FE->>API : "POST /api/v1/tokens"
API->>S : "rotateToken(userId, name, scopeJson, expiresAt)"
S-->>API : "返回{rawToken, entity}"
API-->>FE : "一次性显示原始令牌"
FE->>API : "GET /api/v1/tokens?page&size"
API->>S : "listActiveTokens(userId, page, size)"
S-->>API : "Page<ApiToken>"
API-->>FE : "分页结果"
FE->>API : "DELETE /api/v1/tokens/{id}"
API->>S : "revokeToken(id, userId)"
S-->>API : "完成"
API-->>FE : "204 No Content"
FE->>API : "PUT /api/v1/tokens/{id}/expiration"
API->>S : "updateExpiration(id, userId, expiresAt)"
S-->>API : "ApiToken"
API-->>FE : "更新后的摘要"
```

图表来源
- [TokenController.java:38-103](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java#L38-L103)
- [ApiTokenService.java:86-138](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L86-L138)
- [create-token-dialog.tsx:58-94](file://web/src/features/token/create-token-dialog.tsx#L58-L94)
- [token-list.tsx:62-161](file://web/src/features/token/token-list.tsx#L62-L161)
- [token-expiration.ts:5-24](file://web/src/features/token/token-expiration.ts#L5-L24)

章节来源
- [TokenController.java:25-109](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java#L25-L109)
- [TokenCreateRequest.java:8-14](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/TokenCreateRequest.java#L8-L14)
- [create-token-dialog.tsx:41-278](file://web/src/features/token/create-token-dialog.tsx#L41-L278)
- [token-list.tsx:43-332](file://web/src/features/token/token-list.tsx#L43-L332)
- [token-expiration.ts:1-26](file://web/src/features/token/token-expiration.ts#L1-L26)

## 依赖分析
- 组件耦合
  - ApiTokenAuthenticationFilter依赖ApiTokenService、用户与角色仓库、ApiTokenScopeService
  - ApiTokenScopeFilter依赖ApiTokenScopeService与AccessDeniedHandler
  - ApiTokenScopeService依赖RouteSecurityPolicyRegistry
  - TokenController依赖ApiTokenService与ObjectMapper
  - 前端组件依赖后端API客户端与日期工具
- 外部依赖
  - Spring Security用于认证上下文与权限体系
  - Jackson用于JSON序列化/反序列化
  - JPA/Hibernate用于持久化与查询

```mermaid
graph LR
AuthF["ApiTokenAuthenticationFilter"] --> Svc["ApiTokenService"]
AuthF --> ScopeSvc["ApiTokenScopeService"]
ScopeF["ApiTokenScopeFilter"] --> ScopeSvc
ScopeSvc --> Policy["RouteSecurityPolicyRegistry"]
Ctrl["TokenController"] --> Svc
Svc --> Repo["ApiTokenRepository"]
FE1["create-token-dialog.tsx"] --> Ctrl
FE2["token-list.tsx"] --> Ctrl
FE3["token-expiration.ts"] --> FE1
FE3 --> FE2
```

图表来源
- [ApiTokenAuthenticationFilter.java:36-49](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java#L36-L49)
- [ApiTokenScopeFilter.java:26-33](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeFilter.java#L26-L33)
- [ApiTokenScopeService.java:22-29](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeService.java#L22-L29)
- [RouteSecurityPolicyRegistry.java:16-29](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java#L16-L29)
- [TokenController.java:29-36](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java#L29-L36)
- [ApiTokenRepository.java:15-22](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/ApiTokenRepository.java#L15-L22)
- [create-token-dialog.tsx:41-278](file://web/src/features/token/create-token-dialog.tsx#L41-L278)
- [token-list.tsx:43-332](file://web/src/features/token/token-list.tsx#L43-L332)
- [token-expiration.ts:1-26](file://web/src/features/token/token-expiration.ts#L1-L26)

章节来源
- [ApiTokenAuthenticationFilter.java:31-94](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java#L31-L94)
- [ApiTokenScopeFilter.java:24-86](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeFilter.java#L24-L86)
- [ApiTokenScopeService.java:17-78](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeService.java#L17-L78)
- [RouteSecurityPolicyRegistry.java:16-212](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java#L16-L212)
- [TokenController.java:25-109](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java#L25-L109)
- [ApiTokenRepository.java:15-22](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/ApiTokenRepository.java#L15-L22)
- [create-token-dialog.tsx:41-278](file://web/src/features/token/create-token-dialog.tsx#L41-L278)
- [token-list.tsx:43-332](file://web/src/features/token/token-list.tsx#L43-L332)
- [token-expiration.ts:1-26](file://web/src/features/token/token-expiration.ts#L1-L26)

## 性能考虑
- 存储与索引
  - 令牌哈希字段具备唯一索引，确保查找高效
  - 建议在用户ID与撤销时间组合上建立复合索引以优化活跃令牌查询
- 计算开销
  - SHA-256哈希计算成本低，对吞吐影响可忽略
  - 作用域解析与策略匹配为常量级开销
- 并发与事务
  - 创建/轮换与撤销均在事务内执行，保证一致性
  - 建议在高并发场景下合理设置数据库连接池与锁策略

## 故障排查指南
- 常见问题
  - 令牌无法验证：确认Authorization头格式为Bearer sk_...，且未过期/未撤销
  - 缺少作用域：根据策略注册表核对所需作用域（如skill:publish、token:manage）
  - CSRF错误：携带Bearer令牌或访问API路径时应被豁免
  - 名称冲突：同用户下同名令牌不可重复，需更换名称
  - 过期时间无效：必须为未来时间，支持多种时间格式
- 定位步骤
  - 查看认证过滤器日志与异常栈
  - 检查ApiTokenScopeFilter的授权决策消息
  - 核对RouteSecurityPolicyRegistry中的策略配置
  - 确认数据库中令牌状态与时间戳

章节来源
- [ApiTokenAuthenticationFilter.java:51-85](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java#L51-L85)
- [ApiTokenScopeFilter.java:35-67](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeFilter.java#L35-L67)
- [RouteSecurityPolicyRegistry.java:137-149](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java#L137-L149)
- [ApiTokenService.java:173-183](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L173-L183)
- [ApiTokenService.java:185-199](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L185-L199)

## 结论
该API令牌系统通过“哈希存储+角色与作用域双维度授权”的设计，在保障安全性的同时提供了灵活的权限控制与良好的用户体验。认证与授权分离、策略集中管理、前后端协同，使得系统易于扩展与维护。建议在生产环境中配合完善的监控与审计策略，持续优化性能与可用性。

## 附录

### API令牌使用示例与最佳实践
- 创建令牌
  - 前端：在创建对话框中填写名称与过期模式，提交后一次性显示原始令牌
  - 后端：控制器接收请求，序列化作用域，调用轮换创建令牌
- 使用令牌
  - 在HTTP请求头中添加Authorization: Bearer sk_...
  - 系统自动完成认证与授权，失败时返回相应错误
- 最佳实践
  - 为不同用途设置最小必要作用域
  - 合理设置过期时间，定期轮换
  - 撤销不再使用的令牌
  - 严格管理原始令牌，避免泄露

章节来源
- [create-token-dialog.tsx:58-94](file://web/src/features/token/create-token-dialog.tsx#L58-L94)
- [TokenController.java:38-62](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/TokenController.java#L38-L62)
- [ApiTokenAuthenticationFilter.java:51-85](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java#L51-L85)