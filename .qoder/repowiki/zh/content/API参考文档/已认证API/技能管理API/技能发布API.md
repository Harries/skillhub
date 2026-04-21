# 技能发布API

<cite>
**本文引用的文件**
- [SkillPublishController.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillPublishController.java)
- [SkillPackageArchiveExtractor.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/support/SkillPackageArchiveExtractor.java)
- [SkillPublishService.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillPublishService.java)
- [SkillPackageValidator.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/SkillPackageValidator.java)
- [SkillPackagePolicy.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/SkillPackagePolicy.java)
- [PrePublishValidator.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/PrePublishValidator.java)
- [NoOpPrePublishValidator.java](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/NoOpPrePublishValidator.java)
- [SkillPublishProperties.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/SkillPublishProperties.java)
- [PublishResponse.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/PublishResponse.java)
- [RateLimitInterceptor.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java)
- [use-skill-queries.ts](file://web/src/shared/hooks/use-skill-queries.ts)
- [use-publish-skill.ts](file://web/src/features/publish/use-publish-skill.ts)
- [schema.d.ts](file://web/src/api/generated/schema.d.ts)
- [SkillPublishControllerTest.java](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/controller/portal/SkillPublishControllerTest.java)
- [SkillPublishServiceTest.java](file://server/skillhub-domain/src/test/java/com/iflytek/skillhub/domain/skill/service/SkillPublishServiceTest.java)
- [SkillPackageValidatorTest.java](file://server/skillhub-domain/src/test/java/com/iflytek/skillhub/domain/skill/validation/SkillPackageValidatorTest.java)
- [03-authentication-design.md](file://docs/03-authentication-design.md)
- [authorization.md](file://document/i18n/en/docusaurus-plugin-content-docs/current/02-administration/security/authorization.md)
- [00-product-direction.md](file://docs/00-product-direction.md)
- [01-system-architecture.md](file://docs/01-system-architecture.md)
- [02-domain-model.md](file://docs/02-domain-model.md)
- [14-skill-lifecycle.md](file://docs/14-skill-lifecycle.md)
- [oss-02-core-semantic-rules.md](file://docs/oss-02-core-semantic-rules.md)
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
本文件系统性阐述技能发布API的完整实现与使用方法，覆盖以下关键主题：
- 技能包上传与Multipart文件处理
- ZIP包解析与路径规范化
- 技能元数据验证与前置校验
- 安全与合规检查（大小限制、文件类型、内容签名匹配）
- 发布前完整性检查、依赖与版本冲突检测
- 权限控制与速率限制
- 错误码定义与响应格式
- 分块上传、断点续传与进度跟踪的实现现状与建议

## 项目结构
技能发布API由三层协作构成：
- 控制层：接收HTTP请求、提取ZIP、封装参数并调用领域服务
- 领域服务：执行业务规则、存储文件、触发扫描与评审
- 校验层：结构化校验、元数据解析、扩展名与内容签名匹配

```mermaid
graph TB
subgraph "前端"
FE["Web应用<br/>FormData上传"]
end
subgraph "后端"
Ctl["SkillPublishController<br/>REST控制器"]
Ext["SkillPackageArchiveExtractor<br/>ZIP解析与限制"]
Svc["SkillPublishService<br/>发布主流程"]
Val["SkillPackageValidator<br/>包级校验"]
Policy["SkillPackagePolicy<br/>策略与白名单"]
PreVal["PrePublishValidator<br/>前置校验扩展点"]
DTO["PublishResponse<br/>响应模型"]
end
subgraph "基础设施"
Store["对象存储<br/>S3/本地"]
Scan["安全扫描服务"]
Rev["评审任务"]
RL["速率限制拦截器"]
end
FE --> Ctl
Ctl --> Ext
Ext --> Svc
Svc --> Val
Val --> Policy
Svc --> PreVal
Svc --> Store
Svc --> Scan
Svc --> Rev
Ctl --> DTO
Ctl --> RL
```

图表来源
- [SkillPublishController.java:28-91](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillPublishController.java#L28-L91)
- [SkillPackageArchiveExtractor.java:18-153](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/support/SkillPackageArchiveExtractor.java#L18-L153)
- [SkillPublishService.java:60-594](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillPublishService.java#L60-L594)
- [SkillPackageValidator.java:17-156](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/SkillPackageValidator.java#L17-L156)
- [SkillPackagePolicy.java:16-171](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/SkillPackagePolicy.java#L16-L171)
- [PrePublishValidator.java:11-20](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/PrePublishValidator.java#L11-L20)
- [PublishResponse.java:3-11](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/PublishResponse.java#L3-L11)
- [RateLimitInterceptor.java:61-89](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java#L61-L89)

章节来源
- [SkillPublishController.java:28-91](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillPublishController.java#L28-L91)
- [SkillPublishService.java:60-594](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillPublishService.java#L60-L594)

## 核心组件
- 技能发布控制器：负责接收Multipart请求、参数解析、调用领域服务并返回统一响应模型
- ZIP解析器：读取ZIP流、限制单文件与总体大小、规范化路径、剥离单一根目录
- 发布服务：执行命名空间权限校验、包级与前置校验、元数据解析、文件存储与摘要计算、构建打包包、触发扫描与评审
- 包校验器：检查必需文件、重复路径、扩展名白名单、内容签名一致性、文件数量与体积限制
- 策略常量：集中定义大小上限、文件数上限、允许扩展名集合、必需文件路径
- 前置校验扩展点：允许业务自定义发布前检查
- 速率限制：基于认证状态与分类的限流拦截
- 响应模型：标准化返回技能ID、命名空间、slug、版本、状态、文件数与总大小

章节来源
- [SkillPublishController.java:28-91](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillPublishController.java#L28-L91)
- [SkillPackageArchiveExtractor.java:18-153](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/support/SkillPackageArchiveExtractor.java#L18-L153)
- [SkillPublishService.java:60-594](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillPublishService.java#L60-L594)
- [SkillPackageValidator.java:17-156](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/SkillPackageValidator.java#L17-L156)
- [SkillPackagePolicy.java:16-171](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/SkillPackagePolicy.java#L16-L171)
- [PrePublishValidator.java:11-20](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/PrePublishValidator.java#L11-L20)
- [RateLimitInterceptor.java:61-89](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java#L61-L89)
- [PublishResponse.java:3-11](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/PublishResponse.java#L3-L11)

## 架构总览
技能发布API采用“控制器-领域服务-校验”分层设计，确保职责清晰与可测试性。

```mermaid
sequenceDiagram
participant FE as "前端"
participant CTL as "SkillPublishController"
participant EXT as "ZIP解析器"
participant SVC as "SkillPublishService"
participant VAL as "包校验器"
participant POL as "策略常量"
participant PV as "前置校验"
participant STORE as "对象存储"
participant SCAN as "安全扫描"
participant REV as "评审任务"
FE->>CTL : POST /api/v1/skills/{namespace}/publish<br/>multipart(file, visibility, confirmWarnings)
CTL->>EXT : extract(file)
EXT-->>CTL : List<PackageEntry>
CTL->>SVC : publishFromEntries(namespace, entries, visibility, roles, confirmWarnings)
SVC->>VAL : validate(entries)
VAL->>POL : 白名单/大小/数量/必需文件
VAL-->>SVC : ValidationResult
SVC->>PV : validate(context)
PV-->>SVC : ValidationResult
SVC->>STORE : 上传文件并计算SHA-256
SVC->>SCAN : 触发扫描(非自动发布)
SVC->>REV : 创建评审任务(PUBLIC/NAMESPACE_ONLY)
SVC-->>CTL : PublishResult
CTL-->>FE : ApiResponse<PublishResponse>
```

图表来源
- [SkillPublishController.java:50-89](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillPublishController.java#L50-L89)
- [SkillPackageArchiveExtractor.java:31-77](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/support/SkillPackageArchiveExtractor.java#L31-L77)
- [SkillPublishService.java:128-428](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillPublishService.java#L128-L428)
- [SkillPackageValidator.java:50-116](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/SkillPackageValidator.java#L50-L116)
- [SkillPackagePolicy.java:18-34](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/SkillPackagePolicy.java#L18-L34)
- [PrePublishValidator.java:11-20](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/PrePublishValidator.java#L11-L20)

## 详细组件分析

### 技能发布控制器（SkillPublishController）
- 负责：
  - 接收Multipart请求，解析visibility与confirmWarnings
  - 调用ZIP解析器提取PackageEntry列表
  - 调用领域服务执行发布流程
  - 统一返回ApiResponse<PublishResponse>
- 关键行为：
  - 参数校验与异常转换为DomainBadRequestException
  - 速率限制注解@RateLimit
  - 指标上报

章节来源
- [SkillPublishController.java:50-89](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillPublishController.java#L50-L89)
- [RateLimitInterceptor.java:61-89](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java#L61-L89)
- [PublishResponse.java:3-11](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/PublishResponse.java#L3-L11)

### ZIP包解析器（SkillPackageArchiveExtractor）
- 功能：
  - 读取MultipartFile为ZipInputStream
  - 逐条读取ZipEntry，跳过目录项
  - 规范化路径（相对路径、不允许逃逸、不允许驱动器前缀）
  - 单文件与总体大小限制
  - 剥离单一根目录前缀
  - 推断内容类型（基于扩展名）
- 安全要点：
  - 路径规范化与逃逸检测
  - 单文件与总体大小阈值
  - 允许扩展名白名单由策略类提供

章节来源
- [SkillPackageArchiveExtractor.java:31-153](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/support/SkillPackageArchiveExtractor.java#L31-L153)
- [SkillPackagePolicy.java:39-68](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/SkillPackagePolicy.java#L39-L68)

### 发布服务（SkillPublishService）
- 主要流程：
  - 解析命名空间、成员权限校验
  - 包级校验与前置校验
  - 元数据解析与slug生成
  - 版本冲突检测与已存在版本处理
  - 文件上传、SHA-256计算、构建打包包
  - 自动发布/私有发布/待审发布分支
  - 触发安全扫描与评审任务
  - 更新技能最新版本指针
- 关键约束：
  - SUPER_ADMIN可绕过部分权限
  - PRIVATE技能直接进入UPLOADED并标记发布时间
  - PUBLIC/NAMESPACE_ONLY进入PENDING_REVIEW并创建评审任务
  - 若存在未确认警告则抛出DomainBadRequestException

章节来源
- [SkillPublishService.java:128-428](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillPublishService.java#L128-L428)

### 包级校验器（SkillPackageValidator）
- 校验维度：
  - 必需文件：根目录必须存在SKILL.md
  - 路径规范：重复路径、逃逸路径、非法字符
  - 扩展名白名单：不在白名单的文件仅产生警告
  - 内容签名匹配：图片、PDF、SVG等二进制或文本签名校验
  - 数量与体积：单文件与总体大小限制
  - YAML元数据解析：缺失起止标记、语法错误、字段缺失等
- 返回值：ValidationResult（passed、errors、warnings）

章节来源
- [SkillPackageValidator.java:50-156](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/SkillPackageValidator.java#L50-L156)
- [SkillPackagePolicy.java:74-171](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/SkillPackagePolicy.java#L74-L171)

### 前置校验扩展点（PrePublishValidator）
- 设计：
  - 通过接口暴露上下文（entries、metadata、publisherId、namespaceId）
  - 可注入NoOp实现以跳过额外校验
- 用途：
  - 企业内可扩展的合规检查、敏感信息识别等

章节来源
- [PrePublishValidator.java:11-20](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/PrePublishValidator.java#L11-L20)
- [NoOpPrePublishValidator.java:6-12](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/NoOpPrePublishValidator.java#L6-L12)

### 配置与策略（SkillPublishProperties、SkillPackagePolicy）
- 配置项：
  - 最大文件数、单文件最大大小、包总体最大大小
  - 允许的文件扩展名集合
- 策略常量：
  - 默认阈值与白名单
  - 必需文件路径（SKILL.md）

章节来源
- [SkillPublishProperties.java:12-51](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/SkillPublishProperties.java#L12-L51)
- [SkillPackagePolicy.java:18-34](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/SkillPackagePolicy.java#L18-L34)

### 前端集成与API契约
- 前端通过FormData提交：
  - file：ZIP文件
  - visibility：PUBLIC/NAMESPACE_ONLY/PRIVATE
  - confirmWarnings：是否确认警告
- OpenAPI契约中明确file为二进制类型
- 前端使用usePublishSkill触发发布，并在成功后刷新查询缓存

章节来源
- [use-skill-queries.ts:40-53](file://web/src/shared/hooks/use-skill-queries.ts#L40-L53)
- [use-publish-skill.ts:1-7](file://web/src/features/publish/use-publish-skill.ts#L1-L7)
- [schema.d.ts:5725-5742](file://web/src/api/generated/schema.d.ts#L5725-L5742)

## 依赖关系分析

```mermaid
classDiagram
class SkillPublishController {
+publish(namespace, file, visibility, confirmWarnings)
}
class SkillPackageArchiveExtractor {
+extract(file)
}
class SkillPublishService {
+publishFromEntries(...)
+rereleasePublishedVersion(...)
}
class SkillPackageValidator {
+validate(entries)
}
class SkillPackagePolicy {
+MAX_FILE_COUNT
+MAX_SINGLE_FILE_SIZE
+MAX_TOTAL_PACKAGE_SIZE
+ALLOWED_EXTENSIONS
}
class PrePublishValidator {
+validate(context)
}
class NoOpPrePublishValidator
class SkillPublishProperties {
+getMaxFileCount()
+getMaxSingleFileSize()
+getMaxPackageSize()
+getAllowedFileExtensions()
}
class PublishResponse
SkillPublishController --> SkillPackageArchiveExtractor : "调用"
SkillPublishController --> SkillPublishService : "调用"
SkillPublishService --> SkillPackageValidator : "调用"
SkillPublishService --> PrePublishValidator : "调用"
SkillPackageValidator --> SkillPackagePolicy : "使用"
SkillPublishProperties --> SkillPackageArchiveExtractor : "提供阈值"
SkillPublishController --> PublishResponse : "返回"
```

图表来源
- [SkillPublishController.java:32-44](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/portal/SkillPublishController.java#L32-L44)
- [SkillPackageArchiveExtractor.java:25-29](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/controller/support/SkillPackageArchiveExtractor.java#L25-L29)
- [SkillPublishService.java:89-120](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillPublishService.java#L89-L120)
- [SkillPackageValidator.java:26-48](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/SkillPackageValidator.java#L26-L48)
- [SkillPackagePolicy.java:18-34](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/SkillPackagePolicy.java#L18-L34)
- [SkillPublishProperties.java:14-49](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/config/SkillPublishProperties.java#L14-L49)
- [PublishResponse.java:3-11](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/PublishResponse.java#L3-L11)

## 性能考量
- 流式读取ZIP：ZipInputStream按块读取，避免一次性加载整个包到内存
- 单文件与总体大小限制：在读取过程中实时累加，提前终止以节省资源
- SHA-256计算：逐文件计算并入库，避免重复哈希
- 打包包构建：在内存中组装ZIP，适合小到中型包；大型包建议异步或分片处理
- 存储上传：支持S3/本地存储，建议启用压缩与并发优化
- 事务与补偿：替换版本时延迟删除存储并在事务完成后补偿，降低一致性风险

[本节为通用性能讨论，无需列出章节来源]

## 故障排查指南

### 常见错误与定位
- 包无效（error.skill.publish.package.invalid）
  - 路径逃逸、重复路径、缺少SKILL.md、扩展名不在白名单、内容签名不匹配、超量或超大
- 发布前校验失败（error.skill.publish.precheck.failed）
  - 前置校验器返回错误
- 需要确认警告（error.skill.publish.precheck.confirmRequired）
  - 包含警告但未设置confirmWarnings=true
- 命名空间不可写/冻结/归档（error.namespace.*）
- 发布者不是成员（error.skill.publish.publisher.notMember）
- 技能名称冲突（error.skill.publish.nameConflict / nameConflict.private）
- 版本已存在（error.skill.version.exists）
- 技能被归档（error.skill.publish.archived）
- 速率限制（429 Too Many Requests）

章节来源
- [SkillPublishService.java:213-250](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillPublishService.java#L213-L250)
- [SkillPackageValidator.java:83-116](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/SkillPackageValidator.java#L83-L116)
- [RateLimitInterceptor.java:74-81](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java#L74-L81)

### 前端调试要点
- 确保FormData包含file、visibility、confirmWarnings
- 使用usePublishSkill触发并监听错误
- 关注429与业务错误提示

章节来源
- [use-skill-queries.ts:40-53](file://web/src/shared/hooks/use-skill-queries.ts#L40-L53)

## 结论
技能发布API通过严格的包级校验、灵活的前置校验扩展点以及完善的权限与速率限制机制，提供了安全可靠的技能发布能力。结合对象存储与安全扫描，能够支撑从私有到公开的多种发布场景。对于超大包与高并发场景，建议进一步引入分块上传与断点续传机制以提升用户体验与系统稳定性。

[本节为总结性内容，无需列出章节来源]

## 附录

### API定义与响应格式
- 端点
  - POST /api/v1/skills/{namespace}/publish
  - 请求体：multipart/form-data
    - file: ZIP文件（二进制）
    - visibility: PUBLIC/NAMESPACE_ONLY/PRIVATE
    - confirmWarnings: 是否确认警告（布尔字符串）
  - 响应：ApiResponse<PublishResponse>
    - code: 0表示成功
    - data: 包含skillId、namespace、slug、version、status、fileCount、totalSize

章节来源
- [schema.d.ts:5725-5742](file://web/src/api/generated/schema.d.ts#L5725-L5742)
- [PublishResponse.java:3-11](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/dto/PublishResponse.java#L3-L11)
- [use-skill-queries.ts:40-53](file://web/src/shared/hooks/use-skill-queries.ts#L40-L53)

### 安全与合规检查清单
- 路径规范化与逃逸检测
- 单文件与总体大小限制
- 扩展名白名单与内容签名匹配
- 必需文件（SKILL.md）存在性与元数据解析
- 前置校验扩展点（如敏感信息识别）
- 速率限制与权限控制

章节来源
- [SkillPackagePolicy.java:39-171](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/SkillPackagePolicy.java#L39-L171)
- [SkillPackageValidator.java:50-156](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/SkillPackageValidator.java#L50-L156)
- [PrePublishValidator.java:11-20](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/validation/PrePublishValidator.java#L11-L20)
- [RateLimitInterceptor.java:61-89](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/ratelimit/RateLimitInterceptor.java#L61-L89)

### 权限控制说明
- 平台角色：SUPER_ADMIN可绕过命名空间成员校验
- 命名空间角色：OWNER/ADMIN具备更高权限
- 命名空间状态：FROZEN/ARCHIVED禁止写操作
- 发布者身份：需为命名空间成员（除SUPER_ADMIN）

章节来源
- [03-authentication-design.md:388-395](file://docs/03-authentication-design.md#L388-L395)
- [authorization.md:9-16](file://document/i18n/en/docusaurus-plugin-content-docs/current/02-administration/security/authorization.md#L9-L16)
- [SkillPublishService.java:207-211](file://server/skillhub-domain/src/main/java/com/iflytek/skillhub/domain/skill/service/SkillPublishService.java#L207-L211)

### 生命周期与状态流转
- 私有技能：UPLOADED（直接发布）
- 公开/命名空间技能：PENDING_REVIEW（创建评审任务）
- 审核通过：PUBLISHED
- 审核拒绝：REJECTED
- 重新上传：覆盖或替换版本

章节来源
- [14-skill-lifecycle.md](file://docs/14-skill-lifecycle.md)
- [oss-02-core-semantic-rules.md:204-259](file://docs/oss-02-core-semantic-rules.md#L204-L259)

### 分块上传、断点续传与进度跟踪
- 当前实现：基于Multipart单次上传，未内置分块/断点续传
- 建议方案：
  - 前端：将ZIP切分为多片，逐片上传并记录进度
  - 后端：新增分片接收与合并接口，合并后再走现有发布流程
  - 进度跟踪：通过WebSocket或轮询返回当前完成百分比
  - 断点续传：记录已完成分片索引，客户端从断点继续
- 注意事项：保持与现有大小限制、扩展名白名单、内容签名匹配一致

[本节为概念性建议，无需列出章节来源]

### 测试参考
- 控制器测试：验证Multipart上传、visibility参数、警告确认标志
- 领域服务测试：验证警告确认后的发布、版本冲突处理
- 校验器测试：覆盖扩展名、内容签名、大小限制、重复路径等边界场景

章节来源
- [SkillPublishControllerTest.java:94-130](file://server/skillhub-app/src/test/java/com/iflytek/skillhub/controller/portal/SkillPublishControllerTest.java#L94-L130)
- [SkillPublishServiceTest.java:194-235](file://server/skillhub-domain/src/test/java/com/iflytek/skillhub/domain/skill/service/SkillPublishServiceTest.java#L194-L235)
- [SkillPackageValidatorTest.java:45-323](file://server/skillhub-domain/src/test/java/com/iflytek/skillhub/domain/skill/validation/SkillPackageValidatorTest.java#L45-L323)