---
name: dx-form-schema-modeling
description: 基于 @daxiangme/form-react 构建可视化表单设计器与运行渲染器。
---

# dx-form 接入与建模要点

- 样式隔离：@daxiangme/form-react/style.css 已内置 Tailwind v4 prefix(dxf)，仅在客户端工作台按需导入。
- 子路径拆分：设计态从 @daxiangme/form-react/designer 引入 FormDesigner，运行态从 /renderer 引入 FormRenderer。
- 暗色联动：响应宿主 html.dark 类名，无需额外传参即可与主站同步换肤。
- 大数据子表：明细行超过百行自动启用虚拟滚动与实时汇总计算。
