# 聚焦环防裁切规范（三层防护与 R1～R6）

- ID: `focus-ring-clip`
- 类型: 通用前端工程规范（建议全量接入）
- 简称: 聚焦环防裁切
- 官网对照页: https://aidevlib.com/specs#focus-ring-clip

## 规范摘要
现代输入框与按钮的 2~3px 外置聚焦环（box-shadow / outline-offset / ring）画在边框外侧，置于 overflow: hidden/auto/scroll 容器内必须按「删多余裁切 / 无框 p-1 -m-1 / 有框内留白或 focus-within 上提」三档差异化留出 >= 4px 缓冲，并以「AGENTS.md + @aidevlib/eslint-plugin-ui（R1～R6）+ @aidevlib/eslint-plugin-ui/audit 运行时探针」三层防护彻底消除裁切。

## 正反方案对比
- **遵循规范**: 按容器形态三档解法（仅 Flex 锁高度删多余 overflow-hidden 只留 min-h-0；无可见边框用 p-1 -m-1 抵消；带可见边框严禁 -m-1，改用内部留白 >= 4px 或 focus-within 上提），叠加官方 @aidevlib/eslint-plugin-ui（R1～R6）与 /audit 运行时 DOM 几何探针兜底。
- **常见反例**: 给横向工具栏加 overflow-x: auto 漏留纵轴缓冲、在 ScrollArea / el-scrollbar 黑盒内贴边放输入框、给带 1px 边框卡片乱加 -m-1 撑歪 16px 参考线、或用 focus-visible:ring-0 删掉聚焦环规避检查。
- **工程原因**: CSS 规范中只要设置 overflow-x: auto，overflow-y 会被浏览器隐式转为 auto，导致横向工具栏内的输入框聚焦环上下被切平；而给带可见边框的卡片或面板盲目套 -m-1 虽救了聚焦环，却会把外框往外撑歪 4px 破坏全站 16px 参考线；同时 1~3px 临界留白（如 p-0.5 / p-[3px]）在 125%/150% DPI 缩放下仍会裁切，分段栏裸套 overflow-x: auto 更会因中文 inline-flex 亚像素取整差凭空触发 15px 幽灵横向灰滚条。单靠口头规范或静态 AST 只能覆盖 80%～85% 的同文件问题，必须结合「AGENTS.md 软规则 + @aidevlib/eslint-plugin-ui（R1～R6）+ @aidevlib/eslint-plugin-ui/audit 运行时探针」三层纵深才能把跨文件封装黑盒全部抓现行。

## 量化指标影响
| 维度 | 遵循规范 | 常见反例 |
| --- | --- | --- |
| 信息密度 | 3 档解法 · 0px 错位 | 上下 3px 环被切 / 边框撑歪 |
| 视觉噪声 | 4 边 >= 4px · 0 幽灵滚条 | 聚焦残缺 / 15px 灰滚条 |
| 认知负荷 | 键盘焦点 100% 完整 | 键盘导航迷失焦点 |
| AI 生成稳定性 | 99% 三层纵深零漏网 | 40% 黑盒与临界值易漏 |

## AI 约束提示词
```text
对所有含可聚焦控件的 overflow: hidden/auto/scroll 容器严格执行三档差异化解法与三层防护：1. 仅 Flex 锁高度时直接删除多余 overflow-hidden、仅保留 min-h-0；2. 无可见边框裁切/滚动容器四向留 >= 4px 缓冲并负外边距抵消（padding: 4px; margin: -4px 或 Tailwind p-1 -m-1；ScrollArea / el-scrollbar 等黑盒内层补 p-1、外层配 -m-1），分段栏横向滚动须配 .no-scrollbar 并在桌面宽屏恢复 overflow: visible; padding: 0; margin: 0；3. 带可见边框的容器严禁使用 -m-1（会撑出 16px 参考线），改用内部留白 >= 4px（如 p-2）或 focus-within:ring-* 上提至外层边框盒；4. 严禁 1~3px 临界凑数（p-0.5 / p-[3px]），严禁通过 focus-visible:ring-0 / 裸 outline-none 删环规避；5. 接入官方零依赖 npm 包 @aidevlib/eslint-plugin-ui 的 @aidevlib/ui/no-clipped-focus-ring（R1～R6，老项目用 configs.legacy、新项目用 recommended/strict，将 base/ 或 components/ui/ 加入 ignores 并按 options 扩展宿主组件名）拦截 80%～85% 同文件违例，并通过 @aidevlib/eslint-plugin-ui/audit（auditPageGeometry / formatAuditReport / installFocusClipWatcher）在 Playwright 或开发态按真实像素兜底剩余跨文件黑盒。
```

## 三档容器差异化解法矩阵（严禁对带可见边框容器乱加 -m-1）
| 容器形态 | 推荐标准解法 | 缓冲与边距约束 | 适用场景与反例避坑 |
| --- | --- | --- | --- |
| 1. 仅 Flex 锁高度 | 删除多余 overflow-hidden | 仅保留 min-h-0 | 只为防止 Flex 子项撑破高度而顺手写了 overflow: hidden 时，直接移除 overflow-hidden、仅保留 min-h-0（min-height: 0），0px 排版扰动且彻底消除聚焦环裁切 |
| 2. 无可见边框裁切/滚动 | 四向 >= 4px + 负 margin 抵消 | p-1 -m-1 / px-1 -mx-1 | 无边框工具栏、筛选条、可滚区域加 padding: 4px; margin: -4px（单轴贴边可单轴抵消）；ScrollArea / el-scrollbar 黑盒给内层补 p-1、外层配 -m-1；分段栏横滚必配 .no-scrollbar 且桌面宽屏恢复 overflow: visible; padding: 0; margin: 0 |
| 3. 带可见边框裁切容器 | 内部留白 >= 4px 或 focus-within 上提 | 严禁 -m-1 / -mx-1 | 带 1px 可见边框的 Card、面板或 InputGroup 严禁写负外边距（会把边框向外撑歪 4px 破坏全站 16px 参考线），改用内部留白 >= 4px（如 p-2）或通过 focus-within:ring-* 将聚焦环上提至外层边框盒 |

### R1～R6 六大防绕过子规则（@aidevlib/ui/no-clipped-focus-ring · React / Vue 通用）
官方零运行时依赖包 @aidevlib/eslint-plugin-ui 内置，零私有业务前缀，支持通过 options 扩展宿主组件名，同步覆盖 React JSX 与 Vue SFC template。

| 子规则 | 拦截目标 | 触发条件 | 差异化修复指引 |
| --- | --- | --- | --- |
| R1 · 横向滚动与分段栏 | overflow-x-auto / scroll | 缺纵轴 >= 4px 或漏 .no-scrollbar | 设置 overflow-x: auto 会隐式把 overflow-y 变 auto；无框加 py-1 -my-1 或 p-1 -m-1，分段栏同步补 .no-scrollbar 且宽屏断点恢复 overflow: visible |
| R2 · 常规裁切与 p-0 覆写 | overflow-hidden / auto / y-auto | 四向 < 4px（含 p-0 / pt-0 覆写） | 按有无可见边框分流：无框删多余 overflow-hidden（留 min-h-0）或加 p-1 -m-1；有框改内部留白 >= 4px 或 focus-within 上提；paddedComponents 被显式 p-0 覆写时照常拦截 |
| R3 · 结构槽位断层 | TabsContent / DialogBody / SheetBody | 内部零留白裁切或漏 pt-1+ | 禁止在 DialogBody 内再套一层零内边距 overflow-hidden 废掉外层留白；TabsContent、SheetBody / DrawerBody 必须保证首行输入顶部与侧边 >= 4px 缓冲 |
| R4 · 隐形黑盒滚条组件 | ScrollArea / el-scrollbar / n-scrollbar | 合并内外留白仍 < 4px | 滚条组件内部自带 overflow: hidden/scroll；合并检查 className / viewportClassName / contentClassName，内层补 p-1（4px）并在无框外层配 -m-1 抵消位移 |
| R5 · 临界缓冲与删环规避 | p-0.5 / p-[3px] / ring-0 | 1~3px 凑数或删聚焦环 | 1~3px 在高 DPI 缩放下照样裁切，必须 >= 4px（p-1 起步）；严禁在可聚焦控件上写 focus-visible:ring-0 逃避检查（0.1.1 自动豁免由外层 focus-within:ring-* / has-[:focus] / data-slot="input-group" 或 data-focus-ring-host / data-focus-ring-delegated 托管的内层 ring-0 控件，零误报） |
| R6 · 带框容器禁负外边距 | 可见 border + -m-1 / -mx-1 / -my-1 | 有框同时出现负 margin | 带可见边框（排除 border-0 / border-none / border-transparent）的容器严禁负外边距，避免外框撑歪破坏 16px 参考线；改用内部 >= 4px 留白或 focus-within 上提 |

### 三层防护纵深体系（从 80% 静态拦截走到 100% 真实像素零漏网）
- 第 1 层 · 软规则（AGENTS.md / CLAUDE.md）：写入 3 行精简 WHEN / MUST / NEVER，让 AI 出码第一稿就按三档解法选型，避免事后返工。
- 第 2 层 · 静态 AST 硬拦截（@aidevlib/eslint-plugin-ui >= 0.1.1 · @aidevlib/ui/no-clipped-focus-ring）：覆盖 R1～R6 拦截 80%～85% 同文件裁切、临界 1~3px 留白、删环规避与有框负 margin（自动豁免外层复合聚焦托管的内层 ring-0）；将 **/components/base/**、**/components/ui/**、**/ui/src/base/** 加入 ignores，按宿主组件名通过 options 扩展。
- 第 3 层 · 浏览器运行时 DOM 几何探针（@aidevlib/eslint-plugin-ui/audit）：跨 3~5 层自定义封装或深层 CSS Module 超出静态 AST 视野，直接引入 auditPageGeometry / formatAuditReport 或开发态 installFocusClipWatcher()（支持 ignoreSelectors 并自动跳过分隔拖拽手柄、全出血画布与折叠边缘），按真实渲染像素四边间距 < 4px 100% 抓现行。
- 为什么临界 1~3px（p-0.5 / p-[3px]）依然会裁切：现代组件外置聚焦环常见 3px（或 2px 环 + 1~2px offset），在 125% / 150% DPI 缩放下亚像素向上取整，小于 4px 缓冲仍会被切掉边线。

### 开箱即用接入：@aidevlib/eslint-plugin-ui（静态 R1～R6）+ /audit（Playwright & 开发态运行时探针）
```tsx
// 1) ESLint 9+ Flat Config（eslint.config.mjs，@aidevlib/eslint-plugin-ui >= 0.1.1，零运行时依赖）
import aidevlibUi from '@aidevlib/eslint-plugin-ui'

export default [
  // 必配防误报：排除 shadcn / 组件库及 monorepo（如 packages/ui/src/base/**）底层原语目录
  { ignores: ['**/components/base/**', '**/components/ui/**', '**/ui/src/base/**'] },
  // 老项目渐进用 configs.legacy；新项目用 configs.recommended 或 configs.strict
  aidevlibUi.configs.recommended,
  {
    rules: {
      '@aidevlib/ui/no-clipped-focus-ring': ['error', {
        minBufferPx: 4,
        focusableComponents: ['AppInput', 'AppSelect'],
        paddedComponents: { MyCard: 16 },
      }],
    },
  },
]
// 0.1.1 复合聚焦托管自动豁免（零误报）：外层含 focus-within:ring-* / has-[:focus] / data-slot="input-group"
// 或显式标注 data-focus-ring-host / data-focus-ring-delegated 时，内层 ring-0 控件自动放行。

// 2) 第 3 层兜底：Playwright 真实像素验收（0.1.1 自动跳过分隔拖拽手柄、全出血画布与折叠边缘）
import { auditPageGeometry, formatAuditReport } from '@aidevlib/eslint-plugin-ui/audit'
const violations = await page.evaluate(auditPageGeometry, {
  minBufferPx: 4,
  ignoreSelectors: ['[data-custom-canvas]'],
})
expect(violations, formatAuditReport(violations)).toEqual([])

// 3) 开发态 focusin 实时告警（支持 ignoreSelectors，按 Tab 即刻暴露跨文件黑盒裁切）
import { installFocusClipWatcher } from '@aidevlib/eslint-plugin-ui/audit'
if (import.meta.env.DEV) {
  installFocusClipWatcher({ minBufferPx: 4, ignoreSelectors: ['[data-custom-canvas]'] })
}
```

### 5 个关键防绕过与工程落地细节
- **1. overflow-x: auto 会隐式把 overflow-y 转为 auto**: 按 CSS Overflow 规范，只要某轴设为 auto 或 scroll，另一轴的 visible 会自动计算为 auto；因此所有横向滚动的工具栏、筛选条与分段栏都会把上下 3px 外置聚焦环一刀切平，绝不能只关注左右边距。
- **2. 先问「为何裁切」再看「有无边框」，绝不无脑套 -m-1**: 仅用于 Flex 锁高度的 overflow-hidden 应直接删除只留 min-h-0；无可见边框容器才能使用 p-1 -m-1 零位移抵消；一旦容器自带 1px 可见边框，负外边距会直接把边框撑出 16px 左对齐参考线，必须改用内部 >= 4px 留白或 focus-within 上提。
- **3. 隐形黑盒滚条组件（ScrollArea / el-scrollbar / n-scrollbar）内外双层配合**: Radix ScrollArea 与 Element Plus el-scrollbar 的根/视口默认自带 overflow: hidden/scroll，在业务代码里看不到显式 overflow 类名；正确做法是在外层挂 -m-1、在内部内容/视口层补 p-1（4px），两层合一既保焦点又不移位。
- **4. 125% / 150% DPI 亚像素取整与 >= 4px 硬底线**: ring-[3px] 或 2px 焦点框配 1~2px offset 在 Windows 125% / 150% 缩放下会产生亚像素进位，p-0.5（2px）或 p-[3px]（3px）看似有空隙实则照样切掉外缘，因此硬底线严格定在 >= 4px（p-1 起步）。
- **5. 分段栏 .no-scrollbar 与桌面宽屏恢复 overflow: visible**: 给短分段栏套 overflow-x: auto + p-1 -m-1 保护聚焦环时，中文 inline-flex 在不同 DPR 下常因 0.5px 亚像素取整差触发 15px 幽灵横向灰滚条；必须在全局样式显式声明 .no-scrollbar 并在宽屏断点（sm:/lg:）恢复 overflow: visible; padding: 0; margin: 0。

### ESLint + 运行时 DOM 几何双护栏验收红线
- **官方插件 @aidevlib/ui/no-clipped-focus-ring（R1～R6）全绿**: 安装零运行时依赖包 @aidevlib/eslint-plugin-ui（>= 0.1.1），覆盖 React JSX 与 Vue SFC；将 **/components/base/**、**/components/ui/**、**/ui/src/base/** 加入 ignores，按宿主组件名通过 focusableComponents / paddedComponents 扩展白名单，复合聚焦托管内层 ring-0 自动豁免。
- **运行时探针 @aidevlib/eslint-plugin-ui/audit 0 违规（minBufferPx = 4）**: 在 Playwright 中运行 page.evaluate(auditPageGeometry, { minBufferPx: 4, ignoreSelectors: [...] })（或开发态开启 installFocusClipWatcher()），0.1.1 已自动跳过分隔拖拽手柄、全出血画布与折叠边缘，确认其余所有可见可聚焦控件四边严格 >= 4px。
- **带可见边框容器零负外边距破坏 16px 参考线**: 排查全仓带可见 border 的卡片、输入组与面板，严禁同时出现 -m-1 / -mx-1 / -my-1；卡片与标题/表单左缘严格维持 16px 统一对齐。
- **严禁通过 focus-visible:ring-0 或裸 outline-none 逃避检查**: Tab 键顺序遍历页面所有交互控件时，每个输入框、选择框、按钮与分段项必须呈现清晰完整的四边聚焦指示（仅由外层 focus-within:ring-* / has-[:focus] / data-slot="input-group" / data-focus-ring-host / data-focus-ring-delegated 统一托管时允许内层 ring-0）。
- **分段栏桌面宽屏零 15px 幽灵横向灰滚条**: 桌面端遍历页面所有 [role="tablist"] 父容器，严格满足 scrollHeight === clientHeight 且 scrollWidth <= clientWidth，无 15px 经典横向灰条残留。

## AGENTS.md 极简短规则（直接贴入项目规则文件）
```markdown
### 聚焦环防裁切（focus-ring-clip）
- **WHEN**：overflow:hidden/auto/scroll 或黑盒滚条内含可聚焦控件。
- **MUST**：按 3 档留 >=4px：Flex 锁高删 overflow-hidden 留 min-h-0；无框用 padding:4px;margin:-4px（分段栏配 .no-scrollbar 且宽屏 visible）；有边框改内留白 >=4px 或 focus-within 上提。
- **NEVER**：有框容器加 -m-1、用 1~3px 凑数、删聚焦环规避、或短分段栏裸套 overflow-x:auto。
- **LINT**：启用 `@aidevlib/eslint-plugin-ui` 规则 `@aidevlib/ui/no-clipped-focus-ring`（官方 @aidevlib/eslint-plugin-ui（>= 0.1.1）内置规则覆盖 R1～R6，自动豁免由外层 focus-within:ring-* / has-[:focus] / data-slot="input-group" 或 data-focus-ring-host / data-focus-ring-delegated 托管的内层 ring-0 控件；跨文件黑盒由 /audit（支持 ignoreSelectors 并自动跳过分隔拖拽手柄、全出血画布与折叠边缘）100% 兜底。）
```

## 对话修复与三层防线沉淀指令（含硬停机闸门、@aidevlib/eslint-plugin-ui 与 /audit 探针）
```markdown
【AIDevLib 聚焦环防裁切三层防护重构指令】（目标技术栈：自动识别项目技术栈）
以下为针对「含 overflow 裁切/滚动的工具栏、分段栏、弹窗/抽屉正文与自定义滚动封装」的「聚焦环防裁切三层防护（3 档差异化解法 + @aidevlib/eslint-plugin-ui R1～R6 + /audit 运行时探针）」工程参考规范。请先只读扫描目标容器与现有 Lint 体系，输出真实候选清单并待用户确认范围后再动手修改。

### ⛔ 硬停机闸门（必须严格遵守）
- **本轮仅允许只读扫描仓库并输出评估与提问，严禁编辑、创建或删除任何代码文件，严禁安装依赖！**
- 必须等用户明确回复确认「具体加在哪些页面/组件、启用哪些场景、哪些旧功能暂不动」后，才可进入编码实现。
- 若用户已在本条消息末尾明确列出了具体目标文件与场景，也须先简短复述确认改动范围后再动手。

### 执行前必做协议（只读调研 -> 候选清单 -> 确认后再编码）
- **Step 0 · 只读扫描宿主技术栈、现有规则/Lint 与真实候选页面**：
  1. **技术栈与规则/Lint 探测（自动识别，禁写死 React / Tailwind）**：读取 `package.json`、目录结构与公共 UI 封装，识别前端框架（React 18/19、Vue 2/3、Angular、Svelte 等）、UI 组件库（shadcn/Radix、Ant Design / Ant Design Vue、Element Plus / Element UI、Arco、Naive UI 等）、样式方案（Tailwind v3/v4、CSS Modules、SCSS/Less、UnoCSS 等）、路由/数据层（Next.js / React Router / Vue Router、TanStack Query / SWR / VueUse / Pinia 等），同时只读检查现有规则文件（`AGENTS.md` / `CLAUDE.md` / `.cursor/rules/`）与 Lint 配置（ESLint 9 `eslint.config.*` / ESLint 8 `.eslintrc.*` / Stylelint / Biome）。后续落地一律按当前项目原生等价机制实现，严禁硬套不匹配技术栈的 API 或未经同意新增依赖。
  2. **路由与候选文件定位**：重点扫描三类容器：① 仅为了 Flex 锁高度误加 overflow-hidden 的容器；② 无可见边框的横向工具栏、分段栏、TabsContent、DialogBody/SheetBody 及 <ScrollArea>/<el-scrollbar> 等黑盒滚动组件；③ 带可见边框的卡片/输入组（排查被乱加 -m-1 或内部留白 < 4px / p-0 覆写 / focus-visible:ring-0 删环的位置）。在下一步提问时**必须直接列出扫描到的真实页面名、路由或文件路径供用户点选**，绝不脱离代码库空洞发问。
- **Step 1 · 输出适用性评估并向用户确认范围（确认前停止）**：
  先输出简短的「当前环境适用性评估」（指出哪些条款直接适用、哪些条款在当前业务/屏幕尺寸/组件库下过重或冲突并给出轻量降级方案），随后基于扫描结果向用户确认以下 3 项：
  1. **试点容器与优先级**：基于扫描到的高风险裁切/滚动容器（请直接列出具体文件名与行号），本次先按 3 档解法修复哪几处（多余 overflow-hidden、无框滚动/黑盒、还是带框容器）？
  2. **分段栏与全局样式**：若存在短分段栏 15px 幽灵横滚条且项目尚未定义 `.no-scrollbar`，是否允许补充至全局样式并确认桌面宽屏恢复 `overflow: visible` 的断点？
  3. **三层防护接入方式**：本次修复完成后，是否同步安装官方零依赖包 `@aidevlib/eslint-plugin-ui`（按 `legacy` / `recommended` 预设配置 `ignores` 与宿主组件白名单）并在 Playwright 或开发态接入 `@aidevlib/eslint-plugin-ui/audit` 运行时探针？
- **停机要求**：输出上述评估、真实候选清单与确认问题后**立即停止并等待用户回复**，切勿在本轮抢跑修改任何代码。

### 一、三档容器差异化解法（先判裁切原因与有无边框，严禁盲目乱加 -m-1）
1. **第 1 档 · 仅为了 Flex 锁高度误加 `overflow-hidden`**：直接删除多余的 `overflow-hidden`，仅保留 `min-h-0`（`min-height: 0`），0px 排版位移且彻底不裁切。
2. **第 2 档 · 无可见边框的裁切/滚动容器**：给贴边裁切容器补四向 >= 4px 缓冲并配负外边距抵消（CSS `padding: 4px; margin: -4px` / Tailwind `p-1 -m-1`，单侧贴边可单轴抵消）；`<ScrollArea>` / `<el-scrollbar>` / `<n-scrollbar>` 等黑盒滚条组件给内部内容层补 `p-1`、无框外层配 `-m-1`；分段栏横向滚动须配全局 `.no-scrollbar` 并在桌面宽屏断点恢复 `overflow: visible; padding: 0; margin: 0`。
3. **第 3 档 · 带可见边框的裁切容器（Card / 面板 / InputGroup）**：**严禁使用 `-m-1` / `-mx-1` / `-my-1`**（会把可见边框往外撑歪 4px 破坏 16px 参考线），改用内部留白 >= 4px（如 `p-2`）或通过 `focus-within:ring-*` 将聚焦环上提至外层边框盒。

### 二、第 2 层硬防线：官方零依赖插件 `@aidevlib/eslint-plugin-ui`（`@aidevlib/ui/no-clipped-focus-ring` R1～R6）
经用户确认后按项目包管理器安装 `@aidevlib/eslint-plugin-ui`（如 `pnpm add -D @aidevlib/eslint-plugin-ui`，Vue 项目另需确保具备 `vue-eslint-parser`），兼容 ESLint 9+ Flat Config（老项目先用 `aidevlibUi.configs.legacy` 渐进接入，新项目用 `configs.recommended` / `strict`）与 ESLint 8 `legacyConfigs`：
- **实战防误报必配**：将 shadcn / 组件库及 monorepo 底层原语目录加入 ESLint `ignores`（如 `ignores: ['**/components/base/**', '**/components/ui/**', '**/ui/src/base/**']`），并按宿主自有组件名通过 rule `options` 扩展白名单（如 `focusableComponents: [...]`、`paddedComponents: { MyCard: 16 }`、`clipComponents: [...]`）。
- **R1（横向滚动与分段栏）**：拦截 `overflow-x-auto`/`overflow-x-scroll` 含可聚焦子控件缺纵轴 >= 4px 缓冲，以及分段栏横滚漏配 `.no-scrollbar`。
- **R2（常规裁切与 `p-0` 覆写）**：拦截 `overflow-hidden`/`overflow-auto`/`overflow-y-auto`/`overflow-scroll` 含可聚焦控件缺四向 >= 4px 缓冲（含 `paddedComponents` 被 `p-0`/`pt-0` 显式覆写），并按有无可见边框输出差异化修复建议。
- **R3（结构槽位断层）**：拦截 `TabsContent` 裁切、`DialogBody` 内再套零内边距 `overflow-hidden` 废掉外层留白，以及 `SheetBody`/`DrawerBody` 漏 `pt-1+`。
- **R4（隐形黑盒滚条组件）**：对 `<ScrollArea>`/`<el-scrollbar>`/`<n-scrollbar>` 合并检查 `className`/`viewportClassName`/`contentClassName`，缓冲 < 4px 即报错。
- **R5（临界留白与删环规避）**：拦截 `1px~3px` 临界值（如 `p-0.5`/`p-[3px]` 在 125%/150% DPI 下照切），同时严禁在可聚焦控件上写 `focus-visible:ring-0`/`focus:ring-0` 或无替代焦点的裸 `outline-none` 逃避检查（`0.1.1` 自动豁免由外层 `focus-within:ring-*` / `has-[:focus]` / `data-slot="input-group"` 或显式 `data-focus-ring-host` / `data-focus-ring-delegated` 托管的内层 `ring-0` 控件，零误报）。
- **R6（带可见边框容器禁负外边距）**：拦截带可见边框（排除 `border-0`/`border-none`/`border-transparent`）的裁切容器同时出现 `-m-1`/`-mx-1`/`-my-1`。

### 三、第 3 层兜底：官方子导出 `@aidevlib/eslint-plugin-ui/audit`（抓最后 10%～15% 跨文件黑盒）
- 静态 AST 负责编码期拦截约 80%～85% 同文件违例；跨多层组件封装的黑盒裁切，直接从 `@aidevlib/eslint-plugin-ui/audit` 引入自包含运行时探针（`0.1.1` 已自动跳过分隔拖拽手柄、全出血画布与折叠边缘，并支持 `ignoreSelectors` 精准降噪）：
  - **Playwright E2E 验收**：`import { auditPageGeometry, formatAuditReport } from '@aidevlib/eslint-plugin-ui/audit'`，调用 `const violations = await page.evaluate(auditPageGeometry, { minBufferPx: 4, ignoreSelectors: [...] })` 并断言 `violations` 为空；
  - **开发态实时告警**：在开发环境挂载 `installFocusClipWatcher({ minBufferPx: 4, ignoreSelectors: [...] })`，按 Tab 聚焦即刻告警。

### 四、实机验收红线
- 全页面键盘 Tab 顺序遍历无任何聚焦环被上下左右切平；`auditPageGeometry({ minBufferPx: 4 })` 返回 0 条 `clipped-focus-ring` 违规。
- 桌面端遍历所有 `[role="tablist"]` 父容器满足 `scrollHeight === clientHeight` 且 `scrollWidth <= clientWidth`，零 15px 幽灵横向灰滚条；全仓零 `transition-all`，浅色与深色主题对比度一致。

### Step 2 · 完成后三层防复发沉淀（AGENTS.md + @aidevlib/eslint-plugin-ui + /audit 运行时探针）
完成用户确认范围的代码修改与自检后，**主动向用户询问是否同时落盘以下长期防线**（未经确认不自动写入或安装依赖）：
1. **写入项目 `AGENTS.md` / `CLAUDE.md`（第 1 层软防线 · 仅写精简短规则）**：
   - 先读取项目现有规则文件去重合并，**绝不覆盖原有内容**；仅合并下方 3 行 `WHEN / MUST / NEVER` 精简规则（按 Step 0 探测到的实际技术栈微调术语，**严禁**把停机闸门、提问流程或科普段落写入规则文件）。
2. **接入官方零依赖 ESLint 插件 `@aidevlib/eslint-plugin-ui`（第 2 层硬防线 · React JSX & Vue SFC 通用）**：
   - 经用户确认后按项目包管理器安装（如 `pnpm add -D @aidevlib/eslint-plugin-ui`，Vue 项目另需确保具备 `vue-eslint-parser`）；兼容 ESLint 9+ Flat Config（老项目先用 `aidevlibUi.configs.legacy` 渐进迁移，新项目用 `configs.recommended` 或 `configs.strict`）与 ESLint 8 `legacyConfigs`。
   - **防误报必配**：将 shadcn / 组件库及 monorepo 底层原语目录加入 ESLint `ignores`（如 `ignores: ['**/components/base/**', '**/components/ui/**', '**/ui/src/base/**']`），并按宿主自有组件名通过 rule `options` 扩展白名单（如 `focusableComponents: [...]`、`paddedComponents: { MyCard: 16 }`、`cardComponents`、`verticalFlexComponents`）；落地后执行一次 `lint` 自检确认零配置报错。
   - 若项目尚未安装 ESLint，先向用户说明情况并询问：安装 ESLint 并接入 `@aidevlib/eslint-plugin-ui`，或直接采用下方运行时 `/audit` 探针验收。
  - 对应官方规则 `@aidevlib/ui/no-clipped-focus-ring`：官方 @aidevlib/eslint-plugin-ui（>= 0.1.1）内置规则覆盖 R1～R6，自动豁免由外层 focus-within:ring-* / has-[:focus] / data-slot="input-group" 或 data-focus-ring-host / data-focus-ring-delegated 托管的内层 ring-0 控件；跨文件黑盒由 /audit（支持 ignoreSelectors 并自动跳过分隔拖拽手柄、全出血画布与折叠边缘）100% 兜底。（接入要点：安装官方零依赖包 @aidevlib/eslint-plugin-ui（>= 0.1.1，老项目用 configs.legacy，新项目用 configs.recommended / strict；Vue 另需 vue-eslint-parser），将 **/components/base/**、**/components/ui/**、**/ui/src/base/** 加入 ignores，按宿主组件扩展 focusableComponents / paddedComponents / clipComponents；并在 Playwright/开发态引入 @aidevlib/eslint-plugin-ui/audit（auditPageGeometry / installFocusClipWatcher，支持 ignoreSelectors）。）
3. **接入官方运行时探针 `@aidevlib/eslint-plugin-ui/audit`（第 3 层真实像素兜底）**：
   - 无需手抄脚本，可直接从 `@aidevlib/eslint-plugin-ui/audit` 引入 `auditPageGeometry`、`formatAuditReport`（Playwright `await page.evaluate(auditPageGeometry, { minBufferPx: 4, ignoreSelectors: [...] })`）或开发态 `installFocusClipWatcher({ minBufferPx: 4, ignoreSelectors: [...] })`（`0.1.1` 已自动跳过分隔拖拽手柄、全出血画布与折叠边缘），100% 兜底跨文件封装黑盒。

#### 附：可直接合并进 `AGENTS.md` / `CLAUDE.md` 的极简规则模板
### 聚焦环防裁切（focus-ring-clip）
- **WHEN**：overflow:hidden/auto/scroll 或黑盒滚条内含可聚焦控件。
- **MUST**：按 3 档留 >=4px：Flex 锁高删 overflow-hidden 留 min-h-0；无框用 padding:4px;margin:-4px（分段栏配 .no-scrollbar 且宽屏 visible）；有边框改内留白 >=4px 或 focus-within 上提。
- **NEVER**：有框容器加 -m-1、用 1~3px 凑数、删聚焦环规避、或短分段栏裸套 overflow-x:auto。
```
