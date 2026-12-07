# 分段滑块切换 (Shared Pill Glide)

- Slug: `segmented-glide`
- 交互分类: 原位形变
- 时长档位: Snappy Spring (stiffness 520 / damping 36)
- 缓动 / 物理参数: `MOTION_SPRINGS.snappy`
- 驱动属性: `transform (layoutId 共享滑块), color`
- 典型槽位: 视图模式分段切换器
- 官网在线体验: https://aidevlib.dev/motion/segmented-glide

## 场景概述
2 至 5 个互斥模式或视图切换，背景滑块按高阻尼弹簧精准滑移。

## 适用与禁用边界
- **适用场景**: 2 至 5 个互斥视图、模式、密度或时间范围的快速切换，建立清晰的排他感。
- **避免使用**: 超过 6 个选项（改用 Select 下拉）或承载大量异构页面的主路由跳转。
- **可打断与降级规则**: 滑块在任意时刻被点向第三项时自动按惯性平滑转向，零闪烁、零滞后。

## 正反实践
- **推荐做法**: 单一无描边滑块在凹槽轨道内精准滑向目标项，阻尼比接近临界收敛，克制无过冲。
- **反例避坑**: 用一排独立带边框按钮生硬切色，或把弹簧阻尼调太低导致滑块来回震荡。

## 核心代码参考
```tsx
{active && (
  <motion.span
    layoutId="segmented-pill"
    transition={{ type: 'spring', stiffness: 520, damping: 36, mass: 0.8 }}
    className="absolute inset-0 rounded-md bg-surface shadow-[var(--shadow-card)]"
  />
)}
```

## 可直接复制给 AI 的动效提示词
```text
互斥模式切换统一使用一体式 Segmented Control，激活态由无描边背景滑块通过 layoutId 配合高阻尼弹簧（stiffness 520, damping 36, mass 0.8）平顺滑动，禁止成排独立带边框按钮。
```
