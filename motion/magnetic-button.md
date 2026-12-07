# 磁吸按钮 (Magnetic Pull)

- Slug: `magnetic-button`
- 交互分类: 鼠标交互
- 时长档位: Snappy Spring (stiffness 320 / damping 24)
- 缓动 / 物理参数: `useSpring({ stiffness: 320, damping: 24, mass: 0.4 })`
- 驱动属性: `transform (translate3d x/y)`
- 典型槽位: 首页唯一主 CTA 按钮
- 官网在线体验: https://aidevlib.dev/motion/magnetic-button

## 场景概述
官网唯一主 CTA 或画布焦点操作，靠近即产生克制引力牵引。

## 适用与禁用边界
- **适用场景**: 高权重主行动按钮、作品集入口、创意交互工具栏的单一核心触发点，强化指针接近时的物理反馈。
- **避免使用**: 高密度表单提交区、密集数据表行操作或移动端纯触屏按钮，滥用会让点击落点飘移。
- **可打断与降级规则**: 纯 MotionValue 零重渲染追踪指针，移出触发区瞬间平滑归零，随时再次进入无缝接管速度。

## 正反实践
- **推荐做法**: 限制最大偏移在 ±10px 内并用高阻尼弹簧跟随，离开后零过冲回正。
- **反例避坑**: 按钮大幅乱跑超过 32px 或低阻尼晃动，让用户根本点不中目标按钮。

## 核心代码参考
```tsx
const x = useMotionValue(0)
const y = useMotionValue(0)
const sx = useSpring(x, { stiffness: 320, damping: 24, mass: 0.4 })
const sy = useSpring(y, { stiffness: 320, damping: 24, mass: 0.4 })
// onPointerMove: x.set((e.clientX - cx) * 0.22); y.set((e.clientY - cy) * 0.22)
// onPointerLeave: x.set(0); y.set(0)
```

## 可直接复制给 AI 的动效提示词
```text
为高权重主按钮实现克制磁吸交互：通过 useMotionValue + useSpring（stiffness 320, damping 24, mass 0.4）追踪指针相对中心偏移，将位移系数限制在 0.22（最大 ±10px），仅驱动 transform，离开瞬间平滑归零，并完整尊重 prefers-reduced-motion。
```
