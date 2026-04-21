# 技能领域（Skill Domain）

<cite>
**本文引用的文件**
- [SkillPublishService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillPublishService.java)
- [SkillVersionStats.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillVersionStats.java)
- [SkillController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillController.java)
- [SkillPublishController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillPublishController.java)
- [SkillLifecycleController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java)
- [SkillLabelController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLabelController.java)
- [SkillRatingController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillRatingController.java)
- [SkillDeleteController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillDeleteController.java)
- [SkillLifecycleDeleteController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleDeleteController.java)
- [SkillSearchDocument.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java)
- [SearchQueryService.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java)
- [SearchVisibilityScope.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java)
- [ObjectStorageService.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectStorageService.java)
- [LocalFileStorageService.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/LocalFileStorageService.java)
- [S3StorageService.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java)
- [SkillRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/repository/SkillRepository.java)
- [SkillVersionRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/repository/SkillVersionRepository.java)
- [SkillFileRepository.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/repository/SkillFileRepository.java)
- [SkillFile.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillFile.java)
- [Skill.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/Skill.java)
- [SkillVersion.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillVersion.java)
- [SkillVisibility.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillVisibility.java)
- [SkillVersionStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillVersionStatus.java)
- [SkillMetadataParser.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/metadata/SkillMetadataParser.java)
- [SkillMetadata.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/metadata/SkillMetadata.java)
- [SkillPackageValidator.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/SkillPackageValidator.java)
- [PrePublishValidator.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/PrePublishValidator.java)
- [SecurityScanService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityScanService.java)
- [SkillPublishedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SkillPublishedEvent.java)
- [SkillRepositoryImpl.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/repository/jpa/SkillRepositoryImpl.java)
- [SkillVersionRepositoryImpl.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/repository/jpa/SkillVersionRepositoryImpl.java)
- [SkillFileRepositoryImpl.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/repository/jpa/SkillFileRepositoryImpl.java)
- [SkillSearchDocument.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java)
- [SearchQueryService.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java)
- [SearchVisibilityScope.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java)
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
本文件面向“技能领域（Skill Domain）”的技术文档，系统化梳理技能实体模型、版本与文件存储、元数据处理、发布流程与预发布校验、包文件策略、可见性与状态管理、生命周期投影、标签系统、下载统计与版本统计、查询服务与可见性检查等关键能力。文档同时总结设计原则、业务规则与扩展机制，帮助开发者与运维人员快速理解并高效使用技能域。

## 项目结构
技能域位于后端模块 skillhub-domain 中，围绕技能聚合根（Skill）、版本（SkillVersion）、文件（SkillFile）以及统计（SkillVersionStats）构建；与应用层控制器（SkillController、SkillPublishController 等）配合，通过存储层（ObjectStorageService 及其本地/S3 实现）持久化文件；与搜索模块（SkillSearchDocument、SearchQueryService、SearchVisibilityScope）协作实现可见性范围内的检索；与安全扫描模块（SecurityScanService）集成以支持预发布扫描。

```mermaid
graph TB
subgraph "应用层"
Ctl["SkillController<br/>SkillPublishController<br/>SkillLifecycleController<br/>SkillLabelController<br/>SkillRatingController"]
end
subgraph "领域服务"
PubSvc["SkillPublishService"]
SecScan["SecurityScanService"]
end
subgraph "领域模型"
Skill["Skill"]
Version["SkillVersion"]
File["SkillFile"]
Stats["SkillVersionStats"]
end
subgraph "仓储层"
RepoSkill["SkillRepository"]
RepoVer["SkillVersionRepository"]
RepoFile["SkillFileRepository"]
end
subgraph "存储层"
ObjStore["ObjectStorageService"]
LocalFS["LocalFileStorageService"]
S3["S3StorageService"]
end
subgraph "搜索层"
Doc["SkillSearchDocument"]
Qry["SearchQueryService"]
Scope["SearchVisibilityScope"]
end
Ctl --> PubSvc
PubSvc --> RepoSkill
PubSvc --> RepoVer
PubSvc --> RepoFile
PubSvc --> ObjStore
ObjStore --> LocalFS
ObjStore --> S3
PubSvc --> SecScan
RepoSkill --> Skill
RepoVer --> Version
RepoFile --> File
RepoVer --> Stats
Ctl --> Doc
Doc --> Qry
Qry --> Scope
```

图表来源
- [SkillPublishService.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillPublishService.java#L1-L200)
- [SkillController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillController.java)
- [SkillPublishController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillPublishController.java)
- [SkillLifecycleController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java)
- [SkillLabelController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLabelController.java)
- [SkillRatingController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillRatingController.java)
- [ObjectStorageService.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectStorageService.java)
- [LocalFileStorageService.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/LocalFileStorageService.java)
- [S3StorageService.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java)
- [SkillSearchDocument.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java)
- [SearchQueryService.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java)
- [SearchVisibilityScope.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java)

章节来源
- [SkillPublishService.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillPublishService.java#L1-L200)
- [SkillVersionStats.java:1-63](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillVersionStats.java#L1-L63)

## 核心组件
- 领域模型
  - Skill：技能主实体，包含命名空间关联、可见性、最新版本指针、显示名、摘要、标签、评分、统计等。
  - SkillVersion：技能版本，包含版本号、状态、发布时间、元数据哈希、文件数量等。
  - SkillFile：版本内文件条目，包含文件名、大小、MIME 类型、内容哈希、对象存储路径等。
  - SkillVersionStats：版本级下载统计，记录下载次数与更新时间。
- 领域服务
  - SkillPublishService：负责从打包条目发布为技能版本，执行包校验、元数据解析、文件存储、评审任务创建、安全扫描触发、生命周期指针更新与事件发布。
- 存储接口
  - ObjectStorageService：统一的对象存储抽象，本地与 S3 实现分别对应 LocalFileStorageService 与 S3StorageService。
- 搜索与可见性
  - SkillSearchDocument、SearchQueryService、SearchVisibilityScope：构建搜索文档、执行查询与按可见性范围过滤。
- 控制器
  - SkillController、SkillPublishController、SkillLifecycleController、SkillLabelController、SkillRatingController、SkillDeleteController、SkillLifecycleDeleteController：对外暴露技能查询、发布、生命周期管理、标签与评分操作、删除等 API。

章节来源
- [Skill.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/Skill.java)
- [SkillVersion.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillVersion.java)
- [SkillFile.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillFile.java)
- [SkillVersionStats.java:1-63](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillVersionStats.java#L1-L63)
- [SkillPublishService.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillPublishService.java#L1-L200)
- [ObjectStorageService.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectStorageService.java)
- [LocalFileStorageService.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/LocalFileStorageService.java)
- [S3StorageService.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java)
- [SkillSearchDocument.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java)
- [SearchQueryService.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java)
- [SearchVisibilityScope.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java)
- [SkillController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillController.java)
- [SkillPublishController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillPublishController.java)
- [SkillLifecycleController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleController.java)
- [SkillLabelController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLabelController.java)
- [SkillRatingController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillRatingController.java)
- [SkillDeleteController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillDeleteController.java)
- [SkillLifecycleDeleteController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleDeleteController.java)

## 架构总览
技能域采用分层架构：应用层控制器负责请求编排与参数校验；领域层由 Skill 聚合根与相关值对象组成，封装业务规则；仓储层提供对 Skill、Version、File 的持久化访问；存储层抽象文件对象的读写；搜索层提供可见性范围内的全文检索；安全扫描在预发布阶段介入。

```mermaid
graph TB
UI["前端/CLI"] --> API["应用层控制器"]
API --> SVC["SkillPublishService"]
SVC --> REPO["仓储层"]
SVC --> STORE["存储层(ObjectStorageService)"]
SVC --> SCAN["SecurityScanService"]
API --> SEARCH["搜索层(SearchQueryService)"]
REPO --> MODEL["领域模型(Skill/Version/File/Stats)"]
```

图表来源
- [SkillPublishService.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillPublishService.java#L1-L200)
- [ObjectStorageService.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectStorageService.java)
- [SearchQueryService.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java)
- [SecurityScanService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityScanService.java)

## 详细组件分析

### 技能实体模型与版本管理
- 聚合根与关联
  - Skill 聚合根包含命名空间、可见性、最新版本指针、显示名、摘要、标签集合、评分与统计字段。
  - SkillVersion 属于 Skill 的子实体，受 Skill 的可见性与生命周期约束。
  - SkillFile 为版本内的不可变文件清单项，用于文件去重与完整性校验。
  - SkillVersionStats 提供版本级下载计数与更新时间戳，便于统计与排序。
- 设计要点
  - 版本状态机：通过 SkillVersionStatus 管理版本生命周期（如 UPLOADED、PENDING_REVIEW、REJECTED、PUBLISHED 等），确保状态转换符合业务规则。
  - 可见性策略：通过 SkillVisibility 控制技能对不同主体的可见范围，影响搜索与消费。
  - 文件去重：基于内容哈希与对象存储路径，避免重复上传与浪费存储。

```mermaid
classDiagram
class Skill {
+id
+namespaceId
+slug
+displayName
+summary
+visibility
+latestVersionId
+labels
+stats
}
class SkillVersion {
+id
+skillId
+version
+status
+publishedAt
+metadataHash
+fileCount
}
class SkillFile {
+id
+versionId
+name
+size
+mimeType
+hash
+objectKey
}
class SkillVersionStats {
+skillVersionId
+skillId
+downloadCount
+updatedAt
}
Skill "1" o-- "many" SkillVersion : "包含"
SkillVersion "1" o-- "many" SkillFile : "包含"
SkillVersion --> SkillVersionStats : "统计"
```

图表来源
- [Skill.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/Skill.java)
- [SkillVersion.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillVersion.java)
- [SkillFile.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillFile.java)
- [SkillVersionStats.java:1-63](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillVersionStats.java#L1-L63)

章节来源
- [Skill.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/Skill.java)
- [SkillVersion.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillVersion.java)
- [SkillFile.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillFile.java)
- [SkillVersionStats.java:1-63](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillVersionStats.java#L1-L63)

### 发布流程与预发布验证
- 流程步骤
  - 解析命名空间与发布者角色，校验成员身份与权限。
  - 包文件校验：使用 SkillPackageValidator 校验必需文件、结构与一致性；使用 PrePublishValidator 执行预发布规则检查。
  - 元数据解析：使用 SkillMetadataParser 解析 SKILL.md 头部元数据，生成 SkillMetadata。
  - 文件存储：计算哈希、生成对象键、调用 ObjectStorageService 写入存储（本地或 S3）。
  - 审核与扫描：非自动发布的版本创建评审任务；若启用安全扫描则触发扫描。
  - 生命周期更新：根据可见性与自动发布策略更新技能最新版本指针与可见性；发布成功后发布领域事件。
  - 结果返回：返回技能标识、slug 与新版本信息。
- 关键点
  - 自动版本号：在特定场景下使用时间格式生成唯一版本号。
  - 重发（Rerelease）：从已发布版本复制文件并重写元数据版本字段，遵循相同的可见性工作流。
  - 并发补偿：提供存储删除补偿服务，保障事务一致性。

```mermaid
sequenceDiagram
participant U as "发布者"
participant C as "SkillPublishController"
participant S as "SkillPublishService"
participant V as "校验器"
participant M as "元数据解析"
participant O as "ObjectStorageService"
participant R as "ReviewTaskRepository"
participant Sc as "SecurityScanService"
participant E as "事件发布"
U->>C : "提交发布请求"
C->>S : "publishFromEntries(...)"
S->>V : "包校验/预发布校验"
V-->>S : "校验结果"
S->>M : "解析元数据"
M-->>S : "SkillMetadata"
S->>O : "存储文件"
O-->>S : "存储结果"
S->>R : "创建评审任务(可选)"
S->>Sc : "触发安全扫描(可选)"
S->>S : "更新技能与版本状态"
S->>E : "发布发布事件(可选)"
S-->>C : "返回发布结果"
C-->>U : "返回技能ID/slug/版本"
```

图表来源
- [SkillPublishService.java:128-428](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillPublishService.java#L128-L428)
- [SkillPublishController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillPublishController.java)
- [SkillPackageValidator.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/SkillPackageValidator.java)
- [PrePublishValidator.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/PrePublishValidator.java)
- [SkillMetadataParser.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/metadata/SkillMetadataParser.java)
- [ObjectStorageService.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectStorageService.java)
- [SecurityScanService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/security/SecurityScanService.java)
- [SkillPublishedEvent.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/event/SkillPublishedEvent.java)

章节来源
- [SkillPublishService.java:128-428](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillPublishService.java#L128-L428)

### 包文件策略与元数据处理
- 包文件策略
  - 必需文件：通常要求存在 SKILL.md 作为元数据载体；其他源码文件与资源文件按目录结构组织。
  - 结构校验：禁止危险路径（如 ../）、非法字符、过大文件等。
  - 哈希与去重：基于内容哈希判断是否需要重新存储，减少冗余。
- 元数据处理
  - 使用 YAML/Markdown Front Matter 解析技能名称、描述、版本等字段，生成 SkillMetadata。
  - 将元数据写入版本记录，用于展示与搜索。

章节来源
- [SkillPackageValidator.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/SkillPackageValidator.java)
- [PrePublishValidator.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/PrePublishValidator.java)
- [SkillMetadataParser.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/metadata/SkillMetadataParser.java)
- [SkillMetadata.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/metadata/SkillMetadata.java)

### 可见性控制、状态管理与生命周期投影
- 可见性控制
  - SkillVisibility 控制技能对 PUBLIC、NAMESPACE_ONLY、PRIVATE 的可见范围。
  - 搜索层通过 SearchVisibilityScope 过滤结果集，确保用户仅能看到其有权限访问的技能。
- 状态管理
  - SkillVersionStatus 表示版本状态流转，发布服务依据可见性与自动发布策略决定目标状态（如 UPLOADED 或 PENDING_REVIEW）。
- 生命周期投影
  - Skill.latestVersionId 作为生命周期指针，指向当前生效版本；当发布新版本时更新该指针。

```mermaid
stateDiagram-v2
[*] --> UPLOADED
UPLOADED --> PENDING_REVIEW : "提交审核"
PENDING_REVIEW --> REJECTED : "审核拒绝"
PENDING_REVIEW --> PUBLISHED : "审核通过"
REJECTED --> UPLOADED : "修改后重新提交"
PUBLISHED --> UPLOADED : "重发/回滚"
```

图表来源
- [SkillVersionStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillVersionStatus.java)
- [SkillVisibility.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillVisibility.java)
- [SearchVisibilityScope.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java)

章节来源
- [SkillVisibility.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillVisibility.java)
- [SkillVersionStatus.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillVersionStatus.java)
- [SearchVisibilityScope.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java)

### 标签系统、下载统计与版本统计
- 标签系统
  - Skill 支持标签集合，控制器提供标签相关 API，便于分类与筛选。
- 下载统计
  - SkillVersionStats 记录每个版本的下载次数与更新时间，可用于排行与运营分析。
- 版本统计
  - 通过版本仓库与统计表进行聚合，支持按技能维度汇总统计信息。

章节来源
- [SkillLabelController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLabelController.java)
- [SkillVersionStats.java:1-63](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/SkillVersionStats.java#L1-L63)

### 查询服务、slug 解析与可见性检查
- 查询服务
  - SkillSearchDocument 构建搜索文档，包含可见性、标签、评分等字段。
  - SearchQueryService 提供查询入口，结合 SearchVisibilityScope 实现可见性过滤。
- Slug 解析
  - 发布服务在创建技能时解析命名空间 slug，确保全局唯一与可发现性。
  - 应用层控制器通过 slug 与版本号解析具体技能与版本，执行查询与消费。

```mermaid
flowchart TD
Start(["开始"]) --> BuildDoc["构建搜索文档"]
BuildDoc --> Index["索引入库"]
Index --> Query["接收查询请求"]
Query --> Filter["按可见性范围过滤"]
Filter --> Sort["排序与分页"]
Sort --> Result["返回结果"]
```

图表来源
- [SkillSearchDocument.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java)
- [SearchQueryService.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java)
- [SearchVisibilityScope.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java)

章节来源
- [SkillSearchDocument.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java)
- [SearchQueryService.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java)
- [SearchVisibilityScope.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java)

### 删除与生命周期删除
- 技能删除：提供删除控制器，执行软/硬删除与清理流程。
- 生命周期删除：针对版本层面的删除或回滚，结合状态机与文件清理策略。

章节来源
- [SkillDeleteController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillDeleteController.java)
- [SkillLifecycleDeleteController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillLifecycleDeleteController.java)

## 依赖关系分析
- 组件耦合
  - SkillPublishService 对仓储、存储、校验器、扫描服务、事件发布器等存在直接依赖，体现高内聚低耦合的设计。
  - 控制器仅依赖服务接口，不直接操作仓储，保持职责清晰。
- 外部依赖
  - 存储层抽象屏蔽本地与 S3 差异，便于扩展与迁移。
  - 搜索层通过可见性范围过滤，确保数据安全与合规。

```mermaid
graph LR
Ctrl["控制器"] --> Svc["SkillPublishService"]
Svc --> Repo["仓储层"]
Svc --> Store["ObjectStorageService"]
Svc --> Scan["SecurityScanService"]
Svc --> Event["事件发布"]
Ctrl --> Search["SearchQueryService"]
Search --> Scope["SearchVisibilityScope"]
```

图表来源
- [SkillPublishService.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillPublishService.java#L1-L200)
- [ObjectStorageService.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectStorageService.java)
- [SearchQueryService.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java)
- [SearchVisibilityScope.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java)

章节来源
- [SkillPublishService.java:1-200](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillPublishService.java#L1-L200)

## 性能考量
- 存储优化
  - 基于内容哈希的去重与增量存储，降低带宽与存储成本。
  - 分块上传与并发写入（在存储实现中可利用）提升大文件上传效率。
- 查询优化
  - 搜索文档预聚合常用字段，减少查询时联表开销。
  - 可见性过滤在索引层完成，避免应用层重复计算。
- 发布吞吐
  - 预发布校验与安全扫描异步化，缩短主流程耗时。
  - 事务边界合理划分，避免长事务阻塞。

## 故障排查指南
- 发布失败
  - 检查包文件校验与预发布校验错误，确认必需文件与结构规范。
  - 查看安全扫描与评审任务状态，确保流程畅通。
- 存储异常
  - 核对对象存储配置与凭证，确认桶权限与网络连通。
  - 检查存储删除补偿日志，定位事务一致性问题。
- 搜索无结果
  - 确认技能可见性与当前用户权限，检查索引重建与可见性范围过滤。
- 版本统计异常
  - 核对 SkillVersionStats 更新逻辑与定时任务，确保计数准确。

章节来源
- [SkillPublishService.java:128-428](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillPublishService.java#L128-L428)
- [ObjectStorageService.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectStorageService.java)
- [SearchQueryService.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java)

## 结论
技能领域通过清晰的聚合模型、严格的发布流程与预发布校验、统一的存储抽象与可见性控制，实现了从包文件到版本、从元数据到搜索的全链路闭环。结合标签、评分、统计与生命周期投影，为技能的发现、使用与治理提供了坚实基础。建议在生产环境中持续完善扫描与审计能力，强化可观测性与自动化运维。

## 附录
- 设计原则
  - 聚合内一致性：Skill 聚合根保证技能与版本、文件的一致性。
  - 开放封闭：通过 SPI（如 ObjectStorageService）扩展存储后端。
  - 可观测性：事件驱动与日志追踪贯穿发布流程。
- 业务规则
  - 版本状态转换必须满足可见性与审核策略。
  - 文件去重与哈希校验是发布质量与成本的关键。
  - 可见性范围严格限制搜索与消费。
- 扩展机制
  - 存储：新增存储实现只需实现 ObjectStorageService 接口。
  - 校验：扩展预发布规则与包文件校验逻辑。
  - 搜索：在 SkillSearchDocument 中增加字段映射，调整索引策略。