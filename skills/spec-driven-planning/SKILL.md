---
name: spec-driven-planning
description: 通过规范先行、任务拆解与验收闭环稳定驱动 AI 完成复杂工程交付。
---

# Spec 驱动研发四步法

1. 固化约束：在动手编码前写清视觉令牌、模块边界、数据契约与禁止清单。
2. 分阶段切分：按底座 -> 核心实验室 -> 原型与引擎集成 -> 视觉精修分步验收，避免一步到位失控。
3. 资产复用：已独立发包的引擎与组件库（如 @daxiangme/form-react、@aidevlib Registry）保持边界隔离，以消费方方式集成。
4. 实机闭环：执行 typecheck + build，并在真实桌面与 390px 移动视口截图审查修复。
