# 卡片原位展开 (In-Place Morph)

- Slug: `in-place-expand`
- 交互分类: 原位形变
- 时长档位: Layout Spring (stiffness 380 / damping 32)
- 缓动 / 物理参数: `MOTION_SPRINGS.layout + shared layoutId`
- 驱动属性: `transform (FLIP layoutId), border-radius, opacity`
- 典型槽位: 新建任务胶囊 / 列表详情卡片
- 官网在线体验: https://aidevlib.dev/motion/in-place-expand

## 场景概述
按钮或摘要卡片就地生长为详情编辑面板，保留完整空间连续性。

## 适用与禁用边界
- **适用场景**: 新建快捷胶囊展开为表单、看板卡片就地放大预览、媒体缩略图原位展开详情，消除跳转割裂感。
- **避免使用**: 完全无关的跨路由页面跳转，或包含多标签重型后台配置（应直接路由切换或用独立抽屉）。
- **可打断与降级规则**: 共享 layoutId 容器与标题在展开/收起任意帧点击即可无缝折返原位，内容区仅淡入不拉伸变形。

## 正反实践
- **推荐做法**: 触发元素本身通过共享 layoutId 平滑生长为详情容器，内部文案加 layout="position" 防止形变发虚。
- **反例避坑**: 点击卡片后直接从屏幕正中央突兀弹出一个毫无空间关联的独立弹窗，切断视觉因果。

## 核心代码参考
```tsx
<motion.div layoutId="card-shell" transition={MOTION_SPRINGS.layout} className="rounded-xl bg-surface">
  <motion.div layout="position">{title}</motion.div>
  {expanded && <motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }}>{detail}</motion.div>}
</motion.div>
```

## 可直接复制给 AI 的动效提示词
```text
为卡片或快捷胶囊实现原位展开（Shared Element Morph）：使用 Framer Motion 的 layoutId 关联收起态触发器与展开态面板，弹簧参数设为 stiffness 380, damping 32, mass 0.9；标题等静态文本加 layout="position" 防止缩放拉伸，扩展详情内容延迟淡入，点击关闭按钮或遮罩平滑缩回原位。
```
