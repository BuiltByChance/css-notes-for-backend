# 03　正常流、定位与层叠上下文

服务端渲染了一张任务卡片。状态标签应跟着卡片，部署完成提示应留在窗口里，日志日期应留在滚动框顶部。这三个需求都可能用到 `top`，但它们的参照物、占位和可移动范围各不相同。

打开实验时保留默认的水平书写模式和从左到右的文字方向。以下链接也给出了本地 HTML 中相应的片段位置。

| 要判断的问题 | 实验入口 |
| --- | --- |
| 盒怎样进入正常流？ | [行内、行内块与块](../examples/03.html#flow-display)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/03.html#flow-display)） |
| 父盒高度为什么只剩边框？ | [浮动与 BFC](../examples/03.html#float-bfc)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/03.html#float-bfc)） |
| 元素偏移后，原来的位置怎样处理？ | [相对定位](../examples/03.html#relative)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/03.html#relative)） |
| 标签的坐标原点在哪里？ | [绝对定位与包含块](../examples/03.html#absolute)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/03.html#absolute)） |
| 为什么固定提示有时跟着卡片走？ | [固定定位](../examples/03.html#fixed)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/03.html#fixed)） |
| 滚动日志时，日期标题何时离开？ | [粘性定位](../examples/03.html#sticky)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/03.html#sticky)） |
| 子项的层级为什么受父项约束？ | [层叠上下文](../examples/03.html#stacking)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/03.html#stacking)） |

## 1　先按正常流排盒

在块格式化上下文里，正常流中的块级盒按块轴依次排列。在行内格式化上下文里，文字与行内级盒沿行轴进入行盒，空间不足时按换行规则分行。`display` 同时决定元素生成的盒怎样参与外部布局，以及盒内部用什么布局方式。例如 `inline-block` 对外参与一行的排列，对内建立独立的流式布局环境。[CSS Display 的外部显示类型](https://www.w3.org/TR/css-display-3/#outer-role) · [内部显示类型](https://www.w3.org/TR/css-display-3/#inner-model)

**操作与预测**　实验中两个 `span` 都声明 `width: 108px`。在 `inline`、`inline-block`、`block` 之间切换，记录每枚标签的宽度，再看“已结束”出现在哪一行。

**观察与解释**　默认的非替换行内元素按文字宽度显示，指定的 `width` 对它不适用。`inline-block` 接受 108px 宽度，空间足够时仍与文字同行。`block` 也接受这个宽度，但每枚标签另起一行。这里说的非替换元素是普通文字标签。图片等替换元素有自身尺寸规则。[CSS 2.2 的正常流](https://www.w3.org/TR/CSS22/visuren.html#normal-flow) · [行内非替换元素的宽度](https://www.w3.org/TR/CSS22/visudet.html#inline-width)

## 2　浮动、文字环绕与 BFC

`float: left` 让图标靠左浮动，旁边的行盒会缩短，为浮动留出位置。块格式化上下文（BFC）决定哪些盒共同参与这套排版。普通自动高度块容器只含浮动子项时，内容高度可能变为零。给容器设置 `display: flow-root`，会为其内容建立新的 BFC，计算自动高度时会计入这个上下文中的浮动后代。[浮动与环绕](https://www.w3.org/TR/CSS22/visuren.html#floats) · [BFC 根的自动高度](https://www.w3.org/TR/CSS22/visudet.html#root-height)

**操作与预测**　实验的虚线父盒含一个 60px 高的浮动图标，自身上下边框各 2px。预测开关前后的父盒高度，并观察下一段文字的起点。

**观察与解释**　默认高度为 4px，说明文字从浮动图标右侧开始。开启 `flow-root` 后高度为 64px，说明文字回到父盒下方。这里需要的是“容器包住浮动”这一布局行为，无需设置固定高度。

## 3　相对定位保留布局位置

**操作与预测**　开启第一项的 `position: relative; left: 32px; top: 14px`。预测第二项的顶边是否随之下移。

**观察与解释**　第一项可见位置右移 32px、下移 14px，与第二项发生重叠。第二项的顶边坐标不变。浏览器先按正常流安放第一项，再给它加上相对偏移，后续兄弟仍按原占位排布。[CSS Position 的相对定位](https://www.w3.org/TR/css-position-3/#relative-position)

## 4　绝对定位先找包含块

**操作与预测**　实验中只有浅色外框使用了 `position: relative`。标签是虚线卡片的子项，设置了 `position: absolute; right: 0; top: 0`。先找标签的右上角，再给虚线卡片开启相对定位。

**观察与解释**　起初标签贴浅色外框的右上角，之后贴虚线卡片的右上角内侧。绝对定位盒脱离正常流，最近的、能为其建立绝对定位包含块的祖先提供坐标参照。本例是非行内祖先，以其内边距边缘为界。声明 `position: relative` 让卡片成为这个祖先，无须给卡片额外的偏移。卡片预留的顶部内边距可以防止正文与标签重叠。[定位盒的包含块](https://www.w3.org/TR/css-position-3/#def-cb) · [绝对定位](https://www.w3.org/TR/css-position-3/#abspos-layout)

## 5　固定定位也有包含块

**操作与预测**　勾选“显示固定提示”，滚动整页，记录提示与窗口右下角的距离。再开启虚线祖先的 `transform: translateX(0)`，重复滚动。

**观察与解释**　起初提示留在视口右下角，距右边、底边各 10px。开启变换后，提示贴在虚线框右下角内侧，并随该框滚出视口。屏幕媒体中，无符合条件的祖先时，固定定位盒通常以布局视口为包含块；祖先的非 `none` 变换能为它建立新的包含块，哪怕视觉位移为零。[固定定位的包含块](https://www.w3.org/TR/css-position-3/#def-cb) · [变换对布局的影响](https://www.w3.org/TR/css-transforms-1/#transform-rendering)

## 6　粘性定位需要滚动空间与吸附边界

**操作与预测**　在日志框内向下滚动半个框的高度，观察“周一”；再滚到“周二”接近顶部。将 `top` 改为 `auto`，回到开头重试。

**观察与解释**　使用 `position: sticky; top: 0` 时，“周一”停在框顶。第一组的底边接近时，标题随这一组离开，“周二”接替它。吸附偏移相对于最近的滚动端口，元素仍受其包含块边界约束。纵向两侧的 inset 都为 `auto` 时，本例不发生纵向吸附，标题随正文一起滚动。观察这三个条件即可定位很多失效原因：滚动发生在哪个盒、哪一侧有阈值、包含块还剩多少空间。[CSS Position 的粘性定位](https://www.w3.org/TR/css-position-3/#sticky-pos)

## 7　叠放时先找共同的层叠上下文

**操作与预测**　蓝色子项的 `z-index` 为 999，所在的定位父盒为 1。橙色同级消息为 2。先看重叠处的颜色，再把蓝色父盒的层级提高到 3。

**观察与解释**　重叠处先是橙色，随后变蓝。每个层叠上下文先在内部安排后代，再作为一个整体参与外层绘制。这里共同上下文先比较两个直接参与者的 1 和 2。提高父盒至 3 后，蓝色子项随父盒整体移到前方。排查遮挡时，沿两条祖先链查找产生上下文的属性，如本例的定位配合非 `auto` 的 `z-index`，再查它们在哪个共同上下文中竞争。[CSS 2 的层叠上下文与绘制顺序](https://www.w3.org/TR/CSS2/zindex.html#painting-order)

## 合上笔记自测

1. 队列任务的角标已设置 `top: 0`，却出现在列表右上角。先检查哪一层？
2. 想让任务行向下移动并把后面的内容也推开，相对定位的偏移是否满足需求？
3. 日志框明明有滚动条，标题的 `position: sticky` 也生效了，滚动时仍未吸附。先查哪个值？

<details>
<summary>展开核对</summary>

1. 从角标向上找最近的绝对定位包含块。把卡片设为 `position: relative`，再检查是否已有更近的祖先建立了包含块。
2. 不满足。相对偏移保留原占位。可通过正常流中的间距表达这种排列需求。
3. 检查吸附一侧是否给了阈值，例如 `top: 0`，再确认最近滚动端口和父盒高度。

</details>

[进入下一章：Flex 与 Grid](04-flex-grid.md) · [返回总目录](../README.md)
