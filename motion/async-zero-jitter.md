# 异步切换零抖动 (Zero-Jitter Async)

- Slug: `async-zero-jitter`
- 交互分类: 列表与滚动
- 时长档位: 0ms 缓存瞬切 / 150ms 防闪阈值 / 140ms 微淡入
- 缓动 / 物理参数: `cubic-bezier(0.4, 0, 0.2, 1)`
- 驱动属性: `transform (1.5px 细线), opacity (容器定高、尺寸零变化)`
- 典型槽位: 分类切换弹窗与异步文件列表
- 官网在线体验: https://aidevlib.com/motion/async-zero-jitter

## 场景概述
容器定高锁死坐标，按缓存 0ms 瞬切、同构筛选 1.5px 流动细线与异构 150ms 等高骨架分层响应。

## 适用与禁用边界
- **适用场景**: 按目录、分类 Tab、页码或筛选条件动态拉取数据的弹窗、侧边列表与详情面板。
- **避免使用**: 全页路由级跳转或无需保位的一次性全屏初始化加载。
- **可打断与降级规则**: 连续快切通过请求序号或 AbortController 丢弃过期响应，界面外框与底部操作栏全程 0px 位移。

## 正反实践
- **推荐做法**: 定高容器锁死高度；命中缓存 0ms 瞬切，同构筛选保留旧行 + 顶部 1.5px 细线 + opacity-65，异构冷加载超 150ms 展示等高骨架行并 140ms 微淡入。
- **反例避坑**: 不设定高且切一下就清空旧列表换成居中转圈 Spinner，或跨异构分类硬挂旧数据近半秒无进度提示。

## 核心代码参考
```tsx
// 1. 同一列表筛选（同构）：keepPreviousData + 顶部 1.5px 细线 + opacity-65
const { data, isPlaceholderData, isFetching } = useQuery({
  queryKey: ['items', filter],
  queryFn: ({ signal }) => fetchItems(filter, { signal }),
  placeholderData: keepPreviousData,
})
// 2. 跨异构分类 Tab：命中缓存 0ms 瞬切；冷加载超 150ms 展示 1:1 等高骨架行
// <div className="relative h-[220px] overflow-y-auto">
//   {isFetching && <div className="dx-indeterminate-bar h-[1.5px] bg-foreground/80" />}
//   {showSkeleton ? <MatchedHeightSkeletonRows /> : <List data={data} />}
// </div>
```

## 可直接复制给 AI 的动效提示词
```text
动态切换与筛选列表必须采用定高容器内部滚动（0px 位移）并按四层响应策略实现：命中缓存或 <150ms 响应 0ms 瞬切不闪加载态；同构翻页/筛选使用 keepPreviousData 保留旧行并配顶部 1.5px 流动进度细线与 opacity-65；跨异构分类首次冷加载超过 150ms 防闪阈值后原地切换为 1:1 等高骨架行并在数据到达后 140ms 微淡入；通过 AbortController 或请求序号丢弃过期慢响应，严禁清空列表塌陷为居中 Spinner。
```
