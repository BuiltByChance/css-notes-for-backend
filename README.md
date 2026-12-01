# 写给后端开发者的 CSS 复习笔记

服务返回了正确的状态码，页面上的错误标签却还是灰色。给日志列加了省略号，一条超长的请求路径仍然把耗时列挤出了屏幕。这套笔记从这些现象出发，沿着浏览器选择声明、计算尺寸、排列盒子和绘制页面的顺序复习 CSS。

**[在线实验目录](https://builtbychance.github.io/css-notes-for-backend/)** · **[从第一章开始](notes/01-foundations.md)** · **[直接做排障练习](notes/08-debugging.md)**

## 阅读路线

| 章 | 笔记 | 读完后试着回答 | 配套代码 |
| --- | --- | --- | --- |
| 01 | [一条 CSS 声明如何生效](notes/01-foundations.md) | ID 选择器在什么条件下会输给类选择器？一行 CSS 写错，会影响哪些声明？ | [01.html](examples/01.html) |
| 02 | [值、单位与盒模型](notes/02-values-box.md) | 为什么 50% 高度和 10% 上内边距可能用不同的分母？为什么 `var()` 有备用值还会失效？ | [02.html](examples/02.html) |
| 03 | [正常流、定位与层叠上下文](notes/03-flow-position.md) | 固定提示相对于谁定位？为什么 `z-index: 999` 的按钮还能被盖住？ | [03.html](examples/03.html) |
| 04 | [Flex 与 Grid](notes/04-flex-grid.md) | 长 URL 如何改变列宽？两条 Flex 行能否像 Grid 那样共用列线？ | [04.html](examples/04.html) |
| 05 | [响应式布局](notes/05-responsive.md) | 同一个状态卡放进侧栏，怎样在视口不变时切换布局？ | [05.html](examples/05.html) |
| 06 | [文字、方向与可访问性](notes/06-type-accessibility.md) | 如何让错误状态在低对比度、键盘操作和长文本场景下仍可辨认？ | [06.html](examples/06.html) |
| 07 | [绘制与动效](notes/07-paint-motion.md) | 为什么标签平移后邻居的位置不动？启用减少动态效果时怎样保留完成状态？ | [07.html](examples/07.html) |
| 08 | [请求监控页排障](notes/08-debugging.md) | 如何用获胜声明、几何测量、轨道线和滚动宽度定位四个实际故障？ | [08.html](examples/08.html) |

## 跑一次实验

在线可从实验目录直接跳到具体知识点。本地可下载仓库 ZIP 并解压，或运行下面的命令，然后用浏览器打开根目录的 `index.html`。实验样式、数据和图片都随仓库提供，无需安装依赖。

```sh
git clone https://github.com/BuiltByChance/css-notes-for-backend.git
cd css-notes-for-backend
```

例如打开第 08 章的「为什么 50% 占了超过一半？」。先预测绿色条的外宽，用元素检查器选中它，再在 Console 输入 `$0.getBoundingClientRect().width`。容器宽 200px 时，初始读数为 124；把 `box-sizing` 改成 `border-box` 后读数为 100。两次 CSS 声明的宽度都是 50%。[在线实验](https://builtbychance.github.io/css-notes-for-backend/examples/08.html#measured) · [推导与源码](notes/08-debugging.md)

## 用来复习

第一遍按 01–07 阅读，每个实验先写下预测，再切换控件或编辑一条声明。第二遍从第 08 章开始，先独立复现故障，把支持判断的读数或获胜规则记下来，再看解释。隔几天用章末自测重做算错的题。每个知识点的「在线运行」链接直接打开对应实验；旁边的相对链接在 GitHub 上显示源码，在本地指向同一份 HTML。

| 看到的现象 | 优先检查 | 回看 |
| --- | --- | --- |
| 想要的声明没有效果 | 检查实际 DOM，查看是否匹配、被覆盖或值无效 | [第 01 章](notes/01-foundations.md) |
| 声明生效，测量值不符 | 查百分比的参照、内容宽、内边距、边框及可用空间 | [第 02 章](notes/02-values-box.md) |
| 浮层遮挡、吸顶提前结束 | 找包含块、滚动祖先和共同的层叠上下文 | [第 03 章](notes/03-flow-position.md) |
| 长值撑破窄屏 | 查轨道或子项的最小尺寸，再查内容的换行机会 | [第 04 章](notes/04-flex-grid.md) · [第 06 章](notes/06-type-accessibility.md) |
| 侧栏、手机或用户偏好下表现不同 | 对照视口、查询容器与模拟的媒体特性 | [第 05 章](notes/05-responsive.md) · [第 07 章](notes/07-paint-motion.md) |

## 资料依据

各节末尾链接到相应规则的定义。CSS 按模块发布，查一个属性时可先读定义表里的初始值、继承性和百分比参照，再看算法里的例外条件。W3C 技术报告和 CSSWG 编辑草案在页首注明发布状态；HTML 接入依据 WHATWG，文字对比度依据 WCAG，开发者工具操作依据浏览器厂商文档。[W3C CSS 模块索引](https://www.w3.org/Style/CSS/current-work) · [WHATWG HTML](https://html.spec.whatwg.org/) · [WCAG 2.2](https://www.w3.org/TR/WCAG22/) · [Chrome DevTools](https://developer.chrome.com/docs/devtools/css/reference)
