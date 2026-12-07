# 滚动条样式与容器边界隔离规范

- ID: `scrollbar-craft`
- 简称: 滚动条与容器隔离
- 官网对照页: https://aidevlib.dev/specs#scrollbar-craft

## 规范摘要
建立全悬浮 0px 占位滚动条体系：根页面隐藏原生经典白轨并配全局悬浮 <ViewportScrollbar />（保留 100% 原生 window 滚动），弹窗与侧栏采用 <ScrollArea> 内容内侧悬浮，虚拟列表/粘性表格按需挂局部 .dx-scrollbar。

## 正反方案对比
- **遵循规范**: 根页面 @media (any-pointer: fine) 隐藏原生白轨 + fixed <ViewportScrollbar />（避让顶栏、900ms 自动淡出、可拖拽、0px 占位）；弹窗/侧栏用 Radix <ScrollArea>；原生表/虚拟列表挂作用域 .dx-scrollbar + @supports 隔离 Firefox。
- **常见反例**: 删掉样式赌系统默认（Windows、外接鼠标 macOS 与 WebView 退回 15px 丑白轨切开顶栏），或写全局 *::-webkit-scrollbar 永久扣出 10px 右槽，或用外层 sticky 滚动切开页脚并嵌套双滚轨。
- **工程原因**: 在 Windows、外接鼠标的 macOS 以及桌面端 WebView 中，系统默认会画一条 15px 宽的白底硬边框滚动槽直接切穿吸顶导航与通栏深色块；若改写全局 *::-webkit-scrollbar 又会强行夺走 10px 布局宽度。唯有“隐藏根原生经典轨 + 挂载 0px 悬浮 <ViewportScrollbar /> + 局部 <ScrollArea>”才能全平台实现真正零占位、不切通栏且可流畅拖拽的现代体验。

## 量化指标影响
| 维度 | 遵循规范 | 常见反例 |
| --- | --- | --- |
| 信息密度 | 全站 0px 悬浮覆盖 | 15px 经典白轨切裂通栏 |
| 视觉噪声 | 顶栏与页脚 0px 切割缝 | 双重嵌套滚轨 + 右缝 |
| 认知负荷 | 低（滚动浮现 / 静止隐去） | 高（粗白槽视觉割裂） |
| AI 生成稳定性 | 99% Win/Mac/WebView 一致 | 36% 跨端必现占位白轨 |

## AI 约束提示词
```text
严格落地全悬浮 0px 占位滚动条三层架构：1. 根页面（html/body）禁止赌系统默认（Windows/外接鼠标/WebView 会出 15px 丑白轨）也禁止 h-screen 劫持 window 滚动，用 @media (any-pointer: fine) 隐藏 html 原生轨并挂载 fixed 全局悬浮 <ViewportScrollbar />（避让顶栏 top-14 sm:top-16、rAF 零重渲染同步、900ms 自动淡出、支持拖拽与轨道跳转、双明暗描边适配纯白/纯黑通栏）；2. 弹窗 DialogBody / 侧栏 / 面板统一用 Radix <ScrollArea> 实现 0px 内容内侧悬浮胶囊并隔离页眉页脚；3. 仅虚拟列表与 sticky 表头表格挂局部 .dx-scrollbar（Firefox 隔离在 @supports not selector(::-webkit-scrollbar) 内），绝不污染全局 * 且严禁双轨嵌套；4. 分段栏/选项卡严禁套裸 overflow-x-auto p-1 -m-1（中文 inline-flex 亚像素取整差会凭空触发 15px 幽灵横滚条），必须在 globals.css 定义 .no-scrollbar 并配套桌面端 sm:overflow-visible sm:p-0 sm:m-0（宽栏用 lg:）。
```

## 全悬浮 0px 占位滚动条三层架构矩阵
| 容器层级 | 推荐方案 | 右侧占位 | 实施要点与跨端物理原理 |
| --- | --- | --- | --- |
| 1. 全局页面根滚动 (html/body) | 隐藏白轨 + <ViewportScrollbar /> | 0px 全端一致 | 在 @media (any-pointer: fine) 中对 html 设 scrollbar-width: none 与 html::-webkit-scrollbar { display: none } 保留 100% 原生 window 滚动（触屏手机仍走原生），挂载 fixed 全局悬浮 <ViewportScrollbar />（避让吸顶顶栏、滚动/悬停浮现、900ms 淡出、支持拖拽与双明暗描边） |
| 2. 弹窗/侧栏/面板局部滚动 | shadcn <ScrollArea> | 0px 跨端悬浮 | 常规局部滚动区（DialogBody、侧栏、抽屉、代码预览）统一采用 Radix <ScrollArea>（或 OverlayScrollbars），隐藏原生滚条并将胶囊滑块叠绘在内容右内侧，零占位挤压 |
| 3. 虚拟列表 / sticky 表格 | 作用域 .dx-scrollbar | 10px 透明槽 | 仅对必须保留原生滚动容器的虚拟列表与 sticky 表头表格挂局部 .dx-scrollbar（10px 透明槽 + 6px content-box 胶囊滑块），并将 Firefox 的 scrollbar-width/color 严格隔离在 @supports not selector(::-webkit-scrollbar) 内 |
| 4. 边界隔离与单轨纪律 | 三段式唯一 Body | 0 嵌套 / 0 右缝 | 严禁用 h-screen overflow-hidden 劫持整页 window 滚动；弹窗 Header / Footer 用 shrink-0 置外，严禁外层 overflow-y-auto + sticky 切开页脚与 × 按钮；Body 内严禁再套第二层 max-h-* overflow-y-auto |
| 5. 分段栏/选项卡防幽灵滚条 | no-scrollbar + sm:overflow-visible | 0 灰条 | 2~4 项分段栏/标签栏桌面端禁止套裸 overflow-x-auto（中文 inline-flex 亚像素取整差会凭空触发 15px 横向灰条）；必须真正在 globals.css 定义 .no-scrollbar（Tailwind 默认未内置），桌面端用 sm:overflow-visible sm:p-0 sm:m-0（宽栏用 lg:）撤掉多余滚动盒 |

### 关键视口与边界说明
- 为什么不能“删掉样式赌系统默认”：一旦连接外接鼠标、运行在 Windows/Linux 或嵌入桌面 IDE WebView 中，浏览器会立刻渲染一条 15px 宽的经典白底带边框滚动槽，把通栏导航栏（SiteHeader）和纯黑通栏区块右边缘硬生生切开。
- 为什么不能用 h-screen overflow-hidden 劫持整页滚动：把整页包进自建 div 滚动容器会破坏浏览器地址栏收起、锚点定位、吸顶导航原生惯性、第三方滚动监听与打印分页；正确做法是保持 100% 原生 window 滚动，仅隐藏根经典轨并叠放轻量 fixed <ViewportScrollbar />。
- 为什么 2 个 Tab 的短分段栏也会冒出 15px 灰横条：给 SegmentedControl 套裸 overflow-x-auto p-1 -m-1 保护聚焦环时，中文 inline-flex 在不同 DPR 下常出现 0.5px 亚像素取整差（clientWidth = 249px vs scrollWidth = 250px），且 Tailwind 默认未内置 .no-scrollbar；桌面端必须用 no-scrollbar + sm:overflow-visible sm:p-0 sm:m-0（宽栏用 lg:）撤掉多余滚动盒。

### 根视口隐藏白轨 + <ViewportScrollbar /> + <ScrollArea> + 局部 .dx-scrollbar 标准骨架
```tsx
/* 1. globals.css：精准指针设备隐藏根原生经典白轨（保留原生 window 滚动 + 触屏原生） */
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

/* 分段栏 / 选项卡防幽灵横滚条（Tailwind 默认未内置，必须真正在 globals.css 定义） */
.no-scrollbar { scrollbar-width: none; -ms-overflow-style: none; }
.no-scrollbar::-webkit-scrollbar { display: none; }

/* 2. 全局根壳（SiteShell）：挂载 0px 悬浮 <ViewportScrollbar />，避让吸顶 SiteHeader */
<SiteShell>
  <SiteHeader />
  <main>{children}</main>
  {/* fixed right-0 top-14 sm:top-16 bottom-1.5 z-40 · rAF 同步 window.scrollY · 900ms 淡出 · 支持拖拽 */}
  <ViewportScrollbar />
</SiteShell>

/* 3. 局部弹窗 / 侧栏：Radix <ScrollArea> 0px 内容内侧悬浮胶囊 */
<DialogContent size="md">
  <DialogHeader>...</DialogHeader>
  <ScrollArea className="min-h-0 flex-auto">
    <div className="px-4 pt-1 pb-4">{/* 唯一滚动区，严禁套第二层滚动 */}</div>
  </ScrollArea>
  <DialogFooter>...</DialogFooter>
</DialogContent>

/* 4. 分段栏 / 选项卡防幽灵横滚条包装器（5 项以上宽栏改用 lg:） */
<div className="no-scrollbar min-w-0 max-w-full overflow-x-auto p-1 -m-1 sm:m-0 sm:overflow-visible sm:p-0">
  <SegmentedControl ... />
</div>
```

### 核心 CSS 细节
- **1. 根文档隐藏经典白轨 + <ViewportScrollbar /> 零占位悬浮与双明暗描边**: 通过 @media (any-pointer: fine) 隐藏 html 原生白轨（html.clientWidth === window.innerWidth），由避让顶栏（top-14 sm:top-16）的 fixed <ViewportScrollbar /> 用 rAF + translate3d 同步滑块；滚动浮现、停止 900ms 自动淡出，悬停右侧 12px 感应区或拖拽柔扩至 8px，半透明底色配 0.5px 反向微描边兼顾纯白与纯黑通栏。
- **2. 常规局部滚动容器首选 <ScrollArea> 实现跨端 0px 悬浮**: 放弃已淘汰的 overflow: overlay；弹窗 DialogBody、侧栏与抽屉使用 Radix <ScrollArea> 隐藏原生滚条并将胶囊滑块悬浮叠绘在内容右内侧，Windows 与 macOS 视觉完全一致且绝不挤占布局宽度。
- **3. 虚拟列表 / sticky 表格仅挂作用域 .dx-scrollbar + @supports 隔离**: 依赖原生滚动事件的虚拟列表与 sticky 表头表格只给局部元素加 .dx-scrollbar（10px 透明槽 + 6px content-box 胶囊），Firefox 的 scrollbar-width/color 严守在 @supports not selector(::-webkit-scrollbar) 内部，绝不污染全局 * 或覆盖 Chromium。
- **4. 三段式唯一 Body 滚动 + >= 4px 聚焦环保护**: 弹窗 Header / Footer 使用 shrink-0 置外杜绝外层 sticky 滚条切开页脚与挤偏 ×；正文内严禁再套第二层 max-h-* overflow-y-auto；滚动区顶部保留 pt-1（或工具栏 p-1 -m-1）保护 3px 聚焦环。
- **5. 分段栏 / 选项卡 .no-scrollbar 与桌面端 sm:overflow-visible 撤盒**: 中文 inline-flex 分段栏在裸 overflow-x-auto p-1 -m-1 下极易因亚像素取整差（clientWidth = 249px vs scrollWidth = 250px）凭空触发 15px 经典横向灰滚条，且 Tailwind 默认未内置 .no-scrollbar；必须在 globals.css 显式定义 .no-scrollbar，并在桌面端加 sm:overflow-visible sm:p-0 sm:m-0（5 项以上宽栏用 lg:）撤掉多余滚动盒。

### 工程护栏
- **根视口 0px 占位与零 15px 经典白轨验收**: 在禁用 --hide-scrollbars 的桌面 Chromium / Windows / 外接鼠标环境下，必须满足 document.documentElement.clientWidth === window.innerWidth，通栏 SiteHeader 与深色 Banner 右缘无 15px 经典白轨或 10px 占位槽。
- **<ViewportScrollbar /> 悬浮、避让与拖拽交互验收**: 滚动后 [data-slot="viewport-scrollbar"] 立即显现且位于 SiteHeader 下方（不遮挡顶栏按钮），静止 ~900ms 自动淡出，悬停右侧热区重新浮现，拖拽滑块与点击轨道均可精准驱动 window.scrollY，且严格尊重 prefers-reduced-motion。
- **局部容器分层选型与零全局覆写检查**: 全仓 CSS 严禁全局 *::-webkit-scrollbar；常规弹窗/侧栏采用 <ScrollArea>，原生表格/虚拟列表采用局部 .dx-scrollbar（Firefox 隔离在 @supports 内），严禁外层 sticky 滚动与双层嵌套滚轨。
- **短表单零滚条与头尾 0px 右缝验收**: 长内容滚动时 Header 与 Footer 右边界与外框差值严格为 0px；桌面常规短表单满足 scrollHeight <= clientHeight；滚动区首行输入聚焦环四边完整无裁切。
- **分段栏 / 选项卡零幽灵横向灰滚条验收**: 桌面端遍历所有 [role="tablist"] 父包装容器，必须满足 tablistParent.scrollHeight === tablistParent.clientHeight 且 tablistParent.scrollWidth <= tablistParent.clientWidth；全仓严禁出现未配 .no-scrollbar 的裸 overflow-x-auto p-1 -m-1 分段栏包装器。

## 完整工程落地指令模板
```markdown
【AIDevLib 全悬浮 0px 占位滚动条与容器边界隔离工程重构指令】
请针对「{{TARGET}}」实施完整的全悬浮 0px 占位滚动条架构改造：彻底消灭 Windows、外接鼠标 macOS 与桌面 WebView 中 15px 经典白轨切开顶栏的顽疾，彻底清除有害的全局 *::-webkit-scrollbar 占位槽与分段栏下的 15px 幽灵横向灰滚条，同时统一局部弹窗/侧栏悬浮胶囊与单轨边界隔离。

### 执行步骤
1. 清理全局 CSS：删除所有裸写的全局 *::-webkit-scrollbar 与未隔离的全局 scrollbar-width / scrollbar-color；改用 @media (any-pointer: fine) 隐藏根文档 html 原生经典白轨（保留 100% 原生 window 滚动物理与触屏原生体验），并在 globals.css 中显式定义局部 .dx-scrollbar 与 .no-scrollbar（Tailwind 默认未内置 .no-scrollbar）。
2. 新建并挂载全局悬浮覆盖滚动条组件 <ViewportScrollbar /> 到顶层布局壳（SiteShell / Layout），使其避让吸顶顶栏、0px 悬浮覆盖在视口右内侧并支持平滑拖拽与轨道跳转。
3. 升级局部滚动容器：弹窗 DialogBody、侧栏与面板优先改用 shadcn <ScrollArea>（Radix ScrollArea）实现跨端 0px 悬浮胶囊；必须保留原生滚动的虚拟列表或 sticky 表头表格按需挂局部 .dx-scrollbar；同时将所有外层 overflow-y-auto + sticky 头尾重构为三段式 Flex 唯一正文滚动，拆除双层嵌套滚轨。
4. 排查全仓分段栏/选项卡：找出所有包在 SegmentedControl / Tabs 外层的裸 overflow-x-auto p-1 -m-1，统一升级为 no-scrollbar + 桌面端 sm:overflow-visible sm:p-0 sm:m-0（宽栏用 lg:），根治亚像素取整差导致的 15px 幽灵横滚条。

### 一、第一层：全局页面根滚动（隐藏经典白轨 + <ViewportScrollbar /> 0px 悬浮）
- 严禁“删掉样式赌系统默认”（Windows / 外接鼠标 / WebView 必现 15px 丑白轨切穿顶栏），也严禁用 h-screen overflow-hidden 劫持整页 window 滚动。
- 在全局 CSS 中仅对精准指针设备隐藏根原生轨：
  @media (any-pointer: fine) { html { scrollbar-width: none; } html::-webkit-scrollbar { display: none; } }
- 实现 <ViewportScrollbar />（client component）：
  - fixed 定位在吸顶顶栏下方（如 fixed right-0 top-14 sm:top-16 bottom-1.5 z-40 hidden w-3 select-none [@media(any-pointer:fine)]:block），绝不遮挡顶栏按钮或右下角回到顶部按钮。
  - 用 coalesced requestAnimationFrame 直接更新滑块 DOM ref 的 height 与 transform: translate3d(0, y, 0)（零滚动期 React 重渲染）；监听 window scroll/resize（passive: true）、ResizeObserver(body/documentElement) 与路由变化；内容未溢出时自动隐藏。
  - 显隐与视觉：滚动时立即浮现，停止 900ms 自动淡出，悬停右侧 12px 感应轨或拖拽时常亮并由 6px 柔扩至 8px；滑块采用半透明墨/银底色配 0.5px 反向微描边，兼顾纯白与纯黑通栏区块；仅过渡 opacity/width/background-color（严禁 transition-all），尊重 prefers-reduced-motion。
  - 交互完备：滑块支持 pointerdown + setPointerCapture 1:1 实时拖拽（window.scrollTo instant）并临时禁选文字，点击轨道空白处按比例跳转。

### 二、第二层：常规局部滚动容器（弹窗 / 侧栏 / 抽屉 -> <ScrollArea> 0px 内侧悬浮）
- 放弃已废弃的 overflow: overlay；常规弹窗 DialogBody、侧栏与面板统一采用 Radix <ScrollArea>（shadcn ScrollArea）或 OverlayScrollbars，隐藏原生滚条并将胶囊滑块叠绘在内容右内侧（0px 占位、Windows 与 macOS 视觉一致）。
- 三段式结构隔离：外层 flex flex-col（不加 overflow-y-auto，弹窗外壳不加 overflow-hidden）-> Header（shrink-0 pb-3 pr-11）+ 唯一滚动区 Body（<ScrollArea className="min-h-0 flex-auto">，内部留 px-4 pt-1 pb-4 保护首行 3px 聚焦环）+ 不透明通栏 Footer（mt-auto shrink-0 border-t color-mix）；严禁外层 sticky 滚动切开页脚右缘，严禁正文内再套第二层 max-h-* overflow-y-auto。

### 三、第三层：必须原生滚动的局部例外（虚拟列表 / sticky 表头表格 -> 局部 .dx-scrollbar）
- 仅给对应元素挂局部类名 .dx-scrollbar（10px 透明槽 + border: 2px solid transparent; background-clip: content-box; border-radius: 9999px 形成 6px 胶囊滑块），并将 Firefox 的 scrollbar-width: thin / scrollbar-color 严格包裹在 @supports not selector(::-webkit-scrollbar) 内，严禁污染全局 * 或 html。

### 四、分段栏/选项卡幽灵横滚条根治（防亚像素 15px 灰条）
- 常见故障：给 2~4 项 SegmentedControl 或 Tabs 外层套裸 overflow-x-auto p-1 -m-1 时，中文 inline-flex 在经典滚动条浏览器或 WebView 下极易因亚像素取整差（clientWidth = 249px vs scrollWidth = 250px）凭空触发 15px 横向灰滚条，直接把下方分隔线撑歪。
- 根治步骤：
  1. 在 globals.css 中显式声明 .no-scrollbar（Tailwind 默认并未内置）：.no-scrollbar { scrollbar-width: none; -ms-overflow-style: none; } .no-scrollbar::-webkit-scrollbar { display: none; }
  2. 全仓搜索所有裸 overflow-x-auto p-1 -m-1 的分段栏与选项卡包装器：2~4 项控件统一改为 no-scrollbar min-w-0 max-w-full overflow-x-auto p-1 -m-1 sm:m-0 sm:overflow-visible sm:p-0；5 项以上较宽控件改用 lg:m-0 lg:overflow-visible lg:p-0，确保小屏无轨可滑、桌面端彻底撤销多余滚动盒。

### 五、实机验收红线
- 在显示经典系统滚动条的桌面环境下（如关闭 --hide-scrollbars），document.documentElement.clientWidth === window.innerWidth（0px 占位），通栏顶栏与纯黑区块右缘无 15px 经典白轨。
- 桌面端遍历页面所有 [role="tablist"] 父容器，必须全部满足 tablistParent.scrollHeight === tablistParent.clientHeight 且 tablistParent.scrollWidth <= tablistParent.clientWidth，分段栏下方零 15px 幽灵横向灰滚条。
- 滚动页面时 <ViewportScrollbar /> 在顶栏下方平滑浮现、静止约 900ms 淡出、悬停重现且拖拽可精准驱动 window.scrollY；弹窗长内容滚动时 Header/Footer 右缘 0px 缝隙且零双层嵌套滚轨；严禁 transition-all，完整兼容浅色/深色主题与 prefers-reduced-motion: reduce。
```
