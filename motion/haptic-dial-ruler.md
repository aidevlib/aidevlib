# 精密刻度拨盘 (Haptic Dial Ruler)

- Slug: `haptic-dial-ruler`
- 交互分类: 浮层与手势
- 时长档位: Layout Spring + Detent Snap
- 缓动 / 物理参数: `spring({ stiffness: 420, damping: 34 })`
- 驱动属性: `transform (translateX, scaleY), opacity`
- 典型槽位: 参数微调刻度尺 / 缩放比例精密调节器
- 官网在线体验: https://aidevlib.dev/motion/haptic-dial-ruler

## 场景概述
横向拖动刻度标尺时中心邻近刻度自然抬升放大，松手带惯性吸附最近刻度并实时读数。

## 适用与禁用边界
- **适用场景**: 动效阻尼调节、画布缩放倍率、音频/时间轴等需要精细手感与连续数值感知的参数控制面板。
- **避免使用**: 只需在两三个离散枚举间切换的普通选项（直接用 SegmentedControl 或 Select 更高效）。
- **可打断与降级规则**: 支持指针拖拽、左右方向键微调与点击直达；拖出两端提供橡皮筋阻尼并在松手后平滑回弹吸附至合法整数刻度。

## 正反实践
- **推荐做法**: 按与中心游标的水平距离连续放大刻度线高度与明度，数值使用 tabular-nums 稳固对齐，松手精准落位整数刻度。
- **反例避坑**: 生硬步进跳格且无边界阻尼或中心焦距提示，拖动时手感干涩、数值宽度左右抖动。

## 核心代码参考
```tsx
const dragX = useMotionValue(0)
// 松手按 step 吸附：const snapped = Math.round(val / step) * step
// 距中心越近刻度 scaleY 越高，读数开启 tabular-nums
```

## 可直接复制给 AI 的动效提示词
```text
实现精密刻度拨盘（Haptic Dial Ruler）：构建横向可拖拽刻度标尺，通过 useMotionValue 追踪偏移并在两端提供轻阻尼回弹，各刻度线按距中心指针的实时距离平滑放大高度与不透明度，松手按步进弹簧吸附至最近刻度，顶部或底部配 tabular-nums 实时读数并支持键盘左右键微调；严禁 transition-all，兼容 prefers-reduced-motion。
```
