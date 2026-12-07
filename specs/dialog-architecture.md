# 弹窗（Dialog）尺寸与三段式结构规范

- ID: `dialog-architecture`
- 简称: 弹窗尺寸与结构
- 官网对照页: https://aidevlib.dev/specs#dialog-architecture

## 规范摘要
统一 sm / md / lg / xl 四档宽高令牌与 DialogHeader + DialogBody + DialogFooter 三段式 Flex 结构，彻底消除外层滚动右缝、浮层截断、短表单多余滚动条与顶部聚焦环被切。

## 正反方案对比
- **遵循规范**: 仅选 size 与 height 令牌；外壳禁加 overflow-hidden，DialogBody 为唯一 flex-auto min-h-0 滚动区并留 pt-1 聚焦缓冲，页脚不透明通栏贴底。
- **常见反例**: 业务侧手写 w-[520px] max-h-[80vh] overflow-hidden 或外层单容器 overflow-y-auto 配 sticky 页眉页脚，导致右缝错位、下拉截断与聚焦环切平。
- **工程原因**: 一旦允许业务页面自由手写弹窗宽高和外层滚动，不仅全站视觉尺度失控，还会集中诱发 4 类线上顽疾：外层滚动条槽位挤歪页脚与关闭按钮、overflow-hidden 截断内嵌下拉菜单与日期选择器、首行输入框 3px 聚焦环被顶边切平、以及短表单被迫出现多余滚动条。

## 量化指标影响
| 维度 | 遵循规范 | 常见反例 |
| --- | --- | --- |
| 信息密度 | 4 档统一令牌 | 手写宽高碎片化 |
| 视觉噪声 | 1 层唯一滚动区 | 外层滚动挤出右缝 |
| 认知负荷 | 页眉页脚与 × 静止 | 浮层与聚焦环被裁 |
| AI 生成稳定性 | 98% 跨弹窗一致 | 42% 高频复现缺陷 |

## AI 约束提示词
```text
弹窗严禁手写 w-*/h-*/max-h-*/overflow-*，仅选用 sm(480/560)、md(640/640)、lg(800/720)、xl(1024/800) 与 height="auto"|"fixed"；外壳禁加 overflow-hidden，结构强制采用 DialogContent -> 可选 DialogForm（flex min-h-0 flex-auto flex-col）-> DialogHeader（shrink-0 pb-3 pr-11）+ 唯一滚动区 DialogBody（min-h-0 flex-auto overflow-y-auto px-4 pb-4 pt-1）+ 不透明通栏 DialogFooter（mt-auto shrink-0 border-t color-mix）。
```

## 尺寸与约束令牌
| 档位 | 宽度 | 高度上限 | 适用场景 |
| --- | --- | --- | --- |
| sm | 480px | 560px | 1～3 个字段表单（含多行文本框与校验提示）、操作结果、单个选择 |
| md（默认） | 640px | 640px | 常规表单（单列约 5 个字段以内）、带勾选列表的分配/选择 |
| lg | 800px | 720px | 两列长表单、多步向导、带列表或描述的详情 |
| xl | 1024px | 800px | 表格、穿梭选择、版本对比、复杂规则配置 |

### 关键视口与边界说明
- 桌面视口（>= 640px）：宽度上限 calc(100% - 2rem)，高度上限 min(档位最大高度, 100dvh - 64px)；不硬套 0.75 高宽比，常规短表单必须完整展开不得出现滚动条。
- 窄屏视口（< 640px）：左右各留 16px（w-[calc(100%-2rem)]），高度上限 calc(100dvh - 2rem)。
- 高度策略：默认 height="auto"（max-h 按内容贴合）；异步列表、搜索筛选与页签切换场景改用 height="fixed"（h 定高），彻底消除居中弹窗随列表高度反复跳动。
- 形态升级门槛：字段 >= 10、逻辑分区 >= 3，或 lg 档下仍需大段滚动时，升级为侧滑抽屉（Sheet）或独立表单页；简单二次确认使用独立确认框（约 384px）。

### 标准结构参考
```tsx
<DialogContent size="md" height="auto">
  {/* 带表单提交时使用 DialogForm（flex min-h-0 flex-auto flex-col），禁用原生 <form>/<div> 包裹头尾 */}
  <DialogForm onSubmit={handleSubmit}>
    <DialogHeader>
      <DialogTitle>分配成员角色</DialogTitle>
      <DialogDescription>页眉 shrink-0 pb-3 pr-11 避让右上角关闭按钮</DialogDescription>
    </DialogHeader>

    {/* 头底之间唯一滚动容器：min-h-0 flex-auto overflow-y-auto px-4 pb-4 pt-1 */}
    <DialogBody>
      {/* 严禁再嵌套第二层 max-h-* overflow-y-auto */}
    </DialogBody>

    {/* 不透明通栏底栏：mt-auto shrink-0 border-t + color-mix */}
    <DialogFooter>
      <Button type="button" variant="outline">取消</Button>
      <Button type="submit">保存更改</Button>
    </DialogFooter>
  </DialogForm>
</DialogContent>
```

### 核心 CSS 细节
- **1. 外壳禁用 overflow-hidden，圆角下放三段**: DialogContent 外层绝不加 overflow-hidden（避免裁断内嵌下拉菜单、日期选择器等浮层）；圆角分别下放给 DialogHeader（rounded-t-xl）、DialogFooter（rounded-b-xl）与 DialogBody（first:rounded-t-xl last:rounded-b-xl）。
- **2. 用 flex-auto min-h-0 替代单纯 flex-1**: DialogForm 与 DialogBody 统一使用 flex-auto min-h-0：在 height="auto" 下按内容真实高度自然贴合，在 height="fixed" 下自动撑满剩余空间并仅在溢出时滚动。
- **3. 顶部输入聚焦环（ring-3）防裁切留白**: DialogHeader 底距使用 pb-3（12px），紧随其后的 DialogBody 顶部留 pt-1（4px）搭配 px-4 pb-4：两者合出 16px 视觉间距的同时为首行输入框保留 >= 4px 聚焦环空间；无页眉时通过 first:pt-4 恢复对称 py-4。
- **4. 关闭按钮独立定位 + 不透明通栏页脚**: 关闭按钮 × 绝对定位在 top-2.5 right-2.5 z-20（位于滚动区之外，对齐标题中线，DialogHeader 用 pr-11 避让）；DialogFooter 使用不透明底色 color-mix(in oklab, var(--muted) 50%, var(--popover)) 与 border-t，零负 margin 黑魔法即可通栏贴合左右边框与底圆角。
- **5. 局部滚动区用 <ScrollArea> 0px 悬浮或局部 .dx-scrollbar**: 全局根滚动由 @media (any-pointer: fine) 隐藏原生白轨并配 <ViewportScrollbar /> 实现 0px 悬浮；常规 DialogBody 优先用 <ScrollArea> 在内容内侧悬浮胶囊，需原生滚动的表格/虚拟列表仅挂局部 .dx-scrollbar（Firefox 隔离在 @supports 内），严禁全局 *::-webkit-scrollbar。

### 工程护栏
- **ESLint 尺寸与溢出属性拦截（no-restricted-syntax）**: 在 ESLint 中对 DialogContent 与 SheetContent 拦截 className 里的 w-*、h-*、min-w-*、max-w-*、min-h-*、max-h-* 与 overflow-*，强制通过 size 与 height 令牌选型。
- **ESLint 三段式结构拦截（no-restricted-syntax）**: 禁止在 DialogContent 下裸放正文元素（强制装入 DialogBody）；禁止用原生 <form> 或 <div> 包裹页眉/正文/页脚（强制使用 DialogForm 或 <> 片段），防止阻断 Flex 高度传递。
- **桌面短表单零滚动验收红线**: 桌面 1440×900 与 1366×768 视口下，常规短表单（1～5 字段）打开后必须满足 DialogBody.scrollHeight <= DialogBody.clientHeight，绝不挤出多余滚动条。
- **长内容滚动对齐与零裁切验收红线**: 长内容溢出滚动时，DialogHeader 与 DialogFooter 右边界必须与 DialogContent 完全重合（无右侧滚动条留白缝），滚动期间页眉、页脚与 × 纹丝不动，首行输入框聚焦环四边完整无裁切。

## 完整工程落地指令模板
```markdown
【AIDevLib 弹窗（Dialog）样式与三段式结构工程重构指令】
请针对「{{TARGET}}」执行完整的 React + Tailwind / shadcn 弹窗规范排查、公共原语升级与业务弹窗重构，彻底修复弹窗尺寸失控、外层滚动右侧留白、浮层截断、短表单挤出滚动条与聚焦环被裁切等问题。

### 执行步骤
1. 先检查并升级项目公共 Dialog 原语组件（如 components/ui/dialog.tsx）及全局滚动条 CSS，补齐 size / height 令牌、DialogForm、DialogBody 与无 overflow-hidden 外壳。
2. 扫描并重构目标业务弹窗：清除所有手写 w-*/h-*/max-h-*/overflow-* 与外层 sticky 滚动，统一迁移为四档 size + auto/fixed + 三段式 Flex 结构；超标复杂弹窗升级为侧滑抽屉（Sheet）或独立表单页，简单二次确认使用独立确认框（约 384px）。
3. 在 ESLint 配置中补齐静态拦截护栏，并在桌面与窄屏下完成实机验收自检后再交付。

### 一、四档尺寸与高度令牌（禁止业务侧手写宽高）
- sm：宽 480px（sm:max-w-[480px]），最大高 560px，适用于 1～3 个字段表单（含多行文本框与校验提示）、操作结果、单个选择。
- md（默认）：宽 640px（sm:max-w-[640px]），最大高 640px，适用于常规表单（单列约 5 个字段以内）、带勾选列表的分配/选择。
- lg：宽 800px（sm:max-w-[800px]），最大高 720px，适用于两列长表单、多步向导、带列表或描述的详情。
- xl：宽 1024px（sm:max-w-[1024px]），最大高 800px，适用于表格、穿梭选择、版本对比、复杂规则配置。
- 视口自适应：桌面（>= 640px）宽度上限 calc(100% - 2rem)，高度上限 min(档位最大高度, calc(100dvh - 4rem))；窄屏（< 640px）左右各留 16px（w-[calc(100%-2rem)]），高度上限 calc(100dvh - 2rem)。不硬套 0.75 高宽比，常规短表单必须完整展开不得出现滚动条。
- 高度策略：默认 height="auto"（使用 max-h-* 按内容贴合）；含异步列表、搜索筛选或页签切换的弹窗使用 height="fixed"（使用 h-* 固定高度），避免居中弹窗上下跳动。
- 形态升级：字段 >= 10、逻辑分区 >= 3，或 lg 档下仍需大段滚动时，升级为侧滑抽屉（Sheet）或独立表单页；简单二次确认用独立确认框（约 384px）。

### 二、三段式 Flex 严格结构
- 标准层级：DialogContent -> 可选 DialogForm（className="flex min-h-0 flex-auto flex-col"）-> DialogHeader（shrink-0）+ DialogBody（头底之间唯一滚动容器）+ DialogFooter（mt-auto shrink-0）。
- 严禁在 DialogBody 内部再嵌套第二层 max-h-* overflow-y-auto；严禁使用外层单滚动容器 + sticky 吸附页眉页脚；严禁用原生 <form> 或 <div> 直接包裹页眉/正文/页脚（必须使用 DialogForm 或 <> 片段）。

### 三、必须逐条落地的 5 个关键 CSS 细节
1. 外壳禁加 overflow-hidden：DialogContent 采用 flex flex-col rounded-xl bg-popover text-sm text-popover-foreground ring-1 ring-foreground/10，绝不加 overflow-hidden（防止裁断内嵌下拉、日期选择器等浮层），也不要在外壳写统一 p-4/gap-4；圆角下放给 DialogHeader（rounded-t-xl）、DialogFooter（rounded-b-xl）与 DialogBody（first:rounded-t-xl last:rounded-b-xl）。
2. 用 flex-auto min-h-0 替代单纯 flex-1：DialogForm 与 DialogBody 必须带 flex-auto min-h-0，同时兼容 height="auto" 的自然收缩与 height="fixed" 的撑满内部滚动。
3. 聚焦环（ring-3）防裁切：DialogHeader 使用 px-4 pt-4 pb-3 pr-11（底距 12px），DialogBody 使用 min-h-0 flex-auto overflow-y-auto px-4 pb-4 pt-1 first:rounded-t-xl first:pt-4 last:rounded-b-xl（顶部 4px 与页眉 pb-3 拼出 16px 视觉间距且完整保护首行输入框 3px 聚焦环；无页眉时 first:pt-4 自动恢复对称 py-4）。
4. 关闭按钮与不透明通栏页脚：关闭按钮 × 绝对定位在 top-2.5 right-2.5 z-20（位于滚动区之外、对齐标题中线）；DialogFooter 使用 mt-auto shrink-0 flex flex-col-reverse gap-2 rounded-b-xl border-t border-border bg-[color-mix(in_oklab,var(--muted)_50%,var(--popover))] px-4 py-3 sm:flex-row sm:justify-end（不透明底色通栏贴合，无需负 margin 黑魔法）。
5. 全悬浮 0px 滚动条策略（严禁全局 *::-webkit-scrollbar）：根视口按 @media (any-pointer: fine) 隐藏原生经典白轨并挂载全局悬浮 <ViewportScrollbar />（0px 占位、避让顶栏）；常规 DialogBody 优先采用 shadcn <ScrollArea>（Radix ScrollArea）实现 Windows/macOS 一致的 0px 内容内侧悬浮胶囊；仅虚拟列表或 sticky 表头表格按需挂作用域类 .dx-scrollbar（10px 透明槽 + 6px content-box 胶囊，Firefox 隔离在 @supports not selector(::-webkit-scrollbar) 内）。

### 四、ESLint 工程化护栏与 UI 验收红线
- ESLint no-restricted-syntax（尺寸拦截）：禁止在 DialogContent / SheetContent 的 className 中手写 w-*、h-*、min/max-w/h-*、overflow-*，只允许使用 size 与 height 属性。
- ESLint no-restricted-syntax（结构拦截）：禁止在 DialogContent 下裸放正文元素（必须放入 DialogBody），禁止原生 <form>/<div> 包裹页眉与页脚（强制使用 DialogForm 或 <>）。
- UI 验收红线：桌面（1440 / 1366×768）下常规短表单满足 DialogBody.scrollHeight <= DialogBody.clientHeight（零多余滚动条）；长内容溢出滚动时 DialogHeader 与 DialogFooter 右边界与 DialogContent 完全重合（无右侧留白缝），滚动时页眉、页脚与 × 静止不动，首行输入框 3px 聚焦环无裁切，内嵌浮层无截断；严禁 transition-all，完整兼容浅色/深色主题与 prefers-reduced-motion: reduce。
```
