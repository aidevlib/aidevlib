# 现代 B 端无页签多任务对照模式（Pin-Dock + 左右分屏）

- ID: `tabless-pindock-nav`
- 类型: B 端交互设计模式（按场景按需选用）
- 简称: 无页签与多任务对照
- 官网对照页: https://aidevlib.com/specs#tabless-pindock-nav

## 规范摘要
现代 B 端彻底淘汰顶部历史多页签栏，围绕「详情页收起查看」「左右分屏对照填写」「脏表单自动钉缩防丢」与「⌘K 最近访问 + 洁净 URL」四大高频场景，解耦低频历史回看与高频多任务对照，实现 0px 顶栏损耗、跨框架保活与窄屏自动降级。

## 正反方案对比
- **遵循规范**: 0px 顶部历史页签栏 + 详情页一键收起至 Pin-Dock 浮坞保活 + 单层容器 1px 中线左右分屏对照（左表右详或双详并排，各自独立滚动）+ 脏表单离开三键逃生舱 + ⌘K 最近访问与洁净 URL。
- **常见反例**: 沿袭 C/S 时代与老式后台模板在顶栏堆叠十几个历史页签：标题截断成满屏「详情...」、白白吃掉 36~44px 垂直屏效、对照单据抄数据时被迫在多个 Tab 间来回盲切，且 KeepAlive 引发内存泄露与脏数据过期。
- **工程原因**: 学术与头部 SaaS 实践已达成清晰共识：CMU CHI 2021《When the Tab Comes Due》（Chang et al.）证实超半数用户只开不关导致“页签雪崩（Tab Hoarding）”；NN/g《Tabs, Used Right》指出超过 5~7 个水平页签标题截断后可扫视性崩塌；UC Irvine Gloria Mark 研究表明工作被打断后平均需 23 分 15 秒恢复心流。真实 B 端操作员之所以依赖页签，核心诉求其实只有三件事：一是看合同/审批详情时临时收起去查另一条单据（用「详情页收起查看」保活上下文远胜堆叠页签），二是一边看合同/订单详情一边填付款或入库表单（用「左右分屏对照」同屏核对彻底消除来回切 Tab 抄错数字），三是未保存草稿不被意外打断丢失（用「脏态三键逃生舱 + Pin-Dock 浮坞」无损保活）。

## 量化指标影响
| 维度 | 遵循规范 | 常见反例 |
| --- | --- | --- |
| 信息密度 | +40px 屏效 / 同屏对照 0 切换 | -40px 挤压首屏（少 1.5 行） |
| 视觉噪声 | 0 历史标签 / 单层 1px 中线分屏 | 12+ 截断页签 + 盲切抄数 |
| 认知负荷 | 低（收起查看 + 左右对照解耦） | 极高（同名张冠李戴/切页失焦） |
| AI 生成稳定性 | 98% 跨框架保活与窄屏降级 | 38% KeepAlive 脏态与泄漏 |

## AI 约束提示词
```text
现代 B 端严禁在全局顶栏堆叠「历史记录多页签栏」，围绕四大按需选配场景按宿主技术栈等价落地：1. 详情页收起查看：合同/订单/审批等详情页一键收起至右下角 Pin-Dock 浮坞，无损保留滚动位与展开上下文（物理唯一）；2. Pin-Dock 确定性视觉与双向动画：固定右下角 right: 20px; bottom: 20px; z-index: 40（严禁底部居中；桌面 >=1280px 遇右侧概况栏仅过渡 right 避让至 calc(asideWidth + 24px)），1~3 项用 236px 宽纵向 8px 间距排列配顶栏「暂存任务 · N / 贴边收起（折成 h-10 角标）」、单卡 236×54px 圆角 12px 双行微卡（左 28×28 域标 + 中 12px 标题/6px 琥珀点 + 11px tabular-nums 副标 + 右 24×24 ×），4~8 项自动折为 h-12 圆角 16px 双叠片触发卡 + w-80 max-h-[320px] Popover 含「清理无修改」；收起用 document.body Portal Ghost 轻量骨架 240ms FLIP（scaleX∈[0.14,0.45]、scaleY∈[0.08,0.35]）+ 60ms 延迟 160ms 卡片轻浮现，展开在 useLayoutEffect/nextTick 用 280ms 反向 FLIP 且 fill: "none"（零残留 transform）；3. 左右分屏对照：单层容器 1px 中线分隔（严禁左右各套重阴影卡片），左表右详或双详并排 1:1 / 55:45 各自独立滚动，视口 <1024px 或单栏 <360px 降级抽屉/单栏；4. 脏表单离开触发三键逃生舱并跨框架保活（React 19 <Activity> / React 18 Store / Vue <KeepAlive :include :max="8"> + Pinia），历史回溯交由 ⌘K 最近访问与洁净 URL。
```

## 现代 B 端无页签四大核心多任务场景与例外边界矩阵
| 核心场景 / 边界 | 解决的真实痛点 | 容器与保活机制 | 工程落地要点与降级约束 |
| --- | --- | --- | --- |
| 场景 ① 详情页收起查看（Collapsible Detail） | 右下角 236×54px 双行微卡 | 1~3 直出 / 4~8 叠卡 | 有固定边界的详情页一键收起至右下角 Pin-Dock（right: 20px; bottom: 20px; z-index: 40，严禁底部居中），保活滚动位与展开上下文；点击微卡物理唯一还原，点击顶栏「贴边收起」折成 h-10 角标 📌 N |
| 场景 ② 左右分屏对照（Split-Screen Compare） | 边看参考详情边填表单 / 双详核对 | 单层 1px 中线双栏（各自独立滚动） | 单层容器内以 1px 竖向中线分隔（严禁左右各套重阴影大卡片），支持 1:1 或 55:45（可调）配比、左右各自 min-height: 0; flex: 1 独立滚动、切换右侧对照单据或从浮坞拉入右侧、一键退出分屏；视口 < 1024px 或单栏 < 360px 自动降级为抽屉（Drawer/Sheet）或单栏切换 |
| 场景 ③ 脏表单自动钉缩 + 双向 FLIP 动画 | 240ms Ghost 缩入 / 280ms 弹回 | React <Activity> / Vue <KeepAlive> | 脏表单离开触发三键逃生舱；收起时在 body 挂载轻量 Ghost 骨架替身 240ms FLIP 飞向右下角（严禁直接缩放真实整页），展开在 useLayoutEffect/nextTick 执行 280ms 反向 FLIP 且必须设 fill: "none" 防破坏页内 fixed 浮层 |
| 场景 ④ ⌘K 最近访问 + 洁净 URL 原生多开 | 低频回看 · 跨窗口独立对照 | 0px 常驻高度损耗 | 按 ⌘K / Ctrl+K 零输入直接展示最近访问 6~8 条单据与模糊检索；每条单据拥有稳定洁净 URL，支持浏览器原生 ⌘+Click / 中键新开标签；仅呼叫中心多线坐席等极端场景经评审允许局部受控对象级 Tabs |

### 全球与国内头部 B 端 SaaS 导航架构共识对照表
从 Linear / Stripe / SAP Fiori 到 Notion（Web vs Electron）与 Salesforce（Standard vs Console），清晰呈现现代 Web SaaS 的行业分水岭。

| 产品与设计体系 | 顶部历史页签 | 多任务与对照方案 | 核心设计分水岭与启示 |
| --- | --- | --- | --- |
| Linear / Stripe / Attio / Ramp / HubSpot / Shopify Polaris / Workday | 无（0px 顶栏） | ⌘K + 洁净 URL + 抽屉/分栏 | 全球新一代高密 SaaS 绝对共识：单据直连独立 URL，⌘K 瞬达搜索与最近访问，浏览器原生中键/⌘+Click 多开对比 |
| Notion（Web vs Electron 桌面端） | Web 无 / 桌面有 | 宿主环境分水岭 | Web 端因外层已有浏览器页签坚决不做应用内页签；仅独立 Electron 桌面端脱离浏览器壳后才提供原生顶栏页签 |
| SAP Fiori / NetSuite / Odoo | 无历史标签栏 | Recent + 弹性分栏 FCL | 重型 ERP 典范：SAP Fiori 以 Recent Activities + Flexible Column Layout（左右分屏对照）替代传统多页签 |
| Salesforce Lightning（Standard vs Console） | 标准无 / 坐席局部有 | 场景分级开关 | 常规业务应用（Standard）严格无多页签；仅高频呼叫中心多线客服坐席（Service Console）显式开启受控对象级 Workspace Tabs |
| 阿里云 OneConsole / 纷享销客 | 去历史标签化 | 最近访问 + 快捷收藏 + 抽屉 | 国内云控制台与现代 CRM 已从早期堆叠页签演进为「最近访问 + 自定义快捷入口 + 抽屉/分屏速览」，解放表格垂直屏效 |
| 金蝶 / 用友 / 若依 RuoYi 等传统惯性 | 常驻顶部历史页签 | C/S MDI 与 keep-alive 惯性 | 源自桌面端 MDI 多文档窗口与老式后台模板惯性，普遍面临标题截断、关闭跳回首页、盲切对照与脏数据过期痛点 |

### 为什么现代 B 端不做顶部历史多页签：学术实证与 5 大反模式
- 学术实证 ① · CMU CHI 2021《When the Tab Comes Due》（Chang et al.）：超半数用户对页签“只开不关”引发页签雪崩（Tab Hoarding），试图让同一排页签同时承担历史记录、待办清单、临时书签与表单暂存 4 种冲突角色，最终全部失效。
- 学术实证 ② · NN/g《Tabs, Used Right》/《Page Parking》：水平页签超过 5~7 个后标题被迫截断成「订单详...」，可扫视性崩塌，用户回头仍习惯点左侧菜单；且浏览器顶部一层 + 应用内一层违反“单行原则”，极易触发 ⌘W / Ctrl+W 误关整个系统。
- 学术实证 ③ · UC Irvine Gloria Mark 中断恢复研究：职场人被打断一次平均需要 23 分 15 秒才能完全回到原工作心流，核心损耗来自重建未保存的表单上下文与对照现场，而非“找不到刚才浏览过的链接”。
- 5 大典型产品与工程反模式：① 对照抄数被迫在多个 Tab 间盲切出错；② 浮坞底部居中遮挡分页栏或挤成单行扁药丸导致信息残缺；③ 直接缩放真实整页引发重排闪烁或动画残留 transform 弄坏页内 fixed 下拉框；④ 顶部 36~44px 常驻标签栏吃掉笔记本 1~1.5 行表格屏效；⑤ KeepAlive 缓存过期与内存泄漏悖论（Ant Design Pro #220 / #6885 明确拒绝内置）。

### LIMS 生产级 Pin-Dock 确定性规格 + 1px 中线左右分屏 + 双向 Ghost/主画布 FLIP 骨架
```tsx
/* 1. Pin-Dock 右下角确定性停靠与避让（严禁底部居中！）
 * position: fixed; right: 20px; bottom: 20px; z-index: 40;
 * 若页面右侧展开属性/概况侧栏（如 360px 宽），桌面 >= 1280px 平滑避让：
 *   right: calc(var(--aside-w, 0px) + 24px); transition: right 220ms cubic-bezier(0.22, 1, 0.36, 1);
 *
 * 1~3 项直出：外层 w-[236px] flex-col gap-2；顶部极简头栏「暂存任务 · N」+「贴边收起」-> 折成 h-10 角标「📌 N」
 * 单张暂存微卡：w-[236px] h-[54px] rounded-[12px] border bg-card/95 backdrop-blur-md shadow
 *   左：28×28 rounded-[8px] 域短标（合同/委/审）
 *   中：双行（上 12px font-medium truncate + 6px 琥珀圆点；下 11px 次要色 tabular-nums 进度/时间）
 *   右：24×24 轻量 ×（脏表单先二次确认，只读详情直接关）
 * 4~8 项叠卡：h-12 (48px) rounded-[16px] 触发卡 + 顶部 2 层 3px 错位叠片 -> 点击向上弹出 w-80 max-h-[320px] 列表含「清理无修改」
 */

// 2. 收起动画（缩下去 · document.body Portal Ghost 轻量骨架替身 240ms FLIP，绝不缩放真实整页）
function runGhostShrinkFlip(fromRect: DOMRect, toRect: DOMRect, ghostEl: HTMLElement) {
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return
  const dx = toRect.left + toRect.width / 2 - (fromRect.left + fromRect.width / 2)
  const dy = toRect.top + toRect.height / 2 - (fromRect.top + fromRect.height / 2)
  const sx = Math.min(0.45, Math.max(0.14, toRect.width / Math.max(1, fromRect.width)))
  const sy = Math.min(0.35, Math.max(0.08, toRect.height / Math.max(1, fromRect.height)))
  ghostEl.animate(
    [
      { transform: 'translate3d(0,0,0) scale(1,1)', opacity: 0.86, borderRadius: '16px' },
      { transform: `translate3d(${dx}px,${dy}px,0) scale(${sx},${sy})`, opacity: 0.14, borderRadius: '20px' },
    ],
    { duration: 240, easing: 'cubic-bezier(0.4, 0, 0.2, 1)', fill: 'forwards' },
  )
  // 右下角新卡片延迟 60ms 以 160ms 轻浮现（opacity: 0->1, translateY: 6px->0, scale: 0.96->1）
}

// 3. 展开动画（弹回来 · useLayoutEffect / nextTick 主画布反向 FLIP，必须 fill: 'none' 防破坏 fixed 弹层）
function runRestoreExpandFlip(cardEl: HTMLElement, pillRect: DOMRect) {
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return
  const cardRect = cardEl.getBoundingClientRect()
  const dx = pillRect.left + pillRect.width / 2 - (cardRect.left + cardRect.width / 2)
  const dy = pillRect.top + pillRect.height / 2 - (cardRect.top + cardRect.height / 2)
  const sx = Math.min(0.45, Math.max(0.14, pillRect.width / Math.max(1, cardRect.width)))
  const sy = Math.min(0.35, Math.max(0.08, pillRect.height / Math.max(1, cardRect.height)))
  cardEl.animate(
    [
      { transform: `translate3d(${dx}px,${dy}px,0) scale(${sx},${sy})`, opacity: 0.4 },
      { transform: 'translate3d(0,0,0) scale(1,1)', opacity: 1 },
    ],
    { duration: 280, easing: 'cubic-bezier(0.22, 1, 0.36, 1)', fill: 'none' },
  )
}

/* 4. 左右分屏对照（单层容器 + 1px 中线 + 双栏独立滚动；视口 < 1024px 或单栏 < 360px 降级抽屉/单栏） */
```

### 6 个确定性 Pin-Dock 几何、分屏与双向动画实现细节
- **1. 固定右下角停靠 + 右侧概况栏平滑避让（严禁底部居中）**: Pin-Dock 固定在 position: fixed; right: 20px; bottom: 20px; z-index: 40，彻底避开分页栏与底栏操作区；若页面右侧展开属性/概况侧栏（如 360px 宽「实例概况」），桌面宽屏（>= 1280px）平滑避让至 right: calc(asideWidth + 24px)，仅过渡 right 属性。
- **2. 1~3 项 236×54px 双行微卡 + 贴边收起（禁止单行扁药丸）**: 外层固定宽 236px 纵向排列（gap: 8px），顶配极简头栏（左「暂存任务 · N」、右「贴边收起」折成 h-10 角标 📌 N + 脏态圆点）；单卡 236×54px、圆角 12px、1px 轻边框 + bg-card/95 backdrop-blur-md，左 28×28 域短标、中双行（12px 标题+6px 琥珀点 / 11px tabular-nums 进度时间）、右 24×24 关闭 ×。
- **3. 4~8 项双叠片触发卡 + w-80 向上弹层与「清理无修改」**: 超过 3 项自动折叠为 h-12（48px）圆角 16px 叠层触发卡，顶部背后露出 2 层 3px 错位叠片暗示厚度，显示「N 项暂存 / 点击展开暂存清单」+ 脏态点；点击向上弹出 w-80（320px 宽、max-h-[320px] 内部滚动）暂存清单 Popover，顶栏配「清理无修改」一键清理只读项。
- **4. 收起用 240ms Portal Ghost 骨架 FLIP，展开用 280ms 反向 FLIP（fill: "none"）**: 收起时在 document.body 挂载 pointer-events-none fixed z-50 轻量骨架替身飞向右下角（scaleX∈[0.14,0.45]、scaleY∈[0.08,0.35]，240ms cubic-bezier(0.4,0,0.2,1)，绝不直接缩放真实整页），右下角新卡延迟 60ms 以 160ms 轻浮现；展开点击即移除浮坞卡，在 useLayoutEffect/nextTick 执行 280ms 反向 FLIP 且必须 fill: "none" 避免残余 transform 破坏页内 fixed 下拉/弹层。
- **5. 单层容器 1px 中线左右分屏对照与 <1024px 自动降级**: 左右双栏共享单层外容器，仅用 1px 竖向中线分隔（严禁左右各套重阴影嵌套大卡片），按 1:1 或 55:45（可调）各自 min-height: 0; flex: 1 独立滚动，支持切换右侧参考单据、从浮坞拉入对照与退出分屏；视口 < 1024px 或单栏 < 360px 自动降级抽屉或单栏切换。
- **6. 跨框架保活映射 + 脏态三键逃生舱**: React 19 用 <Activity mode="visible" | "hidden">、React 18 用受控 Store、Vue 2/3 用 <KeepAlive :include :max="8"> + Pinia；未保存表单离开统一弹出「确定关闭放弃 / 留在此页 / 📌 钉缩保留并离开」，所有动效在 prefers-reduced-motion: reduce 下直接跳过。

### 架构边界与实机验收红线
- **0px 顶部历史页签栏与右下角停靠红线**: 全局主布局禁止堆叠顶部历史页签栏；Pin-Dock 必须固定右下角 right: 20px; bottom: 20px（严禁底部居中遮挡分页栏），桌面 >= 1280px 遇右侧侧栏平滑避让且 1~3 项用 236×54px 双行微卡不挤成单行药丸。
- **Ghost 收起 + fill: "none" 展开与物理唯一验收**: 收起走 body Portal 轻量骨架 240ms FLIP（真实整页零重排抖动）；点击微卡还原瞬间胶囊从浮坞消失（物理唯一）、原滚动位与展开态 100% 保留，且 280ms 展开后主画布无残留 transform（页内 Select/Dropdown/Popover 定位不偏移）。
- **左右分屏单层无套框、独立滚动与窄屏降级验收**: 分屏态左右双栏位于同一单层容器内以 1px 中线分隔（0 嵌套卡片），左右滚动互不干扰，右侧可切参考单据或从浮坞拉入并可一键退出；视口 < 1024px 或单栏 < 360px 自动降级为抽屉或单栏切换，0 水平溢屏。
- **脏态三键逃生舱与 4~8 项叠卡上限验收**: 表单脏态返回/侧栏/⌘K 三路径均命中三键逃生舱，关闭脏微卡前须二次确认；超过 3 项自动折叠为 48px 双叠片触发卡 + 320px Popover 含「清理无修改」，总上限受控（<= 8）无内存泄漏。
- **洁净 URL、⌘K 最近访问与减弱动效降级验收**: 单据拥有稳定可分享 URL 支持原生中键/⌘+Click 多开，⌘K 空输入即显最近访问 6~8 条；开启 prefers-reduced-motion: reduce 时所有 FLIP 动效直接跳过且功能 100% 完整。

## AGENTS.md 极简短规则（直接贴入项目规则文件）
```markdown
### 无页签与多任务对照（tabless-pindock-nav · 按需交互模式）
- **WHEN**：多单据查看、对照填写或草稿保活。
- **MUST**：无顶栏历史页签；1px 中线单层分屏(<1024px 降级)；Pin-Dock 右下 right:20px;bottom:20px 遇侧栏避让，1~3 项 236×54 微卡、4~8 项叠卡+w-80 弹层，240ms Ghost 收起 + 280ms 反向 FLIP(fill:"none")。
- **NEVER**：堆顶栏页签、浮坞居中、直缩整页、或双栏套卡。
- **LINT**：配合 `@aidevlib/eslint-plugin-ui` 规则 `@aidevlib/ui/no-transition-all` 与 `@aidevlib/eslint-plugin-ui/audit` 运行时探针验收。
```

## 对话修复与三层防线沉淀指令（含硬停机闸门、@aidevlib/eslint-plugin-ui 与 /audit 探针）
```markdown
【AIDevLib 现代 B 端无页签导航与多任务对照架构指令（Pin-Dock + 左右分屏）】（目标技术栈：自动识别项目技术栈）
以下为针对「当前主工作台（详情页收起查看 / 左右分屏对照填写）」的无页签多任务与对照架构参考规范。文中的四大场景（详情页收起查看、左右分屏对照、脏表单自动钉缩、⌘K 最近访问与洁净 URL）均为**按需选配模块**，并非要求一次性全做或立刻拆除项目原有导航。请先只读扫描路由与页面目录，带着真实候选清单与用户确认要加哪些能力、加在哪些页面后再动手编码。

### ⛔ 硬停机闸门（必须严格遵守）
- **本轮仅允许只读扫描仓库并输出评估与提问，严禁编辑、创建或删除任何代码文件，严禁安装依赖！**
- 必须等用户明确回复确认「具体加在哪些页面/组件、启用哪些场景、哪些旧功能暂不动」后，才可进入编码实现。
- 若用户已在本条消息末尾明确列出了具体目标文件与场景，也须先简短复述确认改动范围后再动手。

### 执行前必做协议（只读调研 -> 候选清单 -> 确认后再编码）
- **Step 0 · 只读扫描宿主技术栈、现有规则/Lint 与真实候选页面**：
  1. **技术栈与规则/Lint 探测（自动识别，禁写死 React / Tailwind）**：读取 `package.json`、目录结构与公共 UI 封装，识别前端框架（React 18/19、Vue 2/3、Angular、Svelte 等）、UI 组件库（shadcn/Radix、Ant Design / Ant Design Vue、Element Plus / Element UI、Arco、Naive UI 等）、样式方案（Tailwind v3/v4、CSS Modules、SCSS/Less、UnoCSS 等）、路由/数据层（Next.js / React Router / Vue Router、TanStack Query / SWR / VueUse / Pinia 等），同时只读检查现有规则文件（`AGENTS.md` / `CLAUDE.md` / `.cursor/rules/`）与 Lint 配置（ESLint 9 `eslint.config.*` / ESLint 8 `.eslintrc.*` / Stylelint / Biome）。后续落地一律按当前项目原生等价机制实现，严禁硬套不匹配技术栈的 API 或未经同意新增依赖。
  2. **路由与候选文件定位**：重点扫描路由配置、导航菜单与页面目录，找出两类具体候选页面：① 有固定内容边界的业务详情页（如合同详情、订单详情、审批单详情）；② 需要边看参考单据边填写的业务表单页或需并排核对的详情页，同时核查当前导航壳是否含顶部历史页签栏、抽屉/浮坞原语与状态保活机制。在下一步提问时**必须直接列出扫描到的真实页面名、路由或文件路径供用户点选**，绝不脱离代码库空洞发问。
- **Step 1 · 输出适用性评估并向用户确认范围（确认前停止）**：
  先输出简短的「当前环境适用性评估」（指出哪些条款直接适用、哪些条款在当前业务/屏幕尺寸/组件库下过重或冲突并给出轻量降级方案），随后基于扫描结果向用户确认以下 3 项：
  1. **「详情页收起查看」加在哪里？**：基于扫描到的业务详情页（请直接列出具体页面名与路由），建议先在哪些详情页加上「收起至浮坞 -> 查看其他详情 -> 无损还原」能力？
  2. **「左右分屏对照」加在哪些场景？**：基于扫描到的表单页与详情页（请直接列出候选组合），哪些页面适合「左侧填报表单 + 右侧参考详情」或「双详情页并排核对」？右侧参考单据从哪类列表或浮坞进入？
  3. **增量接入还是连带改造旧导航？**：当前项目原有的顶部页签栏（如有）、脏表单离开拦截与 ⌘K 最近访问，本次是**仅增量加上上述选定能力、先不动原导航壳**，还是同步改造？建议先挑 1～2 个高频页面做最小试点验证。
- **停机要求**：输出上述评估、真实候选清单与确认问题后**立即停止并等待用户回复**，切勿在本轮抢跑修改任何代码。

### 一、反模式清零红线（为什么不做顶部历史多页签）
- 严禁在全局顶栏实现“每打开一个页面就追加一个历史页签”的横向标签栏（避免页签雪崩、超过 5~7 个标题截断成「详情...」、对照抄数来回盲切出错、36~44px 垂直屏效损耗、关闭焦点回跳首页以及 KeepAlive 脏数据过期与内存泄漏）。
- 例外边界：仅在「呼叫中心高吞吐多线并行坐席」等极端场景，经评审后允许在局部工作区启用带清晰业务单号与数量上限的受控对象级 Tabs。

### 二、四大核心多任务与对照场景（按需选配，切勿未经确认一次性全改）
1. **场景 ① · 详情页收起查看（Collapsible / Docked Detail Inspection）**：
   - 针对合同详情、采购单详情、审批单详情等有固定内容边界的详情页，提供一键「收起至浮坞（Pin-Dock）」入口。
   - 收起后用户可无缝切换查看其他单据详情或返回列表，随时点击浮坞微卡无损还原原详情，并完整保留滚动位置、折叠展开状态与阅读上下文。
   - 严格物理唯一：已还原到主画布（或分屏右侧）的单据立即从浮坞消失，不出现双份并存。
2. **场景 ② · 左右分屏对照（Split-Screen Compare & Reference Entry）**：
   - 模式 A（对照填写）：左侧待填业务表单（如付款申请单、入库登记表）+ 右侧参考详情页（如采购合同、订单详情），支持边看右侧边填左侧，按需提供轻量字段引用填入按钮。
   - 模式 B（双详核对）：两份详情页左右并排核对条款、金额或版本差异。
   - 布局铁律：左右双栏置于同一单层容器内，中间仅用一条 1px 竖向分隔线（严禁左右各套重阴影嵌套卡片）；按任务配比 1:1 或 55:45（可调）；左右各自 min-height: 0; flex: 1 独立滚动互不干扰；支持切换右侧参考单据、从浮坞拉入右侧对照与一键退出分屏。
   - 窄屏自动降级红线：视口 < 1024px 或任一分栏可用宽度 < 360px 时，自动降级为侧滑抽屉（Drawer/Sheet）或单栏切换视图，绝不强行挤压或水平溢屏。
3. **场景 ③ · 未保存脏表单自动钉缩防丢失（Dirty-Form Pin-Dock & 三键逃生舱）**：
   - 表单存在未保存修改时，无论点击返回、切换左侧菜单还是触发 ⌘K 跳转，统一弹出三键逃生舱：「确定关闭放弃」/「留在此页」/ 主按钮「📌 钉缩保留并离开」。
4. **场景 ④ · ⌘K 全局命令面板 + 洁净 URL 与原生多开**：
   - 0px 常驻高度损耗；按 ⌘K / Ctrl+K 空输入即显最近访问 6~8 条单据与页面，键入关键词全局模糊检索直达；每条单据具备稳定洁净 URL，支持浏览器原生 ⌘+Click / 中键新开标签。

### 三、Pin-Dock 确定性视觉、停靠位置与双向动画规格（严禁自由发挥走样）
1. **停靠位置与右侧栏避让**：
   - 固定右下角：`position: fixed; right: 20px; bottom: 20px; z-index: 40`。**严禁放在底部居中**（避免孤立漂浮与遮挡分页栏/底栏操作区）。
   - 若页面右侧展开属性/概况侧栏（如宽 `360px` 的「实例概况」），桌面宽屏（`>= 1280px`）平滑避让至 `right: calc(asideWidth + 24px)`（仅过渡 `right` 属性，严禁 `transition-all`）。
2. **1～3 项直出排列 + 贴边收起**：
   - 外层固定宽 `236px` 纵向排列（`flex-direction: column; gap: 8px`），上方配极简小头栏：左 `暂存任务 · N`，右 `贴边收起` 图标按钮（点击折成单颗 `h-10` 紧凑角标 `📌 N` + 未保存圆点，再点展开）。
3. **单张暂存微卡确定性样式（严禁挤成单行扁药丸）**：
   - 尺寸与材质：宽 `236px`、高 `54px`、`border-radius: 12px`、`1px` 轻边框 + 高透明度卡片底（`bg-card/95` + `backdrop-filter: blur(12px)`）+ 轻浮层阴影。
   - 三段结构：左 `28×28` 圆角业务域短标（`border-radius: 8px`，1～2 字如 `合同`/`委`/`审`）；中为双行信息（禁止 4 个元素挤一行：第 1 行 `12px` 中粗标题 `truncate` + 未保存态 `6px` 琥珀圆点；第 2 行 `11px` 次要色副标题/阅读进度或相对时间，`tabular-nums`）；右 `24×24` 轻量化关闭 `×`（关闭脏表单前弹二次确认，只读详情直接关闭）。
4. **4～8 项自动堆叠收纳**：
   - 超过 3 项自动折叠为 `h-12`（`48px`）圆角 `16px` 叠层触发卡，顶部背后露出 2 层 `3px` 错位叠片暗示厚度，显示 `N 项暂存 / 点击展开暂存清单` + 脏态圆点；点击向上弹出 `w-80`（`320px` 宽、`max-h-[320px]` 内部滚动）暂存列表 Popover，顶栏提供「清理无修改」一键清理只读项。
5. **收起动画（缩下去 · Ghost 幽灵替身 Portal FLIP）**：
   - 点击收起时，在 `document.body` 挂载 `pointer-events-none fixed z-50` 轻量骨架替身层（含顶部标题条与淡灰块，严禁直接缩放真实整页导致内容重排抖动），从主画布 `fromRect` 飞向右下角 Dock `toRect`；
   - 计算中心位移 `(dx, dy)` 与夹紧缩放比 `scaleX ∈ [0.14, 0.45]`、`scaleY ∈ [0.08, 0.35]`；WAAPI `240ms cubic-bezier(0.4, 0, 0.2, 1)`，关键帧 `translate3d(0,0,0) scale(1,1) opacity:0.86 borderRadius:16px` -> `translate3d(dx,dy,0) scale(sx,sy) opacity:0.14 borderRadius:20px`；同时右下角新微卡延迟 `60ms` 以 `160ms` 轻浮现（`opacity: 0->1, translateY: 6px->0, scale: 0.96->1`）。
6. **展开动画（弹回来 · 主画布反向坐标 FLIP）**：
   - 点击浮坞微卡瞬间先取 `pillEl.getBoundingClientRect()` 并立刻从浮坞移除该卡（物理唯一）；主画布渲染后在 `useLayoutEffect` / `nextTick` 测得 `cardRect`，计算反向 `(dx, dy, sx, sy)`；
   - WAAPI `280ms cubic-bezier(0.22, 1, 0.36, 1)`，`translate3d(dx,dy,0) scale(sx,sy) opacity:0.4` -> `translate3d(0,0,0) scale(1,1) opacity:1`，**必须设 `fill: 'none'`**（动画结束后零残留 `transform`，防止破坏页内 `position: fixed` 下拉/弹层）；所有动画在 `prefers-reduced-motion: reduce` 下直接跳过。

### 四、跨框架保活映射（按宿主项目原生等价落地）
- React 19：采用内置 `<Activity mode="visible" | "hidden">` 扁平保活池；展开 FLIP 在 `useLayoutEffect` 触发；Ghost 替身用 `createPortal(..., document.body)`；窄屏降级用宿主 Sheet/Drawer。
- React 18：采用受控 Store（Context / Zustand 等）缓存草稿、scrollTop 与展开态，控制上限 <= 8，不强行升级 React 19。
- Vue 2 / Vue 3：采用 `<KeepAlive :include="dockKeepAliveNames" :max="8">` + Pinia/Vuex 保活；展开 FLIP 在 `nextTick` 触发；Ghost 替身用 `<Teleport to="body">`；窄屏降级用 `<el-drawer>` / `<a-drawer>` / `<n-drawer>`。

### 五、实机验收红线
- 全局顶栏 0px 历史页签占位；Pin-Dock 严格固定右下角（绝不底部居中），宽屏遇右侧栏自动避让；1~3 项为 236×54px 双行微卡，4~8 项折为 48px 双叠片触发卡 + 320px Popover。
- 收起走 Ghost 替身 240ms FLIP 无整页重排抖动；还原时胶囊立即消失且滚动位与展开态 100% 保留，280ms 展开后主画布 `transform === "none"`（页内下拉弹层定位不偏移）。
- 左右分屏态零嵌套大卡片、左右独立滚动、视口 < 1024px 自动降级无溢屏；全实现 0 处 `transition-all`，完整兼容浅/深双主题与 `prefers-reduced-motion: reduce`。

### Step 2 · 完成后三层防复发沉淀（AGENTS.md + @aidevlib/eslint-plugin-ui + /audit 运行时探针）
完成用户确认范围的代码修改与自检后，**主动向用户询问是否同时落盘以下长期防线**（未经确认不自动写入或安装依赖）：
1. **按需写入项目 `AGENTS.md` / `CLAUDE.md`（第 1 层软防线 · 仅在需要复用同类交互范式时）**：
   - **按需沉淀提醒**：本项属于按需选用的 B 端交互设计模式（并非所有页面强制），仅当用户希望后续同类复杂页面（如多任务对照或超长表单）沿用此交互范式时，再将下方精简模式摘要去重合并写入 `AGENTS.md` / `CLAUDE.md`（绝不覆盖原有内容，**严禁**写入停机闸门、提问流程或科普段落）。
2. **接入官方零依赖 ESLint 插件 `@aidevlib/eslint-plugin-ui`（第 2 层硬防线 · React JSX & Vue SFC 通用）**：
   - 经用户确认后按项目包管理器安装（如 `pnpm add -D @aidevlib/eslint-plugin-ui`，Vue 项目另需确保具备 `vue-eslint-parser`）；兼容 ESLint 9+ Flat Config（老项目先用 `aidevlibUi.configs.legacy` 渐进迁移，新项目用 `configs.recommended` 或 `configs.strict`）与 ESLint 8 `legacyConfigs`。
   - **防误报必配**：将 shadcn / 组件库及 monorepo 底层原语目录加入 ESLint `ignores`（如 `ignores: ['**/components/base/**', '**/components/ui/**', '**/ui/src/base/**']`），并按宿主自有组件名通过 rule `options` 扩展白名单（如 `focusableComponents: [...]`、`paddedComponents: { MyCard: 16 }`、`cardComponents`、`verticalFlexComponents`）；落地后执行一次 `lint` 自检确认零配置报错。
   - 若项目尚未安装 ESLint，先向用户说明情况并询问：安装 ESLint 并接入 `@aidevlib/eslint-plugin-ui`，或直接采用下方运行时 `/audit` 探针验收。
  - 静态边界说明（可配合官方规则 `@aidevlib/ui/no-transition-all`）：无页签导航与 Pin-Dock 几何/双向 FLIP 属架构与运行时语义，静态复用 @aidevlib/eslint-plugin-ui 的 @aidevlib/ui/no-transition-all 与 @aidevlib/ui/no-nested-card（拦双栏分屏套卡片），其余由公共 PinDock 原语与实机验收保障。（在 @aidevlib/eslint-plugin-ui 中启用 @aidevlib/ui/no-transition-all 与 @aidevlib/ui/no-nested-card；236×54px 微卡、右下角避让与 Ghost FLIP 收敛至统一 PinDock 原语，并配合 @aidevlib/eslint-plugin-ui/audit 复核零嵌套卡片与零双层滚轨。）
3. **接入官方运行时探针 `@aidevlib/eslint-plugin-ui/audit`（第 3 层真实像素兜底）**：
   - 无需手抄脚本，可直接从 `@aidevlib/eslint-plugin-ui/audit` 引入 `auditPageGeometry`、`formatAuditReport`（Playwright `await page.evaluate(auditPageGeometry, { minBufferPx: 4, ignoreSelectors: [...] })`）或开发态 `installFocusClipWatcher({ minBufferPx: 4, ignoreSelectors: [...] })`（`0.1.1` 已自动跳过分隔拖拽手柄、全出血画布与折叠边缘），100% 兜底跨文件封装黑盒。

#### 附：可直接合并进 `AGENTS.md` / `CLAUDE.md` 的极简规则模板
### 无页签与多任务对照（tabless-pindock-nav · 按需交互模式）
- **WHEN**：多单据查看、对照填写或草稿保活。
- **MUST**：无顶栏历史页签；1px 中线单层分屏(<1024px 降级)；Pin-Dock 右下 right:20px;bottom:20px 遇侧栏避让，1~3 项 236×54 微卡、4~8 项叠卡+w-80 弹层，240ms Ghost 收起 + 280ms 反向 FLIP(fill:"none")。
- **NEVER**：堆顶栏页签、浮坞居中、直缩整页、或双栏套卡。
```
