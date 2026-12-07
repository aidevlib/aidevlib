# 聚焦环防裁切规范

- ID: `focus-ring-clip`
- 简称: 聚焦环防裁切
- 官网对照页: https://aidevlib.dev/specs#focus-ring-clip

## 规范摘要
shadcn 输入框与按钮的 3px 聚焦环画在边框外侧，置于 overflow-auto/hidden 容器内必须留出 4px 缓冲。

## 正反方案对比
- **遵循规范**: 给贴边滚动/裁切容器添加 p-1 -m-1，既不改变外部排版坐标，又完整呈现 3px 聚焦环。
- **常见反例**: 工具栏加了 overflow-x-auto 后忘记留内边距，输入框一聚焦上下聚焦环被齐刀切断。
- **工程原因**: CSS 规范中只要设置了 overflow-x: auto，overflow-y 会被浏览器隐式转为 auto，导致几乎所有横向工具栏里的输入框聚焦环上下被切平。同时注意：给分段栏（SegmentedControl）或选项卡外加 overflow-x-auto p-1 -m-1 保护聚焦环时，必须配套在 globals.css 真正声明 .no-scrollbar 并在桌面端用 sm:overflow-visible sm:p-0 sm:m-0（5 项以上宽栏用 lg:）撤销多余滚动盒，否则亚像素取整差会在短分段栏下方凭空触发 15px 横向灰滚条。

## 量化指标影响
| 维度 | 遵循规范 | 常见反例 |
| --- | --- | --- |
| 信息密度 | 0px 布局位移 | 上下 3px 环被裁 |
| 视觉噪声 | 4 边聚焦环完整 | 聚焦边线残缺 |
| 认知负荷 | 键盘焦点一目了然 | 键盘导航易迷失 |
| AI 生成稳定性 | 97% 无障碍达标 | 40% 极易被忽略 |

## AI 约束提示词
```text
凡位于 overflow-hidden/auto/scroll 容器内且紧贴边缘的输入框、选择框与按钮，必须给滚动容器添加 p-1 -m-1 留出 3px 外置 focus-ring 渲染空间，严禁靠删掉 focus-ring 规避裁切。特别注意：给 SegmentedControl 或选项卡套 overflow-x-auto p-1 -m-1 时，必须配套在 globals.css 定义 .no-scrollbar 并于桌面端加 sm:overflow-visible sm:p-0 sm:m-0（5 项以上宽栏用 lg:），防止亚像素取整差在短分段栏下生成 15px 幽灵横向灰滚条。
```
