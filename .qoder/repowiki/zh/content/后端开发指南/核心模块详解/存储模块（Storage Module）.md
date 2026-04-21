# 存储模块（Storage Module）

<cite>
**本文引用的文件**
- [ObjectStorageService.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectStorageService.java)
- [S3StorageService.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java)
- [LocalFileStorageService.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/LocalFileStorageService.java)
- [StorageProperties.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/StorageProperties.java)
- [S3StorageProperties.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageProperties.java)
- [ObjectMetadata.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectMetadata.java)
- [StorageAccessException.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/StorageAccessException.java)
- [S3StorageServiceTest.java](file://server/skillhub-storage/src/test/java/com/iflytek/skillhub/storage/S3StorageServiceTest.java)
- [LocalFileStorageServiceTest.java](file://server/skillhub-storage/src/test/java/com/iflytek/skillhub/storage/LocalFileStorageServiceTest.java)
- [storage-spi.md](file://document/docs/04-developer/plugins/storage-spi.md)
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
本文件面向开发者与运维人员，系统化梳理技能枢纽（SkillHub）存储模块的设计与实现，重点覆盖以下方面：
- 对象存储抽象接口（ObjectStorageService）的设计理念与统一能力边界
- 多后端支持策略：S3 兼容存储（S3StorageService）与本地文件存储（LocalFileStorageService）
- 配置体系：通用存储属性（StorageProperties）与 S3 特定属性（S3StorageProperties）
- 数据模型：对象元数据（ObjectMetadata）与异常模型（StorageAccessException）
- 扩展机制：基于 SPI 的自定义存储后端开发
- 性能优化与成本控制最佳实践

## 项目结构
存储模块位于后端子工程中，采用“接口 + 多实现 + 配置 + 异常”的清晰分层：
- 抽象接口：统一的存储操作契约
- 实现类：S3 兼容与本地文件两种实现
- 配置类：Spring Boot 配置属性绑定
- 数据模型与异常：标准化元数据与错误封装
- 测试用例：验证行为与边界条件

```mermaid
graph TB
subgraph "存储模块"
IF["ObjectStorageService<br/>抽象接口"]
S3["S3StorageService<br/>S3 兼容实现"]
LOCAL["LocalFileStorageService<br/>本地文件实现"]
META["ObjectMetadata<br/>元数据模型"]
EXC["StorageAccessException<br/>异常模型"]
CFG["StorageProperties<br/>通用配置"]
S3CFG["S3StorageProperties<br/>S3 配置"]
end
IF --> S3
IF --> LOCAL
S3 --> META
LOCAL --> META
S3 --> S3CFG
LOCAL --> CFG
S3 --> EXC
LOCAL --> EXC
```

图表来源
- [ObjectStorageService.java:10-18](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectStorageService.java#L10-L18)
- [S3StorageService.java:32-185](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java#L32-L185)
- [LocalFileStorageService.java:20-94](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/LocalFileStorageService.java#L20-L94)
- [ObjectMetadata.java:8](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectMetadata.java#L8)
- [StorageProperties.java:8-22](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/StorageProperties.java#L8-L22)
- [S3StorageProperties.java:10-51](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageProperties.java#L10-L51)
- [StorageAccessException.java:6-24](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/StorageAccessException.java#L6-L24)

章节来源
- [ObjectStorageService.java:10-18](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectStorageService.java#L10-L18)
- [S3StorageService.java:32-185](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java#L32-L185)
- [LocalFileStorageService.java:20-94](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/LocalFileStorageService.java#L20-L94)
- [ObjectMetadata.java:8](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectMetadata.java#L8)
- [StorageProperties.java:8-22](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/StorageProperties.java#L8-L22)
- [S3StorageProperties.java:10-51](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageProperties.java#L10-L51)
- [StorageAccessException.java:6-24](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/StorageAccessException.java#L6-L24)

## 核心组件
- 抽象接口（ObjectStorageService）：定义统一的对象存取能力，屏蔽底层差异，便于切换后端或扩展新实现。
- S3 实现（S3StorageService）：基于 AWS SDK 构建 S3 客户端与预签名器，支持桶自动创建、路径/主机风格 URL、连接池与超时配置等。
- 本地实现（LocalFileStorageService）：在文件系统上原子写入、路径规范化与防穿越校验，适合开发与单机部署。
- 配置体系（StorageProperties、S3StorageProperties）：通过 Spring Boot 属性绑定，支持环境变量注入与默认值。
- 数据模型（ObjectMetadata）：标准化返回对象大小、类型与最后修改时间。
- 异常模型（StorageAccessException）：统一包装存储操作失败，携带操作名与键值信息。

章节来源
- [ObjectStorageService.java:10-18](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectStorageService.java#L10-L18)
- [S3StorageService.java:32-185](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java#L32-L185)
- [LocalFileStorageService.java:20-94](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/LocalFileStorageService.java#L20-L94)
- [ObjectMetadata.java:8](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectMetadata.java#L8)
- [StorageProperties.java:8-22](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/StorageProperties.java#L8-L22)
- [S3StorageProperties.java:10-51](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageProperties.java#L10-L51)
- [StorageAccessException.java:6-24](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/StorageAccessException.java#L6-L24)

## 架构总览
存储模块通过条件装配在运行时选择具体实现：
- 当配置为 s3 时启用 S3StorageService
- 默认或显式 local 时启用 LocalFileStorageService

```mermaid
graph TB
CFG["StorageProperties<br/>provider=local/s3"]
COND1["条件: provider=s3"]
COND2["条件: provider=local 或未配置"]
S3["S3StorageService"]
LOCAL["LocalFileStorageService"]
CFG --> COND1 --> S3
CFG --> COND2 --> LOCAL
```

图表来源
- [StorageProperties.java:9](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/StorageProperties.java#L9)
- [S3StorageService.java:31](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java#L31)
- [LocalFileStorageService.java:19](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/LocalFileStorageService.java#L19)

## 详细组件分析

### 抽象接口：ObjectStorageService
- 统一能力：上传、下载、删除、批量删除、存在性检查、元数据查询、预签名 URL 生成
- 设计要点：屏蔽后端差异；返回标准化元数据；对不可预知的后端行为进行约束

```mermaid
classDiagram
class ObjectStorageService {
+putObject(key, data, size, contentType) void
+getObject(key) InputStream
+deleteObject(key) void
+deleteObjects(keys) void
+exists(key) boolean
+getMetadata(key) ObjectMetadata
+generatePresignedUrl(key, expiry, downloadFilename) String
}
```

图表来源
- [ObjectStorageService.java:10-18](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectStorageService.java#L10-L18)

章节来源
- [ObjectStorageService.java:10-18](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectStorageService.java#L10-L18)

### S3 实现：S3StorageService
- 初始化与客户端构建
  - 基于属性构建 S3Client 与 S3Presigner
  - 支持 endpoint、publicEndpoint、region、凭据、路径风格访问等
  - 连接池与超时：最大连接数、连接获取超时、单次调用尝试超时、整体调用超时
- 桶准备策略
  - 可选自动创建桶；首次访问时探测并创建，保证幂等
- 核心操作
  - putObject/getObject/deleteObject/deleteObjects：统一封装异常
  - exists/headObject：区分 NoSuchKey 与异常
  - getMetadata：返回标准化元数据
  - generatePresignedUrl：支持自定义过期时间与下载文件名的 Content-Disposition

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant Svc as "S3StorageService"
participant S3 as "S3Client"
participant Pre as "S3Presigner"
Caller->>Svc : "putObject(key,data,size,contentType)"
Svc->>Svc : "ensureBucketPrepared()"
Svc->>S3 : "putObject(...)"
S3-->>Svc : "成功/异常"
Svc-->>Caller : "完成或抛出 StorageAccessException"
Caller->>Svc : "generatePresignedUrl(key, expiry, filename)"
Svc->>Pre : "presignGetObject(...)"
Pre-->>Svc : "Presigned URL"
Svc-->>Caller : "URL 字符串"
```

图表来源
- [S3StorageService.java:104-184](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java#L104-L184)

章节来源
- [S3StorageService.java:32-185](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java#L32-L185)
- [S3StorageServiceTest.java:51-98](file://server/skillhub-storage/src/test/java/com/iflytek/skillhub/storage/S3StorageServiceTest.java#L51-L98)

### 本地文件实现：LocalFileStorageService
- 路径管理
  - 基于 StorageProperties.local.basePath 规范化绝对路径
  - 键值中禁止反斜杠，且必须位于 basePath 之内，防止路径穿越
- 原子写入
  - 先写临时文件，再原子替换目标文件，避免部分写入
- 文件系统操作
  - putObject：目录创建、临时文件写入、原子移动
  - getObject：打开输入流
  - deleteObject/deleteObjects：删除或批量删除
  - exists：判断存在
  - getMetadata：读取文件属性（大小、MIME 类型、最后修改时间）
  - generatePresignedUrl：返回空（不支持）

```mermaid
flowchart TD
Start(["开始"]) --> Resolve["解析键值为绝对路径"]
Resolve --> Check["校验路径是否位于基础目录内"]
Check --> |否| Err["抛出非法参数异常"]
Check --> |是| Put["写入临时文件并原子替换为目标文件"]
Put --> Done(["结束"])
Err --> Done
```

图表来源
- [LocalFileStorageService.java:82-93](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/LocalFileStorageService.java#L82-L93)

章节来源
- [LocalFileStorageService.java:20-94](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/LocalFileStorageService.java#L20-L94)
- [LocalFileStorageServiceTest.java:84-98](file://server/skillhub-storage/src/test/java/com/iflytek/skillhub/storage/LocalFileStorageServiceTest.java#L84-L98)

### 配置体系：StorageProperties 与 S3StorageProperties
- 通用配置（StorageProperties）
  - provider：选择后端（local/s3），默认 local
  - local.basePath：本地文件存储根目录，默认 ./data/storage
- S3 配置（S3StorageProperties）
  - endpoint/publicEndpoint/bucket/accessKey/secretKey/region
  - forcePathStyle/autoCreateBucket：路径风格与桶自动创建
  - presignExpiry：预签名有效期
  - 连接与超时：maxConnections、connectionAcquisitionTimeout、apiCallAttemptTimeout、apiCallTimeout

章节来源
- [StorageProperties.java:8-22](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/StorageProperties.java#L8-L22)
- [S3StorageProperties.java:10-51](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageProperties.java#L10-L51)

### 数据模型：ObjectMetadata
- 字段：size、contentType、lastModified
- 用途：统一返回对象大小、内容类型与最后修改时间，便于上层逻辑使用

章节来源
- [ObjectMetadata.java:8](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectMetadata.java#L8)

### 异常模型：StorageAccessException
- 包装存储操作失败，携带 operation 与 key，便于定位问题
- 统一异常语义，简化上层处理

章节来源
- [StorageAccessException.java:6-24](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/StorageAccessException.java#L6-L24)

### 扩展机制：存储 SPI 与自定义实现
- SPI 接口：ObjectStorageService
- 内置实现：LocalFileStorageService、S3StorageService
- 自定义实现：实现接口并注册为 Spring Bean 即可接入

章节来源
- [storage-spi.md:9-50](file://document/docs/04-developer/plugins/storage-spi.md#L9-L50)

## 依赖分析
- 组件耦合
  - S3StorageService 依赖 S3StorageProperties 与 AWS SDK
  - LocalFileStorageService 依赖 StorageProperties 与 Java NIO
  - 两者均实现 ObjectStorageService，保持上层解耦
- 条件装配
  - 通过注解条件选择实现，避免硬编码分支
- 外部依赖
  - AWS SDK（S3）、Spring Boot 配置绑定、JUnit/Mockito（测试）

```mermaid
graph LR
S3Props["S3StorageProperties"] --> S3Svc["S3StorageService"]
LocalProps["StorageProperties"] --> LocalSvc["LocalFileStorageService"]
S3Svc --> IF["ObjectStorageService"]
LocalSvc --> IF
S3Svc --> EXC["StorageAccessException"]
LocalSvc --> EXC
S3Svc --> META["ObjectMetadata"]
LocalSvc --> META
```

图表来源
- [S3StorageService.java:34-40](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java#L34-L40)
- [LocalFileStorageService.java:23-25](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/LocalFileStorageService.java#L23-L25)
- [ObjectStorageService.java:10-18](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectStorageService.java#L10-L18)
- [ObjectMetadata.java:8](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectMetadata.java#L8)
- [StorageAccessException.java:6-24](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/StorageAccessException.java#L6-L24)

## 性能考虑
- 连接与并发
  - 合理设置最大连接数与连接获取超时，避免高并发下的连接争用
  - 单次调用尝试超时与整体调用超时需平衡吞吐与延迟
- 桶准备与幂等
  - 首次访问时自动创建桶，避免重复探测；确保幂等性
- 本地写入
  - 原子替换减少部分写入风险；批量删除建议合并为一次系统调用（当前实现逐个删除）
- 预签名 URL
  - 合理设置过期时间，兼顾安全性与可用性
- 成本控制
  - 选择就近区域与合适的存储类别
  - 使用版本化与生命周期规则降低长期存储成本
  - 控制预签名 URL 的有效期与访问频率

## 故障排查指南
- 常见问题定位
  - StorageAccessException：查看 operation 与 key，结合日志定位具体失败点
  - S3：确认 endpoint、region、凭据、桶权限；检查 forcePathStyle 与 publicEndpoint
  - 本地：确认 basePath 是否可写；键值是否包含反斜杠或越界路径
- 行为验证
  - S3 自动创建桶：关闭 autoCreateBucket 时不应发起 headBucket/createBucket
  - 路径穿越防护：键值包含 “..” 应被拒绝
  - 预签名 URL：本地实现返回空，S3 实现应返回有效 URL

章节来源
- [S3StorageServiceTest.java:51-98](file://server/skillhub-storage/src/test/java/com/iflytek/skillhub/storage/S3StorageServiceTest.java#L51-L98)
- [LocalFileStorageServiceTest.java:84-98](file://server/skillhub-storage/src/test/java/com/iflytek/skillhub/storage/LocalFileStorageServiceTest.java#L84-L98)
- [StorageAccessException.java:6-24](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/StorageAccessException.java#L6-L24)

## 结论
存储模块通过抽象接口与多后端实现，提供了统一、可扩展且易于维护的对象存储能力。S3 实现具备完善的客户端与预签名器配置，本地实现满足开发与单机场景需求。配合标准化的元数据与异常模型，以及清晰的配置体系，能够支撑从开发到生产的多种部署形态，并为后续扩展新的存储后端提供良好基础。

## 附录
- 配置参考
  - 通用：skillhub.storage.provider、skillhub.storage.local.basePath
  - S3：skillhub.storage.s3.endpoint、skillhub.storage.s3.publicEndpoint、skillhub.storage.s3.bucket、accessKey、secretKey、region、forcePathStyle、autoCreateBucket、presignExpiry、maxConnections、connectionAcquisitionTimeout、apiCallAttemptTimeout、apiCallTimeout
- 开发与测试
  - 参考单元测试用例，验证关键行为与边界条件