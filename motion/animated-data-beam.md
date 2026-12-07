# 节点连线光束 (Animated Data Beam)

- Slug: `animated-data-beam`
- 交互分类: 文字与光影
- 时长档位: 1.8s 匀速脉动
- 缓动 / 物理参数: `linear (stroke-dashoffset 120 -> 0)`
- 驱动属性: `stroke-dashoffset, opacity`
- 典型槽位: 系统架构流向图 / 表单 × 流程 × Agent 链路图
- 官网在线体验: https://aidevlib.com/motion/animated-data-beam

## 场景概述
节点之间以克制的 SVG 贝塞尔导轨相连，细银光脉冲沿路径平稳流动交代数据流向。

## 适用与禁用边界
- **适用场景**: 系统架构流向图（dx-form 表单联动 -> 原型工作台 -> AI Agent）、状态流转链路、多服务集成拓扑展示。
- **避免使用**: 超过 20 条交叉连线的复杂密集拓扑图（过多同步光束会制造视觉噪声，应改为悬停高亮单条链路）。
- **可打断与降级规则**: 支持一键切换正向/反向回传流向或暂停；减弱动效下隐藏脉冲动画，仅保留清晰的静态导轨与方向箭头。

## 正反实践
- **推荐做法**: 底层用极淡静态贝塞尔细线锚定结构，上层用 stroke-dasharray: 28 92 的银白光束以 1.8s 匀速单向流动。
- **反例避坑**: 让所有虚线以不同杂乱频率剧烈频闪或使用刺眼荧光色，喧宾夺主掩盖节点含义。

## 核心代码参考
```tsx
<svg viewBox="0 0 280 80" fill="none">
  <path d="M24 40 C90 40, 110 20, 140 20" stroke="rgba(255,255,255,0.14)" strokeWidth="1.5" />
  <path d="M24 40 C90 40, 110 20, 140 20" stroke="#f5f5f7" strokeWidth="1.75" className="dx-data-beam" />
</svg>
```

## 可直接复制给 AI 的动效提示词
```text
实现节点连线光束（Animated Data Beam）：用 SVG 贝塞尔路径连接业务节点，底层绘制低对比静态 1.5px 轨道线，上层叠放单色银白（暗底）或石墨黑（浅底）光束路径，配合 stroke-dasharray: 28 92 与 stroke-dashoffset: 120 -> 0 以 1.8s linear 无缝循环流动，支持方向反转；严禁杂乱频闪霓虹色，并在 prefers-reduced-motion 下停止流动保持静态导轨。
```
