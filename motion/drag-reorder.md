# 拖拽排序与吸附 (Drag Reorder)

- Slug: `drag-reorder`
- 交互分类: 列表与滚动
- 时长档位: Layout Spring (stiffness 380 / damping 32)
- 缓动 / 物理参数: `Reorder.Group + whileDrag 轻微抬升`
- 驱动属性: `transform (translateY, scale 1.02), box-shadow`
- 典型槽位: 表单字段列表 / 看板任务列
- 官网在线体验: https://aidevlib.com/motion/drag-reorder

## 场景概述
表单字段、审批步骤或优先级条目直接拖起调序，邻居顺滑让位吸附。

## 适用与禁用边界
- **适用场景**: 表单字段排序、导航菜单自定义、看板优先级微调、多步骤流水线节点次序调整。
- **避免使用**: 超过 100 条数据的分页大表（应通过序号输入或置顶操作，避免长距离滚动拖拽）。
- **可打断与降级规则**: 拖动跨越中线时相邻条目立即按物理弹簧平滑让位，松手瞬间以当前速度精准吸附落槽。

## 正反实践
- **推荐做法**: 拖起时提供 1.02 微幅抬升与轻盈投影交代层级，邻居实时 FLIP 补位，落槽清脆跟手。
- **反例避坑**: 只能反复点击上移/下移箭头按钮并让整行生硬瞬移，用户完全看不清条目换到了哪一行。

## 核心代码参考
```tsx
<Reorder.Group axis="y" values={items} onReorder={setItems}>
  {items.map((item) => (
    <Reorder.Item key={item.id} value={item} whileDrag={{ scale: 1.02, boxShadow: 'var(--shadow-stage)' }}>
      {item.label}
    </Reorder.Item>
  ))}
</Reorder.Group>
```

## 可直接复制给 AI 的动效提示词
```text
为可排序列表实现直接拖拽重排（Drag Reorder）：使用 Motion 的 Reorder.Group（axis="y"）与 Reorder.Item，提供清晰抓手图标，拖动期间应用 whileDrag scale 1.02 与抬升阴影，邻居条目以高阻尼 layout 弹簧自动让位，落位吸附无闪烁。
```
