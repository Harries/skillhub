# API令牌管理

<cite>
**本文引用的文件**
- [ApiTokenService.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java)
- [ApiTokenAuthenticationFilter.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java)
- [ApiTokenScopeFilter.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeFilter.java)
- [ApiTokenScopeService.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeService.java)
- [ApiToken.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/ApiToken.java)
- [ApiTokenRepository.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/ApiTokenRepository.java)
- [PlatformPrincipal.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/PlatformPrincipal.java)
- [RouteSecurityPolicyRegistry.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java)
- [SecurityConfig.java](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/config/SecurityConfig.java)
- [ApiTokenServiceTest.java](file://server/skillhub-auth/src/test/java/com/iflytek/skillhub/auth/token/ApiTokenServiceTest.java)
- [ApiTokenScopeServiceTest.java](file://server/skillhub-auth/src/test/java/com/iflytek/skillhub/auth/token/ApiTokenScopeServiceTest.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [组件详解](#组件详解)
6. [依赖关系分析](#依赖关系分析)
7. [性能与安全考量](#性能与安全考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：最佳实践与使用示例](#附录最佳实践与使用示例)

## 简介
本文件系统性阐述SkillHub的API令牌（Personal Access Token）管理能力，覆盖令牌生成、存储、验证、过期与撤销等全生命周期；解释令牌作用域控制（Scope）与权限继承机制；详述认证过滤器与作用域过滤器的工作原理；并提供安全配置建议与使用示例。

## 项目结构
围绕API令牌管理的关键模块位于后端子模块skillhub-auth中，主要由以下层次构成：
- 过滤器层：负责请求拦截、令牌解析与身份注入、作用域授权
- 服务层：负责令牌的生成、轮换、校验、撤销与列表查询
- 数据模型与仓储：持久化令牌及其元数据（哈希、前缀、作用域JSON、过期与撤销时间）
- 安全配置：统一装配过滤器链、CSRF策略与路由授权策略

```mermaid
graph TB
subgraph "过滤器层"
F1["ApiTokenAuthenticationFilter<br/>解析Authorization头<br/>注入Spring Security主体"]
F2["ApiTokenScopeFilter<br/>基于作用域进行细粒度授权"]
end
subgraph "服务层"
S1["ApiTokenService<br/>生成/轮换/校验/撤销/列表/最近使用更新"]
S2["ApiTokenScopeService<br/>解析作用域JSON<br/>结合路由策略判定授权"]
end
subgraph "数据层"
E1["ApiToken 实体"]
R1["ApiTokenRepository 仓储接口"]
end
subgraph "策略与配置"
P1["RouteSecurityPolicyRegistry<br/>路由授权策略注册表"]
C1["SecurityConfig<br/>过滤器链与CSRF策略"]
end
F1 --> S1
F1 --> S2
F2 --> S2
S1 --> R1
R1 --> E1
S2 --> P1
C1 --> F1
C1 --> F2
```

图表来源
- [ApiTokenAuthenticationFilter.java:31-94](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java#L31-L94)
- [ApiTokenScopeFilter.java:24-86](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeFilter.java#L24-L86)
- [ApiTokenService.java:32-220](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L32-L220)
- [ApiTokenScopeService.java:16-79](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeService.java#L16-L79)
- [ApiToken.java:9-88](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/ApiToken.java#L9-L88)
- [ApiTokenRepository.java:14-23](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/ApiTokenRepository.java#L14-L23)
- [RouteSecurityPolicyRegistry.java:15-212](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java#L15-L212)
- [SecurityConfig.java:94-153](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/config/SecurityConfig.java#L94-L153)

章节来源
- [ApiTokenService.java:32-220](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L32-L220)
- [ApiTokenAuthenticationFilter.java:31-94](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java#L31-L94)
- [ApiTokenScopeFilter.java:24-86](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeFilter.java#L24-L86)
- [ApiTokenScopeService.java:16-79](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeService.java#L16-L79)
- [ApiToken.java:9-88](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/ApiToken.java#L9-L88)
- [ApiTokenRepository.java:14-23](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/ApiTokenRepository.java#L14-L23)
- [RouteSecurityPolicyRegistry.java:15-212](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java#L15-L212)
- [SecurityConfig.java:94-153](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/config/SecurityConfig.java#L94-L153)

## 核心组件
- ApiTokenService：负责令牌生成（含随机字节生成、SHA-256哈希、前缀截取）、轮换（撤销旧令牌后发放新令牌）、校验（哈希匹配+生命周期判断）、撤销、过期更新、列表查询与最近使用时间更新。
- ApiTokenAuthenticationFilter：从Authorization头解析Bearer令牌，调用服务校验，加载用户角色与默认角色，解析令牌作用域，构建PlatformPrincipal并注入Spring Security上下文。
- ApiTokenScopeService：解析scope_json为集合，结合RouteSecurityPolicyRegistry对HTTP方法与路径进行授权决策。
- ApiTokenScopeFilter：在认证完成后，仅对API令牌认证主体执行细粒度作用域检查，拒绝则交由AccessDeniedHandler处理。
- ApiToken实体与仓储：持久化令牌的用户归属、名称、哈希、前缀、作用域JSON、过期/撤销/创建/最近使用时间等字段，并提供按用户与状态查询的能力。
- 路由安全策略注册表：集中定义API路径与所需作用域映射，支持通配符匹配与HTTP方法约束。
- 安全配置：装配过滤器链、CSRF忽略规则（Bearer令牌与特定API路径）、异常处理入口点与访问拒绝处理器。

章节来源
- [ApiTokenService.java:32-220](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L32-L220)
- [ApiTokenAuthenticationFilter.java:31-94](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java#L31-L94)
- [ApiTokenScopeFilter.java:24-86](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeFilter.java#L24-L86)
- [ApiTokenScopeService.java:16-79](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeService.java#L16-L79)
- [ApiToken.java:9-88](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/ApiToken.java#L9-L88)
- [ApiTokenRepository.java:14-23](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/ApiTokenRepository.java#L14-L23)
- [RouteSecurityPolicyRegistry.java:15-212](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java#L15-L212)
- [SecurityConfig.java:94-153](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/config/SecurityConfig.java#L94-L153)

## 架构总览
下图展示API令牌从请求到授权的完整链路，以及各组件间的交互关系。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Sec as "SecurityFilterChain"
participant AuthF as "ApiTokenAuthenticationFilter"
participant TokenSvc as "ApiTokenService"
participant Repo as "ApiTokenRepository"
participant ScopeF as "ApiTokenScopeFilter"
participant ScopeSvc as "ApiTokenScopeService"
participant Policy as "RouteSecurityPolicyRegistry"
Client->>Sec : 发送HTTP请求携带Authorization : Bearer ...
Sec->>AuthF : 进入认证过滤器
AuthF->>TokenSvc : validateToken(rawToken)
TokenSvc->>Repo : findByTokenHash(hash)
Repo-->>TokenSvc : 返回ApiToken或空
TokenSvc-->>AuthF : 校验结果有效/无效
AuthF->>AuthF : 加载用户角色与默认角色
AuthF->>ScopeSvc : parseScopes(scopeJson)
ScopeSvc-->>AuthF : 解析后的作用域集合
AuthF->>Sec : 注入PlatformPrincipal与权限
Sec->>ScopeF : 进入作用域过滤器
ScopeF->>ScopeSvc : authorize(method, uri, tokenScopes)
ScopeSvc->>Policy : 匹配策略并判定所需作用域
Policy-->>ScopeSvc : 授权决策
ScopeSvc-->>ScopeF : 允许/缺失作用域/不支持
ScopeF-->>Client : 放行或返回403
```

图表来源
- [ApiTokenAuthenticationFilter.java:51-85](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java#L51-L85)
- [ApiTokenScopeFilter.java:35-67](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeFilter.java#L35-L67)
- [ApiTokenService.java:109-112](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L109-L112)
- [ApiTokenScopeService.java:53-63](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeService.java#L53-L63)
- [RouteSecurityPolicyRegistry.java:119-135](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java#L119-L135)
- [SecurityConfig.java:144-145](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/config/SecurityConfig.java#L144-L145)

## 组件详解

### 令牌生成与存储
- 生成流程要点
  - 随机字节生成：使用安全随机源生成固定长度字节数组，经URL安全Base64编码并添加固定前缀作为原始令牌。
  - 哈希与前缀：对原始令牌计算SHA-256得到token_hash，同时记录前8位作为token_prefix，便于展示与检索。
  - 存储：将用户ID、名称、哈希、前缀、作用域JSON、可选过期时间持久化。
  - 名称规范化：去除前后空白，限制最大长度，禁止重复（同一用户且未撤销的同名令牌）。
- 轮换流程：先查找并撤销同名活跃令牌，再生成新令牌，避免命名冲突。
- 列表与分页：按用户查询未撤销令牌并按创建时间倒序，支持分页。
- 最近使用：每次成功认证后更新last_used_at。

```mermaid
flowchart TD
Start(["开始：创建令牌"]) --> Normalize["规范化名称<br/>去空白/长度限制"]
Normalize --> ValidateName["校验名称唯一性<br/>同一用户未撤销同名"]
ValidateName --> GenBytes["生成随机字节"]
GenBytes --> Encode["URL安全Base64编码<br/>添加前缀"]
Encode --> Hash["SHA-256计算哈希"]
Hash --> Persist["持久化ApiToken<br/>含哈希/前缀/作用域/过期"]
Persist --> Done(["结束：返回原始令牌与实体"])
```

图表来源
- [ApiTokenService.java:61-80](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L61-L80)
- [ApiTokenService.java:166-183](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L166-L183)
- [ApiTokenService.java:156-164](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L156-L164)

章节来源
- [ApiTokenService.java:51-104](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L51-L104)
- [ApiTokenRepository.java:14-23](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/repository/ApiTokenRepository.java#L14-L23)
- [ApiToken.java:9-88](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/ApiToken.java#L9-L88)

### 令牌验证与生命周期管理
- 验证逻辑：根据SHA-256哈希查询令牌，再以当前时间为基准判断是否已撤销或过期。
- 过期管理：支持设置未来时刻的过期时间，若传入过去时间则拒绝；兼容多种时间格式解析。
- 撤销与更新：按令牌ID与用户ID进行所有权校验后撤销或更新过期时间；撤销操作幂等（不存在或非本人令牌会被忽略）。

```mermaid
flowchart TD
VStart(["开始：校验令牌"]) --> HashV["计算SHA-256哈希"]
HashV --> Find["按哈希查询ApiToken"]
Find --> Exists{"存在且有效？"}
Exists -- 否 --> VEnd["结束：无效"]
Exists -- 是 --> CheckLife["检查撤销/过期状态"]
CheckLife --> Valid{"有效？"}
Valid -- 否 --> VEnd
Valid -- 是 --> VDone["结束：有效"]
```

图表来源
- [ApiTokenService.java:109-112](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L109-L112)
- [ApiToken.java:83-86](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/ApiToken.java#L83-L86)

章节来源
- [ApiTokenService.java:109-138](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L109-L138)
- [ApiToken.java:83-86](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/entity/ApiToken.java#L83-L86)

### 认证过滤器工作原理
- 请求拦截：仅对/api/v1/与/api/web/开头的路径生效。
- 令牌解析：从Authorization头提取Bearer令牌，去除前缀后交由ApiTokenService校验。
- 用户与角色：通过userId加载用户信息，合并平台默认角色；从角色绑定仓库获取用户角色集。
- 作用域解析：调用ApiTokenScopeService解析scope_json为集合。
- 主体注入：构造PlatformPrincipal，将角色与作用域映射为ROLE_*与SCOPE_*权限，写入SecurityContext。
- 最近使用：成功认证后调用服务更新last_used_at。

```mermaid
sequenceDiagram
participant F as "ApiTokenAuthenticationFilter"
participant S as "ApiTokenService"
participant U as "UserAccountRepository"
participant RB as "UserRoleBindingRepository"
participant SS as "ApiTokenScopeService"
F->>F : 读取Authorization头
F->>S : validateToken(rawToken)
S-->>F : 返回ApiToken或空
F->>U : 根据userId查询用户
U-->>F : 返回用户信息
F->>RB : 查询用户角色绑定
RB-->>F : 角色集合
F->>SS : parseScopes(scopeJson)
SS-->>F : 作用域集合
F->>F : 构造PlatformPrincipal与权限
F->>F : 写入SecurityContext
F->>S : touchLastUsed(token)
```

图表来源
- [ApiTokenAuthenticationFilter.java:51-85](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java#L51-L85)
- [ApiTokenService.java:150-154](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L150-L154)
- [ApiTokenScopeService.java:31-51](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeService.java#L31-L51)
- [PlatformPrincipal.java:9-16](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/PlatformPrincipal.java#L9-L16)

章节来源
- [ApiTokenAuthenticationFilter.java:51-85](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java#L51-L85)
- [PlatformPrincipal.java:9-16](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/rbac/PlatformPrincipal.java#L9-L16)

### 作用域过滤器与权限检查
- 生效条件：仅当SecurityContext中的认证主体为API令牌类型时才执行。
- 权限收集：从认证主体的权限集合中筛选以“SCOPE_”前缀的角色，得到令牌作用域集合。
- 授权决策：调用ApiTokenScopeService.authorize(method, uri, tokenScopes)，内部委托RouteSecurityPolicyRegistry匹配策略，判定允许、缺失作用域或不支持。
- 拒绝处理：通过AccessDeniedHandler返回相应错误。

```mermaid
flowchart TD
SFStart["进入ApiTokenScopeFilter"] --> CheckAuth{"是否API令牌认证？"}
CheckAuth -- 否 --> Pass["放行"]
CheckAuth -- 是 --> Collect["收集SCOPE_*权限"]
Collect --> Decide["ApiTokenScopeService.authorize"]
Decide --> Allowed{"允许？"}
Allowed -- 是 --> Pass
Allowed -- 否 --> Deny["AccessDeniedHandler处理"]
```

图表来源
- [ApiTokenScopeFilter.java:35-67](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeFilter.java#L35-L67)
- [ApiTokenScopeService.java:53-63](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeService.java#L53-L63)

章节来源
- [ApiTokenScopeFilter.java:35-67](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeFilter.java#L35-L67)
- [ApiTokenScopeService.java:53-63](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeService.java#L53-L63)

### 作用域控制与权限继承
- 作用域定义：scope_json为字符串数组，ApiTokenScopeService将其解析为去重后的有序集合（保持首次出现顺序）。
- 路由策略：RouteSecurityPolicyRegistry集中维护API路径与所需作用域映射，支持HTTP方法与通配符匹配。
- 权限继承：认证阶段已将用户角色与平台默认角色合并，作用域过滤器在此基础上叠加细粒度授权。
- 授权决策：若策略要求某作用域但令牌不具备，则返回“缺失作用域”；若路径不在策略范围内，则返回“不支持”。

章节来源
- [ApiTokenScopeService.java:31-51](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeService.java#L31-L51)
- [RouteSecurityPolicyRegistry.java:81-111](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java#L81-L111)
- [ApiTokenAuthenticationFilter.java:62-77](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java#L62-L77)

### 安全配置与CSRF策略
- 过滤器链装配：在UsernamePasswordAuthenticationFilter之前插入ApiTokenAuthenticationFilter，在其之后插入ApiTokenScopeFilter。
- CSRF忽略：当请求头包含Bearer令牌或请求路径属于/api/时，忽略CSRF保护，降低API令牌场景下的交互成本。
- 异常处理：针对/api/**路径设置专门的认证入口点与访问拒绝处理器。

章节来源
- [SecurityConfig.java:144-145](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/config/SecurityConfig.java#L144-L145)
- [SecurityConfig.java:97-101](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/config/SecurityConfig.java#L97-L101)
- [SecurityConfig.java:131-137](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/config/SecurityConfig.java#L131-L137)
- [RouteSecurityPolicyRegistry.java:137-145](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java#L137-L145)

## 依赖关系分析
- 组件耦合
  - ApiTokenAuthenticationFilter依赖ApiTokenService、UserAccountRepository、UserRoleBindingRepository、ApiTokenScopeService。
  - ApiTokenScopeFilter依赖ApiTokenScopeService与AccessDeniedHandler。
  - ApiTokenService依赖ApiTokenRepository与Clock。
  - ApiTokenScopeService依赖ObjectMapper与RouteSecurityPolicyRegistry。
  - SecurityConfig装配上述过滤器并配置全局安全策略。
- 外部依赖
  - Spring Security用于过滤器链、认证与授权。
  - JPA/Hibernate用于ApiToken实体持久化。
  - Jackson用于scope_json的序列化/反序列化。

```mermaid
classDiagram
class ApiTokenAuthenticationFilter {
+doFilterInternal(...)
+shouldNotFilter(...)
}
class ApiTokenScopeFilter {
+doFilterInternal(...)
+shouldNotFilter(...)
}
class ApiTokenService {
+createToken(...)
+rotateToken(...)
+validateToken(...)
+revokeToken(...)
+updateExpiration(...)
+listActiveTokens(...)
+touchLastUsed(...)
}
class ApiTokenScopeService {
+parseScopes(...)
+authorize(...)
}
class RouteSecurityPolicyRegistry {
+authorizeApiToken(...)
+shouldIgnoreCsrf(...)
}
class ApiTokenRepository
class ApiToken
class SecurityConfig
ApiTokenAuthenticationFilter --> ApiTokenService : "依赖"
ApiTokenAuthenticationFilter --> ApiTokenScopeService : "依赖"
ApiTokenAuthenticationFilter --> ApiTokenRepository : "依赖"
ApiTokenScopeFilter --> ApiTokenScopeService : "依赖"
ApiTokenService --> ApiTokenRepository : "依赖"
ApiTokenScopeService --> RouteSecurityPolicyRegistry : "依赖"
SecurityConfig --> ApiTokenAuthenticationFilter : "装配"
SecurityConfig --> ApiTokenScopeFilter : "装配"
ApiTokenRepository --> ApiToken : "持久化"
```

图表来源
- [ApiTokenAuthenticationFilter.java:36-49](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java#L36-L49)
- [ApiTokenScopeFilter.java:26-33](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeFilter.java#L26-L33)
- [ApiTokenService.java:38-44](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L38-L44)
- [ApiTokenScopeService.java:22-29](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeService.java#L22-L29)
- [RouteSecurityPolicyRegistry.java:15-29](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java#L15-L29)
- [SecurityConfig.java:57-83](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/config/SecurityConfig.java#L57-L83)

章节来源
- [ApiTokenAuthenticationFilter.java:36-49](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java#L36-L49)
- [ApiTokenScopeFilter.java:26-33](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeFilter.java#L26-L33)
- [ApiTokenService.java:38-44](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenService.java#L38-L44)
- [ApiTokenScopeService.java:22-29](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeService.java#L22-L29)
- [RouteSecurityPolicyRegistry.java:15-29](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/policy/RouteSecurityPolicyRegistry.java#L15-L29)
- [SecurityConfig.java:57-83](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/config/SecurityConfig.java#L57-L83)

## 性能与安全考量
- 性能
  - 令牌校验采用哈希索引查询，复杂度O(1)；列表查询按用户与撤销状态排序，建议在数据库层面建立复合索引以优化分页查询。
  - 作用域解析为内存操作，JSON解析与集合去重开销较小；建议控制scope_json长度与作用域数量。
- 安全
  - 令牌仅在创建时明文返回一次，后续仅保存哈希，避免泄露风险。
  - 过滤器链对API路径启用CSRF忽略，减少API令牌场景的CSRF攻击面；浏览器会话仍受CSRF保护。
  - 令牌撤销与过期均在服务端强制执行，防止绕过。

[本节为通用指导，无需列出具体文件来源]

## 故障排查指南
- 创建令牌失败
  - 名称为空或超长：抛出对应业务异常；检查前端输入与服务端校验逻辑。
  - 名称重复（同一用户未撤销）：需先撤销或更换名称。
  - 过期时间非法或早于当前时间：修正时间格式或选择未来时间。
- 认证失败
  - 令牌无效或已撤销/过期：确认令牌是否正确传递与未被撤销。
  - 用户非激活状态：检查用户状态。
- 授权失败
  - 缺少所需作用域：根据错误提示补充scope_json中的必要作用域。
  - 路径不受支持：确认请求路径是否在策略注册表中定义。

章节来源
- [ApiTokenServiceTest.java:40-126](file://server/skillhub-auth/src/test/java/com/iflytek/skillhub/auth/token/ApiTokenServiceTest.java#L40-L126)
- [ApiTokenScopeServiceTest.java:18-121](file://server/skillhub-auth/src/test/java/com/iflytek/skillhub/auth/token/ApiTokenScopeServiceTest.java#L18-L121)
- [ApiTokenAuthenticationFilter.java:57-82](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenAuthenticationFilter.java#L57-L82)
- [ApiTokenScopeFilter.java:57-66](file://server/skillhub-auth/src/main/java/com/iflytek/skillhub/auth/token/ApiTokenScopeFilter.java#L57-L66)

## 结论
SkillHub的API令牌体系以“哈希存储+作用域策略+过滤器链”为核心，实现了高安全性与可扩展的授权控制。通过严格的令牌生命周期管理与细粒度的作用域检查，既能满足自动化工具与CI/CD场景的长期稳定访问，又能确保对敏感资源的最小权限控制。

[本节为总结性内容，无需列出具体文件来源]

## 附录：最佳实践与使用示例

- 令牌生成与轮换
  - 为不同用途设置独立名称，便于审计与撤销；使用轮换接口在设备登录等场景避免命名冲突。
  - 设置合理的过期时间，建议短期令牌配合定期轮换。
- 作用域设计
  - 将作用域按功能域划分（如skill:read、skill:publish、skill:delete、token:manage），在需要时精确授予。
  - 对公共只读接口（如搜索、下载）尽量不强制作用域；对写操作与管理接口严格要求对应作用域。
- 安全配置
  - 在生产环境确保仅通过HTTPS传输令牌；客户端妥善保管原始令牌，服务端仅存储哈希。
  - 使用CSRF忽略策略时，仅对/api/路径生效，避免影响浏览器会话安全。
- 使用示例（步骤说明）
  - 创建令牌：调用令牌创建接口，传入用户ID、名称、作用域JSON与可选过期时间，记录返回的原始令牌。
  - 调用受控API：在请求头中添加Authorization: Bearer <原始令牌>，服务端自动完成认证与作用域检查。
  - 轮换与撤销：在设备重复登录或怀疑泄露时，使用轮换接口撤销旧令牌并发放新令牌；不再使用的令牌及时撤销。

[本节为概念性指导，无需列出具体文件来源]