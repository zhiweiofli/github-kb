---
status: "indexed"
source: "https://github.com/larashero3-dotcom/lieflat-less-ai-tone"
repository: "larashero3-dotcom/lieflat-less-ai-tone"
summary: "一个针对中文文章的“去 AI 味”写作 Skill：先用脚本与语义判读给出带研究参照和例句的检测报告，经用户确认后再做最小改写并复测前后指标。"
topics: ["去AI味", "中文写作风格", "AI文本检测", "Agent Skills", "写作改写", "语料统计分析"]
assessment: "not-tested"
---

# larashero3-dotcom/lieflat-less-ai-tone

- GitHub: https://github.com/larashero3-dotcom/lieflat-less-ai-tone
- Local: not cloned
- Status: LATER（初评，未试用）
- 来源 Issue: https://github.com/zhiweiofli/github-kb/issues/27
- 评估日期: 2026-12-08
- 模型: deepseek-flash
- README blob: 197fcaa655a55b6f95ee7a53260d102a681db1ac；输入截断: False
- License: NOASSERTION

## 我关注的原因

&#91;近期要用&#93; 去 AI 味写作 Skill，用于文章、报告和自媒体写稿。

## 一句话说明

一个针对中文文章的“去 AI 味”写作 Skill：先用脚本与语义判读给出带研究参照和例句的检测报告，经用户确认后再做最小改写并复测前后指标。

## 适用场景

- 对已成稿的中文文章、报告做 AI 痕迹检测并生成改进报告（README 宣称先报告、后改写，需在支持 Agent Skills 的环境或本机运行脚本）
- 在自媒体写稿中定位破折号、分号、密集并列、小标题过密等表层特征并做局部改写（推断，基于 README 所列脚本层指标）
- 按作者风格参考改写并复测前后指标（README 称“有风格参考时以参考为准”）
- 拿自有语料复用脚本重算指标、做人类与生成文本对比（README 第 6 节列出 compare-human-ai.py 等）

## 项目宣称的能力

- README 宣称基于两轮语料（1,169 篇、约 520 万汉字、100+ 指标）筛出显著特征，并按 A/B/C/H/X/F 分级给出处理策略（第 3、4 节）
- 工作流分脚本层、语义层、人工层，语义判读以封闭判据逐条进行并可落盘复算（第 2.2、4 节）
- 列出对“黑名单词”“首先/其次”“这意味着”等常见规则的实测否定与一次二次否决，展示规则的自我修正（第 3.1、3.3 节）
- 提供防过度改写的六条原则：最小改动、信息守恒、不制造参差、结构不动等（第 4 节“防过度改写”）
- 提供 detect.py、compare-human-ai.py、check-structure.py、report.py 等可复算脚本与示例案例（第 4、6 节）

## 限制与待验证

- 语料因版权未入库，520 万字规模与显著性数值无法由第三方直接核验；只能复用方法、阈值与算子（第 6 节）
- 语义层为单模型判断，README 自述抽样复核误判 15–30%，方向可信、精确百分点不可信（第 7 节）
- 人类语料组间差异大（破折号极差可达百倍），扩充语料可能改变结论；所有频率是特定时点观测（第 7 节）
- 比喻贴切度、案例是否凑数等只能人审，模型间共识仅 0–40%（第 3.1 节）
- 许可为 CC BY-NC 4.0 非商业使用，商业使用需另行购买授权；GitHub 元数据中 license 标为 NOASSERTION，需核对 LICENSE 与商业条款
- 未运行验证：检测与改写效果、脚本对中文长文的稳定性、安装方式（npx skills add）的实际可用性均 UNKNOWN，需查看 scripts/ 与 examples/ 并实测
- README 提到的模型名（如 gpt-5.6-sol、gemini-3.1-pro 等）与时间线无法独立核实，相关内容真实性 UNKNOWN

## 什么情况下重新考虑

- 需要为中文成稿做可量化的 AI 味检测、且能接受模型判读而非纯规则时
- 要复用其指标阈值与脚本，拿自有语料重算人类与生成文本差异时
- 需要先报告后改写、并保留前后对比证据的写作工作流时
- 考虑商业使用、需确认授权与价格时

## 检索关键词

- 去AI味
- 中文写作风格
- AI文本检测
- Agent Skills
- 写作改写
- 语料统计分析
