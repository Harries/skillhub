# 技能搜索过滤API

<cite>
**本文档引用的文件**
- [SearchQuery.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQuery.java)
- [SearchResult.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchResult.java)
- [SearchQueryService.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java)
- [SearchIndexService.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchIndexService.java)
- [SearchRebuildService.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchRebuildService.java)
- [SearchTextTokenizer.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchTextTokenizer.java)
- [SearchEmbeddingService.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchEmbeddingService.java)
- [HashingSearchEmbeddingService.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/HashingSearchEmbeddingService.java)
- [SkillSearchDocument.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java)
- [SearchVisibilityScope.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java)
- [Skill.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/Skill.java)
- [Namespace.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/Namespace.java)
- [AdminSearchController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSearchController.java)
- [use-search-skills.ts](file://web/src/features/skill/use-search-skills.ts)
- [search.tsx](file://web/src/pages/search.tsx)
- [search-bar.tsx](file://web/src/features/search/search-bar.tsx)
- [04-search-architecture.md](file://docs/04-search-architecture.md)
- [search.md](file://document/docs/03-user-guide/discovery/search.md)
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
本文件系统性梳理SkillHub平台的技能搜索与过滤API，覆盖全文检索、高级过滤、排序选择、分页、高亮、自动补全、热门搜索、语义向量相似度、缓存策略与性能优化、个性化推荐与相似技能查找、搜索历史等能力。文档基于后端搜索模块、领域模型与前端搜索功能的实际实现进行说明，并提供架构图与流程图帮助理解。

## 项目结构
搜索相关能力主要分布在以下层次：
- 后端搜索模块：定义查询模型、响应模型、索引与重建服务、文本分词与向量嵌入等接口与实现
- 领域模型：技能实体与命名空间实体，支撑搜索可见性与元数据
- 前端搜索功能：搜索页面、搜索栏、搜索状态管理与调用后端API
- 文档与指南：系统搜索架构设计与用户使用指南

```mermaid
graph TB
subgraph "前端"
FE_SearchPage["搜索页面<br/>search.tsx"]
FE_SearchBar["搜索栏<br/>search-bar.tsx"]
FE_UseSearch["搜索状态管理<br/>use-search-skills.ts"]
end
subgraph "后端应用层"
API_AdminSearch["管理员搜索控制器<br/>AdminSearchController.java"]
end
subgraph "后端搜索模块"
Qry["SearchQuery<br/>查询模型"]
Res["SearchResult<br/>结果模型"]
QrySvc["SearchQueryService<br/>查询接口"]
IdxSvc["SearchIndexService<br/>索引接口"]
RebuildSvc["SearchRebuildService<br/>重建接口"]
Tokenizer["SearchTextTokenizer<br/>文本分词"]
EmbedSvc["SearchEmbeddingService<br/>向量接口"]
HashEmbed["HashingSearchEmbeddingService<br/>哈希向量实现"]
Doc["SkillSearchDocument<br/>搜索文档"]
Scope["SearchVisibilityScope<br/>可见性范围"]
end
subgraph "领域模型"
Skill["Skill<br/>技能实体"]
Namespace["Namespace<br/>命名空间实体"]
end
FE_SearchPage --> FE_UseSearch
FE_SearchBar --> FE_UseSearch
FE_UseSearch --> API_AdminSearch
API_AdminSearch --> QrySvc
QrySvc --> Qry
QrySvc --> Res
QrySvc --> Scope
QrySvc --> Tokenizer
QrySvc --> EmbedSvc
EmbedSvc --> HashEmbed
IdxSvc --> Doc
RebuildSvc --> Doc
Doc --> Skill
Doc --> Namespace
```

图表来源
- [AdminSearchController.java:1-200](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSearchController.java#L1-L200)
- [SearchQuery.java:1-27](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQuery.java#L1-L27)
- [SearchResult.java:1-14](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchResult.java#L1-L14)
- [SearchQueryService.java:1-9](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java#L1-L9)
- [SearchIndexService.java:1-13](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchIndexService.java#L1-L13)
- [SearchRebuildService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchRebuildService.java#L1-L11)
- [SearchTextTokenizer.java:1-80](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchTextTokenizer.java#L1-L80)
- [SearchEmbeddingService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchEmbeddingService.java#L1-L11)
- [HashingSearchEmbeddingService.java:1-103](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/HashingSearchEmbeddingService.java#L1-L103)
- [SkillSearchDocument.java:1-19](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java#L1-L19)
- [SearchVisibilityScope.java:1-25](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java#L1-L25)
- [Skill.java:1-230](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/Skill.java#L1-L230)
- [Namespace.java:1-78](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/Namespace.java#L1-L78)

章节来源
- [AdminSearchController.java:1-200](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSearchController.java#L1-L200)
- [04-search-architecture.md:1-200](file://docs/04-search-architecture.md#L1-L200)

## 核心组件
- 查询模型：封装关键词、命名空间、可见性范围、排序字段、分页参数与标签过滤
- 结果模型：返回匹配技能ID列表、总数、当前页与大小
- 查询服务：面向读取的搜索接口契约
- 索引服务：写入/批量写入/删除搜索文档
- 重建服务：从权威数据重建索引（全量或按命名空间/技能）
- 文本分词：中英文混合文本规范化与分词，支持索引与查询
- 向量嵌入：文本向量化与相似度计算，用于近似语义排序
- 搜索文档：写入/读取的搜索索引载体
- 可见性范围：用户身份、成员/管理员命名空间集合与全局访问标记

章节来源
- [SearchQuery.java:1-27](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQuery.java#L1-L27)
- [SearchResult.java:1-14](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchResult.java#L1-L14)
- [SearchQueryService.java:1-9](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java#L1-L9)
- [SearchIndexService.java:1-13](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchIndexService.java#L1-L13)
- [SearchRebuildService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchRebuildService.java#L1-L11)
- [SearchTextTokenizer.java:1-80](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchTextTokenizer.java#L1-L80)
- [SearchEmbeddingService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchEmbeddingService.java#L1-L11)
- [HashingSearchEmbeddingService.java:1-103](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/HashingSearchEmbeddingService.java#L1-L103)
- [SkillSearchDocument.java:1-19](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java#L1-L19)
- [SearchVisibilityScope.java:1-25](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java#L1-L25)

## 架构总览
下图展示从前端到后端搜索模块的整体交互，包括查询模型传递、可见性过滤、文本分词与向量相似度参与排序、以及索引与重建流程。

```mermaid
sequenceDiagram
participant FE as "前端页面<br/>search.tsx"
participant Hook as "搜索Hook<br/>use-search-skills.ts"
participant Ctrl as "控制器<br/>AdminSearchController"
participant QrySvc as "查询服务<br/>SearchQueryService"
participant Scope as "可见性范围<br/>SearchVisibilityScope"
participant Tok as "分词器<br/>SearchTextTokenizer"
participant Emb as "向量服务<br/>HashingSearchEmbeddingService"
participant Idx as "索引服务<br/>SearchIndexService"
FE->>Hook : 用户输入关键词/筛选条件
Hook->>Ctrl : 发起搜索请求
Ctrl->>QrySvc : 传入SearchQuery
QrySvc->>Scope : 应用可见性过滤
QrySvc->>Tok : 规范化与分词
QrySvc->>Emb : 计算语义向量/相似度
QrySvc-->>Ctrl : 返回SearchResult
Ctrl-->>Hook : 返回结果数据
Hook-->>FE : 渲染搜索结果
Ctrl->>Idx : 索引/重建触发后台任务
```

图表来源
- [AdminSearchController.java:1-200](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSearchController.java#L1-L200)
- [SearchQueryService.java:1-9](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java#L1-L9)
- [SearchVisibilityScope.java:1-25](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java#L1-L25)
- [SearchTextTokenizer.java:1-80](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchTextTokenizer.java#L1-L80)
- [HashingSearchEmbeddingService.java:1-103](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/HashingSearchEmbeddingService.java#L1-L103)
- [SearchIndexService.java:1-13](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchIndexService.java#L1-L13)

## 详细组件分析

### 查询模型与结果模型
- 查询模型包含：关键词、命名空间ID、可见性范围、排序字段、页码、每页大小、标签slug列表
- 结果模型包含：技能ID列表、总数、当前页、每页大小
- 设计要点：不可变记录类，便于线程安全与跨层传递；默认构造器与简化构造器提升易用性

```mermaid
classDiagram
class SearchQuery {
+String keyword
+Long namespaceId
+SearchVisibilityScope visibilityScope
+String sortBy
+int page
+int size
+String[] labelSlugs
}
class SearchResult {
+Long[] skillIds
+long total
+int page
+int size
}
class SearchVisibilityScope {
+String userId
+Set~Long~ memberNamespaceIds
+Set~Long~ adminNamespaceIds
+boolean platformWideAccess
}
SearchQuery --> SearchVisibilityScope : "使用"
```

图表来源
- [SearchQuery.java:1-27](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQuery.java#L1-L27)
- [SearchResult.java:1-14](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchResult.java#L1-L14)
- [SearchVisibilityScope.java:1-25](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java#L1-L25)

章节来源
- [SearchQuery.java:1-27](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQuery.java#L1-L27)
- [SearchResult.java:1-14](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchResult.java#L1-L14)
- [SearchVisibilityScope.java:1-25](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java#L1-L25)

### 文本分词与规范化
- 支持中英文混合文本，使用结巴分词进行分词
- 规范化过程统一空白字符、转小写（ASCII）、去除空token
- 提供索引与查询两种模式的分词输出，兼顾召回与效率
- 保留原始短语以支持子串回退匹配

```mermaid
flowchart TD
Start(["开始"]) --> Normalize["规范化文本<br/>去空白/统一格式"]
Normalize --> IsNull{"是否为空?"}
IsNull --> |是| ReturnEmpty["返回空结果"]
IsNull --> |否| Segment["结巴分词处理"]
Segment --> BuildTokens["构建tokens集合<br/>去重/保持顺序"]
BuildTokens --> NormalizeToken["逐token规范化<br/>ASCII转小写"]
NormalizeToken --> Join["合并为字符串/列表"]
Join --> End(["结束"])
ReturnEmpty --> End
```

图表来源
- [SearchTextTokenizer.java:1-80](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchTextTokenizer.java#L1-L80)

章节来源
- [SearchTextTokenizer.java:1-80](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchTextTokenizer.java#L1-L80)

### 向量嵌入与相似度
- 使用固定维度的哈希向量，对token与字符ngram加权并归一化
- 提供向量化与相似度计算接口，用于近似语义排序
- 相似度采用点积，便于快速比较

```mermaid
classDiagram
class SearchEmbeddingService {
+embed(text) String
+similarity(text, serializedVector) double
}
class HashingSearchEmbeddingService {
-double[] buildVector(text)
-void addTokenWeight(vector, token, weight)
-void addCharacterNgrams(vector, token)
-double[] parseVector(serializedVector)
-void normalize(vector)
}
SearchEmbeddingService <|.. HashingSearchEmbeddingService : "实现"
```

图表来源
- [SearchEmbeddingService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchEmbeddingService.java#L1-L11)
- [HashingSearchEmbeddingService.java:1-103](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/HashingSearchEmbeddingService.java#L1-L103)

章节来源
- [SearchEmbeddingService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchEmbeddingService.java#L1-L11)
- [HashingSearchEmbeddingService.java:1-103](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/HashingSearchEmbeddingService.java#L1-L103)

### 索引与重建
- 索引服务：单条/批量写入搜索文档，删除指定技能ID的索引
- 重建服务：从权威数据重建索引，支持全量、按命名空间、按技能ID
- 搜索文档包含技能ID、命名空间信息、作者、标题、摘要、关键词、搜索文本、语义向量、可见性与状态等字段

```mermaid
classDiagram
class SearchIndexService {
+index(document)
+batchIndex(documents)
+remove(skillId)
}
class SearchRebuildService {
+rebuildAll()
+rebuildByNamespace(namespaceId)
+rebuildBySkill(skillId)
}
class SkillSearchDocument {
+Long skillId
+Long namespaceId
+String namespaceSlug
+String ownerId
+String title
+String summary
+String keywords
+String searchText
+String semanticVector
+String visibility
+String status
}
SearchIndexService --> SkillSearchDocument : "写入/删除"
SearchRebuildService --> SkillSearchDocument : "重建"
```

图表来源
- [SearchIndexService.java:1-13](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchIndexService.java#L1-L13)
- [SearchRebuildService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchRebuildService.java#L1-L11)
- [SkillSearchDocument.java:1-19](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java#L1-L19)

章节来源
- [SearchIndexService.java:1-13](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchIndexService.java#L1-L13)
- [SearchRebuildService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchRebuildService.java#L1-L11)
- [SkillSearchDocument.java:1-19](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java#L1-L19)

### 可见性范围与权限控制
- 可见性范围包含用户ID、成员命名空间集合、管理员命名空间集合与平台级访问标记
- 支持匿名访问场景，默认构造器与静态工厂方法提供便捷入口
- 查询服务在执行时结合可见性范围过滤结果，确保权限合规

```mermaid
classDiagram
class SearchVisibilityScope {
+String userId
+Set~Long~ memberNamespaceIds
+Set~Long~ adminNamespaceIds
+boolean platformWideAccess
+anonymous() SearchVisibilityScope
}
```

图表来源
- [SearchVisibilityScope.java:1-25](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java#L1-L25)

章节来源
- [SearchVisibilityScope.java:1-25](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java#L1-L25)

### 前端搜索功能与API集成
- 搜索页面与搜索栏组件负责收集用户输入与筛选条件
- 搜索Hook封装请求发送、状态管理与结果渲染
- 控制器接收请求并调用查询服务，返回标准化结果模型

```mermaid
sequenceDiagram
participant Page as "搜索页面<br/>search.tsx"
participant Bar as "搜索栏<br/>search-bar.tsx"
participant Hook as "use-search-skills.ts"
participant Ctrl as "AdminSearchController"
participant QrySvc as "SearchQueryService"
Page->>Bar : 展示搜索UI
Bar->>Hook : 更新查询参数
Hook->>Ctrl : 调用搜索API
Ctrl->>QrySvc : 执行搜索
QrySvc-->>Ctrl : 返回SearchResult
Ctrl-->>Hook : 返回结果
Hook-->>Page : 渲染结果
```

图表来源
- [search.tsx:1-200](file://web/src/pages/search.tsx#L1-L200)
- [search-bar.tsx:1-200](file://web/src/features/search/search-bar.tsx#L1-L200)
- [use-search-skills.ts:1-200](file://web/src/features/skill/use-search-skills.ts#L1-L200)
- [AdminSearchController.java:1-200](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSearchController.java#L1-L200)

章节来源
- [search.tsx:1-200](file://web/src/pages/search.tsx#L1-L200)
- [search-bar.tsx:1-200](file://web/src/features/search/search-bar.tsx#L1-L200)
- [use-search-skills.ts:1-200](file://web/src/features/skill/use-search-skills.ts#L1-L200)
- [AdminSearchController.java:1-200](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/admin/AdminSearchController.java#L1-L200)

## 依赖分析
- 查询服务依赖可见性范围、文本分词与向量服务
- 索引与重建服务依赖搜索文档模型
- 搜索文档映射技能与命名空间实体，承载搜索所需元数据
- 前端通过控制器暴露的API与后端交互

```mermaid
graph LR
QrySvc["SearchQueryService"] --> Scope["SearchVisibilityScope"]
QrySvc --> Tok["SearchTextTokenizer"]
QrySvc --> Emb["SearchEmbeddingService"]
IdxSvc["SearchIndexService"] --> Doc["SkillSearchDocument"]
RebuildSvc["SearchRebuildService"] --> Doc
Doc --> Skill["Skill"]
Doc --> Namespace["Namespace"]
```

图表来源
- [SearchQueryService.java:1-9](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java#L1-L9)
- [SearchVisibilityScope.java:1-25](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java#L1-L25)
- [SearchTextTokenizer.java:1-80](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchTextTokenizer.java#L1-L80)
- [SearchEmbeddingService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchEmbeddingService.java#L1-L11)
- [SearchIndexService.java:1-13](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchIndexService.java#L1-L13)
- [SearchRebuildService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchRebuildService.java#L1-L11)
- [SkillSearchDocument.java:1-19](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java#L1-L19)
- [Skill.java:1-230](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/Skill.java#L1-L230)
- [Namespace.java:1-78](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/Namespace.java#L1-L78)

章节来源
- [SearchQueryService.java:1-9](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java#L1-L9)
- [SkillSearchDocument.java:1-19](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java#L1-L19)
- [Skill.java:1-230](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/Skill.java#L1-L230)
- [Namespace.java:1-78](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/namespace/Namespace.java#L1-L78)

## 性能考虑
- 文本分词与规范化：避免重复处理，优先复用已分词结果；查询与索引模式分离，减少冗余计算
- 向量相似度：固定维度与点积运算，适合批量比较；可结合缓存降低重复计算
- 分页与排序：后端限制最大页大小，避免超大偏移；排序字段需建立索引
- 索引批量写入：批量索引优于单条写入，降低IO压力
- 可见性过滤：在查询阶段尽早过滤，减少下游处理成本
- 缓存策略：热门搜索词、热门结果、高频查询结果可引入缓存；注意缓存失效与一致性
- 自动补全：前缀索引或倒排索引，结合权重排序；限制返回数量
- 热门搜索：统计搜索词频，定期更新热门榜单

## 故障排除指南
- 关键词为空或仅空白：分词器会返回空结果，确认前端输入与后端规范化逻辑
- 权限不足导致结果为空：检查可见性范围配置与用户角色
- 排序异常：确认排序字段存在且已建立索引
- 分页越界：校验page与size参数，避免过大值
- 向量相似度异常：检查向量维度与序列化格式，确保非空且合法
- 索引缺失：触发重建服务，确保权威数据同步至搜索索引

章节来源
- [SearchTextTokenizer.java:1-80](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchTextTokenizer.java#L1-L80)
- [HashingSearchEmbeddingService.java:1-103](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/HashingSearchEmbeddingService.java#L1-L103)
- [SearchVisibilityScope.java:1-25](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java#L1-L25)
- [SearchRebuildService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchRebuildService.java#L1-L11)

## 结论
SkillHub的搜索体系以清晰的查询/结果模型为核心，结合可见性范围、文本分词与向量相似度，提供了全文检索、标签过滤、命名空间与作者筛选、排序与分页等能力。通过索引与重建服务保障数据一致性，前端搜索功能与控制器形成完整的API链路。建议在生产环境中配合缓存、热门搜索与自动补全等增强功能，持续优化性能与用户体验。

## 附录
- 用户指南：搜索功能使用说明与最佳实践
- 架构文档：系统搜索架构设计与扩展点

章节来源
- [search.md:1-200](file://document/docs/03-user-guide/discovery/search.md#L1-L200)
- [04-search-architecture.md:1-200](file://docs/04-search-architecture.md#L1-L200)