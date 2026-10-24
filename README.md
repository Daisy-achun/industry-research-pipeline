# industry-research-pipeline

一套可移植的行业/产品研究 skill：给一个研究方向，按六阶段流水线（发现 → 核实 → 框架 → 写作 → 质检 → 定稿）产出一份研究报告——有事实卡片和证据等级、有创始人一手引语、核心功能逐条配产品界面截图，终稿排版成飞书文档交付。使用者只在“框架”和“定稿”两个点拍板。

## 包含的 skill

| 目录 | 作用 |
|---|---|
| `industry-research-pipeline/` | 主流水线：SKILL.md + 六阶段 prompt（prompts/）+ 三个模板（templates/） |
| `feishu-report-layout/` | 配套：研究报告的飞书排版、目录规则、MD 导入与回读质检 |
| `product-feature-images/` | 配套：给每个核心功能搜集对应的产品界面截图（多源、定级、带出处 manifest） |

## 安装

把需要的目录复制进你的 Agent 的 skills 目录即可，例如：

- Muse：`~/workspace/custom-skills/`
- Claude Code：`~/.claude/skills/`
- 其他支持 SKILL.md 约定的 Agent：其对应的 skills 目录

主 skill 建议与两个配套 skill 一起装；缺了配套 skill 时，主流水线会降级（交付 Markdown、图单只列清单）。

## 用法

对 Agent 说研究方向即可，例如：“用 industry-research-pipeline 研究 personal agent 方向”。流水线会依次跑完六个阶段，在框架和定稿两处停下来等你确认。

## 规则来源

规则在真实研究报告的逐轮评审中定型（第一跑：Personal Agent 产品研究，2026-10）：每类精选 2–3 个产品、正文不写价格、背景精简、核心功能面向小白且逐功能配图、亮点差异引用创始人原话、飞书目录只留分类与产品名等。改规则时请同步对应 prompt/模板与 SKILL.md 的规则摘要。
