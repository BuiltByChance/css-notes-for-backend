# 06 · 日志界面的文字、方向与键盘操作

一句「请求失败」要在多种字体下清楚可读；一串 Trace ID 要能核对每一位；一个重试按钮要让键盘用户知道焦点在哪里。这三类需求分别涉及字形选择、文本排版和交互状态。本章用同一份请求日志逐项验证。

### 1. 字体栈描述候选项，浏览器负责匹配字形

`font-family` 按顺序列出字体族，通常在末尾放一个通用族，例如 `sans-serif` 或 `monospace`。第一个字体未安装时，浏览器会继续匹配；已经匹配的字体缺少某个字符的字形时，浏览器也可以为该字符寻找后备字体。因此一段中英混排文字可能实际使用多种字体。 [CSS Fonts 4 · Font family](https://www.w3.org/TR/css-fonts-4/#font-family-prop) · [Font matching algorithm](https://www.w3.org/TR/css-fonts-4/#font-matching-algorithm)

```css
.font-probe { font-family: "Missing Font CSS Lab 06", monospace; }
```

观察两行各六个字符的 `WWWWWW` 和 `iiiiii`，预测末端竖线是否对齐。在默认字体设置下，两行拉丁字母应等宽。选中第一个 `span`，在 Chrome 或 Edge 的 Elements → Computed → Rendered Fonts 查看实际字体。再删去虚构的第一项，显示应相同。具体字体名取决于机器的通用等宽字体设置，Computed 中的 `font-family` 仍只表示候选列表。 [实验：六个 W 和六个 i](../examples/06.html#font-fallback)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/06.html#font-fallback)） · [Chrome DevTools · 查看渲染字体](https://developer.chrome.com/docs/devtools/rendering/apply-effects)

### 2. 继承行高时，数字和百分比传递不同的值

无单位数字以数字形式继承，子元素用自己的字号计算实际行高。百分比在声明它的元素上先根据字号求出长度，子元素继承这个长度。行高参与行盒高度计算；同一行若放入更高的内联内容，实际行盒仍可能增高。 [CSS 2 · Leading and half-leading](https://www.w3.org/TR/CSS22/visudet.html#propdef-line-height)

```css
.leading { font-size: 16px; }
.leading-unitless { line-height: 1.5; }
.leading-percent  { line-height: 150%; }
.log-line { font-size: 20px; }
```

两种写法在父元素上都产生 24px 的使用行高。先预测 20px 子元素的读数，再点选两组 `.log-line` 检查 Computed 中的 `line-height`。第一组应为 30px，第二组为 24px。把两组子字号同时调到 24px 后，读数会变为 36px 和 24px。 [实验：同字号子元素的两种行距](../examples/06.html#line-height)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/06.html#line-height)）

### 3. 长标识符如何换行，截断后如何核对完整值

详情页需要读全 ID，可以在保留常规断行机会的前提下用 `overflow-wrap: anywhere` 拆开过长的一串字符。列表要求固定行高时，可以在有宽度约束的块容器上组合不换行、裁切溢出和显示省略号。省略号影响展示，DOM 中仍保留整串文本。 [CSS Text 3 · Overflow wrapping](https://www.w3.org/TR/css-text-3/#overflow-wrap-property) · [CSS Overflow 3 · text-overflow](https://www.w3.org/TR/css-overflow-3/#text-overflow)

```css
.request-id { display: block; width: 14ch; font: 16px/1.5 monospace; }
.wrapped    { overflow-wrap: anywhere; }
.truncated  { white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
```

两个盒子显示相同的 32 位十六进制值。预计详情分三行，列表只出现一行与省略号。选中「查看完整 Trace ID」按回车核对尾部的 `0aa7`。在 DevTools 中把列表的 `text-overflow` 改为 `clip`，省略号消失，但行尾仍被裁掉。仅删除 `white-space: nowrap` 对这串连续的十六进制字符影响有限，因为它本身就没有普通的词间断点。 [实验：长 ID 的两种展示方式](../examples/06.html#long-text)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/06.html#long-text)）

### 4. 用对比度和文字同时传达错误状态

WCAG 2.2 的 AA 级成功标准 1.4.3 对一般正文要求至少 4.5∶1，大号文字要求至少 3∶1，并列出标识等例外。大号文字通常为至少 18pt，或至少 14pt 的粗体。实验是白底、16px、正常字重的普通文本，应使用 4.5∶1。状态另用「请求失败」和 HTTP 状态码表达，让用户在颜色相近时仍能识别含义。 [WCAG 2.2 · Contrast (Minimum)](https://www.w3.org/TR/WCAG22/#contrast-minimum) · [Use of Color](https://www.w3.org/TR/WCAG22/#use-of-color)

```css
.contrast-sample { background: #fff; color: #777; }
#darken:checked ~ .contrast-sample { color: #767676; }
```

在开发者工具中点选样本文字，打开 `color` 色块，读取白色背景上的对比度。默认灰色 `#777777` 约为 4.478∶1；勾选后 `#767676` 约为 4.542∶1。前者即使显示成一位小数的 4.5，也没有达到阈值；后者达到。比值依照浅色与深色的相对亮度计算，为 `(L浅 + 0.05) / (L深 + 0.05)`。 [实验：只改变一档灰度](../examples/06.html#contrast)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/06.html#contrast)） · [WAI · 阈值与取整](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)

### 5. 原生按钮处理操作，伪类呈现状态

`:hover` 对应指针停留，`:active` 对应正在激活的时间段，`:focus-visible` 匹配当前具有焦点且浏览器判断应显示焦点提示的元素。样例用原生 `button` 保留 Tab 导航和键盘激活，并用轮廓强调焦点。实际匹配受输入方式和浏览器偏好影响。 [Selectors 4 · User action pseudo-classes](https://www.w3.org/TR/selectors-4/#useraction-pseudos) · [WCAG 2.2 · Focus visible](https://www.w3.org/TR/WCAG22/#focus-visible)

```css
.retry:hover         { background: #e0eee9; }
.retry:active        { background: #b4d9ce; }
.retry:focus-visible { outline: 3px solid #3836ac; outline-offset: 3px; }
```

把鼠标移到按钮上，再按住主键，底色应加深。松开后按 Tab，再按 Shift + Tab 回到按钮，紫色焦点环应可见。按 Enter 或空格，计数应增加一次。在开发者工具里强制匹配 `:hover` 可以复查颜色；用真实的 Tab 和 Enter 才能同时检验焦点顺序和按钮是否可操作。 [实验：模拟重试](../examples/06.html#focus)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/06.html#focus)）

### 6. 用逻辑属性适配阅读方向

`inline` 是文本排列的轴，`block` 是一行行内容堆叠的轴。逻辑属性以起始边和结束边表达意图，浏览器根据元素的书写模式和方向映射到物理边。对于组件的阅读起点提示条，`border-inline-start` 与 `padding-inline-start` 可以共用这套映射。 [CSS Logical Properties 1 · Flow-relative box model properties](https://www.w3.org/TR/css-logical-1/#box)

```css
.direction-probe {
  border-inline-start: 6px solid #176b59;
  padding-inline: 16px 0;
  text-align: start;
}
```

在默认的水平书写模式下，从 `ltr` 切到 `rtl`。预测绿色边框会从左移到右，起始内边距和文字也随之换边。查看 Computed 中的 `padding-left` 和 `padding-right`，应从 16px / 0px 交换为 0px / 16px。日志中的 `HTTP 200` 用 `bdi` 隔离自身方向，在两种界面方向中都能按原顺序阅读。 [实验：切换 dir](../examples/06.html#logical)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/06.html#logical)）

### 合上笔记自测

1. 父级字号 18px，子级字号 12px。父级分别声明 `line-height: 1.5`、`line-height: 150%` 时，子级的使用行高各是多少？
2. 同一列必须单行显示请求 ID，用户又需要复制完整 ID。你会在展示和交互上分别做什么？
3. 灰色正文与底色对比度为 4.49∶1，能否通过 1.4.3 的普通文本阈值？红色替换灰色能否独立表达失败？
4. 卡片放到阿拉伯语界面后，左侧强调线仍贴左边。先查哪两个条件？

<details>
<summary>核对答案</summary>

1. 18px 和 27px。前者是子字号乘以 1.5，后者是父级先算出长度再传给子级。
2. 列表设置可用宽度、单行与省略号；提供可用键盘展开的详情或复制完整原值的按钮。
3. 4.49 低于 4.5。要用「失败」文字、可辨识图标配说明等额外线索传达状态，同时检查新配色的实际对比度。
4. 确认元素的计算方向与书写模式，再确认强调线是否用 `border-inline-start` 表达以及是否被物理边声明覆盖。

</details>

[返回总目录](../README.md)
