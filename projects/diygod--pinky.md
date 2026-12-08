---
status: "indexed"
source: "https://github.com/DIYgod/pinky"
repository: "DIYgod/pinky"
summary: "Pinky 是一个跨平台桌面应用，让任意 MCP agent（如 Claude Code、Codex、Cursor）或内置 AI 在人工审批下操作真实的 iPhone/Android 手机。"
topics: ["MCP", "mobile automation", "Android automation", "iOS automation", "device farm", "AI agent", "human-in-the-loop", "scrcpy", "WebDriverAgent"]
assessment: "not-tested"
---

# DIYgod/pinky

- GitHub: https://github.com/DIYgod/pinky
- Local: not cloned
- Status: LATER（初评，未试用）
- 来源 Issue: https://github.com/zhiweiofli/github-kb/issues/30
- 评估日期: 2026-12-08
- 模型: deepseek-flash
- README blob: e94c14b66c355d2598f8e2480527047d69c79dc8；输入截断: True
- License: Apache-2.0

## 我关注的原因

Android/iPhone 群控，作为 agent 连接真实设备的基础设施。

## 一句话说明

Pinky 是一个跨平台桌面应用，让任意 MCP agent（如 Claude Code、Codex、Cursor）或内置 AI 在人工审批下操作真实的 iPhone/Android 手机。

## 适用场景

- 让 MCP 兼容的 AI agent 在真实 Android/iOS 设备上执行点击、输入、打开应用等任务，适合需要人工确认高风险步骤的自动化场景（推断，基于 README 的 MCP 与审批描述）
- 通过 macOS/Windows/Linux 桌面端群控多台 Android 或 iPhone 设备，用于测试或批量操作（推断，README 描述跨平台与设备连接）
- 在手机本地用自选模型（DeepSeek、Qwen、Kimi、Claude、GPT、Ollama 等）完成自动化任务，无需电脑（README 宣称，需验证真机表现）
- 使用模拟器/仿真器替代真机进行 agent 操作测试（README 宣称支持 iOS Simulator 和 Android emulator）

## 项目宣称的能力

- 跨平台桌面应用支持 macOS、Windows、Linux，连接 Android 10–17 与 iOS 16 以上（README『Every platform』章节）
- 通过 MCP 接入 Claude Code、Claude Desktop、Codex、Cursor 等 agent，一键配置（README『Any agent, one click』及 Settings › Agents）
- 原生轻量，无 Electron/webview，下载约 16–22 MB（README『Tiny and native』宣称）
- 网关层强制人工审批支付、转账等高风险操作，agent 无法自行批准（README『You approve the risky steps』）
- 默认屏蔽银行、钱包、密码管理器应用，并记录每一步截图与录屏（README『Off-limits by default』『Every run is on the record』）
- Apache-2.0 开源，无需注册账号（README 宣称）

## 限制与待验证

- README 自述状态为 pre-alpha，部分功能『仍待人工试用』，稳定性未证明（README『Status』章节）
- iOS 不同版本能力差异大：iOS 17.4–26 需从 Mac+Xcode 安装配套 App，免费 Apple ID 签名每 7 天需重装；iOS 16–17.3 依赖 WebDriverAgent 且未经真机验证（README iPhone 章节）
- iOS 屏幕共享会触发部分银行 App 拒绝运行，相机/麦克风被占用时无法投屏（README『Screen sharing on iPhone』）
- 华为 HarmonyOS NEXT 设备不支持；Android 10 无无线调试，需 adb tcpip 暴露 5555 端口，存在网络安全风险（README Android 章节）
- README 被截断，解锁、计划任务、记忆等后续章节内容未知，需查看完整 README 与 docs/ACCEPTANCE.md
- 未提供任何第三方 benchmark，性能与可靠性仅基于作者自测，且多为单一机型（如 iPhone 13 mini、Mi 10 Pro）

## 什么情况下重新考虑

- 需要将 MCP agent 接入真实手机做端到端自动化，且要求人工审批关键操作时
- 需要跨 Android/iOS 的设备群控或远程测试基础设施时
- Pinky 发布正式版或更新 docs/ACCEPTANCE.md 验证更多机型与功能后
- 需要在无电脑环境下用手机本地模型执行自动化任务时

## 检索关键词

- MCP
- mobile automation
- Android automation
- iOS automation
- device farm
- AI agent
- human-in-the-loop
- scrcpy
- WebDriverAgent
