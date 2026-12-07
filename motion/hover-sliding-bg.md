# 悬停背景跟随 (Hover Sliding Plate)

- Slug: `hover-sliding-bg`
- 交互分类: 鼠标交互
- 时长档位: Snappy Spring (stiffness 520 / damping 36)
- 缓动 / 物理参数: `spring({ stiffness: 520, damping: 36, mass: 0.8 })`
- 驱动属性: `transform (layoutId FLIP), opacity`
- 典型槽位: 能力矩阵网格 / 快捷命令卡片组
- 官网在线体验: https://aidevlib.dev/motion/hover-sliding-bg

## 场景概述
指针在卡片网格间移动时，柔和浅底块通过共享 layoutId 顺滑滑移跟手高亮。

## 适用与禁用边界
- **适用场景**: 2×2 或 3×2 功能目录网格、模板选择器、快捷键索引面板，提升大面积无框网格的扫读聚焦连贯性。
- **避免使用**: 密集数据表格单元格或需要多选高亮的列表（单一底块无法同时表达多选态）。
- **可打断与降级规则**: 由单一 hoveredId 驱动共享 layoutId，指针高速划过网格或离开容器时即刻跟进或平滑淡出，零延迟排队。

## 正反实践
- **推荐做法**: 用单一 layoutId 柔和底块在网格项背后平滑滑行，移出网格淡出，保持纯粹无框克制质感。
- **反例避坑**: 给每张卡片独立写 500ms 拖沓渐变或硬切重边框，扫过时残影重重、缺乏连续导引感。

## 核心代码参考
```tsx
{hoveredId === item.id && (
  <motion.span
    layoutId="grid-hover-plate"
    transition={MOTION_SPRINGS.snappy}
    className="pointer-events-none absolute inset-0 rounded-xl bg-accent"
  />
)}
```

## 可直接复制给 AI 的动效提示词
```text
实现悬停背景跟随（Hover Sliding Plate）：在网格容器内维护单个 hoveredId 状态，将悬停浅底高亮块用 Framer Motion 共享 layoutId（stiffness 520, damping 36, mass 0.8）绝对定位于卡片文字层之下，移出容器时平滑淡出，无边框无彩光，严禁 transition-all，并兼容 prefers-reduced-motion。
```
