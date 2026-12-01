# 07 · 绘制与动效

日志页里的一条进度条可以同时涉及三个问题：它占多大空间，浏览器把它画在哪里，状态切换期间经过哪些中间值。分别观察这三件事，就能解释“条变短了，旁边的文字却没动”。

### 1. 多层背景按什么顺序覆盖？

打开[背景实验](../examples/07.html#background)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/07.html#background)）。左侧是绿色竖条，上方是金色横条。先预测左上角应当是什么颜色，再勾选开关。初始交叠处为绿，交换后为金，右下角始终是米白色。

逗号分隔的第一张背景图最靠近读者。实验给两张单色渐变分别指定尺寸，关闭平铺，共用左上角原点；底层的 `background-color` 会从图像没有覆盖的区域透出。调试时可在 Styles 中把 `background-repeat: no-repeat` 暂时取消，观察两块区域为何消失。[W3C · 多层背景](https://www.w3.org/TR/css-backgrounds-3/#layering)

### 2. 为什么标签挡住了隔壁的文字？

打开[变换实验](../examples/07.html#transform)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/07.html#transform)）。给 A 应用 `transform: translateX(36px)` 前，记下 B 与虚线框的位置。勾选开关，A 向右移动 36 个 CSS 像素，B 和虚线框停在原处。

浏览器先布置 Flex 项，再对 A 的绘制结果应用坐标变换。想给 B 腾出空间，要改布局参数，例如 `gap`；想让标签暂时离开原位，则可以改 `transform`。在本例中将平移改成 `translateX(50%)`，位移会随 A 自身参考框的宽度变化。[W3C · Transform rendering model](https://www.w3.org/TR/css-transforms-1/#transform-rendering)

### 3. 什么时候会发生过渡？

打开[过渡实验](../examples/07.html#transition)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/07.html#transition)）。在没有开启减少动态效果的环境中，勾选开关并等待，再取消。两次变化各用 800ms；横条左端固定，右端移动。尝试把持续时间改成 `0s` 再切换，终点相同，中间过程消失。

```css
.fill { transform-origin: left; transform: scaleX(.25); }
#transition .fill { transition: transform 800ms linear; }
#full:checked ~ .meter .fill { transform: scaleX(1); }
```

负责产生状态差异的是 `:checked` 对应的规则。过渡指定在哪个属性上、用多长时间、按什么节奏在旧值和新值间插值。把过渡写在两种状态都匹配的基础规则上，进入与退出都能观察到。[W3C · CSS Transitions](https://www.w3.org/TR/css-transitions-1/#transitions)

### 4. 怎样表示“先越过终点，再回落”？

打开[关键帧实验](../examples/07.html#animation)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/07.html#animation)）。勾选“确认事件”。在默认动态效果下，标记从 0 移到 64px，再回到 32px，全程 1.6 秒。进入 Styles，把 `forwards` 改成 `none`，取消再勾选。结束时，状态仍为“已确认”，标记回到原位。

`@keyframes` 定义 0%、50%、100% 三个时刻。此例播放一次，`animation-fill-mode: forwards` 使结束后的样式继续取最后关键帧的值。取消勾选会移除动画声明；业务状态来自复选框，因此可以独立于动画表达。[W3C · 关键帧](https://www.w3.org/TR/css-animations-1/#keyframes) · [结束后的填充](https://www.w3.org/TR/css-animations-1/#animation-fill-mode)

### 5. 减少动态效果时，怎样保留状态变化？

打开[用户偏好实验](../examples/07.html#reduce)（[在线运行](https://builtbychance.github.io/css-notes-for-backend/examples/07.html#reduce)）。在 Chrome DevTools 命令菜单中输入 `Show Rendering`，找到 `prefers-reduced-motion`，先模拟 `no-preference`，再模拟 `reduce`。每次都切换“任务已完成”。前者 1.2 秒后填满，后者立即填满。也可以切换操作系统的减少动态效果设置，再返回实验。

```css
@media (prefers-reduced-motion: reduce) {
  #reduce .fill { transition: none; }
}
```

媒体查询反映用户偏好。静态终点仍然属于选中规则，取消过渡只影响到达终点的过程。对于关键帧实验，还要明确写出静态终点，因为原本的终点由动画提供。[W3C · prefers-reduced-motion](https://www.w3.org/TR/mediaqueries-5/#prefers-reduced-motion) · [Chrome · 模拟媒体特性](https://developer.chrome.com/docs/devtools/rendering/emulate-css)

### 合上笔记自测

1. 把进度条的 `transform-origin` 改为 `center`，25% 的条会出现在什么位置？
2. 确认标记要在动画后永久保留 32px 的偏移，即使禁用了动画，该把终点放在哪？
3. 右下角仍然透出背景色，要让横条覆盖这个角，应先调整顺序还是横条的尺寸？

<details>
<summary>核对答案</summary>

1. 条缩到原宽的四分之一并居中，左右两端离边框一样远。
2. 把终点写进选中状态的普通样式，关键帧只负责过程。只要选中状态成立，停用动画后仍会保留终点。
3. 调整尺寸或位置。那个角落没有任何一张背景图覆盖，交换前后顺序也没有影响。

</details>

[上一章 · 文字与可访问性](06-type-accessibility.md) · [下一章 · 调试实战](08-debugging.md) · [目录](../README.md)
