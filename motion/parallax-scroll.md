# 滚动跟随与吸顶收缩 (Scroll-Linked)

- Slug: `parallax-scroll`
- 交互分类: 列表与滚动
- 时长档位: 1:1 滚动进度映射 (Scroll-Driven)
- 缓动 / 物理参数: `useScroll({ container }) + useTransform`
- 驱动属性: `transform (scaleX, translateY), opacity, height`
- 典型槽位: 长文档吸顶标题栏与阅读进度条
- 官网在线体验: https://aidevlib.dev/motion/parallax-scroll

## 场景概述
文档与长面板滚动时，吸顶标题连续收缩、进度细线与视差层 1:1 联动。

## 适用与禁用边界
- **适用场景**: 长文档阅读顶栏、详情页吸顶概览条、产品展示页克制视差层，始终不劫持原生滚轮惯性。
- **避免使用**: 劫持原生滚动速度的整屏强制翻页，或在表格高频滚动区做大幅度晃动视差。
- **可打断与降级规则**: 完全由滚动条当前位置决定每一帧状态，正向滚动、回拉或惯性甩动全程零延迟严格同步。

## 正反实践
- **推荐做法**: 用 useScroll 连续映射吸顶标题收缩与 2px 进度细线，不触发阈值跳变，不劫持原生滚动。
- **反例避坑**: 在 onScroll 阈值处硬切大号/小号 class，导致吸顶临界点反复抖动且下方内容突然上窜。

## 核心代码参考
```tsx
const { scrollYProgress, scrollY } = useScroll({ container: scrollRef })
const headerHeight = useTransform(scrollY, [0, 72], [44, 32])
const layerY = useTransform(scrollYProgress, [0, 1], [0, -14])
// <motion.div style={{ scaleX: scrollYProgress }} className="h-[2px] origin-left bg-signal" />
```

## 可直接复制给 AI 的动效提示词
```text
实现滚动跟随与吸顶收缩（Scroll-Linked）：使用 useScroll 连续驱动顶栏 2px 进度细线（scaleX）与吸顶栏平滑高度/字号收敛，以及幅度 <= 16px 的克制视差层，全程保持原生滚动不被劫持，避免在单一 scrollTop 阈值硬切高度引发跳动，并在 prefers-reduced-motion 下关闭视差位移。
```
