# 多状态变形按钮 (Morphing State Pill)

- Slug: `morphing-state-pill`
- 交互分类: 微交互反馈
- 时长档位: Snappy Spring (stiffness 520 / damping 36)
- 缓动 / 物理参数: `spring({ stiffness: 520, damping: 36, mass: 0.8 })`
- 驱动属性: `transform (layout FLIP, scale), opacity`
- 典型槽位: 表单提交发布按钮 / 异步部署主按钮
- 官网在线体验: https://aidevlib.com/motion/morphing-state-pill

## 场景概述
单枚主按钮在待提交、加载中、成功勾选与失败态之间平滑形变宽度与图标。

## 适用与禁用边界
- **适用场景**: 表单发布、保存配置、触发异步构建等单一核心提交按钮，把执行过程与结果反馈直接凝聚在触发点上。
- **避免使用**: 同步即时跳转的普通导航链接，或会同时改变页面多处数据的复杂批处理任务。
- **可打断与降级规则**: 加载中禁用重复提交但提供清晰的旋转进度指示；成功或失败态自动或点击重置回初始态，宽度连续不硬跳。

## 正反实践
- **推荐做法**: 按钮外框用 layout 弹簧平滑适应不同文案宽度，图标经 AnimatePresence 缩放形变（Spinner -> SVG 勾选），语义色克制准确。
- **反例避坑**: 状态切换时按钮宽度瞬间塌缩跳动、文案折行或整颗按钮闪白重绘。

## 核心代码参考
```tsx
<motion.button layout transition={MOTION_SPRINGS.snappy} className="inline-flex h-9 items-center gap-2 rounded-full px-4">
  <AnimatePresence mode="popLayout" initial={false}>
    <motion.span key={status} initial={{ opacity: 0, y: 6 }} animate={{ opacity: 1, y: 0 }} exit={{ opacity: 0, y: -6 }} />
  </AnimatePresence>
</motion.button>
```

## 可直接复制给 AI 的动效提示词
```text
实现多状态变形按钮（Morphing State Pill）：在同一按钮内完成 Idle -> Loading（旋转指示器）-> Success（翠绿语义勾选）或 Error（玫红提示）流转；外框用 layout 弹簧（stiffness 520, damping 36）平滑适配宽度，内部图标与短文案用 AnimatePresence 做 140ms 微位移淡切，零宽度硬跳，严禁 transition-all，并兼容 prefers-reduced-motion。
```
