# 04　Flex 与 Grid：给空间分账

接口返回相同的四条记录，标签栏和指标面板可能需要不同的布局约束。标签栏关心“一行还能放几个”，每行可以独立分配空间，适合 Flex。指标面板关心“每行的状态字段都落在同一列”，可以用 Grid 给所有行设一套轨道。先写出应当保持的对齐关系，再选布局模型。

| 要预测的结果 | 实验入口 |
| --- | --- |
| 改变排列方向后项目如何对齐 | [主轴、交叉轴与对齐](../examples/04.html#axes)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/04.html#axes)） |
| 一行放不下时能否换行 | [Flex 换行](../examples/04.html#wrap)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/04.html#wrap)） |
| 两个项目各分到多少宽度 | [Flex 的基准、增长与收缩](../examples/04.html#flex-space)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/04.html#flex-space)） |
| 长路径是否会挤走状态码 | [Flex 项目的自动最小尺寸](../examples/04.html#flex-min)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/04.html#flex-min)） |
| 固定列和弹性列各有多宽 | [Grid 轨道、fr 与 minmax](../examples/04.html#tracks)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/04.html#tracks)） |
| 记录落在哪一格 | [跨格、自动放置与隐式轨道](../examples/04.html#placement)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/04.html#placement)） |
| 行距和列距各占多少 | [gap](../examples/04.html#gap)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/04.html#gap)） |

## 1　Flex 的两条轴

`display: flex` 让容器中的直接流内子盒成为 Flex 项目。`flex-direction` 决定主轴，交叉轴与它垂直。默认书写模式下，`row` 沿行内方向从左到右，`column` 沿块方向从上到下。解释“水平居中”之前先确定要沿哪一条轴居中。[Flex 轴与术语](https://www.w3.org/TR/css-flexbox-1/#box-model) · [排列方向](https://www.w3.org/TR/css-flexbox-1/#flex-direction-property)

**操作与预测**　实验的容器使用 `justify-content: space-between` 和 `align-items: center`。切换 `flex-direction`，预测 A、B 分别贴哪两条边。

**观察与解释**　初始 A、B 分居左端和右端，两者垂直居中。切为 `column` 后 A 在顶、B 在底，两者水平居中。`justify-content` 分配本行主轴剩余空间，`align-items` 控制项目在交叉轴上的对齐方式。[主轴对齐](https://www.w3.org/TR/css-flexbox-1/#justify-content-property) · [交叉轴对齐](https://www.w3.org/TR/css-flexbox-1/#align-items-property)

## 2　Flex 的行独立计算

**操作与预测**　容器宽 190px，有三个 72px 宽的项目，每个项目采用 `flex: 0 0 72px`，项目间距为 8px。先算一行需要的总宽，再开启 `flex-wrap: wrap`。

**观察与解释**　三项共需 `3 × 72 + 2 × 8 = 232px`。单行模式且禁止收缩，第三项越过容器右边。允许换行后，第一行留下前两项，第三项从下一行起点开始。换行 Flex 每一行单独分配主轴空间；若每行必须共享同一组列边界，可对照后面的 Grid 放置实验。[Flex 行与换行](https://www.w3.org/TR/css-flexbox-1/#flex-lines)

## 3　Flex 从基准尺寸分配正负剩余空间

`flex: grow shrink basis` 给出增长系数、收缩系数和主轴基准尺寸。本例两个项目都允许增长和收缩，A 的基准为 60px，B 的基准为 120px。用 `min-width: 0` 消除内容最小宽度的干扰，外边距、边框、内边距和 gap 均为零。

**操作与预测**　先算 300px 容器下的结果，再把容器缩到 120px。选中两个色块，在开发者工具盒模型中核对。

| 容器 | 从基准开始的差额 | 算法在本例中的结果 |
| --- | --- | --- |
| 300px | 多 120px | 增长系数同为 1，各加 60px，结果为 120px、180px |
| 120px | 少 60px | 收缩权重为 `1 × 60` 和 `1 × 120`，各减 20px、40px，结果为 40px、80px |

增长系数相同意味着本例的额外空间等分，最终宽度仍保留基准差异。收缩按“系数 × 内部基准尺寸”分摊。真实页面若有项目到达最小或最大尺寸，算法会冻结该项目，再分配余下的空间。[Flex 简写](https://www.w3.org/TR/css-flexbox-1/#flex-property) · [弹性长度计算](https://www.w3.org/TR/css-flexbox-1/#resolve-flexible-lengths)

## 4　长路径的省略号为什么没出现

**操作与预测**　观察 256px 宽的请求行。状态码宽 64px，间隔 8px。内部文本已经设置单行、隐藏溢出和省略号。切换直接 Flex 子项上的 `min-width: 0`，预测文本区域的新宽度。

**观察与解释**　起初不可换行的路径把状态码推到浅框右方。在本例的非滚动 Flex 子项上，主轴默认的自动最小尺寸受内容最小宽度约束。把这个下限降为零后，路径项可以缩到 `256 − 64 − 8 = 184px`，内部文本才产生溢出并显示省略号。排查类似问题时分别选中 Flex 子项和实际承载文本的子元素，查看各自宽度与 overflow。[Flex 项目的自动最小尺寸](https://www.w3.org/TR/css-flexbox-1/#min-size-auto)

## 5　Grid 先定轨道，再看内容下限

两条相邻网格线之间是一条轨道。`grid-template-columns` 声明显式列轨道。`fr` 是弹性轨道分配剩余空间的权重；这里容器宽度已确定，固定列和列间距会先占去空间。[Grid 轨道尺寸](https://www.w3.org/TR/css-grid-1/#track-sizes) · [fr 单位](https://www.w3.org/TR/css-grid-1/#fr-unit)

**操作与预测**　列模板为 `60px 1fr 2fr`，容器宽 320px，列间距 10px。在开发者工具勾选 Grid 叠加层，预测短文本时的列宽。接着按顺序开启“插入长标识”和“第二列改为 minmax(0, 1fr)”。

**观察与解释**　短文本时可分配 `320 − 60 − 2 × 10 = 240px`，三列为 60px、80px、160px。插入不可断行的标识，第二列可能扩到框外：单独写的 `1fr` 含有自动最小轨道尺寸，即 `minmax(auto, 1fr)`，此处长内容抬高了下限。显式设为 `minmax(0, 1fr)` 后，第二列恢复 80px，内部文字按示例的溢出样式截断。一个声明负责轨道下限，另一个声明负责超长内容的显示方式。[自动最小尺寸的适用条件](https://www.w3.org/TR/css-grid-1/#min-size-auto)

## 6　显式跨格与自动放置可以同时使用

**操作与预测**　容器用 `repeat(3, 1fr)` 声明三列，四个项目按 A、B、C、D 的源顺序出现。先记录 B、C 的位置，再把 A 设为 `grid-column: 1 / span 2`。

**观察与解释**　初始第一行是 A、B、C，第二行是 D。随后 A 占据第一行前两列，B 落入第一行第三列，C、D 落在第二行前两列。声明从第 1 条**线**开始，跨越两个**轨道**，终点在第 3 条线；其余项目按默认的逐行自动放置规则找空位。示例只声明了列，所需的行由浏览器作为隐式轨道生成。[基于网格线的放置](https://www.w3.org/TR/css-grid-1/#line-placement) · [自动放置算法](https://www.w3.org/TR/css-grid-1/#auto-placement-algo)

## 7　gap 给相邻轨道留间隔

**操作与预测**　宽 180px 的容器有两列等宽轨道。把零间隔改为 `gap: 12px 24px`，预测每列宽度与第一行到底下第二行的间隙。

**观察与解释**　每列从 90px 变为 `(180 − 24) ÷ 2 = 78px`，两行之间相隔 12px。Grid 中两个值依次表示行间距、列间距；容器边缘不产生额外的 gap。需要给容器边缘留白时检查它的 `padding`。[Grid 的轨道间隙](https://www.w3.org/TR/css-grid-1/#gutters) · [Box Alignment 的 gap 定义](https://www.w3.org/TR/css-align-3/#gaps)

## 合上笔记自测

1. 筛选标签数量未知，允许第二行从左端重新起排；而指标面板指定每行的最后一列必须对齐。分别用什么布局模拟？
2. 两个 Flex 项目的 `flex-grow` 都为 1，最终宽度一定相同吗？用实验的数字说明。
3. 把第三个实验改成 240px 宽，两个项目分别多分多少？如果给路径实验中的文本写了省略号仍溢出，先检查哪一个盒？
4. 四项排三列，A 改为跨两列后，C 的位置在哪里？

<details>
<summary>展开核对</summary>

1. 标签栏可用开启换行的 Flex；对齐多行字段可用一个共享列轨道的 Grid 容器。
2. 不一定。300px 容器中，基准为 60px、120px 的两项最终为 120px、180px。
3. 可分配的正剩余宽度为 60px，每项多分 30px。路径溢出先看直接参与 Flex 布局的路径项是否受自动最小宽度限制，再看内部文本的截断样式。
4. 第二行第一列。B 已占第一行仅余的第三列。

</details>

[回到上一章：正常流与定位](03-flow-position.md) · [返回总目录](../README.md)
