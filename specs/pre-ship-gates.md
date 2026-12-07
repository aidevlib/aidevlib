# 出码前 16 项前端工程检查门

1. DOM 中任意卡片的祖先里不存在第二个卡片（嵌套深度 = 1），Dialog 与 Sheet 内无嵌套卡片
2. 单屏主卡片数量不超过 6 个，拒绝一排等宽卡片墙
3. 每个容器都能通过「删容器测试」（删掉外框若不丢信息则直接删除）
4. 分组仅用间距阶梯、字阶、1px 分隔线、无框无圆角整区淡底色四种方式
5. 互斥选项组统一使用 Tabs / 分段控制器 / Select，不使用成排带边框按钮
6. 同级内容与表格首末列统一落在 16px 参考线，卡片头底间距对称
7. 侧栏、目录树、列表选中态纯净无边框、无左侧竖条装饰
8. 输入类控件所在的 overflow-* 容器边缘留有 >= 4px 缓冲（或 p-1 -m-1），聚焦环不被裁切
9. 含动态切换的弹窗定高内部滚动：命中缓存 0ms 瞬切，同构筛选用 keepPreviousData 配顶部 1.5px 流动细线，异构冷加载超 150ms 展示等高骨架行并防竞态覆盖
10. 全站零 transition-all 残留，开启 prefers-reduced-motion 后界面仍清晰可用
11. 弹窗仅选用 sm / md / lg / xl 与 auto / fixed 令牌且外壳无 overflow-hidden，业务侧不手写宽高或嵌套第二层滚动
12. 弹窗严格采用 DialogHeader + 唯一滚动区 DialogBody（flex-auto min-h-0 pt-1）+ 不透明通栏 DialogFooter，短表单零滚动条、长内容滚动态页脚无右缝
13. 根视口在精准指针设备隐藏原生经典白轨并挂载全局 0px 悬浮 <ViewportScrollbar />（保留原生 window 滚动），常规局部区用 <ScrollArea> 0px 悬浮胶囊，原生表格/虚拟列表挂局部 .dx-scrollbar（Firefox 隔离在 @supports 内），分段栏/选项卡必须配 .no-scrollbar 与桌面端 sm:overflow-visible（宽栏用 lg:），严禁全局 *::-webkit-scrollbar、双轨嵌套与幽灵横向灰滚条
14. 现代 B 端应用禁止在全局顶栏堆叠历史记录多页签栏：历史回溯交由 0px 占位的 ⌘K 零输入最近访问，高价值半成品打断保活采用微信式「钉缩（Pin-Dock）」+ React 19 <Activity> 扁平池（物理唯一、280ms/240ms 纯 GPU WAAPI 双向 FLIP、表单脏态离开全路径触发「确定关闭放弃 / 留在此页 / 📌 钉缩保留并离开」三键逃生舱），多屏对比交由洁净 URL 与浏览器原生 ⌘+Click 多开
15. 区块数 ≥ 3 且高度 ≥ 1.5× 视口的长表单提供自适应双形态目录（已有右侧汇总栏的双栏录单用页头下 <ScrollArea> 外横向吸顶条 0px 挤压；无侧栏 7~12 区块单主卡 ≥1280px 用侧边无框竖向目录；≤ 2 区块短表单严禁加目录）：目录零左侧竖条与套卡片，点击提交按 DOM 顺序一次性全量校验同步标红全部出错区块并平滑滚至首错（顶留 24~32px）自动 focus({ preventScroll: true })，配「N 处待补 · 下一处 ↓」实时清零、viewportRef 绑定 IntersectionObserver root、触底末项兜底与 480ms / scrollend 滚动锁
16. 在默认内置 flex-col 的封装容器（DxInsetBlock / Card / DxPageCard 等）上排布横向工具条时，必须显式传 direction="row" 或在 className 中明确写明 flex-row（因 tailwind-merge 中 flex 属 display 组、flex-col 属 flex-direction 组互不冲突，裸写 flex items-center justify-between 会残留 flex-col 导致主轴反转与 items-center 翻转为水平居中）；通用浅底容器优先暴露显式 direction?: "col" | "row" prop
