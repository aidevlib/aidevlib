# 主题扩散切换 (Circular Theme Switch)

- Slug: `theme-reveal`
- 交互分类: 原位形变
- 时长档位: 300ms (--duration-page)
- 缓动 / 物理参数: `cubic-bezier(0.4, 0, 0.2, 1)`
- 驱动属性: `clip-path (::view-transition-new(root))`
- 典型槽位: 全局顶栏明暗主题切换按钮 / 偏好设置主题开关
- 官网在线体验: https://aidevlib.com/motion/theme-reveal

## 场景概述
基于 View Transitions API，新主题以点击坐标为圆心平滑扩散覆盖全屏，零闪烁过渡。

## 适用与禁用边界
- **适用场景**: 全局浅色与深色主题切换、阅读器/画布大面积主题皮肤切换；仅在明暗状态实际发生变化时触发。
- **避免使用**: 局部单个组件变色、高频切换的微交互控件，或用户已开启 prefers-reduced-motion 减弱动效时。
- **可打断与降级规则**: 浏览器不支持 View Transitions、页面处于后台或开启减弱动效时自动降级为同步瞬切，绝不阻塞主题生效。

## 正反实践
- **推荐做法**: 按 W3C 百分比单位算出点击圆心 (x%, y%) 与最远角半径 r%，免疫 Retina 2x 像素偏移，冻结子树过渡并仅动画新快照圆形裁剪。
- **反例避坑**: 给全页所有元素加 transition: background-color，或开启 disableTransitionOnChange 注入样式重排导致掉帧撕裂，或用 px 单位在 Retina 屏出现 0.5x 圆心偏移。

## 核心代码参考
```tsx
// 1. CSS：切换期间冻结子元素过渡、关闭默认根淡入淡出并锁定新旧快照层级
// :root.dx-theme-reveal *, :root.dx-theme-reveal *::before, :root.dx-theme-reveal *::after { transition: none !important; }
// :root.dx-theme-reveal::view-transition-old(root),
// :root.dx-theme-reveal::view-transition-new(root) { animation: none; mix-blend-mode: normal; }
// :root.dx-theme-reveal::view-transition-old(root) { z-index: 1; }
// :root.dx-theme-reveal::view-transition-new(root) { z-index: 9999; }
// 2. JS：使用 W3C 百分比圆心与半径（免疫 Chromium Retina 2x px 0.5x 偏移）
const root = document.documentElement
const w = window.innerWidth
const h = window.innerHeight
const radiusPx = Math.hypot(Math.max(x, w - x), Math.max(y, h - y))
const ref = Math.hypot(w, h) / Math.SQRT2
const xPct = ((x / w) * 100).toFixed(3)
const yPct = ((y / h) * 100).toFixed(3)
const rPct = ((radiusPx / ref) * 100 + 0.5).toFixed(3)
root.classList.add('dx-theme-reveal')
const transition = document.startViewTransition(() => flushSync(apply))
void transition.ready.then(() => {
  root.animate(
    { clipPath: [`circle(0% at ${xPct}% ${yPct}%)`, `circle(${rPct}% at ${xPct}% ${yPct}%)`] },
    { duration: 300, easing: 'cubic-bezier(0.4, 0, 0.2, 1)', fill: 'both', pseudoElement: '::view-transition-new(root)' },
  )
})
void transition.finished.finally(() => root.classList.remove('dx-theme-reveal'))
```

## 可直接复制给 AI 的动效提示词
```text
为全局明暗主题切换实现基于 View Transitions API 的圆形扩散切换动效：捕获点击事件坐标，键盘触发时回退到按钮中心或视口中心；仅当明暗状态实际变化时执行；必须使用 W3C 百分比单位计算 circle(0% at x% y%) 到 circle(r% at x% y%)（其中参考长度 ref = Math.hypot(w, h) / Math.SQRT2，rPct = (Math.hypot(Math.max(x, w - x), Math.max(y, h - y)) / ref) * 100 + 0.5），避免 Chromium Retina 2x 下 px 单位 clip-path 偏移 0.5x 与四角突跳；在 next-themes 中关闭 disableTransitionOnChange 避免切换中途注入 <style> 触发强制回流卡顿，改用 :root.dx-theme-reveal * { transition: none !important; } 冻结子元素过渡，并锁定 ::view-transition-old(root) z-index: 1、::view-transition-new(root) z-index: 9999、animation: none、mix-blend-mode: normal；在 document.startViewTransition(() => flushSync(apply)) 中同步切换 html.dark 类名与 colorScheme，在 transition.ready 中对 ::view-transition-new(root) 执行 300ms cubic-bezier(0.4, 0, 0.2, 1) 且 fill: "both" 的 WAAPI clipPath 动画，并用单调递增 token 防止连点提前移除 dx-theme-reveal；在不支持 View Transitions、document.hidden 或 prefers-reduced-motion: reduce 时同步瞬切。
```
