# 锚点气泡弹出 (Anchored Popover)

- Slug: `anchored-popover`
- 交互分类: 原位形变
- 时长档位: 180ms (入场 180ms / 退场 130ms)
- 缓动 / 物理参数: `transform-origin 贴锚点 + cubic-bezier(0.22, 1, 0.36, 1)`
- 驱动属性: `transform (scale 0.94 -> 1, translateY -4px -> 0), opacity`
- 典型槽位: 表头筛选器 / 更多操作下拉菜单
- 官网在线体验: https://aidevlib.dev/motion/anchored-popover

## 场景概述
下拉菜单与操作气泡紧贴触发按钮边角生长，一眼看清归属关系。

## 适用与禁用边界
- **适用场景**: 筛选器面板、更多操作菜单、日期/成员选择气泡，需要明确交代浮层从哪个触发器长出。
- **避免使用**: 需要用户全局停下手头工作的高危确认或复杂多步向导（改用居中 Modal 或右侧 Sheet）。
- **可打断与降级规则**: 点击外部或连点触发按钮立即平滑反向收口，不设状态锁，键盘 ESC 零延迟关闭。

## 正反实践
- **推荐做法**: 锁定 transform-origin 到触发按钮贴合边角，仅做 0.94 到 1.0 轻盈展开，收放干脆利落。
- **反例避坑**: 菜单从中心原点配合 0.65 大幅缩放弹出，且与触发按钮间留出突兀空隙，像悬浮异物。

## 核心代码参考
```tsx
<motion.div
  style={{ transformOrigin: 'top right' }}
  initial={{ opacity: 0, scale: 0.94, y: -4 }}
  animate={{ opacity: 1, scale: 1, y: 0, transition: { duration: 0.18, ease: [0.22, 1, 0.36, 1] } }}
  exit={{ opacity: 0, scale: 0.95, y: -3, transition: { duration: 0.13, ease: [0.4, 0, 1, 1] } }}
/>
```

## 可直接复制给 AI 的动效提示词
```text
下拉菜单与锚点气泡必须将 transform-origin 锁定在贴近触发按钮的一角（如 top right / top left），入场 180ms 采用 scale(0.94 -> 1)、translateY(-4px -> 0) 与 opacity 淡入（ease [0.22, 1, 0.36, 1]），退场 130ms 干脆收起，严禁居中原点大幅弹跳。
```
