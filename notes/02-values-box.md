# 02 · 从声明的值算出盒子尺寸

日志窗口写了 `width: 150px`，为什么尺子量到 180px？先分清**单位参照谁**和**宽度量到哪一层**。样式表给出声明，层叠和默认规则决定指定值，浏览器计算能提前确定的量，布局再利用包含块等信息求使用值。比如 `width: 50%` 在父容器布局之前就可以参与层叠，具体像素宽还要等参照尺寸确定。[CSS Cascade · Value Processing](https://www.w3.org/TR/css-cascade-5/#value-stages)

**实验方法**　打开 `examples/02.html`，在开发者工具中选中色条或盒子，查看 Computed 页和盒模型图。也可以在选中元素后用控制台的 `$0.getBoundingClientRect().width` 读取边框盒宽度。以下数值都以 CSS 像素计，页面把根字号固定为 16px 以方便复算。

## 先确定参照值

### px、em、rem

`px` 是 CSS 长度单位；缩放与屏幕密度会影响设备像素的映射。`em` 用于普通宽度时参照元素自身字号，用在本元素的 `font-size` 上时参照父字号。`rem` 在本章色条中参照根元素的字号。[CSS Values · Relative Lengths](https://www.w3.org/TR/css-values-4/#relative-lengths) · [CSS Values · Absolute Lengths](https://www.w3.org/TR/css-values-4/#absolute-lengths)

```css
html { font-size: 16px; }
.unit-group { font-size: 20px; }
.em-ruler { font-size: 1.5em; width: 4em; }
.rem-ruler { width: 4rem; }
```

**复现**　先计算两根色条的宽度再测量。第一根是 `20 × 1.5 × 4 = 120px`，第二根是 `16 × 4 = 64px`。将容器字号改为 24px，结果变成 144px 和 64px。组件间距要随组件自身字号缩放时，此差异可以直接观察。[实验 · 字号与长度](../examples/02.html#units)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/02.html#units)）

### 百分比要查具体属性

水平书写模式下，本实验普通流子块的 `width: 50%` 以包含块的内容宽为参照，`height: 50%` 以包含块已确定的高度为参照；`padding-top: 10%` 以包含块的**宽度**为参照。读规范属性表中的 **Percentages** 一行，可知道分母是什么。普通流中，父高度依赖内容时，百分比高度的表现也可能随之变化。[CSS Sizing · Percentage Sizing](https://www.w3.org/TR/css-sizing-3/#percentage-sizing) · [CSS 2 · Padding properties](https://www.w3.org/TR/CSS22/box.html#padding-properties)

**复现**　父盒 200 × 80px，子盒为 `content-box`，没有边框。预测并测量子盒内容宽高 `100 × 40px`，上内边距 `20px`，边框盒高 `60px`。只把父宽改成 240px，子盒内容宽增至 120px，内容高仍为 40px，上内边距增至 24px。[实验 · 三种百分比](../examples/02.html#percentages)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/02.html#percentages)）

### 混合单位与上下限

`calc(50% - 8px)` 把相对长度与固定留白放在同一表达式里。书写加减时，运算符两边要留空格。`clamp(64px, 50%, 96px)` 先求中间的理想值，再用给定范围约束它。两条声明都保留对容器尺寸的依赖，容器改变后布局会重新求值。[CSS Values · Mathematical Expressions](https://www.w3.org/TR/css-values-4/#math)

**复现**　选择页面的三个轨道宽度，核对上轨和下轨的测量值。以 224px 为例，理想值 112px 超过上限，上轨只取 96px；下轨则为 `112 − 8 = 104px`。[实验 · calc 与 clamp](../examples/02.html#math)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/02.html#math)）

| 轨道宽度 | `clamp(64px, 50%, 96px)` | `calc(50% - 8px)` |
| --- | --- | --- |
| 96px | 64px | 40px |
| 160px | 80px | 72px |
| 224px | 96px | 104px |

## 用自定义属性传递值

普通的未注册自定义属性以 `--` 开头，参与层叠，默认继承，名称区分大小写。可以在租户容器设默认值，再在某个实例上覆盖。`var(--quota-width, 60px)` 会在该变量缺失或具有保证无效值时选取 `60px`。当变量存在时，会把它的值代入最终的属性，再由该属性检查类型。[CSS Variables · Custom Properties](https://www.w3.org/TR/css-variables-1/#defining-variables) · [CSS Variables · var()](https://www.w3.org/TR/css-variables-1/#using-variables)

```css
.tenant { --quota-width: 90px; }
.tenant-custom { --quota-width: 120px; }
.tenant-invalid { --quota-width: tomato; }
.quota-meter {
  width: 36px;
  width: var(--quota-width, 60px);
}
```

**复现**　四个块级进度条的轨道都宽 200px。依次测量无配置、继承、局部覆盖、错误类型这四根色条，结果是 `60 / 90 / 120 / 200px`。第四条里的 `tomato` 可以存进未注册自定义属性，却无法赋给 `width`。等替换时发现语法无效，层叠已经结束，前一条 `width: 36px` 也不会重新入选。此处 `width` 为非继承属性，最终取初始值 `auto`，块盒铺满 200px 容器。取消 `.tenant-invalid` 的变量声明，宽度回到继承得到的 90px。[实验 · var 替换前后](../examples/02.html#variables)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/02.html#variables)） · [CSS Variables · Invalid Variables](https://www.w3.org/TR/css-variables-1/#invalid-variables)

## 盒子的边界、间距与溢出

### content-box 和 border-box

从内向外依次是内容、内边距、边框、外边距。`content-box` 将指定宽度用于内容区域；`border-box` 将指定宽度用于边框盒，扣除内边距与边框后才是内容宽。外边距始终在边框之外。若内边距和边框总量已超过指定宽，内容宽最低为零，边框盒也可能撑大。[CSS 2 · Box dimensions](https://www.w3.org/TR/CSS22/box.html#box-dimensions) · [CSS Sizing · box-sizing](https://www.w3.org/TR/css-sizing-3/#box-sizing)

**复现**　两盒均设宽 150px、左右内边距各 12px、左右边框各 3px，以及左右外边距各 10px。第一盒的边框盒宽是 `150 + 2 × (12 + 3) = 180px`；第二盒的内容宽是 `150 − 2 × (12 + 3) = 120px`。把边框增到 5px，边框盒宽分别变成 **184px** 与 **150px**。在盒模型图中着重核对边框盒，然后核对外边距。[实验 · 两种尺寸口径](../examples/02.html#box-sizing)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/02.html#box-sizing)）

### 为什么相邻两行的 margin 没有相加

在本例普通块布局中，两个同级、在流内的块，其相邻垂直外边距符合折叠条件。两个正数取较大者；含负值时，用最大的正外边距加上最负的外边距，全部为负则取最负值。同样两项作为 Flex 项目时，项目之间的外边距不会折叠。[CSS 2 · Collapsing margins](https://www.w3.org/TR/CSS22/box.html#collapsing-margins) · [CSS Flexbox · Flex Item Margins](https://www.w3.org/TR/css-flexbox-1/#item-margins)

**复现**　第一项底部外边距 24px，第二项顶部外边距 12px。普通块布局的间隙是 24px，纵向 Flex 是 36px。把 12px 改为 32px，再测为 32px 与 56px。要读出两个边框之间的实际间隙，在控制台执行以下表达式，同一次测量即可比较两组。[实验 · 外边距折叠](../examples/02.html#collapse)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/02.html#collapse)）

```js
Array.from(document.querySelectorAll(".gap-stack"), (stack) => {
  const [first, second] = stack.children;
  return second.getBoundingClientRect().top - first.getBoundingClientRect().bottom;
});
```

### overflow 要和可用空间一起看

在本例的垂直方向，六行日志共占 132px；`max-height: 66px` 使得后三行初始时落在可视区域之外，`overflow: auto` 允许滚动到这些内容。系统可能只在滚动过程中显示滚动条，因此应核对实际可滚动距离。[CSS Overflow · Managing Overflow](https://www.w3.org/TR/css-overflow-3/#overflow-properties)

**复现**　先滚到最后的 `DONE`。在元素面板选中 `.log-window`，控制台执行 `[$0.clientHeight, $0.scrollHeight]`，预期 `[66, 132]`。勾选“解除 66px 高度上限”，结果变为 `[132, 132]`。两次都是 `overflow: auto`，第二次的容器随内容增高，已经没有垂直滚动距离。[实验 · 限高的日志窗口](../examples/02.html#overflow)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/02.html#overflow)）

## 合上笔记再答

1. 根字号改为 18px、容器字号仍为 20px，第一组两根色条各多宽？
2. 为什么 `color: 12px` 之后可沿用前一条颜色，而 `width: var(--quota-width, 60px)` 代入 `tomato` 后没有沿用前一条宽度？
3. 页面显示 180px 宽的卡片，接口配置返回的是 150。需要从浏览器读取哪三个部分验证差值？

<details>
<summary>展开核对</summary>

1. 第一根为 120px，自身字号仍是 30px。第二根为 `4 × 18 = 72px`。
2. 前者在筛选合法声明时即可丢弃。后者在层叠之后的计算值阶段才暴露类型错误，浏览器此时按继承或初始行为处理该属性。
3. 读取内容宽、左右内边距、左右边框，并确认 `box-sizing`。本例 150px 内容宽加 24px 内边距和 6px 边框正好 180px。

</details>

[上一章 · 声明如何生效](01-foundations.md) · [返回目录](../README.md)
