# 按钮按压与状态形变 (Tactile Morph)

- Slug: `press-feedback`
- 交互分类: 微交互反馈
- 时长档位: 120ms (--duration-micro)
- 缓动 / 物理参数: `cubic-bezier(0.2, 0, 0, 1)`
- 驱动属性: `transform, background-color, opacity`
- 典型槽位: 发布变更按钮 / 令牌同步开关
- 官网在线体验: https://aidevlib.dev/motion/press-feedback

## 场景概述
高频点击操作与异步发布按钮，即时按压缩放配合无抖动状态切换。

## 适用与禁用边界
- **适用场景**: 高频点击操作（提交、发布、勾选、开关切换），需要即时的物理确认感与清晰状态闭环。
- **避免使用**: 禁用态按钮、大面积静态展示区，禁止添加反复呼吸或自动弹跳循环。
- **可打断与降级规则**: 纯合成层瞬时响应，1 秒连点 5 次不卡顿、不产生动画队列堆积，旧定时器自动清理。

## 正反实践
- **推荐做法**: 按下即刻缩放至 0.97，按钮宽度锁定防抖，状态文字 120ms 轻盈切换并零过冲回弹。
- **反例避坑**: 使用 transition-all 或 500ms 拖泥带水动画，或连点加硬锁吞掉用户操作。

## 核心代码参考
```tsx
className="transition-[background-color,color,transform,opacity] duration-[var(--duration-micro)] ease-[var(--ease-micro)] active:scale-[0.97]"
```

## 可直接复制给 AI 的动效提示词
```text
按钮与微状态控件使用 120ms 过渡，仅显式过渡 background-color、color、opacity 与 transform，按下提供 active:scale-[0.97] 轻按压反馈；提交状态切换固定 min-width 防抖动，严禁 transition-all 与多余回弹。
```
