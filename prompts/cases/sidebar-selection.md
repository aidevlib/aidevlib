# 如何正确说出「侧栏与目录树选中态」

- ID: `sidebar-selection`
- 维度: 界面
- 官网实时对照: https://aidevlib.dev/prompts#compare

## 常见模糊说法
> 左侧导航栏的当前选中项要醒目一点，让用户一眼能看清。

### 为什么容易翻车
“醒目”会让 AI 默认加左侧 3px 高亮竖条 + 外圈描边 + 阴影，与侧栏分割线打架，视觉杂乱且文字缩进不齐。

## 精准工程提示词
```text
侧栏与目录树选中态统一使用纯净无边框圆角浅底填充（rounded-md bg-accent font-medium text-foreground），悬停态采用更轻的 hover:bg-accent/60；严禁添加左侧竖条（border-l / before 伪元素）或外圈描边边框。
```

## 关键构成要素
- 指定具体选中视觉形态
- 明确悬停与激活对比梯度
- 反面禁令排除竖条与描边
