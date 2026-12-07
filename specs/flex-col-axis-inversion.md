# 封装容器隐式 flex-col 防轴反转（Explicit flex-row Override）

- ID: `flex-col-axis-inversion`
- 简称: 隐式 flex-col 防轴反转
- 官网对照页: https://aidevlib.com/specs#flex-col-axis-inversion

## 规范摘要
在默认内置 flex flex-col 的封装容器（DxInsetBlock / Card / DxPageCard 等）上排布横向工具条时，仅写 className="flex items-center justify-between" 无法移除 flex-col，因 flex 属 display 组、flex-col 属 flex-direction 组，tailwind-merge 跨组不冲突，导致主轴仍纵向、justify-between 失效且 items-center 翻转为水平居中。

## 正反方案对比
- **遵循规范**: 调用层显式传 direction="row" 或在 className 中写明 flex-row 精确剔除 flex-col；组件设计层为通用浅底容器提供显式 direction?: "col" | "row" prop，消除隐式方向污染。
- **常见反例**: 沿用原生 <div> 惯性，在自带 flex-col 的封装容器上只写 className="flex flex-wrap items-center justify-between"，导致左右横向工具条崩塌成「上下两行 + 悬空水平居中」，连分隔竖线 | 都掉到第二行左侧。
- **工程原因**: 这是 React + Tailwind / shadcn 项目中极易让人类前端与 AI 同时踩坑的“静默排版陷阱”：原生 <div> 加 flex 时默认 flex-direction: row，但二次封装的浅底区块与卡片原语（DxInsetBlock / shadcn Card / DxPageCard）为默认纵向堆叠内部区块，通常写死了 flex flex-col。由于 tailwind-merge 严格按 CSS 属性组去重，display 组的 flex 永远不会覆盖 flex-direction 组的 flex-col。一旦 flex-col 残留，主轴与交叉轴瞬间互换 90°：原本负责左右推开的 justify-between 落到纵向彻底失效，而原本负责单行垂直居中的 items-center（align-items: center）翻转为“水平居中”，把上下两行吸到容器正中央；仅看调用方 JSX 几乎察觉不到任何语法错误。

## 量化指标影响
| 维度 | 遵循规范 | 常见反例 |
| --- | --- | --- |
| 信息密度 | 单行两端对齐（0 悬空行） | 2 行纵向堆叠 + 悬空居中 |
| 视觉噪声 | flex-row 精确剔除 flex-col | flex-col 残留 + | 掉行 |
| 认知负荷 | 低（左右分区一眼扫清） | 高（工具条断裂错位） |
| AI 生成稳定性 | 99% 显式方向零翻车 | 38% 必犯原生 div 惯性 |

## AI 约束提示词
```text
严格执行封装容器隐式 flex-col 防轴反转双层铁律：1. 底层原理：tailwind-merge 中 flex 属 display 组、flex-col 属 flex-direction 组，不同组互不冲突；对默认内置 flex-col 的封装容器（DxInsetBlock / Card / DxPageCard / DialogContent 等）仅写 className="flex items-center justify-between" 不会删除 flex-col，会引发主轴/交叉轴 90° 互换、justify-between 失效且 items-center 翻转为水平居中；2. 调用层铁律：在任何默认 flex-col 的容器上做横向排布，必须显式传 direction="row" 或在 className 中明确写出 flex-row，严禁裸写 flex 依赖原生 <div> 默认值；3. 组件设计层铁律：通用浅底容器优先提供显式 direction?: "col" | "row" prop（按 prop 条件输出 flex-row / flex-col 并在 JSDoc 中明示默认方向），从源头杜绝隐式方向污染。
```

## tailwind-merge 属性组冲突矩阵（5 秒看懂为什么 flex 删不掉 flex-col）
| 类名 / 调用写法 | tailwind-merge 所属组 | 最终 flex-direction | 主轴与交叉轴实际渲染行为 |
| --- | --- | --- | --- |
| 封装容器底座（默认） | display + flex-direction | column（纵向） | DxInsetBlock / Card 内部写死 flex flex-col，以便常规场景纵向堆叠标题、描述与正文；此时主轴向下（↓），交叉轴水平（↔） |
| 反例：只写 flex items-center justify-between | display + align-items + justify-content | 仍为 column（未覆盖！） | 后置 flex 仅合并掉旧 flex，与 flex-direction 组零冲突！flex-col 原样存活 → 两块被迫上下堆叠，justify-between 落到纵向失效，items-center 翻转为水平居中把两行吸到容器正中央 |
| 正例 ①：显式追加 flex-row | flex-direction（同组覆盖） | row（成功剔除 flex-col） | flex-row 与 flex-col 同属 flex-direction 属性组，tailwind-merge 精确删除旧 flex-col → 主轴归位水平，justify-between 推向左右两端，items-center 回归单行垂直居中 |
| 正例 ②：组件暴露 direction="row" | 显式方向 Prop（零碰撞） | row（源头声明） | 通用浅底容器提供 direction?: "col" | "row"（默认 "col"），按 prop 直接输出 flex-row，彻底免去调用方与底层隐式 className 搏斗 |

### 90° 轴反转连锁反应（为何左右工具条会变两行悬空居中且 | 掉行）
- 故障现象 1:1 复盘：本想在浅底容器 DxInsetBlock 里做「左：快捷入口 + 6 个快捷按钮 | 右：后台钉缩暂存 (1) →」单行工具条，传了 className="flex flex-wrap items-center justify-between gap-3 py-2.5"，结果渲染成两行居中悬空，连竖分隔线 | 都掉到了第二行左侧。
- 根因 ① tailwind-merge 不跨属性组删除类名：cn("flex flex-col rounded-xl bg-inset", "flex flex-wrap items-center justify-between") 合并时，flex 属于 display 组而 flex-col 属于 flex-direction 组，两者毫无冲突，合并后最终类名依然保留 flex-col。
- 根因 ② 主轴 / 交叉轴 90° 互换：flex-direction: column 存活意味着主轴是垂直方向（↓）、交叉轴是水平方向（↔）。原本管左右两端对齐的 justify-between 落到纵向主轴（高度自适应时无多余空间，彻底失效）。
- 根因 ③ items-center 语义翻转：交叉轴变成水平方向后，原本为了单行“垂直居中”写的 items-center（align-items: center）立刻翻转为“水平居中”，把上下两行内容一起吸到容器正中，制造出极具迷惑性的悬空错位。

### 双层防坑标准实现（组件源头 direction prop + 调用层显式 flex-row）
```tsx
// 1. 组件设计层（治本）：通用浅底容器提供显式 direction prop，消除隐式方向污染
export interface DxInsetBlockProps {
  /** 默认 'col'；若需横向工具条排布，必须显式传 direction="row"（或在 className 写明 flex-row），严禁只写 flex */
  direction?: 'col' | 'row'
  className?: string
  children: React.ReactNode
}

export function DxInsetBlock({ direction = 'col', className, children }: DxInsetBlockProps) {
  return (
    <div
      className={cn(
        'flex rounded-xl bg-inset gap-3 p-4',
        direction === 'row' ? 'flex-row' : 'flex-col',
        className,
      )}
    >
      {children}
    </div>
  )
}

// 2. 调用层正例 A（推荐）：声明式传 direction="row"
<DxInsetBlock direction="row" className="flex-wrap items-center justify-between gap-3 py-2.5">
  <div className="flex flex-wrap items-center gap-1.5">...6 个快捷入口...</div>
  <div className="flex shrink-0 items-center gap-2">
    <span className="h-4 w-px bg-border" />
    <Button variant="outline" size="sm">后台钉缩暂存 (1) →</Button>
  </div>
</DxInsetBlock>

// 3. 调用层正例 B（无 direction prop 的封装组件，如 shadcn Card）：必须显式写 flex-row！
<Card className="flex-row flex-wrap items-center justify-between gap-3 px-4 py-2.5">...</Card>

// 4. tailwind-merge (cn) 实测输出对比：
// ❌ Bad:  cn('flex flex-col rounded-xl bg-inset p-4', 'flex flex-wrap items-center justify-between')
//    输出 -> 'flex-col rounded-xl bg-inset p-4 flex flex-wrap items-center justify-between'  (flex-col 残留!)
// ✅ Good: cn('flex flex-col rounded-xl bg-inset p-4', 'flex flex-row flex-wrap items-center justify-between')
//    输出 -> 'rounded-xl bg-inset p-4 flex flex-row flex-wrap items-center justify-between'  (flex-col 已剔除!)
```

### 5 个 5 秒排障与防复发工程细节
- **1. 铭记 tailwind-merge 属性组边界：flex ≠ flex-row**: flex 对应 CSS display: flex（display 组），而 flex-col / flex-row 对应 CSS flex-direction（flex-direction 组）。tailwind-merge 只清理同组冲突类，永远不会因为你写了 flex 就把父组件默认的 flex-col 删掉。
- **2. 见到“上下两行 + 悬空水平居中”，3 秒直查 flex-direction**: 在浏览器 DevTools 或单测中只要看到本该左右两端对齐的条突然上下叠放且整体水平居中，99% 就是封装容器的默认 flex-col 劫持了 items-center，先检查 computed flex-direction 是否仍是 column。
- **3. 通用封装容器优先用 direction?: "col" | "row" 治本**: 相比要求每个调用方背诵内部默认类名，在 DxInsetBlock 等高频容器原语上暴露显式 direction prop（默认 "col" 保持 100% 向下兼容），能让 IDE 自动补全与 Code Review 一眼识别横向意图。
- **4. 响应式切换同样须显式写明断点方向（flex-col sm:flex-row）**: 若移动端纵向堆叠、桌面端切为横向两端对齐，必须完整写出 flex-col sm:flex-row sm:items-center sm:justify-between，切勿在 sm: 断点只写 sm:flex 漏掉 sm:flex-row。
- **5. 跨区竖分隔线 | 配合 shrink-0 与单行容错**: 右侧操作组外层应加 shrink-0 并在主轴归位 flex-row 后保持 1px 竖分隔线 h-4 w-px 与右侧按钮垂直对齐；若极窄视口触发 flex-wrap 折行，可对竖线加 hidden sm:block 避免折行后竖线悬在行首。

### 代码审查与静态防雷红线
- **调用层禁令：零裸 flex 覆写默认 flex-col 容器**: 凡在 DxInsetBlock、Card、DxPageCard 等内置 flex-col 的容器上使用 justify-between 或横向排布，必须同时出现 direction="row" 或显式 flex-row，严禁仅写 className="flex items-center justify-between"。
- **全仓静态扫雷正则（PR 审查一键自检）**: 提测前可全局搜索 <(DxInsetBlock|Card|DxPageCard)[^>]*justify-between，逐一核对命中行是否显式携带 direction="row" 或 flex-row；凡只带裸 flex 者一律属于隐式轴反转隐患。
- **组件设计层自文档化红线**: 所有默认内置 flex-col 的公共容器原语，必须优先提供 direction?: "col" | "row" 属性（或在 JSDoc 显眼标注「默认 flex-col，横向排布请显式传 flex-row」），降低人类与 AI 的记忆负担。
- **实机 computedStyle 断言红线**: 横向工具条与快捷入口条在 E2E / 视觉回归验收中应满足 getComputedStyle(el).flexDirection === "row"，且左右子块中心纵坐标差值在单行视口下接近 0px，0 悬空居中错位。

## 完整工程落地指令模板
```markdown
【AIDevLib 封装容器隐式 flex-col 防轴反转工程规范指令】
请针对「{{TARGET}}」严格执行「封装容器隐式 flex-col 防轴反转」双层防坑规范，彻底杜绝横向工具条在二次封装容器内意外崩塌成「上下两行 + 悬空水平居中」的隐蔽排版缺陷。

### 一、必须先理解的底层 CSS 与 tailwind-merge 原理
- 几乎所有 React + Tailwind / shadcn 二次封装容器（如 DxInsetBlock、Card、DxPageCard、DialogContent）默认内置了 `flex flex-col`。
- 当调用方沿用原生 `<div>` 心智只写 `className="flex items-center justify-between"` 时：在 `tailwind-merge`（`cn()`）中，`flex` 属于 `display` 属性组，而 `flex-col` 属于 `flex-direction` 属性组：**跨组互不冲突，`tailwind-merge` 绝不会删除原有的 `flex-col`**！
- 残留的 `flex-col` 会使主轴保持纵向（↓）、交叉轴变为水平（↔），产生 90° 轴反转连锁反应：`justify-between` 落到纵向彻底失效，而原本用于单行“垂直居中”的 **`items-center` 翻转为“水平居中”**，把左右两块强制堆成上下两行并吸到容器正中央（连夹在中间的 `|` 竖分隔线也会掉到第二行最左边）。

### 二、双层防坑铁律（调用层 + 组件设计层必须同时落地）
1. **调用层铁律（所有业务页面必守）**：
   - 在任何默认内置 `flex-col` 的容器（`DxInsetBlock`、`Card`、`DxPageCard` 等）上排布横向工具条、快捷入口栏或左右两端对齐条时，**必须显式传入 `direction="row"` 或在 `className` 中明确写出 `flex-row`**（例如 `className="flex-row flex-wrap items-center justify-between gap-3"`）。
   - 严禁只写裸 `flex` 依赖原生 `<div>` 默认值；响应式横向切换同样必须写明 `sm:flex-row` / `md:flex-row`。
2. **组件设计层铁律（公共 UI 原语治本）**：
   - 封装通用浅底区块/容器组件（如 `DxInsetBlock`）时，优先暴露显式 `direction?: "col" | "row"` 属性（默认 `"col"` 保持向下兼容），根据 `direction === "row" ? "flex-row" : "flex-col"` 条件输出方向类，并在 JSDoc 中明确提醒「默认 `flex-col`，横向排布请显式传 `direction="row"` 或 `flex-row`，严禁只写 `flex`」。

### 三、全仓排查与实机验收红线
- 扫描目标模块中所有 `<DxInsetBlock` / `<Card` / `<DxPageCard` 带 `justify-between` 或 `items-center` 的调用，凡未显式声明 `direction="row"` 或 `flex-row` 且意图为横向排布的一律修复。
- 实机验证目标横向工具条满足 `getComputedStyle(el).flexDirection === "row"`，左右子块在桌面视口处于同一水平行并紧贴左右两端对齐；严禁使用 `transition-all`，完整兼容浅色与深色主题。
```
