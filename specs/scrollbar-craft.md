# 滚动条样式与容器边界隔离规范

- ID: `scrollbar-craft`
- 类型: 通用前端工程规范（建议全量接入）
- 简称: 滚动条与容器隔离
- 官网对照页: https://aidevlib.com/specs#scrollbar-craft

## 规范摘要
建立跨框架全悬浮 0px 占位滚动条体系：根页面按精细指针隐藏原生经典白轨并配轻量悬浮指示条（保留 100% 原生 window 滚动），弹窗与侧栏优先复用项目已有悬浮滚动容器（Radix ScrollArea / Element Plus el-scrollbar / Naive UI n-scrollbar），虚拟列表与粘性表格按需挂局部 .dx-scrollbar。

## 正反方案对比
- **遵循规范**: 根页面 @media (any-pointer: fine) 隐藏原生白轨 + 轻量 fixed 悬浮滚动条（0px 占位、900ms 自动淡出）；局部区优先用宿主组件库悬浮滚动原语（ScrollArea / el-scrollbar / n-scrollbar）；原生表与虚拟列表挂作用域 .dx-scrollbar + @supports 隔离 Firefox。
- **常见反例**: 删掉样式赌系统默认（Windows、外接鼠标 macOS 与 WebView 退回 15px 丑白轨切开顶栏），或写全局 *::-webkit-scrollbar 永久扣出 10px 右槽，或用外层 sticky 滚动切开页脚并嵌套双滚轨。
- **工程原因**: 在 Windows、外接鼠标的 macOS 以及桌面端 WebView 中，系统默认会画一条 15px 宽的白底硬边框滚动槽直接切穿吸顶导航与通栏深色块；若改写全局 *::-webkit-scrollbar 又会强行夺走 10px 布局宽度。唯有“隐藏根原生经典轨 + 挂载 0px 悬浮指示条 + 局部悬浮滚动原语或作用域 .dx-scrollbar”才能全平台实现零占位且不切通栏的现代体验。

## 量化指标影响
| 维度 | 遵循规范 | 常见反例 |
| --- | --- | --- |
| 信息密度 | 全站 0px 悬浮覆盖 | 15px 经典白轨切裂通栏 |
| 视觉噪声 | 顶栏与页脚 0px 切割缝 | 双重嵌套滚轨 + 右缝 |
| 认知负荷 | 低（滚动浮现 / 静止隐去） | 高（粗白槽视觉割裂） |
| AI 生成稳定性 | 99% Win/Mac/WebView 一致 | 36% 跨端必现占位白轨 |

## AI 约束提示词
```text
严格落地跨框架 0px 占位滚动条三层架构：1. 根页面（html/body）不赌系统默认也不以 height: 100vh; overflow: hidden 劫持原生 window 滚动，用 @media (any-pointer: fine) 隐藏根经典白轨并按需挂载轻量 fixed 悬浮滚动条（避让顶栏、rAF 更新、900ms 淡出、支持拖拽）；2. 常规局部滚动区（弹窗正文/侧栏/抽屉）优先复用宿主已有悬浮滚动组件（React Radix <ScrollArea>、Vue Element Plus <el-scrollbar> / Naive UI <n-scrollbar> / Arco Scrollbar），零占位且隔离页眉页脚；3. 虚拟列表与 sticky 表头表格仅挂局部 .dx-scrollbar（10px 透明槽 + 6px content-box 胶囊，Firefox 隔离在 @supports not selector(::-webkit-scrollbar) 内），严禁全局 *::-webkit-scrollbar 与双层嵌套滚轨；4. 分段栏/选项卡若加横向滚动保护聚焦环，必须显式声明 .no-scrollbar 并在桌面宽屏断点恢复 overflow: visible，根治 15px 幽灵横向灰滚条。
```

## 跨框架 0px 占位滚动条三层架构矩阵
| 容器层级 | 跨框架推荐方案 | 右侧占位 | 实施要点与跨端物理原理 |
| --- | --- | --- | --- |
| 1. 全局页面根滚动 (html/body) | 隐藏白轨 + 轻量悬浮条 | 0px 全端一致 | 在 @media (any-pointer: fine) 中隐藏 html 原生经典白轨（保留 100% 原生 window 滚动与触屏原生），在根布局按需挂载轻量 fixed 悬浮滚动条（避让吸顶顶栏、滚动浮现、900ms 淡出、支持拖拽与双明暗描边） |
| 2. 弹窗/侧栏/面板局部滚动 | ScrollArea / el-scrollbar / n-scrollbar | 0px 跨端悬浮 | 优先复用当前项目组件库自带悬浮滚动原语：React 用 Radix <ScrollArea>，Vue 用 Element Plus <el-scrollbar> 或 Naive UI <n-scrollbar>，无组件库时用作用域 .dx-scrollbar |
| 3. 虚拟列表 / sticky 表格 | 作用域 .dx-scrollbar | 10px 透明槽 | 仅对必须保留原生滚动容器的虚拟列表与 sticky 表头表格挂局部 .dx-scrollbar（10px 透明槽 + 6px content-box 胶囊滑块），并将 Firefox 的 scrollbar-width/color 严格隔离在 @supports not selector(::-webkit-scrollbar) 内 |
| 4. 边界隔离与单轨纪律 | 三段式唯一 Body | 0 嵌套 / 0 右缝 | 严禁用 height: 100vh; overflow: hidden 劫持整页 window 滚动；弹窗 Header / Footer 置外不滚动，严禁外层 overflow-y: auto + sticky 切开页脚与 ×；Body 内严禁再套第二层滚动容器 |
| 5. 分段栏/选项卡防幽灵滚条 | .no-scrollbar + 宽屏恢复 visible | 0 灰条 | 2~4 项分段栏/标签栏桌面端禁止套裸 overflow-x: auto（中文 inline-flex 亚像素取整差会凭空触发 15px 横向灰条）；显式定义 .no-scrollbar，并在桌面宽屏断点恢复 overflow: visible; padding: 0; margin: 0 |

### 关键视口与边界说明
- 为什么不能“删掉样式赌系统默认”：一旦连接外接鼠标、运行在 Windows/Linux 或嵌入桌面 WebView 中，浏览器会立刻渲染一条 15px 宽的经典白底带边框滚动槽，把通栏导航栏和深色区块右边缘硬生生切开。
- 为什么不能用 height: 100vh; overflow: hidden 劫持整页滚动：把整页包进自建 div 滚动容器会破坏浏览器地址栏收起、锚点定位、吸顶导航原生惯性、第三方滚动监听与打印分页；正确做法是保持 100% 原生 window 滚动，仅隐藏根经典轨并按需叠放轻量 fixed 悬浮滚动条。
- 为什么短分段栏也会冒出 15px 灰横条：给分段控件套裸 overflow-x: auto + 4px 聚焦缓冲时，中文 inline-flex 在不同 DPR 下常出现 0.5px 亚像素取整差（clientWidth = 249px vs scrollWidth = 250px）；必须显式定义 .no-scrollbar 并在桌面宽屏断点撤销多余滚动盒。

### 跨框架标准骨架（根视口隐藏白轨 + 宿主悬浮滚动容器 + 局部 .dx-scrollbar + .no-scrollbar）
```tsx
/* 1. 全局样式：精准指针设备隐藏根原生经典白轨（保留原生 window 滚动 + 触屏原生） */
@media (any-pointer: fine) {
  html { scrollbar-width: none; }
  html::-webkit-scrollbar { display: none; }
}

/* 仅给必须原生滚动的虚拟列表 / sticky 表头表格按需挂 .dx-scrollbar（绝不写全局 *） */
.dx-scrollbar::-webkit-scrollbar { width: 10px; height: 10px; }
.dx-scrollbar::-webkit-scrollbar-track,
.dx-scrollbar::-webkit-scrollbar-corner { background: transparent; }
.dx-scrollbar::-webkit-scrollbar-thumb {
  border: 2px solid transparent;
  border-radius: 9999px;
  background-color: var(--border-strong);
  background-clip: content-box;
}
@supports not selector(::-webkit-scrollbar) {
  .dx-scrollbar { scrollbar-width: thin; scrollbar-color: var(--border-strong) transparent; }
}

/* 分段栏 / 选项卡防幽灵横滚条（不依赖框架内置，显式声明） */
.no-scrollbar { scrollbar-width: none; -ms-overflow-style: none; }
.no-scrollbar::-webkit-scrollbar { display: none; }

/* 2. 局部滚动容器按宿主技术栈优先复用现有原语：
 * - React (shadcn/Radix): <ScrollArea className="min-h-0 flex-auto">...</ScrollArea>
 * - Vue (Element Plus):   <el-scrollbar class="min-h-0 flex-1">...</el-scrollbar>
 * - Vue (Naive UI):       <n-scrollbar class="min-h-0 flex-1">...</n-scrollbar>
 * - 原生 / 虚拟列表:      <div class="dx-scrollbar" style="min-height:0;flex:1;overflow:auto">...</div>
 */
```

### 核心 CSS 细节
- **1. 根文档隐藏经典白轨 + 轻量悬浮滚动指示条**: 通过 @media (any-pointer: fine) 隐藏 html 原生白轨（html.clientWidth === window.innerWidth），在顶层布局挂载避让吸顶顶栏的 fixed 悬浮滚动条，用 rAF + translate3d 同步滑块，滚动浮现、停止 900ms 自动淡出，半透明底色配 0.5px 反向微描边兼顾浅深通栏。
- **2. 常规局部滚动容器优先复用宿主零占位原语**: 放弃已废弃的 overflow: overlay；弹窗正文、侧栏与抽屉优先复用宿主组件库悬浮滚动容器（React Radix <ScrollArea>、Vue Element Plus <el-scrollbar> / Naive UI <n-scrollbar>），Windows 与 macOS 视觉一致且零占位挤压。
- **3. 虚拟列表 / sticky 表格仅挂作用域 .dx-scrollbar + @supports 隔离**: 依赖原生滚动事件的虚拟列表与 sticky 表头表格只给局部元素加 .dx-scrollbar（10px 透明槽 + 6px content-box 胶囊），Firefox 的 scrollbar-width/color 严守在 @supports not selector(::-webkit-scrollbar) 内部，绝不污染全局 * 或覆盖 Chromium。
- **4. 三段式唯一 Body 滚动 + >= 4px 聚焦环保护**: 弹窗 Header / Footer 置外杜绝外层 sticky 滚条切开页脚与挤偏 ×；正文内严禁再套第二层滚动；滚动区顶部保留 4px 缓冲（或工具栏 padding: 4px; margin: -4px）保护外置聚焦环。
- **5. 分段栏 / 选项卡 .no-scrollbar 与宽屏撤销滚动盒**: 中文 inline-flex 分段栏在裸 overflow-x: auto 下极易因亚像素取整差凭空触发 15px 经典横向灰滚条；必须显式声明 .no-scrollbar，并在桌面宽屏断点恢复 overflow: visible; padding: 0; margin: 0。

### 工程护栏
- **根视口 0px 占位与零 15px 经典白轨验收**: 在显示经典系统滚动条的桌面环境下，必须满足 document.documentElement.clientWidth === window.innerWidth，通栏顶栏与深色区块右缘无 15px 经典白轨或 10px 占位槽。
- **全局悬浮滚动条避让与交互验收**: 若项目启用了全局悬浮滚动条，滚动后应位于吸顶顶栏下方平滑浮现、静止约 900ms 自动淡出、悬停右侧热区重现、支持拖拽与点击轨道跳转，且尊重 prefers-reduced-motion。
- **局部容器分层选型与零全局覆写检查**: 全仓 CSS 严禁全局 *::-webkit-scrollbar；常规弹窗/侧栏复用宿主悬浮滚动原语（ScrollArea / el-scrollbar / n-scrollbar），原生表格/虚拟列表采用局部 .dx-scrollbar（Firefox 隔离在 @supports 内），严禁外层 sticky 滚动与双层嵌套滚轨。
- **短表单零滚条与头尾 0px 右缝验收**: 长内容滚动时 Header 与 Footer 右边界与外框差值严格为 0px；桌面常规短表单满足 scrollHeight <= clientHeight；滚动区首行输入聚焦环四边完整无裁切。
- **分段栏 / 选项卡零幽灵横向灰滚条验收**: 桌面端遍历页面所有 [role="tablist"] 父容器，必须满足 scrollHeight === clientHeight 且 scrollWidth <= clientWidth；全仓严禁出现未配 .no-scrollbar 的裸横向滚动分段栏包装器。

## AGENTS.md 极简短规则（直接贴入项目规则文件）
```markdown
### 滚动条与容器隔离（scrollbar-craft）
- **WHEN**：全局滚条、局部滚动区、粘性表格或分段栏。
- **MUST**：any-pointer:fine 隐 html 白轨保原生滚动；局部用宿主悬浮滚条；表格挂局部 .dx-scrollbar(@supports 隔 Firefox)；分段栏 .no-scrollbar。
- **NEVER**：全局 *::-webkit-scrollbar、100vh 劫持滚动、或双层滚轨。
- **LINT**：配合 `@aidevlib/eslint-plugin-ui` 规则 `@aidevlib/ui/no-clipped-focus-ring` 与 `@aidevlib/eslint-plugin-ui/audit` 运行时探针验收。
```

## 对话修复与三层防线沉淀指令（含硬停机闸门、@aidevlib/eslint-plugin-ui 与 /audit 探针）
```markdown
【AIDevLib 全悬浮 0px 占位滚动条与容器边界隔离工程重构指令】（目标技术栈：自动识别项目技术栈）
以下为针对「当前项目的全局页面滚动条、弹窗正文与侧栏/表格滚动容器」的全悬浮 0px 占位滚动条与容器边界隔离参考规范。请先只读扫描全局样式与滚动容器，输出分层适用性评估并经用户确认治理范围后再动手修改。

### ⛔ 硬停机闸门（必须严格遵守）
- **本轮仅允许只读扫描仓库并输出评估与提问，严禁编辑、创建或删除任何代码文件，严禁安装依赖！**
- 必须等用户明确回复确认「具体加在哪些页面/组件、启用哪些场景、哪些旧功能暂不动」后，才可进入编码实现。
- 若用户已在本条消息末尾明确列出了具体目标文件与场景，也须先简短复述确认改动范围后再动手。

### 执行前必做协议（只读调研 -> 候选清单 -> 确认后再编码）
- **Step 0 · 只读扫描宿主技术栈、现有规则/Lint 与真实候选页面**：
  1. **技术栈与规则/Lint 探测（自动识别，禁写死 React / Tailwind）**：读取 `package.json`、目录结构与公共 UI 封装，识别前端框架（React 18/19、Vue 2/3、Angular、Svelte 等）、UI 组件库（shadcn/Radix、Ant Design / Ant Design Vue、Element Plus / Element UI、Arco、Naive UI 等）、样式方案（Tailwind v3/v4、CSS Modules、SCSS/Less、UnoCSS 等）、路由/数据层（Next.js / React Router / Vue Router、TanStack Query / SWR / VueUse / Pinia 等），同时只读检查现有规则文件（`AGENTS.md` / `CLAUDE.md` / `.cursor/rules/`）与 Lint 配置（ESLint 9 `eslint.config.*` / ESLint 8 `.eslintrc.*` / Stylelint / Biome）。后续落地一律按当前项目原生等价机制实现，严禁硬套不匹配技术栈的 API 或未经同意新增依赖。
  2. **路由与候选文件定位**：重点扫描全局样式文件（排查全局 *::-webkit-scrollbar 与未隔离 scrollbar-width）、根布局壳、弹窗/侧栏滚动容器、虚拟列表/粘性表头表格以及分段栏外层横向滚动容器。在下一步提问时**必须直接列出扫描到的真实页面名、路由或文件路径供用户点选**，绝不脱离代码库空洞发问。
- **Step 1 · 输出适用性评估并向用户确认范围（确认前停止）**：
  先输出简短的「当前环境适用性评估」（指出哪些条款直接适用、哪些条款在当前业务/屏幕尺寸/组件库下过重或冲突并给出轻量降级方案），随后基于扫描结果向用户确认以下 3 项：
  1. **分层治理范围**：基于扫描到的全局样式与滚动容器（请直接列出具体文件名），本次优先治理全局根白轨、局部弹窗/侧栏悬浮滚动、原生表格 .dx-scrollbar，还是分段栏幽灵横滚条？
  2. **宿主组件复用方式**：局部滚动区是否直接复用项目已有悬浮滚动原语（ScrollArea / el-scrollbar / n-scrollbar），根页面是否需要挂载轻量悬浮指示条或先仅清理有害全局覆写？
  3. **跨端兼容边界**：重点验证哪些桌面环境（Windows / 外接鼠标 macOS / 桌面 WebView / Firefox），并确认移动端触屏保持原生滚动体验？
- **停机要求**：输出上述评估、真实候选清单与确认问题后**立即停止并等待用户回复**，切勿在本轮抢跑修改任何代码。

### 一、第一层：全局页面根滚动（隐藏经典白轨 + 可选 0px 悬浮指示条）
- 严禁“删掉样式赌系统默认”（Windows / 外接鼠标 / WebView 必现 15px 丑白轨切穿顶栏），也严禁用 height: 100vh; overflow: hidden 劫持整页 window 滚动。
- 在全局样式中仅对精准指针设备隐藏根原生轨（触屏手机保持原生体验）：
  @media (any-pointer: fine) { html { scrollbar-width: none; } html::-webkit-scrollbar { display: none; } }
- 按需在顶层布局挂载轻量 fixed 悬浮滚动条（避让吸顶顶栏、rAF + translate3d 零重渲染同步 window.scrollY、900ms 自动淡出、悬停/拖拽柔扩并支持指针拖拽与点击跳转、0.5px 反向微描边兼顾浅深通栏，尊重 prefers-reduced-motion）。

### 二、第二层：常规局部滚动容器（优先复用宿主悬浮滚动组件）
- 放弃已废弃的 overflow: overlay；常规弹窗正文、侧栏与抽屉优先复用当前项目已有组件库的零占位悬浮滚动容器：
  - React：Radix / shadcn <ScrollArea> 或项目现有悬浮滚条组件；
  - Vue：Element Plus <el-scrollbar>、Naive UI <n-scrollbar>、Arco Scrollbar；
  - 无组件库时使用下方局部作用域类 .dx-scrollbar。
- 三段式结构隔离：外层 flex column（弹窗外壳不加 overflow: hidden）-> Header（flex-shrink: 0）+ 唯一滚动区 Body（顶部留 >= 4px 聚焦环缓冲）+ 不透明通栏 Footer（margin-top: auto; flex-shrink: 0）；严禁外层 sticky 滚动切开页脚右缘，严禁正文内再套第二层滚动容器。

### 三、第三层：必须原生滚动的局部例外（虚拟列表 / sticky 表头表格 -> 局部 .dx-scrollbar）
- 仅给目标元素挂局部类名 .dx-scrollbar（10px 透明槽 + border: 2px solid transparent; background-clip: content-box; border-radius: 9999px 形成 6px 胶囊滑块），并将 Firefox 的 scrollbar-width: thin / scrollbar-color 严格包裹在 @supports not selector(::-webkit-scrollbar) 内，严禁污染全局 * 或 html。

### 四、分段栏/选项卡幽灵横滚条根治（防亚像素 15px 灰条）
- 在全局样式中显式声明 .no-scrollbar（scrollbar-width: none; -ms-overflow-style: none; 及 ::-webkit-scrollbar { display: none; }）。
- 排查所有包在分段栏/选项卡外层的裸 overflow-x: auto + 4px 聚焦缓冲包装器，补齐 .no-scrollbar 并在桌面宽屏断点（如 >= 640px，5 项以上宽栏用 >= 1024px）恢复 overflow: visible; padding: 0; margin: 0，彻底消除亚像素取整差触发的 15px 幽灵横滚条。

### 五、实机验收红线
- 在显示经典系统滚动条的桌面环境下，document.documentElement.clientWidth === window.innerWidth（0px 占位），通栏顶栏与深色区块右缘无 15px 经典白轨。
- 桌面端遍历所有 [role="tablist"] 父容器，必须满足 scrollHeight === clientHeight 且 scrollWidth <= clientWidth，分段栏下方零 15px 幽灵灰滚条。
- 弹窗长内容滚动时 Header/Footer 右缘 0px 缝隙且零双层嵌套滚轨；严禁 transition-all 或 transition: all，完整兼容浅色/深色主题与 prefers-reduced-motion: reduce。

### Step 2 · 完成后三层防复发沉淀（AGENTS.md + @aidevlib/eslint-plugin-ui + /audit 运行时探针）
完成用户确认范围的代码修改与自检后，**主动向用户询问是否同时落盘以下长期防线**（未经确认不自动写入或安装依赖）：
1. **写入项目 `AGENTS.md` / `CLAUDE.md`（第 1 层软防线 · 仅写精简短规则）**：
   - 先读取项目现有规则文件去重合并，**绝不覆盖原有内容**；仅合并下方 3 行 `WHEN / MUST / NEVER` 精简规则（按 Step 0 探测到的实际技术栈微调术语，**严禁**把停机闸门、提问流程或科普段落写入规则文件）。
2. **接入官方零依赖 ESLint 插件 `@aidevlib/eslint-plugin-ui`（第 2 层硬防线 · React JSX & Vue SFC 通用）**：
   - 经用户确认后按项目包管理器安装（如 `pnpm add -D @aidevlib/eslint-plugin-ui`，Vue 项目另需确保具备 `vue-eslint-parser`）；兼容 ESLint 9+ Flat Config（老项目先用 `aidevlibUi.configs.legacy` 渐进迁移，新项目用 `configs.recommended` 或 `configs.strict`）与 ESLint 8 `legacyConfigs`。
   - **防误报必配**：将 shadcn / 组件库及 monorepo 底层原语目录加入 ESLint `ignores`（如 `ignores: ['**/components/base/**', '**/components/ui/**', '**/ui/src/base/**']`），并按宿主自有组件名通过 rule `options` 扩展白名单（如 `focusableComponents: [...]`、`paddedComponents: { MyCard: 16 }`、`cardComponents`、`verticalFlexComponents`）；落地后执行一次 `lint` 自检确认零配置报错。
   - 若项目尚未安装 ESLint，先向用户说明情况并询问：安装 ESLint 并接入 `@aidevlib/eslint-plugin-ui`，或直接采用下方运行时 `/audit` 探针验收。
  - 静态边界说明（可配合官方规则 `@aidevlib/ui/no-clipped-focus-ring`）：全局 *::-webkit-scrollbar 与无 @supports 隔离的 scrollbar-width 属纯 CSS 规则，由项目 Stylelint 规则补充拦截；横向分段栏漏 .no-scrollbar 幽灵滚条复用 @aidevlib/ui/no-clipped-focus-ring（R1）与 /audit 的 nested-scroller / horizontal-overflow 探针。（在项目 Stylelint 规则中拦截全局 *::-webkit-scrollbar 与未作用域化的 ::-webkit-scrollbar；同时接入 @aidevlib/eslint-plugin-ui 启用 @aidevlib/ui/no-clipped-focus-ring（R1 拦幽灵横滚条）与 @aidevlib/eslint-plugin-ui/audit（nested-scroller / horizontal-overflow）。）
3. **接入官方运行时探针 `@aidevlib/eslint-plugin-ui/audit`（第 3 层真实像素兜底）**：
   - 无需手抄脚本，可直接从 `@aidevlib/eslint-plugin-ui/audit` 引入 `auditPageGeometry`、`formatAuditReport`（Playwright `await page.evaluate(auditPageGeometry, { minBufferPx: 4, ignoreSelectors: [...] })`）或开发态 `installFocusClipWatcher({ minBufferPx: 4, ignoreSelectors: [...] })`（`0.1.1` 已自动跳过分隔拖拽手柄、全出血画布与折叠边缘），100% 兜底跨文件封装黑盒。

#### 附：可直接合并进 `AGENTS.md` / `CLAUDE.md` 的极简规则模板
### 滚动条与容器隔离（scrollbar-craft）
- **WHEN**：全局滚条、局部滚动区、粘性表格或分段栏。
- **MUST**：any-pointer:fine 隐 html 白轨保原生滚动；局部用宿主悬浮滚条；表格挂局部 .dx-scrollbar(@supports 隔 Firefox)；分段栏 .no-scrollbar。
- **NEVER**：全局 *::-webkit-scrollbar、100vh 劫持滚动、或双层滚轨。
```
