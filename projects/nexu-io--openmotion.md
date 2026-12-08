---
status: "indexed"
source: "https://github.com/nexu-io/openmotion"
repository: "nexu-io/openmotion"
summary: "OpenMotion 是一个开源全栈“代理式视频工作室”：用 HTML/CSS/JS 编写动效场景，把参考视频拆解为 Motion.md 并重制为可编辑项目，最终渲染 MP4；支持本地 AI 代理与自带模型密钥。"
topics: ["agentic video studio", "motion graphics", "Motion.md", "video recreation", "HTML video composition", "MCP agent", "BYOK multimodal generation", "CapCut alternative"]
assessment: "not-tested"
---

# nexu-io/openmotion

- GitHub: https://github.com/nexu-io/openmotion
- Local: not cloned
- Status: LATER（初评，未试用）
- 来源 Issue: https://github.com/zhiweiofli/github-kb/issues/28
- 评估日期: 2026-12-08
- 模型: deepseek-flash
- README blob: 8d2d3b7ee1028a6f4bb364ea6247a835fc0f19fc；输入截断: True
- License: Apache-2.0

## 我关注的原因

AI 生成动效、视频与交互式图形的开源工作室，支持参考视频复刻与 Motion.md 编排，评估用于内容视频生成与设计工作流。

## 一句话说明

OpenMotion 是一个开源全栈“代理式视频工作室”：用 HTML/CSS/JS 编写动效场景，把参考视频拆解为 Motion.md 并重制为可编辑项目，最终渲染 MP4；支持本地 AI 代理与自带模型密钥。

## 适用场景

- 将社交平台参考视频复刻为带自有品牌套件（logo、字体、文案）的可编辑动效视频（README 宣称的 remake 流程；实际保真度需实测）
- 通过本地编码代理（Claude Code、Codex 等）以自然语言驱动场景改写、剪辑与导出，适合已有代理工作流的团队（推断，需验证 MCP/CLI 接入稳定性）
- 产品发布、讲解视频、数据故事、口播视频等模板化内容生产（README 模板库示例分类）
- 在 Studio 时间线中手工微调代理生成的动画、字幕与节奏，并保留 HTML 源码做版本迭代
- 接入 fal.ai 等自带密钥生成图像、视频片段、音乐与 TTS，整合到同一项目中（需自备 API 账号与费用）

## 项目宣称的能力

- README「A full-stack agentic video studio」章节宣称：用 HTML/CSS/JS 描述场景与时序，同一项目在 Studio 编辑并渲染 MP4
- README 宣称支持 22 个本地代理（Agent wall 图示）及 BYOA/BYOK 模式，不收取软件订阅或按次渲染费
- README 宣称提供 300+ Motion.md 指南，用 Markdown 记录镜头顺序、时序、转场与可替换素材（数量未核实）
- README「Multimodal generation」章节宣称内置 Model Gateway，可接入 GPT Image、Seedance、Suno、Kokoro 等图像/视频/音乐/TTS 模型
- README「Use cases and remake examples」提供多类模板与前后对比示例（效果为作者展示，未经独立验证）
- 采用 Apache-2.0 许可证，仓库未归档

## 限制与待验证

- README 存在版本信息矛盾（徽章写 Node 22.18+，正文与快速开始写 Node 26.11.1），实际运行时版本要求需查 package.json/文档
- 本地源码运行需 Chrome/Chromium 与 FFmpeg/FFprobe，环境依赖较重（README「Setup」）
- 生成图像、视频、音乐、TTS 依赖第三方付费 API，成本与可用性由各供应商决定，README 未给出价格或配额
- README 宣称的复刻保真度、代理兼容性、22 个代理支持程度均无独立 benchmark 或测试报告，需自行试跑验证
- 默认路径为云端 MCP + OAuth，自托管/本地 stdio 被标为 legacy 并归档，离线可控性需进一步确认
- README 被截断，安装诊断、代理适配细节与部署文档内容未知，需查阅 docs/agent-adapters.md、deploy/README.md 等
- 模板库部分条目为仅参考（reference-only），不保证有可直接编辑的源码
- README 未说明多人协作、权限管理或渲染队列等生产能力，需检查文档确认

## 什么情况下重新考虑

- 需要把竞品或爆款短视频快速改造成自有品牌版本，且团队已有编码代理工作流时
- 需要以代码（HTML/CSS/JS）版本化管理动效视频、便于代理批量修改时
- 需要在一个流水线中串联图像/视频/音乐/TTS 多家模型生成并统一渲染 MP4 时
- 需要评估 Motion.md 作为镜头脚本与品牌规范交换格式的可行性时

## 检索关键词

- agentic video studio
- motion graphics
- Motion.md
- video recreation
- HTML video composition
- MCP agent
- BYOK multimodal generation
- CapCut alternative
