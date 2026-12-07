# 封装容器隐式纵向 Flex 防轴反转（Explicit Row Override）

- ID: `flex-col-axis-inversion`
- 类型: 通用前端工程规范（建议全量接入）
- 简称: 隐式纵向 Flex 防轴反转
- 官网对照页: https://aidevlib.com/specs#flex-col-axis-inversion

## 规范摘要
在默认内置 flex-direction: column 的二次封装卡片/面板容器（如各类 Card、InsetPanel、el-card/a-card 自定义壳或含 flex-col 的通用块）上排布横向工具条时，仅写 display: flex（或裸 flex）无法清除原有纵向主轴，导致主轴仍纵向、justify-content: space-between 失效且 align-items: center 翻转为水平居中。

## 正反方案对比
- **遵循规范**: 调用层显式声明 flex-direction: row（Tailwind 写 flex-row / direction="row"；CSS Modules/SCSS 显式写 flex-direction: row；或内嵌独立横向子容器）；组件设计层优先提供 direction?: "col" | "row" 属性消除隐式方向污染。
- **常见反例**: 沿用原生 <div> 惯性，在自带 flex-direction: column 的封装容器上只写 display: flex + align-items: center + justify-content: space-between（或裸 flex items-center justify-between），导致左右横向工具条崩塌成「上下两行 + 悬空水平居中」，连分隔竖线 | 都掉到第二行左侧。
- **工程原因**: 这是 React / Vue + Tailwind / CSS Modules / UI 库项目中极易让人类前端与 AI 同时踩坑的“静默排版陷阱”：原生 <div> 写 display: flex 默认是横向（row），但多数二次封装卡片与面板原语为默认纵向堆叠内部区块，写死了 flex-direction: column（或 Tailwind flex-col）。在 Tailwind 中，tailwind-merge 按属性组去重，display 组的 flex 永远不会覆盖 flex-direction 组的 flex-col；在 CSS Modules / Scoped CSS 中，只覆写 display: flex 同样不会重置已声明的 flex-direction: column。主轴与交叉轴瞬间互换 90° 后，justify-between 落到纵向失效，items-center 翻转为“水平居中”，把上下两行吸到容器正中央。

## 量化指标影响
| 维度 | 遵循规范 | 常见反例 |
| --- | --- | --- |
| 信息密度 | 单行两端对齐（0 悬空行） | 2 行纵向堆叠 + 悬空居中 |
| 视觉噪声 | 显式 row 精确归位主轴 | 隐式 column 残留 + | 掉行 |
| 认知负荷 | 低（左右分区一眼扫清） | 高（工具条断裂错位） |
| AI 生成稳定性 | 99% 显式方向零翻车 | 38% 必犯原生 div 惯性 |

## AI 约束提示词
```text
严格执行封装容器隐式纵向 Flex 防轴反转双层铁律（适用于 Tailwind、CSS Modules/SCSS 及 React/Vue UI 库卡片容器）：1. 底层原理：对默认内置 flex-direction: column（如 Tailwind flex-col）的卡片/面板容器，仅写 display: flex 或裸 flex 不会覆盖 flex-direction（tailwind-merge 中 flex 属 display 组、flex-col 属 flex-direction 组互不冲突；原生 CSS 中 display 与 flex-direction 亦彼此独立），导致主轴/交叉轴 90° 互换、justify-between 失效且 align-items: center 翻转为水平居中；2. 调用层铁律：横向排布必须显式声明 flex-direction: row（Tailwind 写 flex-row / sm:flex-row 或传 direction="row"；CSS/Vue 组件库在子容器或明确样式中写 flex-direction: row），严禁依赖原生 <div> 默认值；3. 组件设计层铁律：通用封装容器优先暴露 direction?: "col" | "row" prop 并明示默认方向。
```

## CSS / tailwind-merge 属性组冲突矩阵（5 秒看懂为什么裸 flex 删不掉 column）
| 类名 / 样式写法 | 作用 CSS 属性组 | 最终 flex-direction | 主轴与交叉轴实际渲染行为 |
| --- | --- | --- | --- |
| 封装容器底座（默认） | display + flex-direction | column（纵向） | 卡片与面板原语内部写死 flex-direction: column（flex-col），以便常规场景纵向堆叠标题与正文；此时主轴向下（↓），交叉轴水平（↔） |
| 反例：只写 flex / display: flex | 仅覆写 display，未改 flex-direction | 仍为 column（未覆盖！） | 后置 display: flex 与 flex-direction 零冲突，column 原样存活 → 两块被迫上下堆叠，justify-content: space-between 落到纵向失效，align-items: center 翻转为水平居中 |
| 正例 ①：显式声明 row | flex-direction（同属性覆盖） | row（成功归位） | Tailwind 写 flex-row、CSS/SCSS 写 flex-direction: row → 主轴归位水平，justify-between 推向左右两端，align-items: center 回归单行垂直居中 |
| 正例 ②：组件暴露 direction="row" | 显式方向 Prop（零碰撞） | row（源头声明） | 通用浅底容器提供 direction?: "col" | "row"（Vue/React 均适用），按 prop 直接输出对应方向，免去调用方与底层隐式样式搏斗 |

### 跨框架高频默认纵向 Flex 封装容器排查清单（写横向布局前必查）
覆盖 React / Vue / 原生样式中常见默认纵向卡片与面板容器，写横向工具条前务必核实计算后的 flex-direction。

| 封装容器类型 | 常见内部默认样式 | 横向排布标准写法 | 漏写 row 典型症状 |
| --- | --- | --- | --- |
| 通用浅底区块 / 封装 Panel（如 InsetBlock） | display: flex; flex-direction: column | direction="row"（首选）或显式 flex-row | 驾驶舱快捷入口条、单据顶部提示条崩塌成上下两行悬空水平居中，右侧操作组与竖分隔线 | 掉到第二行左侧 |
| shadcn Card / 自定义 Card 组件 | flex flex-col gap-6 rounded-xl border | className="flex-row items-center justify-between" | 紧凑横向状态卡、左右图文 KPI 摘要卡无法左右排开，被强制纵堆并在 items-center 下整体水平居中 |
| Element Plus el-card / AntD Card / Naive n-card | 卡片主体常被业务封装为 flex-direction: column | 外壳保持纵向，内部使用独立 display: flex; flex-direction: row 子容器 | 在重写 body 样式或 UnoCSS/Tailwind 叠加类名时漏写 flex-row，导致工具条与标题竖直堆叠且整体居中 |
| Dialog / Drawer / Modal 外壳 | flex-direction: column（三段式） | 外壳锁定纵向三段式，仅 Header / Footer 内部显式横向 | 破坏三段式 Flex 高度传递或导致页眉标题与操作按钮错位折行，应始终保持外壳纵向并在子条显式声明横向 |

### 90° 轴反转连锁反应（为何左右工具条会变两行悬空居中且 | 掉行）
- 故障现象 1:1 复盘：本想在浅底封装容器里做「左：快捷入口 + 6 个按钮 | 右：浮坞暂存 (1) →」单行工具条，只传了 flex + items-center + justify-between，结果渲染成两行居中悬空，连竖分隔线 | 都掉到了第二行左侧。
- 根因 ① display 与 flex-direction 彼此独立：无论是 Tailwind 的 tailwind-merge（flex 属 display 组、flex-col 属 flex-direction 组互不冲突）还是 CSS Modules/SCSS，仅声明 display: flex 永远不会重置父原语自带的 flex-direction: column。
- 根因 ② 主轴 / 交叉轴 90° 互换：flex-direction: column 存活意味着主轴是垂直方向（↓）、交叉轴是水平方向（↔），原本管左右两端对齐的 justify-between 落到纵向彻底失效。
- 根因 ③ align-items: center 语义翻转：交叉轴变成水平方向后，原本为了单行“垂直居中”写的 items-center / align-items: center 立刻翻转为“水平居中”，把上下两行内容一起吸到容器正中。

### 双层防坑标准实现（组件源头 direction prop + 调用层显式 flex-direction: row）
```tsx
/* 1. 跨框架通用原则：封装卡片/面板原语暴露显式 direction prop（默认 'col'）
 * React / Vue 组件内部按 direction 输出：
 *   direction === 'row' ? 'flex-row' : 'flex-col'
 *   （CSS Modules / Scoped CSS 对应 flex-direction: row / column）
 */

/* 2. 调用层正例（Tailwind / UnoCSS）：对任意默认 flex-col 卡片显式写 flex-row */
// <Card className="flex-row flex-wrap items-center justify-between gap-3 px-4 py-2.5">...</Card>
// 响应式切换必须写明断点方向：flex-col sm:flex-row sm:items-center sm:justify-between

/* 3. 调用层正例（CSS Modules / Vue Scoped CSS / Element Plus / AntD）：
 * 方式 A：显式覆写 flex-direction: row
 *   .toolbar-card { display: flex; flex-direction: row; align-items: center; justify-content: space-between; gap: 12px; }
 * 方式 B：外壳保持默认纵向，内部放独立横向子容器（最稳妥、不耦合第三方卡片内部结构）
 *   <el-card><div class="toolbar-row">...</div></el-card>
 */

// 4. tailwind-merge (cn) 实测对比：
// ❌ Bad:  cn('flex flex-col p-4', 'flex items-center justify-between') -> flex-col 依然存活！
// ✅ Good: cn('flex flex-col p-4', 'flex flex-row items-center justify-between') -> flex-col 被精确剔除！
```

### 5 个 5 秒排障与防复发工程细节
- **1. 铭记属性边界：display: flex ≠ flex-direction: row**: 无论在 tailwind-merge（display 组 vs flex-direction 组）还是原生 CSS 级联中，只声明 display: flex 永远不会覆盖已存在的 flex-direction: column。
- **2. 见到“上下两行 + 悬空水平居中”，3 秒直查 flex-direction**: 在浏览器 DevTools 或单测中只要看到本该左右两端对齐的条突然上下叠放且整体水平居中，99% 就是封装容器的默认 column 劫持了 align-items: center，先检查 computed flex-direction 是否仍是 column。
- **3. 通用封装容器优先用 direction?: "col" | "row" 治本**: 相比要求每个调用方背诵内部默认类名或样式，在团队公共面板/卡片原语上暴露显式 direction prop（默认 "col" 保持兼容），能让 IDE 自动补全与 Code Review 一眼识别横向意图。
- **4. 响应式切换同样须显式写明断点方向**: 若移动端纵向堆叠、桌面端切为横向两端对齐，必须完整写出断点方向（如 Tailwind flex-col sm:flex-row 或媒体查询中显式 flex-direction: row），切勿漏掉方向声明。
- **5. 跨区竖分隔线 | 配合 flex-shrink: 0 与折行容错**: 右侧操作组外层应加 flex-shrink: 0 并在主轴归位 row 后保持 1px 竖分隔线垂直对齐；若极窄视口触发 flex-wrap 折行，应在窄屏隐藏竖线避免悬在行首。

### 代码审查与静态防雷红线
- **调用层禁令：零裸 flex 覆写默认纵向容器**: 凡在默认 flex-direction: column 的卡片/面板容器上做左右两端对齐或横向工具条排布，必须显式传入 direction="row"、写明 flex-row / flex-direction: row，或改用内部独立横向子容器。
- **全仓静态扫雷检查（PR 审查一键自检）**: 提测前检索公共卡片/面板组件上带 justify-between 或 space-between 的调用，逐一核对是否显式声明了横向方向（direction="row" / flex-row / flex-direction: row）。
- **组件设计层自文档化红线**: 所有默认内置 flex-direction: column 的公共容器原语，优先提供 direction?: "col" | "row" 属性（或在注释中明确提示默认纵向，横向排布须显式声明 row）。
- **实机 computedStyle 断言红线**: 横向工具条与快捷入口条在验收中应满足 getComputedStyle(el).flexDirection === "row"，且左右子块中心纵坐标差值在单行视口下接近 0px，0 悬空居中错位。

## AGENTS.md 极简短规则（直接贴入项目规则文件）
```markdown
### 隐式纵向 Flex 防轴反转（flex-col-axis-inversion）
- **WHEN**：默认 flex-direction:column 的封装容器上排横向工具条。
- **MUST**：显式声明 flex-row / direction="row" / flex-direction:row 或独立横向子容器；自研容器提供 direction prop。
- **NEVER**：裸写 display:flex / flex + justify-between 致 90° 轴反转。
- **LINT**：启用 `@aidevlib/eslint-plugin-ui` 规则 `@aidevlib/ui/explicit-row-axis`（静态精准拦截默认纵向 Flex 封装容器（默认 ['Card']，支持 verticalFlexComponents 扩展）写 justify-between/justify-around/justify-evenly 却漏写 flex-row 或 flex-col。）
```

## 对话修复与三层防线沉淀指令（含硬停机闸门、@aidevlib/eslint-plugin-ui 与 /audit 探针）
```markdown
【AIDevLib 封装容器隐式纵向 Flex 防轴反转工程规范指令】（目标技术栈：自动识别项目技术栈）
以下为针对「含默认纵向 Flex 的封装卡片/面板容器、横向工具条与快捷入口栏」的「封装容器隐式纵向 Flex 防轴反转」排查与修复参考规范。请先只读扫描公共纵向 Flex 容器与疑似轴反转调用点，列出具体文件清单并经用户确认修复粒度后再修改代码。

### ⛔ 硬停机闸门（必须严格遵守）
- **本轮仅允许只读扫描仓库并输出评估与提问，严禁编辑、创建或删除任何代码文件，严禁安装依赖！**
- 必须等用户明确回复确认「具体加在哪些页面/组件、启用哪些场景、哪些旧功能暂不动」后，才可进入编码实现。
- 若用户已在本条消息末尾明确列出了具体目标文件与场景，也须先简短复述确认改动范围后再动手。

### 执行前必做协议（只读调研 -> 候选清单 -> 确认后再编码）
- **Step 0 · 只读扫描宿主技术栈、现有规则/Lint 与真实候选页面**：
  1. **技术栈与规则/Lint 探测（自动识别，禁写死 React / Tailwind）**：读取 `package.json`、目录结构与公共 UI 封装，识别前端框架（React 18/19、Vue 2/3、Angular、Svelte 等）、UI 组件库（shadcn/Radix、Ant Design / Ant Design Vue、Element Plus / Element UI、Arco、Naive UI 等）、样式方案（Tailwind v3/v4、CSS Modules、SCSS/Less、UnoCSS 等）、路由/数据层（Next.js / React Router / Vue Router、TanStack Query / SWR / VueUse / Pinia 等），同时只读检查现有规则文件（`AGENTS.md` / `CLAUDE.md` / `.cursor/rules/`）与 Lint 配置（ESLint 9 `eslint.config.*` / ESLint 8 `.eslintrc.*` / Stylelint / Biome）。后续落地一律按当前项目原生等价机制实现，严禁硬套不匹配技术栈的 API 或未经同意新增依赖。
  2. **路由与候选文件定位**：重点扫描团队自研或二次封装的默认纵向卡片/面板原语（内置 flex-col 或 flex-direction: column），以及业务页在这些容器上使用 justify-between / space-between / items-center 排布横向工具条的调用点。在下一步提问时**必须直接列出扫描到的真实页面名、路由或文件路径供用户点选**，绝不脱离代码库空洞发问。
- **Step 1 · 输出适用性评估并向用户确认范围（确认前停止）**：
  先输出简短的「当前环境适用性评估」（指出哪些条款直接适用、哪些条款在当前业务/屏幕尺寸/组件库下过重或冲突并给出轻量降级方案），随后基于扫描结果向用户确认以下 3 项：
  1. **试点修复范围**：基于扫描到的疑似轴反转横向工具条与封装容器（请直接列出具体文件名与行号），本次先修复哪几处页面或组件？
  2. **治标还是双层治本**：仅修复业务调用层（显式补齐 flex-row / flex-direction: row 或改用内部独立横向子容器），还是同步在公共卡片/浅底容器原语上暴露 direction?: "col" | "row" 属性？
  3. **响应式与兼容边界**：目标工具条在窄屏是否需要纵向折行（如 flex-col sm:flex-row），并确认改动不影响现有纵向堆叠卡片的默认布局？
- **停机要求**：输出上述评估、真实候选清单与确认问题后**立即停止并等待用户回复**，切勿在本轮抢跑修改任何代码。

### 一、底层 CSS 与跨技术栈原理
- 多数项目二次封装的卡片与面板容器（Tailwind Card / InsetPanel、Vue/React 公共面板壳、部分 UI 库自定义 Card）默认内置了 `flex-direction: column`（Tailwind `flex-col`）。
- `display: flex` 与 `flex-direction` 彼此独立：在 Tailwind 中 `tailwind-merge` 将 `flex` 归入 `display` 组、`flex-col` 归入 `flex-direction` 组，跨组互不冲突绝不会删除 `flex-col`；在 CSS Modules / Scoped CSS 中仅写 `display: flex` 同样不会重置已声明的 `flex-direction: column`。
- 残留的 `column` 会使主轴保持纵向、交叉轴变为水平，造成 90° 轴反转：`justify-content: space-between` 失效，原本用于垂直居中的 `align-items: center` 翻转为水平居中，把左右两块强制堆成上下两行并吸到容器正中央。

### 二、双层防坑铁律（按当前项目样式方案等价落地）
1. **调用层铁律**：
   - 在任何默认 `flex-direction: column` 的封装容器上做横向工具条或左右两端对齐时，必须显式声明横向方向：Tailwind / UnoCSS 明确写出 `flex-row`（及响应式 `sm:flex-row`）或传 `direction="row"`；CSS Modules / SCSS 明确写 `flex-direction: row`；使用 Element Plus / AntD / Naive UI 等第三方卡片时，优先在卡片内使用独立横向子容器而非硬改卡片外壳。
2. **组件设计层铁律**：
   - 团队自研通用卡片/浅底面板原语优先暴露显式 `direction?: "col" | "row"` 属性（默认 `"col"` 保持兼容），并在组件注释中明示默认纵向方向。

### 三、排查与实机验收红线
- 核查目标范围内所有卡片/面板上带 `justify-between` / `space-between` 的横向工具条，确认 `getComputedStyle(el).flexDirection === "row"`，左右子块在桌面视口处于同一水平行并紧贴左右两端对齐；严禁使用 `transition-all`，完整兼容浅色与深色主题。

### Step 2 · 完成后三层防复发沉淀（AGENTS.md + @aidevlib/eslint-plugin-ui + /audit 运行时探针）
完成用户确认范围的代码修改与自检后，**主动向用户询问是否同时落盘以下长期防线**（未经确认不自动写入或安装依赖）：
1. **写入项目 `AGENTS.md` / `CLAUDE.md`（第 1 层软防线 · 仅写精简短规则）**：
   - 先读取项目现有规则文件去重合并，**绝不覆盖原有内容**；仅合并下方 3 行 `WHEN / MUST / NEVER` 精简规则（按 Step 0 探测到的实际技术栈微调术语，**严禁**把停机闸门、提问流程或科普段落写入规则文件）。
2. **接入官方零依赖 ESLint 插件 `@aidevlib/eslint-plugin-ui`（第 2 层硬防线 · React JSX & Vue SFC 通用）**：
   - 经用户确认后按项目包管理器安装（如 `pnpm add -D @aidevlib/eslint-plugin-ui`，Vue 项目另需确保具备 `vue-eslint-parser`）；兼容 ESLint 9+ Flat Config（老项目先用 `aidevlibUi.configs.legacy` 渐进迁移，新项目用 `configs.recommended` 或 `configs.strict`）与 ESLint 8 `legacyConfigs`。
   - **防误报必配**：将 shadcn / 组件库及 monorepo 底层原语目录加入 ESLint `ignores`（如 `ignores: ['**/components/base/**', '**/components/ui/**', '**/ui/src/base/**']`），并按宿主自有组件名通过 rule `options` 扩展白名单（如 `focusableComponents: [...]`、`paddedComponents: { MyCard: 16 }`、`cardComponents`、`verticalFlexComponents`）；落地后执行一次 `lint` 自检确认零配置报错。
   - 若项目尚未安装 ESLint，先向用户说明情况并询问：安装 ESLint 并接入 `@aidevlib/eslint-plugin-ui`，或直接采用下方运行时 `/audit` 探针验收。
  - 对应官方规则 `@aidevlib/ui/explicit-row-axis`：静态精准拦截默认纵向 Flex 封装容器（默认 ['Card']，支持 verticalFlexComponents 扩展）写 justify-between/justify-around/justify-evenly 却漏写 flex-row 或 flex-col。（接入要点：安装 @aidevlib/eslint-plugin-ui（>= 0.1.1）并启用 @aidevlib/ui/explicit-row-axis，通过 options.verticalFlexComponents 登记项目默认纵向卡片/面板组件名（并将 **/components/base/**、**/components/ui/**、**/ui/src/base/** 加入 ESLint ignores）。）
3. **接入官方运行时探针 `@aidevlib/eslint-plugin-ui/audit`（第 3 层真实像素兜底）**：
   - 无需手抄脚本，可直接从 `@aidevlib/eslint-plugin-ui/audit` 引入 `auditPageGeometry`、`formatAuditReport`（Playwright `await page.evaluate(auditPageGeometry, { minBufferPx: 4, ignoreSelectors: [...] })`）或开发态 `installFocusClipWatcher({ minBufferPx: 4, ignoreSelectors: [...] })`（`0.1.1` 已自动跳过分隔拖拽手柄、全出血画布与折叠边缘），100% 兜底跨文件封装黑盒。

#### 附：可直接合并进 `AGENTS.md` / `CLAUDE.md` 的极简规则模板
### 隐式纵向 Flex 防轴反转（flex-col-axis-inversion）
- **WHEN**：默认 flex-direction:column 的封装容器上排横向工具条。
- **MUST**：显式声明 flex-row / direction="row" / flex-direction:row 或独立横向子容器；自研容器提供 direction prop。
- **NEVER**：裸写 display:flex / flex + justify-between 致 90° 轴反转。
```
