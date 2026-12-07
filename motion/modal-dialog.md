# 弹窗克制入场 (Spotlight Dialog)

- Slug: `modal-dialog`
- 交互分类: 浮层与手势
- 时长档位: 220ms (--duration-surface)
- 缓动 / 物理参数: `cubic-bezier(0.22, 1, 0.36, 1)`
- 驱动属性: `transform (scale 0.96 -> 1), opacity`
- 典型槽位: 全局 ⌘K 命令面板 / 确认弹窗
- 官网在线体验: https://aidevlib.dev/motion/modal-dialog

## 场景概述
⌘K 命令面板与聚焦确认框，0.96 至 1.0 轻盈入场且键盘零延迟响应。

## 适用与禁用边界
- **适用场景**: 聚焦型新建表单、高危操作确认、全局 ⌘K 命令检索。
- **避免使用**: 行内轻量编辑或简单筛选，避免频繁用模态遮罩打断心流。
- **可打断与降级规则**: 由状态机驱动反向关闭，不依赖 setTimeout，键盘 ESC 零延迟退出。

## 正反实践
- **推荐做法**: 从 0.96 轻柔放大到 1 配合透明度渐显，稳重聚焦且不遮挡阅读起点。
- **反例避坑**: 从 scale(0.55) 剧烈弹入或从屏幕底部长距离飞入，造成强烈视觉疲劳。

## 核心代码参考
```tsx
initial={{ opacity: 0, scale: 0.96, y: 6 }}
animate={{ opacity: 1, scale: 1, y: 0 }}
exit={{ opacity: 0, scale: 0.97, y: 4 }}
transition={{ duration: 0.22, ease: [0.22, 1, 0.36, 1] }}
```

## 可直接复制给 AI 的动效提示词
```text
模态弹窗与命令面板使用 scale(0.96 -> 1) 叠加 opacity 淡入（220ms，ease-out），容器定高内部滚动，支持 ESC 立即退出，禁止夸张缩放弹跳与原生 window.prompt。
```
