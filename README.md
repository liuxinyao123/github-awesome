# GitHub 项目收藏库

> 一个持续维护的优秀开源项目清单,按主题分类整理。
> 发现好项目?提个 PR 加进来 👇

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/liuxinyao123/github-awesome/pulls)
[![Last Update](https://img.shields.io/badge/Last%20Update-2026--12--30-blue.svg)](#维护记录)
[![Verified Links](https://img.shields.io/badge/Links-抽查%20验证-orange.svg)](#维护记录)

---

## 📑 目录

- [🤖 AI 与大模型](#-ai-与大模型)
  - [AI 框架与平台](#ai-框架与平台)
  - [AI Agent 创新项目](#ai-agent-创新项目)
  - [Claw 生态与衍生品](#claw-生态与衍生品)
  - [RAG 与知识库](#rag-与知识库)
  - [Vector Database](#vector-database)
  - [LLM 推理与服务](#llm-推理与服务)
- [🛠️ 开发工具与环境](#️-开发工具与环境)
  - [开发工具](#开发工具)
  - [云原生 / DevContainers](#云原生--devcontainers)
- [🏢 企业协作](#-企业协作)
- [🎨 前端开发](#-前端开发)
- [🌐 企业级 AI 协作平台全景](#-企业级-ai-协作平台全景)
- [按用途浏览项目](#按用途浏览项目)
- [📐 贡献指南](#-贡献指南)
- [📅 维护记录](#-维护记录)

---

## 🤖 AI 与大模型

### AI 框架与平台

> 通用 AI 助手、LLM 应用开发框架、模型转换工具

- [alibaba/ANOLISA](https://github.com/alibaba/ANOLISA) — 阿里巴巴开源项目,可能与机器学习、数据分析或系统优化相关
- [openclaw/openclaw](https://github.com/openclaw/openclaw) — OpenClaw 开源 AI 助手框架
- [owenliang/llm-wiki](https://github.com/owenliang/llm-wiki) — llm-wiki 项目实现,基于 [karpathy/llm-wiki.md](https://github.com/karpathy/llm-wiki.md)
- [roboflow/supervision](https://github.com/roboflow/supervision) — 可复用计算机视觉工具库,封装检测/分割/跟踪/标注等通用 CV 流程
- [lobehub/lobehub](https://github.com/lobehub/lobehub) — 下一代多智能体协作平台,Agent 作为工作交互单元
- [anthropics/claude-code](https://github.com/anthropics/claude-code) — Anthropic Claude Code 编码助手
- [continuedev/continue](https://github.com/continuedev/continue) — 开源 IDE AI 辅助编码
- [kyegomez/OpenAGI](https://github.com/kyegomez/OpenAGI) — 开源多智能体框架
- [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid) — 基于文本的图表生成
- [OpenBMB/PilotDeck](https://github.com/OpenBMB/PilotDeck) — 面向任务的 AI Agent 生产力平台,以"WorkSpace"为单位的开源 Agent 操作系统,清华 THUNLP / ModelBest / OpenBMB 联合出品,原生支持 MCP
- [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) — Agent 原生应用前端框架,Generative UI / shared state / human-in-the-loop,支持 React/Angular/Vue/React Native
- [openai/plugins](https://github.com/openai/plugins) — OpenAI 官方 Codex 插件示例集,涵盖 Figma/Notion/iOS/macOS/Web/Expo/Netlify/Remotion 等
- [aaif-goose/goose](https://github.com/aaif-goose/goose) — 通用开源 AI Agent,desktop app + CLI + API,Rust 实现,支持 15+ 模型提供商与 70+ MCP 扩展(Linux 基金会 AAIF 托管)
- [apple/coreai-models](https://github.com/apple/coreai-models) — Apple Core AI 模型导出配方、Python 原语与 Swift 运行时,支持端侧 AI 部署
- [microsoft/BitNet](https://github.com/microsoft/BitNet) — 微软开源 1-bit 大模型压缩技术

### AI Agent 创新项目

> 近期 GitHub Trending 热门 Agent 项目

- [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) — 自演化长期记忆系统,跨 Agent 平台(Claude Code/Codex/OpenClaw/Hermes)的可移植记忆层,Markdown + SQLite + LanceDB 本地存储,支持多模态摄入
- [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) — 跨平台 30 天话题研究 agent skill(Reddit/HN/Twitter/YouTube 等),兼容 Claude Code/Codex/Cursor/Copilot/Gemini CLI
- [MemPalace/mempalace](https://github.com/MemPalace/mempalace) — 本地优先的 AI 长期记忆系统,96.6% R@5 raw on LongMemEval,可插拔后端,零 API 调用
- [bytedance/deer-flow](https://github.com/bytedance/deer-flow) — DeerFlow 2.0,开源超级代理工具:子代理 + 内存 + 沙箱 + 可扩展技能
- [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) — "AI 人才市场",为 Claude Code / Cursor 准备的多角色 Agent 库(纯提示词工程)
- [obra/superpowers](https://github.com/obra/superpowers) — AI 编程 Agent 的"技能商店"和系统化开发方法论
- [google/skills](https://github.com/google/skills) — Google 官方 Agent Skills 仓库,涵盖 Gemini API / Cloud / Agent Platform 等技能包
- [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) — "反水货"前端 Agent 技能包,升级 AI 生成 UI 的排版/字体/动效/留白,兼容 Codex/Cursor/Claude Code
- [666ghj/MiroFish](https://github.com/666ghj/MiroFish) — 简洁通用的群体智能预测引擎
- [volcengine/OpenViking](https://github.com/volcengine/OpenViking) — 字节火山引擎开源的 AI Agent 上下文数据库
- [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) — 给 AI Agent 一键装上互联网能力(YouTube/Twitter/Reddit 等平台)
- [lightpanda-io/browser](https://github.com/lightpanda-io/browser) — 专为 AI 设计的无头浏览器
- [colorizeblob/impeccable](https://github.com/colorizeblob/impeccable) — AI 执行的安全检查层
- [alibaba/page-agent](https://github.com/alibaba/page-agent) — 阿里巴巴开源的网页 AI 自动化 Agent
- [alibaba/Logics-Parsing](https://github.com/alibaba/Logics-Parsing) — 阿里巴巴开源逻辑解析工具
- [supermemoryai/supermemory](https://github.com/supermemoryai/supermemory) — 开源 AI 记忆管理系统
- [OpenBMB/ChatDev](https://github.com/OpenBMB/ChatDev) — 清华开源 AI Agent 编程协作平台
- [context-hub/context-hub](https://github.com/context-hub/context-hub) — AI 上下文压缩/存储/复用工具
- [brexhq/deepagents](https://github.com/brexhq/deepagents) — 规模化多智能体开发框架
- [badlogic/pi-mono](https://github.com/badlogic/pi-mono) — 轻量级模块化 AI Agent 执行框架(OpenClaw 设计理念来源)
- [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) — Claude Code 从入门到精通实战教程
- [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) — AI 工程全栈开源教学:503 节课 / 20 阶段 / 4 语言(Python/TS/Rust/Julia),从线性代数手写实现到自主智能体群
- [docling-project/docling](https://github.com/docling-project/docling) — 文档处理工具,支持高级 PDF 理解,无缝集成 gen AI 生态
- [Crosstalk-Solutions/project-nomad](https://github.com/Crosstalk-Solutions/project-nomad) — 自包含的离线生存计算机,离线优先
- [nousresearch/hermes-agent](https://github.com/nousresearch/hermes-agent) — The agent that grows with you,Nous Research 出品
- [ultraworkers/claw-code](https://github.com/ultraworkers/claw-code) — Rust 语言开发的高性能编程辅助工具,基于 oh-my-codex 架构
- [xiaohuailabs/xiaohu-video-translate](https://github.com/xiaohuailabs/xiaohu-video-translate) — 一键把外语视频转成中文字幕视频 + 文稿的 Agent Skill,本地 Whisper 转写零 API 费

### Claw 生态与衍生品

> OpenClaw 衍生的多语言/多场景版本与配套工具

**核心 & 容器化**
- [openclaw/openclaw](https://github.com/openclaw/openclaw) — 本轮"龙虾"热潮的源头
- [justlovemaki/OpenClaw-Docker-CN-IM](https://github.com/justlovemaki/OpenClaw-Docker-CN-IM) — 打通国产 IM(飞书/微信/钉钉)的 OpenClaw Docker 镜像
- [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) — OpenClaw 社区魔改版本
- [antgroup/ClawAegis](https://github.com/antgroup/ClawAegis) — 蚂蚁集团维护的 OpenClaw 运行时保护插件

**不同实现语言/场景**
- [OpenBMB/EdgeClaw](https://github.com/OpenBMB/EdgeClaw) — 清华开源,断网也能干活的端侧 AI 智能体
- [memovai/mimiclaw](https://github.com/memovai/mimiclaw) — MimiClaw:5 美元芯片上的 AI 助手
- [qwibitai/nanoclaw](https://github.com/qwibitai/nanoclaw) — NanoClaw:把安全隔离做到极致
- [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) — ZeroClaw:Rust 打造的极速守护进程
- [sipeed/picoclaw](https://github.com/sipeed/picoclaw) — PicoClaw:来自中国的 Go 语言轻量选手
- [warengonzaga/tinyclaw](https://github.com/warengonzaga/tinyclaw) — TinyClaw:做"人格"而不只做"工具"
- [nearai/ironclaw](https://github.com/nearai/ironclaw) — IronClaw:NEAR AI 的安全堡垒
- [nullclaw/nullclaw](https://github.com/nullclaw/nullclaw) — NullClaw:Zig 语言的终极极限挑战

**企业级框架**
- [bytebot-ai/bytebot](https://github.com/bytebot-ai/bytebot) — ByteBot:拥有完整虚拟桌面的桌面智能体
- [agentscope-ai/CoPaw](https://github.com/agentscope-ai/CoPaw) — CoPaw:AgentScope 生态的协作智能体框架
- [agentscope-ai/HiClaw](https://github.com/agentscope-ai/HiClaw) — 企业级多智能体操作系统,基于 Matrix 协议

### RAG 与知识库

> 检索增强生成(RAG)框架与文档处理工具

- [Agents365-ai/zotero-rag-cli](https://github.com/Agents365-ai/zotero-rag-cli) — Zotero 文献库 R 语义检索 CLI 工具
- [docling-project/docling](https://github.com/docling-project/docling) — 文档处理工具,支持高级 PDF 理解
- [safishamsi/graphify](https://github.com/safishamsi/graphify) — AI 编程助手技能:将代码/文档/论文/图片转换为可查询的知识图谱
- [Yrzhe/pagefly](https://github.com/Yrzhe/pagefly) — 个人知识操作系统:捕获 → 提炼 → 编译 → 服务
- [refactoringhq/tolaria](https://github.com/refactoringhq/tolaria) — Markdown 知识库桌面管理工具,files-first / git-first,10k+ 笔记实测可用,兼容 OpenClaw 记忆存档

### Vector Database

> 向量数据库与近似最近邻(ANN)搜索库

- [RyanCodrai/turbovec](https://github.com/RyanCodrai/turbovec) — Rust 实现的 TurboQuant 向量索引,基于 Google Research 算法,无码本训练,本地存储比 FAISS 快 12-20%(ARM)

### LLM 推理与服务

> 本地推理引擎、高性能服务框架、模型量化与加速

- [microsoft/BitNet](https://github.com/microsoft/BitNet) — 1-bit 大模型压缩与推理
- [待补充] — 该分类尚待收录项目,欢迎 PR 推荐

---

## 🛠️ 开发工具与环境

### 开发工具

- [marp-team/marp-cli](https://github.com/marp-team/marp-cli) — 用 Markdown 写 PPT
- [nodejs/node](https://github.com/nodejs/node) — Node.js JavaScript 运行时
- [pm2/pm2](https://github.com/pm2/pm2) — Node.js 进程管理器

### 云原生 / DevContainers

- [microsoft/vscode-dev-containers](https://github.com/microsoft/vscode-dev-containers) — Docker + DevContainers,基于容器而非完整虚拟机
- [loft-sh/devpod](https://github.com/loft-sh/devpod) — 开源云开发环境管理器,支持 Docker/Kubernetes/VM 多种后端
- [coder/code-server](https://github.com/coder/code-server) — 远程 IDE,运行在虚拟机/容器中的 VS Code
- [gitpod-io/openvscode-server](https://github.com/gitpod-io/openvscode-server) — 基于 VS Code 的轻量级远程开发
- [gitpod-io/gitpod](https://github.com/gitpod-io/gitpod) — 云原生开发环境,SaaS + 自托管
- [kasmtech/KasmVNC](https://github.com/kasmtech/KasmVNC) — 容器化桌面工作区,提供完整浏览器桌面环境
- [hashicorp/vagrant](https://www.vagrantup.com/) — QEMU + Vagrant,经典虚拟机组合
- [lima-vm/lima](https://github.com/lima-vm/lima) — macOS 上运行 Linux 虚拟机
- [canonical/multipass](https://github.com/canonical/multipass) — Canonical 出品,一键创建 Ubuntu 虚拟机
- [firecracker-microvm/firecracker](https://github.com/firecracker-microvm/firecracker) — AWS 开源轻量级微虚拟机,极快启动,适用于 Serverless

---

## 🏢 企业协作

- [nextcloud/server](https://github.com/nextcloud/server) — 开源私有云与协作平台
- [onlyoffice/DocumentServer](https://github.com/onlyoffice/DocumentServer) — 开源在线办公文档编辑器
- [casbin/casbin](https://github.com/casbin/casbin) — 开源访问控制权限框架

---

## 🎨 前端开发

- [shadcn/ui](https://github.com/shadcn/ui) — 漂亮的 React 组件库
- [tailwindlabs/tailwindcss](https://github.com/tailwindlabs/tailwindcss) — 实用优先的 CSS 框架
- [hono/hono](https://github.com/hono/hono) — 轻量快速的 Web 框架

---

## 🌐 企业级 AI 协作平台全景

> 商业化产品与开源项目一览

### 开源框架(Claw 类)

- [openclaw/openclaw](https://github.com/openclaw/openclaw) — 本轮"龙虾"热潮的源头,开源本地 AI 智能体框架
- [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) — 给 Claude Code / Cursor 准备的"AI 人才市场"
- [obra/superpowers](https://github.com/obra/superpowers) — AI 编程 Agent 的"技能商店"

### 大厂产品(Claw 类)

- [阿里 JVS Claw / CoPaw](https://docs-jvs.wuying.com/zh/docs/intro/) — 阿里版"龙虾",支持一键云端部署(未开源)
- **智谱 AutoClaw** — 国内首个一键安装的本地版 OpenClaw,预置 50+ 技能(未开源)
- [QClaw](https://qclaw.qq.com/) / [WorkBuddy](https://copilot.tencent.com/work/) — 腾讯电脑管家出品,5000+ 技能生态(未开源)
- **ArkClaw** — 字节跳动/火山引擎,云上 SaaS 版,深度集成飞书(未开源)
- [红手指 Operator](https://hongshouzhi.baidu.com/openclaw/) — 百度,移动版 OpenClaw,基于云手机技术(未开源)
- [Xiaomi Miclaw](https://miclaw.xiaomi.com/) — 小米,端侧 AI 智能体,2026 年 3 月封闭测试中(未开源)
- [小艺 Claw](https://xiaoyi.huawei.com/openclaw) — 华为,HarmonyOS 专属,系统级集成(未开源)
- [MaxClaw](https://agent.minimax.io/max-claw) — MiniMax,基于 MiniMax M2.5 模型,支持 Telegram/Discord/Slack(未开源)

### 企业级 AI 协作平台

- [悟空 (WuKong)](https://www.dingtalk.com/wukong) — 阿里/钉钉,企业级 AI 原生工作平台,邀测中(未开源)
- [aily](https://aily.feishu.cn/) — 字节/飞书,企业级智能体开发平台(未开源)
- [Copilot Studio](https://www.microsoft.com/copilot-studio) — 微软,全球企业级市场领导者(未开源)
- [Agentforce](https://www.salesforce.com/agentforce) — Salesforce,CRM 智能体(未开源)
- [Now Assist](https://www.servicenow.com/now-assist) — ServiceNow,业务流程自动化(未开源)

---

## 按用途浏览项目

本次新增 263 个公开仓库。点击分类展开清单，使用或分发前请查看各项目的许可证。

<details>
<summary>设计与办公文档（22）</summary>

- [0kzh/glisse](https://github.com/0kzh/glisse) — 为 Web 页面提供 iOS 26 Liquid Glass 风格的 UI 组件/效果。
- [66HEX/frame](https://github.com/66HEX/frame) — FFmpeg 图形界面。
- [baidu/Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) — 百度开源的多模态图像转 SVG 矢量图模型，利用视觉 Token 压缩与稀疏 MoE 解码器，将高分辨率图表、线框图、CAD 等转为可编辑的复杂 SVG 代码。
- [ChenLiu-1996/figures4papers](https://github.com/ChenLiu-1996/figures4papers) — 生成论文图表的 Python 工具。
- [dream-num/univer](https://github.com/dream-num/univer) — 可嵌入的表格、文档与演示等办公组件。
- [Ebony-Vinyl/EAC-design-world](https://github.com/Ebony-Vinyl/EAC-design-world) — 本地视频制作与设计插件套件。
- [emilkowalski/skills](https://github.com/emilkowalski/skills) — 面向设计师和工程师的界面设计、交互与前端开发技能集。
- [gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles) — Rust 跨平台文件管理器，支持双窗格、标签页及压缩包浏览。
- [Jasper-Jiang01/Formo](https://github.com/Jasper-Jiang01/Formo) — 拆解品牌参考图，在本地画布上比较视觉方案。
- [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) — 逐镜分析画面、字幕、剪辑与声音。
- [kepano/kepano-obsidian](https://github.com/kepano/kepano-obsidian) — Obsidian 笔记库模板与个人知识管理方法。
- [Koimsurai/Arke](https://github.com/Koimsurai/Arke) — 用 Rust 和 GPUI 构建的 Windows 文件管理器。
- [lattice-writer/lattice](https://github.com/lattice-writer/lattice) — macOS 本地优先 LaTeX 编辑器，支持 PDF 与 Overleaf。
- [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) — 为 AI 编程助手提供配色、排版与交互建议，统一多平台界面风格。
- [OpenAEC-Foundation/open-pdf-studio](https://github.com/OpenAEC-Foundation/open-pdf-studio) — 面向工程图纸的开源 PDF 查看与编辑器，提供批注、比例测量、版本对比和图纸管理等能力。
- [opendatalab/MinerU](https://github.com/opendatalab/MinerU) — 将复杂 PDF 和 Office 文档转为 Markdown 或 JSON，用于知识库索引与模型读取。
- [Pilipala9919/MarcoMovie](https://github.com/Pilipala9919/MarcoMovie) — Android TV 播放器工具，不含媒体资源。
- [sarpstar/cinecode](https://github.com/sarpstar/cinecode) — 用代码生成短片、音乐视频和广告。
- [storytold/pdfcraft](https://github.com/storytold/pdfcraft) — 用 Rust 构建的 PDF 阅读与管理工具，可合并、拆分和保护 PDF，并提供 CLI/MCP 供 Agent 操作。
- [storytold/wordcraft](https://github.com/storytold/wordcraft) — 用 Rust 构建的 Microsoft Word 兼容文字处理器，项目定位为从头实现的开源替代品。
- [thesysdev/openui](https://github.com/thesysdev/openui) — 围绕生成式 UI 的开放标准项目，供应用或 Agent 以结构化方式生成界面。
- [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) — Claude Code 技能，可把技术概念转成可交互的等距机械结构图，输出 SVG、WebGL 或 3D 展示。

</details>

<details>
<summary>音视频与数字创作（32）</summary>

- [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) — 按文字提示生成二维角色动作图集、地图、透明图帧和 GIF。
- [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) — 文字生成完整歌曲的音乐模型，支持本地多种推理框架。
- [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) — 使用 Blood 语言以代码定义和渲染影片。
- [anonymousjav/AvPlayRelease](https://github.com/anonymousjav/AvPlayRelease) — 跨平台在线媒体播放应用，支持资源浏览与内置播放器。
- [auralis-project/auralis](https://github.com/auralis-project/auralis) — 模拟室内外声学环境，试听空间对声音传播的影响。
- [binkljinokef/hyperframes](https://github.com/binkljinokef/hyperframes) — 用 Claude Code 辅助剪辑视频，在时间线上逐帧调整素材和预览。
- [browser-use/video-use](https://github.com/browser-use/video-use) — 面向 Agent 的视频剪辑 Skill，涉及删停顿、字幕、调色和动画。
- [cheng8214/LenoMusic](https://github.com/cheng8214/LenoMusic) — 支持多个音乐平台的下载客户端。
- [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) — 本地语音创作工具，项目介绍列出声音克隆、语音设计、视频配音、转录和有声书制作等用途。
- [dramaclaw/dramaclaw](https://github.com/dramaclaw/dramaclaw) — 从剧本到视频成片的 AIGC 引擎，面向短剧、广告和电商视频。
- [facebookincubator/origami-oss](https://github.com/facebookincubator/origami-oss) — Meta 的 macOS 交互原型工具，可设计、演示和测试界面行为。
- [facebookresearch/DeFormer](https://github.com/facebookresearch/DeFormer) — 音乐音源分离研究项目，从混合音频中分离不同声音来源。
- [finnmckenty/NTSCRT](https://github.com/finnmckenty/NTSCRT) — macOS 复古电视与 VHS 图像效果工具，模拟 NTSC/CRT 画面。
- [google/GNM](https://github.com/google/GNM) — 参数化人体模型和感知工具生态，当前从头部模型开始。
- [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) — 根据主题或关键词自动生成短视频。
- [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) — 用 HTML 编写并渲染视频的工具，针对 Agent 驱动的视频制作流程。
- [hridaya423/kelvin](https://github.com/hridaya423/kelvin) — 兼容 KiCad 文件的 PCB 设计工具，提供板级工作流及 MCP 接口。
- [hypit-ai/hypit](https://github.com/hypit-ai/hypit) — 参考视频的改编与批量变体制作工具，涉及文案、人物与素材替换。
- [jamesondh/chimera-vocal-synth](https://github.com/jamesondh/chimera-vocal-synth) — 可唱歌、说话和节奏表演的声音合成器。
- [jasoncheng7115/jt-live-whisper](https://github.com/jasoncheng7115/jt-live-whisper) — 本地语音转录、翻译及批处理工具，涉及说话人区分和会议摘要。
- [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) — 通过代码和编程智能体制作产品发布影片与动态视觉设计。
- [margbug01/MyDouyin](https://github.com/margbug01/MyDouyin) — 使用 Go 构建的抖音与红果短剧原生桌面客户端，支持 macOS/Windows；页面描述涉及流式播放及弹幕评论。
- [robbietilton/Compositor](https://github.com/robbietilton/Compositor) — 面向 macOS 的图像编辑软件，定位为 Photoshop 替代品，提供桌面端图像处理流程。
- [RxinnotRstar/Rxinns-video-museum](https://github.com/RxinnotRstar/Rxinns-video-museum) — 收录原始渠道难以找到的视频作品。
- [storytold/artcraft](https://github.com/storytold/artcraft) — 面向艺术家、设计师和电影制作人的创作引擎，覆盖 3D 图形、图像生成与视频创作方向。
- [storytold/filmcraft](https://github.com/storytold/filmcraft) — 用 Rust 开发的视频剪辑软件，按 Premiere Pro 工作流实现时间线及音视频编辑能力。
- [storytold/lightcraft](https://github.com/storytold/lightcraft) — 用 Rust 开发的照片处理软件，围绕图片整理和调色工作流重新实现 Lightroom 类功能。
- [storytold/photocraft](https://github.com/storytold/photocraft) — Rust 开源图像编辑器，按 Photoshop 功能方向实现，仍处早期阶段。
- [storytold/vectorcraft](https://github.com/storytold/vectorcraft) — 用 Rust 开发的矢量图形编辑器，按 Illustrator 功能方向实现设计和绘图工作流。
- [threerocks/sweety-handdraw-video](https://github.com/threerocks/sweety-handdraw-video) — 可把主题或文章转换为手绘讲解视频，包含线条绘制、文字书写和配音流程。
- [VUILabsAI/Luna-Translator](https://github.com/VUILabsAI/Luna-Translator) — 自托管实时语音互译工具，提供实时字幕和翻译语音，并含 Web 社区版及 Go API 快速接入方式。
- [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) — 在本地把播客、访谈或课程剪成短视频，并生成字幕、封面和发布文案。

</details>

<details>
<summary>其他工具与资源（42）</summary>

- [4lwayz/portwatch-vi](https://github.com/4lwayz/portwatch-vi) — 追踪 GTA VI 社区移植和模拟工作的进展，页面称每日更新。
- [adriadam10/mkw-recomp](https://github.com/adriadam10/mkw-recomp) — 将 Mario Kart World 静态重编译为可在 PC 运行的原生程序。
- [AjncSystem/ShadowOfTheColossus-PC](https://github.com/AjncSystem/ShadowOfTheColossus-PC) — 《汪达与巨像》PS4 版的原生 Windows 移植项目；需用户自行提供游戏文件，仓库不包含游戏资产。
- [Albert-Weasker/niubigeo](https://github.com/Albert-Weasker/niubigeo) — 跟踪品牌在 AI 回答中的曝光情况，生成竞品对比报告。
- [anefzaoui/misterdownloadmanager](https://github.com/anefzaoui/misterdownloadmanager) — Rust 编写的跨平台开源下载管理器。
- [anthropics/financial-services](https://github.com/anthropics/financial-services) — 金融工作场景的 Skills、连接器与示例。
- [bex-co/beancount-io](https://github.com/bex-co/beancount-io) — 手机复式记账工具，用纯文本保存账目，方便人和 AI 共同处理。
- [boykopovar/AnyPS5](https://github.com/boykopovar/AnyPS5) — 把 PS5 可执行文件转换为可在 Linux 或 Windows 原生运行的程序，面向游戏移植和兼容性研究。
- [clshortfuse/renodx](https://github.com/clshortfuse/renodx) — DirectX 游戏画面改造引擎。
- [commaai/openpilot](https://github.com/commaai/openpilot) — 开源机器人操作系统，目前主要用于支持车型的驾驶辅助。
- [Downvid/downvid](https://github.com/Downvid/downvid) — 基于 yt-dlp 与 FFmpeg 的跨平台视频下载工具。
- [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) — 可自行托管的健身训练记录工具，支持安排计划、记录动作和追踪肌群负荷，并可导入其他应用数据。
- [FelipePrado0/SpartanPort](https://github.com/FelipePrado0/SpartanPort) — 社区项目，目标是在 Windows 10/11 上通过 Vulkan 和补丁原生运行《战神 III 重制版》。
- [FluentRead/FluentRead](https://github.com/FluentRead/FluentRead) — 开源浏览器扩展，提供网页双语翻译和阅读辅助。
- [Frizti/Fritchii](https://github.com/Frizti/Fritchii) — 另一独立实验性 Switch 2 模拟器。
- [fyzugx/DEsk](https://github.com/fyzugx/DEsk) — 面向 Linux Wayland 的完整桌面环境，把窗口、Dock、应用列表等设计成拟物化“书桌”界面。
- [google-deepmind/mujoco](https://github.com/google-deepmind/mujoco) — 多关节与接触动力学物理仿真引擎。
- [google/meridian](https://github.com/google/meridian) — Google 营销组合建模框架，评估渠道贡献并辅助分配广告预算。
- [isaac-btw/AmericasLauncher](https://github.com/isaac-btw/AmericasLauncher) — Windows 启动器项目，用于在 Xbox Series X|S 的 GDK 兼容层环境中运行与管理游戏和应用。
- [jhaizhou-ops/d2r-mobile](https://github.com/jhaizhou-ops/d2r-mobile) — 《暗黑破坏神 II：狱火重生》的 iOS/macOS 兼容层，项目称可原生运行用户自备的 Switch 游戏副本。
- [jhaizhou-ops/S2Arm](https://github.com/jhaizhou-ops/S2Arm) — Switch 游戏 ARM64 原生重编译到 Apple 设备，用户自备游戏与密钥。
- [KingKongRobotics/jumper](https://github.com/KingKongRobotics/jumper) — 开源螃蟹形机器人项目，提供设计和实现代码，可用于机器人制作与实验。
- [meliatikah9/puubg](https://github.com/meliatikah9/puubg) — PUBG 游戏辅助工具版本与兼容性目录，含作弊工具信息。
- [mengangs/ipadn](https://github.com/mengangs/ipadn) — iPhone/iPad 应用管理工具，可查找并安装用户拥有的应用及历史版本；依赖侧载签名环境。
- [mxhm11cr/WSM](https://github.com/mxhm11cr/WSM) — 在 Windows 桌面运行 macOS 应用的项目，包含后台运行时和集成式应用窗口。
- [Niko1010/sleep-on-it](https://github.com/Niko1010/sleep-on-it) — 用交互工具比较立即交付与等待模型升级的成本。
- [NotProtonNot/NotProton](https://github.com/NotProtonNot/NotProton) — 为 macOS 版 Steam 启用类似 Linux Steam Play 的游戏体验，并移植部分 Proton 组件以尝试运行 Windows 游戏。
- [nullmoth/nvidia-macos-driver](https://github.com/nullmoth/nvidia-macos-driver) — 面向 macOS 15、Intel/OpenCore 环境中 NVIDIA GeForce RTX 显卡的 Metal 驱动项目，属于实验性兼容方向。
- [Open-Dev-Society/OpenStock](https://github.com/Open-Dev-Society/OpenStock) — 股票市场信息、图表与提醒应用。
- [qingjian-team/qingjian](https://github.com/qingjian-team/qingjian) — 用 Rust 编写的拼音输入法，会在候选词旁显示正在学习语言的译词，支持输入时辅助语言学习。
- [ruvnet/RuView](https://github.com/ruvnet/RuView) — 利用 Wi-Fi 信号做室内存在感知与生命体征监测，无需摄像头。
- [samyin999/busy-clawd](https://github.com/samyin999/busy-clawd) — 在 Claude 桌面端用动画角色展示助手工作状态。
- [sassiestrhihno/boxshelf-beta](https://github.com/sassiestrhihno/boxshelf-beta) — 为游戏与媒体应用提供电视风格的 3D 封面架。
- [SawellApp/Daily-H1B-Sponsorship-Positions-2027](https://github.com/SawellApp/Daily-H1B-Sponsorship-Positions-2027) — 汇总美国 H-1B 职位，区分明确支持签证和仅有雇主历史记录的岗位。
- [shihabal3amri/DiPlay](https://github.com/shihabal3amri/DiPlay) — 面向兼容 Android 车机的 CarPlay 接收端，支持有线和无线连接，目前为公开预览版。
- [sostenesfreitas/ocarina-recomp](https://github.com/sostenesfreitas/ocarina-recomp) — 把《时之笛》重编译为 Windows 原生运行版本；需用户提供游戏副本。
- [stackryze/FreeDomains](https://github.com/stackryze/FreeDomains) — 提供免费域名申领服务的项目。
- [vunokfertoas/gemini-prompts](https://github.com/vunokfertoas/gemini-prompts) — 面向 Gemini 视频与代码生成的提示词和技能合集。
- [we-promise/sure](https://github.com/we-promise/sure) — 开源个人财务管理应用，用于集中查看和管理个人收支与资产。
- [XiaoYouChR/Ghost-Downloader-3](https://github.com/XiaoYouChR/Ghost-Downloader-3) — 支持 HTTP、BT、FTP 和直播录制的跨平台下载管理器。
- [zeeekh35k/moli](https://github.com/zeeekh35k/moli) — 基于其他项目改编的实验仓库，当前功能以项目文档为准。
- [zortos293/Lichii](https://github.com/zortos293/Lichii) — 实验性 Nintendo Switch 2 模拟器。

</details>

<details>
<summary>AI开发者技能（29）</summary>

- [51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3) — Codex 技能和配置集合，提供任务拆解、指令整理、模型选择及完成核验等工作方法。
- [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) — 为 AI 编码代理准备的工程技能集合，围绕生产级软件开发任务提供可复用指导。
- [affaan-m/ECC](https://github.com/affaan-m/ECC) — 为编程助手提供技能、记忆和安全规则。
- [anthropics/skills](https://github.com/anthropics/skills) — Anthropic 发布的可复用 Agent Skills 示例与资源。
- [Arekejoker/qwen21-nsfw-pose-skill](https://github.com/Arekejoker/qwen21-nsfw-pose-skill) — 面向 Qwen-Image 2.1 的图像生成 Skill，提供提示词配方、LoRA 和姿势控制示例。
- [blader/humanizer](https://github.com/blader/humanizer) — 减少文本 AI 生成痕迹的 Agent Skill。
- [Caho1/open-claude-ui](https://github.com/Caho1/open-claude-ui) — 基于对 Claude 桌面端的逆向分析，开源复刻其界面与交互，提供 React 组件、动效引擎和技术手册。
- [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) — 为 Claude Code、Codex、Copilot 等开发助手提供图表设计技能，覆盖多种图表类型并生成 HTML/SVG。
- [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) — 编码 Agent 多阶段安全审计，输出机器可核结果。
- [dickwu/apple-design-skill](https://github.com/dickwu/apple-design-skill) — 基于 Apple Human Interface Guidelines 的跨平台 UI/UX 设计审查 Skill，支持 Flutter、Tauri、Electron、React Native 等AI开发者技能。
- [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) — 面向移动端、Web 和网站的 Agent Skill，用于识别并修正界面中常见的 AI 生成式视觉问题。
- [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) — 用于 AI Agent 软件设计与评审的开源技能。
- [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) — 为编码 Agent 提供现代 Web 开发最佳实践指南，帮助生成符合当前 Web 标准的代码。
- [janestreet/agent_skills](https://github.com/janestreet/agent_skills) — Jane Street 的 Agent Skills 集合。
- [JenkinWoo/sheeridVerify](https://github.com/JenkinWoo/sheeridVerify) — 用于验证流程测试的本地工作台及任务队列。
- [khang99kl/antigravity-pojia](https://github.com/khang99kl/antigravity-pojia) — 集中管理 Antigravity 提示词预设、规则和任务钩子。
- [mattpocock/skills](https://github.com/mattpocock/skills) — 供 AI 编码代理复用的工程技能集合，整理自作者的 .agents 配置，提供开发流程与工程实践指导。
- [meta/astryx](https://github.com/meta/astryx) — 可定制、面向 Agent 的开源设计系统。
- [Nutlope/hallmark](https://github.com/Nutlope/hallmark) — 为 Claude Code、Cursor 和 Codex 提供反“AI 套模板感”的设计 Skill，辅助改善生成界面的视觉质量。
- [pingdotgg/t3code](https://github.com/pingdotgg/t3code) — Ping.gg 开源的 AI 编程 Agent 控制平面，统一管理 Claude Code、Codex、OpenCode 等编码代理，支持本地执行与 Web/移动端远程审查和审批。
- [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) — 协助编程助手分析 LinkedIn 动态、起草帖子和评论并安排发布节奏。
- [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) — 汇集 Claude Code 从辅助编码到智能体工程的实践方法。
- [shifulegend/claude-ready](https://github.com/shifulegend/claude-ready) — 检查仓库并生成 Claude Code 项目规则、权限与钩子。
- [threerocks/hand-drawn-styles](https://github.com/threerocks/hand-drawn-styles) — Claude Code 技能包，可将内容转换为手绘风格的图像生成提示词，内置多种画风。
- [tigerless-labs/cost-xray](https://github.com/tigerless-labs/cost-xray) — 分析 Claude Code 和 Codex 的请求内容及分项费用。
- [tt-a1i/matt-skills-with-to-goal](https://github.com/tt-a1i/matt-skills-with-to-goal) — 扩展 mattpocock/skills，将开发计划拆分为可验收的独立任务。
- [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) — 供 AI Agent 使用的浏览器自动化 CLI。
- [vercel-labs/json-render](https://github.com/vercel-labs/json-render) — 用 JSON 描述并生成 UI 的框架。
- [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) — 收集多个品牌的 DESIGN.md 文件，供编程助手生成风格一致的界面。

</details>

<details>
<summary>AI Agent与编排（43）</summary>

- [adtexterry-lgtm/unigit-ecosystem](https://github.com/adtexterry-lgtm/unigit-ecosystem) — UNIGIT 品牌与生态入口项目。
- [ai-evals-course/evals-skills](https://github.com/ai-evals-course/evals-skills) — 辅助评测审计、错误分析、标注、合成数据和 RAG 评估的技能集。
- [ARahim3/DigUp](https://github.com/ARahim3/DigUp) — 面向 Mac 的本地语义文件搜索，可检索照片、PDF、录音、视频和代码。
- [AtomicBot-ai/atomic-agent](https://github.com/AtomicBot-ai/atomic-agent) — 本地优先 AI Agent，可通过 llama.cpp 运行开放权重模型。
- [BuilderIO/agent-native](https://github.com/BuilderIO/agent-native) — 让用户界面与智能体共享操作、权限和数据的应用框架。
- [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) — DeepSeek Harness 的手机端客户端，可遥控电脑。
- [chubbyguan/chubbyskills](https://github.com/chubbyguan/chubbyskills) — 采集中文平台图文、视频和播客到知识库的 Skills，包含转文字及知识库 MCP。
- [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling) — 从单页提取到大规模爬取的 Python 抓取框架。
- [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) — DeepSeek Harness 的桌面客户端，提供智能体工作流程的桌面入口。
- [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) — 采用插件式架构的 DeepSeek Harness 项目。
- [docker/docker-agent](https://github.com/docker/docker-agent) — Docker 的 Agent 构建和运行工具，支持 YAML 配置、工具集成及多 Agent 协作编排。
- [Ebony-Vinyl/EAC-Desktop](https://github.com/Ebony-Vinyl/EAC-Desktop) — DeepSeek Harness 桌面插件协作平台。
- [Ebony-Vinyl/EAC-Pack](https://github.com/Ebony-Vinyl/EAC-Pack) — 面向 DeepSeek Harness 的桌面插件整合包。
- [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) — 为 Agent 提供网页搜索、抓取和数据源接入 API，支持覆盖 550 多个数据提供方。
- [freestylefly/WeChatBridge](https://github.com/freestylefly/WeChatBridge) — macOS 微信分享扩展，将合并聊天整理为 Markdown 和原始附件，交给 Agent 或知识库。
- [garrytan/gbrain](https://github.com/garrytan/gbrain) — 为 OpenClaw/Hermes Agent 准备的记忆工具集。
- [getzep/graphiti](https://github.com/getzep/graphiti) — 支持增量更新、来源追溯和时间查询的知识图谱框架。
- [greenfield-inc/Pane](https://github.com/greenfield-inc/Pane) — 在终端并行管理编程助手，支持自托管和远程查看任务。
- [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) — 为软件提供 Agent 可用的命令行入口与 CLI 资源。
- [homeassistant-ai/ha-mcp](https://github.com/homeassistant-ai/ha-mcp) — 通过 MCP 将 Home Assistant 智能家居能力接入 AI 助手。
- [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) — AI Agent 独立审计工具，可由人或 Agent 检查 Agent 是否按预期执行任务。
- [iflytek/astron-agent](https://github.com/iflytek/astron-agent) — 用于构建、运行和管理智能体及工作流的平台。
- [KevRojo/Dulus](https://github.com/KevRojo/Dulus) — 可在图形界面、网页、命令行或 Telegram 中使用的智能体工具集合，支持 MCP 与技能扩展，方便用自然语言触发日常操作。
- [lusor-ai/lusor](https://github.com/lusor-ai/lusor) — 采集和整理 iOS、Android 应用数据供智能体使用。
- [lymvista/DeskDive](https://github.com/lymvista/DeskDive) — Rust 桌面屏幕智能体，支持多种模型及 MCP 工具，可用于跨平台桌面操作。
- [microsoft/Agensh](https://github.com/microsoft/Agensh) — 多智能体协作框架，让多个编码智能体共享上下文、分工并验证合并结果。
- [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot) — 开源 Grok Bot 替代项目，带机器人可用虚拟机。
- [monid-ai/monid](https://github.com/monid-ai/monid) — 面向 Agent 工具的统一接入层，通过一个 API 地址和密钥聚合搜索、数据和内容生成工具。
- [MultipleAIModels/multimodels-python-script](https://github.com/MultipleAIModels/multimodels-python-script) — 多模型 API 接入示例项目，帮助开发者统一调用不同 AI 模型。
- [openJiuwen-ai/jiuwenswarm](https://github.com/openJiuwen-ai/jiuwenswarm) — 基于 openJiuwen 的智能体，可通过日常通信应用调用大模型能力。
- [oss-invisible/puppeteer](https://github.com/oss-invisible/puppeteer) — 基于修补版 Firefox 的浏览器自动化工具，兼容 Pyppeteer API，便于沿用现有 Python 自动化脚本。
- [sherlock-project/sherlock](https://github.com/sherlock-project/sherlock) — 根据用户名在多个社交网络中查找可能对应的账号。
- [sindresorhus/awesome](https://github.com/sindresorhus/awesome) — GitHub 上最具影响力的多领域开源精选合集索引（Awesome Lists 总目录），涵盖编程、AI、系统工具、设计等各类优质开源资源。
- [superdesigndev/treg](https://github.com/superdesigndev/treg) — 集中管理工具调用、凭据和技能分发的网关。
- [T-Auto/dsh-ops](https://github.com/T-Auto/dsh-ops) — 为 DSH 提供 Bash、PowerShell 7 和 Rust 底层操作工具，目标是减少任务耗时与 Token 消耗。
- [tigerless-labs/agent-memory](https://github.com/tigerless-labs/agent-memory) — 让 Claude Code 和 Codex 共享 Markdown 记忆，支持本地检索。
- [uumit-ai/dsh-uumit-remote](https://github.com/uumit-ai/dsh-uumit-remote) — 通过 UUMit 远程访问本机 DeepSeek Harness 的对话、终端及文件。
- [VallierDev/uu-remote-linux](https://github.com/VallierDev/uu-remote-linux) — 网易 UU 远程的非官方 Linux 被控端，让 Linux 主机可由 UU 远程客户端连接控制。
- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) — macOS 语音与屏幕助手，可根据指令观察屏幕并点击操作。
- [yetone/alma](https://github.com/yetone/alma) — 跨平台 AI 助手客户端，在电脑和手机上使用 herdr。
- [yetone/magpie](https://github.com/yetone/magpie) — 菜单栏里的多模型路由工具，可把 Codex、Claude Code 等编程 Agent 转接到不同模型服务。
- [yiyihuohuo/WMPFWorkbench-go](https://github.com/yiyihuohuo/WMPFWorkbench-go) — 脱离微信独立运行并支持 MCP 的小程序工作台，用于开发或操作小程序。
- [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) — LLM 驱动的多市场股票分析与自动推送系统。

</details>

<details>
<summary>AI办公与协作（8）</summary>

- [AIDotNet/NextCoWork](https://github.com/AIDotNet/NextCoWork) — 通过任务看板、计划审批和定时任务组织多智能体协作。
- [different-ai/openwork](https://github.com/different-ai/openwork) — 桌面智能体工作台，用于管理团队权限和共享技能。
- [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) — 支持成果预览、定时任务和远程使用的多智能体工作台。
- [netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI) — 桌面办公助手，处理任务、文件和办公成果。
- [OpenCoworkAI/open-cowork](https://github.com/OpenCoworkAI/open-cowork) — 连接 Office 文档、桌面操作和 MCP 工具的办公助手。
- [sneg55/warpdrive](https://github.com/sneg55/warpdrive) — 自托管的开源商务拓展 CRM，用于管理销售线索、客户关系和业务开发流程。
- [TencentCloud/Octop](https://github.com/TencentCloud/Octop) — 可自部署的多用户智能体平台，集成知识库、聊天渠道和定时任务。
- [video-db/call.md](https://github.com/video-db/call.md) — 围绕会议录制、转录和分析的 Agent 工作流。

</details>

<details>
<summary>知识管理与企业搜索（21）</summary>

- [aliyun/ai-agent-handbook](https://github.com/aliyun/ai-agent-handbook) — 企业 AI Agent 全生命周期实践手册，覆盖构建、运行、治理与优化。
- [alphaXiv/OpenResearch](https://github.com/alphaXiv/OpenResearch) — 研究智能体工作空间，组织研究任务、代码、实验和成果。
- [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) — 介绍智能体开发的书籍和随书代码。
- [boricles/ontosphere](https://github.com/boricles/ontosphere) — 从 PDF 提取本体类、属性和关系，生成可编辑的 OWL/RDF 图谱。
- [brycewang-stanford/Auto-Empirical-Research-Skills](https://github.com/brycewang-stanford/Auto-Empirical-Research-Skills) — 实证研究技能集合，涉及社会科学研究流程。
- [chrisryugj/kordoc](https://github.com/chrisryugj/kordoc) — 将 HWP/HWPX、PDF 与 Office 等文件转成适合处理的文本，提供 CLI/MCP。
- [DataScienceLabFHSWF/KnowledgeGraphBuilder](https://github.com/DataScienceLabFHSWF/KnowledgeGraphBuilder) — 根据 OWL 本体从文档提取实体和关系，校验并导出知识图谱。
- [deeplethe/utopia](https://github.com/deeplethe/utopia) — 结合本体和双时态知识图谱，组织企业信息及其变化。
- [eternity4719/HowToLiveBetter](https://github.com/eternity4719/HowToLiveBetter) — 中文循证生活指南，整理健康、急救、理财、法律和家庭等主题建议并标注证据来源。
- [f/prompts.chat](https://github.com/f/prompts.chat) — 可自建的团队提示词分享和收藏平台。
- [hashintel/hash](https://github.com/hashintel/hash) — 团队知识平台，用类型化知识图谱组织信息，支持智能体持续维护。
- [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) — 面向科学研究的 Agent Skills 集合，涵盖多个学科技能与科研数据库，可供多种编码 Agent 使用。
- [kkhkl/Jinghang-Dictionary](https://github.com/kkhkl/Jinghang-Dictionary) — 面向 Gboard 简体中文输入的景行词库。
- [microsoft/graphrag](https://github.com/microsoft/graphrag) — 微软的图谱增强检索工具，支持跨文档检索和问答。
- [open-saas-directory/awesome-native-macosx-apps](https://github.com/open-saas-directory/awesome-native-macosx-apps) — 整理原生 macOS 应用目录，方便发现软件。
- [openai/math](https://github.com/openai/math) — OpenAI 数学研究成果仓库，收录模型生成的数学论文和证明材料；部分成果仍待验证，形式化证明也未全部补齐。
- [Tencent/WeKnora](https://github.com/Tencent/WeKnora) — 将原始文档解析入库，支持混合检索和智能问答。
- [Thysrael/Horizon](https://github.com/Thysrael/Horizon) — 汇集用户关注主题的新闻，用 AI 生成中英文每日简报。
- [wdcpclover/ai4paper](https://github.com/wdcpclover/ai4paper) — 面向科研文献的 PDF 与论文工作台，提供双语翻译、文献检索入库、知识库问答和 AI 精读。
- [yeyuxin777/baoyan-agent-benchmark](https://github.com/yeyuxin777/baoyan-agent-benchmark) — 为 AI Agent 的保研咨询与申请规划提供开源基准测试数据和评测任务。
- [zlab-princeton-internal/writing-guide](https://github.com/zlab-princeton-internal/writing-guide) — 普林斯顿实验室的论文写作指南，供科研人员参考。

</details>

<details>
<summary>编程开发与软件工程（48）</summary>

- [anomalyco/blood](https://github.com/anomalyco/blood) — 采用类型化效果和值语义的系统编程语言，提供自举编译器。
- [anomalyco/rune](https://github.com/anomalyco/rune) — 基于 Rust 的跨平台原生 GPU 渲染 UI 框架（支持桌面、移动端与 Web），自带布局与文本引擎，并支持无头渲染供 AI Agent 截屏和脚本操控。
- [Asymptote-Labs/agent-beacon](https://github.com/Asymptote-Labs/agent-beacon) — 从编码 Agent 会话轨迹提取可复用经验，通过 MCP 或 Skills 使用。
- [bex-co/bex](https://github.com/bex-co/bex) — 自托管应用部署平台，推送 Git 代码后自动构建和部署。
- [bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view) — 用逼真的 3D 地球展示实时空间情报数据，项目将其描述为可在浏览器中使用的“间谍卫星”模拟器。
- [CzJam/gjgjxweb](https://github.com/CzJam/gjgjxweb) — 《搞机工具箱》的 Android WebADB 网页移植版。
- [Daniel-King-8/CoreOps](https://github.com/Daniel-King-8/CoreOps) — 基于 Reach 的中文 SSH 运维客户端，集成终端上下文 AI 助手。
- [darkmatter/nixmac](https://github.com/darkmatter/nixmac) — 自然语言配置 Home Manager 与 nix-darwin。
- [dmtrKovalenko/fframes](https://github.com/dmtrKovalenko/fframes) — 面向开发者的代码式视频渲染框架，可用程序生成动态视频和动画效果，适合将视频制作纳入软件工程与批量内容流程。
- [expo/exact](https://github.com/expo/exact) — 跨平台应用运行时，支持 AI Agent 编写、运行和测试原生应用。
- [fursonek/smooth](https://github.com/fursonek/smooth) — Windows 11 任务栏、开始菜单和窗口切换工具。
- [github/gitignore](https://github.com/github/gitignore) — GitHub 维护的常用 .gitignore 模板集合，帮助项目按语言和工具忽略构建产物、缓存及本地文件。
- [h4ckf0r0day/obscura](https://github.com/h4ckf0r0day/obscura) — 让智能体在后台加载和读取网页的无头浏览器。
- [HeyPuter/everything](https://github.com/HeyPuter/everything) — 办公、协作、创作与工程软件的开源替代项目合集。
- [huami1314/GestaltX](https://github.com/huami1314/GestaltX) — iOS MobileGestalt 配置编辑器，可调整地区代码和设备预设，并提供备份及多语言界面。
- [HuhDept/WinRust](https://github.com/HuhDept/WinRust) — 整合任务栏、文件管理和搜索的 Windows 桌面外壳。
- [iAmCorey/Wake](https://github.com/iAmCorey/Wake) — 桌面编码 Agent 会话管理工具，支持查找和恢复会话。
- [Jasper-Jiang01/uitune](https://github.com/Jasper-Jiang01/uitune) — 可视化编辑现有前端页面，导出代码改动供审核。
- [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) — 分析网页接口并生成带类型定义的客户端，方便应用集成。
- [l0ng-ai/openidea](https://github.com/l0ng-ai/openidea) — 以 Rust 构建的原生 IDE，提供代码补全、调试、Git、终端、数据库和 HTTP 客户端等开发功能。
- [laravel/go](https://github.com/laravel/go) — Laravel 官方 Go 语言全栈 Web 框架，提供快速开发服务端与前端页面的统一方案。
- [laravel/rust](https://github.com/laravel/rust) — Laravel 团队的 Rust 全栈 Web 框架，面向较大型 Web 应用。
- [Leviidev/Henge](https://github.com/Leviidev/Henge) — 在 iOS/iPadOS 上模拟 macOS 的实验项目。
- [LewisOrton/tailremote](https://github.com/LewisOrton/tailremote) — 通过局域网或 Tailscale 远程操作电脑，支持 macOS、Windows 和 Linux。
- [LiteLoaderCC/LiteloaderCC](https://github.com/LiteLoaderCC/LiteloaderCC) — 为 Claude 桌面端管理第三方插件和更新。
- [margelo/nitro-ui](https://github.com/margelo/nitro-ui) — 用于通过 React 与 TypeScript 构建原生 iOS 和 Android 应用的 UI/开发项目。
- [microsoft/FreeHand](https://github.com/microsoft/FreeHand) — 微软的轻量智能体执行框架，由模型管理上下文和工具调用。
- [Minireel/HGhub](https://github.com/Minireel/HGhub) — YellowFruit 的第三方客户端。
- [mksglu/context-mode](https://github.com/mksglu/context-mode) — 面向 AI 编程 Agent 的上下文优化工具，通过沙箱化命令输出、保存会话记忆并路由 MCP/Hook 调用来减少上下文负担。
- [morluto/rea](https://github.com/morluto/rea) — 将 PlayStation 5 可执行文件自动移植到 Linux 和 Windows 运行的工具。
- [NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra) — 美国国家安全局发布的逆向工程框架，可用于分析编译后的程序和二进制文件。
- [nvdriver/nvdriver](https://github.com/nvdriver/nvdriver) — 实验性开源 Rust Linux 内核 NVIDIA 显卡驱动（支持 Maxwell 至 Blackwell 架构），旨在替代闭源驱动并解除厂商软件锁与性能限制。
- [ombrine/ombrine](https://github.com/ombrine/ombrine) — 用 Go 自研渲染引擎的桌面浏览器，支持广告拦截。
- [ppmpreetham/BUI](https://github.com/ppmpreetham/BUI) — Blender GPU 加速 UI 项目。
- [qybaihe/bla](https://github.com/qybaihe/bla) — 对抗式防护项目，抵御 AI Agent 逆向分析二进制与应用。
- [rysana-os/ftlc](https://github.com/rysana-os/ftlc) — 将 C 和 C++ 源程序编译为目标代码。
- [Saffsanity/sill](https://github.com/Saffsanity/sill) — 把 Mac 上的任意窗口实时投送到 iPhone/iPad，支持触控、Apple Pencil、触控板和键盘。
- [shadcn/improve](https://github.com/shadcn/improve) — 让强模型审查代码库并产出计划，再交给低成本模型执行。
- [sqlpxc/airhand](https://github.com/sqlpxc/airhand) — 基于 QUIC、Rust 和 Tauri 的远程桌面项目。
- [stablyai/orca](https://github.com/stablyai/orca) — 在独立 Git 工作树中并行运行编程助手，支持移动端查看。
- [storytold/craft-anything](https://github.com/storytold/craft-anything) — 通过观察软件行为理解其工作方式，并辅助构建自有实现。
- [tokio-rs/topcoat](https://github.com/tokio-rs/topcoat) — Rust 生态的开箱即用 Web 应用框架，提供构建 Web 服务所需的常用基础能力。
- [voyager-so/vork](https://github.com/voyager-so/vork) — 面向 Agent 的无头 3D/VFX 引擎预览。
- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) — Rust 编写的无头 Blender 替代工具，提供 3D 建模引擎、CLI 与 MCP 接口，面向 AI 生成 3D 模型。
- [xtool-org/xtool](https://github.com/xtool-org/xtool) — 跨平台 Xcode 替代工具，用 Swift Package Manager 在 Linux、Windows 和 macOS 上构建、部署 iOS 应用。
- [yushu-ing/MacOverseas](https://github.com/yushu-ing/MacOverseas) — 面向中国大陆 Mac 用户的外区生态检查与启动工具。
- [yyexee/fanzhongli-pojia](https://github.com/yyexee/fanzhongli-pojia) — 管理 Antigravity 提示词、编辑器补丁和模型后端设置，支持回滚。
- [zed-industries/zed](https://github.com/zed-industries/zed) — 高性能多人协作代码编辑器。

</details>

<details>
<summary>模型与AI基础设施（18）</summary>

- [arcboxlabs/arcbox](https://github.com/arcboxlabs/arcbox) — 为本地程序提供容器和隔离运行环境。
- [arcboxlabs/arcbox-desktop](https://github.com/arcboxlabs/arcbox-desktop) — ArcBox 的 macOS 原生界面，用于管理容器、虚拟机和沙箱。
- [cscsearching/ai-api-price-calculator](https://github.com/cscsearching/ai-api-price-calculator) — 比较模型中转商报价，按调用量估算 AI 接口成本。
- [deeplethe/sandstorm](https://github.com/deeplethe/sandstorm) — 在低成本机器上运行大量 AI Agent 沙箱。
- [deepseek-ai/DeepInfer](https://github.com/deepseek-ai/DeepInfer) — 面向 DeepSeek 模型的高性能、大规模推理框架，用于部署和运行模型推理服务。
- [dkaraush/tinyasr](https://github.com/dkaraush/tinyasr) — 轻量多语言语音识别库，通过量化模型在手机、电脑和浏览器转写语音。
- [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) — 为 DSH 提供多模型接入与路由的插件。
- [experientiallabs/experiential](https://github.com/experientiallabs/experiential) — BYOK/自托管模型网关，管理模型接入并优化调用成本。
- [google/ax](https://github.com/google/ax) — 以声明式配置编排智能体任务和独立工作空间。
- [Lore-Hex/quill-router](https://github.com/Lore-Hex/quill-router) — 面向大语言模型请求的安全代理网关。
- [modelgo/dsh-modelgo-provider](https://github.com/modelgo/dsh-modelgo-provider) — 将 ModelGo 聊天模型接入 DeepSeek Harness 的模型选择列表。
- [NandhaKishorM/laya](https://github.com/NandhaKishorM/laya) — 面向结构化选择、评分和布尔判断的模型推理方向。
- [NoizAI/HelixWorld](https://github.com/NoizAI/HelixWorld) — 实时交互式视听世界模型项目，探索音频与视觉同步生成、交互的能力。
- [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM) — 面向多语言语音生成与声音克隆的 TTS 模型。
- [realMatthewhsu/folkbench-mcp](https://github.com/realMatthewhsu/folkbench-mcp) — 通过 MCP 在编程助手中比较模型中转站报价、可用率和首字响应时间。
- [Tencent-Hunyuan/Hy-MT2](https://github.com/Tencent-Hunyuan/Hy-MT2) — 腾讯混元机器翻译模型系列，提供多种规模及量化版本，可用于文本和视频字幕等多语言翻译。
- [whitecircle/halo](https://github.com/whitecircle/halo) — 模型训练框架，涉及预训练、微调和强化学习等流程。
- [WhiteTowerAI/ohmygame](https://github.com/WhiteTowerAI/ohmygame) — AI 游戏制作工作台，把游戏画布和模型调用集成在一个应用中；用户可自备模型 API Key。

</details>

---

## 📐 贡献指南

欢迎提交 PR 添加新项目!请遵循以下规范:

### 条目格式

```markdown
- [owner/repo](https://github.com/owner/repo) — 一句话描述(中文,40 字以内优先)
```

### 收录标准

1. **活跃维护** — 最近 6 个月内有 commit
2. **真实可访问** — 链接可达,非占位/空仓库
3. **描述准确** — 一句话说清楚"解决什么问题"或"和什么同类型",不要纯形容词堆砌
4. **星标数据** — 如标注 `⭐ xxk`,需附数据日期(如 `⭐ 46k (2026-05)`)
5. **不夸大不营销** — 避免"史上最强""宇宙第一""彻底颠覆"等表述

### PR 流程

1. Fork 本仓库
2. 在对应分类下按字母序插入新条目
3. 标题:`Add owner/repo to 分类名 category`
4. 一个 PR 一个项目,便于 review

### 不收录

- ❌ 纯营销/教程仓库(无代码)
- ❌ 已 archived 且无继任者的项目
- ❌ 重复功能的同一项目(如已收录官方版,不再收录 fork)
- ❌ 链接失效且无法找到替代

---

## 📅 维护记录

| 日期 | 变更 | 备注 |
|---|---|---|
| 2026-12-30 | 新增 263 个 GitHub 仓库，更新网页搜索目录 | 按仓库地址去重，核对新增链接的可访问性 |
| 2026-06-08 | 重构 README,新增目录/贡献指南/RAG/Vector DB/LLM 推理分类 | curl 抽查链接,删除已失效的 `coze-dev/page-agent` |
| 2026-06 | 新增 `agentscope-ai/HiClaw`、`Yrzhe/pagefly` | — |
| 2026-05 | 收录 `nousresearch/hermes-agent`、`opendataloader-pdf` | — |
| 2026-04 | 收录 `ultraworkers/claw-code` | — |

> 本次核对范围为新增的 GitHub 链接，未逐项测试软件功能。

---

⭐ 如果这个清单对你有帮助,欢迎 Star 分享!
