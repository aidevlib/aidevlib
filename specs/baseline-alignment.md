# 16px 统一内部参考线对齐

- ID: `baseline-alignment`
- 类型: 通用前端工程规范（建议全量接入）
- 简称: 16px 参考线
- 官网对照页: https://aidevlib.com/specs#baseline-alignment

## 规范摘要
对齐卡片内部标题、正文、表单左缘与表格首列在同一条 16px 参考线上，而不是只把外框对齐。

## 正反方案对比
- **遵循规范**: 卡片标题、正文、表单输入与表格首列严格共享 16px（CSS padding-inline: 16px / Tailwind px-4）左右参考线，上下内边距对称。
- **常见反例**: 外框看似对齐，但卡片头部 20px、表格首列 12px、正文 24px，阅读视线沿左缘左右锯齿晃动。
- **工程原因**: 专业界面与业余界面最直接的分水岭就是隐形参考线。内部元素落在同一垂直基准线上，哪怕去掉外边框页面依然秩序井然。

## 量化指标影响
| 维度 | 遵循规范 | 常见反例 |
| --- | --- | --- |
| 信息密度 | 0px 左缘偏移 | 8~16px 锯齿错位 |
| 视觉噪声 | 1 条统一基准轴 | 4 条杂乱左起点 |
| 认知负荷 | 低（垂直扫读流畅） | 中（显得廉价松散） |
| AI 生成稳定性 | 92% 布局工整 | 55% 易拼凑失调 |

## AI 约束提示词
```text
同级区块内部严格共享 16px（CSS padding-inline: 16px / Tailwind px-4）左右参考线：卡片标题、描述正文、表单左缘、表格首列左缘垂直齐平，右上操作与表格末列右缘齐平，头部带底线时保持上下内边距对称（如 12px / py-3）。
```

## AGENTS.md 极简短规则（直接贴入项目规则文件）
```markdown
### 16px 参考线（baseline-alignment）
- **WHEN**：同级卡片、标题栏、表单与表格。
- **MUST**：标题、正文、表单左缘与表格首列对齐同一 16px 参考线，末列右齐，底线头部上下对称。
- **NEVER**：混用 12/20/24px 左内边距致内容错位。
- **LINT**：配合 `@aidevlib/eslint-plugin-ui` 规则 `@aidevlib/ui/no-transition-all` 与 `@aidevlib/eslint-plugin-ui/audit` 运行时探针验收。
```

## 对话修复与三层防线沉淀指令（含硬停机闸门、@aidevlib/eslint-plugin-ui 与 /audit 探针）
```markdown
【AIDevLib 界面设计规范指令：16px 统一内部参考线对齐】（目标技术栈：自动识别项目技术栈）
以下为针对「当前页面与核心交互模块（请替换为实际模块名）」的「16px 参考线」工程参考规范。请先只读调研当前仓库并给出适用性评估与具体落地候选清单，待用户确认后再动手实施：

### ⛔ 硬停机闸门（必须严格遵守）
- **本轮仅允许只读扫描仓库并输出评估与提问，严禁编辑、创建或删除任何代码文件，严禁安装依赖！**
- 必须等用户明确回复确认「具体加在哪些页面/组件、启用哪些场景、哪些旧功能暂不动」后，才可进入编码实现。
- 若用户已在本条消息末尾明确列出了具体目标文件与场景，也须先简短复述确认改动范围后再动手。

### 执行前必做协议（只读调研 -> 候选清单 -> 确认后再编码）
- **Step 0 · 只读扫描宿主技术栈、现有规则/Lint 与真实候选页面**：
  1. **技术栈与规则/Lint 探测（自动识别，禁写死 React / Tailwind）**：读取 `package.json`、目录结构与公共 UI 封装，识别前端框架（React 18/19、Vue 2/3、Angular、Svelte 等）、UI 组件库（shadcn/Radix、Ant Design / Ant Design Vue、Element Plus / Element UI、Arco、Naive UI 等）、样式方案（Tailwind v3/v4、CSS Modules、SCSS/Less、UnoCSS 等）、路由/数据层（Next.js / React Router / Vue Router、TanStack Query / SWR / VueUse / Pinia 等），同时只读检查现有规则文件（`AGENTS.md` / `CLAUDE.md` / `.cursor/rules/`）与 Lint 配置（ESLint 9 `eslint.config.*` / ESLint 8 `.eslintrc.*` / Stylelint / Biome）。后续落地一律按当前项目原生等价机制实现，严禁硬套不匹配技术栈的 API 或未经同意新增依赖。
  2. **路由与候选文件定位**：重点扫描业务列表页、详情页与公共卡片封装，定位卡片头部、正文、表单输入框左缘与表格首末列左右内边距不一致（如 12px / 20px / 24px 混用）的页面。在下一步提问时**必须直接列出扫描到的真实页面名、路由或文件路径供用户点选**，绝不脱离代码库空洞发问。
- **Step 1 · 输出适用性评估并向用户确认范围（确认前停止）**：
  先输出简短的「当前环境适用性评估」（指出哪些条款直接适用、哪些条款在当前业务/屏幕尺寸/组件库下过重或冲突并给出轻量降级方案），随后基于扫描结果向用户确认以下 3 项：
  1. **试点页面与公共卡片**：基于扫描到的参考线错位候选页（请直接列出具体文件名与路由），本次先对齐哪 1～2 个高频页面，还是先收敛公共卡片基座？
  2. **重点校准项**：本次优先对齐卡片标题与正文/表单左缘、表格首末列与标题对齐，还是同步修正带底线头部的上下对称内边距？
  3. **间距基准约定**：统一按 16px 内部左右参考线对齐，还是沿用当前项目既有的全局间距网格（如 12px 或 20px）保持整站一致？
- **停机要求**：输出上述评估、真实候选清单与确认问题后**立即停止并等待用户回复**，切勿在本轮抢跑修改任何代码。

### 规范细则与红线
- 规范目标与深层影响：对齐卡片内部标题、正文、表单左缘与表格首列在同一条 16px 参考线上，而不是只把外框对齐。 专业界面与业余界面最直接的分水岭就是隐形参考线。内部元素落在同一垂直基准线上，哪怕去掉外边框页面依然秩序井然。
- 推荐工程做法：卡片标题、正文、表单输入与表格首列严格共享 16px（CSS padding-inline: 16px / Tailwind px-4）左右参考线，上下内边距对称。
- 必须落地的约束条款：同级区块内部严格共享 16px（CSS padding-inline: 16px / Tailwind px-4）左右参考线：卡片标题、描述正文、表单左缘、表格首列左缘垂直齐平，右上操作与表格末列右缘齐平，头部带底线时保持上下内边距对称（如 12px / py-3）。
- 严禁出现的反例：外框看似对齐，但卡片头部 20px、表格首列 12px、正文 24px，阅读视线沿左缘左右锯齿晃动。
- 通用底线：严禁使用 transition-all 或 transition: all；过渡动效兼容 prefers-reduced-motion: reduce；浅色与深色主题层级对比一致。

### Step 2 · 完成后三层防复发沉淀（AGENTS.md + @aidevlib/eslint-plugin-ui + /audit 运行时探针）
完成用户确认范围的代码修改与自检后，**主动向用户询问是否同时落盘以下长期防线**（未经确认不自动写入或安装依赖）：
1. **写入项目 `AGENTS.md` / `CLAUDE.md`（第 1 层软防线 · 仅写精简短规则）**：
   - 先读取项目现有规则文件去重合并，**绝不覆盖原有内容**；仅合并下方 3 行 `WHEN / MUST / NEVER` 精简规则（按 Step 0 探测到的实际技术栈微调术语，**严禁**把停机闸门、提问流程或科普段落写入规则文件）。
2. **接入官方零依赖 ESLint 插件 `@aidevlib/eslint-plugin-ui`（第 2 层硬防线 · React JSX & Vue SFC 通用）**：
   - 经用户确认后按项目包管理器安装（如 `pnpm add -D @aidevlib/eslint-plugin-ui`，Vue 项目另需确保具备 `vue-eslint-parser`）；兼容 ESLint 9+ Flat Config（老项目先用 `aidevlibUi.configs.legacy` 渐进迁移，新项目用 `configs.recommended` 或 `configs.strict`）与 ESLint 8 `legacyConfigs`。
   - **防误报必配**：将 shadcn / 组件库及 monorepo 底层原语目录加入 ESLint `ignores`（如 `ignores: ['**/components/base/**', '**/components/ui/**', '**/ui/src/base/**']`），并按宿主自有组件名通过 rule `options` 扩展白名单（如 `focusableComponents: [...]`、`paddedComponents: { MyCard: 16 }`、`cardComponents`、`verticalFlexComponents`）；落地后执行一次 `lint` 自检确认零配置报错。
   - 若项目尚未安装 ESLint，先向用户说明情况并询问：安装 ESLint 并接入 `@aidevlib/eslint-plugin-ui`，或直接采用下方运行时 `/audit` 探针验收。
  - 静态边界说明（可配合官方规则 `@aidevlib/ui/no-transition-all`）：跨区块 16px 参考线对齐属视觉排版语义，静态 AST 易误报，通过公共卡片基座配合 @aidevlib/ui/no-transition-all 与 @aidevlib/ui/no-clipped-focus-ring（R6 禁带框负 margin）协同兜底。（避免编写高误报 padding 正则；将 16px 左右参考线沉淀为公共 Card/Table 原语默认值，配合 @aidevlib/eslint-plugin-ui 的 @aidevlib/ui/no-transition-all 与 @aidevlib/ui/no-clipped-focus-ring（R6 拦截带框负 margin 撑歪参考线）兜底。）
3. **接入官方运行时探针 `@aidevlib/eslint-plugin-ui/audit`（第 3 层真实像素兜底）**：
   - 无需手抄脚本，可直接从 `@aidevlib/eslint-plugin-ui/audit` 引入 `auditPageGeometry`、`formatAuditReport`（Playwright `await page.evaluate(auditPageGeometry, { minBufferPx: 4, ignoreSelectors: [...] })`）或开发态 `installFocusClipWatcher({ minBufferPx: 4, ignoreSelectors: [...] })`（`0.1.1` 已自动跳过分隔拖拽手柄、全出血画布与折叠边缘），100% 兜底跨文件封装黑盒。

#### 附：可直接合并进 `AGENTS.md` / `CLAUDE.md` 的极简规则模板
### 16px 参考线（baseline-alignment）
- **WHEN**：同级卡片、标题栏、表单与表格。
- **MUST**：标题、正文、表单左缘与表格首列对齐同一 16px 参考线，末列右齐，底线头部上下对称。
- **NEVER**：混用 12/20/24px 左内边距致内容错位。
```
