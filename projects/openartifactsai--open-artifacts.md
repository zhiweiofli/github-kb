---
status: "indexed"
source: "https://github.com/openartifactsai/open-artifacts"
repository: "openartifactsai/open-artifacts"
summary: "一个本地优先、与具体 agent 和模型无关的 Artifacts 工作区：coding agent 写出普通文件夹中的幻灯片、UI 设计、仪表盘、文档、表格、动效等，用户在本地编辑器中打开、编辑、批注，并能把评论发回 agent 会话。"
topics: ["agent artifacts", "local-first", "coding agent", "MCP Apps", "slides", "design system", "dashboard", "self-hosted collaboration"]
assessment: "not-tested"
---

# openartifactsai/open-artifacts

- GitHub: https://github.com/openartifactsai/open-artifacts
- Local: not cloned
- Status: LATER（初评，未试用）
- 来源 Issue: https://github.com/zhiweiofli/github-kb/issues/29
- 评估日期: 2026-12-08
- 模型: deepseek-flash
- README blob: c693ab38d6372cf4f07d517c6a25f3e3397d5918；输入截断: False
- License: Apache-2.0

## 我关注的原因

本地优先的开源 Agent Artifacts 工作区，支持由 coding agent 生成可直接在本地编辑、批注并回传修改意见的幻灯片、UI 设计、白板、仪表盘、文档与动效，评估用于原型交互与审阅闭环。

## 一句话说明

一个本地优先、与具体 agent 和模型无关的 Artifacts 工作区：coding agent 写出普通文件夹中的幻灯片、UI 设计、仪表盘、文档、表格、动效等，用户在本地编辑器中打开、编辑、批注，并能把评论发回 agent 会话。

## 适用场景

- 用 Claude Code、Codex、Cursor 等 agent 生成演示文稿、UI 设计、白板、表格或仪表盘后，在本地浏览器里直接修正、批注并导出（基于 README 的流程描述；需自行验证各插件实际可用性）
- 需要把审阅意见回传 agent 会话，形成“生成—审阅—修改”闭环（README 宣称 hooks 回传评论；各 app 支持程度见 plugins/README.md）
- 希望产物以纯文件形式保存在项目或 ~/OpenArtifacts 下、可纳入版本管理或自行托管（推断：依赖 README 的文件模型说明）
- 构建 agent 产品时，通过 @openartifactsai/harness-kit 或 stdio bridge 嵌入 artifact 页面与评论回传
- 将 artifact 发布到自托管 Node 或 Cloudflare 站点，供他人在线协作（README 宣称，未验证部署复杂度和实际效果）

## 项目宣称的能力

- 宣称一个 /open-artifacts skill 同时支持 9 种 artifact 类型，各类型含 SKILL.md、reference/ 与 artifact-type.json（README“Artifact types”）
- 宣称本地运行、无需账号、无上传、不绑定模型或厂商；模型调用需用户自选并授权 API key 或本机 agent（README 开头与 Settings 章节）
- 宣称支持评论回传 agent 会话（“Send to agent”），并在支持 MCP Apps 的应用中内嵌可编辑页面（Quick start 章节）
- 宣称多种导出：Slides 支持 PDF/PPTX/HTML/PNG，Design 支持 PNG/JPEG/PDF/HTML，Docs 支持 Markdown/Word/PDF/HTML 等（Artifact types 表）
- Apache-2.0 许可，非 archived，仓库布局公开（License 与 Repository layout）

## 限制与待验证

- 当前不接收外部 PR（Development 章节），社区贡献和问题修复速度存在风险
- README 列出的插件覆盖大量 agent 应用，但每个应用的支持程度需查 plugins/README.md；“已测试”范围未在输入中给出
- 功能宣传无 benchmark 或第三方验证；生成质量依赖所接入 agent 与模型，未验证
- 部署自托管站点涉及 Docker/Caddy/Cloudflare、登录与权限，运维成本未知
- 安装方式多且提及从旧插件名迁移（open-artifact），升级/迁移兼容性需实测
- 默认需 Node.js 22.18+；部分功能依赖浏览器与本地 daemon，离线与跨平台细节 UNKNOWN
- 协作、实时同步、评论持久化等行为无独立验证证据

## 什么情况下重新考虑

- 需要把 coding agent 产出的文档/幻灯片/设计稿纳入本地审阅闭环时
- 需要 agent 产品的 artifact 页面嵌入与评论回传 SDK 时
- 需要自托管或 Cloudflare 部署的多人协作 artifact 站点时
- 需要统一管理多种 artifact 类型而非单一技能时

## 检索关键词

- agent artifacts
- local-first
- coding agent
- MCP Apps
- slides
- design system
- dashboard
- self-hosted collaboration
