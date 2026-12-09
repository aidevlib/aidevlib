# AIDevLib Open Knowledge

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-111111.svg)](./LICENSE)
[![Live Gallery](https://img.shields.io/badge/Live_Gallery-aidevlib.com-111111.svg)](https://aidevlib.com)
[![Open Knowledge](https://img.shields.io/badge/Format-Markdown_%2B_JSON-555555.svg)](https://github.com/aidevlib/aidevlib)

> 面向 AI 研发时代的开源前端 UI 设计规范、交互动效参数、精准设计提示词与 Agent Skills 纯文字知识仓。
>
> An open, plain-text knowledge repository of UI engineering specs, physically calibrated motion tokens, precision design prompts, and ready-to-use Agent Skills for AI-assisted development.

## 定位与开源边界 · Scope

- **只开源纯文字工程资料**：本仓库（`aidevlib/aidevlib`）仅托管可读 Markdown 文档、结构化 JSON 索引、GitHub Issue 模板与贡献者元数据，不包含站点前端与应用业务源码。
- **即拿即用，天然适配 AI Agent**：所有条目均可直接复制投喂给 Antigravity、Claude Code、Codex、Cursor 等 AI 编码工具，也可通过 `index.json` 接入自动化工作流。
- **在线交互对照**：前往 [https://aidevlib.com](https://aidevlib.com) 体验实时正反对照、慢放动效画廊、开源组件与产品原型；AI 检索索引见 [llms.txt](https://aidevlib.com/llms.txt) 与 [llms-full.txt](https://aidevlib.com/llms-full.txt)。
- **Pure-text only**: This repository intentionally contains only Markdown specifications, structured JSON indexes, Issue forms, and contributor metadata under **CC-BY-4.0**. Private application source code is strictly excluded.

## 目录结构 · Repository Structure

```text
.
├── specs/                    # 9 项通用前端工程规范 + 2 套 B 端交互设计模式 + 17 项出码检查门 (pre-ship-gates.md) + index.json
├── motion/                   # 35 组交互动效物理参数与正反例 + 选型决策矩阵 (decision-matrix.md) + index.json
├── prompts/                  # 6 组模糊/精准提示词对照 + 26 条三维词典 (vocabulary.md) + index.json
├── skills/                   # 6 份开箱即用的 Agent SKILL.md 工程技能 + index.json
├── .github/ISSUE_TEMPLATE/   # 4 类结构化社区投稿 Issue 表单
├── contributors.json         # 社区贡献者与条目署名元数据（合入后同步回官网展示 GitHub 账号）
├── LICENSE                   # Creative Commons Attribution 4.0 International (CC-BY-4.0)
└── README.md
```

## 参与共建与投稿入口 · Contribute via GitHub Issues

欢迎提交你在真实项目中沉淀的前端视觉红线、动效物理参数、精准提示词或可复用 `SKILL.md`。**审核合入后即同步上线官网，并在对应条目底部与贡献者墙永久署名你的 GitHub 账号与头像。**

| 投稿类别 / Category | 收录内容 / What to Share | 直达投稿 / Open Issue |
| --- | --- | --- |
| **UI 设计规范** | 反嵌套容器、对齐基线、选中态、弹窗、滚动条与工程防踩坑红线 | [提交 UI 规范 Issue](https://github.com/aidevlib/aidevlib/issues/new?template=submit-spec.yml) |
| **交互动效参数** | 毫秒档位、缓动曲线 / 弹簧参数、打断规则与正反例场景 | [提交动效参数 Issue](https://github.com/aidevlib/aidevlib/issues/new?template=submit-motion.yml) |
| **设计提示词** | 「模糊口语 -> 精准工程约束词」对照案例与三维表达词典 | [提交提示词 Issue](https://github.com/aidevlib/aidevlib/issues/new?template=submit-prompt.yml) |
| **Agent Skills** | 含 frontmatter 与清晰检查步骤的完整 `SKILL.md` 工作流 | [提交 Skill Issue](https://github.com/aidevlib/aidevlib/issues/new?template=submit-skill.yml) |

### 共建与署名流程 · How Attribution Works

1. 点击上方对应分类链接，使用结构化表单提交 GitHub Issue（或补充现有条目的真实案例与纠错建议）。
2. 维护者核验可复现性与工程价值后合入对应 Markdown 目录，并在 `contributors.json` 中登记你的 GitHub 账号与 Issue 编号。
3. 官网同步 `contributors.json` 后自动展示你的 GitHub 头像、账号主页与关联条目署名。

## 给 AI 编码工具使用 · Using with AI Coding Agents

- 将任意 `specs/<id>.md` 或 `specs/pre-ship-gates.md` 作为出码验收清单上下文提供给 AI。
- 涉及微交互、抽屉、浮层或滚动动效时，直接引用 `motion/<slug>.md` 中的参数与提示词，拒绝“丝滑一点”等模糊描述。
- 将 `skills/<name>/SKILL.md` 复制到项目的 `.agents/skills/` 目录即可作为可复用技能加载。

## 开源许可 · License

本仓库所有纯文字知识资料采用 **[Creative Commons Attribution 4.0 International (CC-BY-4.0)](./LICENSE)** 许可协议开源。

- 允许自由阅读、复制、分发、改编与商业使用；
- 公开分享或二次整理时，请保留来源署名：**AIDevLib (https://github.com/aidevlib/aidevlib)**。

All text, specifications, prompt vocabularies, and skill documents in this repository are licensed under **[CC-BY-4.0](./LICENSE)**. Attribution format: `AIDevLib (https://github.com/aidevlib/aidevlib)`.
