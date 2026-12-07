---
name: ux-motion-calibration
description: 校准界面微交互、浮层与列表动效的时长、缓动曲线与可打断性能。
---

# 动效校准守则

- 微交互（按压/勾选/变色）：120ms，cubic-bezier(0.2, 0, 0, 1)，按钮加 active:scale-[0.98]。
- 浮层与抽屉（Sheet/Dialog/Accordion）：220ms，入场 cubic-bezier(0.22, 1, 0.36, 1)，退场 (0.4, 0, 1, 1)。
- 原地展开使用 CSS Grid grid-template-rows: 0fr -> 1fr，禁止写死超大 max-height。
- 列表增删重排使用 layout 弹簧（stiffness 380, damping 32），所有数字计数开启 tabular-nums。
- 上线前全局检索 transition-all / transition: all 确保清零。
