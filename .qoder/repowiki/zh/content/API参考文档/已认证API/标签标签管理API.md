# 标签标签管理API

<cite>
**本文档引用的文件**
- [LabelDefinition.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelDefinition.java)
- [LabelDefinitionService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelDefinitionService.java)
- [LabelTranslation.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelTranslation.java)
- [LabelType.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelType.java)
- [LabelPermissionChecker.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelPermissionChecker.java)
- [LabelSlugValidator.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelSlugValidator.java)
- [LabelDefinitionRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelDefinitionRepository.java)
- [LabelTranslationRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelTranslationRepository.java)
- [SkillLabel.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/SkillLabel.java)
- [SkillLabelRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/SkillLabelRepository.java)
- [AdminLabelController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminLabelController.java)
- [LabelAdminAppService.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/LabelAdminAppService.java)
- [AdminLabelCreateRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/AdminLabelCreateRequest.java)
- [AdminLabelUpdateRequest.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/AdminLabelUpdateRequest.java)
- [labels.tsx](file://web/src/pages/admin/labels.tsx)
- [schema.d.ts](file://web/src/api/generated/schema.d.ts)
- [SkillTagController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillTagController.java)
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
本文件系统化梳理标签标签管理API，覆盖技能标签、分类标签、自定义标签的创建、编辑、删除、排序等管理操作；同时说明标签国际化、标签搜索、标签统计等查询功能；并给出标签权限控制、批量操作、标签关联等高级能力的接口规范与实现要点。文档基于后端领域模型与前端页面实现进行归纳，确保技术细节与业务约束清晰可循。

## 项目结构
标签系统由三层构成：
- 前端页面：管理员标签管理界面，负责表单校验、排序拖拽与批量更新。
- 后端控制器：暴露REST API，处理鉴权与请求转发。
- 领域层：封装标签定义、翻译、权限检查、排序更新等核心逻辑。

```mermaid
graph TB
subgraph "前端"
FE_Admin["管理员标签页<br/>labels.tsx"]
end
subgraph "后端"
C_Admin["AdminLabelController<br/>/api/v1/admin/labels"]
S_App["LabelAdminAppService"]
S_Domain["LabelDefinitionService"]
Repo_D["LabelDefinitionRepository"]
Repo_T["LabelTranslationRepository"]
Perm["LabelPermissionChecker"]
Slug["LabelSlugValidator"]
end
FE_Admin --> |HTTP 请求| C_Admin
C_Admin --> S_App
S_App --> S_Domain
S_Domain --> Repo_D
S_Domain --> Repo_T
S_Domain --> Perm
S_Domain --> Slug
```

图表来源
- [AdminLabelController.java:21-75](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminLabelController.java#L21-L75)
- [LabelAdminAppService.java:28-57](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/LabelAdminAppService.java#L28-L57)
- [LabelDefinitionService.java:15-32](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelDefinitionService.java#L15-L32)
- [LabelDefinitionRepository.java:6-20](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelDefinitionRepository.java#L6-L20)
- [LabelTranslationRepository.java:5-12](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelTranslationRepository.java#L5-L12)
- [LabelPermissionChecker.java:9-35](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelPermissionChecker.java#L9-L35)
- [LabelSlugValidator.java:7-39](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelSlugValidator.java#L7-L39)

章节来源
- [AdminLabelController.java:21-75](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminLabelController.java#L21-L75)
- [labels.tsx:118-240](file://web/src/pages/admin/labels.tsx#L118-L240)

## 核心组件
- 标签定义实体：包含标识符、类型、可见性、排序、创建者与时间戳。
- 标签翻译实体：支持多语言显示名，按标签ID分组。
- 标签类型枚举：推荐标签与特权标签两类。
- 权限检查器：区分平台级管理员与命名空间/技能级标签管理权限。
- 模型校验器：对标签slug进行长度、格式与连字符规则校验。
- 仓储接口：提供标签定义与翻译的查询、保存、删除能力。

章节来源
- [LabelDefinition.java:7-103](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelDefinition.java#L7-L103)
- [LabelTranslation.java:7-74](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelTranslation.java#L7-L74)
- [LabelType.java:3-6](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelType.java#L3-L6)
- [LabelPermissionChecker.java:10-35](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelPermissionChecker.java#L10-L35)
- [LabelSlugValidator.java:16-38](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelSlugValidator.java#L16-L38)
- [LabelDefinitionRepository.java:6-20](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelDefinitionRepository.java#L6-L20)
- [LabelTranslationRepository.java:5-12](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelTranslationRepository.java#L5-L12)

## 架构总览
标签管理API采用“控制器-应用服务-领域服务-仓储”的分层设计。管理员通过前端页面发起请求，控制器进行鉴权与参数封装，应用服务协调领域服务与审计日志、RBAC与搜索同步，领域服务执行业务规则（如权限、校验、排序更新）并持久化。

```mermaid
sequenceDiagram
participant FE as "前端页面<br/>labels.tsx"
participant CTRL as "AdminLabelController"
participant APP as "LabelAdminAppService"
participant SVC as "LabelDefinitionService"
participant PERM as "LabelPermissionChecker"
participant REPO_D as "LabelDefinitionRepository"
participant REPO_T as "LabelTranslationRepository"
FE->>CTRL : "POST /api/v1/admin/labels"
CTRL->>APP : "create(request, operatorId, auditCtx)"
APP->>PERM : "canManageDefinitions(platformRoles)"
PERM-->>APP : "true/false"
APP->>SVC : "create(slug, type, visible, sort, translations, operatorId, roles)"
SVC->>REPO_D : "findBySlugIgnoreCase"
SVC->>REPO_D : "save(LabelDefinition)"
SVC->>REPO_T : "deleteAll + saveAll(translations)"
SVC-->>APP : "LabelDefinition"
APP-->>CTRL : "LabelDefinitionResponse"
CTRL-->>FE : "200 OK"
```

图表来源
- [AdminLabelController.java:39-46](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminLabelController.java#L39-L46)
- [LabelAdminAppService.java:49-66](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/LabelAdminAppService.java#L49-L66)
- [LabelDefinitionService.java:55-81](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelDefinitionService.java#L55-L81)
- [LabelPermissionChecker.java:12-14](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelPermissionChecker.java#L12-L14)
- [LabelDefinitionRepository.java:8-9](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelDefinitionRepository.java#L8-L9)
- [LabelTranslationRepository.java:8-11](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelTranslationRepository.java#L8-L11)

## 详细组件分析

### 管理员标签管理API
- 接口路径与权限
  - 列表：GET /api/v1/admin/labels（角色要求：SUPER_ADMIN）
  - 创建：POST /api/v1/admin/labels（角色要求：SUPER_ADMIN）
  - 更新：PUT /api/v1/admin/labels/{slug}（角色要求：SUPER_ADMIN）
  - 删除：DELETE /api/v1/admin/labels/{slug}（角色要求：SUPER_ADMIN）
  - 批量排序：PUT /api/v1/admin/labels/sort-order（角色要求：SUPER_ADMIN）

- 请求与响应
  - 创建请求体：AdminLabelCreateRequest（slug、type、visibleInFilter、sortOrder、translations）
  - 更新请求体：AdminLabelUpdateRequest（type、visibleInFilter、sortOrder、translations）
  - 响应体：LabelDefinitionResponse（包含slug、type、visibleInFilter、sortOrder、translations、createdAt等）
  - 批量排序请求体：LabelSortOrderUpdateRequest（数组，元素含labelId与sortOrder）

- 关键行为
  - 权限控制：仅SUPER_ADMIN可调用；特权标签不可被普通用户修改。
  - 校验规则：slug长度、格式、连字符规则；翻译locale唯一且非空；显示名非空。
  - 国际化：翻译按locale存储，支持多语言显示名。
  - 批量排序：按传入的labelId集合更新对应sortOrder，未提供的标签保持不变。

章节来源
- [AdminLabelController.java:33-74](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminLabelController.java#L33-L74)
- [AdminLabelCreateRequest.java:11-17](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/AdminLabelCreateRequest.java#L11-L17)
- [AdminLabelUpdateRequest.java:9-14](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/AdminLabelUpdateRequest.java#L9-L14)
- [LabelDefinitionService.java:55-130](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelDefinitionService.java#L55-L130)
- [LabelPermissionChecker.java:12-34](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelPermissionChecker.java#L12-L34)
- [LabelSlugValidator.java:25-38](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelSlugValidator.java#L25-L38)
- [schema.d.ts:5361-5412](file://web/src/api/generated/schema.d.ts#L5361-L5412)

### 技能标签API
- 接口路径与权限
  - 列表：GET /api/v1/namespaces/{namespace}/skills/{slug}/tags（需登录）
  - 创建/移动：PUT /api/v1/namespaces/{namespace}/skills/{slug}/tags/{tagName}（需登录）
  - 删除：DELETE /api/v1/namespaces/{namespace}/skills/{slug}/tags/{tagName}（需登录）

- 请求与响应
  - 创建/移动请求体：TagRequest（targetVersion）
  - 响应体：TagResponse（包含tagName、version等）

- 关键行为
  - 权限控制：根据技能所属命名空间的角色与所有者判断是否允许管理标签。
  - 版本绑定：标签操作与技能版本关联，避免跨版本混淆。
  - 业务约束：标签名称与版本组合唯一，非法或越权操作返回错误。

章节来源
- [SkillTagController.java:37-87](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillTagController.java#L37-L87)
- [LabelPermissionChecker.java:16-34](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelPermissionChecker.java#L16-L34)
- [schema.d.ts:4759-4809](file://web/src/api/generated/schema.d.ts#L4759-L4809)

### 数据模型与索引策略
- 实体关系
  - LabelDefinition：标签定义主表，包含slug、type、visibleInFilter、sortOrder等。
  - LabelTranslation：标签翻译表，按label_id分组，locale唯一。
  - SkillLabel：技能-标签关联表，建立技能与标签的多对多关系（通过标签ID）。
  - 索引建议：label_definition.slug（唯一）、label_translation.label_id与locale（联合唯一）、skill_label.skill_id与label_id（联合索引）。

```mermaid
erDiagram
LABEL_DEFINITION {
bigint id PK
varchar slug UK
varchar type
boolean visible_in_filter
int sort_order
varchar created_by
timestamp created_at
timestamp updated_at
}
LABEL_TRANSLATION {
bigint id PK
bigint label_id FK
varchar locale
varchar display_name
timestamp created_at
timestamp updated_at
}
SKILL_LABEL {
bigint id PK
bigint skill_id
bigint label_id
varchar created_by
timestamp created_at
}
LABEL_DEFINITION ||--o{ LABEL_TRANSLATION : "拥有"
LABEL_DEFINITION ||--o{ SKILL_LABEL : "被使用"
```

图表来源
- [LabelDefinition.java:11-35](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelDefinition.java#L11-L35)
- [LabelTranslation.java:11-28](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelTranslation.java#L11-L28)
- [SkillLabel.java:11-26](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/SkillLabel.java#L11-L26)

章节来源
- [LabelDefinition.java:7-103](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelDefinition.java#L7-L103)
- [LabelTranslation.java:7-74](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelTranslation.java#L7-L74)
- [SkillLabel.java:7-60](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/SkillLabel.java#L7-L60)

### 权限控制与批量操作
- 权限模型
  - 平台级：SUPER_ADMIN可管理标签定义、批量排序与删除。
  - 命名空间级：非特权标签可由技能所有者、命名空间管理员/拥有者管理。
  - 特权标签：仅平台管理员可变更，普通用户不可见或不可改。
- 批量操作
  - 批量排序：传入labelId与sortOrder列表，服务端按id匹配并更新。
  - 批量删除：控制器直接调用应用服务删除，失败时抛出异常。

章节来源
- [LabelPermissionChecker.java:12-34](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelPermissionChecker.java#L12-L34)
- [LabelDefinitionService.java:112-130](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelDefinitionService.java#L112-L130)
- [AdminLabelController.java:58-74](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminLabelController.java#L58-L74)

### 国际化与搜索
- 国际化
  - 标签定义支持多语言显示名，locale标准化为xx-yy格式，重复locale不允许。
  - 前端在提交前对locale与显示名做trim与去重处理。
- 搜索
  - 标签过滤：可通过visibleInFilter筛选可见标签，按sortOrder与slug排序。
  - 技能搜索：搜索服务支持按标签slug过滤结果集，结合全文检索提升召回质量。

章节来源
- [LabelDefinitionService.java:132-142](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelDefinitionService.java#L132-L142)
- [LabelDefinitionRepository.java:12-14](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelDefinitionRepository.java#L12-L14)
- [labels.tsx:60-72](file://web/src/pages/admin/labels.tsx#L60-L72)

## 依赖关系分析
- 控制器依赖应用服务，应用服务依赖领域服务与RBAC、审计、搜索同步服务。
- 领域服务依赖仓储接口与权限检查器、slug校验器。
- 前端依赖生成的OpenAPI类型与hooks，实现表单校验、排序拖拽与批量更新。

```mermaid
classDiagram
class AdminLabelController {
+listLabels()
+createLabel()
+updateLabel()
+deleteLabel()
+updateSortOrder()
}
class LabelAdminAppService {
+listAll()
+create()
+update()
+delete()
+updateSortOrder()
}
class LabelDefinitionService {
+listAll()
+create()
+update()
+delete()
+updateSortOrders()
+listTranslations()
}
class LabelPermissionChecker {
+canManageDefinitions()
+canManageSkillLabel()
}
class LabelSlugValidator {
+normalize()
+validate()
}
AdminLabelController --> LabelAdminAppService : "调用"
LabelAdminAppService --> LabelDefinitionService : "调用"
LabelDefinitionService --> LabelPermissionChecker : "检查权限"
LabelDefinitionService --> LabelSlugValidator : "校验slug"
```

图表来源
- [AdminLabelController.java:21-75](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminLabelController.java#L21-L75)
- [LabelAdminAppService.java:28-57](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/LabelAdminAppService.java#L28-L57)
- [LabelDefinitionService.java:15-32](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelDefinitionService.java#L15-L32)
- [LabelPermissionChecker.java:10-35](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelPermissionChecker.java#L10-L35)
- [LabelSlugValidator.java:16-38](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelSlugValidator.java#L16-L38)

章节来源
- [AdminLabelController.java:21-75](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminLabelController.java#L21-L75)
- [LabelAdminAppService.java:28-57](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/service/LabelAdminAppService.java#L28-L57)
- [LabelDefinitionService.java:15-32](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelDefinitionService.java#L15-L32)

## 性能考虑
- 查询排序
  - 标签列表默认按sortOrder与id升序，减少前端二次排序成本。
  - 可扩展按可见性与类型过滤，降低渲染与交互开销。
- 批量更新
  - 批量排序通过一次性加载所需标签并批量保存，避免多次往返。
- 翻译同步
  - 创建/更新标签时替换翻译，先删除再插入，保证locale唯一性。
- 前端交互
  - 排序拖拽在本地计算新顺序，减少网络请求次数；成功后再批量提交。

章节来源
- [LabelDefinitionService.java:34-47](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelDefinitionService.java#L34-L47)
- [LabelDefinitionService.java:112-130](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelDefinitionService.java#L112-L130)
- [labels.tsx:108-116](file://web/src/pages/admin/labels.tsx#L108-L116)
- [labels.tsx:230-240](file://web/src/pages/admin/labels.tsx#L230-L240)

## 故障排查指南
- 常见错误与定位
  - 标签不存在：更新/删除时按slug查找失败。
  - 权限不足：非SUPER_ADMIN尝试管理标签定义。
  - slug冲突：重复slug或违反格式/长度规则。
  - 翻译locale冲突：同一标签下locale重复。
  - 排序列表为空：批量排序请求体为空。
- 定位方法
  - 查看控制器与应用服务的异常映射与领域异常类型。
  - 核对前端表单校验与后端校验规则的一致性。
  - 检查数据库约束与唯一索引是否触发。

章节来源
- [LabelDefinitionService.java:55-109](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelDefinitionService.java#L55-L109)
- [LabelSlugValidator.java:25-38](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/label/LabelSlugValidator.java#L25-L38)
- [labels.tsx:74-106](file://web/src/pages/admin/labels.tsx#L74-L106)

## 结论
标签标签管理API以清晰的分层架构与严格的权限控制保障了平台级与命名空间级标签管理的安全与一致性。通过slug校验、翻译唯一性与批量排序等机制，既满足运营需求又兼顾性能与可维护性。建议在生产环境启用必要的索引与缓存策略，并持续完善审计与监控体系。

## 附录

### API一览（管理员标签）
- GET /api/v1/admin/labels
  - 权限：SUPER_ADMIN
  - 响应：LabelDefinitionResponse数组
- POST /api/v1/admin/labels
  - 权限：SUPER_ADMIN
  - 请求体：AdminLabelCreateRequest
  - 响应：LabelDefinitionResponse
- PUT /api/v1/admin/labels/{slug}
  - 权限：SUPER_ADMIN
  - 请求体：AdminLabelUpdateRequest
  - 响应：LabelDefinitionResponse
- DELETE /api/v1/admin/labels/{slug}
  - 权限：SUPER_ADMIN
  - 响应：MessageResponse
- PUT /api/v1/admin/labels/sort-order
  - 权限：SUPER_ADMIN
  - 请求体：LabelSortOrderUpdateRequest[]
  - 响应：LabelDefinitionResponse[]

章节来源
- [AdminLabelController.java:33-74](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminLabelController.java#L33-L74)
- [schema.d.ts:5361-5412](file://web/src/api/generated/schema.d.ts#L5361-L5412)

### API一览（技能标签）
- GET /api/v1/namespaces/{namespace}/skills/{slug}/tags
  - 权限：已登录用户
  - 响应：TagResponse数组
- PUT /api/v1/namespaces/{namespace}/skills/{slug}/tags/{tagName}
  - 权限：具备命名空间/技能管理权限
  - 请求体：TagRequest
  - 响应：TagResponse
- DELETE /api/v1/namespaces/{namespace}/skills/{slug}/tags/{tagName}
  - 权限：具备命名空间/技能管理权限
  - 响应：MessageResponse

章节来源
- [SkillTagController.java:37-87](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillTagController.java#L37-L87)
- [schema.d.ts:4759-4809](file://web/src/api/generated/schema.d.ts#L4759-L4809)