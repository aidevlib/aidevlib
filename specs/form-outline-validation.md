# 长表单目录导航与校验联动规范（Form Outline & Validation Triage）

- ID: `form-outline-validation`
- 简称: 长表单目录与校验
- 官网对照页: https://aidevlib.dev/specs#form-outline-validation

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
严格落地长表单目录导航与校验联动规范：1. 触发阈值：仅当区块数 ≥ 3 且内容高度 ≥ 1.5× 视口（或含跨屏联动规则校验）时提供目录，短表单（≤ 2 区块）严禁画蛇添足；2. 自适应双形态落位：已有右侧汇总/计费侧栏的双栏录单页必须采用位于页头正下方、<ScrollArea> 外部的横向吸顶目录条（0px 横向挤压），无右侧汇总栏的 7~12 区块单主卡超长表单桌面端（≥1280px）用侧边无框竖向目录、窄屏自动降级横向吸顶条；3. 视觉红线：严禁左侧指示竖条（border-l / before:w-[2px]）与套卡片壳，当前态采用纯净圆角浅底填充（rounded-md bg-selected text-brand / bg-accent text-foreground），支持常规/当前/已完成绿勾/报错红底+图标+计数胶囊/非阻断警告 5 种语义状态且图标与计数成对出现；4. 三阶段校验闭环：初进不标红、失焦仅字段级轻提示、提交时按 DOM 视觉顺序一次性跑完所有区块校验（绝不遇首错 return），同步点亮全部出错区块计数，平滑滚到第一个出错区域与字段（顶留 24~32px 避让吸顶栏与 3px focus ring）并自动 .focus({ preventScroll: true })，多错时目录右侧提供「N 处待补 · 下一处 ↓」连续清零且填好即刻消红；5. 滚动工程细节：Radix <ScrollArea> viewportRef 绑定 IntersectionObserver root、触底激活末项兜底、480ms / scrollend 编程滚动锁防高亮闪回、尊重 prefers-reduced-motion: reduce。
```

## 自适应双形态落位与触发阈值决策矩阵
| 表单形态与阈值 | 目录形态与落位 | 容器与宽度约束 | 典型业务场景与降级策略 |
| --- | --- | --- | --- |
| 短表单（≤ 2 区块 / < 1.5× 视口） | 严禁提供目录 | 0px 冗余导航 | 常规弹窗表单、2 区块以内的轻量新建/编辑页严禁画蛇添足强加目录条，保持直达字段的高效录入节奏 |
| 双栏录单页（已有右侧汇总/计费栏，≥ 3 区块） | 横向吸顶目录条 | 0px 横向挤压 | LIMS 委托单、ERP 销售/采购单等右侧已占 280~360px 汇总侧栏时，将横向吸顶目录条置于页头正下方、<ScrollArea> 外部，保住主表单横向输入宽度 |
| 单主卡超长表单（无右侧汇总栏，7~12 区块） | 侧边无框竖向目录 | ≥1280px 宽屏显示 | 系统全局配置、复杂审批模板、多章节入驻申请等无侧栏长表单；桌面 ≥1280px 用侧边无框竖向目录（严禁套卡片），<1280px 自动降级为横向吸顶条 |
| 跨屏规则校验表单（联动依赖/动态明细） | 目录 + 待补清零器 | DOM 顺序全量校验 | 勾选“纸质报告”触发邮寄地址必填、动态增删样品行等跨屏规则场景，目录右侧常驻「N 处待补 · 下一处 ↓」连续清零导航 |

### 视觉红线与三阶段校验时机规范
- 视觉红线（对齐全站规范）：目录容器严禁再套卡片壳，当前激活项严禁添加左侧指示竖条（border-l / before:w-[2px]）或外圈描边，统一采用纯净无边框圆角浅色填充（rounded-md bg-selected text-brand，在单色高对比体系中映射为 rounded-md bg-accent font-medium text-foreground）。
- 三阶段校验 ① 初进页面不标红：首次打开新建长表单严禁满屏飘红制造填写焦虑，必填字段仅通过轻星号提示，目录保持清爽默认态。
- 三阶段校验 ② 填写中失焦仅字段级轻提示：单个字段失焦（onBlur）校验仅在该字段下方展示就地提示，不主动劫持滚动条；已报错字段在用户重新输入合法值时必须实时消除错误并同步扣减目录红点计数。
- 三阶段校验 ③ 提交一次全量标红 + 首错自动定位聚焦：点击「提交」时按 DOM 视觉顺序一次性跑完所有区块校验（绝不遇第一错即 return），在目录上同步点亮全部出错区块的错误计数，平滑滚动至第一个出错区域与字段（顶留 24~32px 避让吸顶栏与 3px focus ring）并自动执行 .focus({ preventScroll: true })；多处错误时目录右侧展示「N 处待补 · 下一处 ↓」连续清零。

### Radix <ScrollArea> viewportRef + IntersectionObserver + 480ms 滚动锁 + 首错聚焦标准骨架
```tsx
// 1. 双栏录单页：横向吸顶目录条置于页头正下方、<ScrollArea> 外部（0px 横向挤压）
<div className="flex h-full min-h-0 flex-col">
  <FormPageHeader />

  {/* Sticky Anchor Bar 位于滚动区外，永不随表单滚走且零遮挡 */}
  <FormOutlineBar
    sections={sectionStates}         // 5 态：default | active | complete | error(count) | warning(count)
    activeId={activeSectionId}
    totalErrors={orderedErrors.length}
    onSelectSection={(id) => scrollToTarget(sectionRefs.current[id], id)}
    onJumpNextError={jumpToNextError} // 「N 处待补 · 下一处 ↓」连续清零
  />

  {/* 2. Radix <ScrollArea> 通过 viewportRef 暴露真实滚动容器作为 IntersectionObserver root */}
  <ScrollArea
    viewportRef={viewportRef}
    onViewportScroll={handleViewportScroll}
    className="min-h-0 flex-1"
  >
    <div className="px-4 py-4">{/* >= 16px 内边距，完整保护首末输入框 3px focus ring */}</div>
  </ScrollArea>
</div>

// 3. IntersectionObserver + 触底激活末项兜底 + 480ms / scrollend 编程滚动锁
useEffect(() => {
  const root = viewportRef.current
  if (!root) return
  const observer = new IntersectionObserver(
    (entries) => {
      if (performance.now() < scrollLockUntilRef.current) return // 编程跳转期间锁住，防高亮闪回
      const visible = entries
        .filter((e) => e.isIntersecting)
        .sort((a, b) => a.boundingClientRect.top - b.boundingClientRect.top)
      if (visible[0]?.target.id) setActiveSectionId(visible[0].target.id)
    },
    { root, rootMargin: '-12% 0px -62% 0px', threshold: [0, 0.25, 0.5] },
  )
  SECTIONS.forEach((s) => sectionRefs.current[s.id] && observer.observe(sectionRefs.current[s.id]!))
  return () => observer.disconnect()
}, [])

// 4. 提交一次性全量校验（绝不遇首错 return）+ 顶留 28px 平滑定位 + focus({ preventScroll: true })
function handleSubmit() {
  const allErrors = validateAllSectionsInDomOrder(formValues) // 收集全部区块错误
  setSubmitted(true)
  setFieldErrors(allErrors)
  if (allErrors.length > 0) {
    scrollToFieldAndFocus(allErrors[0], { topOffset: 28, reducedMotion })
  }
}
```

### 5 个关键工程与滚动联动细节
- **1. 横向吸顶目录条置于 <ScrollArea> 外部，0px 横向挤压**: 在已有右侧汇总/计费栏的双栏录单页中，将横向目录条放在页头正下方、正文 <ScrollArea> 之外（shrink-0 border-b），既天然 100% 吸顶零抖动，又省去内部 position: sticky 遮挡首行内容与聚焦环的麻烦，且不吃掉 1px 输入宽度。
- **2. Radix <ScrollArea> viewportRef 绑定 IntersectionObserver root**: 若滚动容器是 Radix <ScrollArea> 而非 window，IntersectionObserver 绝不能省略 root（默认指向浏览器视口会导致监听彻底失灵）；必须通过 viewportRef 拿到 [data-slot="scroll-area-viewport"] 节点作为 root，并配置合理 rootMargin 锁定顶部阅读区。
- **3. 触底激活末项兜底（攻克短末区死角）**: 表单最后一个区块（如「4. 报告交付」）高度较短时，即便滚到底部也往往够不到 observer 的上沿触发线；在 onViewportScroll 中判断 viewport.scrollTop + viewport.clientHeight >= viewport.scrollHeight - 8 时强制激活末项，确保目录与视口 100% 同步。
- **4. 480ms / scrollend 编程滚动锁防高亮闪回**: 点击目录项或「下一处 ↓」触发平滑滚动穿越中间区块时，若不加锁，IntersectionObserver 会逐一触发中间区块高亮导致目录指示器来回闪烁；跳转瞬间写入 ~480ms 时间锁并监听一次性 scrollend 提前解锁，彻底消除高亮闪回。
- **5. 24~32px 顶边避让缓冲 + focus({ preventScroll: true })**: 定位到首个出错字段时，目标 scrollTop 必须在字段或区块顶部额外预留 24~32px 缓冲空间，既避让吸顶栏又完整保住输入框上方 3px focus ring；随后调用 inputEl.focus({ preventScroll: true }) 精准落入光标，防止浏览器原生 focus 强行瞬跳外层页面破坏平滑滚动。

### 校验闭环与实机验收红线
- **全量校验零漏报验收（严禁遇首错即 return）**: 故意留空分布在第 1、3、4 区块的 3 个必填项并点击「提交」，目录必须一次性同步点亮全部 3 个出错区块的错误计数胶囊（如 1 / 1 / 1），严禁只标红第 1 处或仅弹一条泛泛的 Toast「请完善必填项」。
- **首错自动定位聚焦与聚焦环防裁切验收**: 提交校验失败后，表单滚动区必须按 DOM 视觉顺序平滑滚至第 1 个出错字段并自动聚焦光标（document.activeElement 命中该输入框），字段顶部留有 24~32px 避让空间且 3px focus ring 四边完整无裁切。
- **实时清零与「N 处待补 · 下一处 ↓」连续导航验收**: 填完第 1 个空字段时，对应目录红点计数必须实时递减并在归零后自动切为已完成绿勾；点击目录右侧「N 处待补 · 下一处 ↓」必须顺次平滑定位并聚焦第 2、3 处待补字段，直至全部清零。
- **视觉红线与自适应双形态核验**: 全站目录零 border-l / before:w-[2px] 左侧指示竖条、零卡片套卡片；≤ 2 区块短表单禁止强加目录；双栏录单页采用横向吸顶条 0px 横向挤压；无侧栏 7~12 区块表单 ≥1280px 为无框竖向目录、<1280px 自动降级横向吸顶条。
- **动效降级与主题兼容红线**: 开启 prefers-reduced-motion: reduce 时所有锚点与报错跳转自动降级为 behavior: "auto" 瞬时落位；全组件 0 处 transition-all，5 种目录语义状态在浅色与深色模式下均保持清晰对比度。

## 完整工程落地指令模板
```markdown
【AIDevLib 长表单目录导航与校验联动工程落地指令】
请针对「{{TARGET}}」实现（或重构）符合规范的长表单目录导航与校验联动闭环，彻底消灭长表单无目录盲翻、提交只弹泛泛 Toast、遇第一错即 return 的打地鼠体验，以及双栏表单被强加侧边目录卡片挤压的布局顽疾。

### 一、触发阈值与自适应双形态落位
- 触发阈值：仅当表单逻辑区块数 ≥ 3 且内容高度 ≥ 1.5× 视口高度（或存在跨屏联动规则校验）时提供目录导航；短表单（≤ 2 区块）严禁画蛇添足添加目录。
- 双栏录单页（已有右侧汇总/计费侧栏，如 LIMS 委托单、ERP 销售/采购单）：采用「横向吸顶目录条（Sticky Anchor Bar）」，置于页头正下方、正文 <ScrollArea> 外部，实现 0px 横向挤压与 100% 吸顶不遮挡。
- 单主卡超长表单（无右侧汇总栏，7~12 区块）：桌面宽屏（≥1280px）采用「侧边无框竖向目录」，窄屏（<1280px）自动降级为横向吸顶目录条。

### 二、视觉红线与 5 种目录语义状态
- 严禁为目录当前项添加左侧指示竖条（border-l / before:w-[2px]），严禁给目录外层再套卡片壳；当前浏览态使用纯净无边框圆角浅色填充（rounded-md bg-selected text-brand，单色体系映射为 rounded-md bg-accent font-medium text-foreground），悬停用 hover:bg-accent/60。
- 必须完整区分 5 种状态且图标与计数成对出现：
  1. 常规态：静默编号与区块名；
  2. 当前浏览态：纯净圆角浅色填充 + font-medium；
  3. 已完成态：绿色语义文字 + 绿勾图标（区块内必填与规则全部通过时实时点亮）；
  4. 校验报错态：极淡红底 + 告警图标 + 缺失数量胶囊（如 1 / 2）；
  5. 非阻断警告态：极淡琥珀底 + 警告图标 + 提示计数（不阻断提交但支持一键定位复核）。

### 三、三阶段校验时机与一次全量标红闭环
1. 初进页面不标红：首次进入新建表单不触发整页标红，消除填写焦虑。
2. 填写中失焦轻提示：单字段 onBlur 仅在字段下方展示轻量错误提示，不强行滚动页面；已报错字段在用户补全合法内容后必须实时消除错误并同步更新目录红点与完成态。
3. 点击「提交」一次性全量标红 + 首错自动定位聚焦：按 DOM 视觉顺序一次性跑完所有区块校验（绝不遇第一错即 return），在目录上同步点亮全部出错区块的错误计数；平滑滚动定位至第一个出错区域与字段（顶部预留 24~32px 避让吸顶栏与 3px focus ring）并自动执行 inputEl.focus({ preventScroll: true })。
4. 多处错误连续清零：存在 ≥ 1 处错误时，目录右侧展示「N 处待补 · 下一处 ↓」按钮，点击顺次平滑跳至下一处空缺/报错字段并自动聚焦光标，填完一项实时消红，归零即自动切回绿勾。

### 四、滚动联动工程细节与实机验收红线
- Radix <ScrollArea> 必须通过 viewportRef 将真实滚动视口节点绑定为 IntersectionObserver 的 root；配合 onViewportScroll 触底判定（scrollTop + clientHeight >= scrollHeight - 8）兜底激活末项。
- 点击目录或跳转错误时启用 480ms / scrollend 编程滚动锁，锁定期间忽略 IntersectionObserver 回调，杜绝穿越中间区块时的高亮闪回。
- 全组件严禁使用 transition-all；所有平滑滚动在 prefers-reduced-motion: reduce 下自动降级为 behavior: "auto"；浅色与深色主题下所有状态胶囊、聚焦环与底色对比度均须达标。
```
