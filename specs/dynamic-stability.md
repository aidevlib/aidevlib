# 动态内容区防抖动与异步反馈分层

- ID: `dynamic-stability`
- 类型: 通用前端工程规范（建议全量接入）
- 简称: 动态防抖动
- 官网对照页: https://aidevlib.com/specs#dynamic-stability

## 规范摘要
防抖动的根基是容器定高而非硬留跨分类旧数据：命中缓存或 <150ms 零延迟瞬切，同构筛选保留旧行配顶部 1.5px 流动细线，异构分类冷加载超 150ms 原地展示等高骨架行。

## 正反方案对比
- **遵循规范**: 容器定高（0px 位移）+ 150ms 防闪阈值 + 缓存 0ms 瞬切；同构筛选保留上一份响应（React TanStack Query keepPreviousData / SWR、Vue VueUse useAsyncState / Pinia 或本地缓存）配顶部 1.5px 流动细线与 65% 不透明度，异构冷加载改用 1:1 等高骨架行。
- **常见反例**: 不设固定高度，切一下清空列表塌陷成居中转圈 Spinner 导致弹窗剧烈跳动；或跨异构分类硬挂旧数据近半秒且无进度反馈，造成标题与内容错位。
- **工程原因**: 居中弹窗一旦高度反复收缩膨胀，用户视线与鼠标落点会瞬间丢失；但若一刀切把 A 分类旧数据挂在 B 分类下且不给进度信号，又会制造“点完没反应/内容错位”的割裂感。按缓存、同构与异构分层响应才能同时拿到“零跳动”与“即时因果感”。

## 量化指标影响
| 维度 | 遵循规范 | 常见反例 |
| --- | --- | --- |
| 信息密度 | 0px 高度位移 | 110px+ 剧烈跳动 |
| 视觉噪声 | 缓存 0ms 瞬切 / 1.5px 细线 | 清空塌陷或旧数据错挂 |
| 认知负荷 | 低（即时因果不错位） | 极高（视线闪断/滞后感） |
| AI 生成稳定性 | 97% 分层响应稳健 | 44% 必现闪烁或错位 |

## AI 约束提示词
```text
将「定高防抖动」与「保留旧数据」解耦：含异步切换的弹窗/面板必须固定高度（CSS 显式 height / Tailwind h-*）并在内部滚动；命中缓存或 <150ms 请求 0ms 瞬切不闪加载态；同构翻页/排序/筛选保留上一份响应（React 用 TanStack Query keepPreviousData / SWR，Vue 用 VueUse useAsyncState / Pinia 保留旧值，或原生状态保留）配顶部 1.5px 流动进度细线、opacity: 0.65 与就地「筛选中…」提示；跨异构分类冷加载超 150ms 展示与真实行高 1:1 对齐的等高骨架行并在数据到达后 140ms 微淡入；连续点击通过请求序号或 AbortController 丢弃过期响应。
```

## 异步响应四层策略矩阵（按耗时与数据同构性分层）
| 响应场景与耗时 | 推荐策略 | 容器与占位行为 | 体感目标与避坑 |
| --- | --- | --- | --- |
| 0 ~ 150ms / 命中缓存 | 0ms 瞬切 | 定高直出 | 直接渲染目标数据，不闪骨架屏、不降透明度、不拉进度条，后台静默 revalidate 刷新即可 |
| 同构筛选/翻页 (150~600ms) | 保留上一份数据 | 1.5px 细线 + 65% | 同一列表改筛选、排序或翻页时保留上一份行数据并降至 opacity: 0.65（React TanStack Query keepPreviousData / SWR；Vue VueUse useAsyncState / Pinia 缓存），同步开启顶部 1.5px 流动细线与右上角「筛选中…」提示 |
| 跨异构分类冷加载 (>150ms) | 1:1 等高骨架行 | 150ms 后显现 | 切 Tab 立即激活标签并启动 1.5px 顶部细线；若超过 150ms 仍未返回，在定高容器内切换为与真实行高严格一致的等高骨架行，数据到达 140ms 微淡入，绝不把 A 分类旧数据久挂 B 分类下 |
| 连续快速点击竞态 | AbortController | 仅认最新序号 | 每次切换递增单调请求序号或中止旧请求，严禁先触发的慢响应晚到后反向覆盖用户最新选中的 Tab |

### 关键视口与边界说明
- 定高解耦原则：防抖动的本质是容器使用固定高度（CSS 显式 height，如 height: 220px 或 min(70vh, 520px)）并在内部滚动，禁止只写 max-height 让容器随条数或加载态自由伸缩。
- 150ms 防闪阈值：首次冷加载先等待 150ms 再渲染骨架行，避免快接口刚闪出骨架 20ms 就切回真实列表造成视觉闪频；顶部 1.5px 流动细线可立即亮起给出点击确认。
- 跨框架等价落地：React 可用 TanStack Query keepPreviousData / SWR；Vue 可用 VueUse useAsyncState 或 Pinia 保留上次数据；原生/任意框架均可通过「独立保留 prevRows 状态 + 单调 requestSeq / AbortController」等价实现。

### 跨框架分层异步切换参考（定高 + 150ms 防闪 + 1.5px 细线 + 竞态保护）
```tsx
// 1. 同构筛选（保留上一份数据 + 竞态中止，按宿主技术栈选择等价写法）
// React (TanStack Query): placeholderData: keepPreviousData + queryFn({ signal })
// Vue 3 (VueUse / Pinia): useAsyncState(..., prevData, { resetOnExecute: false }) + AbortController
// 通用模式（任意框架）:
let reqSeq = 0
async function loadFilteredList(filter: string, signal: AbortSignal) {
  const seq = ++reqSeq
  setFetching(true) // 不清空 prevRows，仅顶部启动 1.5px 流动细线 + opacity: 0.65
  const nextRows = await fetchApprovals(filter, { signal })
  if (seq !== reqSeq) return // 丢弃过期慢响应
  setRows(nextRows)
  setFetching(false)
}

// 2. 跨异构分类冷加载（命中缓存 0ms 瞬切；未命中等待 150ms 防闪阈值再显等高骨架）
// timer = setTimeout(() => setShowSkeleton(true), 150)

// 3. 跨框架通用定高容器结构（CSS / Tailwind / Vue Template 均适用）
// container: position: relative; height: 220px; overflow-y: auto;
// top-line:  position: absolute; top: 0; inset-inline: 0; height: 1.5px; (纯 transform 流动动画)
```

### 核心 CSS 细节
- **1. 显式固定高度与内部滚动彻底锁死外框坐标**: 无论当前展示 2 条、4 条还是 3 行骨架，列表区高度始终锁死（如 height: 220px），底部操作栏 Y 坐标位移恒为 0px，视线和鼠标落点绝不丢失。
- **2. 顶部 1.5px GPU 流动进度细线即时响应点击**: 仅动画 transform: translateX(...) scaleX(...)（.dx-indeterminate-bar），贴在 Header 底部分隔线上，0ms 给出“系统已收到切换指令”的精密反馈，不占额外高度。
- **3. 1:1 等高骨架行与真实行高度严格对齐**: 异构冷加载超过 150ms 时，骨架行采用与真实行完全一致的内边距（如 12px 16px）与两行文本高度，配合温和底色块，替换真实数据时几乎零视觉跳跃。
- **4. 数据落位 140ms 微淡入，拒绝生硬硬切**: 冷加载结果到达时只做 140ms opacity 0 -> 1 轻柔淡入（不做垂直位移），缓存命中则直接 0ms 呈现，让“再次点回”像本地原生应用一样干脆。
- **5. 严格遵守 prefers-reduced-motion 降级**: 系统开启减弱动效时，顶部流动细线停止横向流动改为静态淡细线，140ms 淡入收敛至 0ms，既不致晕又保持清晰状态可见。

### 工程护栏
- **零位移验收红线（bottomBarYDelta === 0px）**: 在任意 Tab 切换、筛选加载与冷加载骨架阶段，弹窗底部操作栏的 getBoundingClientRect().top 必须全程保持 0px 位移，严禁使用仅 max-height 的弹性高度。
- **缓存 0ms 瞬切与 150ms 防闪阈值验收**: 已访问过的分类再次切换时不得出现骨架屏、降透明度或延迟；未缓存快接口（<150ms）也不得闪现骨架屏。
- **严禁跨异构分类久挂旧数据无提示**: 切向异构新 Tab 后若等待超 150ms，必须切换为等高骨架行并配合顶部 1.5px 细线，禁止把旧分类列表留在新分类标题下方近半秒且无任何进度信号。
- **连续点击竞态安全（AbortController / 单调序号）**: 100ms 内连续点击 A -> B -> C 时，旧请求必须被中止或按序号丢弃，最终展示的数据必须与当前激活 Tab 100% 一致。

## AGENTS.md 极简短规则（直接贴入项目规则文件）
```markdown
### 动态防抖动（dynamic-stability）
- **WHEN**：含异步切换、筛选或分页的弹窗与列表。
- **MUST**：定高内滚；<150ms/缓存 0ms 瞬切；同构保旧行+1.5px 细线+65% 透明；异构 >150ms 等高骨架；防竞态。
- **NEVER**：仅设 max-height 跳动、清空换 Spinner、或跨类久挂旧数据。
- **LINT**：配合 `@aidevlib/eslint-plugin-ui` 规则 `@aidevlib/ui/no-transition-all` 与 `@aidevlib/eslint-plugin-ui/audit` 运行时探针验收。
```

## 对话修复与三层防线沉淀指令（含硬停机闸门、@aidevlib/eslint-plugin-ui 与 /audit 探针）
```markdown
【AIDevLib 动态内容区防抖动与异步反馈分层工程指令】（目标技术栈：自动识别项目技术栈）
以下为针对「含 Tab 切换、筛选或异步列表的弹窗与工作区面板」的异步切换与列表加载参考规范（将「容器定高防抖动」与「是否保留旧数据」解耦，按缓存、同构、异构与竞态四层响应）。请先执行只读调研与确认协议，待用户选定试点页面与场景后再动手实施。

### ⛔ 硬停机闸门（必须严格遵守）
- **本轮仅允许只读扫描仓库并输出评估与提问，严禁编辑、创建或删除任何代码文件，严禁安装依赖！**
- 必须等用户明确回复确认「具体加在哪些页面/组件、启用哪些场景、哪些旧功能暂不动」后，才可进入编码实现。
- 若用户已在本条消息末尾明确列出了具体目标文件与场景，也须先简短复述确认改动范围后再动手。

### 执行前必做协议（只读调研 -> 候选清单 -> 确认后再编码）
- **Step 0 · 只读扫描宿主技术栈、现有规则/Lint 与真实候选页面**：
  1. **技术栈与规则/Lint 探测（自动识别，禁写死 React / Tailwind）**：读取 `package.json`、目录结构与公共 UI 封装，识别前端框架（React 18/19、Vue 2/3、Angular、Svelte 等）、UI 组件库（shadcn/Radix、Ant Design / Ant Design Vue、Element Plus / Element UI、Arco、Naive UI 等）、样式方案（Tailwind v3/v4、CSS Modules、SCSS/Less、UnoCSS 等）、路由/数据层（Next.js / React Router / Vue Router、TanStack Query / SWR / VueUse / Pinia 等），同时只读检查现有规则文件（`AGENTS.md` / `CLAUDE.md` / `.cursor/rules/`）与 Lint 配置（ESLint 9 `eslint.config.*` / ESLint 8 `.eslintrc.*` / Stylelint / Biome）。后续落地一律按当前项目原生等价机制实现，严禁硬套不匹配技术栈的 API 或未经同意新增依赖。
  2. **路由与候选文件定位**：重点扫描含 Tab 切换、筛选搜索、分页或异步数据拉取的弹窗、抽屉与工作区列表页，定位切页清空列表换居中 Spinner、仅设 max-height 导致外框跳动及未处理请求竞态的组件。在下一步提问时**必须直接列出扫描到的真实页面名、路由或文件路径供用户点选**，绝不脱离代码库空洞发问。
- **Step 1 · 输出适用性评估并向用户确认范围（确认前停止）**：
  先输出简短的「当前环境适用性评估」（指出哪些条款直接适用、哪些条款在当前业务/屏幕尺寸/组件库下过重或冲突并给出轻量降级方案），随后基于扫描结果向用户确认以下 3 项：
  1. **试点弹窗或列表**：基于扫描到的异步切换候选页（请直接列出具体文件名与路由），本次先改造哪 1～2 个跳动最明显的弹窗或列表？
  2. **数据同构与切换场景**：目标页面属于同一列表的筛选/排序/翻页（同构保留旧数据 + 1.5px 细线），还是跨异构分类 Tab 冷加载（超 150ms 切等高骨架），或两者兼有？
  3. **数据层与高度策略**：基于项目现有请求/状态库（如 TanStack Query / SWR / VueUse / Pinia / 本地状态）落实旧数据保留与竞态取消，是否同步把弹窗/面板切换为固定高度？
- **停机要求**：输出上述评估、真实候选清单与确认问题后**立即停止并等待用户回复**，切勿在本轮抢跑修改任何代码。

### 一、容器定高基线（跨框架必选）
- 含异步列表、Tab 切换或筛选结果的弹窗/面板必须设置显式固定高度（如 CSS height: min(70vh, 520px) / 列表区 height: 220px，或弹窗固定高度模式）并在内部滚动，严禁仅设 max-height 导致加载或切换条数时外框上下跳动。
- 顶部进度反馈采用贴合 Header 底线的 1.5px 纯合成层流动细线（仅动画 transform: translateX + scaleX，兼容 prefers-reduced-motion: reduce），绝不挤占正文高度，也绝不把列表清空换成居中转圈 Spinner。

### 二、四层异步反馈策略（按宿主技术栈原生等价落地）
1. 命中缓存或 < 150ms 快响应：直接 0ms 瞬切目标内容，不闪骨架屏、不降透明度、不闪进度条（如需更新可在后台静默 revalidate）。
2. 同构数据翻页 / 排序 / 筛选（150ms ~ 600ms，如同一审批列表切「全部 / 待我审批 / 已通过」）：保留上一份行数据并将列表微降至 opacity: 0.65（React 可用 TanStack Query keepPreviousData / SWR；Vue 可用 VueUse useAsyncState resetOnExecute: false 或 Pinia 保留旧值；原生状态保留 prevRows），同时立即启动顶部 1.5px 流动细线并在右上角展示「筛选中…」就地提示。
3. 跨异构分类首次冷加载（> 150ms，如从「表单模板」切到「单据模板」）：点击瞬间立即切换激活 Tab 并亮起顶部 1.5px 流动细线；延迟 150ms 防闪阈值后，在定高容器内原地展示与真实行高 1:1 对齐的同结构等高骨架行（严禁把旧分类内容长时间滞留在新分类标题下），数据到达后以 140ms 微淡入落位并写入缓存供下次 0ms 瞬切。
4. 连续快速点击竞态治理：所有异步切换必须绑定 AbortController 或单调递增请求序号，丢弃过期慢响应，严禁旧响应覆盖最新选中的 Tab。

### 三、实机验收红线
- 任意切换与加载期间，底部操作栏 Y 坐标位移严格为 0px。
- 切回已缓存 Tab 必须 0ms 瞬切零闪烁；100ms 内连续快切多个 Tab 最终视图必须严格匹配最后一次点击。
- 严禁使用 transition-all 或 transition: all；完整兼容浅色/深色主题与 prefers-reduced-motion: reduce。

### Step 2 · 完成后三层防复发沉淀（AGENTS.md + @aidevlib/eslint-plugin-ui + /audit 运行时探针）
完成用户确认范围的代码修改与自检后，**主动向用户询问是否同时落盘以下长期防线**（未经确认不自动写入或安装依赖）：
1. **写入项目 `AGENTS.md` / `CLAUDE.md`（第 1 层软防线 · 仅写精简短规则）**：
   - 先读取项目现有规则文件去重合并，**绝不覆盖原有内容**；仅合并下方 3 行 `WHEN / MUST / NEVER` 精简规则（按 Step 0 探测到的实际技术栈微调术语，**严禁**把停机闸门、提问流程或科普段落写入规则文件）。
2. **接入官方零依赖 ESLint 插件 `@aidevlib/eslint-plugin-ui`（第 2 层硬防线 · React JSX & Vue SFC 通用）**：
   - 经用户确认后按项目包管理器安装（如 `pnpm add -D @aidevlib/eslint-plugin-ui`，Vue 项目另需确保具备 `vue-eslint-parser`）；兼容 ESLint 9+ Flat Config（老项目先用 `aidevlibUi.configs.legacy` 渐进迁移，新项目用 `configs.recommended` 或 `configs.strict`）与 ESLint 8 `legacyConfigs`。
   - **防误报必配**：将 shadcn / 组件库及 monorepo 底层原语目录加入 ESLint `ignores`（如 `ignores: ['**/components/base/**', '**/components/ui/**', '**/ui/src/base/**']`），并按宿主自有组件名通过 rule `options` 扩展白名单（如 `focusableComponents: [...]`、`paddedComponents: { MyCard: 16 }`、`cardComponents`、`verticalFlexComponents`）；落地后执行一次 `lint` 自检确认零配置报错。
   - 若项目尚未安装 ESLint，先向用户说明情况并询问：安装 ESLint 并接入 `@aidevlib/eslint-plugin-ui`，或直接采用下方运行时 `/audit` 探针验收。
  - 静态边界说明（可配合官方规则 `@aidevlib/ui/no-transition-all`）：缓存分层、150ms 防闪与竞态覆盖属运行时语义，静态启用 @aidevlib/eslint-plugin-ui 的通用硬红线 @aidevlib/ui/no-transition-all，不写高误报猜测规则。（在 @aidevlib/eslint-plugin-ui 中启用 @aidevlib/ui/no-transition-all（拦截 transition-all / transition: all）；0px 位移与竞态安全通过代码走查、实机交互验收与 @aidevlib/eslint-plugin-ui/audit 保障。）
3. **接入官方运行时探针 `@aidevlib/eslint-plugin-ui/audit`（第 3 层真实像素兜底）**：
   - 无需手抄脚本，可直接从 `@aidevlib/eslint-plugin-ui/audit` 引入 `auditPageGeometry`、`formatAuditReport`（Playwright `await page.evaluate(auditPageGeometry, { minBufferPx: 4, ignoreSelectors: [...] })`）或开发态 `installFocusClipWatcher({ minBufferPx: 4, ignoreSelectors: [...] })`（`0.1.1` 已自动跳过分隔拖拽手柄、全出血画布与折叠边缘），100% 兜底跨文件封装黑盒。

#### 附：可直接合并进 `AGENTS.md` / `CLAUDE.md` 的极简规则模板
### 动态防抖动（dynamic-stability）
- **WHEN**：含异步切换、筛选或分页的弹窗与列表。
- **MUST**：定高内滚；<150ms/缓存 0ms 瞬切；同构保旧行+1.5px 细线+65% 透明；异构 >150ms 等高骨架；防竞态。
- **NEVER**：仅设 max-height 跳动、清空换 Spinner、或跨类久挂旧数据。
```
