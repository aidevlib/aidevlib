# 数字平滑滚动 (Rolling Counter)

- Slug: `rolling-number`
- 交互分类: 微交互反馈
- 时长档位: Snappy Spring (stiffness 460 / damping 34)
- 缓动 / 物理参数: `tabular-nums + 方向性 translateY 滚轮`
- 驱动属性: `transform (translateY), opacity`
- 典型槽位: 价格方案数字 / 待办统计计数器
- 官网在线体验: https://aidevlib.com/motion/rolling-number

## 场景概述
价格切换、核心指标或计数增减时，按变化方向单数字垂直滚动落位。

## 适用与禁用边界
- **适用场景**: 月付/年付方案切价、购物车数量增减、审批待办角标变动、实时统计看板核心数字更新。
- **避免使用**: 每秒刷新数十次的高频日志/行情流（直接瞬时更新 + tabular-nums，强加滚动只会模糊难读）。
- **可打断与降级规则**: 连续快速增减时直接切入最新目标数字并保持方向一致，单字符槽位定宽不抖动。

## 正反实践
- **推荐做法**: 全程锁定 font-variant-numeric: tabular-nums，仅变动的数位按增大上滚、减小下滚流畅过渡。
- **反例避坑**: 直接硬切数字且不启用等宽数字，导致货币符号与单位宽度反复左右颤动。

## 核心代码参考
```tsx
<span className="inline-flex overflow-hidden font-mono tabular-nums">
  <AnimatePresence mode="popLayout" initial={false}>
    <motion.span key={digit} initial={{ y: dir * 16, opacity: 0 }} animate={{ y: 0, opacity: 1 }} exit={{ y: dir * -16, opacity: 0 }} />
  </AnimatePresence>
</span>
```

## 可直接复制给 AI 的动效提示词
```text
为价格与关键计数器实现方向性数字滚轮（Rolling Counter）：外层开启 tabular-nums 并为每位数字保留固定槽位与 overflow-hidden，数值增大时新数字自下而上滚入、减小时自上而下滚入，采用高阻尼弹簧（stiffness 460, damping 34），相邻单位宽度零抖动。
```
