# industry-research-pipeline

一套可移植的行业/产品研究 skill 组合（混合结构）：给一个研究方向，由总控 skill 按六阶段流水线（发现 → 核实 → 框架 → 写作 → 质检 → 定稿）产出一份研究报告——有事实卡片和证据等级、有创始人一手引语、核心功能逐条配产品界面截图，终稿排版成飞书文档交付。使用者只在“框架”和“定稿”两个点拍板。

## 包含的 skill

| 目录 | 角色 |
|---|---|
| `industry-research-pipeline/` | **总控**：阶段顺序、两个拍板点、跨步契约、规则摘要；自带发现/框架/写作/定稿四个阶段的 prompt 与五段、骨架模板 |
| `research-verification/` | 步骤 skill（第 2 步·核实）：逐家打开一手来源产出事实卡片，含创始人原话节与卡片模板；可独立使用 |
| `research-qc/` | 步骤 skill（第 5 步·质检）：初稿 vs 事实卡片交叉验证，输出只列问题不改稿的差异清单；可独立使用 |
| `product-feature-images/` | 步骤 skill（写作阶段配图）：给每个核心功能搜集对应的产品界面截图（多源、定级、带出处 manifest） |
| `feishu-report-layout/` | 步骤 skill（定稿阶段排版）：研究报告的飞书排版、目录规则、MD 导入与回读质检 |

设计原则：强绑定流水线的环节留在总控包里；可独立复用的环节拆成步骤 skill；**每条规则只有一个家**，总控只写摘要并引用，避免多处复制导致版本漂移。

## 安装

把需要的目录复制进你的 Agent 的 skills 目录即可，例如：

- Muse：`~/workspace/custom-skills/`
- Claude Code：`~/.claude/skills/`
- 其他支持 SKILL.md 约定的 Agent：其对应的 skills 目录

总控建议与四个步骤 skill 一起装；缺了某个步骤 skill 时，总控会在对应阶段降级（如无飞书排版 skill 时交付 Markdown）。

## 用法

对 Agent 说研究方向即可，例如：“用 industry-research-pipeline 研究 personal agent 方向”。流水线会依次跑完六个阶段，在框架和定稿两处停下来等你确认。步骤 skill 也可单独调用，例如只让 Agent 用 research-verification 核实一份产品名单。

## 规则来源

规则在真实研究报告的逐轮评审中定型（第一跑：Personal Agent 产品研究，2026-10）：每类精选 2–3 个产品、正文不写价格、背景精简、核心功能面向小白且逐功能配图、亮点差异引用创始人原话（只引中文译句）、产品名旁放体验入口、飞书目录只留分类与产品名等。改规则时只改它的“家”（对应 prompt / 模板 / 步骤 skill），总控摘要如受影响顺手同步。
