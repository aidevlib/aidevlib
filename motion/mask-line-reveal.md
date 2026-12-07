# 文字逐行浮现 (Mask & Blur Reveal)

- Slug: `mask-line-reveal`
- 交互分类: 文字与光影
- 时长档位: 420ms + 45ms 行间错峰
- 缓动 / 物理参数: `cubic-bezier(0.22, 1, 0.36, 1)`
- 驱动属性: `transform (translateY), opacity, filter (blur 6px -> 0)`
- 典型槽位: 官网发布页主标题 / 宣言剧场大字入场
- 官网在线体验: https://aidevlib.com/motion/mask-line-reveal

## 场景概述
每行标题包裹在基线裁切遮罩内，以 45ms 错峰从下方升起并褪去 6px 轻柔失焦。

## 适用与禁用边界
- **适用场景**: 产品官网 Hero 雕塑感标题、章节大标题、品牌发布宣言首屏入场，建立克制的编辑排版呼吸感。
- **避免使用**: 正文长段落、频繁刷新的后台仪表盘指标或超过 4 行的说明文本（逐行动画会延误阅读）。
- **可打断与降级规则**: 仅在首屏挂载或首次进入视口播放一次（viewport once: true），支持手动重播；减弱动效下直接静止全显零模糊。

## 正反实践
- **推荐做法**: 每行外层 overflow-hidden 锁住基线，内层 y: 100% -> 0 与 blur(6px -> 0) 在 420ms 内利落收敛，错峰 45ms。
- **反例避坑**: 整段文字从 80px 高空缓慢砸落并带夸张回弹，拖慢首屏可读时间超过 1 秒。

## 核心代码参考
```tsx
{lines.map((line, i) => (
  <span key={line} className="block overflow-hidden">
    <motion.span
      className="block"
      initial={{ y: '100%', opacity: 0, filter: 'blur(6px)' }}
      animate={{ y: '0%', opacity: 1, filter: 'blur(0px)' }}
      transition={{ duration: 0.42, delay: i * 0.045, ease: MOTION_EASES.standard }}
    >{line}</motion.span>
  </span>
))}
```

## 可直接复制给 AI 的动效提示词
```text
实现文字逐行浮现（Mask & Blur Reveal）：将 2–3 行主标题逐行包裹在 overflow-hidden 基线遮罩中，内部文字从 y: 100%、opacity: 0、filter: blur(6px) 过渡到 0% / 1 / blur(0px)，单行 420ms、行间错峰 45ms、缓动 cubic-bezier(0.22, 1, 0.36, 1)，仅播放一次不循环，严禁 transition-all，并在 prefers-reduced-motion 下零延迟直接全显。
```
