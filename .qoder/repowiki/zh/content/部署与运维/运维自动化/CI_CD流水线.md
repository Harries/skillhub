# CI/CD流水线

<cite>
**本文引用的文件**
- [.github/pull_request_template.md](file://.github/pull_request_template.md)
- [scripts/prepare-pr-batch.sh](file://scripts/prepare-pr-batch.sh)
- [scripts/deploy-test-runtime.sh](file://scripts/deploy-test-runtime.sh)
- [scripts/smoke-test.sh](file://scripts/smoke-test.sh)
- [scripts/governance-smoke-test.sh](file://scripts/governance-smoke-test.sh)
- [scripts/mirror-runtime-images.sh](file://scripts/mirror-runtime-images.sh)
- [scripts/skillhub-test-deploy-remote.sh](file://scripts/skillhub-test-deploy-remote.sh)
- [scripts/runtime.sh](file://scripts/runtime.sh)
- [scripts/parallel-common.sh](file://scripts/parallel-common.sh)
- [scripts/parallel-up.sh](file://scripts/parallel-up.sh)
- [scripts/parallel-down.sh](file://scripts/parallel-down.sh)
- [scripts/parallel-init.sh](file://scripts/parallel-init.sh)
- [scripts/parallel-sync.sh](file://scripts/parallel-sync.sh)
- [scripts/validate-release-config.sh](file://scripts/validate-release-config.sh)
- [scripts/check-openapi-generated.sh](file://scripts/check-openapi-generated.sh)
- [scripts/verify-scanner.sh](file://scripts/verify-scanner.sh)
- [scripts/dev-process.sh](file://scripts/dev-process.sh)
- [scanner/Dockerfile](file://scanner/Dockerfile)
- [scanner/README.md](file://scanner/README.md)
- [scanner/examples/vetter-rules/signatures-append.yaml](file://scanner/examples/vetter-rules/signatures-append.yaml)
- [scanner/examples/vetter-rules/yara/skillhub_vetter.yara](file://scanner/examples/vetter-rules/yara/skillhub_vetter.yara)
- [server/Dockerfile](file://server/Dockerfile)
- [web/Dockerfile](file://web/Dockerfile)
- [deploy/k8s/base/backend-deployment.yaml](file://deploy/k8s/base/backend-deployment.yaml)
- [deploy/k8s/base/frontend-deployment.yaml](file://deploy/k8s/base/frontend-deployment.yaml)
- [deploy/k8s/base/scanner-deployment.yaml](file://deploy/k8s/base/scanner-deployment.yaml)
- [deploy/k8s/base/services.yaml](file://deploy/k8s/base/services.yaml)
- [deploy/k8s/base/ingress.yaml](file://deploy/k8s/base/ingress.yaml)
- [deploy/k8s/base/kustomization.yaml](file://deploy/k8s/base/kustomization.yaml)
- [deploy/k8s/overlays/with-infra/kustomization.yaml](file://deploy/k8s/overlays/with-infra/kustomization.yaml)
- [deploy/k8s/overlays/with-infra/postgres-statefulset.yaml](file://deploy/k8s/overlays/with-infra/postgres-statefulset.yaml)
- [deploy/k8s/overlays/with-infra/redis-statefulset.yaml](file://deploy/k8s/overlays/with-infra/redis-statefulset.yaml)
- [deploy/k8s/overlays/external/kustomization.yaml](file://deploy/k8s/overlays/external/kustomization.yaml)
- [deploy/skillhub-ingress.yaml](file://deploy/skillhub-ingress.yaml)
- [deploy/runtime-mirror-images.txt](file://deploy/runtime-mirror-images.txt)
- [docs/security-scanning.md](file://docs/security-scanning.md)
- [docs/pr-batch-test-runtime.md](file://docs/pr-batch-test-runtime.md)
- [docs/13-parallel-workflow.md](file://docs/13-parallel-workflow.md)
- [docs/dev-workflow.md](file://docs/dev-workflow.md)
- [docs/e2e.md](file://docs/e2e.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与资源优化](#性能与资源优化)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件系统性梳理SkillHub项目的CI/CD流水线，覆盖从构建、测试到打包与部署的完整流程；说明分支保护、代码审查与质量门禁；给出多环境（开发、测试、生产）自动化部署策略；提供构建缓存优化、并行执行与资源管理建议；解释安全扫描与漏洞检测流程；并详述PR批处理脚本的使用与配置。

## 项目结构
仓库采用前后端分离与多模块工程组织，CI/CD相关能力主要由以下部分构成：
- 脚本与工具：位于scripts/目录，涵盖PR批处理、测试运行、并行化、镜像同步等
- 安全扫描器：scanner/目录包含扫描器Dockerfile与规则示例
- 部署清单：deploy/k8s/目录提供Kubernetes基础与环境覆盖
- 文档：docs/目录包含安全扫描、并行工作流、开发流程、端到端测试等文档

```mermaid
graph TB
A["仓库根目录"] --> B["scripts/ 脚本工具"]
A --> C["scanner/ 安全扫描器"]
A --> D["deploy/k8s/ Kubernetes部署清单"]
A --> E["docs/ 文档"]
B --> B1["prepare-pr-batch.sh<br/>PR批处理"]
B --> B2["deploy-test-runtime.sh<br/>测试环境部署"]
B --> B3["smoke-test.sh<br/>冒烟测试"]
B --> B4["governance-smoke-test.sh<br/>治理流程冒烟测试"]
B --> B5["parallel-*.sh<br/>并行工作流"]
C --> C1["Dockerfile"]
C --> C2["examples/vetter-rules/*"]
D --> D1["base/* 基础清单"]
D --> D2["overlays/* 环境覆盖"]
E --> E1["security-scanning.md"]
E --> E2["pr-batch-test-runtime.md"]
E --> E3["13-parallel-workflow.md"]
```

**章节来源**
- [scripts/prepare-pr-batch.sh:1-175](file://scripts/prepare-pr-batch.sh#L1-L175)
- [scripts/deploy-test-runtime.sh:1-129](file://scripts/deploy-test-runtime.sh#L1-L129)
- [scanner/Dockerfile](file://scanner/Dockerfile)
- [scanner/examples/vetter-rules/signatures-append.yaml](file://scanner/examples/vetter-rules/signatures-append.yaml)
- [scanner/examples/vetter-rules/yara/skillhub_vetter.yara](file://scanner/examples/vetter-rules/yara/skillhub_vetter.yara)
- [deploy/k8s/base/kustomization.yaml](file://deploy/k8s/base/kustomization.yaml)
- [deploy/k8s/overlays/with-infra/kustomization.yaml](file://deploy/k8s/overlays/with-infra/kustomization.yaml)
- [deploy/k8s/overlays/external/kustomization.yaml](file://deploy/k8s/overlays/external/kustomization.yaml)
- [docs/security-scanning.md](file://docs/security-scanning.md)
- [docs/pr-batch-test-runtime.md](file://docs/pr-batch-test-runtime.md)
- [docs/13-parallel-workflow.md](file://docs/13-parallel-workflow.md)

## 核心组件
- PR批处理与测试运行
  - prepare-pr-batch.sh：将多个PR合并到临时分支，生成浮动标签与不可变标签，输出供后续步骤使用
  - deploy-test-runtime.sh：通过SSH在测试机部署镜像，调用远程部署脚本
  - skillhub-test-deploy-remote.sh：在远端执行部署动作（由deploy-test-runtime.sh触发）
  - smoke-test.sh/governance-smoke-test.sh：对后端服务进行健康检查与关键业务路径验证
- 构建与打包
  - server/Dockerfile：后端应用容器化
  - web/Dockerfile：前端应用容器化
  - scanner/Dockerfile：扫描器容器化
- 多环境部署
  - deploy/k8s/base：基础Deployment/Service/Ingress/Kustomization
  - deploy/k8s/overlays/*：不同环境覆盖（with-infra/external）
- 并行工作流
  - parallel-common.sh/parallel-up.sh/parallel-down.sh/parallel-init.sh/parallel-sync.sh：并行化基础设施与数据准备
- 质量与安全
  - check-openapi-generated.sh：校验OpenAPI变更
  - verify-scanner.sh：扫描器功能验证
  - security-scanning.md：整体安全扫描策略
- 运行时镜像与网络
  - deploy/runtime-mirror-images.txt：运行时镜像列表
  - deploy/skillhub-ingress.yaml：入口网关配置

**章节来源**
- [scripts/prepare-pr-batch.sh:1-175](file://scripts/prepare-pr-batch.sh#L1-L175)
- [scripts/deploy-test-runtime.sh:1-129](file://scripts/deploy-test-runtime.sh#L1-L129)
- [scripts/skillhub-test-deploy-remote.sh](file://scripts/skillhub-test-deploy-remote.sh)
- [scripts/smoke-test.sh:1-195](file://scripts/smoke-test.sh#L1-L195)
- [scripts/governance-smoke-test.sh:1-118](file://scripts/governance-smoke-test.sh#L1-L118)
- [scripts/parallel-common.sh](file://scripts/parallel-common.sh)
- [scripts/parallel-up.sh](file://scripts/parallel-up.sh)
- [scripts/parallel-down.sh](file://scripts/parallel-down.sh)
- [scripts/parallel-init.sh](file://scripts/parallel-init.sh)
- [scripts/parallel-sync.sh](file://scripts/parallel-sync.sh)
- [scripts/check-openapi-generated.sh](file://scripts/check-openapi-generated.sh)
- [scripts/verify-scanner.sh](file://scripts/verify-scanner.sh)
- [server/Dockerfile](file://server/Dockerfile)
- [web/Dockerfile](file://web/Dockerfile)
- [scanner/Dockerfile](file://scanner/Dockerfile)
- [deploy/k8s/base/backend-deployment.yaml](file://deploy/k8s/base/backend-deployment.yaml)
- [deploy/k8s/base/frontend-deployment.yaml](file://deploy/k8s/base/frontend-deployment.yaml)
- [deploy/k8s/base/scanner-deployment.yaml](file://deploy/k8s/base/scanner-deployment.yaml)
- [deploy/k8s/base/services.yaml](file://deploy/k8s/base/services.yaml)
- [deploy/k8s/base/ingress.yaml](file://deploy/k8s/base/ingress.yaml)
- [deploy/k8s/base/kustomization.yaml](file://deploy/k8s/base/kustomization.yaml)
- [deploy/k8s/overlays/with-infra/kustomization.yaml](file://deploy/k8s/overlays/with-infra/kustomization.yaml)
- [deploy/k8s/overlays/with-infra/postgres-statefulset.yaml](file://deploy/k8s/overlays/with-infra/postgres-statefulset.yaml)
- [deploy/k8s/overlays/with-infra/redis-statefulset.yaml](file://deploy/k8s/overlays/with-infra/redis-statefulset.yaml)
- [deploy/k8s/overlays/external/kustomization.yaml](file://deploy/k8s/overlays/external/kustomization.yaml)
- [deploy/skillhub-ingress.yaml](file://deploy/skillhub-ingress.yaml)
- [deploy/runtime-mirror-images.txt](file://deploy/runtime-mirror-images.txt)
- [docs/security-scanning.md](file://docs/security-scanning.md)

## 架构总览
下图展示从PR到测试环境部署的关键路径与组件交互：

```mermaid
sequenceDiagram
participant Dev as "开发者"
participant GH as "GitHub"
participant Prep as "prepare-pr-batch.sh"
participant SSH as "deploy-test-runtime.sh"
participant Remote as "skillhub-test-deploy-remote.sh"
participant K8s as "Kubernetes集群"
participant Tests as "冒烟测试脚本"
Dev->>GH : 提交PR并触发流水线
GH->>Prep : 执行PR批处理
Prep-->>GH : 输出浮动/不可变标签与摘要
GH->>SSH : 触发测试环境部署
SSH->>Remote : 远程部署命令
Remote->>K8s : 应用Kustomization/部署清单
K8s-->>Tests : 暴露服务
Tests-->>GH : 上报健康检查与治理流程测试结果
```

**图表来源**
- [scripts/prepare-pr-batch.sh:117-175](file://scripts/prepare-pr-batch.sh#L117-L175)
- [scripts/deploy-test-runtime.sh:108-129](file://scripts/deploy-test-runtime.sh#L108-L129)
- [scripts/skillhub-test-deploy-remote.sh](file://scripts/skillhub-test-deploy-remote.sh)
- [scripts/smoke-test.sh:38-104](file://scripts/smoke-test.sh#L38-L104)
- [scripts/governance-smoke-test.sh:85-111](file://scripts/governance-smoke-test.sh#L85-L111)

## 详细组件分析

### PR批处理与测试运行
- 功能要点
  - 输入参数：基线分支、部署通道、PR列表
  - 行为：拉取基线，逐个PR检出并合并到临时分支，生成浮动与不可变标签，汇总信息写入GITHUB_STEP_SUMMARY
  - 输出：通过GITHUB_OUTPUT导出base_ref、deploy_tag、immutable_tag、merged_sha、short_sha、pr_csv、summary_file
- 关键流程

```mermaid
flowchart TD
Start(["开始"]) --> Parse["解析参数与校验"]
Parse --> FetchBase["拉取基线分支"]
FetchBase --> Checkout["检出到临时分支"]
Checkout --> Loop{"遍历每个PR"}
Loop --> |校验状态与目标分支| Merge["合并PR到临时分支"]
Merge --> Next["记录PR标题与URL"]
Next --> Loop
Loop --> |完成| Tags["生成标签与摘要"]
Tags --> Output["写入GITHUB_OUTPUT/GITHUB_STEP_SUMMARY"]
Output --> End(["结束"])
```

**图表来源**
- [scripts/prepare-pr-batch.sh:16-175](file://scripts/prepare-pr-batch.sh#L16-L175)

**章节来源**
- [scripts/prepare-pr-batch.sh:1-175](file://scripts/prepare-pr-batch.sh#L1-L175)

### 测试环境部署
- 功能要点
  - 通过SSH连接测试机，传递部署标签、不可变标签、合并SHA、PR列表、运行URL
  - 在远端执行skillhub-test-deploy，完成镜像部署与配置更新
- 关键流程

```mermaid
sequenceDiagram
participant CI as "CI作业"
participant SSH as "deploy-test-runtime.sh"
participant Host as "测试主机"
participant Remote as "skillhub-test-deploy-remote.sh"
CI->>SSH : 传入部署参数
SSH->>Host : SSH连接并执行脚本
Host->>Remote : 调用远程部署脚本
Remote-->>Host : 返回部署结果
Host-->>CI : 返回部署状态
```

**图表来源**
- [scripts/deploy-test-runtime.sh:96-129](file://scripts/deploy-test-runtime.sh#L96-L129)
- [scripts/skillhub-test-deploy-remote.sh](file://scripts/skillhub-test-deploy-remote.sh)

**章节来源**
- [scripts/deploy-test-runtime.sh:1-129](file://scripts/deploy-test-runtime.sh#L1-L129)

### 冒烟测试与治理流程测试
- 功能要点
  - smoke-test.sh：健康检查、会话登录/登出、密码修改、标签管理等关键路径验证
  - governance-smoke-test.sh：治理概览、收件箱、活动、通知、举报与审计日志接口可用性与分页校验
- 关键流程

```mermaid
flowchart TD
A["启动冒烟测试"] --> B["访问健康与指标端点"]
B --> C{"HTTP状态符合预期？"}
C --> |是| D["注册/登录/登出流程"]
C --> |否| Fail["失败并退出"]
D --> E["管理员登录与标签管理"]
E --> F["断言返回码与结构"]
F --> G{"全部通过？"}
G --> |是| OK["通过"]
G --> |否| Fail
```

**图表来源**
- [scripts/smoke-test.sh:19-104](file://scripts/smoke-test.sh#L19-L104)
- [scripts/governance-smoke-test.sh:50-111](file://scripts/governance-smoke-test.sh#L50-L111)

**章节来源**
- [scripts/smoke-test.sh:1-195](file://scripts/smoke-test.sh#L1-L195)
- [scripts/governance-smoke-test.sh:1-118](file://scripts/governance-smoke-test.sh#L1-L118)

### 并行工作流与资源管理
- 组件职责
  - parallel-common.sh：公共变量与函数
  - parallel-up.sh：启动并行基础设施
  - parallel-down.sh：关闭并行基础设施
  - parallel-init.sh：初始化并行环境
  - parallel-sync.sh：同步并行数据或状态
- 使用建议
  - 在需要并行准备数据库、缓存、对象存储等资源时启用parallel-up/down
  - 将耗时任务拆分为独立步骤，结合GITHUB_OUTPUT传递状态

**章节来源**
- [scripts/parallel-common.sh](file://scripts/parallel-common.sh)
- [scripts/parallel-up.sh](file://scripts/parallel-up.sh)
- [scripts/parallel-down.sh](file://scripts/parallel-down.sh)
- [scripts/parallel-init.sh](file://scripts/parallel-init.sh)
- [scripts/parallel-sync.sh](file://scripts/parallel-sync.sh)

### 构建与打包
- 后端容器化：server/Dockerfile
- 前端容器化：web/Dockerfile
- 扫描器容器化：scanner/Dockerfile
- 建议
  - 使用多阶段构建减少镜像体积
  - 在CI中缓存依赖层以提升构建速度

**章节来源**
- [server/Dockerfile](file://server/Dockerfile)
- [web/Dockerfile](file://web/Dockerfile)
- [scanner/Dockerfile](file://scanner/Dockerfile)

### 多环境部署策略
- 基础清单：deploy/k8s/base/*.yaml
- 环境覆盖：deploy/k8s/overlays/with-infra、external
- 入口网关：deploy/skillhub-ingress.yaml
- 建议
  - 开发：使用external覆盖，便于外部接入
  - 测试：使用with-infra覆盖，内置PostgreSQL/Redis
  - 生产：基于基础清单，配合Secret/ConfigMap与RBAC

**章节来源**
- [deploy/k8s/base/backend-deployment.yaml](file://deploy/k8s/base/backend-deployment.yaml)
- [deploy/k8s/base/frontend-deployment.yaml](file://deploy/k8s/base/frontend-deployment.yaml)
- [deploy/k8s/base/scanner-deployment.yaml](file://deploy/k8s/base/scanner-deployment.yaml)
- [deploy/k8s/base/services.yaml](file://deploy/k8s/base/services.yaml)
- [deploy/k8s/base/ingress.yaml](file://deploy/k8s/base/ingress.yaml)
- [deploy/k8s/base/kustomization.yaml](file://deploy/k8s/base/kustomization.yaml)
- [deploy/k8s/overlays/with-infra/kustomization.yaml](file://deploy/k8s/overlays/with-infra/kustomization.yaml)
- [deploy/k8s/overlays/with-infra/postgres-statefulset.yaml](file://deploy/k8s/overlays/with-infra/postgres-statefulset.yaml)
- [deploy/k8s/overlays/with-infra/redis-statefulset.yaml](file://deploy/k8s/overlays/with-infra/redis-statefulset.yaml)
- [deploy/k8s/overlays/external/kustomization.yaml](file://deploy/k8s/overlays/external/kustomization.yaml)
- [deploy/skillhub-ingress.yaml](file://deploy/skillhub-ingress.yaml)

### 质量门禁与合规
- OpenAPI校验：check-openapi-generated.sh
- 发布配置校验：validate-release-config.sh
- PR模板：.github/pull_request_template.md，明确验证项与风险说明

**章节来源**
- [scripts/check-openapi-generated.sh](file://scripts/check-openapi-generated.sh)
- [scripts/validate-release-config.sh](file://scripts/validate-release-config.sh)
- [.github/pull_request_template.md:1-30](file://.github/pull_request_template.md#L1-L30)

### 安全扫描与漏洞检测
- 扫描器镜像：scanner/Dockerfile
- 规则示例：yara规则与签名追加
- 验证脚本：verify-scanner.sh
- 文档：docs/security-scanning.md
- 建议
  - 在CI中集成扫描器，结合规则与签名库进行静态分析
  - 对高危漏洞设置阻断阈值与告警策略

**章节来源**
- [scanner/Dockerfile](file://scanner/Dockerfile)
- [scanner/README.md](file://scanner/README.md)
- [scanner/examples/vetter-rules/signatures-append.yaml](file://scanner/examples/vetter-rules/signatures-append.yaml)
- [scanner/examples/vetter-rules/yara/skillhub_vetter.yara](file://scanner/examples/vetter-rules/yara/skillhub_vetter.yara)
- [scripts/verify-scanner.sh](file://scripts/verify-scanner.sh)
- [docs/security-scanning.md](file://docs/security-scanning.md)

### 运行时镜像与网络
- 运行时镜像列表：deploy/runtime-mirror-images.txt
- 入口网关：deploy/skillhub-ingress.yaml
- 建议
  - 使用镜像加速与缓存策略，缩短部署时间
  - 在测试环境预热镜像，避免首次拉取延迟

**章节来源**
- [deploy/runtime-mirror-images.txt](file://deploy/runtime-mirror-images.txt)
- [deploy/skillhub-ingress.yaml](file://deploy/skillhub-ingress.yaml)

## 依赖关系分析
- 脚本间耦合
  - prepare-pr-batch.sh输出被deploy-test-runtime.sh消费
  - deploy-test-runtime.sh调用远程部署脚本
  - 冒烟测试脚本依赖已部署的服务端点
- 清单与环境
  - base清单为所有环境提供统一基线，overlays按需扩展
- 外部依赖
  - GitHub Actions（通过脚本触发）、SSH（测试机部署）、Kubernetes API（部署）

```mermaid
graph LR
P["prepare-pr-batch.sh"] --> T["deploy-test-runtime.sh"]
T --> R["skillhub-test-deploy-remote.sh"]
R --> K["Kubernetes"]
K --> S["smoke-test.sh"]
K --> G["governance-smoke-test.sh"]
S --> O["OpenAPI校验/发布配置校验"]
G --> O
```

**图表来源**
- [scripts/prepare-pr-batch.sh:154-175](file://scripts/prepare-pr-batch.sh#L154-L175)
- [scripts/deploy-test-runtime.sh:108-129](file://scripts/deploy-test-runtime.sh#L108-L129)
- [scripts/skillhub-test-deploy-remote.sh](file://scripts/skillhub-test-deploy-remote.sh)
- [scripts/smoke-test.sh:38-104](file://scripts/smoke-test.sh#L38-L104)
- [scripts/governance-smoke-test.sh:85-111](file://scripts/governance-smoke-test.sh#L85-L111)
- [scripts/check-openapi-generated.sh](file://scripts/check-openapi-generated.sh)
- [scripts/validate-release-config.sh](file://scripts/validate-release-config.sh)

**章节来源**
- [scripts/prepare-pr-batch.sh:1-175](file://scripts/prepare-pr-batch.sh#L1-L175)
- [scripts/deploy-test-runtime.sh:1-129](file://scripts/deploy-test-runtime.sh#L1-L129)
- [scripts/skillhub-test-deploy-remote.sh](file://scripts/skillhub-test-deploy-remote.sh)
- [scripts/smoke-test.sh:1-195](file://scripts/smoke-test.sh#L1-L195)
- [scripts/governance-smoke-test.sh:1-118](file://scripts/governance-smoke-test.sh#L1-L118)
- [scripts/check-openapi-generated.sh](file://scripts/check-openapi-generated.sh)
- [scripts/validate-release-config.sh](file://scripts/validate-release-config.sh)

## 性能与资源优化
- 构建缓存
  - Maven/Gradle/NPM缓存：在CI中持久化依赖缓存目录，减少重复下载
  - Docker层缓存：利用多阶段构建与稳定依赖层顺序
- 并行执行
  - 将测试、扫描、打包等任务拆分为独立步骤并行运行
  - 使用并行工作流脚本准备共享资源，缩短等待时间
- 资源管理
  - 限制并发度，避免过度占用CI资源
  - 使用SSH长连接参数与超时控制，提高远端部署稳定性
- 镜像优化
  - 使用runtime镜像列表与镜像加速，缩短拉取时间
  - 在测试环境预热常用镜像

[本节为通用指导，无需特定文件引用]

## 故障排查指南
- PR批处理失败
  - 检查PR状态与目标分支是否匹配
  - 确认GH_TOKEN与输入参数格式正确
- 部署失败
  - 核对SSH密钥、主机与端口配置
  - 查看远端部署脚本返回码与日志
- 冒烟测试失败
  - 确认服务端点可达与鉴权流程正常
  - 检查管理员凭据与CSRF令牌传递
- 并行工作流异常
  - 确认并行脚本顺序与依赖关系
  - 检查资源释放与清理逻辑

**章节来源**
- [scripts/prepare-pr-batch.sh:126-134](file://scripts/prepare-pr-batch.sh#L126-L134)
- [scripts/deploy-test-runtime.sh:96-106](file://scripts/deploy-test-runtime.sh#L96-L106)
- [scripts/smoke-test.sh:19-104](file://scripts/smoke-test.sh#L19-L104)
- [scripts/governance-smoke-test.sh:50-111](file://scripts/governance-smoke-test.sh#L50-L111)

## 结论
本CI/CD体系通过PR批处理、测试环境部署、冒烟测试与并行工作流实现高效交付；借助Kubernetes清单与环境覆盖支持多环境自动化；结合安全扫描与质量门禁保障发布质量。建议在现有基础上进一步完善缓存策略、并行度控制与监控告警，持续提升稳定性与效率。

[本节为总结性内容，无需特定文件引用]

## 附录
- 相关文档
  - PR批处理与测试运行：docs/pr-batch-test-runtime.md
  - 并行工作流：docs/13-parallel-workflow.md
  - 开发流程：docs/dev-workflow.md
  - 端到端测试：docs/e2e.md
  - 安全扫描：docs/security-scanning.md

**章节来源**
- [docs/pr-batch-test-runtime.md](file://docs/pr-batch-test-runtime.md)
- [docs/13-parallel-workflow.md](file://docs/13-parallel-workflow.md)
- [docs/dev-workflow.md](file://docs/dev-workflow.md)
- [docs/e2e.md](file://docs/e2e.md)
- [docs/security-scanning.md](file://docs/security-scanning.md)