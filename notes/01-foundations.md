# 01 · 一条 CSS 声明如何生效

服务端渲染了一个带 `class="error"` 的节点，页面上的颜色却没变。先找浏览器实际收到的规则，再问三个问题：选择器匹配哪个元素？同一元素的同一属性有几条候选声明？如果该属性没有胜出的声明，它会从哪里取值？本章用一份请求列表逐步回答。

**实验方法**　从仓库根目录打开 `examples/01.html`，或从实验目录进入本章。按 F12，打开 Elements / Inspector（元素或检查器），选中实验对象。在 Styles 中找声明，在 Computed 中查最终显示的属性值。下面的链接也可在 GitHub 上查看完整示例源码。

## 样式的入口与解析

### 样式表和行内样式

`<link rel="stylesheet" href="…">` 加载外部样式表，`<style>` 把样式表写入当前 HTML，`style` 属性在单个元素上直接声明属性。外链的 `href` 相对 HTML 文档的基准 URL 解析。外链和内嵌样式表都能进入同一个作者层叠层次；在本例的普通作者声明中，直接附在元素上的 `color` 胜出。[HTML 标准 · stylesheet 链接](https://html.spec.whatwg.org/multipage/links.html#link-type-stylesheet) · [HTML 标准 · style 元素](https://html.spec.whatwg.org/multipage/semantics.html#the-style-element) · [CSS Cascade · 排序](https://www.w3.org/TR/css-cascade-5/#cascade-sort)

**复现**　样式表里有 `.source-probe { color: navy }`，段落自身有 `style="color: maroon"`。先猜左边线是否也会随文字变色，再取消行内 `color`。文字和边线一起由暗红变为藏青，因为 `border-left` 使用了 `currentColor`。在 Network 面板刷新，还能找到页面为排版加载的 `lab.css`。[实验 · 三种入口](../examples/01.html#sources)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/01.html#sources)）

### 属性值写错后，哪些声明还能执行

```css
.recovery-probe {
  color: navy;
  color: 12px;
  border-bottom: 3px dashed currentColor;
}
```

`color` 的语法不接受长度。浏览器丢弃第二条声明，第一条颜色和第三条边框仍生效。于是可以把已支持的写法放在前面，再在后面写需要浏览器识别的新值。漏写分号的影响范围可能更大，两条相邻声明的文本可能会被当成一个无效值解析。[CSS Syntax · Error Handling](https://www.w3.org/TR/css-syntax-3/#error-handling)

**复现**　观察藏青色文字下的虚线，把无效的 `12px` 改成 `darkgreen`。同一选择器的两条颜色现在都有效，靠后的深绿色胜出。[实验 · 错误声明](../examples/01.html#recovery)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/01.html#recovery)）

## 选择器与 DOM

### 组合选择器匹配哪一层请求

| 示例中的选择器 | 从右侧候选元素出发检查 | 可观察结果 |
| --- | --- | --- |
| `.request-tree .route` | 带 `route` 类，祖先中有 `request-tree` | 三条路径文字都有下划线 |
| `.request-tree > li[data-status="500"]` | `li` 的属性值为 `500`，父元素带 `request-tree` | 只有外层的 `/orders` 有双线左边框 |
| `.request-tree > li + li` | 紧邻的前一个元素兄弟是根列表的直接 `li` 子项 | 仅第二条顶层请求有 12px 上外边距 |

元素、类、ID 和属性可以组合。`li[data-status="500"]` 的两个条件作用于同一节点；空格、`>`、`+` 等组合符表示节点之间的关系。[Selectors · Combinators](https://www.w3.org/TR/selectors-4/#combinators)

**复现**　把第二条选择器里的 `>` 改为空格。外层 `/orders` 和嵌套的 `/inventory` 同时有双线。改变服务端模板的嵌套深度时，同样可用此法检查样式覆盖面。[实验 · 匹配请求树](../examples/01.html#matching)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/01.html#matching)）

### 状态和伪元素

```css
.state-label::before { content: "○ "; }
.state-switch:checked + .state-label::before { content: "● "; }
```

`:checked` 根据控件当前的选中状态过滤元素，`+` 把匹配目标移到紧随其后的标签，`::before` 表示在标签内容之前生成的部分。复选框提供真实的交互语义，圆点仅作装饰。[Selectors · :checked](https://www.w3.org/TR/selectors-4/#checked) · [CSS Pseudo-Elements · 生成内容](https://www.w3.org/TR/css-pseudo-4/#generated-content)

**复现**　用 Tab 聚焦复选框，按空格两次，观察圆点和字重随状态往返。展开 `label` 查找 `::before`，原始 HTML 中的标签文字一直是“显示慢请求”。[实验 · 伪类与伪元素](../examples/01.html#pseudo)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/01.html#pseudo)）

## 多条规则同时匹配

### 为什么低优先级的类可以覆盖 ID

先限制候选范围到**同一元素、同一属性**。对本文这组来自作者样式表、无动画与作用域的候选，依次比较重要性、所在层、选择器优先级和出现顺序。完整层叠还区分浏览器、用户与作者来源，以及动画和过渡。[CSS Cascade · Cascade Sorting Order](https://www.w3.org/TR/css-cascade-5/#cascade-sort)

```css
@layer framework, application;
@layer framework   { #layer-normal { color: navy; } }
@layer application { .layer-badge  { color: darkgreen; } }
```

普通声明中后声明的层优先，无层普通样式表规则又高于具名层。加上 `!important` 后，具名层之间的次序反转，具名层的重要规则也优先于无层的重要样式表规则。`!important` 是声明的重要性标记，不改变选择器的三元组。[CSS Cascade · Layer Ordering](https://www.w3.org/TR/css-cascade-5/#layer-ordering)

**复现**　普通行呈深绿，重要行呈藏青。依次取消普通行 `application` 层的 `color`、重要行 `framework` 层的 `color: navy !important`，观察两行分别切换到另一层的颜色。[实验 · 层的顺序](../examples/01.html#layers)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/01.html#layers)）

### 同层竞争时如何读优先级

把选择器写成 `(ID 数, 类/属性/伪类数, 元素/伪元素数)`，从左到右逐项比较。组合符不加分；`:where(…)` 连同参数一起贡献零优先级。`.weight-probe` 的 `(0,1,0)` 因而高于 `:where(#weight-target)` 的 `(0,0,0)`。只有前面的比较条件均打平时，才取靠后的声明。[Selectors · Specificity](https://www.w3.org/TR/selectors-4/#specificity-rules)

**复现**　把 `:where(#weight-target)` 改为 `#weight-target`，文字从藏青变成暗红。然后取消最后一条 `.order-probe` 的 `border-bottom-style: solid`，下边框恢复点线。后一个动作只影响简写 `border-bottom` 展开的三个长属性中的样式，颜色和宽度仍生效。[实验 · 优先级与源码顺序](../examples/01.html#specificity)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/01.html#specificity)）

## 没有胜出值时

### 继承是按属性决定的

`color` 默认继承父元素的计算值；`padding-left` 的默认行为取初始值 `0`。`inherit` 显式取父元素的计算值，`unset` 对可继承属性取继承值，对其他属性取初始值。先在子元素上完成层叠，再决定是否继承，父选择器再具体也不会参与子元素自身的优先级比较。[CSS Cascade · Inheritance](https://www.w3.org/TR/css-cascade-5/#inheriting) · [CSS Cascade · Explicit Defaulting](https://www.w3.org/TR/css-cascade-5/#defaulting-keywords)

**复现**　父元素文字藏青、左内边距 18px；三个子元素分别沿用默认行为、显式继承内边距、对颜色和内边距设 `unset`。核对子元素自己的左内边距为 `0 / 18 / 0px`，文字全是藏青。把父级改成 30px，三个子元素整体右移，只有中间那个子元素自身的内边距也变为 30px。[实验 · 默认与显式继承](../examples/01.html#inheritance)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/01.html#inheritance)）

### 恢复默认时，该回退到哪一级

| 写法 | 对本例的 `padding-left` 做了什么 | 默认浏览器配置下的结果 |
| --- | --- | --- |
| `32px` | 取 `application` 层的声明 | 32px |
| `revert-layer` | 撤去当前层对该属性的贡献，在更低优先层取值 | `framework` 层的 12px |
| `revert` | 从作者来源回退，重新查找用户与浏览器来源 | 普通 `div` 左内边距 0px |
| `initial` | 直接取属性定义的初始值 | 0px |

**复现**　对照四条竖线到文字的距离。取消第二行的 `revert-layer` 会露出当前层的 32px；保留该关键字、修改 `framework` 层的 12px，则只有第二行随之变化。`revert` 和 `initial` 在这里恰好都得到零，取值途径各有不同。[实验 · 回退与初始值](../examples/01.html#resets)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/01.html#resets)） · [CSS Cascade · Explicit Defaulting](https://www.w3.org/TR/css-cascade-5/#defaulting-keywords)

## 合上笔记再答

1. `/inventory` 与 `/orders` 都返回 500，为何只有外层一行出现边框？仅改一个组合符，怎样让两行都匹配？
2. 作者样式表的两个具名层中各有一条规则。什么条件下应该先查层顺序，什么条件下才计算选择器优先级？
3. 父元素的左内边距变大后，所有子节点都向右移。怎样分辨是父盒移动了内容区域，还是子元素继承了内边距？

<details>
<summary>展开核对</summary>

1. `>` 要求 `li` 的直接父节点就是根列表。换成后代组合符（空格），两个满足属性条件的后代都匹配。
2. 两条声明作用于同一元素和属性、来源和重要性相同时先查层顺序；落在同一层等上游条件相同后才比优先级。重要声明的层顺序反转。
3. 在盒模型面板分别选中父子元素。父的内边距会移动其内容区域，子的 `padding-left` 可能仍为 0。给子元素显式设置 `inherit` 后再核对其自己的计算值。

</details>

[返回目录](../README.md) · [下一章 · 值与盒模型](02-values-box.md)
