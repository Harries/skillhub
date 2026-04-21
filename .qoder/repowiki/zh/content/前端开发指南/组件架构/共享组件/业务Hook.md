# 业务Hook

<cite>
**本文引用的文件**
- [label-query.ts](file://web/src/shared/hooks/label-query.ts)
- [query-keys.ts](file://web/src/shared/hooks/query-keys.ts)
- [skill-query-helpers.ts](file://web/src/shared/hooks/skill-query-helpers.ts)
- [use-debounce.ts](file://web/src/shared/hooks/use-debounce.ts)
- [use-in-view.ts](file://web/src/shared/hooks/use-in-view.ts)
- [use-label-queries.ts](file://web/src/shared/hooks/use-label-queries.ts)
- [use-namespace-queries.ts](file://web/src/shared/hooks/use-namespace-queries.ts)
- [use-skill-queries.ts](file://web/src/shared/hooks/use-skill-queries.ts)
- [use-user-queries.ts](file://web/src/shared/hooks/use-user-queries.ts)
- [label-query.test.ts](file://web/src/shared/hooks/label-query.test.ts)
- [query-keys.test.ts](file://web/src/shared/hooks/query-keys.test.ts)
- [skill-query-helpers.test.ts](file://web/src/shared/hooks/skill-query-helpers.test.ts)
- [use-debounce.test.ts](file://web/src/shared/hooks/use-debounce.test.ts)
- [use-in-view.test.ts](file://web/src/shared/hooks/use-in-view.test.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件系统性梳理 SkillHub 前端“业务Hook”体系，覆盖标签查询Hook、查询键管理、技能查询助手、防抖Hook、视口检测Hook、命名空间查询Hook、用户查询Hook等。文档从设计模式与实现原理出发，逐项说明参数配置、返回值结构、状态管理与副作用处理，并给出使用场景、性能优化建议、错误处理策略、Hook组合最佳实践以及自定义Hook开发指南。

## 项目结构
业务Hook集中于 web/src/shared/hooks 目录，围绕 TanStack React Query 的 useQuery/useMutation/useQueryClient 组织，辅以查询键生成器与搜索参数构建工具，形成统一的缓存键规范与请求构造策略。

```mermaid
graph TB
subgraph "Hooks 层"
QK["查询键生成<br/>query-keys.ts"]
SQH["技能查询助手<br/>skill-query-helpers.ts"]
LQF["标签查询容错<br/>label-query.ts"]
UDB["防抖Hook<br/>use-debounce.ts"]
UIV["视口检测Hook<br/>use-in-view.ts"]
ULQ["标签查询集合<br/>use-label-queries.ts"]
USK["技能查询集合<br/>use-skill-queries.ts"]
UN["命名空间查询集合<br/>use-namespace-queries.ts"]
UU["用户查询集合<br/>use-user-queries.ts"]
end
QK --> ULQ
QK --> USK
SQH --> USK
LQF --> ULQ
UDB --> USK
UIV --> USK
ULQ --> |"useQuery/useMutation"| API["API 客户端"]
USK --> |"useQuery/useMutation"| API
UN --> |"useQuery/useMutation"| API
UU --> |"useQuery/useMutation"| API
```

图表来源
- [query-keys.ts:1-22](file://web/src/shared/hooks/query-keys.ts#L1-L22)
- [skill-query-helpers.ts:1-41](file://web/src/shared/hooks/skill-query-helpers.ts#L1-L41)
- [label-query.ts:1-6](file://web/src/shared/hooks/label-query.ts#L1-L6)
- [use-debounce.ts:1-13](file://web/src/shared/hooks/use-debounce.ts#L1-L13)
- [use-in-view.ts:1-32](file://web/src/shared/hooks/use-in-view.ts#L1-L32)
- [use-label-queries.ts:1-77](file://web/src/shared/hooks/use-label-queries.ts#L1-L77)
- [use-skill-queries.ts:1-257](file://web/src/shared/hooks/use-skill-queries.ts#L1-L257)
- [use-namespace-queries.ts:1-174](file://web/src/shared/hooks/use-namespace-queries.ts#L1-L174)
- [use-user-queries.ts:1-61](file://web/src/shared/hooks/use-user-queries.ts#L1-L61)

章节来源
- [query-keys.ts:1-22](file://web/src/shared/hooks/query-keys.ts#L1-L22)
- [skill-query-helpers.ts:1-41](file://web/src/shared/hooks/skill-query-helpers.ts#L1-L41)
- [use-label-queries.ts:1-77](file://web/src/shared/hooks/use-label-queries.ts#L1-L77)
- [use-skill-queries.ts:1-257](file://web/src/shared/hooks/use-skill-queries.ts#L1-L257)
- [use-namespace-queries.ts:1-174](file://web/src/shared/hooks/use-namespace-queries.ts#L1-L174)
- [use-user-queries.ts:1-61](file://web/src/shared/hooks/use-user-queries.ts#L1-L61)

## 核心组件
- 查询键管理：统一生成缓存键，确保跨语言与实体维度的键稳定一致，便于精确失效与复用。
- 技能查询助手：标准化搜索URL构建，规范化查询参数，避免重复请求与无效参数。
- 标签查询容错：针对API异常进行降级判断，保障在特定错误下仍可返回可用数据或空列表。
- 防抖Hook：对输入变化进行节流，降低频繁请求压力。
- 视口检测Hook：基于 IntersectionObserver 判断元素是否进入视口，支持懒加载与按需触发。
- 标签查询集合：封装可见标签、技能标签、管理员标签定义的查询与增删标签的变更操作。
- 技能查询集合：封装技能搜索、详情、版本、文件、发布、归档/还原、删除、撤回评审、重新发布等生命周期操作。
- 命名空间查询集合：封装我的命名空间、成员管理、成员候选搜索、冻结/解冻、归档/恢复等。
- 用户查询集合：封装我的技能、星标、分页星标、推广提交等。

章节来源
- [query-keys.ts:1-22](file://web/src/shared/hooks/query-keys.ts#L1-L22)
- [skill-query-helpers.ts:1-41](file://web/src/shared/hooks/skill-query-helpers.ts#L1-L41)
- [label-query.ts:1-6](file://web/src/shared/hooks/label-query.ts#L1-L6)
- [use-debounce.ts:1-13](file://web/src/shared/hooks/use-debounce.ts#L1-L13)
- [use-in-view.ts:1-32](file://web/src/shared/hooks/use-in-view.ts#L1-L32)
- [use-label-queries.ts:1-77](file://web/src/shared/hooks/use-label-queries.ts#L1-L77)
- [use-skill-queries.ts:1-257](file://web/src/shared/hooks/use-skill-queries.ts#L1-L257)
- [use-namespace-queries.ts:1-174](file://web/src/shared/hooks/use-namespace-queries.ts#L1-L174)
- [use-user-queries.ts:1-61](file://web/src/shared/hooks/use-user-queries.ts#L1-L61)

## 架构总览
业务Hook围绕 TanStack React Query 的查询/变更模型组织，通过统一的查询键与请求构建工具，实现：
- 缓存键一致性：确保相同参数组合命中同一缓存条目，减少重复网络请求。
- 精准失效：变更操作后仅失效相关键，避免全量重拉。
- 参数规范化：统一处理查询字符串、命名空间前缀清理、分页参数等。
- 错误降级：对特定API错误进行容错处理，提升健壮性。

```mermaid
sequenceDiagram
participant UI as "UI 组件"
participant Hook as "业务Hook"
participant RC as "React Query 客户端"
participant API as "API 客户端"
participant Cache as "本地缓存"
UI->>Hook : 调用查询/变更 Hook
Hook->>RC : useQuery/useMutation
alt 首次请求或缓存过期
RC->>API : 发起网络请求
API-->>RC : 返回数据
RC->>Cache : 写入/更新缓存
else 命中缓存
RC->>Cache : 读取缓存
end
RC-->>Hook : 返回查询结果/变更结果
Hook-->>UI : 渲染数据/触发刷新
```

图表来源
- [use-label-queries.ts:26-77](file://web/src/shared/hooks/use-label-queries.ts#L26-L77)
- [use-skill-queries.ts:55-257](file://web/src/shared/hooks/use-skill-queries.ts#L55-L257)
- [use-namespace-queries.ts:46-174](file://web/src/shared/hooks/use-namespace-queries.ts#L46-L174)
- [use-user-queries.ts:26-61](file://web/src/shared/hooks/use-user-queries.ts#L26-L61)

## 详细组件分析

### 标签查询Hook（use-label-queries）
- 设计模式：查询/变更分离，使用 useQuery 获取标签数据，使用 useMutation 执行标签附加/移除，并在成功后失效相关查询键。
- 关键点
  - 可见标签查询：受 enabled 控制，支持国际化键拼接。
  - 技能标签查询：按 namespace/slug 过滤，自动校验参数有效性。
  - 管理员标签定义：用于后台管理界面。
  - 附件/移除标签：成功回调中失效技能详情、技能标签、技能主列表等键，保证UI一致性。
- 参数配置
  - enabled：控制查询是否启用。
  - namespace/slug：技能标识，影响查询键与失效范围。
- 返回值结构
  - 查询：Promise 包装的数组或对象，具体类型由API定义。
  - 变更：返回变更结果或void，配合失效策略触发重拉。
- 状态管理与副作用
  - 使用 useQueryClient 在变更成功后进行精准失效，避免全量刷新。
- 使用场景
  - 技能详情页展示标签、标签筛选、后台标签管理。
- 性能优化
  - 合理设置 enabled，避免无意义请求。
  - 对频繁交互场景结合防抖Hook使用。
- 错误处理
  - 提供容错函数判断是否应降级为空列表，增强稳定性。

```mermaid
sequenceDiagram
participant UI as "技能详情页"
participant ULQ as "use-label-queries"
participant RC as "React Query"
participant API as "标签API"
participant QC as "QueryClient"
UI->>ULQ : useSkillLabels(namespace, slug)
ULQ->>RC : useQuery(查询键=技能标签)
RC->>API : GET /labels/skill/{ns}/{slug}
API-->>RC : 标签列表
RC-->>UI : 渲染标签
UI->>ULQ : useAttachSkillLabel()/useDetachSkillLabel()
ULQ->>QC : mutationFn(附加/移除)
QC->>API : POST/DELETE
API-->>QC : 成功
QC->>QC : 失效技能详情/标签/技能列表
QC-->>UI : 自动刷新
```

图表来源
- [use-label-queries.ts:26-77](file://web/src/shared/hooks/use-label-queries.ts#L26-L77)
- [query-keys.ts:15-17](file://web/src/shared/hooks/query-keys.ts#L15-L17)

章节来源
- [use-label-queries.ts:1-77](file://web/src/shared/hooks/use-label-queries.ts#L1-L77)
- [query-keys.ts:11-17](file://web/src/shared/hooks/query-keys.ts#L11-L17)
- [label-query.ts:3-6](file://web/src/shared/hooks/label-query.ts#L3-L6)

### 查询键管理（query-keys）
- 设计模式：集中式键生成，统一缓存键格式，包含实体类型、业务维度与语言键。
- 关键点
  - 国际化键：从 i18n 配置中获取当前语言，作为键的一部分，避免缓存污染。
  - 技能详情键：包含 namespace、slug、语言，确保多语言切换时键不同。
  - 标签键族：可见标签、技能标签、管理员标签分别对应不同键。
- 参数配置
  - getI18nCacheKey：无参，返回当前语言。
  - getSkillDetailQueryKey/getVisibleLabelsQueryKey/getSkillLabelsQueryKey/getAdminLabelDefinitionsQueryKey：按需传入必要参数。
- 返回值结构
  - 返回不可变元组，作为 React Query 的 queryKey。
- 使用场景
  - 所有查询/变更Hook的键生成基础。

```mermaid
flowchart TD
Start(["开始"]) --> Lang["获取当前语言键"]
Lang --> SKD["生成技能详情键<br/>['skills', ns, slug, lang]"]
Lang --> VL["生成可见标签键<br/>['labels', 'visible', lang]"]
Lang --> SL["生成技能标签键<br/>['labels', 'skill', ns, slug, lang]"]
Lang --> AL["生成管理员标签键<br/>['labels', 'admin', lang]"]
SKD --> End(["结束"])
VL --> End
SL --> End
AL --> End
```

图表来源
- [query-keys.ts:3-21](file://web/src/shared/hooks/query-keys.ts#L3-L21)

章节来源
- [query-keys.ts:1-22](file://web/src/shared/hooks/query-keys.ts#L1-L22)
- [query-keys.test.ts:18-49](file://web/src/shared/hooks/query-keys.test.ts#L18-L49)

### 技能查询助手（skill-query-helpers）
- 设计模式：纯函数式参数规范化与URL构建，避免重复逻辑。
- 关键点
  - buildSkillSearchUrl：标准化查询词、清理命名空间前缀、拼接分页与排序参数。
  - shouldEnableNamespaceMemberCandidates：约束成员候选查询的启用条件（slug存在且搜索文本至少两个非空白字符）。
- 参数配置
  - SearchParams：q、namespace、label、sort、page、size。
  - slug、search：成员候选查询的上下文参数。
- 返回值结构
  - URL 字符串，指向 /api/web/skills。
- 使用场景
  - 搜索页面、技能卡片列表、成员候选搜索等。

```mermaid
flowchart TD
A["接收 SearchParams"] --> NQ["规范化查询词"]
NQ --> NS["清理命名空间前缀"]
NS --> APP["拼接查询参数"]
APP --> QS{"是否存在参数"}
QS -- 是 --> OUT["返回带查询串的URL"]
QS -- 否 --> BASE["返回基础端点"]
```

图表来源
- [skill-query-helpers.ts:5-36](file://web/src/shared/hooks/skill-query-helpers.ts#L5-L36)

章节来源
- [skill-query-helpers.ts:1-41](file://web/src/shared/hooks/skill-query-helpers.ts#L1-L41)
- [skill-query-helpers.test.ts:4-29](file://web/src/shared/hooks/skill-query-helpers.test.ts#L4-L29)

### 防抖Hook（use-debounce）
- 设计模式：基于 useState/useEffect 的轻量防抖实现，延迟 value 的实际生效时间。
- 关键点
  - 默认延迟 300ms；可通过 delay 调整。
  - 返回最新稳定值，适合用于搜索输入、过滤条件等高频变化场景。
- 参数配置
  - value：待防抖的值。
  - delay：延迟毫秒数。
- 返回值结构
  - 返回与 value 同类型的稳定值。
- 使用场景
  - 搜索框输入、筛选器联动、自动保存等。

```mermaid
flowchart TD
S["开始"] --> Set["设置定时器"]
Set --> Wait["等待 delay 毫秒"]
Wait --> Apply["更新为最新 value"]
Apply --> End["结束"]
```

图表来源
- [use-debounce.ts:3-12](file://web/src/shared/hooks/use-debounce.ts#L3-L12)

章节来源
- [use-debounce.ts:1-13](file://web/src/shared/hooks/use-debounce.ts#L1-L13)
- [use-debounce.test.ts:12-18](file://web/src/shared/hooks/use-debounce.test.ts#L12-L18)

### 视口检测Hook（use-in-view）
- 设计模式：基于 IntersectionObserver 的懒执行与一次性观察。
- 关键点
  - 默认阈值 0.15，首次进入视口后自动停止观察，避免重复触发。
  - 支持自定义 options 并在变更时更新内部引用。
- 参数配置
  - options：IntersectionObserverInit，如 threshold、rootMargin 等。
- 返回值结构
  - ref：挂载到目标元素；inView：是否进入视口的布尔状态。
- 使用场景
  - 图片懒加载、无限滚动触底、首屏性能优化。

```mermaid
sequenceDiagram
participant C as "组件"
participant UV as "use-in-view"
participant IO as "IntersectionObserver"
C->>UV : 初始化并传入 options
UV->>IO : 创建观察器并监听元素
IO-->>UV : 触发回调(进入视口)
UV->>C : inView=true 并停止观察
```

图表来源
- [use-in-view.ts:3-31](file://web/src/shared/hooks/use-in-view.ts#L3-L31)

章节来源
- [use-in-view.ts:1-32](file://web/src/shared/hooks/use-in-view.ts#L1-L32)
- [use-in-view.test.ts:12-18](file://web/src/shared/hooks/use-in-view.test.ts#L12-L18)

### 命名空间查询Hook（use-namespace-queries）
- 设计模式：围绕命名空间的CRUD与状态变更，统一失效策略，维护成员列表缓存一致性。
- 关键点
  - 我的命名空间、详情、成员列表、成员候选搜索。
  - 成员增删改、角色变更采用 setQueryData 与失效相结合，保证局部更新。
  - 冻结/解冻、归档/恢复等状态变更统一失效相关键。
- 参数配置
  - slug：命名空间标识。
  - search：成员候选搜索关键词。
  - enabled：控制查询启用。
- 返回值结构
  - 查询：Promise 包装的实体或列表。
  - 变更：Promise 包装的变更结果。
- 使用场景
  - 命名空间管理面板、成员管理、权限分配。

```mermaid
sequenceDiagram
participant UI as "命名空间管理"
participant UN as "use-namespace-queries"
participant RC as "React Query"
participant API as "命名空间API"
participant QC as "QueryClient"
UI->>UN : useAddNamespaceMember()
UN->>QC : mutationFn(添加成员)
QC->>API : POST
API-->>QC : 成功(返回成员)
QC->>QC : setQueryData(追加成员)+失效相关键
QC-->>UI : 列表更新
```

图表来源
- [use-namespace-queries.ts:90-129](file://web/src/shared/hooks/use-namespace-queries.ts#L90-L129)

章节来源
- [use-namespace-queries.ts:1-174](file://web/src/shared/hooks/use-namespace-queries.ts#L1-L174)

### 用户查询Hook（use-user-queries）
- 设计模式：围绕当前用户的技能、星标、推广提交等个人数据。
- 关键点
  - 我的技能列表、星标列表与分页星标。
  - 推广提交：先获取全局命名空间ID，再提交推广请求，最后失效相关键。
- 参数配置
  - 分页参数：page、size。
  - 过滤参数：filter。
- 返回值结构
  - 分页响应或列表。
- 使用场景
  - 个人仪表盘、星标收藏、推广申请。

章节来源
- [use-user-queries.ts:1-61](file://web/src/shared/hooks/use-user-queries.ts#L1-L61)

### 技能查询Hook（use-skill-queries）
- 设计模式：围绕技能的全生命周期查询与变更，统一失效策略与超时控制。
- 关键点
  - 搜索、详情、版本、文件、README、单文件读取、版本详情。
  - 发布、归档/还原、删除、撤回评审、重新发布、确认发布等生命周期操作。
  - 发布请求设置较长超时，避免大文件上传中断。
- 参数配置
  - SearchParams：q、namespace、label、sort、page、size。
  - 版本/文件路径/可见性等。
- 返回值结构
  - 分页响应、详情对象、文件内容、发布结果等。
- 使用场景
  - 搜索页、技能详情页、版本管理、发布流程。

```mermaid
sequenceDiagram
participant UI as "发布流程"
participant USK as "use-skill-queries"
participant RC as "React Query"
participant API as "技能生命周期API"
participant QC as "QueryClient"
UI->>USK : usePublishSkill()
USK->>QC : mutationFn(发布)
QC->>API : POST /publish
API-->>QC : PublishResult
QC->>QC : 失效技能主列表
QC-->>UI : 刷新列表
```

图表来源
- [use-skill-queries.ts:119-131](file://web/src/shared/hooks/use-skill-queries.ts#L119-L131)

章节来源
- [use-skill-queries.ts:1-257](file://web/src/shared/hooks/use-skill-queries.ts#L1-L257)

## 依赖关系分析
- 组件耦合
  - use-label-queries、use-skill-queries、use-namespace-queries、use-user-queries 均依赖 query-keys 与 skill-query-helpers。
  - use-namespace-queries 依赖命名空间成员缓存辅助方法。
- 外部依赖
  - TanStack React Query：查询/变更/失效的核心能力。
  - i18n：语言键生成。
  - API 客户端：HTTP 请求封装。
- 循环依赖
  - 未发现直接循环依赖；查询键与助手模块为纯函数，被各业务Hook引用。

```mermaid
graph LR
QK["query-keys.ts"] --> ULQ["use-label-queries.ts"]
QK --> USK["use-skill-queries.ts"]
SQH["skill-query-helpers.ts"] --> USK
LQF["label-query.ts"] --> ULQ
UN["use-namespace-queries.ts"] --> QK
UU["use-user-queries.ts"] --> QK
```

图表来源
- [query-keys.ts:1-22](file://web/src/shared/hooks/query-keys.ts#L1-L22)
- [skill-query-helpers.ts:1-41](file://web/src/shared/hooks/skill-query-helpers.ts#L1-L41)
- [use-label-queries.ts:1-77](file://web/src/shared/hooks/use-label-queries.ts#L1-L77)
- [use-skill-queries.ts:1-257](file://web/src/shared/hooks/use-skill-queries.ts#L1-L257)
- [use-namespace-queries.ts:1-174](file://web/src/shared/hooks/use-namespace-queries.ts#L1-L174)
- [use-user-queries.ts:1-61](file://web/src/shared/hooks/use-user-queries.ts#L1-L61)

章节来源
- [query-keys.ts:1-22](file://web/src/shared/hooks/query-keys.ts#L1-L22)
- [skill-query-helpers.ts:1-41](file://web/src/shared/hooks/skill-query-helpers.ts#L1-L41)
- [use-label-queries.ts:1-77](file://web/src/shared/hooks/use-label-queries.ts#L1-L77)
- [use-skill-queries.ts:1-257](file://web/src/shared/hooks/use-skill-queries.ts#L1-L257)
- [use-namespace-queries.ts:1-174](file://web/src/shared/hooks/use-namespace-queries.ts#L1-L174)
- [use-user-queries.ts:1-61](file://web/src/shared/hooks/use-user-queries.ts#L1-L61)

## 性能考量
- 缓存键粒度
  - 使用不可变元组作为键，确保键的可预测性与唯一性，避免缓存污染。
- 精准失效
  - 变更操作后仅失效相关键，减少不必要的重拉。
- 请求去抖
  - 对高频输入使用 useDebounce，降低请求频率。
- 视口懒加载
  - 使用 useInView 在元素进入视口后再发起请求，减少初始负载。
- 数据时效
  - 对只读文档类数据设置合理的 staleTime，平衡新鲜度与缓存命中率。
- 超时控制
  - 发布等长耗时操作设置合理超时，避免长时间挂起。

## 故障排查指南
- 标签查询容错
  - 当出现API错误时，根据容错函数判断是否降级为空列表，避免UI崩溃。
- 查询未触发
  - 检查 enabled 条件与关键参数（namespace/slug/search）是否满足。
- 缓存未更新
  - 确认变更回调中的失效键是否覆盖了目标查询键。
- 语言切换后缓存错乱
  - 确保查询键包含语言键，避免不同语言共享同一键。
- 成员候选查询不生效
  - 检查 slug 是否存在且搜索词至少两个非空白字符。

章节来源
- [label-query.ts:3-6](file://web/src/shared/hooks/label-query.ts#L3-L6)
- [use-label-queries.ts:26-77](file://web/src/shared/hooks/use-label-queries.ts#L26-L77)
- [query-keys.ts:3-5](file://web/src/shared/hooks/query-keys.ts#L3-L5)
- [use-namespace-queries.ts:82-88](file://web/src/shared/hooks/use-namespace-queries.ts#L82-L88)

## 结论
该业务Hook体系以统一的查询键与参数助手为基础，结合 TanStack React Query 的查询/变更/失效机制，实现了高内聚、低耦合的数据层抽象。通过精准失效、缓存键粒度控制、请求去抖与视口懒加载等手段，在保证用户体验的同时兼顾性能与可维护性。建议在新功能开发中遵循现有模式，优先使用既有Hook与工具函数，减少重复造轮子。

## 附录
- Hook 组合最佳实践
  - 将 useDebounce 与搜索参数结合，减少无效请求。
  - 在列表页使用 useInView 触发更多数据加载，提升首屏性能。
  - 对需要实时性的列表采用精准失效，避免全量刷新。
- 自定义Hook开发指南
  - 明确定义查询键生成规则，确保键的稳定与唯一。
  - 将参数规范化逻辑抽离到助手模块，保持Hook职责单一。
  - 在变更操作中优先使用 setQueryData 进行局部更新，随后失效相关键。
  - 对可能失败的API调用提供容错策略，提升健壮性。