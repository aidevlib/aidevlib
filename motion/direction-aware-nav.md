# 方向感知导航菜单 (Direction-Aware Nav)

- Slug: `direction-aware-nav`
- 交互分类: 鼠标交互
- 时长档位: Layout Spring (stiffness 380 / damping 32)
- 缓动 / 物理参数: `spring({ stiffness: 380, damping: 32, mass: 0.9 })`
- 驱动属性: `transform (translateX), width, height, opacity`
- 典型槽位: 官网顶栏多级产品导航菜单
- 官网在线体验: https://aidevlib.com/motion/direction-aware-nav

## 场景概述
悬停相邻导航项时共享弹层平滑缩放尺寸，内部面板按移动方向左右滑切。

## 适用与禁用边界
- **适用场景**: 顶部导航多栏下拉菜单（产品 / 引擎 / 文档），需要用户在相邻菜单项间快速横向扫读而无闪烁断开感。
- **避免使用**: 只有一个菜单项的孤立下拉按钮，或移动端纯点击折叠菜单（无横向悬停轨迹）。
- **可打断与降级规则**: 记录上一次与当前索引差值决定滑动正负方向；指针快速来回扫过时共享容器不销毁，直接折返目标尺寸与方向。

## 正反实践
- **推荐做法**: 复用同一弹层容器通过 layout 弹簧平滑变形尺寸，面板内容按 index 方向做 ±18px 轻幅横移切换。
- **反例避坑**: 每次移到相邻菜单就销毁旧弹层再从中心重新弹出，导致闪烁跳帧且丢失横向空间方向感。

## 核心代码参考
```tsx
const dir = nextIdx > prevIdx ? 1 : -1
<motion.div layout transition={MOTION_SPRINGS.layout}>
  <AnimatePresence mode="popLayout" custom={dir}>
    <motion.div key={activeTab} initial={{ opacity: 0, x: dir * 18 }} animate={{ opacity: 1, x: 0 }} exit={{ opacity: 0, x: dir * -18 }} />
  </AnimatePresence>
</motion.div>
```

## 可直接复制给 AI 的动效提示词
```text
实现方向感知导航菜单（Direction-Aware Nav）：多个导航触发项共用一个浮层容器，使用 layout 弹簧（stiffness 380, damping 32）连续变形宽高；计算相邻索引差值 dir，内部面板按 dir * ±18px 配合 opacity 在 180ms 内平滑横滑切换；快速横向扫过不销毁容器，严禁 transition-all，并在 prefers-reduced-motion 下退化为瞬时切换。
```
