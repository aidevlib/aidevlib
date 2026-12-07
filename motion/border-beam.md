# 发丝边框流光 (Hairline Border Beam)

- Slug: `border-beam`
- 交互分类: 文字与光影
- 时长档位: 4.2s 匀速巡航
- 缓动 / 物理参数: `linear (rotate 0deg -> 360deg)`
- 驱动属性: `transform (rotate), CSS mask-composite: exclude`
- 典型槽位: 核心硬件展示面板 / 激活态 AI 工作区外框
- 官网在线体验: https://aidevlib.dev/motion/border-beam

## 场景概述
一道 1px 极细银白高光沿哑光黑面板圆角边框平稳巡航，传递精密硬件通电质感。

## 适用与禁用边界
- **适用场景**: 首屏唯一焦点展示窗口、当前正在运行的 AI 任务主面板、高阶特性 spotlight 容器（全屏至多 1 处）。
- **避免使用**: 列表里的每一张普通卡片同时开启流光（满屏旋转边框会严重分散注意力并消耗 GPU）。
- **可打断与降级规则**: 纯 GPU transform 旋转配合 1px mask 裁切，不触发布局重排；减弱动效下静止呈现微弱发丝边线。

## 正反实践
- **推荐做法**: 通过 padding: 1px 与 mask-composite: exclude 将锥形银白微光精准约束在 1px 发丝边线上匀速慢转。
- **反例避坑**: 在 4px 粗边框上叠加刺眼霓虹彩虹与大范围 box-shadow 发光，廉价且吞噬内部信息层级。

## 核心代码参考
```tsx
<div className="relative rounded-2xl bg-[#0a0a0c] p-5">
  <div aria-hidden="true" className="dx-border-beam" />
  {/* 内部仪表与正文 */}
</div>
```

## 可直接复制给 AI 的动效提示词
```text
实现发丝边框流光（Hairline Border Beam）：在单一哑光暗色焦点容器内叠放 pointer-events-none 伪边框层，使用 padding: 1px 与 mask-composite: exclude（WebKit 用 xor）将单色银白 conic-gradient 严格裁切在 1px 圆角边线内，通过 GPU transform: rotate(0deg -> 360deg) 以 4.2s 匀速平稳巡航；全屏至多 1 处、严禁霓虹彩虹粗边，并在 prefers-reduced-motion 下停止旋转。
```
