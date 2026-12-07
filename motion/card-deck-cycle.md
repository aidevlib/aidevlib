# 堆叠牌组洗牌 (Card Deck Cycle)

- Slug: `card-deck-cycle`
- 交互分类: 浮层与手势
- 时长档位: Layout Spring (stiffness 360 / damping 30)
- 缓动 / 物理参数: `spring({ stiffness: 360, damping: 30, mass: 0.9 })`
- 驱动属性: `transform (translateX, translateY, scale, rotate), opacity`
- 典型槽位: 精选案例卡片堆叠 / 引导提示卡组
- 官网在线体验: https://aidevlib.com/motion/card-deck-cycle

## 场景概述
点击或横向拖出顶层卡片将其甩回牌底，后排卡片按纵深阶梯顺滑前移补位。

## 适用与禁用边界
- **适用场景**: 精选特性巡览、灵感卡片翻阅、单焦点任务审核队列，用有限空间呈现有序层次与自然翻牌触感。
- **避免使用**: 需要用户同时横向对比多项数据指标的决策页面（堆叠会遮挡后排信息）。
- **可打断与降级规则**: 拖过阈值或点击切换立即将顶卡循环移至队列末尾，后排卡同步提升层级与缩放，支持连续快速翻牌不卡死。

## 正反实践
- **推荐做法**: 用 3 层明确景深阶梯（scale 1 / 0.95 / 0.90 与 y 偏移）呈现秩序感，顶卡拖拽微旋 ±6° 并干脆回落牌底。
- **反例避坑**: 直接生硬替换数组内容无纵深递进，或整副牌大幅乱飞旋转造成晕眩。

## 核心代码参考
```tsx
{deck.map((card, i) => (
  <motion.div
    key={card.id}
    drag={i === 0 ? 'x' : false}
    animate={{ y: i * 10, scale: 1 - i * 0.05, opacity: 1 - i * 0.16, zIndex: deck.length - i }}
    transition={MOTION_SPRINGS.layout}
  />
))}
```

## 可直接复制给 AI 的动效提示词
```text
实现堆叠牌组洗牌（Card Deck Cycle）：用 3 层单色卡片按索引计算纵深阶梯（scale 递减 0.05、translateY 递增 10px、opacity 递减），顶层卡片支持横向拖拽（微旋 <= ±6°）或点击触发甩出并循环插入队尾，后排卡片用 layout 弹簧（stiffness 360, damping 30）顺滑补位；严禁 transition-all，并在 prefers-reduced-motion 下改为柔和淡切。
```
