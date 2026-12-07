# 程序坞波浪放大 (Cursor Dock)

- Slug: `dock-magnify`
- 交互分类: 鼠标交互
- 时长档位: Snappy Spring (stiffness 420 / damping 28)
- 缓动 / 物理参数: `distance -> width/scale bell curve + useSpring`
- 驱动属性: `width / transform (scale), opacity (tooltip)`
- 典型槽位: 画布底部快捷工具坞
- 官网在线体验: https://aidevlib.dev/motion/dock-magnify

## 场景概述
画布底部快捷工具坞，指针扫过时图标按距离呈现物理波浪放大。

## 适用与禁用边界
- **适用场景**: 画布底部浮动工具栏、快捷模式切换坞、高辨识度图标导航，用近大远小曲线强化目标定位。
- **避免使用**: 超过 10 个文字标签的主导航或移动端触控栏（没有悬停指针且文字放大易折行）。
- **可打断与降级规则**: 每个图标独立订阅父级 mouseX MotionValue，指针横扫全程 60fps 零重渲染，移出即齐平收拢。

## 正反实践
- **推荐做法**: 基于指针水平距离高斯/三角衰减计算相邻图标尺寸，配合高阻尼弹簧丝滑起伏。
- **反例避坑**: 仅用 CSS :hover 生硬瞬间放大单个图标，造成相邻图标剧烈跳格推挤。

## 核心代码参考
```tsx
const distance = useTransform(mouseX, (val) => val - iconCenterX)
const size = useSpring(useTransform(distance, [-110, 0, 110], [40, 58, 40]), {
  stiffness: 420,
  damping: 28,
  mass: 0.4,
})
```

## 可直接复制给 AI 的动效提示词
```text
实现指针距离驱动的底部工具坞放大交互：父容器用单一 mouseX MotionValue 广播指针横坐标，每个图标按中心距离 [-110, 0, 110]px 映射尺寸 [40, 58, 40]px 并经由 useSpring（stiffness 420, damping 28, mass 0.4）平滑过渡，移出容器时重置为 Infinity 平滑归位。
```
