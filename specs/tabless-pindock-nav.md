# 现代 B 端无页签导航与「钉缩（Pin-Dock）」多任务架构

- ID: `tabless-pindock-nav`
- 简称: 无页签与钉缩多任务
- 官网对照页: https://aidevlib.com/specs#tabless-pindock-nav

## 规范摘要
现代 B 端 SaaS 彻底淘汰顶部历史记录多页签栏，将「低频回看历史」与「高频打断强保活」解耦：以 ⌘K 最近访问 + 微信式「钉缩（Pin-Dock）」多任务保活坞 + 洁净 URL 与侧滑抽屉，实现 0px 顶栏损耗、物理唯一保活与脏态零丢失。

## 正反方案对比
- **遵循规范**: 0px 顶部历史页签栏 + ⌘K 零输入最近访问（6~8 条）+ 微信式 Pin-Dock 保活坞（React 19 <Activity> 扁平池、物理唯一、双向 WAAPI FLIP 280ms/240ms、脏态离开三键逃生舱）+ 洁净 URL 与 Sheet 抽屉。
- **常见反例**: 沿袭 C/S 时代与老式后台模板在顶栏堆叠十几个历史页签，标题截断成满屏「订单详...」、白白吃掉 36~44px 表格屏效、关闭第 5 页强行回跳首页、⌘W 误杀整个系统，且 KeepAlive 引发内存泄露与脏数据过期。
- **工程原因**: 学术与头部 SaaS 实践已达成清晰共识：CMU CHI 2021《When the Tab Comes Due》（Chang et al.）证实超半数用户只开不关导致“页签雪崩（Tab Hoarding）”，把页签同时充当历史、待办、书签与暂存现场最终全部失效；NN/g《Tabs, Used Right》指出超过 5~7 个水平页签标题截断后可扫视性崩塌，用户仍会回头点左侧菜单，且浏览器 Tab 与应用内 Tab 叠罗汉违反“单行原则”；UC Irvine Gloria Mark 研究表明工作被打断后平均需 23 分 15 秒恢复心流，昂贵的从来不是“找回浏览历史”，而是“重建未提交的半成品表单现场”。Ant Design Pro（#220 / #6885）亦因 KeepAlive 缓存过期与内存失控悖论明确拒绝内置多页签。

## 量化指标影响
| 维度 | 遵循规范 | 常见反例 |
| --- | --- | --- |
| 信息密度 | +40px 表格垂直屏效 | -40px 挤压首屏（少 1.5 行） |
| 视觉噪声 | 0 历史标签 / 1~3 精准钉缩 | 12+ 截断页签 + 双层叠罗汉 |
| 认知负荷 | 低（历史与保活彻底解耦） | 极高（同名张冠李戴/关闭回跳） |
| AI 生成稳定性 | 98% 洁净路由无内存泄漏 | 38% KeepAlive 脏态与泄漏 |

## AI 约束提示词
```text
现代 B 端 SaaS 严禁在全局顶栏堆叠「历史记录多页签栏」，强制将「低频回看历史」与「高频打断保活」解耦：1. 全局采用洁净 URL 路由 + 面包屑 + 浏览器原生 ⌘+Click/中键多开，列表速览走侧滑 Sheet/Drawer 或弹性分栏；2. 历史回溯交给 0px 常驻占位的 ⌘K 命令面板（空输入即显最近访问 6~8 条单据 + 全局模糊检索）；3. 高价值半成品中断保活采用微信式「钉缩（Pin-Dock）」浮坞（主动显式钉住 1~3 枚直出胶囊，4~8 枚自动堆叠收纳，携带单号/金额与未保存标识；还原进入后胶囊立刻消失维持物理唯一；纯 GPU WAAPI 双向 FLIP 280ms 展开 / 240ms 缩回，零弹簧、零 transition-all；表单脏态触发返回/侧栏/⌘K 离开时自动弹出「确定关闭放弃 / 留在此页 / 📌 钉缩保留并离开」三键逃生舱；底层用 React 19 <Activity mode="visible" | "hidden"> 扁平池 0 卸载保活）；仅呼叫中心多线并行坐席或显式勾选多单比对允许局部受控对象级 Tabs。
```

## 现代 B 端三大替代架构支柱与例外边界矩阵
| 架构支柱 / 边界 | 解决的核心痛点 | 占位与保活机制 | 工程落地要点与约束 |
| --- | --- | --- | --- |
| 支柱 ① 微信式「钉缩（Pin-Dock）」 | 高频打断 · 半成品强保活 | React 19 <Activity> 池 | 主动显式钉住 1~3 个高价值半成品现场（4~8 个自动折叠堆叠浮标），带单号/金额摘要与未保存圆点；还原即从 Dock 消失（物理唯一）；纯 GPU WAAPI 280ms 放大展开 / 240ms 精准缩回；表单脏态离开自动弹「确定关闭放弃 / 留在此页 / 📌 钉缩保留并离开」 |
| 支柱 ② ⌘K 命令面板 + 最近访问 | 低频回看 · 秒回历史单据 | 0px 常驻高度损耗 | 替代“用顶栏页签记历史”：平时 0px 不占屏效，按 ⌘K / Ctrl+K 或点击顶栏入口秒唤，零输入直接展示最近访问的 6~8 条业务单据与页面，键入关键词即刻全局模糊检索直达 |
| 支柱 ③ 洁净 URL + 原生多开 + 抽屉 | 列表速览 · 多屏并排对比 | 原生路由 / Sheet / FCL | 每张单据拥有稳定可分享的洁净 URL，多屏/多单对照直接交给浏览器原生 ⌘+Click 或中键新开页签（绝不劫持 ⌘W）；列表高频速览改用右侧 Sheet 抽屉或弹性分栏，不打断筛选与滚动位置 |
| 例外边界（受控对象级局部 Tabs） | 呼叫中心坐席 / 勾选比对 | 局部受控 · 严禁全局化 | 仅在「呼叫中心高吞吐多线并行坐席（同时接听 3~5 位客户）」或「用户显式勾选多张单据进入同屏对比模式」等极端场景，在局部工作区启用带清晰业务单号、上限可控的对象级 Tabs |

### 为什么现代 B 端不做顶部历史多页签：学术实证与 5 大反模式
- 学术实证 ① · CMU CHI 2021《When the Tab Comes Due》（Chang et al.）：超半数用户对页签“只开不关”引发页签雪崩（Tab Hoarding），试图让同一排页签同时承担历史记录、待办清单、临时书签与表单暂存 4 种冲突角色，最终全部失效。
- 学术实证 ② · NN/g《Tabs, Used Right》/《Page Parking》：水平页签超过 5~7 个后标题被迫截断成「订单详...」，可扫视性崩塌，用户回头仍习惯点左侧菜单；且浏览器顶部一层 + 应用内一层违反“单行原则”，极易触发 ⌘W / Ctrl+W 误关整个系统。
- 学术实证 ③ · UC Irvine Gloria Mark 中断恢复研究：职场人被打断一次平均需要 23 分 15 秒才能完全回到原工作心流，核心损耗来自重建未保存的表单上下文与业务现场，而非“找不到刚才浏览过的链接”。
- 5 大典型产品与工程反模式：① 关闭焦点回跳黑洞（关闭第 5 页强行跳回第 1 首页）；② 双层标签栏认知冲突与 URL 破裂；③ 顶部 36~44px 常驻标签栏吃掉笔记本 1~1.5 行表格垂直屏效；④ KeepAlive 保活 vs 脏数据过期工程悖论（Ant Design Pro 官方 #220 / #6885 明确拒绝内置）；⑤ 多实例同名页签张冠李戴，极易误操作批错/删错单据。

### React 19 <Activity> 扁平保活池 + WAAPI 双向 FLIP 钉缩 + 脏态三键逃生舱骨架
```tsx
// 1. React 19 <Activity> 统一扁平保活池（0 卸载、0 DOM 搬移，表单与滚动 100% 保留）
<div className="relative flex-1 min-h-0">
  {mountedTasks.map((task) => (
    <Activity key={task.id} mode={activeTaskId === task.id ? 'visible' : 'hidden'}>
      <TaskWorkspaceSurface task={task} onRequestPin={(rect) => pinTask(task.id, rect)} />
    </Activity>
  ))}
</div>

// 2. 物理唯一性过滤：已还原到主画布的任务立即从 Pin-Dock 消失，1~3 直出、4~8 自动收纳
const dockTasks = pinnedTasks.filter((t) => t.id !== activeTaskId)
const visiblePills = dockTasks.slice(0, 3)
const overflowCount = Math.max(0, dockTasks.length - 3)

// 3. 双向坐标 FLIP 动效（纯 GPU WAAPI：280ms 从点击胶囊放大展开 / 240ms 精准缩回停靠位，零弹簧）
function runPinFlip(cardEl: HTMLElement, pillRect: DOMRect, direction: 'expand' | 'shrink') {
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return
  const cardRect = cardEl.getBoundingClientRect()
  const dx = pillRect.left + pillRect.width / 2 - (cardRect.left + cardRect.width / 2)
  const dy = pillRect.top + pillRect.height / 2 - (cardRect.top + cardRect.height / 2)
  const sx = Math.max(0.18, pillRect.width / Math.max(1, cardRect.width))
  const sy = Math.max(0.14, pillRect.height / Math.max(1, cardRect.height))
  const collapsed = `translate3d(${dx}px, ${dy}px, 0) scale(${sx}, ${sy})`
  const keyframes = direction === 'expand'
    ? [{ transform: collapsed, opacity: 0.4 }, { transform: 'translate3d(0,0,0) scale(1)', opacity: 1 }]
    : [{ transform: 'translate3d(0,0,0) scale(1)', opacity: 1 }, { transform: collapsed, opacity: 0.25 }]
  cardEl.animate(keyframes, {
    duration: direction === 'expand' ? 280 : 240,
    easing: 'cubic-bezier(0.22, 1, 0.36, 1)',
    fill: 'none',
  })
}

// 4. 脏态离开自动触发「三键逃生舱」（返回 / 切换侧栏 / ⌘K 跳转统一走拦截器）
<DirtyLeaveDialog
  onDiscardAndLeave={discardAndNavigate}
  onStay={cancelNavigation}
  onPinAndLeave={() => { pinActiveTaskWithFlip(); proceedNavigation() }}
/>
```

### 5 个关键交互与动效实现细节
- **1. 微信式「钉缩（Pin-Dock）」物理唯一性**: 同一任务绝不同时存在于主画布与悬浮坞中：点击 Dock 胶囊还原进入页面后，该胶囊立即从 Dock 移除；再次点击「📌 钉缩」才重新停靠回 Dock，建立单一实体、零双份心智割裂的空间直觉。
- **2. 纯 GPU WAAPI 双向坐标 FLIP（280ms 展开 / 240ms 缩回）**: 利用 getBoundingClientRect() 计算胶囊点击点与主卡片中心的相对位移与缩放比，仅驱动 transform: translate3d(...) scale(...) 与 opacity，使用克制减速曲线 cubic-bezier(0.22, 1, 0.36, 1)，零弹簧回弹、零 transition-all，并在 prefers-reduced-motion 下瞬时收敛。
- **3. 脏态离开自动触发「三键逃生舱」**: 当用户编辑表单处于脏态时，无论点击返回按钮、切换左侧导航还是通过 ⌘K 跳转，统一弹出三键逃生舱：「确定关闭放弃」/「留在此页」/ 主操作「📌 钉缩保留并离开」，把烦人的阻断弹窗升级为一键无损保活通道。
- **4. React 19 <Activity> 扁平池实现 0 卸载、0 DOM 搬移**: 用 React 19 内置 <Activity mode="visible" | "hidden"> 替代老式手写 KeepAlive 缓存壳：隐藏态保留表单输入、筛选条件、滚动条位置与内部状态，同时自动暂停副作用与低优渲染，既不丢现场也避免陈旧列表污染。
- **5. 1~3 枚直出胶囊 + 4~8 枚自动收纳 + 业务动态摘要**: Dock 胶囊拒绝笼统标题（如「订单详情」），强制携带业务单号、关键金额/对象名与琥珀色未保存状态标识（如「PO-089 · ¥48,200 · 未保存」）；最多直出 3 枚胶囊，第 4~8 枚自动折叠为紧凑堆叠浮标，绝不遮挡主表格底栏。

### 架构边界与实机验收红线
- **0px 顶部历史页签栏红线（表格垂直屏效 +36~44px）**: 全局主布局（AppShell）内禁止新增「每点一个菜单就追加一个顶部历史页签」的横向标签条；所有导航与面包屑统一归入单行顶栏，把垂直空间完整交还给高密度表格与表单。
- **物理唯一性与保活无损验收**: 任意表单输入文本并钉缩后，主画布切去其他菜单再点击 Dock 胶囊还原，表单内全部未保存输入与滚动位置必须 100% 保留，且还原瞬间对应胶囊从 Dock 立即消失，不出现“主画面 + 胶囊”双份并存。
- **脏态三键逃生舱全路径拦截验收**: 表单脏态下测试「点击面包屑返回」「点击左侧导航菜单」「使用 ⌘K 最近访问跳转」三条路径，必须全部命中三键逃生舱，点击「📌 钉缩保留并离开」后自动钉缩当前现场并直达目标路由。
- **洁净 URL、原生多开与零回跳黑洞验收**: 单据与列表全部拥有独立可复制的洁净 URL，支持浏览器 ⌘+Click / 中键新开页签并排对比；按 ⌘K 空输入即可秒回最近访问 6~8 条单据，彻底杜绝“关闭第 5 页强制跳回首页”与 ⌘W 误杀全站。
- **例外边界审批门禁（严禁滥用对象级 Tabs）**: 仅「呼叫中心多线并行坐席」或「显式勾选多单据进入同屏比对」经架构评审后允许在局部工作区开启受控对象级 Tabs，且必须附带清晰业务单号标识与明确上限，不得演变为全局历史页签栏。

## 完整工程落地指令模板
```markdown
【AIDevLib 现代 B 端无页签导航与「钉缩（Pin-Dock）」多任务架构指令】
请针对「{{TARGET}}」执行现代 B 端 SaaS 导航与多任务架构设计（或重构）：彻底废除顶部历史记录多页签栏，严格落实「低频回看历史」与「高频打断强保活」解耦架构，兼顾表格屏效、脏态零丢失与洁净路由体验。

### 一、反模式清零红线（为什么不做顶部历史多页签）
- 严禁在全局顶栏实现“每打开一个页面就追加一个历史页签”的横向标签栏（避免 CMU CHI 2021 页签雪崩、NN/g 5~7 个以上标题截断成「订单详...」、双层标签栏与 ⌘W 误关全站、36~44px 垂直屏效损耗、关闭焦点回跳首页以及 Ant Design Pro #220/#6885 所指出的 KeepAlive 脏数据过期与内存泄漏悖论）。
- 例外边界：仅在「呼叫中心高吞吐多线并行坐席（类 Salesforce Service Console）」或「用户显式勾选多单据同屏比对」等极端场景，才允许在局部工作区启用带清晰业务单号且有数量上限的受控对象级 Tabs。

### 二、三大核心替代架构支柱（必须成套落地）
1. 支柱 ① · 微信式「钉缩（Pin-Dock）」多任务保活坞（替代 KeepAlive 多页签）：
   - 主动显式保活：仅用户点击「📌 钉缩」或在脏态离开时选择「钉缩保留并离开」，才把高价值半成品现场收入右下/侧边浮动 Dock；Dock 直出 1~3 枚高辨识度胶囊（强制展示业务单号/对象名 + 关键金额/摘要 + 未保存状态标识），第 4~8 枚自动收纳为紧凑堆叠浮标。
   - 物理唯一性：点击某枚胶囊还原进入主画布后，该胶囊立刻从 Dock 消失（同一任务不同时出现在主画布与 Dock 两处）。
   - 双向坐标 FLIP 动效：使用纯 GPU WAAPI（仅驱动 transform: translate3d/scale 与 opacity，cubic-bezier(0.22, 1, 0.36, 1)，零弹簧回弹、零 transition-all），点击胶囊从精确点击坐标 280ms 放大展开为主卡片，点击钉缩 240ms 精准缩回停靠位；兼容 prefers-reduced-motion: reduce。
   - 脏态自动触发三键逃生舱：当表单存在未保存修改时，无论用户点击返回、切换左侧菜单还是触发 ⌘K 跳转，统一弹出三键提示：「确定关闭放弃」 / 「留在此页」 / 主按钮「📌 钉缩保留并离开」（点击后先执行 FLIP 钉缩保活，再立即导航至目标页）。
   - 技术保活范式：采用 React 19 <Activity mode="visible" | "hidden"> 统一扁平池维护活跃与钉缩任务（0 组件卸载、0 DOM 搬移，表单草稿、下拉与滚动位置 100% 保留）。
2. 支柱 ② · ⌘K 全局命令面板 + 零输入「最近访问（Recent）」：
   - 0px 常驻垂直高度损耗；按 ⌘K / Ctrl+K 或点击顶栏轻量触发器唤起，空输入状态直接展示最近访问的 6~8 条业务单据/页面（带类型与时间摘要），输入关键词即时支持全局单据、菜单与快捷操作模糊检索直达。
3. 支柱 ③ · 洁净 URL 路由 + 浏览器原生多开 + 侧滑抽屉/弹性分栏：
   - 每条业务单据具备稳定洁净的 URL，天然支持分享、浏览器前进/后退与 ⌘+Click / 鼠标中键原生新开多标签并排对比；列表高频速览优先使用右侧 Sheet 抽屉或弹性分栏（类 SAP Fiori FCL），保留原列表筛选与滚动上下文。

### 三、实机验收红线
- 全局顶栏 0px 历史页签占位，列表页垂直可见行数显著提升；全站无关闭回跳首页黑洞与同名「订单详...」混淆。
- 表单脏态下测试返回、切侧栏菜单与 ⌘K 跳转三条离开路径，均弹出三键逃生舱；点击「📌 钉缩保留并离开」后，再点 Dock 胶囊还原，所有输入内容 100% 完好且该胶囊从 Dock 立即消失。
- 双向 FLIP 动效流畅无抖动，严禁使用 transition-all，完整兼容浅色/深色主题与 prefers-reduced-motion: reduce。
```
