# 人生方向罗盘（life-direction-compass）

一个"引导式自我认知"型 AI Agent Skill：通过结构化问答
（价值观 → 擅长 → 喜欢 → 合成），帮迷茫中的你找出**至多 3 个**
有证据支撑的事业方向假设，外加每个假设的最小验证行动和一份
兴趣保留清单。当前为 **QUICK 初筛版**（v0.1.2 预发布，全程
≤15 轮问答；发布状态见下"已知缺口"）。

> **EN summary**: An inquiry-type agent skill that runs a structured
> Chinese-language interview (values → strengths → interests) and
> synthesizes at most 3 evidence-grounded career-direction hypotheses
> with validation actions. Distilled — with page-level claim tracking —
> from Yagi Jinpei's *Sekaiichi Yasashii "Yaritai Koto" no
> Mitsukekata* (Chinese edition). All questions and copy are original
> expression; the skill attributes and does not replace the book.
> Unofficial; not affiliated with or endorsed by the author or
> publishers.

## 它做什么 / 不做什么

做：结构化提问并逐字记录你的回答 → 从你的原话中合成方向假设
（每个断言可追溯到你说过的话）→ 给出验证行动与复盘方法。

不做：心理治疗或情绪危机干预；职位/薪资检索；简历面试代写；
性格测评打分；替你直接宣布"你适合做 X"。

## 安装

```bash
# OpenAI Codex CLI
git clone https://github.com/YuYingRay/life-direction-compass ~/.codex/skills/life-direction-compass
```

```bash
# Claude Code
git clone https://github.com/YuYingRay/life-direction-compass ~/.claude/skills/life-direction-compass
```

激活语示例："我不知道自己想做什么""帮我找人生方向""该不该转行"。

## 仓库结构

```text
SKILL.md                    # 技能主文件（工作流+门槛+探针+边界）
references/                 # 问题库/状态模板/报告模板/探针细则
tests/fixtures.md           # 五类行为夹具 + 降级 + 交付握手夹具
tests/user-acceptance.md    # 真实用户验收记录（UAT-1/UAT-2）
governance/                 # 证据治理（公开可审计）
  source-register.md        #   来源登记（版本、页码定位方案、权利）
  claim-register.md         #   73 张声明卡：每条规则 ↔ 书页级证据
  synthesis-review.md       #   Pass 2 交叉校验与六大设计决议
  decision-model.md         #   状态机及与原书官方流程图的逐门对照
METHODOLOGY.md              # 蒸馏过程记录（18 个开发提交的编年史）
CHANGELOG.md                # 版本变更日志
```

本技能由 content-to-agent-skill 主控流程构建（主控技能暂未公开
发布）：全书逐页目视深读 → 声明卡（页码定位+强度分级+冲突消解）→
全局整合 → 决策建模 → 独立子代理对抗评审。每条可产生后果的规则
都在 `SKILL.md` 中挂有 `[Cnn]` 卡号，可回溯到 `governance/
claim-register.md` 的书页级证据。

## 已知缺口（预发布诚实标注）

- 行为夹具 F1–F7 **尚未真实执行**（构建方法论规定"心里跑过 =
  没跑"，此项在升 v1.0.0 前完成）。
- 独立对抗评审（P0×1+P1×6+P2×9，全部修复）针对的是 v0.1.0；
  v0.1.1/v0.1.2 的修复未经新上下文复审。
- Rights review 已于 2026-07-26 执行（R1–R6 全部修复）；两轮真实
  用户验收见 `tests/user-acceptance.md`。

## 版权与署名

- 方法思想蒸馏自：八木仁平（Yagi Jinpei）《如何找到想做的事》，
  徐艺菊 译，机械工业出版社，ISBN 978-7-111-72634-0（原书名
  『世界一やさしい「やりたいこと」の見つけ方』）。
- **非官方声明**：本项目为独立的非官方实现，与八木仁平先生、
  机械工业出版社及原书任何权利方均无关联，亦未获其授权或背书。
- 本仓库不复刻原书任何文字、图表或附录问题清单（含改写与翻译）；
  技能正文与问题库为**原创表达**（CC-BY-4.0），治理区声明卡以
  转述记录书内主张并标注页码，供证据审计之用。
- 本技能**不替代原书**：书末附录有 90 个官方问题与 300 个示例，
  想系统自读请购买原书。

## 隐私

会话状态文件（含你的回答原文）写入**你指定的位置**，不会写入
技能目录或任何仓库路径；会话结束时技能会提醒你它在哪里。
