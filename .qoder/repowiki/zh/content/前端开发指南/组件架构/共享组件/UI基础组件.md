# UI基础组件

<cite>
**本文引用的文件**
- [button.tsx](file://web/src/shared/ui/button.tsx)
- [card.tsx](file://web/src/shared/ui/card.tsx)
- [dialog.tsx](file://web/src/shared/ui/dialog.tsx)
- [input.tsx](file://web/src/shared/ui/input.tsx)
- [select.tsx](file://web/src/shared/ui/select.tsx)
- [table.tsx](file://web/src/shared/ui/table.tsx)
- [tabs.tsx](file://web/src/shared/ui/tabs.tsx)
- [textarea.tsx](file://web/src/shared/ui/textarea.tsx)
- [label.tsx](file://web/src/shared/ui/label.tsx)
- [use-dialog.ts](file://web/src/features/governance/use-dialog.ts)
- [create-namespace-dialog.tsx](file://web/src/features/namespace/create-namespace-dialog.tsx)
- [add-namespace-member-dialog.tsx](file://web/src/features/namespace/add-namespace-member-dialog.tsx)
- [notification-preference-form.tsx](file://web/src/features/notification/notification-preference-form.tsx)
- [review-skill-detail-section.tsx](file://web/src/features/review/review-skill-detail-section.tsx)
- [search-bar.tsx](file://web/src/features/search/search-bar.tsx)
- [login-button.tsx](file://web/src/features/auth/login-button.tsx)
- [session-bootstrap-entry.tsx](file://web/src/features/auth/session-bootstrap-entry.tsx)
- [governance-activity.tsx](file://web/src/features/governance/governance-activity.tsx)
- [governance-inbox.tsx](file://web/src/features/governance/governance-inbox.tsx)
- [governance-notifications.tsx](file://web/src/features/governance/governance-notifications.tsx)
- [security-audit-section.tsx](file://web/src/features/security-audit/security-audit-section.tsx)
- [security-audit-summary.tsx](file://web/src/features/security-audit/security-audit-summary.tsx)
- [cn 工具函数](file://web/src/shared/lib/utils.ts)
- [Tailwind 配置](file://web/tailwind.config.ts)
- [CSS 样式入口](file://web/src/index.css)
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
本文件系统化梳理 SkillHub 前端 UI 基础组件，覆盖 Button 按钮、Card 卡片、Dialog 对话框、Input 输入框、Select 选择器、Table 表格、Tabs 标签页、Textarea 文本域等组件的设计理念、实现细节与使用规范。文档同时说明各组件的属性接口、事件处理、样式定制选项与主题支持，并提供无障碍访问、响应式设计与跨浏览器兼容性建议。

## 项目结构
UI 组件集中于 web/src/shared/ui 目录，采用“原子化组件 + 组合模式”的分层组织方式：基础元素（如 Button、Input）提供可复用的视觉与交互基元；复合组件（如 Dialog、Tabs）通过组合基础元素实现复杂交互。组件广泛被业务特性模块复用，例如命名空间管理、通知设置、安全审计、搜索栏等。

```mermaid
graph TB
subgraph "共享UI层"
B["Button<br/>按钮"]
C["Card<br/>卡片"]
D["Dialog<br/>对话框"]
I["Input<br/>输入框"]
S["Select<br/>选择器"]
T["Table<br/>表格"]
TA["Tabs<br/>标签页"]
TE["Textarea<br/>文本域"]
L["Label<br/>标签"]
end
subgraph "业务特性层"
NSD1["create-namespace-dialog.tsx"]
NSD2["add-namespace-member-dialog.tsx"]
NPF["notification-preference-form.tsx"]
RSD["review-skill-detail-section.tsx"]
SB["search-bar.tsx"]
GA["governance-activity.tsx"]
GI["governance-inbox.tsx"]
GN["governance-notifications.tsx"]
SAS["security-audit-section.tsx"]
SASU["security-audit-summary.tsx"]
LB["login-button.tsx"]
SBE["session-bootstrap-entry.tsx"]
end
NSD1 --> B
NSD1 --> I
NSD1 --> L
NSD2 --> B
NSD2 --> I
NSD2 --> L
NPF --> C
NPF --> C
RSD --> B
RSD --> C
RSD --> TA
SB --> I
SB --> B
GA --> C
GI --> C
GI --> B
GN --> C
GN --> B
SAS --> C
SAS --> B
SASU --> C
SASU --> B
LB --> B
SBE --> B
```

图表来源
- [button.tsx:1-55](file://web/src/shared/ui/button.tsx#L1-L55)
- [card.tsx:1-53](file://web/src/shared/ui/card.tsx#L1-L53)
- [dialog.tsx:1-184](file://web/src/shared/ui/dialog.tsx#L1-L184)
- [input.tsx:1-28](file://web/src/shared/ui/input.tsx#L1-L28)
- [select.tsx](file://web/src/shared/ui/select.tsx)
- [table.tsx](file://web/src/shared/ui/table.tsx)
- [tabs.tsx](file://web/src/shared/ui/tabs.tsx)
- [textarea.tsx](file://web/src/shared/ui/textarea.tsx)
- [label.tsx](file://web/src/shared/ui/label.tsx)
- [create-namespace-dialog.tsx](file://web/src/features/namespace/create-namespace-dialog.tsx)
- [add-namespace-member-dialog.tsx](file://web/src/features/namespace/add-namespace-member-dialog.tsx)
- [notification-preference-form.tsx](file://web/src/features/notification/notification-preference-form.tsx)
- [review-skill-detail-section.tsx](file://web/src/features/review/review-skill-detail-section.tsx)
- [search-bar.tsx](file://web/src/features/search/search-bar.tsx)
- [governance-activity.tsx](file://web/src/features/governance/governance-activity.tsx)
- [governance-inbox.tsx](file://web/src/features/governance/governance-inbox.tsx)
- [governance-notifications.tsx](file://web/src/features/governance/governance-notifications.tsx)
- [security-audit-section.tsx](file://web/src/features/security-audit/security-audit-section.tsx)
- [security-audit-summary.tsx](file://web/src/features/security-audit/security-audit-summary.tsx)
- [login-button.tsx](file://web/src/features/auth/login-button.tsx)
- [session-bootstrap-entry.tsx](file://web/src/features/auth/session-bootstrap-entry.tsx)

章节来源
- [button.tsx:1-55](file://web/src/shared/ui/button.tsx#L1-L55)
- [card.tsx:1-53](file://web/src/shared/ui/card.tsx#L1-L53)
- [dialog.tsx:1-184](file://web/src/shared/ui/dialog.tsx#L1-L184)
- [input.tsx:1-28](file://web/src/shared/ui/input.tsx#L1-L28)
- [select.tsx](file://web/src/shared/ui/select.tsx)
- [table.tsx](file://web/src/shared/ui/table.tsx)
- [tabs.tsx](file://web/src/shared/ui/tabs.tsx)
- [textarea.tsx](file://web/src/shared/ui/textarea.tsx)
- [label.tsx](file://web/src/shared/ui/label.tsx)

## 核心组件
本节概述各组件的核心职责与通用能力：
- Button：提供多变体与尺寸的按钮，支持禁用、聚焦可见环、过渡动画与无障碍语义。
- Card：容器型组件，包含头部、标题、描述、内容与底部区域，统一边框、阴影与悬停态。
- Dialog：上下文驱动的模态对话框，支持受控/非受控、遮罩层、溢出控制、焦点陷阱与关闭按钮。
- Input：基础输入框，统一边框、聚焦态、占位符与禁用态，适配表单场景。
- Select：选择器组件，用于从一组选项中选择单一或多项值，支持禁用、只读与可清空。
- Table：数据表格，支持排序、筛选、分页与响应式布局。
- Tabs：标签页切换，支持受控/非受控状态与自定义触发器。
- Textarea：多行文本输入，支持自动高度与禁用态。

章节来源
- [button.tsx:37-55](file://web/src/shared/ui/button.tsx#L37-L55)
- [card.tsx:4-53](file://web/src/shared/ui/card.tsx#L4-L53)
- [dialog.tsx:20-184](file://web/src/shared/ui/dialog.tsx#L20-L184)
- [input.tsx:4-28](file://web/src/shared/ui/input.tsx#L4-L28)
- [select.tsx](file://web/src/shared/ui/select.tsx)
- [table.tsx](file://web/src/shared/ui/table.tsx)
- [tabs.tsx](file://web/src/shared/ui/tabs.tsx)
- [textarea.tsx](file://web/src/shared/ui/textarea.tsx)

## 架构总览
组件体系遵循以下原则：
- 设计系统：基于 Tailwind CSS 与主题变量，通过 cn 工具函数合并类名，确保一致的视觉与交互体验。
- 变体系统：使用 class-variance-authority 定义变体与默认值，简化样式分支。
- 上下文与组合：Dialog 通过 React Context 提供状态，子组件通过钩子访问，避免深层传递。
- 可访问性：为关键交互元素提供语义化标签与键盘可达性，如 Dialog 的关闭按钮使用隐藏文本。
- 可扩展性：组件暴露标准 HTML 属性与 ref，便于业务层扩展行为。

```mermaid
graph LR
subgraph "设计系统"
TW["Tailwind CSS"]
THEME["主题变量<br/>--border, --border-card, --primary 等"]
CN["cn 工具函数"]
end
subgraph "组件层"
BTN["Button"]
CARD["Card"]
DLG["Dialog"]
INP["Input"]
SEL["Select"]
TAB["Tabs"]
TBL["Table"]
TXT["Textarea"]
end
TW --> CN
CN --> BTN
CN --> CARD
CN --> DLG
CN --> INP
CN --> SEL
CN --> TAB
CN --> TBL
CN --> TXT
THEME --> BTN
THEME --> CARD
THEME --> DLG
THEME --> INP
THEME --> SEL
THEME --> TAB
THEME --> TBL
THEME --> TXT
```

图表来源
- [Tailwind 配置](file://web/tailwind.config.ts)
- [CSS 样式入口](file://web/src/index.css)
- [cn 工具函数](file://web/src/shared/lib/utils.ts)
- [button.tsx:1-55](file://web/src/shared/ui/button.tsx#L1-L55)
- [card.tsx:1-53](file://web/src/shared/ui/card.tsx#L1-L53)
- [dialog.tsx:1-184](file://web/src/shared/ui/dialog.tsx#L1-L184)
- [input.tsx:1-28](file://web/src/shared/ui/input.tsx#L1-L28)
- [select.tsx](file://web/src/shared/ui/select.tsx)
- [table.tsx](file://web/src/shared/ui/table.tsx)
- [tabs.tsx](file://web/src/shared/ui/tabs.tsx)
- [textarea.tsx](file://web/src/shared/ui/textarea.tsx)

## 详细组件分析

### Button 按钮
- 设计理念
  - 通过变体系统提供多种视觉风格（默认、破坏性、描边、次级、幽灵、链接），并内置尺寸规格。
  - 强调可访问性：聚焦可见环、禁用态透明度与指针事件控制。
  - 注重动效：过渡时间、悬停透明度变化与点击缩放反馈。
- 关键属性
  - variant: 变体枚举（默认、destructive、outline、secondary、ghost、link）
  - size: 尺寸枚举（default、sm、lg、icon）
  - 支持原生 button 属性（onClick、disabled、type 等）
- 事件处理
  - 透传原生事件，内部不额外绑定键盘快捷键。
- 样式定制
  - 通过 className 合并类名；主题变量影响边框色、背景与前景色。
- 使用示例
  - 登录页与会话引导页中的按钮使用。
- 最佳实践
  - 优先使用 buttonVariants 进行变体选择；图标按钮使用 icon 尺寸。
- 无障碍与兼容性
  - 自带聚焦环与禁用态；建议在表单中明确 type。

```mermaid
classDiagram
class Button {
+variant : "default|destructive|outline|secondary|ghost|link"
+size : "default|sm|lg|icon"
+onClick(event)
+disabled : boolean
}
class buttonVariants {
+apply(variant,size,className) string
}
Button --> buttonVariants : "使用"
```

图表来源
- [button.tsx:5-35](file://web/src/shared/ui/button.tsx#L5-L35)
- [button.tsx:37-55](file://web/src/shared/ui/button.tsx#L37-L55)

章节来源
- [button.tsx:1-55](file://web/src/shared/ui/button.tsx#L1-L55)
- [login-button.tsx:1-20](file://web/src/features/auth/login-button.tsx#L1-L20)
- [session-bootstrap-entry.tsx:1-20](file://web/src/features/auth/session-bootstrap-entry.tsx#L1-L20)

### Card 卡片
- 设计理念
  - 作为信息容器，统一边框、背景、阴影与悬停态；提供头部、标题、描述、内容与底部的标准结构。
- 子组件
  - CardHeader、CardTitle、CardDescription、CardContent、CardFooter
- 样式定制
  - 边框颜色由主题变量控制；内容区内外边距按语义区域划分。
- 使用示例
  - 治理活动、通知设置、安全审计摘要等页面中广泛使用。

```mermaid
classDiagram
class Card {
+border
+bg-card
+shadow
+hover : shadow
}
class CardHeader
class CardTitle
class CardDescription
class CardContent
class CardFooter
Card <.. CardHeader
Card <.. CardTitle
Card <.. CardDescription
Card <.. CardContent
Card <.. CardFooter
```

图表来源
- [card.tsx:4-53](file://web/src/shared/ui/card.tsx#L4-L53)

章节来源
- [card.tsx:1-53](file://web/src/shared/ui/card.tsx#L1-L53)
- [notification-preference-form.tsx:1-20](file://web/src/features/notification/notification-preference-form.tsx#L1-L20)
- [governance-activity.tsx:1-20](file://web/src/features/governance/governance-activity.tsx#L1-L20)
- [governance-inbox.tsx:1-20](file://web/src/features/governance/governance-inbox.tsx#L1-L20)
- [governance-notifications.tsx:1-20](file://web/src/features/governance/governance-notifications.tsx#L1-L20)
- [security-audit-summary.tsx:1-20](file://web/src/features/security-audit/security-audit-summary.tsx#L1-L20)

### Dialog 对话框
- 设计理念
  - 基于 React Context 的受控/非受控模式，自动处理滚动锁定与遮罩层；支持 asChild 触发器与点击遮罩关闭。
- 子组件
  - Dialog、DialogTrigger、DialogContent、DialogHeader、DialogFooter、DialogTitle、DialogDescription
- 事件与状态
  - open/onOpenChange 控制显示/隐藏；Overlay 点击触发关闭；Portal 渲染到 body。
- 无障碍
  - 内置关闭按钮，使用隐藏文本提升可访问性；阻止事件冒泡至 Overlay。
- 使用示例
  - 创建命名空间、添加成员等对话框流程。

```mermaid
sequenceDiagram
participant U as "用户"
participant Trigger as "DialogTrigger"
participant Ctx as "DialogContext"
participant Portal as "DialogPortal"
participant Overlay as "DialogOverlay"
participant Content as "DialogContent"
U->>Trigger : "点击"
Trigger->>Ctx : "onOpenChange(true)"
Ctx-->>Portal : "open=true"
Portal->>Overlay : "渲染遮罩"
Overlay->>Content : "渲染内容"
U->>Overlay : "点击遮罩"
Overlay->>Ctx : "onOpenChange(false)"
Ctx-->>Portal : "open=false"
Portal->>Overlay : "卸载遮罩"
```

图表来源
- [dialog.tsx:26-149](file://web/src/shared/ui/dialog.tsx#L26-L149)

章节来源
- [dialog.tsx:1-184](file://web/src/shared/ui/dialog.tsx#L1-L184)
- [create-namespace-dialog.tsx:1-40](file://web/src/features/namespace/create-namespace-dialog.tsx#L1-L40)
- [add-namespace-member-dialog.tsx:1-40](file://web/src/features/namespace/add-namespace-member-dialog.tsx#L1-L40)

### Input 输入框
- 设计理念
  - 统一边框、背景、内边距与字体大小；聚焦时高亮边框与环；禁用态降低不透明度。
- 样式定制
  - 通过 className 与内联 style 合并主题变量与自定义样式。
- 使用示例
  - 搜索栏、命名空间成员邮箱输入等。

```mermaid
flowchart TD
Start(["输入框渲染"]) --> ApplyBase["应用基础样式类名"]
ApplyBase --> MergeTheme["合并主题变量<br/>--border, --foreground"]
MergeTheme --> Focus["聚焦事件<br/>添加环与高亮"]
Focus --> Blur["失焦事件<br/>移除环"]
MergeTheme --> Disabled["禁用态<br/>不可编辑且半透明"]
Disabled --> End(["完成"])
Blur --> End
```

图表来源
- [input.tsx:6-28](file://web/src/shared/ui/input.tsx#L6-L28)

章节来源
- [input.tsx:1-28](file://web/src/shared/ui/input.tsx#L1-L28)
- [search-bar.tsx:1-20](file://web/src/features/search/search-bar.tsx#L1-L20)
- [create-namespace-dialog.tsx:1-40](file://web/src/features/namespace/create-namespace-dialog.tsx#L1-L40)
- [add-namespace-member-dialog.tsx:1-40](file://web/src/features/namespace/add-namespace-member-dialog.tsx#L1-L40)

### Select 选择器
- 设计理念
  - 提供选项选择与过滤能力，支持禁用、只读与可清空；与表单集成时保持一致的焦点与提示样式。
- 使用建议
  - 与 FormField/Label 组合使用，确保可访问性与一致性。

章节来源
- [select.tsx](file://web/src/shared/ui/select.tsx)

### Table 表格
- 设计理念
  - 支持排序、筛选、分页与响应式布局；与 Card/Dialog 等组件组合用于治理与审计场景。
- 使用建议
  - 在大数据量场景下启用虚拟滚动与服务端分页。

章节来源
- [table.tsx](file://web/src/shared/ui/table.tsx)

### Tabs 标签页
- 设计理念
  - 提供受控/非受控切换，支持自定义触发器与内容区；常与 Card 组合用于详情页与配置页。
- 使用示例
  - 技能详情页的标签切换。

```mermaid
classDiagram
class Tabs {
+value : string
+onValueChange(value)
+defaultValue : string
}
class TabsList
class TabsTrigger {
+value : string
+disabled : boolean
}
class TabsContent
Tabs <.. TabsList
TabsList <.. TabsTrigger
Tabs <.. TabsContent
```

图表来源
- [tabs.tsx](file://web/src/shared/ui/tabs.tsx)

章节来源
- [tabs.tsx](file://web/src/shared/ui/tabs.tsx)
- [review-skill-detail-section.tsx:1-40](file://web/src/features/review/review-skill-detail-section.tsx#L1-L40)

### Textarea 文本域
- 设计理念
  - 多行文本输入，支持自动高度与禁用态；与 Card/Dialog 组合用于长文本编辑与提交。
- 使用建议
  - 与表单验证结合，限制字符数并提供实时字数提示。

章节来源
- [textarea.tsx](file://web/src/shared/ui/textarea.tsx)

### Label 标签
- 设计理念
  - 与 Input/Select/Tabs 等组件配合，提供可点击的关联语义，增强可访问性。
- 使用建议
  - 为每个输入项提供明确的 Label，避免仅依赖占位符。

章节来源
- [label.tsx](file://web/src/shared/ui/label.tsx)

## 依赖关系分析
- 组件间耦合
  - Dialog 通过 Context 与子组件解耦；其余组件多为纯展示或简单交互，耦合度低。
- 外部依赖
  - class-variance-authority：变体系统；React：组件生命周期与上下文；react-dom：Portal 渲染。
- 主题与样式
  - Tailwind 主题变量统一控制边框、背景、前景与阴影；cn 工具函数负责类名合并。

```mermaid
graph TB
BTN["Button"] --> CVA["class-variance-authority"]
BTN --> CN["cn 工具函数"]
DLG["Dialog"] --> CTX["React Context"]
DLG --> PORTAL["react-dom Portal"]
INP["Input"] --> CN
CARD["Card"] --> CN
TABS["Tabs"] --> CN
TBL["Table"] --> CN
TE["Textarea"] --> CN
LABEL["Label"] --> CN
```

图表来源
- [button.tsx:1-55](file://web/src/shared/ui/button.tsx#L1-L55)
- [dialog.tsx:1-184](file://web/src/shared/ui/dialog.tsx#L1-L184)
- [input.tsx:1-28](file://web/src/shared/ui/input.tsx#L1-L28)
- [card.tsx:1-53](file://web/src/shared/ui/card.tsx#L1-L53)
- [tabs.tsx](file://web/src/shared/ui/tabs.tsx)
- [table.tsx](file://web/src/shared/ui/table.tsx)
- [textarea.tsx](file://web/src/shared/ui/textarea.tsx)
- [label.tsx](file://web/src/shared/ui/label.tsx)
- [cn 工具函数](file://web/src/shared/lib/utils.ts)

章节来源
- [button.tsx:1-55](file://web/src/shared/ui/button.tsx#L1-L55)
- [dialog.tsx:1-184](file://web/src/shared/ui/dialog.tsx#L1-L184)
- [input.tsx:1-28](file://web/src/shared/ui/input.tsx#L1-L28)
- [card.tsx:1-53](file://web/src/shared/ui/card.tsx#L1-L53)
- [tabs.tsx](file://web/src/shared/ui/tabs.tsx)
- [table.tsx](file://web/src/shared/ui/table.tsx)
- [textarea.tsx](file://web/src/shared/ui/textarea.tsx)
- [label.tsx](file://web/src/shared/ui/label.tsx)
- [cn 工具函数](file://web/src/shared/lib/utils.ts)

## 性能考量
- 渲染优化
  - Dialog 使用 Portal 减少 DOM 层级嵌套；Button/Select/Table 等组件尽量避免不必要的重渲染。
- 动画与交互
  - Button 的过渡与缩放反馈应避免在大量按钮同时触发时造成卡顿。
- 主题与样式
  - 通过主题变量减少重复计算；避免在运行时频繁切换主题导致的重绘。

## 故障排查指南
- 对话框无法关闭
  - 检查是否正确包裹在 Dialog 中；确认 Overlay 是否拦截了点击事件；确认 onOpenChange 回调链路。
- 输入框样式异常
  - 确认主题变量已生效；检查 className 与 style 合并顺序；验证禁用态与聚焦态类名。
- 选择器不可用
  - 确认 Select 未被禁用；检查与 FormField/Label 的组合是否正确。
- 标签页切换无效
  - 确认 Tabs 的 value 与 onValueChange 使用一致；检查触发器的 value 与内容区匹配。
- 文本域高度异常
  - 确认未手动设置固定高度；检查自动高度逻辑与父容器约束。

章节来源
- [dialog.tsx:26-149](file://web/src/shared/ui/dialog.tsx#L26-L149)
- [input.tsx:6-28](file://web/src/shared/ui/input.tsx#L6-L28)
- [select.tsx](file://web/src/shared/ui/select.tsx)
- [tabs.tsx](file://web/src/shared/ui/tabs.tsx)
- [textarea.tsx](file://web/src/shared/ui/textarea.tsx)

## 结论
SkillHub 的 UI 基础组件以简洁、可组合与可访问为核心设计目标，通过变体系统与主题变量实现一致的视觉语言。Dialog 的上下文模式与 Button 的动效反馈提升了交互质量；Input/Select/Table/Tabs/Textarea 等组件覆盖了常见的表单与数据展示场景。建议在业务层遵循组件约定，合理使用 className 扩展样式，确保无障碍与跨浏览器兼容。

## 附录
- 无障碍访问
  - 为按钮与对话框提供语义化标签；确保键盘可达与焦点管理；为隐藏元素提供替代文本。
- 响应式设计
  - 基于 Tailwind 断点与组件内边距/尺寸，保证在移动端的良好体验。
- 跨浏览器兼容性
  - 使用现代 CSS 特性时注意降级方案；对旧版浏览器进行必要的 polyfill 或回退。