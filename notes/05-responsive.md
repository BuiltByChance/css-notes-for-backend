# 05 · 响应式布局：找出尺寸的参照物

服务概览在整页里放得下两个指标，放进侧栏却可能只够放一个。先确定要测量的是浏览器视口、组件插槽还是图片自身。确定参照物之后，才能决定规则写在哪里。

打开本地实验页，在 Chrome 或 Edge 的开发者工具里开启设备工具栏。所有宽度均以 CSS 像素计。媒体查询和流式尺寸实验使用「跟随设备宽度」配置。 [实验页](../examples/05.html) · [Chrome DevTools 设备模拟说明](https://developer.chrome.com/docs/devtools/device-mode)

### 1. 移动布局视口决定页面起初有多宽

手机浏览器为了呈现原本为桌面设计的网页，可以先按较宽的布局视口排版，再把整页缩小。常见的移动端配置让初始布局宽度跟随设备在当前方向上的 CSS 像素宽度，初始缩放为 1，并保留用户放大的能力。 [CSS Viewport 1 · Viewport meta element](https://drafts.csswg.org/css-viewport/#viewport-meta) · [Google web.dev · Set the viewport](https://web.dev/articles/responsive-web-design-basics#viewport)

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

选中一部约 390px 宽的模拟手机并刷新。点击「跟随设备宽度」，预测第一节的视口读数，再切换到「固定为 980px」。第二种配置有意设置明确的对照值。在手机模拟下，前者应接近所选设备宽度，后者约为 980，页面也会缩小。同一手机可能因此命中桌面用的宽度查询。桌面窗口的行为不能代替这次手机模拟。 [实验：两种 viewport 配置](../examples/05.html#viewport)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/05.html#viewport)）

### 2. 媒体查询控制整页断点

宽度媒体查询读取视口。以一列作为默认，达到内容能并排展示的阈值时再覆盖列定义。`min-width` 包含端点，因此只需维护一个边界。 [Media Queries 4 · width](https://www.w3.org/TR/mediaqueries-4/#width)

```css
.metric-list { display: grid; grid-template-columns: minmax(0, 1fr); }
@media (min-width: 640px) {
  .metric-list { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
```

在设备工具栏的自定义尺寸模式中输入 639px，观察两个指标上下排列；改成 640px，观察它们并排。固定在 640px 后，即使下一项实验中的插槽变窄，这两个指标仍应并排。控制台执行 `matchMedia("(min-width: 640px)").matches` 可区分「条件未满足」与「条件满足后样式被覆盖」。 [实验：639px 和 640px](../examples/05.html#media)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/05.html#media)）

### 3. 容器查询让卡片响应自己的插槽

外层插槽声明名字和查询类型，内层卡片声明布局。在水平书写模式下，`inline-size` 允许查询插槽的横向尺寸。求值时，从待应用规则的元素向上找名称和能力都匹配的祖先。 [CSS Conditional Rules 5 · Creating query containers](https://drafts.csswg.org/css-conditional-5/#container-type) · [Container queries](https://drafts.csswg.org/css-conditional-5/#container-rule)

```css
.card-slot { container: service / inline-size; }
.service-card { display: grid; grid-template-columns: minmax(0, 1fr); }
@container service (min-width: 320px) {
  .service-card { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
```

保持视口宽度固定。默认插槽宽 240px，两个指标应上下排列；勾选复选框让插槽加宽到 360px，指标应并排。若把 `container` 从插槽移到卡片本身，卡片要匹配这条规则时找不到符合条件的祖先，会退回一列。 [实验：只改变插槽宽度](../examples/05.html#container)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/05.html#container)）

### 4. 用 clamp() 连接两个极限

`clamp(下限, 首选值, 上限)` 的结果等于 `max(下限, min(首选值, 上限))`。实验里 `20vw` 取视口宽度的五分之一。下表三点分别落在下限、流式区间、上限。 [CSS Values 4 · Comparison functions](https://www.w3.org/TR/css-values-4/#comp-func)

```css
.fluid-bar { width: clamp(72px, 20vw, 144px); }
```

| 视口宽度 | 首选值 | 最终宽度 |
| --- | --- | --- |
| 320px | 64px | 72px |
| 600px | 120px | 120px |
| 900px | 180px | 144px |

逐个输入这三个宽度，用绿条下方的读数核对预测。再从 500px 调到 505px，条宽应从 100px 变为 101px。区别在于，媒体查询可以改变列数这样的离散结构，`clamp()` 可以让一个尺寸在边界内连续变化。 [实验：量取绿条宽度](../examples/05.html#clamp)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/05.html#clamp)）

### 5. 分开处理图片盒子的尺寸和盒内内容

当图片有固有比例时，给定宽度、保持 `height: auto`，高度可以从比例求得。若设计指定了固定大小的缩略图框，则用 `object-fit` 决定原图在框内如何缩放。`contain` 保留全部内容，`cover` 填满框并裁掉多余部分。 [CSS Images 3 · Object sizing](https://www.w3.org/TR/css-images-3/#sizing) · [object-fit](https://www.w3.org/TR/css-images-3/#the-object-fit)

```css
.natural { width: 120px; max-width: 100%; height: auto; }
.contain, .cover { width: 120px; height: 120px; }
.contain { object-fit: contain; }
.cover   { object-fit: cover; }
```

原图为 240 × 120。先遮住图片猜测哪些还能看到两端圆点。第一张按固有比例缩到 120 × 60；第二张的图框为 120 × 120，画面仍为 120 × 60，上下各留 30px；第三张画面缩放为 240 × 120 后居中，两侧各被裁去 60px。用 DevTools 将第三张的 `object-fit` 从 `cover` 改为 `contain`，圆点应重新出现，而图框尺寸保持 120 × 120。 [实验：三个图框中的边缘标记](../examples/05.html#image-fit)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/05.html#image-fit)）

### 合上笔记自测

1. 同一窗口里的侧栏和主栏要分别决定卡片列数，阈值应写在哪种规则里？声明查询容器的是哪个元素？
2. 视口宽 720px 时，绿条宽多少？再宽 1px 会怎样？
3. 展示不能裁边的仪表盘截图，又必须使用正方形预览框，用什么设置？剩余空间出现在哪里？

<details>
<summary>核对答案</summary>

1. 各插槽建立可查询的祖先容器，在 `@container` 中按其内容宽度设置后代卡片的列数。
2. 两次都为 144px。720px 时首选值等于上限，721px 时首选值超过上限。
3. 图框定宽高，图片用 `object-fit: contain`。若截图比正方形更宽且使用默认居中位置，上下各留等量空白。

</details>

[返回总目录](../README.md)
