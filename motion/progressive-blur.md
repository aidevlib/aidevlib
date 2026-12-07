# 渐进模糊滚动边缘 (Progressive Blur)

- Slug: `progressive-blur`
- 交互分类: 列表与滚动
- 时长档位: 220ms 边缘透明度响应
- 缓动 / 物理参数: `cubic-bezier(0.22, 1, 0.36, 1)`
- 驱动属性: `backdrop-filter, mask-image, opacity`
- 典型槽位: 对话流/长列表上下边缘渐隐羽化层
- 官网在线体验: https://aidevlib.com/motion/progressive-blur

## 场景概述
用多层递增 backdrop-filter 与 mask-image 在滚动区上下边缘营造自然光学渐隐。

## 适用与禁用边界
- **适用场景**: 悬浮顶栏下方的内容区、高质感对话消息流、长卡片画廊滚动窗口，替代生硬的 1px 刀切截断。
- **避免使用**: 需要逐行对齐表头的密集财务报表（表头已明确分隔，边缘模糊会遮挡首行可读性）。
- **可打断与降级规则**: 滚动到顶部时自动隐去上边缘羽化层、滚到底部时隐去下边缘羽化层，且全层 pointer-events-none 绝不阻塞点击与滚轮。

## 正反实践
- **推荐做法**: 叠合 3 层递增 blur（1px / 3px / 6px）配平滑线性 mask-image，仅在内容真正溢出对应边缘时淡入显示。
- **反例避坑**: 用生硬无过渡的硬边截断，或覆盖一层不透明实色渐变把未滚出文字糊成一片灰块。

## 核心代码参考
```tsx
<div className="pointer-events-none absolute inset-x-0 bottom-0 h-12"
  style={{
    backdropFilter: 'blur(6px)',
    maskImage: 'linear-gradient(to bottom, transparent, black 85%)',
  }}
/>
```

## 可直接复制给 AI 的动效提示词
```text
实现渐进模糊滚动边缘（Progressive Blur）：在滚动容器上下边缘叠加 3 层 pointer-events-none 递增模糊层（blur 1px / 3px / 6px）与线性 mask-image 渐隐羽化，并随 scrollTop 动态切换上下边缘可见度（顶部为 0 时隐藏上羽化，触底隐藏下羽化），绝不遮挡文字与点击事件，严禁 transition-all，并兼容浅色与深色主题。
```
