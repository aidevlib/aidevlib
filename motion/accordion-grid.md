# 折叠面板平滑展开 (Grid 0fr -> 1fr)

- Slug: `accordion-grid`
- 交互分类: 原位形变
- 时长档位: 220ms (--duration-surface)
- 缓动 / 物理参数: `cubic-bezier(0.22, 1, 0.36, 1)`
- 驱动属性: `grid-template-rows (0fr -> 1fr), opacity`
- 典型槽位: 节点高级参数折叠分组 / FAQ 条目
- 官网在线体验: https://aidevlib.dev/motion/accordion-grid

## 场景概述
FAQ 与节点高级参数区，按内容真实高度插值，彻底消除 max-height 死区。

## 适用与禁用边界
- **适用场景**: FAQ、高级参数折叠区、流程节点配置分组的原地展开与收起。
- **避免使用**: 超长独立文档或复杂多步编辑（改用右侧 Sheet 抽屉以免撑爆页面滚动）。
- **可打断与降级规则**: 纯 CSS Grid 轨道插值，连点展开/收起自然反向，无延迟死区。

## 正反实践
- **推荐做法**: 使用 grid-template-rows: 0fr -> 1fr 精确贴合内容真实高度，展开收起完全跟手。
- **反例避坑**: 写死 max-height: 0 -> 1000px，导致收起前半段毫无变化（死区延迟）且节奏失真。

## 核心代码参考
```tsx
className="grid transition-[grid-template-rows,opacity] duration-[220ms] ease-[var(--ease-standard)]"
style={{ gridTemplateRows: open ? '1fr' : '0fr', opacity: open ? 1 : 0 }}
```

## 可直接复制给 AI 的动效提示词
```text
折叠展开区使用 CSS Grid grid-template-rows 从 0fr 到 1fr（220ms，标准缓出曲线）驱动真实高度过渡，子容器配 overflow-hidden，禁止写死超大 max-height 产生收起延迟。
```
