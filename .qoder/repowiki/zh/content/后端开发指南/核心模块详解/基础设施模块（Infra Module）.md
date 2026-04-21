# 基础设施模块（Infra Module）

<cite>
**本文引用的文件**
- [WebClientConfig.java](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/http/WebClientConfig.java)
- [JpaSkillRepositoryAdapter.java](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/JpaSkillRepositoryAdapter.java)
- [JpaSkillStarRepository.java](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/JpaSkillStarRepository.java)
- [SkillScannerAdapter.java](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/scanner/SkillScannerAdapter.java)
- [RedissonConfig.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/RedissonConfig.java)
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
本文件面向基础设施模块（Infra Module），系统性梳理以下能力与实现要点：
- HTTP 客户端（WebClient）的全局配置与性能参数
- JPA 数据访问层：仓储适配器模式、分页与查询优化、事务边界
- PostgreSQL JPA 实现（如 JpaSkillRepositoryAdapter）的查询路径与事务处理
- 安全扫描适配器（SkillScannerAdapter）的外部服务集成与异常映射
- 扫描服务（SkillScannerService）的调用流程与结果解析
- 基础设施层的依赖注入与模块解耦策略
- Redisson 分布式锁配置与使用建议
- 监控指标与故障排查方法

## 项目结构
基础设施模块位于后端子工程中，主要包含三层：
- http：WebClient 全局配置与网络层能力
- jpa：JPA 仓储与适配器，承载领域模型持久化
- scanner：安全扫描适配器，封装外部扫描服务调用

```mermaid
graph TB
subgraph "基础设施模块"
HTTP["HTTP 客户端<br/>WebClientConfig"]
JPA["JPA 仓储与适配器<br/>JpaSkillRepositoryAdapter / JpaSkillStarRepository"]
SCANNER["安全扫描适配器<br/>SkillScannerAdapter"]
end
subgraph "应用层"
APP["应用配置<br/>RedissonConfig"]
end
HTTP --> SCANNER
JPA --> SCANNER
APP --> SCANNER
```

**图表来源**
- [WebClientConfig.java:1-37](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/http/WebClientConfig.java#L1-L37)
- [JpaSkillRepositoryAdapter.java:1-100](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/JpaSkillRepositoryAdapter.java#L1-L100)
- [JpaSkillStarRepository.java:1-21](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/JpaSkillStarRepository.java#L1-L21)
- [SkillScannerAdapter.java:1-119](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/scanner/SkillScannerAdapter.java#L1-L119)
- [RedissonConfig.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/RedissonConfig.java)

**章节来源**
- [WebClientConfig.java:1-37](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/http/WebClientConfig.java#L1-L37)
- [JpaSkillRepositoryAdapter.java:1-100](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/JpaSkillRepositoryAdapter.java#L1-L100)
- [JpaSkillStarRepository.java:1-21](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/JpaSkillStarRepository.java#L1-L21)
- [SkillScannerAdapter.java:1-119](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/scanner/SkillScannerAdapter.java#L1-L119)
- [RedissonConfig.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/RedissonConfig.java)

## 核心组件
- WebClient 全局配置：统一设置连接超时、响应超时、最大内存大小与 Netty 客户端行为
- JPA 适配器：以 Spring Data JPA 为基础，暴露领域接口契约，封装复杂查询与分页
- 安全扫描适配器：对接扫描服务，负责请求转发、健康检查、异常转换与结果映射
- Redisson 配置：为分布式锁、限流等能力提供基础配置入口

**章节来源**
- [WebClientConfig.java:18-35](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/http/WebClientConfig.java#L18-L35)
- [JpaSkillRepositoryAdapter.java:20-99](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/JpaSkillRepositoryAdapter.java#L20-L99)
- [SkillScannerAdapter.java:17-55](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/scanner/SkillScannerAdapter.java#L17-L55)
- [RedissonConfig.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/RedissonConfig.java)

## 架构总览
基础设施层通过“配置 + 适配器 + 仓储”的组合，向上游领域与应用提供稳定、可扩展的基础设施能力。

```mermaid
graph TB
subgraph "HTTP 层"
WCC["WebClientConfig<br/>全局定制化"]
end
subgraph "扫描层"
SSA["SkillScannerAdapter<br/>外部服务集成"]
SSS["SkillScannerService<br/>扫描服务接口"]
end
subgraph "数据层"
JSRA["JpaSkillRepositoryAdapter<br/>技能仓储适配器"]
JSSRA["JpaSkillStarRepository<br/>星标仓储接口"]
end
subgraph "应用层"
RSC["RedissonConfig<br/>分布式锁配置"]
end
WCC --> SSA
SSA --> SSS
JSRA --> SSA
RSC --> SSA
```

**图表来源**
- [WebClientConfig.java:13-35](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/http/WebClientConfig.java#L13-L35)
- [SkillScannerAdapter.java:17-55](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/scanner/SkillScannerAdapter.java#L17-L55)
- [JpaSkillRepositoryAdapter.java:20-28](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/JpaSkillRepositoryAdapter.java#L20-L28)
- [JpaSkillStarRepository.java:14-20](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/JpaSkillStarRepository.java#L14-L20)
- [RedissonConfig.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/RedissonConfig.java)

## 详细组件分析

### HTTP 客户端（WebClient）配置
- 超时设置
  - 连接超时：通过 Netty ChannelOption.CONNECT_TIMEOUT_MILLIS 设置
  - 响应超时：通过响应超时控制请求整体耗时
- 编解码与内存限制
  - 使用 ExchangeStrategies 限制最大内存大小，避免大对象导致 OOM
- 定制化注册
  - 通过 WebClientCustomizer 注册到全局 WebClient 构建器，影响所有基于 WebClient 的外部调用

```mermaid
flowchart TD
Start(["加载 WebClientConfig"]) --> BuildStrategies["构建 ExchangeStrategies<br/>设置最大内存大小"]
BuildStrategies --> BuildNetty["创建 Netty HttpClient<br/>设置连接超时与响应超时"]
BuildNetty --> ApplyConnector["应用 ReactorClientHttpConnector 到 WebClient.Builder"]
ApplyConnector --> Done(["完成全局 WebClient 定制"])
```

**图表来源**
- [WebClientConfig.java:18-35](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/http/WebClientConfig.java#L18-L35)

**章节来源**
- [WebClientConfig.java:18-35](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/http/WebClientConfig.java#L18-L35)

### JPA 数据访问层（仓储适配器模式）
- 适配器职责
  - 对外暴露领域接口契约（如 SkillRepository），对内委托具体 JPA 接口实现
  - 统一封装常用查询、分页、计数与更新操作
- 查询与分页
  - 支持按主键、集合、命名空间与状态等多种条件查询
  - 提供分页查询能力，便于前端分页展示
- 事务处理
  - 由 Spring Data JPA 在方法上默认声明式事务管理
  - flush 与 save 等方法在事务边界内执行，保证一致性

```mermaid
classDiagram
class SkillRepository {
+findById(id)
+findByIdIn(ids)
+findByOwnerId(ownerId)
+findByOwnerId(ownerId, pageable)
+findByNamespaceIdAndSlug(namespaceId, slug)
+findByNamespaceIdAndSlugAndOwnerId(namespaceId, slug, ownerId)
+findByNamespaceIdAndStatus(namespaceId, status)
+findBySlug(slug)
+findByNamespaceSlugAndSlug(namespaceSlug, slug)
+save(skill)
+flush()
+delete(skill)
+incrementDownloadCount(skillId)
}
class JpaSkillRepositoryAdapter {
-delegate : SkillJpaRepository
-jpaDelegate : JpaRepository~Skill,Long~
+constructor(delegate)
+...实现 SkillRepository...
}
class SkillJpaRepository {
+...自定义查询方法...
}
SkillRepository <|.. JpaSkillRepositoryAdapter : "实现"
JpaSkillRepositoryAdapter --> SkillJpaRepository : "委托"
```

**图表来源**
- [JpaSkillRepositoryAdapter.java:20-99](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/JpaSkillRepositoryAdapter.java#L20-L99)

**章节来源**
- [JpaSkillRepositoryAdapter.java:20-99](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/JpaSkillRepositoryAdapter.java#L20-L99)
- [JpaSkillStarRepository.java:14-20](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/JpaSkillStarRepository.java#L14-L20)

### 安全扫描适配器（SkillScannerAdapter）
- 外部服务集成
  - 根据扫描模式选择目录扫描或上传扫描
  - 将领域请求映射为扫描服务请求，接收并映射为领域响应
- 异常处理
  - 捕获 HTTP 客户端异常并转换为领域扫描异常，保留原始错误上下文
- 结果解析
  - 将扫描结果映射为领域评分、严重级别、发现项列表与耗时等字段
  - 对严重级别进行归类，生成最终判定（如安全、可疑、危险、阻断）

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant Adapter as "SkillScannerAdapter"
participant Service as "SkillScannerService"
participant Scanner as "外部扫描服务"
Caller->>Adapter : "scan(领域请求)"
Adapter->>Adapter : "根据模式选择目录/上传扫描"
Adapter->>Service : "scan(..., scanOptions)"
Service->>Scanner : "发起扫描请求"
Scanner-->>Service : "返回扫描结果"
Service-->>Adapter : "返回适配器响应"
Adapter->>Adapter : "映射为领域响应"
Adapter-->>Caller : "返回领域响应"
Note over Adapter,Service : "异常时记录日志并抛出领域扫描异常"
```

**图表来源**
- [SkillScannerAdapter.java:33-55](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/scanner/SkillScannerAdapter.java#L33-L55)
- [SkillScannerAdapter.java:57-81](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/scanner/SkillScannerAdapter.java#L57-L81)

**章节来源**
- [SkillScannerAdapter.java:17-55](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/scanner/SkillScannerAdapter.java#L17-L55)
- [SkillScannerAdapter.java:57-117](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/scanner/SkillScannerAdapter.java#L57-L117)

### 扫描服务（SkillScannerService）调用流程与结果解析
- 调用流程
  - 适配器根据扫描模式选择目录扫描或上传扫描
  - 通过扫描服务接口发起请求，等待响应
- 结果解析
  - 将扫描 ID、是否安全、最高严重级别、发现数量、耗时等映射为领域响应
  - 将发现项列表映射为领域模型，并记录调试信息

```mermaid
flowchart TD
A["接收领域请求"] --> B{"扫描模式"}
B --> |本地目录| C["目录扫描"]
B --> |上传| D["上传扫描"]
C --> E["调用扫描服务"]
D --> E
E --> F["接收原始响应"]
F --> G["映射为领域响应"]
G --> H["返回给调用方"]
```

**图表来源**
- [SkillScannerAdapter.java:33-55](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/scanner/SkillScannerAdapter.java#L33-L55)
- [SkillScannerAdapter.java:57-81](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/scanner/SkillScannerAdapter.java#L57-L81)

**章节来源**
- [SkillScannerAdapter.java:33-55](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/scanner/SkillScannerAdapter.java#L33-L55)
- [SkillScannerAdapter.java:57-81](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/scanner/SkillScannerAdapter.java#L57-L81)

### 依赖注入与模块解耦策略
- 通过 Spring 配置类与接口隔离实现模块解耦
  - WebClientConfig 仅负责 WebClient 定制化，不关心业务细节
  - SkillScannerAdapter 依赖 SkillScannerService 接口，便于替换实现
  - JPA 适配器依赖领域接口与 JPA 接口，保持领域与数据访问分离
- 降低耦合度
  - 通过接口与抽象类约束能力边界
  - 将第三方服务调用封装在适配器内部，避免扩散到领域层

**章节来源**
- [WebClientConfig.java:13-35](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/http/WebClientConfig.java#L13-L35)
- [SkillScannerAdapter.java:17-31](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/scanner/SkillScannerAdapter.java#L17-L31)
- [JpaSkillRepositoryAdapter.java:20-28](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/JpaSkillRepositoryAdapter.java#L20-L28)

### Redisson 配置与分布式锁
- 配置入口
  - 应用层提供 RedissonConfig，作为分布式锁、限流等能力的基础配置入口
- 使用建议
  - 在高并发场景下，优先使用 Redisson 提供的分布式锁与公平锁
  - 合理设置锁超时时间，避免死锁与资源泄漏
  - 对热点资源加锁粒度要明确，避免过度串行化

**章节来源**
- [RedissonConfig.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/RedissonConfig.java)

## 依赖分析
- 组件耦合
  - WebClientConfig 与扫描适配器存在运行时依赖（扫描适配器通过 WebClient 发起外部请求）
  - JPA 适配器与领域接口解耦，通过 Spring Data JPA 实现持久化
  - RedissonConfig 与扫描适配器无直接依赖，但可在应用层共同使用
- 外部依赖
  - Netty HttpClient：用于连接与响应超时控制
  - PostgreSQL：通过 Spring Data JPA 访问
  - 外部扫描服务：通过 SkillScannerService 接口对接

```mermaid
graph LR
WCC["WebClientConfig"] --> SSA["SkillScannerAdapter"]
JSRA["JpaSkillRepositoryAdapter"] --> SSA
RSC["RedissonConfig"] -.-> SSA
```

**图表来源**
- [WebClientConfig.java:18-35](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/http/WebClientConfig.java#L18-L35)
- [SkillScannerAdapter.java:23-31](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/scanner/SkillScannerAdapter.java#L23-L31)
- [JpaSkillRepositoryAdapter.java:22-28](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/JpaSkillRepositoryAdapter.java#L22-L28)
- [RedissonConfig.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/RedissonConfig.java)

**章节来源**
- [WebClientConfig.java:18-35](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/http/WebClientConfig.java#L18-L35)
- [SkillScannerAdapter.java:23-31](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/scanner/SkillScannerAdapter.java#L23-L31)
- [JpaSkillRepositoryAdapter.java:22-28](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/JpaSkillRepositoryAdapter.java#L22-L28)
- [RedissonConfig.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/RedissonConfig.java)

## 性能考虑
- 网络层
  - 合理设置连接与响应超时，避免长尾请求拖累整体吞吐
  - 控制最大内存大小，防止大对象导致内存压力
- 数据层
  - 使用分页查询减少单次结果集大小
  - 对高频查询建立合适索引，结合领域查询语义优化 SQL
- 扫描层
  - 评估扫描任务耗时与并发度，必要时引入队列或异步处理
  - 对扫描结果进行缓存（需注意时效性与一致性）

[本节为通用性能建议，无需特定文件引用]

## 故障排查指南
- WebClient 相关
  - 观察连接与响应超时日志，确认网络环境与目标服务可用性
  - 检查最大内存限制是否过小导致大对象传输失败
- JPA 相关
  - 关注事务边界与 flush 调用时机，避免脏读或重复提交
  - 对慢查询进行分析与索引优化
- 扫描适配器
  - 捕获并记录 HTTP 客户端异常，定位外部服务错误
  - 校验扫描结果映射逻辑，确保严重级别与判定一致
- Redisson
  - 检查锁超时与释放逻辑，避免死锁
  - 监控 Redis 可用性与延迟

**章节来源**
- [WebClientConfig.java:20-30](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/http/WebClientConfig.java#L20-L30)
- [SkillScannerAdapter.java:41-44](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/scanner/SkillScannerAdapter.java#L41-L44)
- [JpaSkillRepositoryAdapter.java:66-68](file://server/skillhub-infra/src/main/java/com/iflytek/skillhub/infra/jpa/JpaSkillRepositoryAdapter.java#L66-L68)

## 结论
基础设施模块通过“配置 + 适配器 + 仓储 + 分布式能力”的组合，提供了稳定、可扩展且易于演进的底层支撑。WebClient 全局配置确保网络层一致性；JPA 适配器与领域接口解耦提升可维护性；扫描适配器封装外部服务调用并提供清晰的结果映射；Redisson 配置为分布式能力提供基础。建议在生产环境中持续关注超时、内存与索引等关键性能指标，并完善监控与告警体系。

[本节为总结性内容，无需特定文件引用]

## 附录
- 相关文件清单
  - HTTP 客户端配置：WebClientConfig
  - JPA 仓储与适配器：JpaSkillRepositoryAdapter、JpaSkillStarRepository
  - 安全扫描适配器：SkillScannerAdapter
  - Redisson 配置：RedissonConfig

[本节为概览性内容，无需特定文件引用]