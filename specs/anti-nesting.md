# 反嵌套容器与扁平高密度布局

- ID: `anti-nesting`
- 类型: 通用前端工程规范（建议全量接入）
- 简称: 反嵌套容器
- 官网对照页: https://aidevlib.com/specs#anti-nesting

## 规范摘要
容器最多一层，弹窗与卡片内部改用间距阶梯、字阶、1px 分隔线或无框无圆角淡底色分层，绝不卡片套卡片。

## 正反方案对比
- **遵循规范**: 单层容器承载语义单元，内部以 1px 细线与排布密度组织数据，首屏信息直达内容。
- **常见反例**: 外层大卡片里给每个指标和每条记录再包小圆角卡片，四层边框叠加吃掉 35% 有效面积。
- **工程原因**: 嵌套卡片会让每多一层容器就损失 24~32px 水平空间，窄屏和侧栏展开时极易折行错位，且 AI 生成多层套框时阴影与圆角极易失控。

## 量化指标影响
| 维度 | 遵循规范 | 常见反例 |
| --- | --- | --- |
| 信息密度 | 84% 有效内容比 | 56% 有效内容比 |
| 视觉噪声 | 2 条边界线 | 14 条重叠边框 |
| 认知负荷 | 低（直接扫读数据） | 高（视线被框格切碎） |
| AI 生成稳定性 | 96% 稳定还原 | 52% 易圆角错乱 |

## AI 约束提示词
```text
容器层级严格不超过 1 层：禁止卡片内再套卡片，弹窗（Dialog / Modal / el-dialog）与抽屉（Sheet / Drawer / el-drawer）内部禁止再套卡片容器；指标组在单容器内以一排数据加竖向 1px 分隔线排布，列表行以 1px 底分隔线（CSS border-bottom 或 Tailwind divide-y）替代逐行包卡片。
```

## AGENTS.md 极简短规则（直接贴入项目规则文件）
```markdown
### 反嵌套容器（anti-nesting）
- **WHEN**：卡片、弹窗、抽屉或列表布局。
- **MUST**：容器嵌套 <= 1 层，内部用间距/1px 分隔线/无框淡底色；单屏主卡 <= 6。
- **NEVER**：卡片套卡片、弹窗/抽屉内套卡、或逐行包卡。
- **LINT**：启用 `@aidevlib/eslint-plugin-ui` 规则 `@aidevlib/ui/no-nested-card`（静态拦截卡片内部嵌套第二层卡片及 Dialog/Modal/Drawer/Sheet 内嵌卡片壳（0.1.1 自动放行 <= 56×56px 的固定图标/头像/Logo 框如 size-10 rounded-xl border，零误判）。）
```

## 对话修复与三层防线沉淀指令（含硬停机闸门、@aidevlib/eslint-plugin-ui 与 /audit 探针）
```markdown
【AIDevLib 界面设计规范指令：反嵌套容器与扁平高密度布局】（目标技术栈：自动识别项目技术栈）
以下为针对「当前页面与核心交互模块（请替换为实际模块名）」的「反嵌套容器」工程参考规范。请先只读调研当前仓库并给出适用性评估与具体落地候选清单，待用户确认后再动手实施：

### ⛔ 硬停机闸门（必须严格遵守）
- **本轮仅允许只读扫描仓库并输出评估与提问，严禁编辑、创建或删除任何代码文件，严禁安装依赖！**
- 必须等用户明确回复确认「具体加在哪些页面/组件、启用哪些场景、哪些旧功能暂不动」后，才可进入编码实现。
- 若用户已在本条消息末尾明确列出了具体目标文件与场景，也须先简短复述确认改动范围后再动手。

### 执行前必做协议（只读调研 -> 候选清单 -> 确认后再编码）
- **Step 0 · 只读扫描宿主技术栈、现有规则/Lint 与真实候选页面**：
  1. **技术栈与规则/Lint 探测（自动识别，禁写死 React / Tailwind）**：读取 `package.json`、目录结构与公共 UI 封装，识别前端框架（React 18/19、Vue 2/3、Angular、Svelte 等）、UI 组件库（shadcn/Radix、Ant Design / Ant Design Vue、Element Plus / Element UI、Arco、Naive UI 等）、样式方案（Tailwind v3/v4、CSS Modules、SCSS/Less、UnoCSS 等）、路由/数据层（Next.js / React Router / Vue Router、TanStack Query / SWR / VueUse / Pinia 等），同时只读检查现有规则文件（`AGENTS.md` / `CLAUDE.md` / `.cursor/rules/`）与 Lint 配置（ESLint 9 `eslint.config.*` / ESLint 8 `.eslintrc.*` / Stylelint / Biome）。后续落地一律按当前项目原生等价机制实现，严禁硬套不匹配技术栈的 API 或未经同意新增依赖。
  2. **路由与候选文件定位**：重点扫描路由下的高密度列表页、详情页、概览/工作台页面，以及弹窗（Dialog / Modal / el-dialog）与抽屉（Sheet / Drawer / el-drawer）组件中多层嵌套卡片与逐行包卡片的位置。在下一步提问时**必须直接列出扫描到的真实页面名、路由或文件路径供用户点选**，绝不脱离代码库空洞发问。
- **Step 1 · 输出适用性评估并向用户确认范围（确认前停止）**：
  先输出简短的「当前环境适用性评估」（指出哪些条款直接适用、哪些条款在当前业务/屏幕尺寸/组件库下过重或冲突并给出轻量降级方案），随后基于扫描结果向用户确认以下 3 项：
  1. **试点页面选择**：基于扫描到的多层套框候选页（请直接列出具体文件名与路由），本次先选哪 1～2 个高频页面做单层拆平试点，哪些历史页面本次暂不动？
  2. **目标拆平区域**：本次优先拆平卡片内嵌套子卡片、弹窗/抽屉内套卡片，还是把逐行卡片列表改为 1px 细线分隔与无框淡底色分层？
  3. **视觉基座复用**：拆平后是否直接复用项目现有分隔线、间距与淡底色令牌，哪些外层卡片需要保留为必要的业务分组边界？
- **停机要求**：输出上述评估、真实候选清单与确认问题后**立即停止并等待用户回复**，切勿在本轮抢跑修改任何代码。

### 规范细则与红线
- 规范目标与深层影响：容器最多一层，弹窗与卡片内部改用间距阶梯、字阶、1px 分隔线或无框无圆角淡底色分层，绝不卡片套卡片。 嵌套卡片会让每多一层容器就损失 24~32px 水平空间，窄屏和侧栏展开时极易折行错位，且 AI 生成多层套框时阴影与圆角极易失控。
- 推荐工程做法：单层容器承载语义单元，内部以 1px 细线与排布密度组织数据，首屏信息直达内容。
- 必须落地的约束条款：容器层级严格不超过 1 层：禁止卡片内再套卡片，弹窗（Dialog / Modal / el-dialog）与抽屉（Sheet / Drawer / el-drawer）内部禁止再套卡片容器；指标组在单容器内以一排数据加竖向 1px 分隔线排布，列表行以 1px 底分隔线（CSS border-bottom 或 Tailwind divide-y）替代逐行包卡片。
- 严禁出现的反例：外层大卡片里给每个指标和每条记录再包小圆角卡片，四层边框叠加吃掉 35% 有效面积。
- 通用底线：严禁使用 transition-all 或 transition: all；过渡动效兼容 prefers-reduced-motion: reduce；浅色与深色主题层级对比一致。

### Step 2 · 完成后三层防复发沉淀（AGENTS.md + @aidevlib/eslint-plugin-ui + /audit 运行时探针）
完成用户确认范围的代码修改与自检后，**主动向用户询问是否同时落盘以下长期防线**（未经确认不自动写入或安装依赖）：
1. **写入项目 `AGENTS.md` / `CLAUDE.md`（第 1 层软防线 · 仅写精简短规则）**：
   - 先读取项目现有规则文件去重合并，**绝不覆盖原有内容**；仅合并下方 3 行 `WHEN / MUST / NEVER` 精简规则（按 Step 0 探测到的实际技术栈微调术语，**严禁**把停机闸门、提问流程或科普段落写入规则文件）。
2. **接入官方零依赖 ESLint 插件 `@aidevlib/eslint-plugin-ui`（第 2 层硬防线 · React JSX & Vue SFC 通用）**：
   - 经用户确认后按项目包管理器安装（如 `pnpm add -D @aidevlib/eslint-plugin-ui`，Vue 项目另需确保具备 `vue-eslint-parser`）；兼容 ESLint 9+ Flat Config（老项目先用 `aidevlibUi.configs.legacy` 渐进迁移，新项目用 `configs.recommended` 或 `configs.strict`）与 ESLint 8 `legacyConfigs`。
   - **防误报必配**：将 shadcn / 组件库及 monorepo 底层原语目录加入 ESLint `ignores`（如 `ignores: ['**/components/base/**', '**/components/ui/**', '**/ui/src/base/**']`），并按宿主自有组件名通过 rule `options` 扩展白名单（如 `focusableComponents: [...]`、`paddedComponents: { MyCard: 16 }`、`cardComponents`、`verticalFlexComponents`）；落地后执行一次 `lint` 自检确认零配置报错。
   - 若项目尚未安装 ESLint，先向用户说明情况并询问：安装 ESLint 并接入 `@aidevlib/eslint-plugin-ui`，或直接采用下方运行时 `/audit` 探针验收。
  - 对应官方规则 `@aidevlib/ui/no-nested-card`：静态拦截卡片内部嵌套第二层卡片及 Dialog/Modal/Drawer/Sheet 内嵌卡片壳（0.1.1 自动放行 <= 56×56px 的固定图标/头像/Logo 框如 size-10 rounded-xl border，零误判）。（接入要点：安装零依赖官方插件 @aidevlib/eslint-plugin-ui（>= 0.1.1）并启用 @aidevlib/ui/no-nested-card（支持 React JSX 与 Vue SFC，自动豁免 <= 56×56px 图标/Logo 框，可通过 options.cardComponents / containerComponents 扩展宿主组件名，且将 **/components/base/**、**/components/ui/**、**/ui/src/base/** 加入 ESLint ignores）。）
3. **接入官方运行时探针 `@aidevlib/eslint-plugin-ui/audit`（第 3 层真实像素兜底）**：
   - 无需手抄脚本，可直接从 `@aidevlib/eslint-plugin-ui/audit` 引入 `auditPageGeometry`、`formatAuditReport`（Playwright `await page.evaluate(auditPageGeometry, { minBufferPx: 4, ignoreSelectors: [...] })`）或开发态 `installFocusClipWatcher({ minBufferPx: 4, ignoreSelectors: [...] })`（`0.1.1` 已自动跳过分隔拖拽手柄、全出血画布与折叠边缘），100% 兜底跨文件封装黑盒。

#### 附：可直接合并进 `AGENTS.md` / `CLAUDE.md` 的极简规则模板
### 反嵌套容器（anti-nesting）
- **WHEN**：卡片、弹窗、抽屉或列表布局。
- **MUST**：容器嵌套 <= 1 层，内部用间距/1px 分隔线/无框淡底色；单屏主卡 <= 6。
- **NEVER**：卡片套卡片、弹窗/抽屉内套卡、或逐行包卡。
```
