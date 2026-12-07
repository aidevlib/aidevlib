---
name: bpmn-nova-workflow-modeling
description: 使用 @bpmn-nova/react 集成流程设计器、运行态轨迹与表单联动。
---

# BPMN Nova 接入守则

- 依赖：仅安装 @bpmn-nova/react，样式显式引入 @bpmn-nova/react/styles.css。
- 主题同步：通过 theme="light" | "dark" 与容器 data-nova-theme 保持与主站一致。
- 轨迹可视化：传入标准 ProcessInstanceSnapshot（activities + visitedEdges），在 approval / standard 视图间切换。
- 表单绑定：监听 onElementClick / onSelectionChange，按节点 ID 映射对应自定义表单 Schema 与权限模式。
