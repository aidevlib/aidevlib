# 长按蓄力确认 (Hold-to-Confirm)

- Slug: `hold-to-confirm`
- 交互分类: 微交互反馈
- 时长档位: 按住 900~1200ms 充能 / 松手 180ms 弹回
- 缓动 / 物理参数: `scaleX linear 充能 + snappy 回撤`
- 驱动属性: `transform (scaleX progress, scale 0.98), color`
- 典型槽位: 删除项目 / 清空沙盒数据按钮
- 官网在线体验: https://aidevlib.dev/motion/hold-to-confirm

## 场景概述
高危或破坏性操作用长按进度充能替代弹窗打断，松手即刻撤销。

## 适用与禁用边界
- **适用场景**: 删除草稿、清空缓存、撤销发布、终止运行实例等中高频破坏性操作，在不弹确认框的前提下提供明确摩擦。
- **避免使用**: 涉及不可逆资金扣款或注销账号（仍需二次输入核验弹窗），或普通高频日常按钮。
- **可打断与降级规则**: 任意时刻松手或指针移出按钮边界，充能条立即平滑回退至 0%，绝不误触执行。

## 正反实践
- **推荐做法**: 按住期间底部语义进度条线性充能并实时反馈百分比，中途松手立即弹性取消，蓄满即刻落位确认。
- **反例避坑**: 单击直接清空数据毫无防护，或每删一条小草稿都弹出刺眼的全屏警告框打断节奏。

## 核心代码参考
```tsx
const progress = useMotionValue(0)
// onPointerDown: animate(progress, 1, { duration: 1.0, ease: 'linear', onComplete: onConfirm })
// onPointerUp / Leave: animate(progress, 0, { duration: 0.18, ease: [0.22, 1, 0.36, 1] })
// <motion.span style={{ scaleX: progress }} className="origin-left bg-rose-500/20" />
```

## 可直接复制给 AI 的动效提示词
```text
为破坏性操作实现长按蓄力确认（Hold-to-Confirm）：通过 onPointerDown 驱动 scaleX 进度层在 900~1200ms 内线性填满，onPointerUp/Leave/Cancel 任意时刻中断并 180ms 平滑退回 0%，百分比开启 tabular-nums，键盘回车/空格长按同步可用。
```
