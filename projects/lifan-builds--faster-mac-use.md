---
status: "indexed"
source: "https://github.com/lifan-builds/faster-mac-use"
repository: "lifan-builds/faster-mac-use"
summary: "面向 AI agent 的 macOS 计算机操作引擎：后台驱动已登录的 Chrome 标签页和原生 macOS 应用，以文本 diff 代替截图返回状态，并提供 MCP 接口与浏览器路由技能。"
topics: ["macOS 自动化", "computer-use agent", "MCP server", "Chrome MV3 扩展", "无障碍 API 自动化", "浏览器 token 压缩 diff"]
assessment: "not-tested"
---

# lifan-builds/faster-mac-use

- GitHub: https://github.com/lifan-builds/faster-mac-use
- Local: not cloned
- Status: LATER（初评，未试用）
- 来源 Issue: https://github.com/zhiweiofli/github-kb/issues/26
- 评估日期: 2026-12-08
- 模型: deepseek-flash
- README blob: 77c26d2945473da6a60a1ab7240f6e43def3026b；输入截断: False
- License: AGPL-3.0

## 我关注的原因

&#91;实际要用&#93; macOS 上的 agent 自动化 / 数字员工 / web 数据抓取，供 agy 等 coding agent 调用。

## 一句话说明

面向 AI agent 的 macOS 计算机操作引擎：后台驱动已登录的 Chrome 标签页和原生 macOS 应用，以文本 diff 代替截图返回状态，并提供 MCP 接口与浏览器路由技能。

## 适用场景

- 让 coding agent 通过 MCP 在后台操作已登录的 Chrome 标签页（抓取、表单、签到类流程）；前提是按 README 加载 MV3 扩展或使用 headless 模式
- 让 agent 后台点击原生 macOS 应用（如 Calculator）并读取无障碍树；前提是 macOS 并授予辅助功能权限
- 将高频重复的网页读取流程转换为 site 或 headlessify 适配器，以降低 token 与耗时（推断：适合稳定只读接口场景）
- 多个 agent 会话并行操作浏览器或原生应用，需要隔离标签组与安全清理
- 需要录制 agent 操作轨迹用于调试或复现（FMU_TRACE 与 fmu replay）

## 项目宣称的能力

- README 宣称：后台驱动已登录 Chrome 与原生应用，鼠标 0.0 px 漂移、不切换焦点，Chrome 144 无远程调试弹窗（How faster-mac-use works、整篇简介）
- README 宣称：以 +/~/- @uid 文本 diff 代替截图，长会话用 18-token 墓碑压缩上下文（Stateful REPL 章节）
- README 宣称：Swift AXObserver 守护进程使原生应用后续 diff 小于 1 ms，Apple Silicon Vision.framework OCR 零图像 token（How faster-mac-use works）
- README 宣称：内置 CAPTCHA 检测与同页处理流水线，含复选框点击、可选第三方 solver、本地 YOLO 视觉模型与人工接管（Autonomous CAPTCHA Solving 章节）
- README 宣称：bundled browser-routing 技能与一条命令安装多 harness（Antigravity、Claude Code、Codex、Cursor、DeepSeek Harness）
- README 宣称：提供 7 天 16,190 次调用遥测与五类工作负载 benchmark，且 benchmark 运行时以 50 Hz 轮询核验 0 px 漂移与 0 焦点变化（7-Day Telemetry、Benchmarks）

## 限制与待验证

- 仅支持 macOS；原生 AX 与 OCR 需 macOS 14+ 与辅助功能权限，README 未给出 Windows/Linux 路径
- 驱动已登录 Chrome 需手动加载未打包 MV3 扩展，属于额外部署步骤与维护点
- 性能数字（90.5 ms p50、79.2% 未变命中率、benchmark token 对比）均来自作者自述与自建脚本，未经独立复现；需核对 benchmarks/ 与 docs/architecture_and_benchmarks.md 的可重跑性
- AGPL-3.0 且含 Section 7 署名与商标限制；通过网络提供修改版服务须开放对应源码，商用与二次分发需评估（License 章节）
- CAPTCHA 处理依赖第三方付费账户或约 1.2 GB 本地视觉环境，且其绕过反爬的合法性与目标站点条款需自行评估
- 自动更新默认开启，会后台刷新包并同步技能/插件，需用环境变量关闭；对锁定版本的环境不友好
- 未提供：测试覆盖率、依赖清单安全审计、并发规模上限、长期维护承诺（UNKNOWN，需查 tests/、CI 配置与 release 历史）
- README 未说明长时间后台运行对电池、CPU 的影响（UNKNOWN，需实测 perf 日志与进程监控）

## 什么情况下重新考虑

- 需要在 macOS 上以低 token 成本稳定驱动已登录浏览器做日常自动化时
- 需要把已踩点的网页流程固化为可复用的站点适配器或技能时
- 需要在多 agent 并行场景下隔离浏览器标签与应用控制时
- 需要评估 AGPL 合规或寻找非 AGPL 替代方案时
- 遇到 CAPTCHA 或登录态复用问题时，重新核对当前版本的处理策略与成本

## 检索关键词

- macOS 自动化
- computer-use agent
- MCP server
- Chrome MV3 扩展
- 无障碍 API 自动化
- 浏览器 token 压缩 diff
