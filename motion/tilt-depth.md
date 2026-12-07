# 3D 视差倾角 (Pointer 3D Tilt)

- Slug: `tilt-depth`
- 交互分类: 鼠标交互
- 时长档位: Layout Spring (stiffness 260 / damping 26)
- 缓动 / 物理参数: `perspective(800px) + rotateX / rotateY (±10°)`
- 驱动属性: `transform (rotateX, rotateY), specular glare`
- 典型槽位: 产品特性标本卡 / 硬件展示卡
- 官网在线体验: https://aidevlib.com/motion/tilt-depth

## 场景概述
展示硬件卡片或架构标本时，随指针产生细腻 3D 倾角与高光扫过。

## 适用与禁用边界
- **适用场景**: 产品特性主标本、数字凭证/硬件卡、可视化组件画廊预览，用微幅倾角传递材质与纵深。
- **避免使用**: 内含密集输入表单、可复制代码块或长列表的业务容器（倾斜会导致文本发虚、难选中）。
- **可打断与降级规则**: 角度变化由弹簧平滑插值，鼠标移出立即回弹至 0° 水平面，快速划过不产生剧烈抖动。

## 正反实践
- **推荐做法**: 将最大旋转角锁定在 ±10° 以内，叠加 6% 极淡镜面高光追踪指针方向，沉稳真实。
- **反例避坑**: 把倾角拉到 ±30° 以上且用生硬线性过渡，造成明显眩晕与边缘锯齿。

## 核心代码参考
```tsx
const rx = useSpring(useTransform(py, [-0.5, 0.5], [10, -10]), { stiffness: 260, damping: 26 })
const ry = useSpring(useTransform(px, [-0.5, 0.5], [-10, 10]), { stiffness: 260, damping: 26 })
// style={{ perspective: 800, rotateX: rx, rotateY: ry, transformStyle: 'preserve-3d' }}
```

## 可直接复制给 AI 的动效提示词
```text
为展示卡片实现克制的指针 3D 视差倾角：容器设 perspective(800px)，用 useMotionValue + useSpring（stiffness 260, damping 26）将指针归一化坐标映射至 rotateX/rotateY 最大 ±10°，配合极淡单色镜面扫光层，移出平滑归零并在 prefers-reduced-motion 下关闭旋转。
```
