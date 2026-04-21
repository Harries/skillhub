# 技能管理API

<cite>
**本文引用的文件**
- [SkillController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillController.java)
- [SkillPublishController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillPublishController.java)
- [SkillLifecycleController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java)
- [SkillDeleteController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillDeleteController.java)
- [SkillQueryService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillQueryService.java)
- [SkillDownloadService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillDownloadService.java)
- [SkillPublishService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillPublishService.java)
- [SkillLifecycleAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillLifecycleAppService.java)
- [GovernanceWorkflowAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkflowAppService.java)
- [SkillLabelAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillLabelAppService.java)
- [SkillSearchAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillSearchAppService.java)
- [SkillPackageArchiveExtractor.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/support/SkillPackageArchiveExtractor.java)
- [SkillVisibility.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillVisibility.java)
- [ApiResponseFactory.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java)
- [ApiResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponse.java)
- [SkillDetailResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SkillDetailResponse.java)
- [SkillVersionResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SkillVersionResponse.java)
- [SkillVersionDetailResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SkillVersionDetailResponse.java)
- [SkillFileResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SkillFileResponse.java)
- [ResolveVersionResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ResolveVersionResponse.java)
- [PublishResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/PublishResponse.java)
- [SkillLifecycleMutationResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SkillLifecycleMutationResponse.java)
- [SkillDeleteResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/SkillDeleteResponse.java)
- [SkillSearchController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillSearchController.java)
- [SkillLabelController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLabelController.java)
- [SkillTagController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillTagController.java)
- [SkillRatingController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillRatingController.java)
- [SkillStarController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillStarController.java)
- [SkillReportController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java)
- [BaseApiController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java)
- [GlobalExceptionHandler.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java)
- [ApiAccessDeniedHandler.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/security/ApiAccessDeniedHandler.java)
- [RateLimit.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java)
- [SkillHubMetrics.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java)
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
本文件系统化梳理技能管理API，覆盖技能发布、编辑、删除、版本管理、元数据与文件管理、状态控制、搜索与标签、可见性设置、生命周期流程（草稿、提交审核、发布上线）、分块上传与错误恢复、请求参数、响应格式与权限控制。内容基于后端控制器、领域服务与应用服务的实现进行归纳，并提供可视化图示帮助理解。

## 项目结构
后端采用分层架构：控制器层负责HTTP路由与请求封装；应用服务层编排业务流程；领域服务层执行校验与状态变更；存储与对象服务负责文件持久化与下载交付。

```mermaid
graph TB
subgraph "控制器层"
SC["SkillController"]
SPC["SkillPublishController"]
SLC["SkillLifecycleController"]
SDC["SkillDeleteController"]
SSC["SkillSearchController"]
SLabelC["SkillLabelController"]
STagC["SkillTagController"]
SRatingC["SkillRatingController"]
SStarC["SkillStarController"]
SReportC["SkillReportController"]
end
subgraph "应用服务层"
GWAS["GovernanceWorkflowAppService"]
SLAS["SkillLabelAppService"]
SSAS["SkillSearchAppService"]
SLA["SkillLifecycleAppService"]
end
subgraph "领域服务层"
SQS["SkillQueryService"]
SDS["SkillDownloadService"]
SPS["SkillPublishService"]
end
subgraph "工具与基础设施"
SPAE["SkillPackageArchiveExtractor"]
ARF["ApiResponseFactory"]
BA["BaseApiController"]
GH["GlobalExceptionHandler"]
ADH["ApiAccessDeniedHandler"]
RL["RateLimit"]
SHM["SkillHubMetrics"]
end
SC --> SQS
SC --> SDS
SC --> SLAS
SPC --> SPS
SPC --> SPAE
SLC --> GWAS
SDC --> SLA
SSC --> SSAS
SLabelC --> SLAS
STagC --> SLAS
SRatingC --> SLAS
SStarC --> SLAS
SReportC --> SLAS
SPC --> SHM
SC --> SHM
BA --> ARF
GH --> BA
ADH --> BA
RL --> SC
RL --> SPC
```

图表来源
- [SkillController.java:42-424](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillController.java#L42-L424)
- [SkillPublishController.java:28-91](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillPublishController.java#L28-L91)
- [SkillLifecycleController.java:29-159](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java#L29-L159)
- [SkillDeleteController.java:22-74](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillDeleteController.java#L22-L74)
- [GovernanceWorkflowAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkflowAppService.java)
- [SkillLabelAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillLabelAppService.java)
- [SkillSearchAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillSearchAppService.java)
- [SkillQueryService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillQueryService.java)
- [SkillDownloadService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillDownloadService.java)
- [SkillPublishService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillPublishService.java)
- [SkillPackageArchiveExtractor.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/support/SkillPackageArchiveExtractor.java)
- [BaseApiController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java)
- [ApiResponseFactory.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java)
- [GlobalExceptionHandler.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java)
- [ApiAccessDeniedHandler.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/security/ApiAccessDeniedHandler.java)
- [RateLimit.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java)
- [SkillHubMetrics.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java)

章节来源
- [SkillController.java:42-424](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillController.java#L42-L424)
- [SkillPublishController.java:28-91](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillPublishController.java#L28-L91)
- [SkillLifecycleController.java:29-159](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java#L29-L159)
- [SkillDeleteController.java:22-74](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillDeleteController.java#L22-L74)

## 核心组件
- 技能查询与下载：通过 SkillController 提供详情、版本列表、文件清单、按路径/标签下载、解析版本选择器等能力。
- 技能发布：通过 SkillPublishController 接收压缩包，解包并调用领域服务完成发布。
- 生命周期管理：通过 SkillLifecycleController 支持归档/解档、删除版本、撤回评审、重新发布、提交评审、确认发布。
- 超级管理员删除：通过 SkillDeleteController 提供基于ID或命名空间+slug的硬删除。
- 元数据与标签：通过 SkillLabelAppService、SkillLabelController、SkillTagController 管理标签与可见性。
- 搜索与互动：通过 SkillSearchAppService、SkillSearchController、SkillRatingController、SkillStarController、SkillReportController 提供搜索、评分、收藏、举报等。

章节来源
- [SkillController.java:68-424](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillController.java#L68-L424)
- [SkillPublishController.java:50-91](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillPublishController.java#L50-L91)
- [SkillLifecycleController.java:41-158](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java#L41-L158)
- [SkillDeleteController.java:34-72](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillDeleteController.java#L34-L72)
- [SkillLabelAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillLabelAppService.java)
- [SkillSearchAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillSearchAppService.java)

## 架构总览
下图展示技能发布与下载的关键交互序列，体现从控制器到应用/领域服务再到存储的调用链路。

```mermaid
sequenceDiagram
participant C as "客户端"
participant PC as "SkillPublishController"
participant EX as "SkillPackageArchiveExtractor"
participant PS as "SkillPublishService"
participant QS as "SkillQueryService"
participant DS as "SkillDownloadService"
C->>PC : "POST /{namespace}/publish<br/>multipart(file, visibility, confirmWarnings)"
PC->>EX : "extract(file)"
EX-->>PC : "PackageEntry列表"
PC->>PS : "publishFromEntries(namespace, entries, visibility, roles, confirmWarnings)"
PS-->>PC : "PublishResult(skillId, slug, version)"
PC-->>C : "PublishResponse"
C->>QS : "GET /{namespace}/{slug}"
QS-->>C : "SkillDetailResponse"
C->>DS : "GET /{namespace}/{slug}/download 或 /versions/{version}/download"
DS-->>C : "重定向预签名URL或直接流式返回"
```

图表来源
- [SkillPublishController.java:50-91](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillPublishController.java#L50-L91)
- [SkillPackageArchiveExtractor.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/support/SkillPackageArchiveExtractor.java)
- [SkillPublishService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillPublishService.java)
- [SkillQueryService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillQueryService.java)
- [SkillDownloadService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillDownloadService.java)

## 详细组件分析

### 技能查询与下载 API
- 基础路径：/api/v1/skills 或 /api/web/skills
- 关键端点
  - 获取技能详情：GET /{namespace}/{slug}
  - 列表版本：GET /{namespace}/{slug}/versions?page=&size=
  - 查看指定版本：GET /{namespace}/{slug}/versions/{version}
  - 列出文件：GET /{namespace}/{slug}/versions/{version}/files
  - 按标签列出文件：GET /{namespace}/{slug}/tags/{tagName}/files
  - 下载最新版本：GET /{namespace}/{slug}/download
  - 下载指定版本：GET /{namespace}/{slug}/versions/{version}/download
  - 按标签下载：GET /{namespace}/{slug}/tags/{tagName}/download
  - 解析版本选择器：GET /{namespace}/{slug}/resolve?version=&tag=&hash=

- 请求参数
  - 路径参数：namespace、slug、version、tagName
  - 查询参数：page、size、version、tag、hash、path
  - 认证：需登录（控制器使用 @AuthenticationPrincipal 注入用户上下文）
  - 速率限制：下载接口标注 RateLimit(category="download")

- 响应格式
  - 统一包装：ApiResponse<T>，成功时携带具体响应对象
  - 常见响应类：SkillDetailResponse、SkillVersionResponse、SkillVersionDetailResponse、SkillFileResponse、ResolveVersionResponse、PageResponse

- 权限与可见性
  - 控制器通过 RequestAttribute 注入 userId 与用户在命名空间的角色映射，用于权限判定与可见性过滤
  - 下载前会根据是否支持预签名URL与请求安全策略决定重定向或直连流式返回

- 错误处理
  - 全局异常处理器统一拦截并返回标准错误响应
  - 速率限制触发时返回相应HTTP状态码

章节来源
- [SkillController.java:68-424](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillController.java#L68-L424)
- [SkillQueryService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillQueryService.java)
- [SkillDownloadService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillDownloadService.java)
- [ApiResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponse.java)
- [ApiResponseFactory.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java)
- [RateLimit.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java)
- [GlobalExceptionHandler.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java)

### 技能发布 API
- 基础路径：/api/v1/skills 或 /api/web/skills
- 发布端点：POST /{namespace}/publish
- 请求方式：multipart/form-data
- 必填参数
  - file：技能包（压缩包），由 SkillPackageArchiveExtractor 解析为 PackageEntry 列表
  - visibility：可见性枚举（SkillVisibility），如 PRIVATE、PUBLIC、RESTRICTED
  - confirmWarnings：布尔值，用于确认警告项
- 返回：PublishResponse，包含 skillId、namespace、slug、version、status、fileCount、totalSize
- 速率限制：category="publish"

- 分块上传与进度跟踪
  - 当前实现为单次上传（multipart file），未见分块上传的控制器端点
  - 若需分块上传，可在现有控制器上扩展（例如新增分片接收、合并与校验逻辑），并在领域服务中实现断点续传与错误恢复

- 错误与权限
  - 非法包格式将抛出领域异常并被全局异常处理器捕获
  - 发布流程由领域服务执行校验与状态变更，应用服务仅编排

章节来源
- [SkillPublishController.java:50-91](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillPublishController.java#L50-L91)
- [SkillPackageArchiveExtractor.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/support/SkillPackageArchiveExtractor.java)
- [SkillPublishService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillPublishService.java)
- [SkillVisibility.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillVisibility.java)
- [RateLimit.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java)
- [GlobalExceptionHandler.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java)

### 生命周期管理 API
- 归档：POST /{namespace}/{slug}/archive
- 解档：POST /{namespace}/{slug}/unarchive
- 删除版本：DELETE /{namespace}/{slug}/versions/{version}
- 撤回评审：POST /{namespace}/{slug}/versions/{version}/withdraw-review
- 重新发布：POST /{namespace}/{slug}/versions/{version}/rerelease（请求体包含目标可见性等）
- 提交评审：POST /{namespace}/{slug}/submit-review（请求体包含目标版本与可见性）
- 确认发布：POST /{namespace}/{slug}/confirm-publish（请求体包含目标版本）

- 审计与权限
  - 所有操作均注入 userId 与命名空间角色映射
  - 使用 AuditRequestContext 记录审计上下文
  - 提交评审、确认发布等涉及状态变更的操作由 GovernanceWorkflowAppService 处理

章节来源
- [SkillLifecycleController.java:41-158](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java#L41-L158)
- [GovernanceWorkflowAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/GovernanceWorkflowAppService.java)

### 超级管理员删除 API
- 基础路径：/api/v1/skills
- 按ID删除：DELETE /id/{skillId}
- 按命名空间+slug删除：DELETE /{namespace}/{slug}?ownerId={可选}
- 角色要求：必须具备 SUPER_ADMIN 角色
- 返回：SkillDeleteResponse，包含 skillId、namespace、slug、deleted 标记

章节来源
- [SkillDeleteController.java:34-72](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillDeleteController.java#L34-L72)

### 元数据与标签管理 API
- 标签管理
  - 列出技能标签：通过 SkillLabelAppService 与 SkillLabelController 实现
  - 标签搜索/过滤：结合 SkillSearchController 与 SkillSearchAppService
- 可见性设置
  - 发布时通过 visibility 参数设置（SkillPublishController）
  - 生命周期中通过“重新发布”、“提交评审”等操作调整可见性（SkillLifecycleController）

章节来源
- [SkillLabelAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillLabelAppService.java)
- [SkillLabelController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLabelController.java)
- [SkillTagController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillTagController.java)
- [SkillSearchController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillSearchController.java)
- [SkillSearchAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillSearchAppService.java)

### 技能搜索 API
- 基础路径：/api/v1/skills 或 /api/web/skills
- 端点：GET /{namespace}/{slug}/search（或对应搜索控制器）
- 功能：支持关键词、标签、可见性范围等条件检索
- 结合：与 SkillSearchAppService 协作，返回匹配结果

章节来源
- [SkillSearchController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillSearchController.java)
- [SkillSearchAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/SkillSearchAppService.java)

### 评分、收藏与举报 API
- 评分：POST /{namespace}/{slug}/ratings（请求体包含评分值）
- 收藏：POST /{namespace}/{slug}/stars（添加/取消收藏）
- 举报：POST /{namespace}/{slug}/reports（请求体包含举报原因）
- 以上均由对应控制器与应用服务协作实现

章节来源
- [SkillRatingController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillRatingController.java)
- [SkillStarController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillStarController.java)
- [SkillReportController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java)

## 依赖分析
- 控制器依赖应用服务与领域服务，应用服务再依赖领域服务，形成清晰的分层
- 统一响应包装与异常处理位于基础控制器与全局处理器
- 下载与发布接口分别引入速率限制与指标统计

```mermaid
graph LR
SC["SkillController"] --> SQS["SkillQueryService"]
SC --> SDS["SkillDownloadService"]
SPC["SkillPublishController"] --> SPS["SkillPublishService"]
SPC --> SPAE["SkillPackageArchiveExtractor"]
SLC["SkillLifecycleController"] --> GWAS["GovernanceWorkflowAppService"]
SDC["SkillDeleteController"] --> SLA["SkillLifecycleAppService"]
BA["BaseApiController"] --> ARF["ApiResponseFactory"]
GH["GlobalExceptionHandler"] --> BA
ADH["ApiAccessDeniedHandler"] --> BA
RL["RateLimit"] --> SC
RL --> SPC
SHM["SkillHubMetrics"] --> SPC
SHM --> SC
```

图表来源
- [SkillController.java:42-424](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillController.java#L42-L424)
- [SkillPublishController.java:28-91](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillPublishController.java#L28-L91)
- [SkillLifecycleController.java:29-159](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java#L29-L159)
- [SkillDeleteController.java:22-74](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillDeleteController.java#L22-L74)
- [BaseApiController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java)
- [ApiResponseFactory.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/ApiResponseFactory.java)
- [GlobalExceptionHandler.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java)
- [ApiAccessDeniedHandler.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/security/ApiAccessDeniedHandler.java)
- [RateLimit.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java)
- [SkillHubMetrics.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java)

## 性能考虑
- 下载交付策略
  - 优先尝试预签名URL重定向，减少应用服务器带宽占用
  - 非HTTPS或不支持预签名时，采用流式返回
- 速率限制
  - 下载与发布接口分别设置不同阈值，避免滥用
- 指标统计
  - 对下载交付方式与发布状态进行指标埋点，便于容量规划与问题定位

章节来源
- [SkillController.java:326-415](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillController.java#L326-L415)
- [SkillPublishController.java:50-91](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillPublishController.java#L50-L91)
- [RateLimit.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimit.java)
- [SkillHubMetrics.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/metrics/SkillHubMetrics.java)

## 故障排查指南
- 常见错误类型
  - 领域异常：如包格式非法、权限不足、资源不存在等，由全局异常处理器统一转换为标准错误响应
  - 访问拒绝：鉴权失败或角色不足时，由访问拒绝处理器返回相应错误
- 排查步骤
  - 检查请求头与认证上下文（userId、userNsRoles）
  - 确认可见性与权限范围
  - 查看速率限制与指标日志
  - 核对下载交付策略（预签名URL可用性、请求协议）

章节来源
- [GlobalExceptionHandler.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java)
- [ApiAccessDeniedHandler.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/security/ApiAccessDeniedHandler.java)
- [BaseApiController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/BaseApiController.java)

## 结论
本文档系统化梳理了技能管理API的读写、发布、生命周期、删除、搜索与标签、下载交付等核心能力。当前实现以单次上传为主，若需分块上传与断点续传，可在现有控制器与领域服务基础上扩展。建议在生产环境中结合速率限制、指标监控与完善的错误处理，确保稳定性与可观测性。

## 附录

### API 规范速查

- 技能查询与下载
  - GET /{namespace}/{slug} → 技能详情
  - GET /{namespace}/{slug}/versions → 版本列表
  - GET /{namespace}/{slug}/versions/{version} → 版本详情
  - GET /{namespace}/{slug}/versions/{version}/files → 文件列表
  - GET /{namespace}/{slug}/tags/{tagName}/files → 按标签文件列表
  - GET /{namespace}/{slug}/download → 下载最新
  - GET /{namespace}/{slug}/versions/{version}/download → 下载指定版本
  - GET /{namespace}/{slug}/tags/{tagName}/download → 按标签下载
  - GET /{namespace}/{slug}/resolve → 解析版本选择器

- 技能发布
  - POST /{namespace}/publish → 发布技能包
  - 参数：file、visibility、confirmWarnings

- 生命周期管理
  - POST /{namespace}/{slug}/archive
  - POST /{namespace}/{slug}/unarchive
  - DELETE /{namespace}/{slug}/versions/{version}
  - POST /{namespace}/{slug}/versions/{version}/withdraw-review
  - POST /{namespace}/{slug}/versions/{version}/rerelease
  - POST /{namespace}/{slug}/submit-review
  - POST /{namespace}/{slug}/confirm-publish

- 删除（超级管理员）
  - DELETE /id/{skillId}
  - DELETE /{namespace}/{slug}?ownerId={可选}

- 搜索与标签
  - 搜索：GET /{namespace}/{slug}/search（或对应搜索控制器）
  - 标签：通过 SkillLabelController 与 SkillTagController

- 评分、收藏、举报
  - 评分：POST /{namespace}/{slug}/ratings
  - 收藏：POST /{namespace}/{slug}/stars
  - 举报：POST /{namespace}/{slug}/reports

章节来源
- [SkillController.java:68-424](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillController.java#L68-L424)
- [SkillPublishController.java:50-91](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillPublishController.java#L50-L91)
- [SkillLifecycleController.java:41-158](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java#L41-L158)
- [SkillDeleteController.java:34-72](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillDeleteController.java#L34-L72)
- [SkillSearchController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillSearchController.java)
- [SkillLabelController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLabelController.java)
- [SkillTagController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillTagController.java)
- [SkillRatingController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillRatingController.java)
- [SkillStarController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillStarController.java)
- [SkillReportController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillReportController.java)