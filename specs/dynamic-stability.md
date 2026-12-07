# 动态内容区防抖动与异步反馈分层

- ID: `dynamic-stability`
- 简称: 动态防抖动
- 官网对照页: https://aidevlib.com/specs#dynamic-stability

## 规范摘要
防抖动的根基是容器定高而非硬留跨分类旧数据：命中缓存或 <150ms 零延迟瞬切，同构筛选保留旧行配顶部 1.5px 流动细线，异构分类冷加载超 150ms 原地展示等高骨架行。

## 正反方案对比
- **遵循规范**: 容器定高（0px 位移）+ 150ms 防闪阈值 + 缓存 0ms 瞬切；同构筛选用 keepPreviousData + 顶部 1.5px 流动细线 + opacity-65，异构冷加载改用 1:1 等高骨架行。
- **常见反例**: 不设固定高度，切一下清空列表塌陷成居中转圈 Spinner 导致弹窗剧烈跳动；或跨异构分类硬挂旧数据近半秒且无进度反馈，造成标题与内容错位。
- **工程原因**: 居中弹窗一旦高度反复收缩膨胀，用户视线与鼠标落点会瞬间丢失；但若一刀切用 keepPreviousData 把 A 分类旧数据挂在 B 分类下且不给进度信号，又会制造“点完没反应/内容错位”的割裂感。按缓存、同构与异构分层响应才能同时拿到“零跳动”与“即时因果感”。

## 量化指标影响
| 维度 | 遵循规范 | 常见反例 |
| --- | --- | --- |
| 信息密度 | 0px 高度位移 | 110px+ 剧烈跳动 |
| 视觉噪声 | 缓存 0ms 瞬切 / 1.5px 细线 | 清空塌陷或旧数据错挂 |
| 认知负荷 | 低（即时因果不错位） | 极高（视线闪断/滞后感） |
| AI 生成稳定性 | 97% 分层响应稳健 | 44% 必现闪烁或错位 |

## AI 约束提示词
```text
将「定高防抖动」与「保留旧数据」解耦：含异步切换的弹窗/面板必须固定高度（h-*）内部滚动；命中缓存或 <150ms 请求 0ms 瞬切不闪加载态；同构翻页/排序/筛选使用 keepPreviousData + 顶部 1.5px 流动进度细线 + opacity-65 + 就地「筛选中…」提示；跨异构分类冷加载超 150ms 展示与真实行高 1:1 对齐的等高骨架行并在数据到达后 140ms 微淡入；连续点击通过请求序号或 AbortController 丢弃过期响应。
```

## 异步响应四层策略矩阵（按耗时与数据同构性分层）
| 响应场景与耗时 | 推荐策略 | 容器与占位行为 | 体感目标与避坑 |
| --- | --- | --- | --- |
| 0 ~ 150ms / 命中缓存 | 0ms 瞬切 | 定高直出 | 直接渲染目标数据，不闪骨架屏、不降透明度、不拉进度条，后台静默 revalidate 刷新即可 |
| 同构筛选/翻页 (150~600ms) | keepPreviousData | 1.5px 细线 + 65% | 同一列表改筛选条件、排序或翻页时保留上一份行数据并降至 opacity-65，同步开启顶部 1.5px 流动细线与右上角「筛选中…」就地提示 |
| 跨异构分类冷加载 (>150ms) | 1:1 等高骨架行 | 150ms 后显现 | 切 Tab 立即激活标签并启动 1.5px 顶部细线；若超过 150ms 仍未返回，在定高容器内切换为与真实行高严格一致的等高骨架行，数据到达 140ms 微淡入，绝不把 A 分类旧数据久挂 B 分类下 |
| 连续快速点击竞态 | AbortController | 仅认最新序号 | 每次切换递增单调请求序号或中止旧请求，严禁先触发的慢响应晚到后反向覆盖用户最新选中的 Tab |

### 关键视口与边界说明
- 定高解耦原则：防抖动的本质是容器使用固定高度（如 h-[220px] 或 DialogContent height="fixed"）并在内部滚动，禁止只写 max-h-* 让容器随条数或加载态自由伸缩。
- 150ms 防闪阈值：首次冷加载先等待 150ms 再渲染骨架行，避免快接口刚闪出骨架 20ms 就切回真实列表造成视觉闪频；顶部 1.5px 流动细线可立即亮起给出点击确认。
- 无障碍与暗色兼容：顶部 1.5px 进度细线使用纯合成层 transform（.dx-indeterminate-bar），开启 prefers-reduced-motion: reduce 时自动静止为半透明细线不闪烁。

### 分层异步切换参考实现（定高 + 150ms 防闪 + 1.5px 细线 + 竞态保护）
```tsx
// 1. 同一列表筛选（同构）：keepPreviousData + 顶部 1.5px 细线 + opacity-65
const { data, isPlaceholderData, isFetching } = useQuery({
  queryKey: ['approvals', filter],
  queryFn: ({ signal }) => fetchApprovals(filter, { signal }),
  placeholderData: keepPreviousData,
})

// 2. 跨异构分类 Tab（冷加载 >150ms 切等高骨架，命中缓存 0ms 瞬切）
const [showSkeleton, setShowSkeleton] = useState(false)
useEffect(() => {
  if (!isPending || hasCachedData) {
    setShowSkeleton(false)
    return
  }
  const t = window.setTimeout(() => setShowSkeleton(true), 150)
  return () => window.clearTimeout(t)
}, [isPending, hasCachedData, activeTab])

// 3. 定高容器 + 顶部 1.5px GPU 流动细线（Header 底部贴缝）
<div className="relative h-[220px] overflow-y-auto">
  {isFetching && (
    <div className="pointer-events-none absolute inset-x-0 top-0 h-[1.5px] overflow-hidden bg-foreground/10">
      <div className="dx-indeterminate-bar h-full w-1/2 rounded-full bg-foreground/80" />
    </div>
  )}
  {showSkeleton ? <MatchedHeightSkeletonRows count={3} /> : <ResultList data={data} />}
</div>
```

### 核心 CSS 细节
- **1. 固定高度 h-* 与内部滚动彻底锁死外框坐标**: 无论当前展示 2 条、4 条还是 3 行骨架，列表区高度始终锁死（如 h-[220px]），底部操作栏 Y 坐标位移恒为 0px，视线和鼠标落点绝不丢失。
- **2. 顶部 1.5px GPU 流动进度细线即时响应点击**: 仅动画 transform: translateX(...) scaleX(...)（.dx-indeterminate-bar），贴在 Header 底部分隔线上，0ms 给出“系统已收到切换指令”的精密仪器反馈，不占额外高度。
- **3. 1:1 等高骨架行与真实行高度严格对齐**: 异构冷加载超过 150ms 时，骨架行采用与真实行完全一致的容器内边距（px-4 py-3）与两行文本高度（h-[65px]），配合温和底色块，替换真实数据时几乎零视觉跳跃。
- **4. 数据落位 140ms 微淡入，拒绝生硬硬切**: 冷加载结果到达时只做 140ms opacity 0 -> 1 轻柔淡入（不做垂直位移），缓存命中则直接 0ms 呈现，让“再次点回”像本地原生应用一样干脆。
- **5. 严格遵守 prefers-reduced-motion 降级**: 系统开启减弱动效时，.dx-indeterminate-bar 停止横向流动改为静态淡细线，140ms 淡入收敛至 0.001s，既不致晕又保持清晰状态可见。

### 工程护栏
- **零位移验收红线（bottomBarYDelta === 0px）**: 在任意 Tab 切换、筛选加载与冷加载骨架阶段，弹窗底部操作栏的 getBoundingClientRect().top 必须全程保持 0px 位移，严禁使用仅 max-h-* 的弹性高度。
- **缓存 0ms 瞬切与 150ms 防闪阈值验收**: 已访问过的分类再次切换时不得出现骨架屏、降透明度或延迟；未缓存快接口（<150ms）也不得闪现骨架屏。
- **严禁跨异构分类久挂旧数据无提示**: 切向异构新 Tab 后若等待超 150ms，必须切换为等高骨架行并配合顶部 1.5px 细线，禁止把旧分类列表留在新分类标题下方近半秒且无任何进度信号。
- **连续点击竞态安全（AbortController / 单调序号）**: 100ms 内连续点击 A -> B -> C 时，旧请求必须被中止或按序号丢弃，最终展示的数据必须与当前激活 Tab 100% 一致。

## 完整工程落地指令模板
```markdown
【AIDevLib 动态内容区防抖动与异步反馈分层工程指令】
请针对「{{TARGET}}」升级异步切换与列表加载交互：将「容器定高防抖动」与「是否保留旧数据」彻底解耦，按响应耗时与数据同构性落实四层异步反馈标准，既杜绝弹窗高度跳动，也消除跨分类旧数据滞留错位与“点完没反应”的迟滞感。

### 一、容器定高基线（所有异步切换区必选）
- 含异步列表、Tab 切换或筛选结果的弹窗/面板必须设置固定高度（如 DialogContent height="fixed" 或列表区 h-[220px] / h-[min(70vh,520px)]）并在内部滚动，严禁仅设 max-h-* 导致加载或切换条数时外框上下跳动。
- 顶部进度反馈采用贴合 Header 底线的 1.5px 纯合成层流动细线（仅动画 transform: translateX + scaleX，兼容 prefers-reduced-motion: reduce），绝不挤占正文高度，也绝不把列表清空换成居中转圈 Spinner。

### 二、四层异步反馈策略（按缓存、同构与异构分层）
1. 命中缓存或 < 150ms 快响应：直接 0ms 瞬切目标内容，不闪骨架屏、不降透明度、不闪进度条（如需更新可在后台静默 revalidate）。
2. 同构数据翻页 / 排序 / 筛选（150ms ~ 600ms，如同一审批列表切「全部 / 待我审批 / 已通过」）：使用 keepPreviousData 保留上一份行数据并将列表微降至 opacity-65，同时立即启动顶部 1.5px 流动细线并在右上角展示「筛选中…」就地状态提示。
3. 跨异构分类首次冷加载（> 150ms，如从「表单模板」切到「流程模板」）：点击瞬间立即切换激活 Tab 并亮起顶部 1.5px 流动细线；延迟 150ms 防闪阈值后，在定高容器内原地展示与真实行高 1:1 对齐的同结构等高骨架行（严禁把旧分类内容长时间滞留在新分类标题下），数据到达后以 140ms 微淡入落位并写入缓存供下次 0ms 瞬切。
4. 连续快速点击竞态治理：所有异步切换必须绑定 AbortController 或单调递增请求序号，丢弃过期慢响应，严禁旧响应覆盖最新选中的 Tab。

### 三、实机验收红线
- 任意切换与加载期间，底部操作栏 Y 坐标位移严格为 0px。
- 切回已缓存 Tab 必须 0ms 瞬切零闪烁；100ms 内连续快切多个 Tab 最终视图必须严格匹配最后一次点击。
- 严禁使用 transition-all；完整兼容浅色/深色主题与 prefers-reduced-motion: reduce。
```
