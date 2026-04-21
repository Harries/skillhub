# 故障排除与FAQ

<cite>
**本文引用的文件**
- [README.md](file://README.md)
- [README_zh.md](file://README_zh.md)
- [故障排查.md](file://document/docs/05-reference/troubleshooting.md)
- [故障排查（英文）.md](file://document/i18n/en/docusaurus-plugin-content-docs/current/05-reference/troubleshooting.md)
- [常见问题.md](file://document/docs/05-reference/faq.md)
- [常见问题（英文）.md](file://document/i18n/en/docusaurus-plugin-content-docs/current/05-reference/faq.md)
- [GlobalExceptionHandler.java](file://server/skillhub-app/src/main/java/com/iflytek/skillhub/exception/GlobalExceptionHandler.java)
- [RequestLoggingFilterTest.java](file://server/skillhub-app/src/test/java/com/iflytek/seed/skillhub/filter/RequestLoggingFilterTest.java)
- [WebClientHttpClient.java](file://server/skillhub-infra/src/main/java/com/iflytek/seed/skillhub/infra/http/WebClientHttpClient.java)
- [docker-compose.monitoring.yml](file://monitoring/docker-compose.monitoring.yml)
- [prometheus.yml](file://monitoring/prometheus.yml)
- [smoke-test.sh](file://scripts/smoke-test.sh)
- [verify-scanner.sh](file://scripts/verify-scanner.sh)
- [governance-smoke-test.sh](file://scripts/governance-smoke-test.sh)
- [namespace-smoke-test.sh](file://scripts/namespace-smoke-test.sh)
- [HealthControllerTest.java](file://server/skillhub-app/src/test/java/com/seed/skillhub/controller/HealthControllerTest.java)
- [SkillScannerConfig.java](file://server/skillhub-app/src/main/java/com/seed/skillhub/config/SkillScannerConfig.java)
- [SMTP 密码重置邮件配置.md](file://docs/19-smtp-password-reset-email-setup.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向使用 SkillHub 的管理员与用户，提供系统性的故障排除与常见问题解答。内容涵盖安装部署问题、功能使用问题、配置错误、日志分析、性能检查、网络连通性测试、错误信息解读与修复步骤、性能优化建议、社区支持与问题反馈流程、版本更新信息以及紧急情况下的应急处理与数据恢复指南。

## 项目结构
SkillHub 采用前后端分离架构，后端为 Spring Boot 多模块工程，前端为 React/Vite 应用，配合 Docker Compose/Kubernetes 进行部署，并提供 Prometheus/Grafana 监控与冒烟测试脚本。

```mermaid
graph TB
subgraph "前端"
WEB["React 前端<br/>Vite 构建"]
end
subgraph "后端"
APP["Spring Boot 应用<br/>多模块: app/domain/auth/search/storage/infra"]
INFRA["基础设施层<br/>HTTP 客户端/扫描器"]
AUTH["认证与会话<br/>RBAC/JWT"]
SEARCH["全文检索<br/>PostgreSQL"]
STORE["对象存储<br/>S3/MinIO"]
end
subgraph "基础设施"
DB["PostgreSQL 16"]
REDIS["Redis 7"]
MON["Prometheus + Grafana"]
end
WEB --> APP
APP --> AUTH
APP --> SEARCH
APP --> STORE
APP --> DB
APP --> REDIS
APP -. 监控 .-> MON
```

图表来源
- [README.md:339-364](file://README.md#L339-L364)
- [README_zh.md:250-293](file://README_zh.md#L250-L293)

章节来源
- [README.md:339-364](file://README.md#L339-L364)
- [README_zh.md:250-293](file://README_zh.md#L250-L293)

## 核心组件
- 全局异常处理器：统一将业务、认证、领域与基础设施异常转换为标准 JSON 错误响应，并记录日志与指标。
- 请求日志过滤器：对请求/响应进行摘要与脱敏记录，避免敏感信息泄露。
- 健康检查与冒烟测试：提供 /actuator/health、/actuator/prometheus 与多条端到端冒烟测试脚本。
- 监控与告警：Prometheus 抓取后端 /actuator/prometheus，Grafana 展示关键指标。
- 存储访问异常：对象存储不可用时返回 503 并记录操作类型与键值。

章节来源
- [GlobalExceptionHandler.java:27-155](file://server/skillhub-app/src/main/java/com/iflytek/seed/skillhub/exception/GlobalExceptionHandler.java#L27-L155)
- [RequestLoggingFilterTest.java:37-98](file://server/skillhub-app/src/test/java/com/iflytek/seed/skillhub/filter/RequestLoggingFilterTest.java#L37-L98)
- [docker-compose.monitoring.yml:1-18](file://monitoring/docker-compose.monitoring.yml#L1-L18)
- [prometheus.yml:1-11](file://monitoring/prometheus.yml#L1-L11)
- [smoke-test.sh:1-195](file://scripts/smoke-test.sh#L1-L195)

## 架构总览
后端通过 Nginx/Ingress 对外暴露 REST API，前端通过 API 客户端与后端交互；认证采用 JWT 与会话机制，搜索基于 PostgreSQL 全文检索，存储支持本地与 S3/MinIO。

```mermaid
graph TB
CLIENT["浏览器/CLI/Agent"] --> NGINX["Nginx/Ingress"]
NGINX --> API["Spring Boot API"]
API --> AUTH["认证/会话"]
API --> DOMAIN["领域服务"]
API --> DB["PostgreSQL"]
API --> REDIS["Redis"]
API --> OBJ["对象存储 S3/MinIO"]
MON["Prometheus/Grafana"] --> API
```

图表来源
- [README.md:340-364](file://README.md#L340-L364)
- [README_zh.md:250-293](file://README_zh.md#L250-L293)

章节来源
- [README.md:340-364](file://README.md#L340-L364)
- [README_zh.md:250-293](file://README_zh.md#L250-L293)

## 详细组件分析

### 全局异常处理与错误响应
- 统一错误渲染：针对本地化异常、认证流程异常、领域异常、通用异常分别映射到标准 JSON 错误体。
- SSE 超时特殊处理：SSE 请求超时返回无内容，非 SSE 返回 408。
- 存储访问异常：记录操作类型、键值、用户 ID，并返回 503。
- 未捕获异常：记录请求上下文并返回 500。

```mermaid
sequenceDiagram
participant C as "客户端"
participant H as "GlobalExceptionHandler"
participant S as "存储服务"
participant L as "日志/指标"
C->>S : "读取/写入对象存储"
S-->>C : "抛出存储访问异常"
C->>H : "进入全局异常处理器"
H->>L : "记录警告日志(含操作/键/用户)"
H-->>C : "返回 503 错误响应"
```

图表来源
- [GlobalExceptionHandler.java:98-113](file://server/skillhub-app/src/main/java/com/iflytek/seed/skillhub/exception/GlobalExceptionHandler.java#L98-L113)

章节来源
- [GlobalExceptionHandler.java:27-155](file://server/skillhub-app/src/main/java/com/iflytek/seed/skillhub/exception/GlobalExceptionHandler.java#L27-L155)

### 请求日志与脱敏
- 日志摘要：记录方法、路径、状态码、远端地址等核心字段。
- 脱敏策略：对敏感请求目标进行脱敏，避免日志泄露。
- 体积控制：长请求体截断，避免日志膨胀。

```mermaid
flowchart TD
Start(["进入过滤器"]) --> SkipActuator["跳过 /actuator 路径"]
SkipActuator --> Extract["提取方法/路径/状态码/IP"]
Extract --> Sanitize["脱敏请求目标"]
Sanitize --> Truncate["截断长请求体"]
Truncate --> Log["输出摘要日志"]
Log --> End(["完成"])
```

图表来源
- [RequestLoggingFilterTest.java:37-98](file://server/skillhub-app/src/test/java/com/iflytek/seed/skillhub/filter/RequestLoggingFilterTest.java#L37-L98)

章节来源
- [RequestLoggingFilterTest.java:37-98](file://server/skillhub-app/src/test/java/com/iflytek/seed/skillhub/filter/RequestLoggingFilterTest.java#L37-L98)

### 健康检查与冒烟测试
- 健康检查：/api/v1/health 返回 UP，附带 CSP 头。
- 冒烟测试：覆盖健康端点、指标端点、命名空间 API、会话认证、密码变更、登出、管理员标签管理等关键路径。
- 扫描器验证：/health、/analyzers、/scan-upload 健康与上传验证。

```mermaid
sequenceDiagram
participant T as "冒烟测试脚本"
participant API as "后端 API"
participant DB as "数据库/缓存"
T->>API : "GET /actuator/health"
API-->>T : "200 OK"
T->>API : "GET /actuator/prometheus"
API-->>T : "200 OK"
T->>API : "POST /api/v1/auth/local/register"
API-->>T : "200 OK"
T->>API : "POST /api/v1/auth/local/change-password"
API-->>T : "200 OK"
T->>API : "POST /api/v1/auth/logout"
API-->>T : "302/200/204"
T->>API : "GET /api/v1/admin/labels"
API-->>T : "200 OK"
```

图表来源
- [smoke-test.sh:1-195](file://scripts/smoke-test.sh#L1-L195)
- [HealthControllerTest.java:15-34](file://server/skillhub-app/src/test/java/com/seed/skillhub/controller/HealthControllerTest.java#L15-L34)

章节来源
- [smoke-test.sh:1-195](file://scripts/smoke-test.sh#L1-L195)
- [HealthControllerTest.java:15-34](file://server/skillhub-app/src/test/java/com/seed/skillhub/controller/HealthControllerTest.java#L15-L34)

### 监控与指标采集
- Prometheus 抓取后端 /actuator/prometheus。
- Grafana 默认凭据 admin/admin，依赖 Prometheus 数据源。

```mermaid
graph LR
PROM["Prometheus"] --> |抓取| BE["后端 /actuator/prometheus"]
GRAF["Grafana"] --> |数据源| PROM
```

图表来源
- [docker-compose.monitoring.yml:1-18](file://monitoring/docker-compose.monitoring.yml#L1-L18)
- [prometheus.yml:1-11](file://monitoring/prometheus.yml#L1-L11)

章节来源
- [docker-compose.monitoring.yml:1-18](file://monitoring/docker-compose.monitoring.yml#L1-L18)
- [prometheus.yml:1-11](file://monitoring/prometheus.yml#L1-L11)

### 存储访问与扫描器健康检查
- 存储访问异常：当对象存储不可用时，返回 503，记录操作类型与键值。
- 扫描器健康检查：/health、/analyzers、/scan-upload 三步验证，支持样本包上传 smoke test。

```mermaid
sequenceDiagram
participant APP as "后端应用"
participant SC as "扫描器"
APP->>SC : "健康检查 /health"
SC-->>APP : "200 OK"
APP->>SC : "分析器清单 /analyzers"
SC-->>APP : "200 OK 或跳过"
APP->>SC : "上传扫描 /scan-upload"
SC-->>APP : "返回 scan_id"
```

图表来源
- [WebClientHttpClient.java:86-98](file://server/skillhub-infra/src/main/java/com/iflytek/seed/skillhub/infra/http/WebClientHttpClient.java#L86-L98)
- [verify-scanner.sh:1-49](file://scripts/verify-scanner.sh#L1-L49)

章节来源
- [WebClientHttpClient.java:86-98](file://server/skillhub-infra/src/main/java/com/iflytek/seed/skillhub/infra/http/WebClientHttpClient.java#L86-L98)
- [verify-scanner.sh:1-49](file://scripts/verify-scanner.sh#L1-L49)

### SMTP 与邮件健康检查
- 默认不将 SMTP 连通性纳入健康检查，避免因外部邮件服务不稳定导致整体健康失败。
- 如需纳入，可启用管理端健康检查开关。
- 证书链校验失败时，可在本地调试阶段临时信任特定主机，生产建议使用规范 CA 证书链或导入企业 CA。

章节来源
- [SMTP 密码重置邮件配置.md:284-318](file://docs/19-smtp-password-reset-email-setup.md#L284-L318)

## 依赖关系分析
- 后端模块解耦：app/domain/auth/search/storage/infra 各司其职，通过接口与依赖注入协作。
- 外部依赖：PostgreSQL、Redis、对象存储、Prometheus/Grafana。
- 健康检查依赖：/actuator/health、/actuator/prometheus、扫描器 /health 与 /scan-upload。

```mermaid
graph TB
APP["app"] --> DOMAIN["domain"]
APP --> AUTH["auth"]
APP --> SEARCH["search"]
APP --> STORE["storage"]
APP --> INFRA["infra"]
INFRA --> HTTP["HTTP 客户端"]
INFRA --> SCANNER["扫描器"]
APP --> DB["PostgreSQL"]
APP --> REDIS["Redis"]
MON["Prometheus/Grafana"] --> APP
```

图表来源
- [README.md:366-371](file://README.md#L366-L371)
- [README_zh.md:269-293](file://README_zh.md#L269-L293)

章节来源
- [README.md:366-371](file://README.md#L366-L371)
- [README_zh.md:269-293](file://README_zh.md#L269-L293)

## 性能考量
- 搜索性能：当前使用 PostgreSQL 全文检索，建议在高负载场景评估迁移至 Elasticsearch（未来版本规划）。
- 下载性能：检查对象存储配置与网络带宽，确认 S3/MinIO 连接参数与网络延迟。
- 指标采集：通过 Prometheus 抓取 /actuator/prometheus，结合 Grafana 观察关键指标（QPS、P95/P99、GC、连接池）。
- 扫描器超时：合理配置扫描器连接与读取超时，避免长时间阻塞影响用户体验。

章节来源
- [故障排查.md:42-53](file://document/docs/05-reference/troubleshooting.md#L42-L53)
- [故障排查（英文）.md:42-53](file://document/i18n/en/docusaurus-plugin-content-docs/current/05-reference/troubleshooting.md#L42-L53)
- [docker-compose.monitoring.yml:1-18](file://monitoring/docker-compose.monitoring.yml#L1-L18)
- [prometheus.yml:1-11](file://monitoring/prometheus.yml#L1-L11)
- [SkillScannerConfig.java:29-52](file://server/skillhub-app/src/main/java/com/seed/skillhub/config/SkillScannerConfig.java#L29-L52)

## 故障排除指南

### 一、安装部署问题
- 服务无法启动
  - 检查容器状态与服务日志
  - 校验环境变量与端口占用
  - 常见原因：端口冲突、数据库/Redis 连接失败、环境变量缺失
- HTTPS 配置
  - 建议通过反向代理（Nginx/Ingress）终止 TLS
- 端口与入口
  - 修改 .env.release 中的端口配置
  - 生产环境务必配置 SKILLHUB_PUBLIC_BASE_URL，确保 CLI 与 Agent 正确显示 URL
- 数据库备份
  - 使用 PostgreSQL 标准备份工具（pg_dump）

章节来源
- [故障排查.md:9-24](file://document/docs/05-reference/troubleshooting.md#L9-L24)
- [故障排查（英文）.md:9-24](file://document/i18n/en/docusaurus-plugin-content-docs/current/05-reference/troubleshooting.md#L9-L24)
- [常见问题.md:9-22](file://document/docs/05-reference/faq.md#L9-L22)
- [常见问题（英文）.md:9-22](file://document/i18n/en/docusaurus-plugin-content-docs/current/05-reference/faq.md#L9-L22)
- [README.md:201-211](file://README.md#L201-L211)
- [README_zh.md:183-193](file://README_zh.md#L183-L193)

### 二、功能使用问题
- 技能包上传失败
  - 检查文件大小、文件类型、是否包含 SKILL.md、frontmatter 格式
  - 查看服务端日志定位具体错误
- 认证失败
  - 校验 OAuth 配置与回调地址
  - 确认 SKILLHUB_PUBLIC_BASE_URL 配置正确
- 管理员密码重置
  - 通过环境变量重新配置首登管理员，或直接操作数据库
- 标签管理
  - 使用冒烟测试脚本验证管理员标签创建/列出/删除流程

章节来源
- [故障排查.md:25-33](file://document/docs/05-reference/troubleshooting.md#L25-L33)
- [故障排查（英文）.md:25-33](file://document/i18n/en/docusaurus-plugin-content-docs/current/05-reference/troubleshooting.md#L25-L33)
- [常见问题.md:23-36](file://document/docs/05-reference/faq.md#L23-L36)
- [常见问题（英文）.md:23-36](file://document/i18n/en/docusaurus-plugin-content-docs/current/05-reference/faq.md#L23-L36)
- [governance-smoke-test.sh:1-75](file://scripts/governance-smoke-test.sh#L1-L75)
- [namespace-smoke-test.sh:1-70](file://scripts/namespace-smoke-test.sh#L1-L70)

### 三、配置错误
- 环境变量缺失或错误
  - 校验 .env.release 与 Docker Compose/Kubernetes Secret
- 对象存储配置
  - 确认 S3/MinIO 端点、凭证、桶名、区域
- 认证与会话
  - JWT 密钥、会话超时、OAuth Provider 配置
- 邮件服务
  - SMTP 连通性与证书链校验问题，必要时启用健康检查开关

章节来源
- [README_zh.md:205-229](file://README_zh.md#L205-L229)
- [SMTP 密码重置邮件配置.md:284-318](file://docs/19-smtp-password-reset-email-setup.md#L284-L318)

### 四、日志分析
- 后端日志
  - 使用 docker compose logs <service> 查看容器日志
  - 关注全局异常处理器记录的错误码、请求路径、用户 ID
- 请求日志
  - 过滤器会记录方法、路径、状态码、远端 IP，长请求体自动截断
- 健康检查
  - /actuator/health 返回 UP，/actuator/prometheus 提供指标

章节来源
- [GlobalExceptionHandler.java:128-155](file://server/skillhub-app/src/main/java/com/iflytek/seed/skillhub/exception/GlobalExceptionHandler.java#L128-L155)
- [RequestLoggingFilterTest.java:37-98](file://server/skillhub-app/src/test/java/com/iflytek/seed/skillhub/filter/RequestLoggingFilterTest.java#L37-L98)
- [HealthControllerTest.java:15-34](file://server/skillhub-app/src/test/java/com/seed/skillhub/controller/HealthControllerTest.java#L15-L34)

### 五、性能检查
- 指标采集
  - Prometheus 抓取 /actuator/prometheus，Grafana 默认账号 admin/admin
- 搜索性能
  - 检查 PostgreSQL 全文索引；考虑升级到 Elasticsearch（未来版本）
- 下载性能
  - 检查对象存储配置与网络带宽
- 扫描器性能
  - 调整连接池与超时参数，避免长时间阻塞

章节来源
- [docker-compose.monitoring.yml:1-18](file://monitoring/docker-compose.monitoring.yml#L1-L18)
- [prometheus.yml:1-11](file://monitoring/prometheus.yml#L1-L11)
- [故障排查.md:42-53](file://document/docs/05-reference/troubleshooting.md#L42-L53)
- [故障排查（英文）.md:42-53](file://document/i18n/en/docusaurus-plugin-content-docs/current/05-reference/troubleshooting.md#L42-L53)
- [SkillScannerConfig.java:29-52](file://server/skillhub-app/src/main/java/com/seed/skillhub/config/SkillScannerConfig.java#L29-L52)

### 六、网络连通性测试
- 健康检查
  - curl -fsS http(s)://<host>:<port>/actuator/health
- 扫描器
  - curl -fsS http(s)://<scanner>:<port>/health
  - curl -fsS http(s)://<scanner>:<port>/analyzers
  - POST /scan-upload 上传样本包验证
- 冒烟测试
  - 使用 smoke-test.sh 覆盖关键 API 路径

章节来源
- [verify-scanner.sh:1-49](file://scripts/verify-scanner.sh#L1-L49)
- [smoke-test.sh:1-195](file://scripts/smoke-test.sh#L1-L195)

### 七、错误信息解读与修复步骤
- 认证失败
  - 检查 OAuth 回调地址与 SKILLHUB_PUBLIC_BASE_URL
- API 调用错误
  - 查看全局异常处理器返回的错误码与消息码，结合日志定位
- 存储访问问题
  - 对象存储不可用返回 503，记录操作类型与键值，检查 S3/MinIO 配置与网络

章节来源
- [故障排查.md:34-41](file://document/docs/05-reference/troubleshooting.md#L34-L41)
- [故障排查（英文）.md:34-41](file://document/i18n/en/docusaurus-plugin-content-docs/current/05-reference/troubleshooting.md#L34-L41)
- [GlobalExceptionHandler.java:98-113](file://server/skillhub-app/src/main/java/com/iflytek/seed/skillhub/exception/GlobalExceptionHandler.java#L98-L113)

### 八、性能优化建议
- 数据库查询优化
  - 为常用查询建立索引，优化全文检索 SQL
- 缓存策略
  - 利用 Redis 缓存热点数据与会话，降低数据库压力
- 资源调优
  - 调整 JVM 堆大小、连接池大小与超时参数
  - 使用反向代理压缩与缓存静态资源

章节来源
- [README_zh.md:269-293](file://README_zh.md#L269-L293)
- [SkillScannerConfig.java:29-52](file://server/skillhub-app/src/main/java/com/seed/skillhub/config/SkillScannerConfig.java#L29-L52)

### 九、社区支持与问题反馈
- 社区讨论：GitHub Discussions
- Bug 报告：GitHub Issues
- 微信企业群：提供技术支持与交流

章节来源
- [README.md:440-447](file://README.md#L440-L447)
- [README_zh.md:372-379](file://README_zh.md#L372-L379)

### 十、版本更新信息
- 变更日志：参考资料页提供版本历史链接

章节来源
- [故障排查.md:61-64](file://document/docs/05-reference/troubleshooting.md#L61-L64)
- [故障排查（英文）.md:61-64](file://document/i18n/en/docusaurus-plugin-content-docs/current/05-reference/troubleshooting.md#L61-L64)

### 十一、紧急情况与应急处理
- 服务不可用
  - 使用冒烟测试快速验证关键路径
  - 查看 /actuator/health 与 /actuator/prometheus
- 存储不可用
  - 全局异常处理器返回 503，记录操作类型与键值，隔离问题并回滚变更
- 数据库/缓存异常
  - 检查连接参数与网络，必要时降级或切换到只读模式
- 邮件服务异常
  - 临时禁用邮件健康检查，或在本地调试阶段信任特定主机，生产环境使用规范证书链

章节来源
- [smoke-test.sh:1-195](file://scripts/smoke-test.sh#L1-L195)
- [GlobalExceptionHandler.java:98-113](file://server/skillhub-app/src/main/java/com/iflytek/seed/skillhub/exception/GlobalExceptionHandler.java#L98-L113)
- [SMTP 密码重置邮件配置.md:284-318](file://docs/19-smtp-password-reset-email-setup.md#L284-L318)

### 十二、数据恢复指南
- 数据库备份
  - 使用 pg_dump 进行标准备份
- 对象存储恢复
  - 校验 S3/MinIO 桶与权限，恢复误删文件
- 配置回滚
  - 通过版本化配置与密钥管理回滚到稳定版本

章节来源
- [常见问题.md:19-21](file://document/docs/05-reference/faq.md#L19-L21)
- [常见问题（英文）.md:19-21](file://document/i18n/en/docusaurus-plugin-content-docs/current/05-reference/faq.md#L19-L21)

## 结论
通过标准化的日志与异常处理、完善的冒烟测试与监控体系、清晰的配置与部署流程，SkillHub 能够在复杂环境中保持稳定运行。遇到问题时，建议按照“健康检查—日志分析—配置校验—性能检查”的顺序逐步定位，并结合社区与问题反馈渠道获取支持。

## 附录
- 快速命令参考
  - 启动监控：cd monitoring && docker compose -f docker-compose.monitoring.yml up -d
  - 冒烟测试：./scripts/smoke-test.sh http://localhost:8080
  - 扫描器验证：sh scripts/verify-scanner.sh http://localhost:8000 /path/to/skill.zip
  - 健康检查：curl -fsS http://localhost:8080/actuator/health

章节来源
- [README.md:287-306](file://README.md#L287-L306)
- [smoke-test.sh:1-195](file://scripts/smoke-test.sh#L1-L195)
- [verify-scanner.sh:1-49](file://scripts/verify-scanner.sh#L1-L49)