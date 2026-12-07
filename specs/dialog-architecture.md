# 弹窗（Dialog）尺寸与三段式结构规范

- ID: `dialog-architecture`
- 类型: 通用前端工程规范（建议全量接入）
- 简称: 弹窗尺寸与结构
- 官网对照页: https://aidevlib.com/specs#dialog-architecture

## 规范摘要
统一 sm / md / lg / xl 四档宽高令牌与 Header + 唯一滚动区 Body + Footer 三段式 Flex 结构（兼容 React Dialog/Modal 与 Vue el-dialog/n-modal），彻底消除外层滚动右缝、浮层截断、短表单多余滚动条与顶部聚焦环被切。

## 正反方案对比
- **遵循规范**: 仅选 size 与 height 令牌；外壳禁加 overflow: hidden，Body 为唯一 flex: 1 1 auto; min-height: 0 滚动区并留 4px 顶部聚焦缓冲，页脚不透明通栏贴底。
- **常见反例**: 业务侧手写 width: 520px; max-height: 80vh; overflow: hidden 或外层单容器 overflow-y: auto 配 sticky 页眉页脚，导致右缝错位、下拉截断与聚焦环切平。
- **工程原因**: 一旦允许业务页面自由手写弹窗宽高和外层滚动，不仅全站视觉尺度失控，还会集中诱发 4 类线上顽疾：外层滚动条槽位挤歪页脚与关闭按钮、overflow: hidden 截断内嵌下拉菜单与日期选择器、首行输入框聚焦环被顶边切平、以及短表单被迫出现多余滚动条。

## 量化指标影响
| 维度 | 遵循规范 | 常见反例 |
| --- | --- | --- |
| 信息密度 | 4 档统一令牌 | 手写宽高碎片化 |
| 视觉噪声 | 1 层唯一滚动区 | 外层滚动挤出右缝 |
| 认知负荷 | 页眉页脚与 × 静止 | 浮层与聚焦环被裁 |
| AI 生成稳定性 | 98% 跨弹窗一致 | 42% 高频复现缺陷 |

## AI 约束提示词
```text
弹窗严禁业务侧随意手写宽高与外层溢出滚动，仅选用 sm(480/560)、md(640/640)、lg(800/720)、xl(1024/800) 四档尺寸与 auto | fixed 两种高度策略；外壳（display: flex; flex-direction: column）禁加 overflow: hidden，三段式结构强制分离为 Header（flex-shrink: 0）+ 唯一滚动区 Body（flex: 1 1 auto; min-height: 0; overflow-y: auto; 顶部留 >= 4px 聚焦环缓冲）+ 不透明通栏 Footer（margin-top: auto; flex-shrink: 0; border-top）。按宿主技术栈等价落地：React（shadcn/Radix Dialog + DialogForm/DialogBody、AntD Modal styles.body）、Vue（Element Plus <el-dialog> 改造 .el-dialog/.el-dialog__body、Ant Design Vue / Naive UI <n-modal>）。
```

## 尺寸与约束令牌
| 档位 | 宽度 | 高度上限 | 适用场景 |
| --- | --- | --- | --- |
| sm | 480px | 560px | 1～3 个字段表单（含多行文本框与校验提示）、操作结果、单个选择 |
| md（默认） | 640px | 640px | 常规表单（单列约 5 个字段以内）、带勾选列表的分配/选择 |
| lg | 800px | 720px | 两列长表单、多步向导、带列表或描述的详情 |
| xl | 1024px | 800px | 表格、穿梭选择、版本对比、复杂规则配置 |

### 关键视口与边界说明
- 桌面视口（>= 640px）：宽度上限 calc(100% - 2rem)，高度上限 min(档位最大高度, 100dvh - 64px)；不硬套 0.75 高宽比，常规短表单必须完整展开不得出现滚动条。
- 窄屏视口（< 640px）：左右各留 16px（calc(100% - 2rem)），高度上限 calc(100dvh - 2rem)。
- 高度策略：默认 auto（max-height 按内容贴合）；异步列表、搜索筛选与页签切换场景改用 fixed（固定 height），彻底消除居中弹窗随列表高度反复跳动。
- 跨框架落地要点：React（shadcn/Radix 用 DialogForm + DialogBody，AntD Modal 用 styles.body 控滚动）；Vue（Element Plus <el-dialog> 将 .el-dialog 设为 flex column 且 overflow: visible，滚动严格限定在 .el-dialog__body；Naive UI <n-modal> / Ant Design Vue 同理）。

### 标准结构参考
```tsx
/* 跨框架三段式 Flex 弹窗通用结构（React / Vue / 原生 CSS 等价）
 * 外壳（Dialog / Modal / .el-dialog）:
 *   display: flex; flex-direction: column; overflow: visible; // 严禁 overflow: hidden
 *   width: min(var(--dialog-w), calc(100% - 2rem));
 *   max-height (auto) 或 height (fixed): min(var(--dialog-h), calc(100dvh - 4rem));
 *
 * 1) Header (flex-shrink: 0; padding: 16px 44px 12px 16px; border-radius: 12px 12px 0 0;)
 * 2) Body   (flex: 1 1 auto; min-height: 0; overflow-y: auto; padding: 4px 16px 16px;)
 *    -> 若被 <form> 包裹，该表单容器也必须为 display: flex; flex: 1 1 auto; min-height: 0; flex-direction: column;
 *    -> 严禁在 Body 内再套第二层 max-height + overflow-y: auto
 * 3) Footer (margin-top: auto; flex-shrink: 0; border-top: 1px solid var(--border);
 *            background: var(--dialog-footer-bg); border-radius: 0 0 12px 12px; padding: 12px 16px;)
 */

// React (shadcn/Radix) 等价示例：
// <DialogContent size="md" height="auto">
//   <DialogForm onSubmit={handleSubmit}>
//     <DialogHeader>...</DialogHeader>
//     <DialogBody>...</DialogBody>
//     <DialogFooter>...</DialogFooter>
//   </DialogForm>
// </DialogContent>
//
// Vue (Element Plus) 等价示例：
// <el-dialog v-model="open" class="app-dialog app-dialog--md" align-center>
//   <template #header>...</template>
//   <div class="app-dialog__body">...</div> <!-- 或复用 <el-scrollbar> -->
//   <template #footer>...</template>
// </el-dialog>
```

### 核心 CSS 细节
- **1. 外壳禁用 overflow: hidden，圆角下放三段**: 弹窗外壳绝不加 overflow: hidden（避免裁断内嵌下拉菜单、日期选择器等未挂载到 body 的浮层）；顶部与底部圆角分别下放给 Header、Footer 与 Body 首末段。
- **2. 用 flex: 1 1 auto; min-height: 0 替代单纯 flex: 1**: 表单包裹层与 Body 统一使用 flex: 1 1 auto; min-height: 0（Tailwind flex-auto min-h-0）：在 auto 模式下按内容自然贴合，在 fixed 模式下自动撑满剩余空间并仅在溢出时滚动。
- **3. 顶部输入聚焦环防裁切留白（>= 4px）**: Header 底距使用 12px，紧随其后的 Body 顶部留 4px（padding: 4px 16px 16px）：两者合出 16px 视觉间距的同时为首行输入框保留 >= 4px 聚焦环空间；无页眉时顶部自动恢复 16px 对称内边距。
- **4. 关闭按钮独立定位 + 不透明通栏页脚**: 关闭按钮 × 绝对定位在右上角（位于滚动区之外，对齐标题中线，Header 右侧留 44px 避让）；Footer 使用不透明底色（color-mix 或明确实色 token）与 1px 顶分隔线，零负 margin 黑魔法即可通栏贴合左右边框与底圆角。
- **5. 局部滚动区优先复用宿主悬浮滚动原语或局部 .dx-scrollbar**: 弹窗 Body 优先复用项目已有悬浮滚动容器（如 React Radix <ScrollArea>、Vue Element Plus <el-scrollbar> / Naive UI <n-scrollbar>），需原生滚动的表格/虚拟列表仅挂局部 .dx-scrollbar（Firefox 隔离在 @supports 内），严禁全局 *::-webkit-scrollbar。

### 工程护栏
- **尺寸令牌约束与代码审查拦截**: 在项目规范与 Lint 规则中禁止业务弹窗随意手写 width / height / max-height / overflow 类或内联样式，统一通过公共弹窗组件的 size 与 height 令牌选型。
- **三段式 Flex 高度传递检查**: 禁止在弹窗外壳下裸放滚动正文，也禁止用无 flex 高度传递的普通 <form> 或 <div> 直接包住页眉/正文/页脚（若表单需跨头尾提交，可用专用 Flex Form 容器或 HTML form="id" 关联按钮）。
- **桌面短表单零滚动验收红线**: 桌面 1440×900 与 1366×768 视口下，常规短表单（1～5 字段）打开后必须满足 bodyEl.scrollHeight <= bodyEl.clientHeight，绝不挤出多余滚动条。
- **长内容滚动对齐与零裁切验收红线**: 长内容溢出滚动时，Header 与 Footer 右边界必须与弹窗外框完全重合（无右侧滚动条留白缝），滚动期间页眉、页脚与 × 纹丝不动，首行输入框聚焦环四边完整无裁切。

## AGENTS.md 极简短规则（直接贴入项目规则文件）
```markdown
### 弹窗尺寸与结构（dialog-architecture）
- **WHEN**：新建或重构弹窗与公共弹窗基座。
- **MUST**：选 sm/md/lg/xl 与 auto/fixed；外壳 flex-col 禁 overflow:hidden；Header + 唯一滚 Body(min-height:0 顶留 4px) + 通栏 Footer。
- **NEVER**：手写宽高、外层滚+sticky 头尾、外壳 overflow:hidden、或双层滚。
- **LINT**：启用 `@aidevlib/eslint-plugin-ui` 规则 `@aidevlib/ui/dialog-token-only`（静态拦截弹窗/抽屉外壳（DialogContent / SheetContent / el-dialog / a-modal）手写宽高与 overflow-*（含 overflow-hidden），以及原生 <form> 直接包裹头/正/尾。）
```

## 对话修复与三层防线沉淀指令（含硬停机闸门、@aidevlib/eslint-plugin-ui 与 /audit 探针）
```markdown
【AIDevLib 弹窗（Dialog / Modal）尺寸与三段式结构工程重构指令】（目标技术栈：自动识别项目技术栈）
以下为针对「当前项目的弹窗基础组件与业务弹窗（覆盖 React / Vue / 原生封装）」的弹窗尺寸令牌与三段式 Flex 结构参考规范（解决宽高碎片化、外层滚动右缝、浮层截断、短表单多余滚条与聚焦环裁切）。请先只读扫描现有弹窗基座与候选业务弹窗，向用户确认改造粒度后再按需实施。

### ⛔ 硬停机闸门（必须严格遵守）
- **本轮仅允许只读扫描仓库并输出评估与提问，严禁编辑、创建或删除任何代码文件，严禁安装依赖！**
- 必须等用户明确回复确认「具体加在哪些页面/组件、启用哪些场景、哪些旧功能暂不动」后，才可进入编码实现。
- 若用户已在本条消息末尾明确列出了具体目标文件与场景，也须先简短复述确认改动范围后再动手。

### 执行前必做协议（只读调研 -> 候选清单 -> 确认后再编码）
- **Step 0 · 只读扫描宿主技术栈、现有规则/Lint 与真实候选页面**：
  1. **技术栈与规则/Lint 探测（自动识别，禁写死 React / Tailwind）**：读取 `package.json`、目录结构与公共 UI 封装，识别前端框架（React 18/19、Vue 2/3、Angular、Svelte 等）、UI 组件库（shadcn/Radix、Ant Design / Ant Design Vue、Element Plus / Element UI、Arco、Naive UI 等）、样式方案（Tailwind v3/v4、CSS Modules、SCSS/Less、UnoCSS 等）、路由/数据层（Next.js / React Router / Vue Router、TanStack Query / SWR / VueUse / Pinia 等），同时只读检查现有规则文件（`AGENTS.md` / `CLAUDE.md` / `.cursor/rules/`）与 Lint 配置（ESLint 9 `eslint.config.*` / ESLint 8 `.eslintrc.*` / Stylelint / Biome）。后续落地一律按当前项目原生等价机制实现，严禁硬套不匹配技术栈的 API 或未经同意新增依赖。
  2. **路由与候选文件定位**：重点扫描项目公共弹窗基础组件（如 Dialog / Modal / el-dialog / n-modal 封装）以及业务侧手写固定宽高、外层滚动 + sticky 头尾、或内嵌下拉浮层被 overflow: hidden 裁断的业务弹窗。在下一步提问时**必须直接列出扫描到的真实页面名、路由或文件路径供用户点选**，绝不脱离代码库空洞发问。
- **Step 1 · 输出适用性评估并向用户确认范围（确认前停止）**：
  先输出简短的「当前环境适用性评估」（指出哪些条款直接适用、哪些条款在当前业务/屏幕尺寸/组件库下过重或冲突并给出轻量降级方案），随后基于扫描结果向用户确认以下 3 项：
  1. **改造粒度选择**：基于扫描到的公共弹窗基座与业务弹窗（请直接列出具体文件名），本次先升级公共弹窗封装并选 1～2 个业务弹窗试点，还是仅调整指定业务弹窗？
  2. **目标弹窗形态**：试点弹窗属于常规短表单（auto 贴合、桌面零滚动条）、长内容/多字段滚动表单（三段式唯一 Body 滚动），还是含异步筛选列表的定高弹窗（fixed）？
  3. **组件库与护栏范围**：严格基于项目现有弹窗库（Radix/shadcn、AntD、Element Plus、Naive UI 等）做三段式改造，是否需同步补充 Lint 拦截规则或先仅改造组件层？
- **停机要求**：输出上述评估、真实候选清单与确认问题后**立即停止并等待用户回复**，切勿在本轮抢跑修改任何代码。

### 一、四档尺寸与高度令牌（禁止业务侧手写宽高）
- sm：宽 480px，最大高 560px，适用于 1～3 个字段表单（含多行文本框与校验提示）、操作结果、单个选择。
- md（默认）：宽 640px，最大高 640px，适用于常规表单（单列约 5 个字段以内）、带勾选列表的分配/选择。
- lg：宽 800px，最大高 720px，适用于两列长表单、多步向导、带列表或描述的详情。
- xl：宽 1024px，最大高 800px，适用于表格、穿梭选择、版本对比、复杂规则配置。
- 视口自适应：桌面（>= 640px）宽度上限 calc(100% - 2rem)，高度上限 min(档位最大高度, calc(100dvh - 4rem))；窄屏（< 640px）左右各留 16px，高度上限 calc(100dvh - 2rem)。不硬套 0.75 高宽比，常规短表单必须完整展开不得出现滚动条。
- 高度策略：默认 auto（max-height 按内容贴合）；含异步列表、搜索筛选或页签切换的弹窗使用 fixed（固定 height），避免居中弹窗上下跳动。
- 形态升级：字段 >= 10、逻辑分区 >= 3，或 lg 档下仍需大段滚动时，升级为侧滑抽屉（Sheet / Drawer）或独立表单页；简单二次确认用独立确认框（约 384px）。

### 二、三段式 Flex 严格结构与跨框架等价落地
- 核心结构：外壳（display: flex; flex-direction: column; 严禁 overflow: hidden）-> Header（flex-shrink: 0）+ 唯一滚动区 Body（flex: 1 1 auto; min-height: 0; overflow-y: auto）+ 不透明通栏 Footer（margin-top: auto; flex-shrink: 0; border-top）。
- 严禁在 Body 内部再嵌套第二层 max-height + overflow-y: auto；严禁使用外层单滚动容器 + sticky 吸附页眉页脚；若需 <form> 包裹，该表单层必须同样具备 flex: 1 1 auto; min-height: 0; flex-direction: column（或用 form="id" 关联提交按钮）。
- React 生态：shadcn/Radix 封装 DialogContent(size/height) + DialogForm + DialogBody；Ant Design Modal 禁用外层滚动并通过 styles.body / classNames 统一四档尺寸与唯一滚动区。
- Vue 生态：Element Plus <el-dialog> 统一封装尺寸 class，保持 .el-dialog 为 flex-direction: column 且 overflow: visible，滚动严格收口到 .el-dialog__body（或内嵌 <el-scrollbar>）；Ant Design Vue <a-modal>、Naive UI <n-modal>、Arco Modal 按同结构等价改造。

### 三、必须逐条落地的 5 个关键 CSS 细节
1. 外壳禁加 overflow: hidden：防止裁断内嵌下拉、日期选择器等浮层；圆角分别下放给 Header、Footer 与 Body 首末段。
2. 用 flex: 1 1 auto; min-height: 0 替代单纯 flex: 1：同时兼容 auto 模式的自然收缩与 fixed 模式的撑满内部滚动。
3. 聚焦环防裁切：Header 底距 12px，Body 顶部留 4px（padding: 4px 16px 16px），合出 16px 视觉间距且完整保护首行输入框外置聚焦环；无页眉时恢复对称 16px 上内边距。
4. 关闭按钮与不透明通栏页脚：关闭按钮 × 独立绝对定位在滚动区之外并对齐标题中线（Header 右侧留 >= 44px 避让）；Footer 使用不透明底色与 1px 顶边线通栏贴合左右边框与底圆角。
5. 滚动条策略：优先复用宿主零占位悬浮滚动容器（Radix <ScrollArea> / Element Plus <el-scrollbar> / Naive UI <n-scrollbar>），原生表格或虚拟列表按需挂局部 .dx-scrollbar（Firefox 隔离在 @supports 内），严禁全局 *::-webkit-scrollbar。

### 四、护栏与实机验收红线
- 若项目配置了 ESLint / Stylelint，建议补充弹窗手写宽高与非法嵌套结构的静态拦截规则。
- UI 验收红线：桌面（1440 / 1366×768）下常规短表单满足 Body.scrollHeight <= Body.clientHeight（零多余滚动条）；长内容溢出滚动时 Header 与 Footer 右边界与弹窗外框完全重合（无右侧留白缝），滚动时页眉、页脚与 × 静止不动，首行输入框聚焦环无裁切，内嵌浮层无截断；严禁 transition-all，完整兼容浅色/深色主题与 prefers-reduced-motion: reduce。

### Step 2 · 完成后三层防复发沉淀（AGENTS.md + @aidevlib/eslint-plugin-ui + /audit 运行时探针）
完成用户确认范围的代码修改与自检后，**主动向用户询问是否同时落盘以下长期防线**（未经确认不自动写入或安装依赖）：
1. **写入项目 `AGENTS.md` / `CLAUDE.md`（第 1 层软防线 · 仅写精简短规则）**：
   - 先读取项目现有规则文件去重合并，**绝不覆盖原有内容**；仅合并下方 3 行 `WHEN / MUST / NEVER` 精简规则（按 Step 0 探测到的实际技术栈微调术语，**严禁**把停机闸门、提问流程或科普段落写入规则文件）。
2. **接入官方零依赖 ESLint 插件 `@aidevlib/eslint-plugin-ui`（第 2 层硬防线 · React JSX & Vue SFC 通用）**：
   - 经用户确认后按项目包管理器安装（如 `pnpm add -D @aidevlib/eslint-plugin-ui`，Vue 项目另需确保具备 `vue-eslint-parser`）；兼容 ESLint 9+ Flat Config（老项目先用 `aidevlibUi.configs.legacy` 渐进迁移，新项目用 `configs.recommended` 或 `configs.strict`）与 ESLint 8 `legacyConfigs`。
   - **防误报必配**：将 shadcn / 组件库及 monorepo 底层原语目录加入 ESLint `ignores`（如 `ignores: ['**/components/base/**', '**/components/ui/**', '**/ui/src/base/**']`），并按宿主自有组件名通过 rule `options` 扩展白名单（如 `focusableComponents: [...]`、`paddedComponents: { MyCard: 16 }`、`cardComponents`、`verticalFlexComponents`）；落地后执行一次 `lint` 自检确认零配置报错。
   - 若项目尚未安装 ESLint，先向用户说明情况并询问：安装 ESLint 并接入 `@aidevlib/eslint-plugin-ui`，或直接采用下方运行时 `/audit` 探针验收。
  - 对应官方规则 `@aidevlib/ui/dialog-token-only`：静态拦截弹窗/抽屉外壳（DialogContent / SheetContent / el-dialog / a-modal）手写宽高与 overflow-*（含 overflow-hidden），以及原生 <form> 直接包裹头/正/尾。（接入要点：安装 @aidevlib/eslint-plugin-ui（>= 0.1.1）并启用 @aidevlib/ui/dialog-token-only（支持通过 shellComponents / headerComponents / bodyComponents / footerComponents 扩展宿主组件名，且将 **/components/base/**、**/components/ui/**、**/ui/src/base/** 加入 ignores），配合 @aidevlib/eslint-plugin-ui/audit 的 dialog-right-gutter 验收滚动态零右缝。）
3. **接入官方运行时探针 `@aidevlib/eslint-plugin-ui/audit`（第 3 层真实像素兜底）**：
   - 无需手抄脚本，可直接从 `@aidevlib/eslint-plugin-ui/audit` 引入 `auditPageGeometry`、`formatAuditReport`（Playwright `await page.evaluate(auditPageGeometry, { minBufferPx: 4, ignoreSelectors: [...] })`）或开发态 `installFocusClipWatcher({ minBufferPx: 4, ignoreSelectors: [...] })`（`0.1.1` 已自动跳过分隔拖拽手柄、全出血画布与折叠边缘），100% 兜底跨文件封装黑盒。

#### 附：可直接合并进 `AGENTS.md` / `CLAUDE.md` 的极简规则模板
### 弹窗尺寸与结构（dialog-architecture）
- **WHEN**：新建或重构弹窗与公共弹窗基座。
- **MUST**：选 sm/md/lg/xl 与 auto/fixed；外壳 flex-col 禁 overflow:hidden；Header + 唯一滚 Body(min-height:0 顶留 4px) + 通栏 Footer。
- **NEVER**：手写宽高、外层滚+sticky 头尾、外壳 overflow:hidden、或双层滚。
```
