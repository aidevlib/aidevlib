# 列表筛选与重排 (FLIP Layout)

- Slug: `list-reorder`
- 交互分类: 列表与滚动
- 时长档位: Layout Spring (stiffness 380 / damping 32)
- 缓动 / 物理参数: `MOTION_SPRINGS.layout`
- 驱动属性: `transform (FLIP layout), opacity`
- 典型槽位: 可排序与筛选的任务列表
- 官网在线体验: https://aidevlib.dev/motion/list-reorder

## 场景概述
任务排序、筛选与增删，合成层 FLIP 弹簧让条目去向一目了然。

## 适用与禁用边界
- **适用场景**: 任务看板排序、条件筛选、新增或删除条目，需要交代条目去向与位置因果。
- **避免使用**: 超过 100 行的虚拟滚动大表格（高频重排动画会消耗主线程，直接瞬时更新）。
- **可打断与降级规则**: 弹簧保留当前速度矢量，连续切换排序维度时条目无缝改道奔向新坐标。

## 正反实践
- **推荐做法**: 基于 FLIP 合成层 transform 平滑移位，配合 tabular-nums 让顶部数量稳定不晃动。
- **反例避坑**: 直接重排 DOM 无过渡导致视线丢失刚操作的行，或用动画驱动 top/margin 引起卡顿。

## 核心代码参考
```tsx
<motion.li
  layout
  transition={{ type: 'spring', stiffness: 380, damping: 32, mass: 0.9 }}
  initial={{ opacity: 0, y: -6 }}
  animate={{ opacity: 1, y: 0 }}
  exit={{ opacity: 0, height: 0 }}
/>
```

## 可直接复制给 AI 的动效提示词
```text
中小型列表的新增、删除与排序使用 FLIP layout 弹簧（stiffness 380, damping 32, mass 0.9）在合成层平滑移位，顶部计数启用 tabular-nums 防横向抖动。
```
