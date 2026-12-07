# 灵动岛多步形变 (Dynamic Island Morph)

- Slug: `dynamic-island-morph`
- 交互分类: 原位形变
- 时长档位: Layout Spring (stiffness 380 / damping 32)
- 缓动 / 物理参数: `spring({ stiffness: 380, damping: 32, mass: 0.9 })`
- 驱动属性: `transform (layout FLIP), opacity, filter (blur 4px -> 0)`
- 典型槽位: 顶部实时任务状态胶囊 / 审批流进展岛
- 官网在线体验: https://aidevlib.dev/motion/dynamic-island-morph

## 场景概述
单一哑光黑胶囊在紧凑态、展开预览与完成态之间连续形变宽高圆角与轻模糊切换。

## 适用与禁用边界
- **适用场景**: 异步任务进度胶囊、全局审批通知岛、多阶段状态机切换（待处理 -> 详情预览 -> 已签发），维持单焦点空间连续性。
- **避免使用**: 需要长时间并排对照大量表单字段的复杂编辑界面，或静态不变化的纯展示标签。
- **可打断与降级规则**: 所有阶段共享同一个 layout 容器，连续快速切换步骤时弹簧直接平滑重定向目标尺寸，不中断不闪烁。

## 正反实践
- **推荐做法**: 单一容器用 layout 弹簧平滑过渡尺寸与圆角，内容层搭配 4px 微模糊淡入淡出消除尺寸变化时的文字裁切感。
- **反例避坑**: 不同状态渲染完全独立且尺寸硬跳的盒子，切换瞬间文本溢界裁切或整块突兀闪烁。

## 核心代码参考
```tsx
<motion.div layout transition={MOTION_SPRINGS.layout} className="overflow-hidden bg-[#0a0a0c] text-white">
  <AnimatePresence mode="popLayout" initial={false}>
    <motion.div key={step} initial={{ opacity: 0, filter: 'blur(4px)' }} animate={{ opacity: 1, filter: 'blur(0px)' }} exit={{ opacity: 0, filter: 'blur(4px)' }} />
  </AnimatePresence>
</motion.div>
```

## 可直接复制给 AI 的动效提示词
```text
实现灵动岛多步形变（Dynamic Island Morph）：使用单一深黑哑光容器承载多阶段状态（如待审批 -> 预览 -> 已签发），外框用 layout 弹簧（stiffness 380, damping 32）连续过渡宽高与圆角，内部内容使用 AnimatePresence 搭配 opacity 与轻幅 blur(4px -> 0) 过渡（180ms），支持随时打断切步，严禁 transition-all，并兼容 prefers-reduced-motion。
```
