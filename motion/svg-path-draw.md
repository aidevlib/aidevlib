# SVG 路径绘制图标 (SVG Path Draw)

- Slug: `svg-path-draw`
- 交互分类: 微交互反馈
- 时长档位: 240ms (pathLength)
- 缓动 / 物理参数: `cubic-bezier(0.22, 1, 0.36, 1)`
- 驱动属性: `stroke-dashoffset (pathLength), opacity`
- 典型槽位: 复制成功勾选 / 表单校验通过 / 锁定状态图标
- 官网在线体验: https://aidevlib.com/motion/svg-path-draw

## 场景概述
用 motion.path pathLength 从 0 到 1 按笔顺精准绘出矢量图标，赋予极轻的完成确认感。

## 适用与禁用边界
- **适用场景**: 复选勾选、复制成功对勾、安全锁切换、单步验收完成图标，强化精细工具产品的手绘笔触质感。
- **避免使用**: 复杂多色插画或高频刷新的列表状态点（逐笔绘制超过 300ms 会拖慢扫读节奏）。
- **可打断与降级规则**: 每次状态切换立刻从当前或零点重启绘制，无需等待上一段结束；减弱动效下直接渲染完整路径（pathLength = 1）。

## 正反实践
- **推荐做法**: 用单根或多段有序 pathLength 0 -> 1（240ms 快入缓出）勾勒图标笔画，strokeLinecap="round" 收口利落。
- **反例避坑**: 直接把整张图标硬闪切出或用 700ms 匀速慢描，显得僵硬拖沓。

## 核心代码参考
```tsx
<motion.path
  d="M5 13l4 4L19 7"
  initial={{ pathLength: 0, opacity: 0 }}
  animate={{ pathLength: 1, opacity: 1 }}
  transition={{ duration: 0.24, ease: MOTION_EASES.standard }}
/>
```

## 可直接复制给 AI 的动效提示词
```text
实现 SVG 路径绘制图标（SVG Path Draw）：对勾选、复制完成、锁态切换等轻量矢量图标使用 motion.path 的 pathLength: 0 -> 1 配合 strokeLinecap="round" 与 strokeLinejoin="round"，时长 220ms–260ms、缓动 cubic-bezier(0.22, 1, 0.36, 1)，仅驱动描边绘制与透明度，严禁 transition-all，并在 prefers-reduced-motion 下直接显示完整路径。
```
