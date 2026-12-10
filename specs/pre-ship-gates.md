# 出码前 17 项前端工程检查门

## 自动化硬门禁（8 项 · ESLint 编码期拦截 + 运行时 DOM 几何探针）

1. **卡片嵌套深度 ≤ 1，弹窗与抽屉无套壳**（ESLint: `@aidevlib/ui/no-nested-card` · Audit: `nested-card`）：任意卡片祖先内不存在第二层卡片，弹窗与抽屉内部禁止再套卡片。
2. **选中态纯净无边框、无左侧竖条**（ESLint: `@aidevlib/ui/no-border-l-selection` · Audit: `selection-accent-bar`）：侧栏、目录树、列表选中行仅用圆角浅底色，严禁左侧指示竖条与常态外描边。
3. **聚焦环四边保留 ≥ 4px 缓冲，严禁删环规避**（ESLint: `@aidevlib/ui/no-clipped-focus-ring` · Audit: `clipped-focus-ring`）：输入控件距裁切容器四边 ≥ 4px，带可见边框禁负外边距，严禁 focus-visible:ring-0 删环。
4. **全站零 transition-all，兼容减弱动效**（ESLint: `@aidevlib/ui/no-transition-all`）：仅显式声明具体过渡属性，开启 prefers-reduced-motion 后界面仍清晰可用。
5. **弹窗仅用尺寸令牌，外壳禁裁切与双层滚**（ESLint: `@aidevlib/ui/dialog-token-only` · Audit: `nested-scroller`）：仅选用 sm / md / lg / xl 与 auto / fixed 令牌且外壳无 overflow: hidden，业务侧不手写宽高。
6. **弹窗严格三段式，短表零滚条、页脚无右缝**（ESLint: `@aidevlib/ui/dialog-token-only` · Audit: `dialog-right-gutter`）：固定 Header + 唯一滚动 Body（顶留 ≥ 4px 缓冲）+ 不透明通栏 Footer，滚动态页脚无右缝。
7. **滚动条分层隔离，零双轨嵌套与幽灵横滚条**（ESLint: `@aidevlib/ui/no-clipped-focus-ring` · Audit: `nested-scroller / horizontal-overflow`）：根视口隐藏经典白轨，局部优先复用悬浮滚动原语，严禁全局 *::-webkit-scrollbar 与双轨嵌套。
8. **纵向 Flex 容器排布横向工具条须显式声明 flex-row**（ESLint: `@aidevlib/ui/explicit-row-axis`）：在默认 flex-col 的封装容器上做横向对齐时显式写 flex-row 或独立子容器，禁裸 flex 轴反转。

## 视觉与交互人工复核（7 项 · AGENTS.md 软规则 + PR 目检）

9. **单屏主卡片 ≤ 6 个，拒绝等宽卡片墙**（人工复核）：控制首屏容器密度，指标组用单容器内竖线分隔，避免平铺一排等宽小卡片。
10. **每个容器均通过「删容器测试」**（人工复核）：删掉外框若不丢失信息层级与分组语义，则直接移除外框容器。
11. **内部仅用 4 种无框方式分层**（人工复核）：分组仅使用间距阶梯、字阶、1px 分隔线、无框无圆角整区淡底色四种手段。
12. **互斥选项统一用 Tabs / 分段控制器 / Select**（人工复核）：互斥筛选与视图切换复用标准选项控件，不使用成排带边框按钮。
13. **16px 统一内部参考线与头底对称**（人工复核）：同级内容、表单正文与表格首末列严格对齐 16px 参考线，卡片头底间距对称。
14. **动态切换定高防抖动，异步反馈分层防竞态**（人工复核）：定高内滚零位移：缓存 0ms 瞬切、同构筛配 1.5px 细线、冷加载超 150ms 示等高骨架并防竞态。
15. **全场景 0ms 结构占位、详情/弹窗/表单非阻塞与显式五态防空闪**（人工复核）：首帧 0ms 等高结构占位防 CLS 跳动，详情/弹窗/表单远程字段局部占位不锁主界面，显式五态杜绝空态闪现。

## B 端交互模式（按需）（2 项 · 命中多任务工作台或长表单场景时核验）

16. **无顶栏历史页签：Pin-Dock 浮坞 + 左右分屏对照**（按需模式）：禁顶栏堆叠多页签；支持详情收起至右下浮坞、1px 中线左右分屏、脏态三键逃生舱与 ⌘K 回溯。
17. **长表单自适应目录与全量校验联动**（按需模式）：≥ 3 区块且高 ≥ 1.5× 视口配无框双形态目录，提交全量标红并平滑定位聚焦首错、实时清零。

## 可直接复制给 AI 的跨技术栈自检指令
```markdown
【AIDevLib 前端出码检查门自检指令（共 17 项）】（目标技术栈：自动识别项目技术栈）
以下为针对「当前待验收页面与交互组件」的 17 条前端出码检查门。请先只读扫描目标仓库并输出适用性评估与真实违例清单，待用户确认要修复的具体文件与条目后再动手修改代码：

### ⛔ 硬停机闸门（必须严格遵守）
- **本轮仅允许只读扫描仓库并输出评估与提问，严禁编辑、创建或删除任何代码文件，严禁安装依赖！**
- 必须等用户明确回复确认「具体加在哪些页面/组件、启用哪些场景、哪些旧功能暂不动」后，才可进入编码实现。
- 若用户已在本条消息末尾明确列出了具体目标文件与场景，也须先简短复述确认改动范围后再动手。

### 执行前必做协议（只读调研 -> 候选清单 -> 确认后再编码）
- **Step 0 · 只读扫描宿主技术栈、现有规则/Lint 与真实候选页面**：
  1. **技术栈与规则/Lint 探测（自动识别，禁写死 React / Tailwind）**：读取 `package.json`、目录结构与公共 UI 封装，识别前端框架（React 18/19、Vue 2/3、Angular、Svelte 等）、UI 组件库（shadcn/Radix、Ant Design / Ant Design Vue、Element Plus / Element UI、Arco、Naive UI 等）、样式方案（Tailwind v3/v4、CSS Modules、SCSS/Less、UnoCSS 等）、路由/数据层（Next.js / React Router / Vue Router、TanStack Query / SWR / VueUse / Pinia 等），同时只读检查现有规则文件（`AGENTS.md` / `CLAUDE.md` / `.cursor/rules/`）与 Lint 配置（ESLint 9 `eslint.config.*` / ESLint 8 `.eslintrc.*` / Stylelint / Biome）。后续落地一律按当前项目原生等价机制实现，严禁硬套不匹配技术栈的 API 或未经同意新增依赖。
  2. **路由与候选文件定位**：只读扫描目标路由、组件目录与全局样式文件，对照下方检查门逐条记录实际命中的文件路径与违例摘要（先只列清单，不直接改写）。在下一步提问时**必须直接列出扫描到的真实页面名、路由或文件路径供用户点选**，绝不脱离代码库空洞发问。
- **Step 1 · 输出适用性评估并向用户确认范围（确认前停止）**：
  先输出简短的「当前环境适用性评估」（指出哪些条款直接适用、哪些条款在当前业务/屏幕尺寸/组件库下过重或冲突并给出轻量降级方案），随后基于扫描结果向用户确认以下 3 项：
  1. **本次修复范围与优先级**：基于只读扫描得到的违例清单（请列出真实文件与条目编号），本次先修复哪些页面中的哪些检查门条目，哪些历史文件本次不动？
  2. **公共基座 vs 局部修复**：涉及公共组件或全局样式的条目，本次是只改目标试点页面，还是允许同步调整底层公共原语？
  3. **验收方式与兼容边界**：修改后希望按哪些视口（桌面/移动端）与主题模式（浅色/深色）复核，且确认不引入未授权新依赖。
- **停机要求**：输出上述评估、真实候选清单与确认问题后**立即停止并等待用户回复**，切勿在本轮抢跑修改任何代码。

### 待核查出码检查门清单
1. [硬门禁 · ESLint: @aidevlib/ui/no-nested-card · Audit: nested-card] **卡片嵌套深度 ≤ 1，弹窗与抽屉无套壳**：DOM 中任意卡片的祖先里不存在第二个卡片（嵌套深度 = 1），弹窗（Dialog / Modal / el-dialog）与抽屉（Sheet / Drawer / el-drawer）内无嵌套卡片
2. [硬门禁 · ESLint: @aidevlib/ui/no-border-l-selection · Audit: selection-accent-bar] **选中态纯净无边框、无左侧竖条**：侧栏、目录树、列表选中态纯净无边框、无左侧竖条装饰
3. [硬门禁 · ESLint: @aidevlib/ui/no-clipped-focus-ring · Audit: clipped-focus-ring] **聚焦环四边保留 ≥ 4px 缓冲，严禁删环规避**：输入类控件所在的 overflow: hidden/auto/scroll 容器按三档解法留有 >= 4px 缓冲（仅 Flex 锁高度删多余 overflow-hidden 只留 min-h-0；无可见边框用 padding: 4px; margin: -4px 或 p-1 -m-1；带可见边框严禁负外边距，改用内部留白 >= 4px 或 focus-within 上提），严禁靠 focus-visible:ring-0 删环规避，并通过运行时 DOM 几何探针四边 >= 4px 验收
4. [硬门禁 · ESLint: @aidevlib/ui/no-transition-all] **全站零 transition-all，兼容减弱动效**：全站零 transition-all / transition: all 残留，开启 prefers-reduced-motion 后界面仍清晰可用
5. [硬门禁 · ESLint: @aidevlib/ui/dialog-token-only · Audit: nested-scroller] **弹窗仅用尺寸令牌，外壳禁裁切与双层滚**：弹窗仅选用 sm / md / lg / xl 与 auto / fixed 令牌且外壳无 overflow: hidden，业务侧不手写宽高或嵌套第二层滚动
6. [硬门禁 · ESLint: @aidevlib/ui/dialog-token-only · Audit: dialog-right-gutter] **弹窗严格三段式，短表零滚条、页脚无右缝**：弹窗严格采用 Header + 唯一滚动区 Body（flex: 1 1 auto; min-height: 0; 顶部留 >= 4px 聚焦缓冲）+ 不透明通栏 Footer，短表单零滚动条、长内容滚动态页脚无右缝
7. [硬门禁 · ESLint: @aidevlib/ui/no-clipped-focus-ring · Audit: nested-scroller / horizontal-overflow] **滚动条分层隔离，零双轨嵌套与幽灵横滚条**：根视口在精准指针设备隐藏原生经典白轨并保留原生 window 滚动，局部滚动区优先复用宿主零占位悬浮滚动容器（ScrollArea / el-scrollbar / n-scrollbar），虚拟列表与 sticky 表格仅挂局部 .dx-scrollbar（Firefox 隔离在 @supports 内），分段栏/选项卡配 .no-scrollbar 与宽屏 overflow: visible，严禁全局 *::-webkit-scrollbar、双轨嵌套与幽灵横向灰滚条
8. [硬门禁 · ESLint: @aidevlib/ui/explicit-row-axis] **纵向 Flex 容器排布横向工具条须显式声明 flex-row**：在默认内置 flex-direction: column（如 Tailwind flex-col）的封装卡片/面板容器上排布横向工具条时，必须显式声明横向方向（direction="row"、flex-row、CSS flex-direction: row 或使用内部独立横向子容器），严禁仅写裸 flex / display: flex 导致主轴反转与 align-items: center 翻转为水平居中
9. [软规则 · 人工复核] **单屏主卡片 ≤ 6 个，拒绝等宽卡片墙**：单屏主卡片数量不超过 6 个，拒绝一排等宽卡片墙
10. [软规则 · 人工复核] **每个容器均通过「删容器测试」**：每个容器都能通过「删容器测试」（删掉外框若不丢信息则直接删除）
11. [软规则 · 人工复核] **内部仅用 4 种无框方式分层**：分组仅用间距阶梯、字阶、1px 分隔线、无框无圆角整区淡底色四种方式
12. [软规则 · 人工复核] **互斥选项统一用 Tabs / 分段控制器 / Select**：互斥选项组统一使用 Tabs / 分段控制器 / Select，不使用成排带边框按钮
13. [软规则 · 人工复核] **16px 统一内部参考线与头底对称**：同级内容与表格首末列统一落在 16px 参考线，卡片头底间距对称
14. [软规则 · 人工复核] **动态切换定高防抖动，异步反馈分层防竞态**：含动态切换的弹窗定高内部滚动：命中缓存 0ms 瞬切，同构筛选保留上一份响应配顶部 1.5px 流动细线，异构冷加载超 150ms 展示等高骨架行并用 AbortController / 请求序号防竞态覆盖
15. [软规则 · 人工复核] **全场景 0ms 结构占位、详情/弹窗/表单非阻塞与显式五态防空闪**：任何网络请求内容首帧（0ms）即落位与真实几何等高的轻度结构占位并随耗时渐进显露加载提示；整页详情（返回/Label）、弹窗外壳（取消钮）、表单静态字段非阻塞渲染，远程下拉/搜索/联动仅做控件级定高占位与单字段重试；采用 loading/refreshing/ready/empty/error 显式五态杜绝首帧空态闪现及失败死白
16. [按需模式 · 场景命中时适用] **无顶栏历史页签：Pin-Dock 浮坞 + 左右分屏对照**：现代 B 端应用禁止在全局顶栏堆叠历史记录多页签栏：支持详情页一键收起至 Pin-Dock 浮坞并无损恢复阅读上下文、支持单层容器 1px 中线左右分屏对照（左表右详或双详并排，各自独立滚动，<1024px 自动降级抽屉/单栏）、脏表单离开触发三键逃生舱并按宿主技术栈等价保活（React <Activity> / 状态池 / Vue <KeepAlive> + Pinia），历史回溯交由 0px 占位的 ⌘K 最近访问与洁净 URL 原生多开
17. [按需模式 · 场景命中时适用] **长表单自适应目录与全量校验联动**：区块数 ≥ 3 且高度 ≥ 1.5× 视口的长表单提供自适应双形态目录（已有右侧汇总栏的双栏录单用页头下、滚动区外横向吸顶条 0px 挤压；无侧栏 7~12 区块单主卡 ≥1280px 用侧边无框竖向目录；≤ 2 区块短表单严禁加目录）：目录零左侧竖条与套卡片，点击提交按 DOM 顺序一次性全量校验同步标红全部出错区块并平滑滚至首错（顶留 24~32px）自动 focus({ preventScroll: true })，配「N 处待补 · 下一处 ↓」实时清零、真实滚动视口绑定 IntersectionObserver root、触底末项兜底与 480ms / scrollend 滚动锁

### 第 3 层验收增强：直接接入 `@aidevlib/eslint-plugin-ui/audit` 运行时 DOM 几何探针
- 除 `AGENTS.md` 软规则与官方零依赖静态插件 `@aidevlib/eslint-plugin-ui`（6 条 `@aidevlib/ui/*` 规则拦截 80%～85% 同文件违例，接入时将 `**/components/base/**`、`**/components/ui/**`、`**/ui/src/base/**` 加入 `ignores` 并按宿主组件扩展 `options`）外，对跨多层封装的黑盒问题，无需手抄脚本，可直接从 **`@aidevlib/eslint-plugin-ui/audit`** 引入 `auditPageGeometry`、`formatAuditReport`（Playwright `await page.evaluate(auditPageGeometry, { minBufferPx: 4, ignoreSelectors: [...] })`）或开发态 `installFocusClipWatcher({ minBufferPx: 4, ignoreSelectors: [...] })`（`0.1.1` 已自动跳过分隔拖拽手柄、全出血画布与折叠边缘），按真实渲染像素（`getComputedStyle` / `getBoundingClientRect`）100% 核验以下 6 类硬指标：
  1. **`clipped-focus-ring`（聚焦环裁切）**：所有可见可聚焦控件距最近 `overflow !== "visible"` 祖先四边间距严格 `>= 4px`；
  2. **`nested-card`（嵌套卡片）**：实算样式呈卡片形态的元素嵌套深度 `<= 1`，且 `[role="dialog"]` 内无二次卡片套壳；
  3. **`selection-accent-bar`（选中竖条）**：`[aria-current]` / `[aria-selected="true"]` / `[data-active="true"]` 无 `>= 2px` 左侧指示竖条；
  4. **`dialog-right-gutter`（弹窗右缝）**：`[role="dialog"]` 滚动态 Header / Footer 右缘与弹窗外框差值 `<= 2px`；
  5. **`nested-scroller`（双层滚轨）**：可见滚动容器嵌套深度 `<= 1`；
  6. **`horizontal-overflow`（水平溢屏与幽灵横滚条）**：视口 `scrollWidth <= clientWidth`，桌面端 `[role="tablist"]` 父容器无 15px 幽灵横向灰滚条；并辅以 16px 参考线与带边框零负外边距目检。

### 补充红线
- 严禁使用 transition-all 或 transition: all；所有过渡动画必须兼容 prefers-reduced-motion: reduce。
- 浅色与深色主题下的层级对比必须一致；按宿主技术栈原生等价实现，严禁未经用户同意新增第三方依赖。
```
