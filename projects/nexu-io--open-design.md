---
status: "indexed"
source: "https://github.com/nexu-io/open-design"
repository: "nexu-io/open-design"
summary: "OpenDesign 是一个本地优先、基于 Apache-2.0 的协作式 AI 设计工作区，用开发者 PATH 中已有的编码 agent（Claude Code、Codex、Cursor 等）按 DESIGN.md 品牌规范生成原型、演示文稿、仪表盘、图片和视频，并通过 MCP 供 agent 读取项目文件。"
topics: ["AI 设计 agent", "设计系统 DESIGN.md", "MCP server", "原型生成", "HyperFrames 视频", "本地优先 BYOK"]
assessment: "not-tested"
---

# nexu-io/open-design

- GitHub: https://github.com/nexu-io/open-design
- Local: not cloned
- Status: LATER（初评，未试用）
- 来源 Issue: https://github.com/zhiweiofli/github-kb/issues/25
- 评估日期: 2026-12-08
- 模型: deepseek-flash
- README blob: 79f3134d8e6b30506cc10cc2a97f558e94f66026；输入截断: True
- License: Apache-2.0

## 我关注的原因

&#91;实际使用中&#93; AI 设计原型与测试、内容视频生成，配合 app 开发工作流。

## 一句话说明

OpenDesign 是一个本地优先、基于 Apache-2.0 的协作式 AI 设计工作区，用开发者 PATH 中已有的编码 agent（Claude Code、Codex、Cursor 等）按 DESIGN.md 品牌规范生成原型、演示文稿、仪表盘、图片和视频，并通过 MCP 供 agent 读取项目文件。

## 适用场景

- 在 app 开发流程中快速生成网页/移动端/桌面端单页原型，再用 Cursor 或 Claude Code 继续转成 React/Next/Vue（README 宣称的原型与 handoff 流程；实际保真度需实测）
- 按既有品牌规范批量产出营销物料：落地页、社交轮播、邮件、30 秒产品视频（依据 README 的 design-templates 与 HyperFrames 章节，未验证渲染质量）
- 把 Figma/Pencil 设计或现有 git 仓库按 DESIGN.md 迁移/重构为代码（README 宣称 od-figma-migration、od-code-migration 插件；需检查插件实现与产出 PR 质量）
- 团队在本地共享项目、评论迭代，或通过 Docker/Sealos 自托管（README 提供 compose 与 Sealos 模板；多用户协作成熟度未知）
- 不打开 GUI，直接把 OpenDesign 作为 MCP server 装进现有编码 agent 读取设计的 tokens.css/JSX/HTML（README 宣称 stdio MCP 与 od files 命令）

## 项目宣称的能力

- README 宣称“Agent-native, model-agnostic”：不自带 agent，复用 PATH 上的 claude/codex/cursor-agent 等并可切换（Why OpenDesign 章节）
- README 宣称品牌一致性：151 个以 DESIGN.md 为契约的设计系统包，支持 tokens.css、组件与 provenance（Design Systems 章节）
- README 宣称四层可组合：plugins/skills/design-templates/design-systems 均为可移植目录（Why OpenDesign 章节）
- README 宣称本地优先与 BYOK，daemon 绑定 127.0.0.1，MCP 默认只读，BYOK 代理含 SSRF 防护（Use OpenDesign from your coding agent 章节）
- README 宣称丰富产出面：原型、deck（15 模板×36 主题，导出 HTML/PDF/PPTX/Markdown）、图片（93 条 prompt 模板）、HyperFrames 视频（11 模板+39 Seedance prompt）
- README 宣称覆盖 20+ 编码 agent 的 MCP 一键安装，以及 Docker/Sealos 部署路径（Platform Compatibility、Quick start 章节）

## 限制与待验证

- README 本体被截断（readme_truncated=true），插件规范、贡献流程后半段与大量文档细节未纳入，判断受限
- README 大篇幅宣传付费计划、100K star 庆祝与云端额度，与“开源免费”定位混排，商业边界和免费功能范围需核对 open-design.ai/pricing 与实际代码
- 宣称支持 20+ agent 与“151 设计系统/277 插件”均为 README 自述，未验证实际可用比例、模板质量与能否成功渲染
- Linux 无官方预构建包，需源码运行；Node ~24、pnpm 10.33.x 的版本约束增加环境成本（Quick start 章节）
- macOS 上 /usr/bin/od 会遮蔽 OpenDesign 的 od 命令，安装/MCP 配置存在踩坑点（Quick start 注释）
- 许可仅覆盖仓库代码（Apache-2.0）；含上游派生设计系统、guizang-ppt、HeyGen HyperFrames 素材，商用与再分发合规需逐个核对 provenance
- README 出现 GPT-6、DeepSeek V4.1、Suno v5 等未来型号名称，对模型可用性、成本、速率无数据支持，需自行验证
- 多用户“协作”与“团队反馈”的实际实现（权限、同步、评论）在截断内容中未见细节，UNKNOWN；需检查 apps/daemon 与共享/评论相关代码

## 什么情况下重新考虑

- 需要在现有 app 开发流程中引入“brief→原型→handoff 到代码”的规范化环节时
- 团队确定品牌规范并希望用 DESIGN.md 统一 AI 生成物风格时
- 需要对 Figma/现有代码库做品牌化迁移并评估其插件产出质量时
- 已有编码 agent 工作流，想通过 MCP 让 agent 直接读取设计源文件而非导出 zip 时
- 需要自托管（Docker/Sealos）或在 Linux 上部署设计生成工作区时

## 检索关键词

- AI 设计 agent
- 设计系统 DESIGN.md
- MCP server
- 原型生成
- HyperFrames 视频
- 本地优先 BYOK
