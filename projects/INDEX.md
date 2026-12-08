# 自动项目索引

初步评估，不代表已试用或已采用。历史项目另见 [原索引](../INDEX.md)。

| 项目 | 用途 | 关键词 |
|---|---|---|
| [AgriciDaniel/claude-obsidian](agricidaniel--claude-obsidian.md) | 面向 Obsidian + Claude Code/Agent Skills 的本地优先知识库系统，将来源材料转为带来源引用的 Markdown 笔记并可查询维护，README 定位为 AI 笔记与开放知识管理方案。 | Obsidian, Claude Code, Agent Skills, personal knowledge management, PKM, local-first Markdown, provenance |
| [ahujasid/mcp-for-blender](ahujasid--mcp-for-blender.md) | 通过 MCP 协议把任意 LLM 客户端与 Blender 3D 连接起来，让 AI 以提示词方式驱动建模、材质与场景操作（README 宣称）。 | MCP, Blender, LLM 3D 建模, Blender Python 脚本, Poly Haven, AI 生成 3D 模型 |
| [alchaincyf/karpathy-skill](alchaincyf--karpathy-skill.md) | 把 Andrej Karpathy 的公开言论蒸馏成可安装到 AI agent runtime 的 Agent Skill（思维框架+表达风格），用于让 agent 以其视角回答 AI、编程、学习类问题。 | Agent Skills, SKILL.md, Claude Code skills, prompt persona, Karpathy, 人物蒸馏 |
| [andrewyng/context-hub](andrewyng--context-hub.md) | 为编码智能体提供可检索、带版本和语言变体的 markdown 文档与技能目录，减少 API 幻觉并在会话间保留注释。 | coding-agent, API documentation, agent skills, CLI, npm, markdown docs |
| [apache/maka](apache--maka.md) | Apache Maka（孵化中）是一个本地优先的 agent 工作区，把每次运行的模型消息、工具调用、权限决策和终止都记录为只追加的 RuntimeEvent 日志，并以该日志作为运行、UI 与崩溃恢复的事实来源。 | agent harness, agent workspace, runtime event log, local-first agent, agent evaluation, Apache Incubator |
| [DIYgod/pinky](diygod--pinky.md) | Pinky 是一个跨平台桌面应用，让任意 MCP agent（如 Claude Code、Codex、Cursor）或内置 AI 在人工审批下操作真实的 iPhone/Android 手机。 | MCP, mobile automation, Android automation, iOS automation, device farm, AI agent, human-in-the-loop, scrcpy, WebDriverAgent |
| [facebook/astryx](facebook--astryx.md) | Meta 开源的设计系统，提供 150+ 可访问 React 组件、主题、模板与 CLI，主打无样式锁定、可定制且面向人类与 AI 协作构建。 | design system, React 19, StyleX, component library, accessibility, theming |
| [firecrawl/anydoc](firecrawl--anydoc.md) | 将 Word、PowerPoint、Excel、OpenDocument、RTF、EPUB、CSV、PDF 等办公文档统一转换为 GitHub 风格 Markdown，核心为 Rust 库并提供 Node.js、Python、WASM 绑定。 | document-to-markdown, office-document-conversion, docx-to-markdown, pdf-to-markdown, rust document parser, LLM data ingestion |
| [Gracker/android-internals-wiki](gracker--android-internals-wiki.md) | 面向有经验 Android 开发者与系统工程师的开源中文知识库，按 App、Framework、Native、Kernel 跨层讲解 Android 系统机制、性能问题与工具方法论，基准为 Android 17 / API 37。 | Android 系统机制, Android 性能优化, Perfetto, AOSP 源码, Android 性能分析工具, Android 应用可观测性 |
| [headroomlabs-ai/headroom](headroomlabs-ai--headroom.md) | 面向 AI agent 的本地上下文压缩层，在提示词送进 LLM 前压缩工具输出、日志、RAG 片段、文件与会话历史，并以库、代理或 MCP server 形式接入。 | LLM context compression, agent token optimization, MCP server, LLM proxy, RAG chunk compression, reversible compression CCR |
| [heyjunpenn/awesome-jev](heyjunpenn--awesome-jev.md) | 一个社区维护的、收录约 944 个基于 Jev（TypeSafe AI 的 System One 类型化决策模型）的开源项目目录，按 11 个类别整理并附项目描述。 | Jev, TypeSafe AI, System One, typed decisions, Pi Agent, Personal Agent, 数据爬取, 智能路由与筛选, awesome list, open-source catalog |
| [ilang-ai/Imprint](ilang-ai--imprint.md) | 一个基于 SKILL.md 的便携个人工作画像（imprint）技能，宣称通过一次访谈提取用户的工作风格并编码为可跨 AI 代理移植的纯文本配置，为记忆、压缩、代码审查、调试、规划、Git 工作流等场景提供个性化上下文。 | AI agent skill, portable profile, SKILL.md, memory compression, code review personalization, iLang protocol |
| [JimLiu/baoyu-design](jimliu--baoyu-design.md) | 一个把 claude.ai/design 的设计流程打包成本地 Agent Skill 的开源项目，让 Cursor、Claude Code、Codex 等文件型编码代理在本地生成自包含 HTML 的 UI 稿、原型、线框和幻灯片。 | Agent Skill, Claude Design, 本地 UI 稿生成, HTML 原型, 设计系统, Figma 导入, PPTX 导出, Cursor, Claude Code, Codex |
| [KinGao294/grok-bot-orange-book](kingao294--grok-bot-orange-book.md) | 一本关于 xAI/Cursor 的 Grok Bot 多智能体云端协作产品的中文电子书（PDF/Markdown），覆盖入门、进阶用法、Routine 教学、额度成本控制与无人值守自动化。 | Grok Bot, 多智能体协作, AI Agent 云端虚拟机, Routine 自动化, AI 成本与额度控制, 中文 AI 工作流 |
| [larashero3-dotcom/lieflat-less-ai-tone](larashero3-dotcom--lieflat-less-ai-tone.md) | 一个针对中文文章的“去 AI 味”写作 Skill：先用脚本与语义判读给出带研究参照和例句的检测报告，经用户确认后再做最小改写并复测前后指标。 | 去AI味, 中文写作风格, AI文本检测, Agent Skills, 写作改写, 语料统计分析 |
| [lifan-builds/faster-mac-use](lifan-builds--faster-mac-use.md) | 面向 AI agent 的 macOS 计算机操作引擎：后台驱动已登录的 Chrome 标签页和原生 macOS 应用，以文本 diff 代替截图返回状态，并提供 MCP 接口与浏览器路由技能。 | macOS 自动化, computer-use agent, MCP server, Chrome MV3 扩展, 无障碍 API 自动化, 浏览器 token 压缩 diff |
| [nexu-io/open-design](nexu-io--open-design.md) | OpenDesign 是一个本地优先、基于 Apache-2.0 的协作式 AI 设计工作区，用开发者 PATH 中已有的编码 agent（Claude Code、Codex、Cursor 等）按 DESIGN.md 品牌规范生成原型、演示文稿、仪表盘、图片和视频，并通过 MCP 供 agent 读取项目文件。 | AI 设计 agent, 设计系统 DESIGN.md, MCP server, 原型生成, HyperFrames 视频, 本地优先 BYOK |
| [nexu-io/openmotion](nexu-io--openmotion.md) | OpenMotion 是一个开源全栈“代理式视频工作室”：用 HTML/CSS/JS 编写动效场景，把参考视频拆解为 Motion.md 并重制为可编辑项目，最终渲染 MP4；支持本地 AI 代理与自带模型密钥。 | agentic video studio, motion graphics, Motion.md, video recreation, HTML video composition, MCP agent, BYOK multimodal generation, CapCut alternative |
| [omnigent-ai/omnigent](omnigent-ai--omnigent.md) | 面向多种编码型 AI Agent 的统一编排层（meta-harness），在不重写 agent 的前提下切换/组合 Claude Code、Codex、Cursor、OpenCode、Hermes、Pi 及自写 agent，并叠加策略、沙箱与多端实时协作。 | AI agent 编排, meta-harness, Claude Code, Codex, Cursor, agent 沙箱与策略治理 |
| [openartifactsai/open-artifacts](openartifactsai--open-artifacts.md) | 一个本地优先、与具体 agent 和模型无关的 Artifacts 工作区：coding agent 写出普通文件夹中的幻灯片、UI 设计、仪表盘、文档、表格、动效等，用户在本地编辑器中打开、编辑、批注，并能把评论发回 agent 会话。 | agent artifacts, local-first, coding agent, MCP Apps, slides, design system, dashboard, self-hosted collaboration |
| [tt-a1i/archify](tt-a1i--archify.md) | 一个面向 AI Agent 的 Skill，把描述或仓库分析结果转成自带交互、可校验、可导出图片的自包含 HTML 架构/工作流/时序/数据流/生命周期图。 | AI Agent Skill, 架构图生成, 交互式 HTML 图, 系统架构可视化, 时序图/工作流图, MIT 开源 |
| [tw93/Pake](tw93--pake.md) | 把任意网页用一条命令打包成 macOS/Windows/Linux 桌面应用。 | Tauri, Rust, 网页转桌面应用, 跨平台打包, pake-cli, GitHub Actions 构建 |
| [tw93/Waza](tw93--waza.md) | 面向 AI 编码代理的一组通用工程习惯技能包，把思考、UI、审查、调试、写作、研究、阅读与代理健康检查固化为可安装的 skill 触发指令。 | AI coding agent skills, Claude Code skills, Codex plugin, agent workflow, engineering habits, prompt chaining |
| [vercel-labs/skills](vercel-labs--skills.md) | 一个 npm 命令行工具（npx skills），用于发现、安装、使用、更新和移除遵循 SKILL.md 规范的 AI 编码代理技能（Agent Skills），并将其分发到多种编码代理的技能目录。 | agent skills, SKILL.md, coding agent CLI, skills installer, AI 编码代理技能分发, npx skills |
| [vernesong/OpenClash](vernesong--openclash.md) | 面向 OpenWrt 路由器的 Mihomo(Clash) 图形化客户端插件，用 LuCI 界面管理多协议代理与规则分流。 | OpenWrt, LuCI, Clash, Mihomo, 透明代理, 规则分流 |
| [yaojingang/yao-meta-skill](yaojingang--yao-meta-skill.md) | 把重复性工作流转化为可跨平台打包、评估与治理的复用型 agent skill 包，并提供技能生命周期（IR、编译器、评估、发布门禁、运营）工具链。 | agent skill 工程化, skill 打包与跨平台适配, skill 评估与触发测试, skill 生命周期治理, Skill IR 中间表示, 治理门禁与发布证据 |
| [YILS-LIN/short-video-factory](yils-lin--short-video-factory.md) | 一个 AGPL-3.0 的开源跨平台桌面端工具，宣称可用提示词与视频素材自动完成短视频的文案生成、语音合成、剪辑与字幕添加。 | 短视频自动剪辑, AI 文案生成, 文本转语音, EdgeTTS, 桌面端跨平台应用, 批量视频生成 |
