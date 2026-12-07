# 如何正确说出「抽屉/浮层动画」

- ID: `drawer-motion`
- 维度: 动效
- 官网实时对照: https://aidevlib.com/prompts#compare

## 常见模糊说法
> 给右侧详情抽屉加一个丝滑酷炫一点的滑入动画，看起来高级些。

### 为什么容易翻车
缺少时长、缓动曲线与打断约束，AI 往往写出 500ms 低阻尼弹性过冲或 transition-all，抽屉在屏幕边缘来回晃动且连点卡死。

## 精准工程提示词
```text
右侧详情抽屉使用 220ms 位移滑入（translateX 100% -> 0），仅显式过渡 transform 与 opacity；入场采用快入缓出 cubic-bezier(0.22, 1, 0.36, 1)，退场使用干脆曲线 cubic-bezier(0.4, 0, 1, 1)；不设 setTimeout 状态锁，支持 ESC 与遮罩随时中途反向打断，并遵循 prefers-reduced-motion。
```

## 关键构成要素
- 触发与位移方向
- 时长档位 220ms
- 入/退分离缓动曲线
- 显式合成层属性
- 中途可打断
