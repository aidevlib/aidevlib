# 动态伸缩工具栏 (Expandable Toolbar)

- Slug: `expandable-toolbar`
- 交互分类: 原位形变
- 时长档位: Layout Spring (stiffness 380 / damping 32)
- 缓动 / 物理参数: `spring({ stiffness: 380, damping: 32, mass: 0.9 })`
- 驱动属性: `transform (layout FLIP), opacity`
- 典型槽位: 画布顶部浮动操作栏 / 列表行内搜索扩展栏
- 官网在线体验: https://aidevlib.com/motion/expandable-toolbar

## 场景概述
紧凑工具栏点击搜索或筛选后原地横向延展为输入框，关闭后平滑收拢回胶囊。

## 适用与禁用边界
- **适用场景**: 画布悬浮工具栏、紧凑顶栏搜索入口、列表局部筛选栏，在不增加第二行高度的前提下按需展开输入控件。
- **避免使用**: 高频核心搜索页（搜索框本身应常驻直接可见，不要隐藏在二次点击后面）。
- **可打断与降级规则**: 展开与收起共享同一外框与图标位置（layout="position"），支持 ESC 与失焦随时中途折返并自动归还焦点。

## 正反实践
- **推荐做法**: 外框原地横向弹簧延展，相邻图标通过 layout="position" 顺滑让位，展开后自动聚焦且不挤压下方布局。
- **反例避坑**: 点击按钮在下方突然撑出第二整行筛选栏，把整页正文内容向下顶跳。

## 核心代码参考
```tsx
<motion.div layout transition={MOTION_SPRINGS.layout} className="inline-flex items-center gap-1.5 rounded-full border bg-card p-1">
  <motion.button layout="position" onClick={() => setExpanded(v => !v)} />
  <AnimatePresence initial={false}>
    {expanded && <motion.input initial={{ opacity: 0, width: 0 }} animate={{ opacity: 1, width: 170 }} exit={{ opacity: 0, width: 0 }} />}
  </AnimatePresence>
</motion.div>
```

## 可直接复制给 AI 的动效提示词
```text
实现动态伸缩工具栏（Expandable Toolbar）：紧凑悬浮工具栏点击搜索按钮后在原位横向弹簧延展（stiffness 380, damping 32）呈现可聚焦输入框，固定高度零垂直跳动；保留图标使用 layout="position" 平滑位移，支持 ESC 一键收起，确保聚焦环不被裁切且严禁 transition-all，并兼容 prefers-reduced-motion。
```
