# 08 · 从故障现场反推 CSS

以下四个现场都来自请求监控页。用鼠标右键选择“检查”，或先按 F12 打开开发者工具，再用元素选择器定位目标。每次先写下一个能用数字、最终颜色或滚动范围验证的预测，再切换一个变量。Chrome 的面板名称为 **Styles** 和 **Computed**，Firefox 对应 **Rules** 和 **Computed**。[Chrome DevTools · CSS 检查与编辑](https://developer.chrome.com/docs/devtools/css/reference)

### 现场一：错误标签匹配了规则，为什么颜色还不对？

打开[503 状态标签](../examples/08.html#winner)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/08.html#winner)）。标签明明带有 `data-family="5xx"`，却呈灰色。检查 **标签自身**，在 Styles 中搜索 `background-color`。你会看到两条匹配的声明：

```css
#service .badge { background-color: #46515b; }
.badge[data-family="5xx"] { background-color: #9b2c20; }
```

本例两条都是同一来源、未分层的普通作者声明。比较特异性，第一条是 (1,1,0)，第二条是 (0,2,0)。在 Computed 中展开背景色，找到灰色的来源；回到 Styles 暂停该声明，颜色应变成红色。把默认规则改成 `:where(#service) .badge` 并重新启用，故障也能修好：默认规则的特异性降为 (0,1,0)，错误状态的声明胜出。[W3C · 选择器特异性](https://www.w3.org/TR/selectors-4/#specificity-rules)

### 现场二：API 返回 50%，为什么仪表条看起来偏长？

打开[配额仪表条](../examples/08.html#measured)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/08.html#measured)），将视口宽度调到至少 400 个 CSS 像素。虚线容器内容区宽 200px，绿色条为 `width: 50%`、左右各 10px 的 padding、四边各 2px 的 border。请先算出外宽，再用盒模型面板核对。

在检查器选中 `.quota` 后，也可在 DevTools Console 输入以下两行。这里的 `$0` 指当前选中的元素：

```js
getComputedStyle($0).width          // "100px"
$0.getBoundingClientRect().width    // 124
```

初始 `content-box` 下，外宽为 100 + 20 + 4 = 124px。将 `box-sizing` 改为 `border-box` 后再量：两处都报告 100，内容区缩到 76px。脚本读到的 CSS 属性值和屏幕上的边框框尺寸回答不同问题；对这个无变换的普通盒，矩形宽度包含 padding 和 border。[W3C · CSSOM resolved values](https://www.w3.org/TR/cssom-1/#resolved-values) · [CSSOM View · 几何测量](https://drafts.csswg.org/cssom-view/#dom-element-getboundingclientrect)

### 现场三：长路径把耗时列推出了可视区域

打开[请求行](../examples/08.html#trace-grid)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/08.html#trace-grid)）。检查 `.request-line`，点击元素树旁的 **grid** 标记，显示轨道线。窄框最多宽 320px，第二列占 5rem。未选中开关时，第一列被长路径的最小内容贡献撑开，向右滚动才能看到耗时。

先找出是哪一层溢出。选中 `.viewport`，在控制台比较 `$0.scrollWidth` 与 `$0.clientWidth`。然后勾选“允许路径轨道缩小”。外框的内容区宽 320px、根字号为 16px 时，两列分别应是 232px 和 80px，中间留 8px；两项宽度读数此时相等。路径末尾显示省略号，耗时列完整可见。

```css
/* 修复后的轨道 */
.request-line { display: grid; grid-template-columns: minmax(0, 1fr) 5rem; gap: 8px; }
.path-text { display: block; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
```

单独的 `1fr` 带有自动轨道下限，本例长且不可折行的内容抬高了下限。`minmax(0, 1fr)` 明确允许第一列收窄。裁剪和省略发生在内层 `.path-text` 上；现在它终于受到了实际的宽度约束。可在 Styles 取消 `text-overflow` 独立验证：省略号消失，耗时列的位置保持原样。[W3C · Grid 轨道尺寸](https://www.w3.org/TR/css-grid-2/#track-sizing) · [Chrome · Grid 叠加层](https://developer.chrome.com/docs/devtools/css/grid)

### 现场四：表格列宽和长 ID 的折行分别由谁控制？

打开[请求表格](../examples/08.html#data-table)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/08.html#data-table)）。自动表格布局会考虑单元格内容；这个无空格 ID 让表格超过外框的可用宽度。先向右滚到末尾，再打开开关。固定布局下，状态列占 4rem，ID 列占剩余宽度，文本折到下一行且可以读到末尾的 `a00b`。

本例给表格明确的 `width: 100%`。`table-layout: fixed` 按表格、列和首行的尺寸信息分配列宽；`overflow-wrap: anywhere` 为长 ID 提供折行机会。单独关闭 `overflow-wrap` 再查看，列边界仍固定，文字可能溢出。反过来，仅把状态列加宽无法创造 ID 的折行机会。对需要完整复制的标识符，示例保留了原文和原生表格语义。[W3C · 固定表格布局算法](https://www.w3.org/TR/CSS22/tables.html#fixed-table-layout) · [W3C · overflow-wrap](https://www.w3.org/TR/css-text-3/#overflow-wrap-property)

### 迁移练习

1. 查询语句没有任何空格，产品要求“保留整条 SQL 并支持横向查看”。应复用现场三的省略号，还是改变承载 SQL 的容器？
2. 状态属性从模板里被移除后，Styles 中会看到“声明被划掉”吗？
3. 摄取数据后的列宽跳动，怎样验证是否来自表格的自动尺寸算法？

<details>
<summary>核对答案</summary>

1. 在现场三先勾选“允许路径轨道缩小”，让内层路径获得宽度约束。在 `.path-text` 上加 `overflow-x: auto`、`white-space: pre` 和 `text-overflow: clip`，再在路径上横向滚动，核对末尾字符。SQL 可以用同样的方式保留空格和换行。
2. 依赖该属性的选择器失去匹配。先查元素的实际类名和属性，再判断层叠次序。现场一可在 Elements 移除 `data-family` 复现。
3. 在现场四来回切换布局，并把同一单元格内容改成短 ID 与长 ID；比较列边界。保持表格与列的宽度条件相同，再单独测试折行。

</details>

[上一章 · 绘制与动效](07-paint-motion.md) · [返回目录](../README.md)
