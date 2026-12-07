# 聚光探照灯 (Cursor Spotlight)

- Slug: `spotlight-hover`
- 交互分类: 鼠标交互
- 时长档位: 120ms 淡入淡出 + 实时指针跟随
- 缓动 / 物理参数: `radial-gradient + useMotionTemplate`
- 驱动属性: `background-image (radial-gradient), opacity`
- 典型槽位: 暗色工程控制台卡片网格
- 官网在线体验: https://aidevlib.com/motion/spotlight-hover

## 场景概述
暗色工作台或架构面板中，随鼠标实时照亮细微网格与边界。

## 适用与禁用边界
- **适用场景**: 深色工程控制台、能力矩阵面板、代码或架构预览卡片，用微弱物理光斑交代指针所处区块。
- **避免使用**: 大段长文阅读区、高对比浅色表单或叠加刺眼多色霓虹发光（会大幅降低文字可读性）。
- **可打断与降级规则**: 指针坐标写入 MotionValue 直接驱动 CSS 模板字符串，零 React 重渲染，离开后 180ms 柔和熄灭。

## 正反实践
- **推荐做法**: 采用低饱和单色微光（8% 至 14% 透明度）照亮发丝网格与边缘，清晰克制不喧宾夺主。
- **反例避坑**: 使用高饱和紫青霓虹大面积模糊光晕，遮盖前景文字并带来廉价 AI 模板感。

## 核心代码参考
```tsx
const mx = useMotionValue(0)
const my = useMotionValue(0)
const bg = useMotionTemplate`radial-gradient(220px circle at ${mx}px ${my}px, rgba(96,165,250,0.16), transparent 72%)`
// <motion.div style={{ background: bg }} className="pointer-events-none absolute inset-0" />
```

## 可直接复制给 AI 的动效提示词
```text
在深色工程面板上实现实时鼠标聚光效果：使用 useMotionValue 记录容器内局部坐标并通过 useMotionTemplate 生成 radial-gradient（半径 200~240px，单色低饱和 12%~16% 透明度）照亮背景微网格，零 React 重渲染，离开时 180ms 淡出，禁用炫彩霓虹发光。
```
