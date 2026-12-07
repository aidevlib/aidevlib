# 侧栏与列表选中态规范

- ID: `selection-state`
- 类型: 通用前端工程规范（建议全量接入）
- 简称: 选中态规范
- 官网对照页: https://aidevlib.com/specs#selection-state

## 规范摘要
侧栏、目录树、列表选中项统一使用无边框圆角浅色填充，严禁添加左侧彩色竖条或外圈描边。

## 正反方案对比
- **遵循规范**: 采用纯净无边框圆角浅底填充配中等字重与高对比前景色（如 Tailwind rounded-md bg-accent font-medium text-foreground，或 CSS border-radius: 6px; background: var(--surface-selected); border: none），悬停使用更轻浅底。
- **常见反例**: 四角圆角选中框里硬塞一根 3px 左侧高亮竖条，再叠加外圈 border 与投影，侧栏一长满屏都是冗杂装饰线。
- **工程原因**: 侧边栏本身已有垂直分割线，再叠加左侧指示条会形成双竖线冲突与缩进错觉；纯净浅底块在浅色与深色模式下都有更柔和稳定的层级感。

## 量化指标影响
| 维度 | 遵循规范 | 常见反例 |
| --- | --- | --- |
| 信息密度 | 100% 文本左对齐 | 缩进抖动 3px |
| 视觉噪声 | 0 条冗余装饰线 | 多重竖条与外描边 |
| 认知负荷 | 低（一秒锁定焦点） | 中（边缘杂乱抢眼） |
| AI 生成稳定性 | 98% 跨主题一致 | 64% 常漏配暗色 |

## AI 约束提示词
```text
侧栏、目录树和列表行选中态统一采用纯净无边框圆角浅底填充（Tailwind 用 rounded-md bg-accent font-medium text-foreground，CSS/Vue 组件库按等价圆角浅底变量实现），悬停采用更轻浅底，严禁添加左侧彩色竖条（border-left / ::before 竖条）或外圈描边（border / ring）。
```

## AGENTS.md 极简短规则（直接贴入项目规则文件）
```markdown
### 选中态规范（selection-state）
- **WHEN**：侧栏导航、目录树或列表选中行。
- **MUST**：无边框圆角浅底填充 + 中等字重 + 高对比前景色，悬停更轻并适配双主题。
- **NEVER**：加左侧彩色竖条（border-left/::before）或外圈描边。
- **LINT**：启用 `@aidevlib/eslint-plugin-ui` 规则 `@aidevlib/ui/no-border-l-selection`（静态拦截带 aria-selected/aria-current/data-active/data-selected 的导航、目录树与列表项左侧竖条（border-l-2/border-l-[2px]/before:w-[2px]）及常态外描边 ring-1（0.1.1 自动放行 focus-visible:*、group-focus*、peer-focus* 与 has-[...focus...] 聚焦态描边）。）
```

## 对话修复与三层防线沉淀指令（含硬停机闸门、@aidevlib/eslint-plugin-ui 与 /audit 探针）
```markdown
【AIDevLib 界面设计规范指令：侧栏与列表选中态规范】（目标技术栈：自动识别项目技术栈）
以下为针对「当前页面与核心交互模块（请替换为实际模块名）」的「选中态规范」工程参考规范。请先只读调研当前仓库并给出适用性评估与具体落地候选清单，待用户确认后再动手实施：

### ⛔ 硬停机闸门（必须严格遵守）
- **本轮仅允许只读扫描仓库并输出评估与提问，严禁编辑、创建或删除任何代码文件，严禁安装依赖！**
- 必须等用户明确回复确认「具体加在哪些页面/组件、启用哪些场景、哪些旧功能暂不动」后，才可进入编码实现。
- 若用户已在本条消息末尾明确列出了具体目标文件与场景，也须先简短复述确认改动范围后再动手。

### 执行前必做协议（只读调研 -> 候选清单 -> 确认后再编码）
- **Step 0 · 只读扫描宿主技术栈、现有规则/Lint 与真实候选页面**：
  1. **技术栈与规则/Lint 探测（自动识别，禁写死 React / Tailwind）**：读取 `package.json`、目录结构与公共 UI 封装，识别前端框架（React 18/19、Vue 2/3、Angular、Svelte 等）、UI 组件库（shadcn/Radix、Ant Design / Ant Design Vue、Element Plus / Element UI、Arco、Naive UI 等）、样式方案（Tailwind v3/v4、CSS Modules、SCSS/Less、UnoCSS 等）、路由/数据层（Next.js / React Router / Vue Router、TanStack Query / SWR / VueUse / Pinia 等），同时只读检查现有规则文件（`AGENTS.md` / `CLAUDE.md` / `.cursor/rules/`）与 Lint 配置（ESLint 9 `eslint.config.*` / ESLint 8 `.eslintrc.*` / Stylelint / Biome）。后续落地一律按当前项目原生等价机制实现，严禁硬套不匹配技术栈的 API 或未经同意新增依赖。
  2. **路由与候选文件定位**：重点扫描主导航侧栏、二级目录树、列表/收件箱选中行及对应样式文件，定位带左侧竖条（border-left / ::before 指示条）或外圈描边（border / ring）的选中态实现。在下一步提问时**必须直接列出扫描到的真实页面名、路由或文件路径供用户点选**，绝不脱离代码库空洞发问。
- **Step 1 · 输出适用性评估并向用户确认范围（确认前停止）**：
  先输出简短的「当前环境适用性评估」（指出哪些条款直接适用、哪些条款在当前业务/屏幕尺寸/组件库下过重或冲突并给出轻量降级方案），随后基于扫描结果向用户确认以下 3 项：
  1. **试点组件与范围**：基于扫描到的侧栏、目录树或列表组件（请直接列出具体文件名），本次先统一哪几处选中态，哪些历史菜单暂不动？
  2. **覆盖状态与层级**：仅统一侧栏导航与目录树，还是同步覆盖主从列表选中行与下拉项，并顺带校准悬停态与键盘聚焦态？
  3. **主题与色彩变量**：纯净圆角浅底选中态应复用项目哪一组背景与前景色变量，是否需同时核对浅色与深色两套主题对比度？
- **停机要求**：输出上述评估、真实候选清单与确认问题后**立即停止并等待用户回复**，切勿在本轮抢跑修改任何代码。

### 规范细则与红线
- 规范目标与深层影响：侧栏、目录树、列表选中项统一使用无边框圆角浅色填充，严禁添加左侧彩色竖条或外圈描边。 侧边栏本身已有垂直分割线，再叠加左侧指示条会形成双竖线冲突与缩进错觉；纯净浅底块在浅色与深色模式下都有更柔和稳定的层级感。
- 推荐工程做法：采用纯净无边框圆角浅底填充配中等字重与高对比前景色（如 Tailwind rounded-md bg-accent font-medium text-foreground，或 CSS border-radius: 6px; background: var(--surface-selected); border: none），悬停使用更轻浅底。
- 必须落地的约束条款：侧栏、目录树和列表行选中态统一采用纯净无边框圆角浅底填充（Tailwind 用 rounded-md bg-accent font-medium text-foreground，CSS/Vue 组件库按等价圆角浅底变量实现），悬停采用更轻浅底，严禁添加左侧彩色竖条（border-left / ::before 竖条）或外圈描边（border / ring）。
- 严禁出现的反例：四角圆角选中框里硬塞一根 3px 左侧高亮竖条，再叠加外圈 border 与投影，侧栏一长满屏都是冗杂装饰线。
- 通用底线：严禁使用 transition-all 或 transition: all；过渡动效兼容 prefers-reduced-motion: reduce；浅色与深色主题层级对比一致。

### Step 2 · 完成后三层防复发沉淀（AGENTS.md + @aidevlib/eslint-plugin-ui + /audit 运行时探针）
完成用户确认范围的代码修改与自检后，**主动向用户询问是否同时落盘以下长期防线**（未经确认不自动写入或安装依赖）：
1. **写入项目 `AGENTS.md` / `CLAUDE.md`（第 1 层软防线 · 仅写精简短规则）**：
   - 先读取项目现有规则文件去重合并，**绝不覆盖原有内容**；仅合并下方 3 行 `WHEN / MUST / NEVER` 精简规则（按 Step 0 探测到的实际技术栈微调术语，**严禁**把停机闸门、提问流程或科普段落写入规则文件）。
2. **接入官方零依赖 ESLint 插件 `@aidevlib/eslint-plugin-ui`（第 2 层硬防线 · React JSX & Vue SFC 通用）**：
   - 经用户确认后按项目包管理器安装（如 `pnpm add -D @aidevlib/eslint-plugin-ui`，Vue 项目另需确保具备 `vue-eslint-parser`）；兼容 ESLint 9+ Flat Config（老项目先用 `aidevlibUi.configs.legacy` 渐进迁移，新项目用 `configs.recommended` 或 `configs.strict`）与 ESLint 8 `legacyConfigs`。
   - **防误报必配**：将 shadcn / 组件库及 monorepo 底层原语目录加入 ESLint `ignores`（如 `ignores: ['**/components/base/**', '**/components/ui/**', '**/ui/src/base/**']`），并按宿主自有组件名通过 rule `options` 扩展白名单（如 `focusableComponents: [...]`、`paddedComponents: { MyCard: 16 }`、`cardComponents`、`verticalFlexComponents`）；落地后执行一次 `lint` 自检确认零配置报错。
   - 若项目尚未安装 ESLint，先向用户说明情况并询问：安装 ESLint 并接入 `@aidevlib/eslint-plugin-ui`，或直接采用下方运行时 `/audit` 探针验收。
  - 对应官方规则 `@aidevlib/ui/no-border-l-selection`：静态拦截带 aria-selected/aria-current/data-active/data-selected 的导航、目录树与列表项左侧竖条（border-l-2/border-l-[2px]/before:w-[2px]）及常态外描边 ring-1（0.1.1 自动放行 focus-visible:*、group-focus*、peer-focus* 与 has-[...focus...] 聚焦态描边）。（接入要点：安装 @aidevlib/eslint-plugin-ui（>= 0.1.1）并启用 @aidevlib/ui/no-border-l-selection（支持 React JSX 与 Vue SFC，自动放行 group-focus* / peer-focus* / has-[...focus...] 组合聚焦态描边），并可配合 @aidevlib/eslint-plugin-ui/audit 的 selection-accent-bar 运行时探针复核计算样式。）
3. **接入官方运行时探针 `@aidevlib/eslint-plugin-ui/audit`（第 3 层真实像素兜底）**：
   - 无需手抄脚本，可直接从 `@aidevlib/eslint-plugin-ui/audit` 引入 `auditPageGeometry`、`formatAuditReport`（Playwright `await page.evaluate(auditPageGeometry, { minBufferPx: 4, ignoreSelectors: [...] })`）或开发态 `installFocusClipWatcher({ minBufferPx: 4, ignoreSelectors: [...] })`（`0.1.1` 已自动跳过分隔拖拽手柄、全出血画布与折叠边缘），100% 兜底跨文件封装黑盒。

#### 附：可直接合并进 `AGENTS.md` / `CLAUDE.md` 的极简规则模板
### 选中态规范（selection-state）
- **WHEN**：侧栏导航、目录树或列表选中行。
- **MUST**：无边框圆角浅底填充 + 中等字重 + 高对比前景色，悬停更轻并适配双主题。
- **NEVER**：加左侧彩色竖条（border-left/::before）或外圈描边。
```
