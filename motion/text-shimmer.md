# 文字流光加载 (Text Shimmer)

- Slug: `text-shimmer`
- 交互分类: 文字与光影
- 时长档位: 2.2s 循环扫光
- 缓动 / 物理参数: `linear (background-position 100% -> -100%)`
- 驱动属性: `background-position (background-clip: text)`
- 典型槽位: AI Agent 思考中状态行 / 推理步骤提示文案
- 官网在线体验: https://aidevlib.dev/motion/text-shimmer

## 场景概述
用克制的单色银白高光沿文字缓慢扫过，优雅表达 AI 正在思考或流式生成。

## 适用与禁用边界
- **适用场景**: AI 对话思考提示（正在推演审批流 Schema…）、长耗时代码分析或模型检索状态行，替代吵闹的大转圈 Spinner。
- **避免使用**: 静态已完成标题、常驻导航文字或需要高对比快速扫读的报错警告文案。
- **可打断与降级规则**: 仅在 AI 处理中挂载，结果返回后立即切换为静止实色文案；减弱动效下关闭扫光直接呈现稳定高对比文字。

## 正反实践
- **推荐做法**: 采用低反差单色银白线性高光（220% 宽、2.2s 匀速）掠过状态文字，克制安静不抢画面主视觉。
- **反例避坑**: 使用高饱和彩虹渐变高频闪烁，像廉价跑马灯一样干扰阅读。

## 核心代码参考
```tsx
<span className="dx-text-shimmer font-medium">
  正在推演审批流 Schema 约束...
</span>
/* .dx-text-shimmer: background-size: 220% 100%; animation: dx-text-shimmer 2.2s linear infinite; */
```

## 可直接复制给 AI 的动效提示词
```text
实现文字流光加载（Text Shimmer）：用 background-clip: text 与 220% 宽单色银白渐变（110deg，峰值亮白、基色半透浅灰）沿文字以 2.2s linear 匀速循环扫过，仅用于 AI 思考中或流式推演状态文案，完成后立即切回纯色静止文字；严禁彩虹霓虹色，并在 prefers-reduced-motion 下取消动画直接显示清晰实色文字。
```
