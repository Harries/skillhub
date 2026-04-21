# 存储SPI扩展

<cite>
**本文引用的文件**
- [ObjectStorageService.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectStorageService.java)
- [LocalFileStorageService.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/LocalFileStorageService.java)
- [S3StorageService.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java)
- [StorageProperties.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/StorageProperties.java)
- [S3StorageProperties.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageProperties.java)
- [ObjectMetadata.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectMetadata.java)
- [StorageAccessException.java](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/StorageAccessException.java)
- [LocalFileStorageServiceTest.java](file://server/skillhub-storage/src/test/java/com/iflytek/skillhub/storage/LocalFileStorageServiceTest.java)
- [S3StorageServiceTest.java](file://server/skillhub-storage/src/test/java/com/iflytek/skillhub/storage/S3StorageServiceTest.java)
- [storage-spi.md](file://document/docs/04-developer/plugins/storage-spi.md)
- [application.yml](file://server/skillhub-app/src/main/resources/application.yml)
- [pom.xml](file://server/skillhub-storage/pom.xml)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [组件详解](#组件详解)
6. [依赖关系分析](#依赖关系分析)
7. [性能与优化](#性能与优化)
8. [测试策略](#测试策略)
9. [故障排除指南](#故障排除指南)
10. [结论](#结论)
11. [附录：自定义存储适配器开发指南](#附录自定义存储适配器开发指南)

## 简介
本文件系统性阐述 SkillHub 的存储 SPI（Storage Service Provider Interface）扩展，围绕对象存储抽象接口与两种内置实现（本地文件存储与 S3/MinIO 对象存储）进行深入解析，并提供自定义存储后端的开发指南、配置参数说明、测试策略、性能优化建议与故障排除方法。目标是帮助开发者在不改变上层业务逻辑的前提下，快速接入或替换任意兼容的对象存储后端。

## 项目结构
存储模块位于 server/skillhub-storage，包含以下关键文件：
- 抽象接口与数据模型：ObjectStorageService、ObjectMetadata、StorageAccessException
- 内置实现：LocalFileStorageService、S3StorageService
- 配置模型：StorageProperties、S3StorageProperties
- 测试用例：LocalFileStorageServiceTest、S3StorageServiceTest
- 文档：storage-spi.md
- 应用配置：application.yml
- 依赖：pom.xml（引入 AWS SDK S3 与 Apache HTTP 客户端）

```mermaid
graph TB
subgraph "存储模块"
A["ObjectStorageService<br/>对象存储抽象接口"]
B["LocalFileStorageService<br/>本地文件实现"]
C["S3StorageService<br/>S3/MinIO 实现"]
D["ObjectMetadata<br/>对象元数据"]
E["StorageAccessException<br/>统一异常"]
F["StorageProperties<br/>通用配置"]
G["S3StorageProperties<br/>S3专属配置"]
end
A --> B
A --> C
C --> G
B --> F
C --> E
B --> E
D --> A
```

图表来源
- [ObjectStorageService.java:1-19](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectStorageService.java#L1-L19)
- [LocalFileStorageService.java:1-95](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/LocalFileStorageService.java#L1-L95)
- [S3StorageService.java:1-186](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java#L1-L186)
- [ObjectMetadata.java:1-9](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectMetadata.java#L1-L9)
- [StorageAccessException.java:1-25](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/StorageAccessException.java#L1-L25)
- [StorageProperties.java:1-23](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/StorageProperties.java#L1-L23)
- [S3StorageProperties.java:1-52](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageProperties.java#L1-L52)

章节来源
- [storage-spi.md:1-55](file://document/docs/04-developer/plugins/storage-spi.md#L1-L55)
- [application.yml:92-109](file://server/skillhub-app/src/main/resources/application.yml#L92-L109)

## 核心组件
- 对象存储抽象接口：定义统一的对象存取能力，屏蔽底层实现差异。
- 本地文件实现：面向开发与单机部署，提供原子写入、路径安全校验与基础元数据读取。
- S3/MinIO 实现：基于 AWS SDK 构建 S3 客户端与预签名下载器，支持桶自动创建、路径/主机风格 URL、连接池与超时控制。
- 配置模型：通过 Spring Boot 配置绑定，分别提供通用与 S3 专属配置项。
- 异常模型：统一包装底层异常，携带操作名与键值上下文，便于定位问题。

章节来源
- [ObjectStorageService.java:10-18](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectStorageService.java#L10-L18)
- [LocalFileStorageService.java:18-25](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/LocalFileStorageService.java#L18-L25)
- [S3StorageService.java:30-40](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java#L30-L40)
- [StorageProperties.java:6-22](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/StorageProperties.java#L6-L22)
- [S3StorageProperties.java:8-51](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageProperties.java#L8-L51)
- [StorageAccessException.java:6-24](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/StorageAccessException.java#L6-L24)

## 架构总览
存储 SPI 将“业务调用”与“具体存储实现”解耦。通过条件化注解与配置属性动态选择实现；S3 实现支持桶存在性检查与自动创建；本地实现提供路径遍历防护与原子落盘。

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant SPI as "ObjectStorageService"
participant Impl as "具体实现(本地/S3)"
participant Meta as "ObjectMetadata"
Caller->>SPI : "putObject(key,data,size,contentType)"
SPI->>Impl : "转发调用"
Impl-->>Caller : "成功/抛出StorageAccessException"
Caller->>SPI : "getObject(key)"
SPI->>Impl : "转发调用"
Impl-->>Caller : "返回InputStream"
Caller->>SPI : "exists/getMetadata/generatePresignedUrl"
SPI->>Impl : "转发调用"
Impl-->>Caller : "布尔/元数据/预签名URL"
```

图表来源
- [ObjectStorageService.java:11-17](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectStorageService.java#L11-L17)
- [LocalFileStorageService.java:31-80](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/LocalFileStorageService.java#L31-L80)
- [S3StorageService.java:104-184](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java#L104-L184)

## 组件详解

### 抽象接口：ObjectStorageService
- 能力范围：上传、下载、删除单个/批量、存在性判断、元数据查询、生成预签名下载链接。
- 设计要点：以键值定位对象，以流式输入输出提升大文件处理效率；预签名链接支持可选的下载文件名与过期时间。

章节来源
- [ObjectStorageService.java:10-18](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectStorageService.java#L10-L18)

### 本地文件存储：LocalFileStorageService
- 启动条件：当配置属性 skillhub.storage.provider 为 local 或未显式设置时生效。
- 原子写入：先写临时文件再原子替换，避免部分写入。
- 路径安全：拒绝反斜杠键名，对键进行规范化并校验是否位于基目录内。
- 元数据：读取文件大小、探测 MIME 类型、最后修改时间。
- 预签名：返回空值（本地不可直接生成可下载链接）。

```mermaid
flowchart TD
Start(["putObject入口"]) --> Resolve["解析键并校验路径安全"]
Resolve --> Mkdir["创建父目录"]
Mkdir --> WriteTmp["写入临时文件(.tmp)"]
WriteTmp --> Move["原子移动覆盖原文件"]
Move --> End(["完成"])
Err(["IO异常"]) --> Throw["抛出StorageAccessException"]
Move --> |异常| Err
```

图表来源
- [LocalFileStorageService.java:31-42](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/LocalFileStorageService.java#L31-L42)
- [LocalFileStorageService.java:82-93](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/LocalFileStorageService.java#L82-L93)

章节来源
- [LocalFileStorageService.java:18-25](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/LocalFileStorageService.java#L18-L25)
- [LocalFileStorageService.java:31-80](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/LocalFileStorageService.java#L31-L80)
- [LocalFileStorageService.java:82-93](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/LocalFileStorageService.java#L82-L93)

### S3/MinIO 存储：S3StorageService
- 启动条件：当配置属性 skillhub.storage.provider=s3 时生效。
- 客户端构建：按配置设置区域、凭据、路径风格、连接池与超时；可选覆盖 endpoint/publicEndpoint。
- 桶准备：首次访问前按需检测并创建桶（受 autoCreateBucket 控制）。
- 预签名：根据 forcePathStyle 选择路径/主机风格 URL；支持指定下载文件名与过期时间。
- 批量删除：将多个键封装为 ObjectIdentifier 列表一次性删除。

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant Svc as "S3StorageService"
participant S3 as "S3Client"
participant Pre as "S3Presigner"
Caller->>Svc : "putObject(key,data,size,contentType)"
Svc->>Svc : "ensureBucketPrepared()"
Svc->>S3 : "putObject(...)"
S3-->>Svc : "响应"
Svc-->>Caller : "完成"
Caller->>Svc : "generatePresignedUrl(key,expiry,downloadFilename)"
Svc->>Pre : "presignGetObject(...)"
Pre-->>Svc : "PresignedGetObjectRequest"
Svc-->>Caller : "URL字符串"
```

图表来源
- [S3StorageService.java:42-51](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java#L42-L51)
- [S3StorageService.java:85-102](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java#L85-L102)
- [S3StorageService.java:162-184](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java#L162-L184)

章节来源
- [S3StorageService.java:30-40](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java#L30-L40)
- [S3StorageService.java:53-83](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java#L53-L83)
- [S3StorageService.java:85-102](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java#L85-L102)
- [S3StorageService.java:104-184](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java#L104-L184)

### 配置模型：StorageProperties 与 S3StorageProperties
- 通用配置（StorageProperties）
  - provider：默认 local，可切换到 s3
  - local.basePath：本地存储根目录，默认 ./data/storage
- S3 配置（S3StorageProperties）
  - endpoint/publicEndpoint：服务端点与公开端点
  - bucket/accessKey/secretKey/region：桶名与鉴权信息
  - forcePathStyle/autoCreateBucket：路径风格与桶自动创建
  - presignExpiry/maxConnections/connectionAcquisitionTimeout/apiCall*：预签名有效期与连接/超时策略

章节来源
- [StorageProperties.java:8-22](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/StorageProperties.java#L8-L22)
- [S3StorageProperties.java:10-51](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageProperties.java#L10-L51)
- [application.yml:92-109](file://server/skillhub-app/src/main/resources/application.yml#L92-L109)

### 数据模型与异常
- ObjectMetadata：size、contentType、lastModified
- StorageAccessException：标准化异常，记录 operation 与 key，便于日志与监控定位

章节来源
- [ObjectMetadata.java:8](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectMetadata.java#L8)
- [StorageAccessException.java:6-24](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/StorageAccessException.java#L6-L24)

## 依赖关系分析
- 外部依赖：AWS SDK S3 与 Apache HTTP 客户端，用于 S3 客户端与预签名器构建。
- 条件化装配：通过 @ConditionalOnProperty 动态选择实现；默认 local，显式设置为 s3 时启用 S3 实现。
- 运行时配置：application.yml 提供环境变量映射，支持覆盖默认值。

```mermaid
graph LR
POM["pom.xml 依赖"] --> S3SDK["software.amazon.awssdk:s3"]
POM --> APACHE["software.amazon.awssdk:apache-client"]
APPYML["application.yml"] --> CFG["配置绑定"]
CFG --> SP["StorageProperties"]
CFG --> SSP["S3StorageProperties"]
SP --> LFS["LocalFileStorageService"]
SSP --> S3S["S3StorageService"]
```

图表来源
- [pom.xml:24-32](file://server/skillhub-storage/pom.xml#L24-L32)
- [application.yml:92-109](file://server/skillhub-app/src/main/resources/application.yml#L92-L109)
- [StorageProperties.java:6-22](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/StorageProperties.java#L6-L22)
- [S3StorageProperties.java:8-51](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageProperties.java#L8-L51)

章节来源
- [pom.xml:14-37](file://server/skillhub-storage/pom.xml#L14-L37)
- [application.yml:92-109](file://server/skillhub-app/src/main/resources/application.yml#L92-L109)

## 性能与优化
- 连接与超时
  - S3 实现支持最大连接数、连接获取超时、单次调用尝试超时与整体调用超时，建议结合吞吐与延迟目标调整。
- 预签名下载
  - 合理设置 presignExpiry，避免过短导致频繁重新签名，过长增加泄露风险。
- 本地存储
  - 使用原子移动减少碎片；确保磁盘空间与权限充足；必要时将 basePath 指向高性能磁盘。
- 批量删除
  - S3 实现支持批量删除，减少网络往返；注意键列表大小限制与错误隔离。

章节来源
- [S3StorageProperties.java:19-23](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageProperties.java#L19-L23)
- [S3StorageService.java:131-140](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java#L131-L140)

## 测试策略
- 本地实现测试
  - 覆盖 put/get/exist/delete/deleteObjects/getMetadata/路径穿越防护/预签名返回空等场景。
- S3 实现测试
  - 覆盖路径/主机风格预签名 URL、禁用桶探查、自动创建桶仅执行一次、批量删除不触发桶探查等行为。
- 建议
  - 使用内存/模拟 S3 环境（如 LocalStack）进行集成测试；对异常路径（网络抖动、鉴权失败）进行断言。

章节来源
- [LocalFileStorageServiceTest.java:37-109](file://server/skillhub-storage/src/test/java/com/iflytek/skillhub/storage/LocalFileStorageServiceTest.java#L37-L109)
- [S3StorageServiceTest.java:34-154](file://server/skillhub-storage/src/test/java/com/iflytek/skillhub/storage/S3StorageServiceTest.java#L34-L154)

## 故障排除指南
- 本地路径遍历
  - 现象：抛出非法参数异常
  - 原因：键名包含反斜杠或越界访问
  - 处理：修正键命名规范，确保只使用正斜杠与相对路径
- S3 桶不存在
  - 现象：首次写入报错或桶探查失败
  - 处理：开启 autoCreateBucket 或手动创建桶；确认 endpoint/publicEndpoint 与 region 正确
- 预签名 URL 不可用
  - 现象：本地实现返回空；S3 实现返回空或签名失败
  - 处理：本地实现即为预期；S3 检查公有端点、路径风格与签名时长
- 连接/超时问题
  - 现象：PUT/GET 超时或连接池耗尽
  - 处理：增大 maxConnections，缩短超时时间，优化网络与服务端配置

章节来源
- [LocalFileStorageService.java:82-93](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/LocalFileStorageService.java#L82-L93)
- [S3StorageService.java:85-102](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java#L85-L102)
- [S3StorageService.java:162-184](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java#L162-L184)
- [S3StorageProperties.java:19-23](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageProperties.java#L19-L23)

## 结论
存储 SPI 通过统一接口与条件化实现，实现了对象存储的高可插拔性。本地实现适合开发与单机部署，S3 实现则满足多租户与生产级需求。配合完善的配置、异常与测试体系，开发者可以快速扩展新的存储后端或迁移现有方案。

## 附录：自定义存储适配器开发指南
- 实现步骤
  - 实现 ObjectStorageService 接口的所有方法
  - 使用 @Service 注册为 Spring Bean
  - 使用 @ConditionalOnProperty(name = "skillhub.storage.provider", havingValue = "your-provider") 指定激活条件
  - 在 application.yml 中设置 provider 为你的实现名称
- 关键点
  - 原子写入与幂等删除
  - 键命名规范与路径安全校验
  - 元数据一致性（size/contentType/lastModified）
  - 预签名下载策略（若支持）
  - 异常包装：捕获底层异常并以 StorageAccessException 抛出，保留 operation 与 key
- 配置扩展
  - 如需额外配置，新增 Properties 类并使用 @ConfigurationProperties(prefix = "skillhub.storage.your-provider")，在 application.yml 中添加对应键值
- 示例参考
  - 参考本地实现与 S3 实现的关键流程与异常处理模式

章节来源
- [ObjectStorageService.java:10-18](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/ObjectStorageService.java#L10-L18)
- [LocalFileStorageService.java:18-25](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/LocalFileStorageService.java#L18-L25)
- [S3StorageService.java:30-40](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/S3StorageService.java#L30-L40)
- [StorageAccessException.java:6-24](file://server/skillhub-storage/src/main/java/com/iflytek/skillhub/storage/StorageAccessException.java#L6-L24)
- [application.yml:92-109](file://server/skillhub-app/src/main/resources/application.yml#L92-L109)