# 搜索模块（Search Module）

<cite>
**本文引用的文件**
- [SearchEmbeddingService.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchEmbeddingService.java)
- [HashingSearchEmbeddingService.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/HashingSearchEmbeddingService.java)
- [SearchQueryService.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java)
- [SearchRebuildService.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchRebuildService.java)
- [SkillSearchDocument.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java)
- [SearchQuery.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQuery.java)
- [SearchResult.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchResult.java)
- [SearchTextTokenizer.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchTextTokenizer.java)
- [SearchVisibilityScope.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java)
- [SearchIndexService.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchIndexService.java)
- [SearchIndexEventListener.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/event/SearchIndexEventListener.java)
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
本文件为“搜索模块（Search Module）”的综合技术文档，聚焦以下能力与实现：
- PostgreSQL 全文搜索：文本分词、索引策略与查询优化
- 搜索嵌入（向量）：基于哈希的近似语义向量表示与相似度计算
- 查询服务：查询构建、结果排序与分页
- 重建服务：批量索引重建与按命名空间/技能增量同步
- 可见性范围：权限控制与结果过滤
- 索引事件监听器：领域事件驱动的实时索引更新
- 文本分词器：多语言混合文本规范化与分词
- 技能搜索文档：数据模型与字段映射
- 性能调优与最佳实践

## 项目结构
搜索模块位于后端工程的 skillhub-search 子模块中，采用接口与实现分离的设计，围绕“查询契约、索引契约、文档模型、可见性范围、文本分词、嵌入向量、重建与事件监听”等维度组织。

```mermaid
graph TB
subgraph "搜索模块skillhub-search"
Q["SearchQueryService 接口"]
R["SearchRebuildService 接口"]
E["SearchEmbeddingService 接口"]
H["HashingSearchEmbeddingService 实现"]
I["SearchIndexService 接口"]
D["SkillSearchDocument 数据模型"]
V["SearchVisibilityScope 数据模型"]
T["SearchTextTokenizer 组件"]
G["SearchQuery 请求模型"]
S["SearchResult 响应模型"]
L["SearchIndexEventListener 事件监听器"]
end
Q --> I
Q --> E
Q --> V
Q --> G
Q --> S
R --> I
R --> D
E --> H
I --> D
L --> I
T --> D
```

图表来源
- [SearchQueryService.java:1-9](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java#L1-L9)
- [SearchRebuildService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchRebuildService.java#L1-L11)
- [SearchEmbeddingService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchEmbeddingService.java#L1-L11)
- [HashingSearchEmbeddingService.java:1-103](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/HashingSearchEmbeddingService.java#L1-L103)
- [SearchIndexService.java:1-13](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchIndexService.java#L1-L13)
- [SkillSearchDocument.java:1-19](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java#L1-L19)
- [SearchVisibilityScope.java:1-25](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java#L1-L25)
- [SearchTextTokenizer.java:1-80](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchTextTokenizer.java#L1-L80)
- [SearchQuery.java:1-27](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQuery.java#L1-L27)
- [SearchResult.java:1-14](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchResult.java#L1-L14)
- [SearchIndexEventListener.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/event/SearchIndexEventListener.java)

章节来源
- [SearchQueryService.java:1-9](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java#L1-L9)
- [SearchRebuildService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchRebuildService.java#L1-L11)
- [SearchEmbeddingService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchEmbeddingService.java#L1-L11)
- [HashingSearchEmbeddingService.java:1-103](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/HashingSearchEmbeddingService.java#L1-L103)
- [SearchIndexService.java:1-13](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchIndexService.java#L1-L13)
- [SkillSearchDocument.java:1-19](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java#L1-L19)
- [SearchVisibilityScope.java:1-25](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java#L1-L25)
- [SearchTextTokenizer.java:1-80](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchTextTokenizer.java#L1-L80)
- [SearchQuery.java:1-27](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQuery.java#L1-L27)
- [SearchResult.java:1-14](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchResult.java#L1-L14)
- [SearchIndexEventListener.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/event/SearchIndexEventListener.java)

## 核心组件
- 查询契约与实现
  - SearchQueryService：读侧搜索执行契约，接收 SearchQuery 并返回 SearchResult。
  - SearchQuery：不可变请求模型，包含关键词、命名空间、可见性范围、排序键、分页参数与标签过滤。
  - SearchResult：包含匹配技能 ID 列表、总数、页码与大小。
- 索引契约与文档
  - SearchIndexService：写侧索引维护契约，支持单条/批量索引与删除。
  - SkillSearchDocument：写入/读取搜索子系统的去规范化文档模型，包含技能、命名空间、拥有者、标题、摘要、关键词、检索文本、语义向量、可见性与状态等字段。
- 嵌入与相似度
  - SearchEmbeddingService：嵌入与相似度评估接口；HashingSearchEmbeddingService 提供基于哈希的近似向量表示与余量点积相似度。
- 可见性范围
  - SearchVisibilityScope：封装用户身份、成员命名空间集合、管理员命名空间集合与平台级访问标记，用于结果过滤。
- 文本分词
  - SearchTextTokenizer：对中英混合文本进行规范化与分词，支持索引与查询两种模式，并保留原始短语以支持子串回退匹配。
- 重建与事件
  - SearchRebuildService：从权威域数据重建索引，支持全量、按命名空间、按技能增量重建。
  - SearchIndexEventListener：监听领域事件，触发索引写入或删除，实现近实时索引同步。

章节来源
- [SearchQueryService.java:1-9](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java#L1-L9)
- [SearchQuery.java:1-27](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQuery.java#L1-L27)
- [SearchResult.java:1-14](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchResult.java#L1-L14)
- [SearchIndexService.java:1-13](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchIndexService.java#L1-L13)
- [SkillSearchDocument.java:1-19](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java#L1-L19)
- [SearchEmbeddingService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchEmbeddingService.java#L1-L11)
- [HashingSearchEmbeddingService.java:1-103](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/HashingSearchEmbeddingService.java#L1-L103)
- [SearchVisibilityScope.java:1-25](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java#L1-L25)
- [SearchTextTokenizer.java:1-80](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchTextTokenizer.java#L1-L80)
- [SearchRebuildService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchRebuildService.java#L1-L11)
- [SearchIndexEventListener.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/event/SearchIndexEventListener.java)

## 架构总览
下图展示搜索模块在系统中的角色与交互：前端通过查询服务发起搜索请求；查询服务结合可见性范围、标签过滤与排序策略生成最终结果；同时，重建服务与事件监听器保证索引与域数据一致。

```mermaid
graph TB
FE["前端 UI"] --> API["查询服务 SearchQueryService"]
API --> VIS["可见性范围 SearchVisibilityScope"]
API --> DOC["技能搜索文档 SkillSearchDocument"]
API --> TOK["文本分词器 SearchTextTokenizer"]
API --> EMB["嵌入服务 SearchEmbeddingService"]
API --> RES["结果 SearchResult"]
EVT["领域事件"] --> LSN["索引事件监听器 SearchIndexEventListener"]
LSN --> IDX["索引服务 SearchIndexService"]
REB["重建服务 SearchRebuildService"] --> IDX
IDX --> DOC
```

图表来源
- [SearchQueryService.java:1-9](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java#L1-L9)
- [SearchVisibilityScope.java:1-25](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java#L1-L25)
- [SkillSearchDocument.java:1-19](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java#L1-L19)
- [SearchTextTokenizer.java:1-80](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchTextTokenizer.java#L1-L80)
- [SearchEmbeddingService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchEmbeddingService.java#L1-L11)
- [SearchIndexService.java:1-13](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchIndexService.java#L1-L13)
- [SearchRebuildService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchRebuildService.java#L1-L11)
- [SearchIndexEventListener.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/event/SearchIndexEventListener.java)

## 详细组件分析

### 搜索嵌入（向量搜索）实现与性能优化
- 实现原理
  - 基于词法标记的哈希定位到固定维度向量槽位，累加权重；同时对三字母字符 n-gram 进行加权注入，增强局部字符相似性。
  - 向量经 L2 归一化，相似度使用点积（余量），避免显式余弦距离计算。
  - 文本预处理统一转小写（ASCII 部分），去除多余空白，保留原始短语用于回退匹配。
- 复杂度与优化
  - 嵌入构建：O(n_tokens + n_ngrams)，常数因子受维度与 token 长度分布影响。
  - 相似度计算：O(DIMENSIONS)，适合批量评分场景。
  - 优化建议
    - 维度可配置，平衡精度与内存/CPU；当前实现维度固定。
    - n-gram 权重与 token 权重可调，依据业务召回与精度目标校准。
    - 对长文档可限制最大 token 数或采用滑动窗口采样，降低复杂度。
- 关键路径
  - 嵌入序列化：将归一化后的浮点数组按逗号连接为字符串，便于持久化与比较。
  - 解析与归一化：从字符串解析时同样进行归一化，确保不同来源向量一致性。

```mermaid
classDiagram
class SearchEmbeddingService {
+embed(text) String
+similarity(text, serializedVector) double
}
class HashingSearchEmbeddingService {
-TOKEN_SPLITTER
-DIMENSIONS
-NGRAM_WEIGHT
-buildVector(text) double[]
-addTokenWeight(vector, token, weight) void
-addCharacterNgrams(token) void
-parseVector(serializedVector) double[]
-normalize(vector) void
}
SearchEmbeddingService <|.. HashingSearchEmbeddingService
```

图表来源
- [SearchEmbeddingService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchEmbeddingService.java#L1-L11)
- [HashingSearchEmbeddingService.java:1-103](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/HashingSearchEmbeddingService.java#L1-L103)

章节来源
- [HashingSearchEmbeddingService.java:1-103](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/HashingSearchEmbeddingService.java#L1-L103)
- [SearchEmbeddingService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchEmbeddingService.java#L1-L11)

### 搜索查询服务（Search Query Service）：查询构建、排序与分页
- 查询构建
  - 使用不可变的 SearchQuery 作为请求载体，包含关键词、命名空间、可见性范围、排序键、分页与标签过滤列表。
  - 可见性范围由 SearchVisibilityScope 提供，确保匿名、成员、管理员与平台级访问的差异化过滤。
- 结果排序
  - 排序键由调用方指定，查询服务内部根据排序策略与可选语义分数（如嵌入相似度）进行二次排序。
- 分页处理
  - 返回 SearchResult，包含技能 ID 列表、总数、页码与大小，便于前端渲染与无限滚动。

```mermaid
sequenceDiagram
participant C as "调用方"
participant Q as "SearchQueryService"
participant V as "SearchVisibilityScope"
participant T as "SearchTextTokenizer"
participant E as "SearchEmbeddingService"
participant R as "SearchResult"
C->>Q : "提交 SearchQuery"
Q->>V : "应用可见性过滤"
Q->>T : "分词/规范化"
Q->>E : "计算语义相似度可选"
Q-->>R : "返回 SearchResult"
R-->>C : "包含 skillIds/total/page/size"
```

图表来源
- [SearchQueryService.java:1-9](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java#L1-L9)
- [SearchQuery.java:1-27](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQuery.java#L1-L27)
- [SearchVisibilityScope.java:1-25](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java#L1-L25)
- [SearchTextTokenizer.java:1-80](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchTextTokenizer.java#L1-L80)
- [SearchEmbeddingService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchEmbeddingService.java#L1-L11)
- [SearchResult.java:1-14](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchResult.java#L1-L14)

章节来源
- [SearchQueryService.java:1-9](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java#L1-L9)
- [SearchQuery.java:1-27](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQuery.java#L1-L27)
- [SearchResult.java:1-14](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchResult.java#L1-L14)
- [SearchVisibilityScope.java:1-25](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java#L1-L25)

### 搜索重建服务（Search Rebuild Service）：批量索引与增量同步
- 能力概述
  - 全量重建：从权威域数据重建全部索引。
  - 增量重建：按命名空间或按技能 ID 触发重建，减少对在线服务的影响。
- 与索引服务协作
  - 通过 SearchIndexService 的批量索引接口写入新文档，确保一致性与性能。
- 最佳实践
  - 在低峰时段执行全量重建；对频繁变更的命名空间采用按命名空间增量重建。
  - 结合事件监听器，优先保证实时性与准确性。

```mermaid
flowchart TD
Start(["开始"]) --> Mode{"重建模式"}
Mode --> |全量| LoadAll["加载全部域数据"]
Mode --> |命名空间| LoadNS["按命名空间加载"]
Mode --> |技能| LoadSkill["按技能加载"]
LoadAll --> BuildDocs["构建 SkillSearchDocument 列表"]
LoadNS --> BuildDocs
LoadSkill --> BuildDocs
BuildDocs --> BatchIndex["批量写入索引"]
BatchIndex --> End(["结束"])
```

图表来源
- [SearchRebuildService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchRebuildService.java#L1-L11)
- [SearchIndexService.java:1-13](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchIndexService.java#L1-L13)
- [SkillSearchDocument.java:1-19](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java#L1-L19)

章节来源
- [SearchRebuildService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchRebuildService.java#L1-L11)
- [SearchIndexService.java:1-13](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchIndexService.java#L1-L13)
- [SkillSearchDocument.java:1-19](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java#L1-L19)

### 搜索可见性范围（Search Visibility Scope）：权限控制与结果过滤
- 数据模型
  - 包含用户 ID、成员命名空间集合、管理员命名空间集合与平台级访问标记。
- 过滤策略
  - 匿名用户仅能看到公开可见性范围内的结果。
  - 成员与管理员可见性范围扩展至其所属命名空间，平台级访问可扩大范围。
- 与查询服务集成
  - 查询服务在执行前应用可见性范围，确保返回结果符合当前会话权限。

```mermaid
classDiagram
class SearchVisibilityScope {
+userId String
+memberNamespaceIds Set~Long~
+adminNamespaceIds Set~Long~
+platformWideAccess boolean
+anonymous() SearchVisibilityScope
}
```

图表来源
- [SearchVisibilityScope.java:1-25](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java#L1-L25)

章节来源
- [SearchVisibilityScope.java:1-25](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java#L1-L25)

### 搜索索引事件监听器（Search Index Event Listener）：实时索引更新
- 机制概述
  - 监听领域事件，当技能发布、更新或删除时，自动触发索引写入或删除，保障索引与域数据一致。
- 与索引服务协作
  - 通过 SearchIndexService 的单条/批量接口完成索引维护，支持高吞吐场景。
- 优势
  - 降低重建成本，提升搜索实时性；减少人工干预与运维负担。

```mermaid
sequenceDiagram
participant Domain as "领域事件源"
participant Listener as "SearchIndexEventListener"
participant Index as "SearchIndexService"
Domain->>Listener : "技能状态变更事件"
Listener->>Index : "index/remove 文档"
Index-->>Listener : "确认写入/删除"
```

图表来源
- [SearchIndexEventListener.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/event/SearchIndexEventListener.java)
- [SearchIndexService.java:1-13](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchIndexService.java#L1-L13)

章节来源
- [SearchIndexEventListener.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/event/SearchIndexEventListener.java)
- [SearchIndexService.java:1-13](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchIndexService.java#L1-L13)

### 搜索文本分词器（Search Text Tokenizer）：多语言支持与自定义规则
- 多语言支持
  - 使用中文分词器对中文进行分词，英文与 ASCII 字符保持原样或转换为小写，确保跨语言一致性。
- 自定义规则
  - 支持索引模式与查询模式，分别优化召回与精确性。
  - 保留原始短语，便于子串回退匹配，提升召回覆盖。
- 规范化策略
  - 去除多余空白，统一大小写（ASCII），确保向量化与匹配稳定性。

```mermaid
flowchart TD
In["输入文本"] --> Norm["空白规范化与修剪"]
Norm --> Split["按空格拆分"]
Split --> Seg["中文分词索引/查询模式"]
Seg --> Tok["标准化 tokenASCII 小写"]
Tok --> OutIdx["索引增强：原始短语 + 分词"]
Tok --> OutQry["查询分词：去重有序序列"]
```

图表来源
- [SearchTextTokenizer.java:1-80](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchTextTokenizer.java#L1-L80)

章节来源
- [SearchTextTokenizer.java:1-80](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchTextTokenizer.java#L1-L80)

### 技能搜索文档（Skill Search Document）：数据结构与字段映射
- 字段说明
  - 技能与命名空间标识：用于关联与过滤。
  - 拥有者 ID：用于权限与归属识别。
  - 标题、摘要、关键词：用于全文检索与标签匹配。
  - 检索文本：经分词与增强后的文本，支撑多模态检索。
  - 语义向量：嵌入服务生成的向量字符串，支持语义相似度评分。
  - 可见性与状态：用于可见性过滤与生命周期控制。
- 作用
  - 作为索引与查询的统一数据载体，承载全文与语义信息。

```mermaid
classDiagram
class SkillSearchDocument {
+skillId Long
+namespaceId Long
+namespaceSlug String
+ownerId String
+title String
+summary String
+keywords String
+searchText String
+semanticVector String
+visibility String
+status String
}
```

图表来源
- [SkillSearchDocument.java:1-19](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java#L1-L19)

章节来源
- [SkillSearchDocument.java:1-19](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SkillSearchDocument.java#L1-L19)

## 依赖分析
- 组件内聚与耦合
  - 查询服务依赖可见性范围、文本分词、嵌入服务与索引服务，形成清晰的职责边界。
  - 重建服务与事件监听器均依赖索引服务，确保索引一致性。
- 外部依赖
  - 中文分词依赖第三方分词器；向量归一化与点积计算为本地实现，无外部依赖。
- 循环依赖
  - 当前设计未发现循环依赖，接口与实现分离良好。

```mermaid
graph LR
Q["SearchQueryService"] --> V["SearchVisibilityScope"]
Q --> T["SearchTextTokenizer"]
Q --> E["SearchEmbeddingService"]
Q --> I["SearchIndexService"]
R["SearchRebuildService"] --> I
L["SearchIndexEventListener"] --> I
```

图表来源
- [SearchQueryService.java:1-9](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java#L1-L9)
- [SearchVisibilityScope.java:1-25](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java#L1-L25)
- [SearchTextTokenizer.java:1-80](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchTextTokenizer.java#L1-L80)
- [SearchEmbeddingService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchEmbeddingService.java#L1-L11)
- [SearchIndexService.java:1-13](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchIndexService.java#L1-L13)
- [SearchRebuildService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchRebuildService.java#L1-L11)
- [SearchIndexEventListener.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/event/SearchIndexEventListener.java)

章节来源
- [SearchQueryService.java:1-9](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQueryService.java#L1-L9)
- [SearchIndexService.java:1-13](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchIndexService.java#L1-L13)
- [SearchRebuildService.java:1-11](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchRebuildService.java#L1-L11)
- [SearchIndexEventListener.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/event/SearchIndexEventListener.java)

## 性能考虑
- 向量相似度
  - 使用点积替代余弦距离，减少开销；向量已归一化，相似度范围稳定。
  - 维度与 n-gram 权重可调，建议通过 A/B 测试确定最优参数。
- 分词与检索
  - 中文分词与 ASCII 规范化在索引阶段完成，查询阶段仅做必要处理，降低运行时开销。
  - 子串回退匹配用于召回兜底，建议限制最长匹配长度以控制复杂度。
- 索引与重建
  - 批量索引优于逐条写入；重建在低峰期执行，增量重建按命名空间切分。
  - 事件监听器确保实时性，但需关注事件风暴时的背压与限流。
- 内存与序列化
  - 向量序列化为逗号分隔字符串，注意解析与归一化的幂等性。

## 故障排查指南
- 常见问题
  - 结果为空：检查可见性范围是否过窄、关键词是否被过度规范化、标签过滤是否误设。
  - 相似度异常：确认向量是否正确归一化、维度是否一致、n-gram 权重是否合理。
  - 索引不一致：核对事件监听器是否正常工作、重建任务是否完成、批量写入是否成功。
- 排查步骤
  - 校验 SearchQuery 参数与可见性范围组合。
  - 对比索引文档与期望字段，确认分词与增强流程。
  - 验证嵌入向量序列化与解析链路。
  - 查看重建日志与事件队列状态。

章节来源
- [SearchQuery.java:1-27](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchQuery.java#L1-L27)
- [SearchVisibilityScope.java:1-25](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/SearchVisibilityScope.java#L1-L25)
- [HashingSearchEmbeddingService.java:1-103](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/HashingSearchEmbeddingService.java#L1-L103)
- [SearchIndexEventListener.java](file://server/skillhub-search/src/main/java/com/iflytek/skillhub/search/event/SearchIndexEventListener.java)

## 结论
搜索模块通过“查询契约、索引契约、文档模型、可见性范围、文本分词、嵌入向量、重建与事件监听”的协同，实现了高性能、可扩展且具备实时性的搜索能力。在 PostgreSQL 全文搜索的基础上，结合向量相似度与可见性过滤，满足多语言、多维度的技能发现需求。建议持续通过参数调优与监控指标优化，保障线上稳定性与用户体验。

## 附录
- 最佳实践清单
  - 低峰期执行全量重建，其余时间采用增量重建。
  - 对高频关键词启用子串回退匹配，兼顾召回与性能。
  - 定期评估向量维度与 n-gram 权重，结合业务指标迭代。
  - 监控事件监听器延迟与失败率，及时扩容或限流。
  - 对长文档与超长关键词设置上限，防止资源耗尽。