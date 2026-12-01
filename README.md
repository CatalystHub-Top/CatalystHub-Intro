<p align="center">
  <img src="./assets/logo.png" width="76" height="76" alt="CatalystHub Logo" />
</p>

<h1 align="center">CatalystHub 工作台</h1>

<p align="center">
  <strong>不绑死单一引擎，把本地 AI Agent 沉淀成长期复利的工作台</strong>
</p>

<p align="center">
  <a href="https://www.catalysthub.top">官网入口</a> ·
  <a href="https://www.catalysthub.top/product/demo">宣传片与实景演示</a> ·
  <a href="https://www.catalysthub.top/product/features">核心能力</a> ·
  <a href="https://www.catalysthub.top/product/start">三步上手</a> ·
  <a href="./README.en.md">English</a>
</p>

---

> 本仓库为 **CatalystHub 工作台** 的公开产品介绍、使用指南与反馈入口（不含项目源码）。
> **当前处于内测阶段，仅开放部分名额**（分批审核发放）。访问官网了解更多或提交申请：**https://www.catalysthub.top**

## 宣传片与 3 分钟实景演示

官网演示页提供两支支持章节跳转与手机横屏全屏播放的 1080p 视频——**2 分钟产品宣传片**讲清整体定位，**3 分 19 秒实景操作演示**（虚构公司数据、全程真实执行）完整跑完一次「本地资料与 Obsidian 起步 → 按需装 Skill 生成交互 HTML 研报 → 划选引用原地改稿 → 换模型续写并回写知识库 → 转发进群由同事 `@` 独立 Agent → 会话与群定时简报 → 对话调用与外部 HTTP SSE 接口」的全链路：

<p align="center">
  <a href="https://www.catalysthub.top/product/demo">
    <img src="./assets/00-live-demo-cover.jpg" alt="点击观看 CatalystHub 宣传片与 3 分钟实景演示" />
  </a>
</p>

<p align="center">
  <a href="https://www.catalysthub.top/product/demo"><strong>▶ 前往官网观看产品宣传片与 3 分钟实景演示（带章节目录）</strong></a>
</p>

## 为什么做 CatalystHub

使用本地 AI Agent 一段时间后，「手机远程派活」只是入场券。真正反复拖慢效率的，往往是四件更实际的事：单一官方订阅撞上限额后没法无缝换引擎、初稿生成之后还要在黑框终端里反复盲改、自己的代码库和本地 Obsidian 笔记接不进云端沙盒，以及个人跑顺的工作流没法安全地共享给同事。

**CatalystHub** 不重造底层模型循环，而是直接站在你本机已有的 **Claude Code、Codex、Antigravity** 原生引擎之上，同时收口 **DeepSeek、Kimi、智谱 GLM、千问、MiniMax** 等第三方 API，在上面统一垫出一层引擎无关的长期记忆、工具配置、数据连接、同屏精修与协作底座。底层引擎随时可换，积累在工作台里的资料、规则与能力不搬家。

---

## 四个核心优势

| 维度 | 核心机制 | 解决的实际问题 |
|---|---|---|
| **1. 多引擎自由切换，记忆不断层** | 统一调度本机 Claude Code、Codex、Antigravity 与第三方 API，共用工作区、对话历史、`Memory/` 主题记忆与 Tools Hub 工具库 | 主力订阅触达限额时一键切别家引擎，批量整理改走高性价比国产 API，换引擎、换电脑不断层 |
| **2. 同屏看稿直接精修** | 左栏实时预览 Markdown、HTML、CSV 与 PDF 成品，右栏对话修改；支持划选原文带行号引用、点选 HTML 区块、画框截图标注一次返工，支持主线＋支线并行 | 切中「写完初稿之后」占掉 70% 时间的改稿环节，告别黑框盲改 |
| **3. 本地资料免迁移直连** | 代码库与本机 Obsidian 笔记留在自己电脑硬盘，不强制上传搬家；同时打通平台待办（任务／随手记／定期）、常规文档与云盘，通过内置 MCP 读写 | 不是用完即走的云端沙盒，所有任务直接生长在你长期积累的自有资料之上 |
| **4. 克制的本地安全边界 ＋ 独立 Agent 共享** | 客户端出站加密连中继、不暴露本机端口；四档本机目录权限仅本机终端可改；独立 Agent 访问常规文档和云盘可细化到指定文件夹，跨项目调用默认需人工审批 | 把个人跑顺的做法安全封装成独立 Agent，拉进群聊让同事零配置 `@` 使用，或经 HTTP / SSE API 接入外部系统 |

---

## Agent 全景使用一览

从个人探索的 **Agent 对话**，到固化复用的 **独立 Agent**，覆盖五路数据直连、Tools Hub 能力装配（Skill / MCP / 组件）、五种日常用法以及跨项目审批与多 Agent 互调：

![CatalystHub Agent 使用全景](./assets/06-agent-demo-overview.jpg)

---

## 真实界面预览

### 同屏分栏预览与划选原文精修

左侧直接核对 Markdown / HTML / PDF 成品，划选任意段落自动带行号引用到右侧对话框，一次改到位。

![同屏分栏与划选精修](./assets/01-split-quote.png)

### 本机 Obsidian 免迁移直连

直接接入电脑上已有的 Obsidian 知识库，网页与手机随时读写检索，资料留在本地硬盘不搬家。

![本机 Obsidian 免迁移直连](./assets/02-obsidian.png)

### Tools Hub：Skill、MCP 与组件跨引擎复用

把常用方法沉淀成 Skill、外部工具接成 MCP、高频组合打包成组件；按「固定内置 / 默认启用 / 按需开启 / 会话专用」四档装配，换引擎自动同步目录。

![Tools Hub 能力库](./assets/03-tools-hub.png)

### 个人流程一键变群聊独立 Agent

把跑通的工作流封装成独立 Agent，按文件夹限定文档与云盘访问范围后直接拉进群聊，同事 `@` 即可使用，也支持定时向群里汇报。

![群聊独立 Agent 按人 @ 协作](./assets/04-group-agent.png)

### 本机锁定的四档目录安全权限

隔离、其他只读、常规（默认）、完全放开四档目录权限只能在本机终端修改（网页端只读），默认保护其他工作区不被误改。

![本机四档目录安全权限](./assets/05-security.png)

---

## 四套拿来就能用的实用方案

1. **主力订阅 ＋ 国产 API 兜底**：复杂攻坚用 Claude Code / Codex / Antigravity，整理摘要、批量改稿一键切 DeepSeek / Kimi / 智谱 / 千问，不断档也省额度。
2. **手机异步派活 ＋ 电脑同屏精修**：通勤时用手机（PWA）先让家里或办公室电脑把初稿跑完，关掉网页不中断、跑完推送提醒，回电脑后同屏划选精修并一键分享文档链接。
3. **自有知识库 ＋ 长期记忆复利**：挂上本机 Obsidian，把零碎想法放进随手记、原始研报存云盘，文风和判断口径沉淀进 `Memory/` 与 Skill，一两个季度后换新模型也无需从头教。
4. **常驻主机定时巡检 ＋ 独立 Agent 进群**：旧电脑或 Mac mini 常驻按计划自动巡检推简报，跑顺的流程封装成目录限权的独立 Agent 进群 `@` 协作，私人文件夹完全不可见。

---

## 引擎接入与合规使用说明

CatalystHub 本身**不托管、不共享、不转售**任何大模型账号或算力，所有引擎均在用户自有电脑本地运行并由用户自行配置凭据：

- **个人订阅仅限本人交互使用**：你在本机登录的 Claude Code、Codex、Antigravity 等个人订阅账号，仅用于你本人跨电脑与手机的交互式工作流，请遵守对应模型厂商的服务条款（ToS）。
- **多人协作、定时自动化与外部接口请使用官方 API Key**：涉及群聊多人 `@` 协作、无人值守定时巡检或经 HTTP / SSE 接口对接外部系统时，请为对应独立 Agent 配置官方按量付费的 API Key（或符合服务商商业授权条款的账号），切勿将仅限个人交互的订阅用于多人共享。

---

## 快速开始（三步接入）

支持 **macOS、Windows、Linux**，不强制海外订阅，手头有 Claude / Codex / Antigravity 订阅或任意主流国产 API Key 即可起步：

1. **申请或注册账号**：当前内测仅开放部分名额。访问 [https://www.catalysthub.top](https://www.catalysthub.top) 用邮箱注册（有邀请码直接开通；无邀请码可填写使用场景提交申请，分批审核开通）。
2. **按全屏引导绑定电脑**：登录后跟随「新手引导」完成 CLI 工具与客户端配对（首次约 20–30 分钟，也可直接交给电脑上已有的 Agent 代装）。
3. **随时发起与精修**：在网页或手机新建 Agent 对话，指定执行电脑与引擎即可开始；关掉页面任务照常在电脑推进，完成后推送提醒。

---

## 内测申请与问题反馈

**当前内测仅开放部分名额**，按使用场景分批审核放行；同时支持小团队接入与企业版私有化定制：

- **官网与完整介绍**：[https://www.catalysthub.top](https://www.catalysthub.top)
- **功能建议与问题反馈**：欢迎在本仓库提交 [Issue](../../issues/new/choose)
- **在线免登录意见反馈**：[https://www.catalysthub.top/product/feedback](https://www.catalysthub.top/product/feedback)
