# 长表单目录导航与校验联动模式（Form Outline）

- ID: `form-outline-validation`
- 类型: B 端交互设计模式（按场景按需选用）
- 简称: 长表单目录与校验
- 官网对照页: https://aidevlib.com/specs#form-outline-validation

## 规范摘要
为区块数 ≥ 3 且高度 ≥ 1.5× 视口的长表单提供自适应双形态目录（双栏录单用页头下横向吸顶条 0px 挤压；无侧栏单主卡 7~12 区块宽屏用无框竖向目录），并建立「初进不标红 → 失焦轻提示 → 提交一次全量标红 + 首错平滑定位聚焦 + N 处待补连续清零」的校验闭环。

## 正反方案对比
- **遵循规范**: 自适应双形态落位 + 纯净浅底选中态（零左侧竖条/零套卡片）+ 5 种语义状态成对图标计数 + 提交一次性按 DOM 顺序全量校验、同步标红全部出错区块并平滑聚焦首错，配「N 处待补 · 下一处 ↓」实时清零。
- **常见反例**: 无目录盲目上下翻找、点提交只弹一句泛泛 Toast「请完善必填项」或遇第一个错误就 return 引发“打地鼠式”反复报错；或在已有右侧汇总栏的录单页强加带左侧竖条的卡片目录，把表单挤成局促三栏。
- **工程原因**: 在 LIMS 检测委托单、ERP 销售/采购录单、复杂规则配置等高密度 B 端长表单中，用户单次填报常跨越 2~4 屏并存在跨区块业务依赖。若点「提交」只弹一条笼统 Toast，或校验函数遇到第一个空字段就提前 return，用户就会陷入“填完一处点提交又冒出下一处”的打地鼠焦虑；反之，若盲目给带右侧计费栏的录单页硬塞侧边目录卡片，又会直接吃掉 200px+ 输入宽度。唯有按布局形态自适应落位目录，并把滚动监听、全量校验、首错聚焦与逐项清零打通为一条闭环，才能让长表单做到全局有底、定位零迷路。

## 量化指标影响
| 维度 | 遵循规范 | 常见反例 |
| --- | --- | --- |
| 信息密度 | 0px 横向挤压（双栏吸顶） | -220px 三栏挤压或无目录 |
| 视觉噪声 | 1 次提交全量标红 | 打地鼠式逐次报错 |
| 认知负荷 | 低（首错聚焦 + 逐项清零） | 极高（上下盲翻找漏填项） |
| AI 生成稳定性 | 98% 状态与锚点闭环 | 41% 滚锁闪回 / 遮挡聚焦环 |

## AI 约束提示词
```text
严格落地跨框架长表单目录导航与校验联动规范：1. 触发阈值：仅当区块数 ≥ 3 且内容高度 ≥ 1.5× 视口（或含跨屏联动规则校验）时提供目录，短表单（≤ 2 区块）严禁画蛇添足；2. 自适应双形态落位：已有右侧汇总/计费侧栏的双栏录单页必须采用位于页头正下方、正文滚动区外部的横向吸顶目录条（0px 横向挤压），无右侧汇总栏的 7~12 区块单主卡超长表单桌面端（≥1280px）用侧边无框竖向目录、窄屏自动降级横向吸顶条；3. 视觉红线：严禁左侧指示竖条（border-left / ::before 竖条）与套卡片壳，当前态采用纯净圆角浅底填充，支持常规/当前/已完成绿勾/报错红底+图标+计数胶囊/非阻断警告 5 种语义状态且图标与计数成对出现；4. 三阶段校验闭环（适配 React Hook Form / AntD Form / Element Plus el-form / VeeValidate / Arco Form 等宿主表单库）：初进不标红、失焦仅字段级轻提示、提交时按 DOM 视觉顺序一次性跑完所有区块校验（绝不遇首错 return），同步点亮全部出错区块计数，平滑滚到第一个出错区域与字段（顶留 24~32px 避让吸顶栏与外置聚焦环）并自动 .focus({ preventScroll: true })，多错时目录右侧提供「N 处待补 · 下一处 ↓」连续清零且填好即刻消红；5. 滚动工程细节：将真实滚动视口节点（如 Radix ScrollArea viewportRef、Element Plus el-scrollbar wrapRef 或原生滚动容器）绑定为 IntersectionObserver root、触底激活末项兜底、480ms / scrollend 编程滚动锁防高亮闪回、尊重 prefers-reduced-motion: reduce。
```

## 自适应双形态落位与触发阈值决策矩阵
| 表单形态与阈值 | 目录形态与落位 | 容器与宽度约束 | 典型业务场景与降级策略 |
| --- | --- | --- | --- |
| 短表单（≤ 2 区块 / < 1.5× 视口） | 严禁提供目录 | 0px 冗余导航 | 常规弹窗表单、2 区块以内的轻量新建/编辑页严禁画蛇添足强加目录条，保持直达字段的高效录入节奏 |
| 双栏录单页（已有右侧汇总/计费栏，≥ 3 区块） | 横向吸顶目录条 | 0px 横向挤压 | LIMS 委托单、ERP 销售/采购单等右侧已占 280~360px 汇总侧栏时，将横向吸顶目录条置于页头正下方、正文滚动区外部，保住主表单横向输入宽度 |
| 单主卡超长表单（无右侧汇总栏，7~12 区块） | 侧边无框竖向目录 | ≥1280px 宽屏显示 | 系统全局配置、复杂审批模板、多章节入驻申请等无侧栏长表单；桌面 ≥1280px 用侧边无框竖向目录（严禁套卡片），<1280px 自动降级为横向吸顶条 |
| 跨屏规则校验表单（联动依赖/动态明细） | 目录 + 待补清零器 | DOM 顺序全量校验 | 勾选“纸质报告”触发邮寄地址必填、动态增删样品行等跨屏规则场景，目录右侧常驻「N 处待补 · 下一处 ↓」连续清零导航 |

### 长表单目录 5 种语义状态规范矩阵（图标与计数成对出现）
拒绝仅靠孤立颜色点表达错误或完成状态，5 种状态在浅色与深色模式下均须具备清晰语义底色、图标与计数配对。

| 目录项状态 | 视觉语义令牌 | 图标与计数配对 | 触发条件与清除时机 |
| --- | --- | --- | --- |
| 1. 常规态（Default） | 次级中性文字色 | 纯文本编号 + 区块名 | 未触发校验且非当前视口激活区块的静默态，悬停使用更轻浅底填充，零多余边框或圆点 |
| 2. 当前浏览态（Active） | 无边框圆角浅底填充 | 中等字重 · 零左侧竖条 | IntersectionObserver 命中当前主视口区块或用户主动点击跳转时激活（如 Tailwind rounded-md bg-accent text-foreground 或等价 CSS 变量），严禁 border-left / ::before 竖条 |
| 3. 已完成态（Complete） | 语义绿色文字 | 绿勾图标 | 该区块全部必填字段与业务规则均校验通过时实时亮起绿勾，向用户反馈可感知的填报完成进度 |
| 4. 校验报错态（Error） | 极淡语义红底 + 红字 | 告警图标 + 缺失数胶囊 | 提交一次性全量校验失败后同步点亮全部出错区块（如「1」「2」）；每补齐一项实时递减计数，归零瞬间自动消除红点切回绿勾 |
| 5. 非阻断警告态（Warning） | 极淡琥珀底 + 琥珀字 | 警告图标 + 提醒计数 | 不阻塞提交但建议人工复核的业务提醒（如 48h 加急排班复核、临期样品、超预算预警），可一键跳转定位核对 |

### 视觉红线与三阶段校验时机规范
- 视觉红线（对齐全站规范）：目录容器严禁再套卡片壳，当前激活项严禁添加左侧指示竖条（border-left / ::before 竖条）或外圈描边，统一采用纯净无边框圆角浅色填充。
- 三阶段校验 ① 初进页面不标红：首次打开新建长表单严禁满屏飘红制造填写焦虑，必填字段仅通过轻星号提示，目录保持清爽默认态。
- 三阶段校验 ② 填写中失焦仅字段级轻提示：单个字段失焦（onBlur）校验仅在该字段下方展示就地提示，不主动劫持滚动条；已报错字段在用户重新输入合法值时必须实时消除错误并同步扣减目录红点计数。
- 三阶段校验 ③ 提交一次全量标红 + 首错自动定位聚焦：适配当前项目的表单方案（React Hook Form / AntD Form / Element Plus el-form / VeeValidate / Arco Form 等），点击「提交」按 DOM 视觉顺序一次性跑完所有区块校验（绝不遇第一错即 return），在目录同步点亮全部出错区块计数，平滑滚至第一个出错字段（顶留 24~32px 避让吸顶栏与聚焦环）并执行 .focus({ preventScroll: true })；多错时目录右侧展示「N 处待补 · 下一处 ↓」连续清零。

### 跨框架滚动容器 root 绑定 + IntersectionObserver + 480ms 滚动锁 + 首错聚焦标准骨架
```tsx
/* 1. 双栏录单页布局（跨框架通用：横向吸顶目录条置于正文滚动区外部，0px 横向挤压）
 * <div style="display:flex; flex-direction:column; height:100%; min-height:0;">
 *   <FormPageHeader />
 *   <FormOutlineBar />               <!-- 位于滚动容器外部，天然吸顶零遮挡 -->
 *   <ScrollContainer ref="scrollEl"> <!-- Radix ScrollArea viewportRef / Element Plus el-scrollbar wrapRef / 原生 div -->
 *     <div style="padding:16px">...</div>
 *   </ScrollContainer>
 * </div>
 */

// 2. IntersectionObserver 绑定真实滚动容器 + 480ms / scrollend 滚动锁防高亮闪回（原生 Web API，React/Vue 通用）
const observer = new IntersectionObserver(
  (entries) => {
    if (performance.now() < scrollLockUntil) return // 编程跳转期间锁定，避免穿越中间区块闪回
    const visible = entries
      .filter((e) => e.isIntersecting)
      .sort((a, b) => a.boundingClientRect.top - b.boundingClientRect.top)
    if (visible[0]?.target.id) setActiveSectionId(visible[0].target.id)
  },
  { root: scrollViewportEl, rootMargin: '-12% 0px -62% 0px', threshold: [0, 0.25, 0.5] },
)

// 3. 提交一次性全量校验（绝不遇首错 return）+ 顶留 28px 平滑滚动 + focus({ preventScroll: true })
// - React Hook Form / AntD Form: trigger() / validateFields() 获取全量字段错误，按 DOM 顺序排序
// - Vue Element Plus el-form / VeeValidate: formRef.validate((_, invalidFields) => ...) 收集全部错误区块
function focusFirstError(fieldEl: HTMLElement, reducedMotion: boolean) {
  scrollIntoViewportWithTopOffset(scrollViewportEl, fieldEl, 28, reducedMotion ? 'auto' : 'smooth')
  fieldEl.focus({ preventScroll: true })
}
```

### 5 个关键工程与滚动联动细节
- **1. 横向吸顶目录条置于滚动区外部，0px 横向挤压**: 在已有右侧汇总/计费栏的双栏录单页中，将横向目录条放在页头正下方、正文滚动容器之外（flex-shrink: 0; border-bottom），既天然 100% 吸顶零抖动，又省去内部 position: sticky 遮挡首行内容与聚焦环的麻烦，且不吃掉 1px 输入宽度。
- **2. 真实滚动视口节点绑定 IntersectionObserver root**: 若滚动发生在局部容器（Radix ScrollArea 的 viewportRef、Element Plus el-scrollbar 的 wrapRef、Naive UI n-scrollbar 或局部 overflow-y: auto 节点）而非 window，IntersectionObserver 绝不能省略 root，必须指向真实可滚动元素并配合理 rootMargin 锁定顶部阅读区。
- **3. 触底激活末项兜底（攻克短末区死角）**: 表单最后一个区块（如「4. 报告交付」）高度较短时，即便滚到底部也往往够不到 observer 的上沿触发线；在滚动监听中判断 scrollTop + clientHeight >= scrollHeight - 8 时强制激活末项，确保目录与视口 100% 同步。
- **4. 480ms / scrollend 编程滚动锁防高亮闪回**: 点击目录项或「下一处 ↓」触发平滑滚动穿越中间区块时，若不加锁，IntersectionObserver 会逐一触发中间区块高亮导致目录指示器来回闪烁；跳转瞬间写入 ~480ms 时间锁并监听一次性 scrollend 提前解锁，彻底消除高亮闪回。
- **5. 24~32px 顶边避让缓冲 + focus({ preventScroll: true })**: 定位到首个出错字段时，目标 scrollTop 必须在字段或区块顶部额外预留 24~32px 缓冲空间，既避让吸顶栏又完整保住输入框上方聚焦环；随后调用 inputEl.focus({ preventScroll: true }) 精准落入光标，防止浏览器原生 focus 强行瞬跳外层页面破坏平滑滚动。

### 校验闭环与实机验收红线
- **全量校验零漏报验收（严禁遇首错即 return）**: 故意留空分布在第 1、3、4 区块的 3 个必填项并点击「提交」，目录必须一次性同步点亮全部 3 个出错区块的错误计数胶囊（如 1 / 1 / 1），严禁只标红第 1 处或仅弹一条泛泛的 Toast「请完善必填项」。
- **首错自动定位聚焦与聚焦环防裁切验收**: 提交校验失败后，表单滚动区必须按 DOM 视觉顺序平滑滚至第 1 个出错字段并自动聚焦光标（document.activeElement 命中该输入框），字段顶部留有 24~32px 避让空间且聚焦环四边完整无裁切。
- **实时清零与「N 处待补 · 下一处 ↓」连续导航验收**: 填完第 1 个空字段时，对应目录红点计数必须实时递减并在归零后自动切为已完成绿勾；点击目录右侧「N 处待补 · 下一处 ↓」必须顺次平滑定位并聚焦第 2、3 处待补字段，直至全部清零。
- **视觉红线与自适应双形态核验**: 全站目录零左侧指示竖条、零卡片套卡片；≤ 2 区块短表单禁止强加目录；双栏录单页采用横向吸顶条 0px 横向挤压；无侧栏 7~12 区块表单 ≥1280px 为无框竖向目录、<1280px 自动降级横向吸顶条。
- **动效降级与主题兼容红线**: 开启 prefers-reduced-motion: reduce 时所有锚点与报错跳转自动降级为 behavior: "auto" 瞬时落位；全组件 0 处 transition-all，5 种目录语义状态在浅色与深色模式下均保持清晰对比度。

## AGENTS.md 极简短规则（直接贴入项目规则文件）
```markdown
### 长表单目录与校验（form-outline-validation · 按需交互模式）
- **WHEN**：>=3 区块且 >=1.5× 视口的长表单。
- **MUST**：双栏用滚区外横向吸顶目录，无侧栏宽屏用无框竖向目录；初进不标红、提交全量标红+滚至首错(顶留 28px)+focus({preventScroll:true})+480ms 滚锁。
- **NEVER**：<=2 区块加目录、加左侧竖条/套卡、或遇首错 return。
- **LINT**：配合 `@aidevlib/eslint-plugin-ui` 规则 `@aidevlib/ui/no-border-l-selection` 与 `@aidevlib/eslint-plugin-ui/audit` 运行时探针验收。
```

## 对话修复与三层防线沉淀指令（含硬停机闸门、@aidevlib/eslint-plugin-ui 与 /audit 探针）
```markdown
【AIDevLib 长表单目录导航与校验联动工程落地指令】（目标技术栈：自动识别项目技术栈）
以下为针对「长表单录单页（如检测委托单、采购/销售单或复杂规则配置页）」的长表单目录导航与校验联动参考规范。请先只读扫描项目中的多区块长表单与现有表单库，输出候选页面与适用性评估，等用户确认试点表单与联动深度后再动手实施。

### ⛔ 硬停机闸门（必须严格遵守）
- **本轮仅允许只读扫描仓库并输出评估与提问，严禁编辑、创建或删除任何代码文件，严禁安装依赖！**
- 必须等用户明确回复确认「具体加在哪些页面/组件、启用哪些场景、哪些旧功能暂不动」后，才可进入编码实现。
- 若用户已在本条消息末尾明确列出了具体目标文件与场景，也须先简短复述确认改动范围后再动手。

### 执行前必做协议（只读调研 -> 候选清单 -> 确认后再编码）
- **Step 0 · 只读扫描宿主技术栈、现有规则/Lint 与真实候选页面**：
  1. **技术栈与规则/Lint 探测（自动识别，禁写死 React / Tailwind）**：读取 `package.json`、目录结构与公共 UI 封装，识别前端框架（React 18/19、Vue 2/3、Angular、Svelte 等）、UI 组件库（shadcn/Radix、Ant Design / Ant Design Vue、Element Plus / Element UI、Arco、Naive UI 等）、样式方案（Tailwind v3/v4、CSS Modules、SCSS/Less、UnoCSS 等）、路由/数据层（Next.js / React Router / Vue Router、TanStack Query / SWR / VueUse / Pinia 等），同时只读检查现有规则文件（`AGENTS.md` / `CLAUDE.md` / `.cursor/rules/`）与 Lint 配置（ESLint 9 `eslint.config.*` / ESLint 8 `.eslintrc.*` / Stylelint / Biome）。后续落地一律按当前项目原生等价机制实现，严禁硬套不匹配技术栈的 API 或未经同意新增依赖。
  2. **路由与候选文件定位**：重点扫描区块数 >= 3 且跨多屏的长表单页面（如委托单、采购/销售录单、复杂规则配置页），识别当前项目使用的表单校验库（React Hook Form / AntD Form / Element Plus el-form / VeeValidate 等）、滚动容器及是否已有右侧汇总/计费侧栏。在下一步提问时**必须直接列出扫描到的真实页面名、路由或文件路径供用户点选**，绝不脱离代码库空洞发问。
- **Step 1 · 输出适用性评估并向用户确认范围（确认前停止）**：
  先输出简短的「当前环境适用性评估」（指出哪些条款直接适用、哪些条款在当前业务/屏幕尺寸/组件库下过重或冲突并给出轻量降级方案），随后基于扫描结果向用户确认以下 3 项：
  1. **试点长表单页面**：基于扫描到的长表单候选页（请直接列出具体文件名与路由），本次先选哪 1～2 个录单页落地目录与校验联动，短表单（<= 2 区块）保持不动？
  2. **目录形态与联动深度**：目标页是否已有右侧汇总栏（有则采用页头下横向吸顶目录条 0px 挤压，无侧栏且 7~12 区块宽屏用无框竖向目录）？是否同步补齐「提交一次全量标红 + 首错聚焦 + N 处待补下一处」闭环？
  3. **表单与滚动容器适配**：校验逻辑直接复用项目现有表单库 API，滚动监听绑定哪个真实滚动节点（window / ScrollArea / el-scrollbar / 局部滚动容器）？
- **停机要求**：输出上述评估、真实候选清单与确认问题后**立即停止并等待用户回复**，切勿在本轮抢跑修改任何代码。

### 一、触发阈值与自适应双形态落位
- 触发阈值：仅当表单逻辑区块数 ≥ 3 且内容高度 ≥ 1.5× 视口高度（或存在跨屏联动规则校验）时提供目录导航；短表单（≤ 2 区块）严禁画蛇添足添加目录。
- 双栏录单页（已有右侧汇总/计费侧栏，如委托单、销售/采购单）：采用「横向吸顶目录条（Sticky Anchor Bar）」，置于页头正下方、正文滚动容器外部，实现 0px 横向挤压与 100% 吸顶不遮挡。
- 单主卡超长表单（无右侧汇总栏，7~12 区块）：桌面宽屏（≥1280px）采用「侧边无框竖向目录」，窄屏（<1280px）自动降级为横向吸顶目录条。

### 二、视觉红线与 5 种目录语义状态
- 严禁为目录当前项添加左侧指示竖条（border-left / ::before 竖条），严禁给目录外层再套卡片壳；当前浏览态使用纯净无边框圆角浅色填充与中等字重。
- 必须完整区分 5 种状态且图标与计数成对出现：
  1. 常规态：静默编号与区块名；
  2. 当前浏览态：纯净圆角浅色填充 + 中等字重；
  3. 已完成态：绿色语义文字 + 绿勾图标（区块内必填与规则全部通过时实时点亮）；
  4. 校验报错态：极淡红底 + 告警图标 + 缺失数量胶囊（如 1 / 2）；
  5. 非阻断警告态：极淡琥珀底 + 警告图标 + 提示计数（不阻断提交但支持一键定位复核）。

### 三、三阶段校验时机与跨框架表单方案适配
- 复用当前项目现有表单校验方案（React Hook Form / AntD Form / Formik，或 Vue Element Plus el-form / VeeValidate / Arco Form / Naive UI Form），严禁强行替换表单库：
1. 初进页面不标红：首次进入新建表单不触发整页标红，消除填写焦虑。
2. 填写中失焦轻提示：单字段失焦仅在字段下方展示轻量错误提示，不强行滚动页面；已报错字段在用户补全合法内容后必须实时消除错误并同步更新目录红点与完成态。
3. 点击「提交」一次性全量标红 + 首错自动定位聚焦：按 DOM 视觉顺序一次性跑完所有区块校验（绝不遇第一错即 return），在目录上同步点亮全部出错区块的错误计数；平滑滚动定位至第一个出错区域与字段（顶部预留 24~32px 避让吸顶栏与聚焦环）并自动执行 inputEl.focus({ preventScroll: true })。
4. 多处错误连续清零：存在 ≥ 1 处错误时，目录右侧展示「N 处待补 · 下一处 ↓」按钮，点击顺次平滑跳至下一处空缺/报错字段并自动聚焦光标，填完一项实时消红，归零即自动切回绿勾。

### 四、滚动联动工程细节与实机验收红线
- 将真实滚动视口节点（如 Radix ScrollArea 的 viewportRef、Element Plus el-scrollbar 的 wrapRef 或局部原生滚动容器）绑定为 IntersectionObserver 的 root；配合触底判定（scrollTop + clientHeight >= scrollHeight - 8）兜底激活末项。
- 点击目录或跳转错误时启用 480ms / scrollend 编程滚动锁，锁定期间忽略 IntersectionObserver 回调，杜绝穿越中间区块时的高亮闪回。
- 全组件严禁使用 transition-all 或 transition: all；所有平滑滚动在 prefers-reduced-motion: reduce 下自动降级为 behavior: "auto"；浅色与深色主题下所有状态胶囊、聚焦环与底色对比度均须达标。

### Step 2 · 完成后三层防复发沉淀（AGENTS.md + @aidevlib/eslint-plugin-ui + /audit 运行时探针）
完成用户确认范围的代码修改与自检后，**主动向用户询问是否同时落盘以下长期防线**（未经确认不自动写入或安装依赖）：
1. **按需写入项目 `AGENTS.md` / `CLAUDE.md`（第 1 层软防线 · 仅在需要复用同类交互范式时）**：
   - **按需沉淀提醒**：本项属于按需选用的 B 端交互设计模式（并非所有页面强制），仅当用户希望后续同类复杂页面（如多任务对照或超长表单）沿用此交互范式时，再将下方精简模式摘要去重合并写入 `AGENTS.md` / `CLAUDE.md`（绝不覆盖原有内容，**严禁**写入停机闸门、提问流程或科普段落）。
2. **接入官方零依赖 ESLint 插件 `@aidevlib/eslint-plugin-ui`（第 2 层硬防线 · React JSX & Vue SFC 通用）**：
   - 经用户确认后按项目包管理器安装（如 `pnpm add -D @aidevlib/eslint-plugin-ui`，Vue 项目另需确保具备 `vue-eslint-parser`）；兼容 ESLint 9+ Flat Config（老项目先用 `aidevlibUi.configs.legacy` 渐进迁移，新项目用 `configs.recommended` 或 `configs.strict`）与 ESLint 8 `legacyConfigs`。
   - **防误报必配**：将 shadcn / 组件库及 monorepo 底层原语目录加入 ESLint `ignores`（如 `ignores: ['**/components/base/**', '**/components/ui/**', '**/ui/src/base/**']`），并按宿主自有组件名通过 rule `options` 扩展白名单（如 `focusableComponents: [...]`、`paddedComponents: { MyCard: 16 }`、`cardComponents`、`verticalFlexComponents`）；落地后执行一次 `lint` 自检确认零配置报错。
   - 若项目尚未安装 ESLint，先向用户说明情况并询问：安装 ESLint 并接入 `@aidevlib/eslint-plugin-ui`，或直接采用下方运行时 `/audit` 探针验收。
  - 静态边界说明（可配合官方规则 `@aidevlib/ui/no-border-l-selection`）：长表单区块阈值、滚动监听 root 与全量校验顺序属交互语义，静态复用 @aidevlib/eslint-plugin-ui 的 @aidevlib/ui/no-border-l-selection、@aidevlib/ui/no-nested-card 与 @aidevlib/ui/no-transition-all 三条硬红线。（在 @aidevlib/eslint-plugin-ui 中启用 @aidevlib/ui/no-border-l-selection、@aidevlib/ui/no-nested-card 与 @aidevlib/ui/no-transition-all 拦截目录违例，其余校验闭环由公共 FormOutlineBar 组件与 @aidevlib/eslint-plugin-ui/audit 保障。）
3. **接入官方运行时探针 `@aidevlib/eslint-plugin-ui/audit`（第 3 层真实像素兜底）**：
   - 无需手抄脚本，可直接从 `@aidevlib/eslint-plugin-ui/audit` 引入 `auditPageGeometry`、`formatAuditReport`（Playwright `await page.evaluate(auditPageGeometry, { minBufferPx: 4, ignoreSelectors: [...] })`）或开发态 `installFocusClipWatcher({ minBufferPx: 4, ignoreSelectors: [...] })`（`0.1.1` 已自动跳过分隔拖拽手柄、全出血画布与折叠边缘），100% 兜底跨文件封装黑盒。

#### 附：可直接合并进 `AGENTS.md` / `CLAUDE.md` 的极简规则模板
### 长表单目录与校验（form-outline-validation · 按需交互模式）
- **WHEN**：>=3 区块且 >=1.5× 视口的长表单。
- **MUST**：双栏用滚区外横向吸顶目录，无侧栏宽屏用无框竖向目录；初进不标红、提交全量标红+滚至首错(顶留 28px)+focus({preventScroll:true})+480ms 滚锁。
- **NEVER**：<=2 区块加目录、加左侧竖条/套卡、或遇首错 return。
```
