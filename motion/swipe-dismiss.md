# 拖拽与甩滑消散 (Swipe Dismiss)

- Slug: `swipe-dismiss`
- 交互分类: 浮层与手势
- 时长档位: Snappy Spring + 速度阈值判定
- 缓动 / 物理参数: `drag="x" + velocity / offset 消散判定`
- 驱动属性: `transform (translateX), opacity`
- 典型槽位: 通知收件箱 / 待办归档卡片
- 官网在线体验: https://aidevlib.com/motion/swipe-dismiss

## 场景概述
收件箱条目或通知卡片支持横向拖滑归档，达阈值甩出、未达标弹性回正。

## 适用与禁用边界
- **适用场景**: 通知中心清理、移动端/触控板审批待办归档、轻量化卡片式待处理队列的快捷消散。
- **避免使用**: 含横向滚动条的表格行、需框选复制文本的长段落卡片（手势会与文本选择冲突）。
- **可打断与降级规则**: 手势拖拽全程 1:1 跟手，同时判断位移偏移（>85px）与松手初速度（>450px/s），未达阈值即刻柔和回弹。

## 正反实践
- **推荐做法**: 拖动时底层透出清晰的归档语义提示，滑过阈值或轻甩顺势飞出，提前松手零抖动归位。
- **反例避坑**: 生硬要求拖满 100% 宽度才消失，或松手瞬间没有弹簧过渡直接跳回原位。

## 核心代码参考
```tsx
<motion.div
  drag="x"
  dragConstraints={{ left: 0, right: 0 }}
  dragElastic={0.65}
  onDragEnd={(_, info) => {
    if (Math.abs(info.offset.x) > 85 || Math.abs(info.velocity.x) > 450) onDismiss(info.offset.x > 0 ? 1 : -1)
  }}
/>
```

## 可直接复制给 AI 的动效提示词
```text
为可清除通知或收件箱卡片实现横向拖拽甩滑消散（Swipe Dismiss）：使用 motion.div drag="x" 配合底层归档语义淡底色提示，松手时综合判定 |offset.x| > 85px 或 |velocity.x| > 450px/s 顺势沿拖动方向飞出消散，未达阈值则以高阻尼弹簧平滑回正，并提供撤销/还原入口。
```
