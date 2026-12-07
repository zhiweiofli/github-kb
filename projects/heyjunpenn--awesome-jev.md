---
status: "indexed"
source: "https://github.com/heyjunpenn/awesome-jev"
repository: "heyjunpenn/awesome-jev"
summary: "一个社区维护的、收录约 944 个基于 Jev（TypeSafe AI 的 System One 类型化决策模型）的开源项目目录，按 11 个类别整理并附项目描述。"
topics: ["Jev", "TypeSafe AI", "System One", "typed decisions", "Pi Agent", "Personal Agent", "数据爬取", "智能路由与筛选", "awesome list", "open-source catalog"]
assessment: "not-tested"
---

# heyjunpenn/awesome-jev

- GitHub: https://github.com/heyjunpenn/awesome-jev
- Local: not cloned
- Status: LATER（初评，未试用）
- 来源 Issue: https://github.com/zhiweiofli/github-kb/issues/15
- 评估日期: 2026-09-28
- 模型: deepseek-flash
- README blob: 623cf6c01ed2a42ab380d09146b810a34ed1fee9；输入截断: True
- License: MIT

## 我关注的原因

后续在基于 Pi Agent 构建 Personal Agent 或数据爬取项目时，用于检索可引入的 Jev（System One 类型化决策）模型、扩展（如 pi-typesafe）与低延迟筛选/路由方案，提升节点判断与抽取效率。

## 一句话说明

一个社区维护的、收录约 944 个基于 Jev（TypeSafe AI 的 System One 类型化决策模型）的开源项目目录，按 11 个类别整理并附项目描述。

## 适用场景

- 需要在多种编程语言或框架中寻找 Jev/System One 客户端 SDK 时，可先在此目录的 SDKs &amp; clients 分类中做候选筛查（推断）
- 评估本地可自托管、Jev 兼容的决策模型与推理服务时，可参考 Jev-like models 分类（推断）
- 寻找 Jev 在 agent 工具、浏览器/计算机操作、游戏模拟等场景的集成样例时，可浏览对应分类（推断）
- 检索面向基准与研究（benchmarks &amp; research）的公开评测实现时，可查看该分类（需自行核验评测口径）

## 项目宣称的能力

- README 宣称收录 944 个经验证的开源项目，分为 11 个类别（About Awesome Jev、Contents 徽章）
- 每条目给出项目名、Stars、语言、加入日期与一句描述（各分类表格）
- README 宣称每个条目标识出 Jev 承担的具体决策并链接最强公开证据（What makes this catalog useful?）
- 提供 Added today 的每日新增项目清单（Added today）
- 明确声明与 TypeSafe AI 无关联、未获其背书，并说明 star 采集日期仅用于发现而非排名（About Awesome Jev、Contents）

## 限制与待验证

- 目录本身只是列表，未实际试用或复现代码，无法验证项目可用性、维护状态或许可（README 自称 verified 但未说明验证方法）
- README 明确 star 为 2026-09-18 至 09-28 的快照，时点已固定，后续活跃度需回源核验
- README 被截断（readme_truncated=true），Frameworks &amp; integrations 分类末尾条目内容不完整，无法据此判断全貌
- 输入未提供关注原因（interest 为空），无法推断目录作者的筛选偏好或目标用户
- 多数条目标注语言但未给出版本兼容、依赖或 API 稳定性信息；部分条目标注未找到仓库级许可证文件（如 djev-spark、OpenJev (xingwudao)、jev-local）
- 大量 Jev-like 模型与 SDK 的 star 数、性能声明（如毫秒级延迟、正确率）来自各项目自述，目录未做独立验证

## 什么情况下重新考虑

- 当基于 Pi Agent 构建 Personal Agent 或开发数据爬取管线，需要低延迟类型化判断（分类、过滤、路由、DOM 动作选择）替代长文本 LLM 调用时，优先回查其中的 pi-typesafe、Jev-like 模型及浏览器操作分类
- 当需要在某特定语言（如 Rust、Zig、Elixir、PHP）中寻找 Jev 客户端时，回查 SDKs &amp; clients 分类
- 当需要自托管或本地部署 Jev 兼容决策服务时，回查 Jev-like models 分类并逐一核验许可证与硬件要求
- 当需要把 Jev 接入具体框架（Laravel、Vercel AI SDK、LangWatch、Postgres 等）时，回查 Frameworks &amp; integrations 分类
- 当需要为某场景（agent 工具、计算机操作、游戏、基准评测）寻找参考实现时，回查对应分类
- 当要提交或对比新项目时，回查 Added today 与 Changelog 以了解目录更新机制

## 检索关键词

- Jev
- TypeSafe AI
- System One
- typed decisions
- Pi Agent
- Personal Agent
- 数据爬取
- 智能路由与筛选
- awesome list
- open-source catalog
