# 横向滚动表格固定列阴影与层级防穿透规范

- ID: `sticky-column-shadow`
- 类型: 通用前端工程规范（建议全量接入）
- 简称: 表格固定列阴影
- 官网对照页: https://aidevlib.com/specs#sticky-column-shadow

## 规范摘要
横向滚动表格启用 position: sticky 首列/操作列时，必须配不透明实底色、同步行悬停底色、四档 z-index 分层（普通格 0 < 固定列 10 < 吸顶表头 20 < 交叉角 30），并仅在对应方向存在可滚余量时通过 12px 伪元素渐变投射边缘阴影（停靠起点/终点时阴影 opacity: 0 完全消隐）。

## 正反方案对比
- **遵循规范**: 固定列锁定不透明实底色与悬停同步底色，严格遵循 0 / 10 / 20 / 30 四档 z-index，外侧 12px pointer-events-none 渐变阴影仅在 scrollLeft > 0 或未滚到最右端时显影。
- **常见反例**: 固定列未设实底或用半透明背景导致滚动文字从底层透出；写死重阴影即使未发生滚动也突兀挂在首列旁；表头与固定列共用同一 z-index 导致吸顶交叉角被滚动内容或操作列盖住。
- **工程原因**: B 端宽表格同时开启「吸顶表头 + 左右固定列」时，哪怕只漏掉实底色、z-index 分层或滚动态阴影判断中的任意一环，就会出现文字穿透重叠、行 hover 断层以及静止表格平白多出一道黑影的粗糙观感。

## 量化指标影响
| 维度 | 遵循规范 | 常见反例 |
| --- | --- | --- |
| 信息密度 | 0 字符穿透重叠 | 多层文字叠影不可读 |
| 视觉噪声 | 仅滚动态 12px 柔光影 | 静止态生硬黑影常驻 |
| 认知负荷 | 低（主标识与操作恒定锚定） | 高（行悬停与层级撕裂） |
| AI 生成稳定性 | 98% 分层与显隐稳定还原 | 44% 漏实底或 z-index 错乱 |

## AI 约束提示词
```text
严格执行横向滚动表格固定列阴影与层级防穿透四重约束：1. 不透明实底 + 行悬停同步：所有 sticky 固定列单元格（含表头 th 与数据格 td）必须显式声明 100% 不透明实底色（禁止 transparent 或带 alpha 半透明），且父行 :hover / group-hover 须同步切换固定列与普通列底色（含奇偶斑马纹与选中行）；2. 四档 z-index 严格分层：普通滚动单元格 z-index: 0，左右固定数据列 z-index: 10，吸顶普通表头 z-index: 20，固定列与吸顶表头交叉角（左上/右上 corner th）z-index: 30，下拉浮层/Popover 须脱离表格裁切容器（Portal）或 >= 40；3. 按滚动态显隐 12px 渐变阴影：严禁把静态 box-shadow 写死在固定列上，必须用外侧 12px 宽 pointer-events: none 渐变条（线性渐变 6%~8% 透明度至 0%）在 scrollLeft > 1 时显示左列右侧阴影、在 scrollLeft + clientWidth < scrollWidth - 1 时显示右列左侧阴影，停靠起终点时 opacity: 0 完全消隐且用 150ms opacity 过渡（禁 transition-all）；4. 容器隔离：固定列若位于横向滚动框内，外层滚动容器设 overflow-x: auto，禁止在 th/td 上写导致 sticky 失效的 overflow: hidden。
```

## 固定列四档 z-index 与滚动态阴影显隐矩阵
| 区域 / 滚动位置 | z-index 层级 | 背景色要求 | 边缘阴影状态 |
| --- | --- | --- | --- |
| 普通滚动单元格（tbody td） | z-index: 0（auto） | 透明或继承行底色（hover 同步） | 随横向滚动从左右固定列下方平滑滑过，绝不遮挡固定列文字 |
| 左右固定数据列（sticky td） | z-index: 10 | 100% 不透明实底（bg-card / 选中态实底） | 停靠最左/最右端时阴影 opacity: 0；存在可滚余量时显露 12px 渐变影 |
| 吸顶普通表头（sticky top th） | z-index: 20 | 100% 不透明表头实底（bg-muted） | 纵向滚动时压住下方普通数据列与左右固定数据列（20 > 10 > 0） |
| 交叉角表头（top + left/right th） | z-index: 30 | 100% 不透明表头实底（bg-muted） | 同时吸顶与固定两侧：全表最高层级，横向压住吸顶普通表头、纵向压住固定数据列 |

### 跨框架固定列防穿透实现要点（React / Vue / 原生 CSS）
不同 UI 框架底层 DOM 结构不同，但核心都落在「实底继承 + 滚动态边界属性 + 12px 渐变遮罩」。

| 技术方案 | 实底与 Hover 同步写法 | 滚动态边界检测 | 常见失效原因 |
| --- | --- | --- | --- |
| Tailwind / shadcn Table | td/th 写 bg-card + group-hover:bg-accent（头 bg-muted） | onScroll + ResizeObserver 更新 data-scroll-left/right | 父容器误加 overflow-hidden 导致 position: sticky 彻底失效 |
| TanStack Table | 按 column.getIsPinned() 动态输出 sticky + 实底 token | scrollContainerRef 计算 scrollLeft 与 maxScrollLeft（1px 容差） | 仅给表头写实底、漏给数据行写实底或选中行底色不同步 |
| Element Plus / Naive UI | 自定义行 hover 时须同步覆盖 .el-table__cell / fixed 列背景 | 复用组件内置 .is-scrolling-left / middle / right 类 | 覆写 tr:hover 背景时漏掉固定列子选择器导致行悬停断层 |
| 原生 CSS Table / Grid | table { border-collapse: separate; border-spacing: 0 } + 实底 | Scroll 容器监听 scroll（passive: true）切换 data-edge 属性 | border-collapse: collapse 下部分浏览器 sticky 边框错位消失 |

### 4 个一踩就破相的高频工程陷阱
- 1. 停靠起终点时阴影必须彻底归零（opacity: 0）：未向左滚出内容时左固定列绝不能凭空挂着阴影；滚到最右侧时右固定列阴影必须消隐，否则静止宽表看起来像有一道生硬黑条。
- 2. 必须用 border-collapse: separate（Tailwind border-separate border-spacing-0）：在 border-collapse: collapse 下，sticky 列滚动时单元格边框会脱离单元格留在原地或半截消失。
- 3. 半透明底色是固定列最大杀手：bg-card/80、rgba(..., 0.85) 或 backdrop-blur 都会让背后滚动中的长字段透出重影，sticky 格必须使用 100% 不透明实色。
- 4. 1px 浮点缩放容差：浏览器缩放 125%/150% 时 scrollLeft + clientWidth 可能与 scrollWidth 差 0.5~1px，判定边界必须使用 <= 1 与 >= maxScroll - 1 容差。

### 标准四档分层 + 滚动态渐变阴影参考实现
```tsx
/* 1. 横向滚动容器监听边界（1px 缩放容差 + ResizeObserver） */
const updateEdges = () => {
  const el = scrollRef.current
  if (!el) return
  const maxScroll = Math.max(0, el.scrollWidth - el.clientWidth)
  setCanScrollLeft(el.scrollLeft > 1)
  setCanScrollRight(maxScroll > 1 && el.scrollLeft < maxScroll - 1)
}

/* 2. 四档 z-index + 100% 不透明实底 + 行悬停同步 */
// 普通单元格：td -> bg-transparent (z-0)
// 左固定列：sticky left-0 z-10 bg-card group-hover:bg-accent
// 右固定列：sticky right-0 z-10 bg-card group-hover:bg-accent
// 吸顶表头：sticky top-0 z-20 bg-muted
// 交叉角表头：sticky top-0 left-0/right-0 z-30 bg-muted

/* 3. 外侧 12px 渐隐阴影（pointer-events-none，仅可滚方向 opacity-100） */
<span
  aria-hidden="true"
  className={cn(
    'pointer-events-none absolute top-0 -right-3 bottom-0 w-3 transition-opacity duration-150',
    'bg-gradient-to-r from-black/[0.07] to-transparent dark:from-black/35',
    canScrollLeft ? 'opacity-100' : 'opacity-0',
  )}
/>
```

### 5 个固定列必检工程细节
- **1. 12px 软渐变替代生硬 box-shadow**: 直接在 sticky 元素写 box-shadow 会向同一方向的外侧溢出并遮挡相邻边线；使用 w-3 (12px) 线性渐变条从 7% 黑（深色模式 35% 黑）淡出至 transparent，质感干净克制。
- **2. 阴影必须挂在 sticky 元素内部或紧邻外缘并加 pointer-events-none**: 确保阴影不拦截相邻单元格的点击、文本选中与悬停事件，同时随 sticky 格同步停驻在固定边缘。
- **3. 行悬停与选中态背景必须同步穿透到固定列**: 给 <tr> 加 group 类名，固定列单元格写 group-hover:bg-accent（注意不能半透明，需使用不透明实色令牌或与行同色混合值），防止鼠标移入整行时左右两列颜色断层。
- **4. 单元格内禁写裁切后代阴影的 overflow-hidden**: 固定列 <th> / <td> 需要向外投射 12px 边缘阴影条，因此 sticky 格自身不能加 overflow-hidden（若需文本省略，在内部包一层 <span> 做 truncate）。
- **5. 横向无需滚动时自动零阴影**: 当视口变宽使 scrollWidth <= clientWidth 时，ResizeObserver 触发重算将 canScrollLeft 与 canScrollRight 同时置 false，双侧阴影立即平滑归零。

### 上线前固定列验收红线
- **静态态零多余阴影红线**: 表格刚打开处于 scrollLeft === 0 时，左固定列右侧不得出现任何常驻阴影；滚至最右端时，右固定列左侧阴影 opacity 必须为 0。
- **100% 不透明实底红线**: 左右滚动经过固定列下方时，固定列背后不得隐约透出任何滚动文字或边框线；浅色与深色模式均须保持实底对比度。
- **交叉角表头最高层红线**: 纵向滚动与横向滚动同时发生时，左上/右上交叉角表头（z-30）始终压住普通吸顶表头（z-20）与固定数据列（z-10）。
- **边框不脱落红线**: 使用 border-separate border-spacing-0 配底分隔线，确认 sticky 单元格滚动时 1px 底部与侧边分隔线紧贴单元格不脱落。

## AGENTS.md 极简短规则（直接贴入项目规则文件）
```markdown
### 表格固定列阴影（sticky-column-shadow）
- **WHEN**：横向滚动表格启用 `position: sticky` 左右固定列或吸顶表头。
- **MUST**：固定列显式 100% 不透明实底 + 同步行 hover 底色；严格四档 z-index（普通 0 / 固定列 10 / 吸顶头 20 / 交叉角 30）；仅在有可滚余量时显示 12px 渐变边缘影（起终点 `opacity: 0`）。
- **NEVER**：固定列透明/半透明透字、静止态常驻静态重阴影、交叉角 z-index 与固定列同级、或用 `transition-all`。
- **LINT**：配合 `@aidevlib/eslint-plugin-ui` 规则 `manual / sticky-table-layering` 与 `@aidevlib/eslint-plugin-ui/audit` 运行时探针验收。
```

## 对话修复与三层防线沉淀指令（含硬停机闸门、@aidevlib/eslint-plugin-ui 与 /audit 探针）
```markdown
【AIDevLib 横向滚动表格固定列阴影与层级防穿透工程规范指令】（目标技术栈：自动识别项目技术栈）
以下为针对「宽数据表格（订单台账、样本检测列表、ERP 明细表）的左右固定列与吸顶表头」的「横向滚动表格固定列阴影与层级防穿透」改造参考规范。请先只读扫描项目中的宽表格与固定列实现，列出具体文件与列配置清单并经用户确认后再修改代码。

### ⛔ 硬停机闸门（必须严格遵守）
- **本轮仅允许只读扫描仓库并输出评估与提问，严禁编辑、创建或删除任何代码文件，严禁安装依赖！**
- 必须等用户明确回复确认「具体加在哪些页面/组件、启用哪些场景、哪些旧功能暂不动」后，才可进入编码实现。
- 若用户已在本条消息末尾明确列出了具体目标文件与场景，也须先简短复述确认改动范围后再动手。

### 执行前必做协议（只读调研 -> 候选清单 -> 确认后再编码）
- **Step 0 · 只读扫描宿主技术栈、现有规则/Lint 与真实候选页面**：
  1. **技术栈与规则/Lint 探测（自动识别，禁写死 React / Tailwind）**：读取 `package.json`、目录结构与公共 UI 封装，识别前端框架（React 18/19、Vue 2/3、Angular、Svelte 等）、UI 组件库（shadcn/Radix、Ant Design / Ant Design Vue、Element Plus / Element UI、Arco、Naive UI 等）、样式方案（Tailwind v3/v4、CSS Modules、SCSS/Less、UnoCSS 等）、路由/数据层（Next.js / React Router / Vue Router、TanStack Query / SWR / VueUse / Pinia 等），同时只读检查现有规则文件（`AGENTS.md` / `CLAUDE.md` / `.cursor/rules/`）与 Lint 配置（ESLint 9 `eslint.config.*` / ESLint 8 `.eslintrc.*` / Stylelint / Biome）。后续落地一律按当前项目原生等价机制实现，严禁硬套不匹配技术栈的 API 或未经同意新增依赖。
  2. **路由与候选文件定位**：重点扫描项目中列数较多、带横向滚动的表格组件（Table / TanStack Table / el-table / AntD Table / 原生 table），定位含 sticky left-0、sticky right-0、fixed="left/right" 或自定义表头吸顶的页面。在下一步提问时**必须直接列出扫描到的真实页面名、路由或文件路径供用户点选**，绝不脱离代码库空洞发问。
- **Step 1 · 输出适用性评估并向用户确认范围（确认前停止）**：
  先输出简短的「当前环境适用性评估」（指出哪些条款直接适用、哪些条款在当前业务/屏幕尺寸/组件库下过重或冲突并给出轻量降级方案），随后基于扫描结果向用户确认以下 3 项：
  1. **试点表格范围**：基于扫描到的宽表格与固定列页面（请列出具体文件与路由），本次先升级哪 1～2 张核心台账表？
  2. **固定列与交互形态**：本次是仅固定首列（主键/名称）与末列（操作栏），还是同时需要吸顶表头与行选中/斑马纹底色同步？
  3. **主题与原生组件约束**：表格是否需要兼容深色模式、以及沿用现有 Table 封装（不引入额外重表格库）？
- **停机要求**：输出上述评估、真实候选清单与确认问题后**立即停止并等待用户回复**，切勿在本轮抢跑修改任何代码。

### 一、四档 z-index 与实底防穿透铁律
1. **100% 不透明实底 + 行悬停同步**：所有 `position: sticky` 固定列单元格（`th` 与 `td`）必须设置不透明实底色（禁止 `transparent` 或半透明 alpha 底色），并通过 `tr:hover` / `group-hover` 同步整行与固定列的悬停、选中及斑马纹底色，绝不出现行悬停颜色断层。
2. **四档 `z-index` 严格分层**：普通单元格 `z-0` < 左右固定数据列 `z-10` < 吸顶普通表头 `z-20` < 左右固定列与吸顶表头交叉角 `z-30`；单元格内菜单/Popover 使用 Portal 挂载，避免被表格滚动容器裁切。
3. **表格边框模型**：使用 `border-collapse: separate; border-spacing: 0`（Tailwind `border-separate border-spacing-0`），确保 sticky 单元格分隔线随列锚定不脱落。

### 二、按滚动态显隐的 12px 边缘渐变阴影
- 严禁在固定列上写死静态常驻 `box-shadow`！
- 在横向滚动容器上监听 `scroll`（passive）与 `ResizeObserver`，采用 1px 缩放容差：`canScrollLeft = scrollLeft > 1`，`canScrollRight = maxScroll > 1 && scrollLeft < maxScroll - 1`。
- 左固定列右外缘与右固定列左外缘挂载 `w-3`（12px）`pointer-events-none` 线性渐变阴影（浅色 `7%` 黑、深色 `35%` 黑渐隐至 `transparent`），通过 `opacity-100` / `opacity-0` + `transition-opacity duration-150` 控制显隐（严禁 `transition-all`）；sticky 格自身不加 `overflow-hidden`（内部文本省略放内层 `span`）。

### 三、实机验收红线
- 初始位置 `scrollLeft === 0` 时左固定列阴影完全不可见；滚至中段两侧同时现影且底层文字 0 穿透；滚至最右端时右固定列阴影完全消隐；同时支持浅色/深色主题与 `prefers-reduced-motion`。

### Step 2 · 完成后三层防复发沉淀（AGENTS.md + @aidevlib/eslint-plugin-ui + /audit 运行时探针）
完成用户确认范围的代码修改与自检后，**主动向用户询问是否同时落盘以下长期防线**（未经确认不自动写入或安装依赖）：
1. **写入项目 `AGENTS.md` / `CLAUDE.md`（第 1 层软防线 · 仅写精简短规则）**：
   - 先读取项目现有规则文件去重合并，**绝不覆盖原有内容**；仅合并下方 3 行 `WHEN / MUST / NEVER` 精简规则（按 Step 0 探测到的实际技术栈微调术语，**严禁**把停机闸门、提问流程或科普段落写入规则文件）。
2. **接入官方零依赖 ESLint 插件 `@aidevlib/eslint-plugin-ui`（第 2 层硬防线 · React JSX & Vue SFC 通用）**：
   - 经用户确认后按项目包管理器安装（如 `pnpm add -D @aidevlib/eslint-plugin-ui`，Vue 项目另需确保具备 `vue-eslint-parser`）；兼容 ESLint 9+ Flat Config（老项目先用 `aidevlibUi.configs.legacy` 渐进迁移，新项目用 `configs.recommended` 或 `configs.strict`）与 ESLint 8 `legacyConfigs`。
   - **防误报必配**：将 shadcn / 组件库及 monorepo 底层原语目录加入 ESLint `ignores`（如 `ignores: ['**/components/base/**', '**/components/ui/**', '**/ui/src/base/**']`），并按宿主自有组件名通过 rule `options` 扩展白名单（如 `focusableComponents: [...]`、`paddedComponents: { MyCard: 16 }`、`cardComponents`、`verticalFlexComponents`）；落地后执行一次 `lint` 自检确认零配置报错。
   - 若项目尚未安装 ESLint，先向用户说明情况并询问：安装 ESLint 并接入 `@aidevlib/eslint-plugin-ui`，或直接采用下方运行时 `/audit` 探针验收。
  - 静态边界说明（可配合官方规则 `manual / sticky-table-layering`）：固定列实底颜色、z-index 四档层级与滚动余量显隐属于样式与实时滚动几何状态，建议配合 @aidevlib/ui/no-transition-all 禁止过渡全属性，并在 PR Review 中核对四档层级与边界显隐。（在业务表格容器统一封装 `useHorizontalScrollEdges`（监听 scroll + ResizeObserver），通过 `data-scroll-left` / `data-scroll-right` 属性驱动固定列 12px 渐变伪元素显隐；浅色与深色模式均使用主题令牌实底色。）
3. **接入官方运行时探针 `@aidevlib/eslint-plugin-ui/audit`（第 3 层真实像素兜底）**：
   - 无需手抄脚本，可直接从 `@aidevlib/eslint-plugin-ui/audit` 引入 `auditPageGeometry`、`formatAuditReport`（Playwright `await page.evaluate(auditPageGeometry, { minBufferPx: 4, ignoreSelectors: [...] })`）或开发态 `installFocusClipWatcher({ minBufferPx: 4, ignoreSelectors: [...] })`（`0.1.1` 已自动跳过分隔拖拽手柄、全出血画布与折叠边缘），100% 兜底跨文件封装黑盒。

#### 附：可直接合并进 `AGENTS.md` / `CLAUDE.md` 的极简规则模板
### 表格固定列阴影（sticky-column-shadow）
- **WHEN**：横向滚动表格启用 `position: sticky` 左右固定列或吸顶表头。
- **MUST**：固定列显式 100% 不透明实底 + 同步行 hover 底色；严格四档 z-index（普通 0 / 固定列 10 / 吸顶头 20 / 交叉角 30）；仅在有可滚余量时显示 12px 渐变边缘影（起终点 `opacity: 0`）。
- **NEVER**：固定列透明/半透明透字、静止态常驻静态重阴影、交叉角 z-index 与固定列同级、或用 `transition-all`。
```
