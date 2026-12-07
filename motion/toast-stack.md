# 堆叠通知展开 (Stacked Toast Deck)

- Slug: `toast-stack`
- 交互分类: 浮层与手势
- 时长档位: Layout Spring (stiffness 380 / damping 32)
- 缓动 / 物理参数: `scale(1 - i * 0.05) + translateY 叠层展开`
- 驱动属性: `transform (translateY, scale), opacity`
- 典型槽位: 全局异步任务通知队列
- 官网在线体验: https://aidevlib.dev/motion/toast-stack

## 场景概述
多条跨区通知静默收拢为景深叠牌，悬停时平滑扇形展开阅读。

## 适用与禁用边界
- **适用场景**: 跨页面异步任务完成、批量导入进度、系统事件推送等多条并行全局通知，兼顾信息量与屏幕净空。
- **避免使用**: 单条行内保存反馈（应直接用行内淡底色），或需要强制阻断确认的致命错误。
- **可打断与降级规则**: 悬停展开与移出收拢可随时打断，期间新推送的通知直接从栈顶丝滑入列并顺推旧项。

## 正反实践
- **推荐做法**: 静息时后方通知按 0.95/0.90 缩放错位收纳只露边缘，鼠标移入立即等距展开并暂停倒计时。
- **反例避坑**: 将 4 至 5 条完整高度横幅垂直堆满屏幕角落，大片遮挡主界面与底部操作按钮。

## 核心代码参考
```tsx
animate={{
  y: expanded ? idx * -56 : idx * -10,
  scale: expanded ? 1 : 1 - idx * 0.05,
  opacity: idx > 2 ? 0 : 1 - idx * 0.14,
}}
transition={MOTION_SPRINGS.layout}
```

## 可直接复制给 AI 的动效提示词
```text
全局多条通知采用 Sonner 式景深堆叠（Stacked Toast Deck）：静息态保留最多 3 层可见叠牌，后层依次递减 scale 0.05 与 10px 纵向错位；鼠标悬停整组时以 layout 弹簧平滑展开为等距清单，新通知自顶/底轻盈入场，严禁多条整高通知堆满画面遮挡操作区。
```
