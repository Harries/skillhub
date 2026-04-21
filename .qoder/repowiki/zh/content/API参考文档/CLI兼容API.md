# CLI兼容API

<cite>
**本文引用的文件**
- [CLI 兼容层](file://document/docs/04-developer/api/cli-compat.md)
- [CLI 兼容层（英文）](file://document/i18n/en/docusaurus-plugin-content-docs/current/04-developer/api/cli-compat.md)
- [认证与授权设计](file://docs/03-authentication-design.md)
- [认证配置](file://document/docs/02-administration/security/authentication.md)
- [认证 API](file://document/docs/04-developer/api/authenticated.md)
- [技能协议](file://document/docs/04-developer/plugins/skill-protocol.md)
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
本文件面向希望使用 CLI 工具与 SkillHub 平台交互的用户与工具开发者，提供与传统 ClawHub CLI 协议兼容的 API 规范与使用指南。内容涵盖：
- 兼容层 API 的端点、请求参数、响应格式与鉴权方式
- CLI 工具的认证流程（OAuth 设备流 + Bearer Token）
- 配置文件与环境变量设置
- 命令与端点的映射关系
- 使用示例、参数说明与输出格式
- 兼容性保证、版本迁移策略与向后兼容性
- 安装配置、环境变量与故障排除

## 项目结构
与 CLI 兼容 API 相关的核心文档位于以下路径：
- 兼容层 API 文档：document/docs/04-developer/api/cli-compat.md
- 英文版兼容层 API 文档：document/i18n/en/docusaurus-plugin-content-docs/current/04-developer/api/cli-compat.md
- 认证与授权设计文档：docs/03-authentication-design.md
- 认证配置文档：document/docs/02-administration/security/authentication.md
- 认证 API 文档：document/docs/04-developer/api/authenticated.md
- 技能协议文档：document/docs/04-developer/plugins/skill-protocol.md

```mermaid
graph TB
subgraph "文档与规范"
A["CLI 兼容层<br/>document/docs/04-developer/api/cli-compat.md"]
B["CLI 兼容层英文<br/>document/i18n/en/.../cli-compat.md"]
C["认证与授权设计<br/>docs/03-authentication-design.md"]
D["认证配置<br/>document/docs/02-administration/security/authentication.md"]
E["认证 API<br/>document/docs/04-developer/api/authenticated.md"]
F["技能协议<br/>document/docs/04-developer/plugins/skill-protocol.md"]
end
A --> C
B --> C
C --> D
C --> E
E --> F
```

图表来源
- [CLI 兼容层](file://document/docs/04-developer/api/cli-compat.md)
- [CLI 兼容层（英文）](file://document/i18n/en/docusaurus-plugin-content-docs/current/04-developer/api/cli-compat.md)
- [认证与授权设计](file://docs/03-authentication-design.md)
- [认证配置](file://document/docs/02-administration/security/authentication.md)
- [认证 API](file://document/docs/04-developer/api/authenticated.md)
- [技能协议](file://document/docs/04-developer/plugins/skill-protocol.md)

章节来源
- [CLI 兼容层](file://document/docs/04-developer/api/cli-compat.md)
- [CLI 兼容层（英文）](file://document/i18n/en/docusaurus-plugin-content-docs/current/04-developer/api/cli-compat.md)
- [认证与授权设计](file://docs/03-authentication-design.md)
- [认证配置](file://document/docs/02-administration/security/authentication.md)
- [认证 API](file://document/docs/04-developer/api/authenticated.md)
- [技能协议](file://document/docs/04-developer/plugins/skill-protocol.md)

## 核心组件
- 兼容层 API：提供与 ClawHub CLI 协议兼容的端点集合，覆盖 whoami、搜索、解析、下载、发布等常用操作。
- 认证与授权：定义了 OAuth2 登录、会话建立、令牌校验、RBAC 授权与 CSRF 防护等机制，CLI 通过 Bearer Token 访问兼容层 API。
- 技能协议：定义技能包的元数据规范与打包结构，用于发布与下载流程。

章节来源
- [CLI 兼容层](file://document/docs/04-developer/api/cli-compat.md)
- [认证与授权设计](file://docs/03-authentication-design.md)
- [技能协议](file://document/docs/04-developer/plugins/skill-protocol.md)

## 架构总览
下图展示了 CLI 工具通过兼容层 API 与 SkillHub 平台交互的整体流程，以及认证与授权的关键节点。

```mermaid
graph TB
CLI["CLI 工具<br/>ClawHub CLI"] --> WK["Well-known 发现<br/>GET /.well-known/clawhub.json"]
WK --> Base["apiBase: /api/v1"]
CLI --> Who["Whoami<br/>GET /api/v1/whoami"]
CLI --> Search["搜索<br/>GET /api/v1/search?q=&page=&limit="]
CLI --> Resolve["解析<br/>GET /api/v1/resolve?slug=&version="]
CLI --> Download["下载<br/>GET /api/v1/download/{slug}/{version}"]
CLI --> Publish["发布<br/>POST /api/v1/publish (multipart/form-data)"]
subgraph "认证与授权"
Auth["OAuth2 登录/会话建立<br/>Session/Token"]
RBAC["RBAC 授权判定<br/>平台角色 + 命名空间角色"]
CSRF["CSRF 防护<br/>/api/v1/** 豁免"]
end
CLI --> Auth
Auth --> RBAC
RBAC --> CSRF
```

图表来源
- [CLI 兼容层](file://document/docs/04-developer/api/cli-compat.md)
- [认证与授权设计](file://docs/03-authentication-design.md)

## 详细组件分析

### 兼容层 API 规范
- Well-known 发现
  - 端点：GET /.well-known/clawhub.json
  - 响应：包含 apiBase 字段，指示 API 基础路径为 /api/v1
- Whoami
  - 端点：GET /api/v1/whoami
  - 鉴权：任意有效 Bearer Token
  - 响应：包含 handle、displayName、role 等用户信息
- 搜索
  - 端点：GET /api/v1/search?q={keyword}&page={page}&limit={limit}
  - 鉴权：可选（匿名仅限 PUBLIC）
  - 响应：results 数组，包含 slug、name、description、author、version、downloadCount、starCount、createdAt、updatedAt 等
- 解析
  - 端点：GET /api/v1/resolve?slug={slug}&version={version}
  - 鉴权：可选（匿名仅限全局 namespace 下的 PUBLIC）
  - 响应：包含 slug、version、downloadUrl
- 下载
  - 端点：GET /api/v1/download/{slug}/{version}
  - 鉴权：可选（匿名仅限全局 namespace 下的 PUBLIC）
- 发布
  - 端点：POST /api/v1/publish
  - 内容类型：multipart/form-data
  - 参数：file（zip 技能包）
  - 鉴权：Bearer Token + skill:publish
  - 响应：包含 slug、version、status

章节来源
- [CLI 兼容层](file://document/docs/04-developer/api/cli-compat.md)
- [CLI 兼容层（英文）](file://document/i18n/en/docusaurus-plugin-content-docs/current/04-developer/api/cli-compat.md)

### CLI 认证流程（OAuth 设备流 + Bearer Token）
- 设备流基线：CLI 发起设备授权，用户在浏览器完成登录与确认，CLI 轮询获取平台签发的凭证，随后以 Bearer Token 访问 API。
- API Token：仍保留，用于自动化脚本、兼容层调用、手工 Token 管理等。存储仅保存 SHA-256 哈希，校验基于 Authorization: Bearer <token>。
- 作用域：skill:read、skill:publish、skill:delete、token:manage（一期为粗粒度动作级别，后续计划细化至命名空间级）。
- 会话与 CSRF：/api/v1/** 与兼容层豁免 CSRF，使用 Bearer Token 无 Cookie。

```mermaid
sequenceDiagram
participant CLI as "CLI 工具"
participant Auth as "认证服务"
participant Browser as "浏览器"
participant API as "兼容层 API"
CLI->>Auth : "请求设备授权"
Auth-->>CLI : "返回 device_code / user_code / 验证地址"
CLI->>Browser : "打开验证地址并登录"
Browser->>Auth : "完成授权确认"
CLI->>Auth : "轮询授权结果"
Auth-->>CLI : "返回访问令牌(Bearer)"
CLI->>API : "携带 Authorization : Bearer 调用 /api/v1/*"
API-->>CLI : "返回业务数据"
```

图表来源
- [认证与授权设计](file://docs/03-authentication-design.md)
- [CLI 兼容层](file://document/docs/04-developer/api/cli-compat.md)

章节来源
- [认证与授权设计](file://docs/03-authentication-design.md)
- [认证配置](file://document/docs/02-administration/security/authentication.md)

### 配置文件与环境变量
- 环境变量
  - CLAWHUB_SITE：SkillHub 实例站点地址
  - CLAWHUB_REGISTRY：技能仓库地址
- CLI 标志：支持在单次命令中通过 --site 与 --registry 指定实例与仓库地址
- 前端一键复制：网页端技能详情页自动显示带正确环境变量的安装命令，可直接复制使用

章节来源
- [CLI 兼容层](file://document/docs/04-developer/api/cli-compat.md)
- [CLI 兼容层（英文）](file://document/i18n/en/docusaurus-plugin-content-docs/current/04-developer/api/cli-compat.md)

### 命令与端点映射关系
- 兼容层坐标映射：SkillHub 坐标与 ClawHub canonical slug 的映射关系，便于现有工具无缝迁移
  - @global/my-skill → my-skill
  - @team-name/my-skill → team-name--my-skill

章节来源
- [CLI 兼容层](file://document/docs/04-developer/api/cli-compat.md)

### 使用示例与参数说明
- 安装与使用
  - 通过环境变量或 CLI 标志指定站点与仓库
  - 使用前端一键复制的命令，直接安装技能
- 搜索与解析
  - 搜索关键词、分页与每页条数参数
  - 解析时提供 slug 与 version，获取 downloadUrl
- 发布
  - 上传 zip 技能包，返回发布的 slug、version 与状态

章节来源
- [CLI 兼容层](file://document/docs/04-developer/api/cli-compat.md)
- [认证 API](file://document/docs/04-developer/api/authenticated.md)

### 输出格式
- JSON 格式：兼容层 API 响应遵循统一 JSON 结构，包含 results、total、page、limit 等字段
- 下载：返回二进制数据（zip 技能包）

章节来源
- [CLI 兼容层](file://document/docs/04-developer/api/cli-compat.md)

### 兼容性保证、版本迁移与向后兼容
- 兼容层 API 与 ClawHub CLI 协议保持兼容，现有工具可无缝迁移
- Well-known 发现提供 apiBase，便于客户端自动发现 API 基础路径
- 坐标映射确保命名空间与技能 slug 的转换一致性

章节来源
- [CLI 兼容层](file://document/docs/04-developer/api/cli-compat.md)

### 技能协议与发布流程
- 技能包结构：包含 SKILL.md 主入口文件及可选的 references、scripts、assets
- 元数据规范：name、description 为必需字段，支持扩展字段
- 文件校验：根目录必须包含 SKILL.md，存在文件类型白名单、单文件与总包大小限制、文件数量限制
- 客户端安装目录：按优先级安装到本地目录

章节来源
- [技能协议](file://document/docs/04-developer/plugins/skill-protocol.md)

## 依赖分析
- 兼容层 API 依赖认证与授权设计中的会话与令牌机制，确保 /api/v1/** 与兼容层的访问安全
- 发布流程依赖技能协议规范，确保技能包符合平台要求
- Well-known 发现为客户端自动发现提供基础路径，减少配置成本

```mermaid
graph TB
CLICompat["兼容层 API<br/>/api/v1/*"] --> AuthDesign["认证与授权设计"]
AuthDesign --> AuthAPI["认证 API<br/>/api/v1/auth/*"]
PublishAPI["发布 API<br/>/api/v1/publish"] --> SkillProtocol["技能协议"]
WellKnown["Well-known 发现<br/>/.well-known/clawhub.json"] --> CLICompat
```

图表来源
- [CLI 兼容层](file://document/docs/04-developer/api/cli-compat.md)
- [认证与授权设计](file://docs/03-authentication-design.md)
- [认证 API](file://document/docs/04-developer/api/authenticated.md)
- [技能协议](file://document/docs/04-developer/plugins/skill-protocol.md)

章节来源
- [CLI 兼容层](file://document/docs/04-developer/api/cli-compat.md)
- [认证与授权设计](file://docs/03-authentication-design.md)
- [认证 API](file://document/docs/04-developer/api/authenticated.md)
- [技能协议](file://document/docs/04-developer/plugins/skill-protocol.md)

## 性能考虑
- 兼容层 API 与认证层均对 /api/v1/** 豁免 CSRF，减少移动端与 CLI 的握手开销
- Well-known 发现与端点响应结构简单，利于快速解析与缓存
- 发布与下载采用二进制传输，建议结合网络状况选择合适的并发与断点续传策略（如客户端自行实现）

## 故障排除指南
- 无法连接实例或仓库
  - 检查 CLAWHUB_SITE 与 CLAWHUB_REGISTRY 环境变量或 CLI 标志
  - 使用前端一键复制命令，确保环境变量正确
- 401 未授权
  - 确认已通过 OAuth 设备流获取有效 Bearer Token
  - 检查令牌作用域是否包含所需的 skill:publish 等
- 403/400 错误
  - 确认令牌启用状态与提供商支持情况
  - 检查是否满足命名空间成员与平台角色要求
- 下载失败
  - 确认技能可见性与版本状态（仅 PUBLIC 且 PUBLISHED 可匿名下载）
  - 检查 slug 与 version 是否正确

章节来源
- [认证与授权设计](file://docs/03-authentication-design.md)
- [CLI 兼容层](file://document/docs/04-developer/api/cli-compat.md)

## 结论
SkillHub 的 CLI 兼容层 API 为现有 ClawHub CLI 工具提供了平滑迁移路径，配合 OAuth 设备流与 Bearer Token 的认证模型，既保证了安全性，又降低了接入成本。通过 Well-known 发现、坐标映射与统一的 JSON 响应格式，CLI 工具可以稳定地完成搜索、解析、下载与发布等核心操作。建议在生产环境中严格遵循令牌作用域与命名空间权限控制，确保最小权限原则与合规性。

## 附录
- 相关文档链接
  - [认证与授权设计](file://docs/03-authentication-design.md)
  - [认证配置](file://document/docs/02-administration/security/authentication.md)
  - [认证 API](file://document/docs/04-developer/api/authenticated.md)
  - [技能协议](file://document/docs/04-developer/plugins/skill-protocol.md)