# Joyrouter 黑色主题 Design System

这是一个 Open Design 设计系统工作区，用于复用 `悦如 · Token Hub / Joyrouter` 的黑色企业级 AI 网关视觉体系。系统来源是项目中的产品方案 PDF，而不是外部仓库或通用模板。

## Product Overview

Joyrouter 是悦智人工智能的企业级 AI 模型聚合与路由平台。来源 PDF 将它描述为“AI 模型网关 · 企业级智能调度基座”，核心目标是统一接入主流大模型，并为企业提供智能路由、全链路审计、成本优化、资源计费和商业化计量能力。

Primary UI surfaces are enterprise console surfaces rather than marketing pages: model access, HTTP API aggregation, routing strategy, audit logs, queue peak-shaving, resource billing, distribution settlement, and the central scheduling hub.

The platform provides a source-backed interface language for AI gateway teams: it supports provider onboarding, configurable routing, traceable calls, cost governance, rule-based billing, and partner distribution workflows.

Core capabilities evidenced by the source files are model aggregation, intelligent routing, full-chain audit, configurable HTTP adapter routing, `taskid` async tracking, concurrency queue governance, resource billing, rule-engine charging, and three-level distribution.

## Product Context

源材料明确提供了这些能力证据：

- 统一接入 30+ 主流大模型。
- 模型接入可直接配置，从代码集成转为后台配置。
- 任意 HTTP API 能聚合与分发。
- 全链路审计，请求、路由、模型、响应可追溯。
- 统一模型调用方式 + `taskid` 异步机制。
- 上游并发、排队、削峰填谷。
- 从接口计费升级到资源计费。
- 配置化规则引擎计费架构。
- 三级分销模式。
- 模型智能路由、多模型编排、联邦学习与隐私计算、AI Agent 赋能。

市场规模、成本降幅等数字只来自来源 PDF 的陈述，未在本项目中做外部验证。生成新设计时可以引用为“来源材料中的市场叙述”，不要扩展成已验证行业结论。

## Source References

- 原始上传 PDF：`assets_副本悦如joyrouter产品方案V1.0.pdf`
- 复用副本：`assets/source/joyrouter-product-solution-v1.pdf`
- 抽取文本：`context/pdf/text/joyrouter-deck.txt`
- PDF 元信息：`context/pdf/text/pdfinfo.txt`
- PDF 字体清单：`context/pdf/text/pdffonts.txt`
- 页面渲染：`context/pdf/pages/page-01.png` 至 `context/pdf/pages/page-24.png`
- 图片抽取：`context/pdf/images/joyrouter-img-*.jpg|png`
- 证据说明：`provenance/source-evidence.md`
- 资产清单：`provenance/asset-inventory.md`
- 色彩采样：`provenance/color-sampling.md`

当前项目没有链接 GitHub 仓库、本地代码目录或 Figma 文件，因此没有真实源代码组件、运行时托盘图标或可绑定字体文件。

## Package Contents

- `DESIGN.md`：canonical 设计系统规则，覆盖产品上下文、颜色、字体、间距、组件、动效、文案和反模式。
- `colors_and_type.css`：可直接加载的 token、字体栈和基础组件 utility。
- `assets/brand/`：从 PDF 抽取或页面渲染保留的品牌字标、黑色纹理、代表页截图。
- `assets/product/`：从 PDF 抽取的产品界面、架构、审计、计费、分销等高信号截图。
- `assets/source/`：原始来源 PDF 的复用副本。
- `build/logo.jpg`：从 PDF 抽取的 Joyrouter 字标副本，作为构建层便利引用；它不是安装包或托盘 runtime icon。
- `preview/`：聚焦 review cards，用于检查颜色、字体、间距、资产和关键组件。
- `ui_kits/app/`：可运行的 Joyrouter 控制台 UI kit，加载 `../../colors_and_type.css` 并由模块化 JSX 组件组合。
- `source_examples/`：无源码仓库时的证据组件映射，说明哪些 UI kit 组件源自哪些 PDF 页面/截图。
- `provenance/`：证据、资产、颜色与构建边界说明。

## Preview Manifest

每个预览文件都是独立 HTML 卡片，并加载 `../colors_and_type.css`。

- `preview/brand-assets.html`  
  检查真实保留资产是否可见：Joyrouter 彩色字标、Joyrouter 反白版本、悦智.AI 字标、黑色流线背景、产品截图、架构图。展示来源资产：`assets/brand/joyrouter-logo-color.jpg`、`assets/brand/joyrouter-logo-white.png`、`assets/brand/yuezhi-ai-wordmark.jpg`、`assets/brand/dark-flow-background.jpg`、`assets/product/platform-overview.jpg`、`assets/product/joyrouter-architecture-panorama.jpg`。

- `preview/colors-primary.html`  
  检查主色板：深黑背景、深蓝面板、Joyrouter 蓝、品牌金、橙色辅助、信息/成功/警告/危险派生态。展示 token：`--bg`、`--surface`、`--accent`、`--gold`、`--warm-accent`、状态色。

- `preview/typography-specimens.html`  
  检查中文标题、英文产品名、编号标题、正文、caption、mono 数字和 `taskid` 样式。展示字体证据：PingFang SC / Hiragino Sans GB / HYQiHei fallback、Arial fallback、mono 数字。

- `preview/spacing-tokens.html`  
  检查 4px 到 48px 间距 scale 和控制台内容节奏。展示 token：`--space-1` 至 `--space-12`。

- `preview/spacing-radius.html`  
  检查输入框、状态 pill、卡片、截图框和中枢面板圆角。展示 token：`--radius-xs` 至 `--radius-xl`。

- `preview/spacing-shadows.html`  
  检查常规卡片阴影、蓝色 glow、金色 glow 的克制程度。展示 token：`--shadow-card`、`--shadow-glow-blue`、`--shadow-glow-gold`。

- `preview/components-navigation.html`  
  检查控制台侧栏、顶部品牌状态栏、菜单分组与选中态。源证据：PDF 产品截图中的左侧后台菜单和右上双品牌结构。

- `preview/components-model-config.html`  
  检查模型接入配置表单、方法选择、认证字段、能力标签和提交按钮。源证据：模型接入、HTTP API 聚合页面截图。

- `preview/components-routing-pipeline.html`  
  检查请求到模型池再到响应的路由管线、调度指标和中枢节点。源证据：Joyrouter 架构图与核心价值页。

- `preview/components-audit-chain.html`  
  检查全链路审计、`taskid`、日志表格、Token 明细和状态链路。源证据：全链路审计、taskid 异步机制页面。

- `preview/components-queue-billing.html`  
  检查队列削峰、并发控制、资源计费和规则引擎面板。源证据：上游并发、资源计费、配置化规则引擎页面。

- `preview/components-distribution.html`  
  检查三级分销层级、渠道结算、规则状态与风险提示。源证据：三级分销模式页面。

更新或新增 preview 文件时，必须同步修改本节。

## Reuse Workflow

1. 先读 `DESIGN.md`，确认产品语义和不可编造边界。
2. 在新 artifact 的第一份样式中加载或粘贴 `colors_and_type.css`。
3. 使用 `preview/` 里的 focused cards 校准颜色、字体、间距和组件。
4. 需要控制台原型时，从 `ui_kits/app/` 复制组件结构，保留业务模块命名。
5. 需要品牌资产时优先使用 `assets/brand/` 和 `assets/product/`，不要重绘 PDF 中已抽取的字标或截图。
6. 如果未来补充源码、Figma 或字体文件，先放入 `context/` 与 `fonts/`，再更新 provenance、README、SKILL 和 tokens。

## Review Priorities

- P0：深色 Joyrouter 气质是否成立；真实资产是否被引用；控制台模块是否具体；README manifest 是否与 `preview/` 同步。
- P1：组件是否覆盖模型接入、路由、审计、队列、计费、分销；文字是否保留产品术语。
- P2：动效、发光和装饰是否克制；金色强调是否少而准。

## Provenance

Formalized by Open Design from candidate 347a618f-a632-442b-a0df-6df53ad8917d.
