---
知识点: 前端基础 HTML CSS
层级: 基础
适用版本: 通用
更新日期: 2026-12-31
关联:
  - 工程实践知识点地图
  - 前端开发
标签:
  - 前端
  - 原理
---

# 前端基础：HTML 与 CSS

## 语义化 HTML

- 用对标签：`<header>` / `<nav>` / `<main>` / `<article>` 而不是满屏 `<div>`；SEO 和无障碍都靠它。
- 表单：`<label for>` 关联 input，点文字就能聚焦；`required` / `type="email"` 原生校验先用。

## 盒模型

```
| margin | border | padding | content |
```

- `box-sizing: border-box` 全局设上，宽高含 padding 不含 margin，心智负担减半。
- 外边距塌陷：父子 margin 合并，用 `overflow: hidden` 或 padding 隔开。

## 布局：Flex 与 Grid

一维布局用 Flex，二维布局用 Grid，选错布局方式是很多样式问题的根源。

```mermaid
flowchart TD
    A{布局是几维}
    A --> B[一维 Flex 导航栏 表单行]
    A --> C[二维 Grid 卡片墙 仪表盘]
    B --> D[flex 1 等分]
    C --> E[grid place-items center 居中一行搞定]
```

```css
.container { display: flex; gap: 12px; }
.item { flex: 1; }                                    /* 等分 */
.center { display: grid; place-items: center; }       /* 居中一行搞定 */
```

- 一维布局用 Flex（导航栏、表单行），二维用 Grid（卡片墙、仪表盘）。
- `flex: 1` 是 `flex-grow: 1` 的缩写，别和 `flex-basis` 搞混。

## 定位

- static / relative / absolute / fixed / sticky；absolute 找"最近的非 static 祖先"。
- `z-index` 只在定位元素上生效，层叠上下文是坑源。

## 响应式

```css
@media (max-width: 768px) { .sidebar { display: none; } }
```

- 移动优先：先写小屏，再 `@media (min-width)` 往上加。
- 单位：`rem` 跟根字体，`vw/vh` 跟视口；别再满屏 px。

## 层叠与特异性（样式"不生效"先查这个）

样式不生效先查特异性：权重高的赢，同权重后写的赢，调试看 DevTools 里被划掉的声明。

```mermaid
flowchart TD
    A[样式不生效] --> B{比权重}
    B --> C[行内样式大于 ID 大于类 大于元素]
    B --> D[important 压过一切 能不用就不用]
    C --> E[同权重后写的赢 不同权重再靠后也赢不了]
    E --> F[DevTools 看被划掉的声明 一眼看出谁赢了]
```

- 权重：行内样式 > ID > 类/属性/伪类 > 元素/伪元素；`!important` 压过一切（能不用就不用，盖上去就再也盖不下来）。
- 同权重后写的赢；不同权重再靠后也赢不了——"后面的样式没生效"九成是特异性不够，不是没加载。
- 调试：浏览器 DevTools 看被划掉的声明，一眼看出谁赢了。

## 现代 CSS（2024+ 可放心用）

- CSS 变量：`:root { --primary: #1677ff; }`，换肤/暗黑模式不用改每处颜色。
- `:has()`：父选择器终于有了，`.card:has(img)` 选中"带图的卡片"。
- Container Queries：`@container (min-width: 400px)`，组件按自己宽度响应，不再只看视口——同一张卡片复用到侧边栏和主区不用写两套。
- `aspect-ratio: 16/9`：图片/视频占位防抖动，一行搞定。

## 和前端开发笔记的分工

- 这篇是"地基"（标签 / 盒模型 / 布局）；框架、构建、联调见 [工程实践/前端/前端开发.md](工程实践/前端/前端开发.md)；DOM 操作与 JavaScript 语言本身见 [开发语言/JavaScript.md](开发语言/JavaScript.md)。

## 基础知识补强

### 核心概念与术语

- HTML 是标记语言不是编程语言：它只描述「这是什么内容」，没有逻辑，逻辑归 JS，样子归 CSS。
- 元素 = 开始标签 + 内容 + 结束标签；少数元素没有结束标签（img、br、input、meta 等），叫空元素。
- 属性写在开始标签里给元素加信息：全局属性如 id、class、title、data-*，以及各标签专属的 href、src、alt 等。
- id 全页唯一、给单个元素用；class 可复用、给一类元素用，CSS 里主要靠 class 选人。
- 块级元素独占一行、可设宽高（div、p、h1–h6、ul、section）；行内元素只占内容宽度、宽高不听使唤（span、a、strong、em）。
- 行内块（inline-block）是中间态：不独占一行，但能设宽高，img 和 button 天生接近这种行为。
- 文档流（normal flow）：元素按 HTML 书写的先后顺序自上而下、由左到右排布，定位和浮动都是在「脱离或偏移」这个默认秩序。
- 层叠（cascade）：多条样式打架时决定谁赢的规则总称，来源、特异性、书写顺序都是它的组成部分。
- 继承：部分属性（字体、颜色、行高这类文字属性）会从父元素传给子元素，布局类属性（宽高、边距）不继承。
- 视口（viewport）：浏览器里实际显示页面的那块区域，移动端要靠 meta 标签告诉浏览器按设备宽度算。
- 相对单位都是「相对某个参照物」：em 相对父元素字号，rem 相对根元素字号，% 多数情况相对父元素对应尺寸。
- 伪类是元素的状态选择器（:hover 悬停、:focus 聚焦、:first-child 第一个孩子），伪元素是造一个不存在的子元素（::before、::after）。

### 基础语法与用法

一份完整 HTML 文档的骨架（所有页面都是这个结构）：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>页面标题</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header><h1>站点名</h1></header>
  <main>
    <p>正文段落，<a href="/list">去列表页</a></p>
    <img src="cover.png" alt="封面图">
  </main>
  <script src="app.js"></script>
</body>
</html>
```

- `<!DOCTYPE html>` 是文档类型声明，不是标签，少了它浏览器会进怪异模式，布局各种不一致。
- charset 必须放在 head 最前面，否则中文可能乱码；viewport 那行是移动端适配的前提。
- link 引 CSS 放 head（样式先到位再渲染），script 放 body 末尾（别挡住内容渲染）。

最常用的结构标签组合：

```html
<ul>
  <li>无序列表项</li>
  <li>导航菜单就是它加样式</li>
</ul>
<ol><li>有序列表，自带序号</li></ol>

<table>
  <tr><th>姓名</th><th>年龄</th></tr>
  <tr><td>林溯</td><td>28</td></tr>
</table>

<form action="/save" method="post">
  <label for="n">姓名</label>
  <input id="n" name="name" type="text" required>
  <input type="email" name="email" placeholder="邮箱">
  <input type="checkbox" name="ok"> 已确认
  <select name="city">
    <option value="sz">深圳</option>
    <option value="bj">北京</option>
  </select>
  <textarea name="memo" rows="3"></textarea>
  <button type="submit">提交</button>
</form>
```

- 表单提交时发给后端的是 input 的 name 和值，id 只是给 label 和 JS 用的，别把两者搞混。
- a 标签的 href 为空或写 `#` 会跳回顶部，纯占位时别乱用。

CSS 的语法解剖，一条规则就三部分：

```css
/* 选择器 { 属性: 值; 属性: 值; } */
.card .title {            /* 后代选择器：.card 里面的 .title */
  color: #333;            /* 十六进制颜色，也可 rgb() / 颜色名 */
  font-size: 16px;
  line-height: 1.5;       /* 行高用无单位数字，表示字号的倍数 */
}
#main > p { margin: 8px 0; }   /* > 只选直接子元素，不含孙辈 */
a:hover { color: red; }       /* 状态伪类 */
li:first-child { font-weight: bold; }
input[type="email"] { border: 1px solid #ccc; }  /* 属性选择器 */
```

文字与颜色的基础设置：

```css
body {
  font-family: "Microsoft YaHei", sans-serif;  /* 从前往后找可用字体 */
  font-size: 16px;
  color: rgba(0, 0, 0, 0.85);   /* rgba 多一个透明度通道 */
  text-align: left;
}
.hidden { display: none; }          /* 彻底不占位 */
.invisible { visibility: hidden; }  /* 看不见但占着位置 */
.fade { opacity: 0.5; }             /* 半透明，位置和点击都在 */
```

### 关键机制速览

- 浏览器读 HTML 是流式的：边下载边解析边渲染，所以样式和脚本的摆放位置直接决定用户先看到什么。
- CSS 选择器是从右往左匹配的：`.card .title` 先找全页的 .title 再往上验祖先，理解这点就懂为什么选择器别写太长串。
- 继承只传「文字类」属性：给 body 设字体颜色全页生效，给 body 设 border 不会每个子元素都有边框——想全有就用 * 或逐个设。
- display 决定元素的排布身份：同一个元素改 display 就能换行为，布局问题先查 display、再查宽高、最后查定位。
- 百分比宽高的大多数参照是父元素，但 height 的 % 要求父元素有明确高度，否则算不出来，这是「height: 50% 没效果」的根源。
- 颜色的四种写法等价：颜色名、#十六进制、rgb()、rgba()/hsl()，选团队顺手的统一用，新代码优先十六进制或 rgba。
- 外边距在垂直方向会「穿透和合并」，水平方向不会；这是文档流的固有规则，不是 bug，理解后用 padding 或边框隔断即可（原文已有解法）。

### 新手易错点

- 标签不闭合或嵌套交叉：`<p><div></div></p>` 这类块级套进 p 会被浏览器自动拆开，结构和预期不一致，用校验工具先扫一遍。
- 把 id 当 class 反复用：一个 id 出现多次，JS 取元素和 CSS 权重都会出怪事，复用的样式一律用 class。
- img 不写 alt、宽高：图挂了页面一片空白无提示，布局还跟着跳；alt 是给加载失败和读屏软件的最后交代。
- 单位随手混：给字体用 px、给布局也全 px，换屏幕尺寸就全乱；字号和间距走 rem，容器走 % 或弹性布局。
- 选择器写得过长过细：`body div ul li a` 这种链一改结构全废，用一个语义 class 就能解决。
- 用空格和空行硬凑版式：换个窗口宽度就散架，位置关系交给布局属性表达，别用 &nbsp; 和 br 拼页面。
- 样式「没生效」先怪缓存：先用 DevTools 看元素实际命中的规则（原文层叠一节），九成是权重或选择器没选中。
- button 放在 form 里没写 type：默认是 submit，点一下就提交表单刷新页面，纯点击按钮要写 type="button"。

## 实战案例

以下两则只用原文已给出的写法与数字，不引入原文之外的事实。

### 案例一：后面写的样式没生效

现象：后面补了一条样式，页面上毫无变化，以为样式文件没加载。

排查：先查层叠与特异性——用浏览器 DevTools 看被划掉的声明，一眼看出谁赢了。权重是行内样式大于 ID，大于类、属性、伪类，大于元素、伪元素；同权重后写的赢，不同权重再靠后也赢不了。

结论：「后面的样式没生效」九成是特异性不够，不是没加载。`!important` 能压过一切，但能不用就不用，盖上去就再也盖不下来。

### 案例二：外边距塌陷叠加高度百分比失效

现象：父子元素之间的 margin 合并成了一个，子元素上写的 `height: 50%` 也没效果，布局和预期差了一大截。

排查：外边距在垂直方向会「穿透和合并」，水平方向不会，这是文档流的固有规则，不是 bug；隔开办法是用 `overflow: hidden` 或 padding 隔开。`height: 50%` 没效果是另一个原因：百分比高度要求父元素有明确高度，否则算不出来。

结论：两个问题分开修——margin 塌陷用 padding 或边框隔断，百分比高度先给父元素明确高度。位置关系交给布局属性表达，别用空格和空行硬凑版式。

## 小技巧与冷知识

【小技巧】块级元素想水平居中，用 `margin: 0 auto`，但前提是它得有明确宽度：没写宽度的块级元素默认占满父容器，左右 margin 都是 0，auto 没有可分配的剩余空间。`width: 600px; margin: 0 auto;` 才是完整写法；只写 margin 不写宽度，居中永远不生效，排障先看宽度在不在。

【小技巧】图片别让它撑破容器：一行 `img { max-width: 100%; height: auto; }` 全站通用，图片再大也不会超出父容器，高度按比例自适应不变形。原文的 `aspect-ratio` 是防占位抖动，这招是防溢出；两者配合用——占位不抖、尺寸不爆，尤其用户上传的图片尺寸不可控时最管用。

【小技巧】`line-height` 写无单位数字和写固定值，继承行为完全不同：`line-height: 1.5` 传给子元素的是倍数，子元素按自己的字号乘 1.5；写成 `line-height: 24px`，子元素继承的是算好的 24px，大字号的子元素行高会被压扁。原文注释只说了“无单位数字表示字号的倍数”，这条是它在继承时的真正价值——行高一律写无单位数。

【小技巧】清浮动、隔 margin 塌陷别只会 `overflow: hidden`：现代写法是 `display: flow-root`，它会让元素生成一个块格式化上下文（BFC），浮动子元素被包住、margin 不再外泄，而且不像 overflow 那样顺带裁掉超出的内容（如下拉菜单）。原文的 overflow 解法是老办法，flow-root 才是专为“建一个 BFC”准备的属性。

【小技巧】`position: sticky` 粘不住时，先查祖先有没有 `overflow: hidden`：sticky 是在最近的可滚动祖先里粘，某个祖先一旦设了非 visible 的 overflow，sticky 的粘贴范围就被锁死在那个祖先内部，滑出它就失效。原文只讲了五种定位的含义，这条是 sticky 最常见的翻车点——定位写对了、祖先的 overflow 却把它掐死了。

【冷知识】`z-index` 拼不过时，问题往往不在数字大小，而在层叠上下文：`opacity` 小于 1、`transform` 不是 none、`filter`、`will-change` 这些属性都会悄悄新建一个层叠上下文，子元素的 z-index 再大也跳不出父级这口井。原文说“层叠上下文是坑源”就是指这个——调 z-index 之前先确认两个元素是不是在同一个层叠上下文里，否则数字加到 9999 也没用。

【小技巧】键盘导航的焦点样式别用 `:focus` 一刀切：鼠标点一下就冒蓝框很丑，`a:focus-visible` 只在键盘 Tab 聚焦时显示轮廓，鼠标点击不触发。无障碍要求焦点可见，但可见不等于时时刻刻都可见；focus-visible 就是“键盘用户看得见、鼠标用户看不见”的折中，现代浏览器都支持。

【小技巧】单行文字溢出省略号要三件套齐全：`white-space: nowrap; overflow: hidden; text-overflow: ellipsis;`，缺一个都不出效果——nowrap 逼它不换行、hidden 把多余的藏起来、ellipsis 才把藏起来的部分画成省略号。只写 text-overflow 一个属性什么都不会发生，这是新手最常漏的一步；多行省略则要另外的办法，单行先把这三行背熟。

【冷知识】CSS 的名字里就有“层叠”二字：Cascading Style Sheets，1994 年由 Håkon Wium Lie 首次提出，名字点明了它的核心规则就是原文讲的层叠（cascade）；HTML 则更早，1991 年由 Tim Berners-Lee 随万维网一起发布。两个标准都比 JavaScript（1995 年）年长，所谓“前端三件套”里，JS 反而是最年轻的那个。

## 面试与自测

1. 样式“没生效”时，原文说先查什么？“后面的样式没生效”九成原因是什么？
2. 外边距塌陷是什么意思？原文给了哪两种隔开办法？
3. 一维布局和二维布局，原文分别推荐用什么？居中为什么能“一行搞定”？

### 参考答案

1. 先查层叠与特异性：权重是行内样式 > ID > 类/属性/伪类 > 元素/伪元素，`!important` 压过一切；同权重后写的赢，不同权重再靠后也赢不了。“后面的样式没生效”九成是特异性不够，不是没加载；调试用浏览器 DevTools 看被划掉的声明，一眼看出谁赢了。
2. 父子 margin 在垂直方向合并，叫外边距塌陷（水平方向不会合并）。隔开办法：用 `overflow: hidden` 或 padding 隔开；关键机制一节也提到可用 padding 或边框隔断。
3. 一维布局用 Flex（导航栏、表单行），二维用 Grid（卡片墙、仪表盘）。居中一行搞定是 `.center { display: grid; place-items: center; }`；等分则是 `.item { flex: 1; }`，注意 `flex: 1` 是 `flex-grow: 1` 的缩写，别和 `flex-basis` 搞混。

## 深化补充（2026-12-21）

### 基础知识补充

原文讲了盒模型与层叠，本节补选择器优先级的可计算规则。优先级按三元组比较：ID 选择器个数、类与属性与伪类个数、元素与伪元素个数，从高位到低位逐位比，不进位——11 个类选择器也打不过 1 个 ID。内联样式高于三元组，important 高于内联，但 important 是把问题推给下一层，滥用后只能用更强的 important 覆盖。

```mermaid
flowchart TD
    A[比较两条规则] --> B[先比 ID 个数]
    B -->|相同| C[再比类与属性个数]
    C -->|相同| D[再比元素个数]
    D -->|相同| E[后写的赢]
```

### 深化知识

**账一：优先级逐步算。** 规则甲是 1 个 ID 加 1 个类，三元组为 (1,1,0)；规则乙是 11 个类，三元组为 (0,11,0)。第一位 1 大于 0，甲赢，乙的 11 不进位。规则丙 (0,2,1) 对规则丁 (0,2,0)：前两位相同，第三位 1 大于 0，丙赢。排查「样式没生效」时把两条规则三元组写出来比，比反复加类名试错快，且能避免把优先级越抬越高、最后只能上 important。

**账二：重排成本与读写交替（明示假设）。** 读取布局属性（offsetHeight 等）会强制浏览器同步计算布局；若在循环里「读一次、写一次」交替进行，每次读都触发一次重排。假设单次重排 0.2 毫秒量级、页面有 1000 个元素要处理：读写交替是 1000 次重排、约 200 毫秒，肉眼可见卡顿；先批量读完再批量写，只触发 1 次重排、约 0.2 毫秒。量级假设可换，结论不变：布局读写分离是前端性能的第一纪律，与[前端开发](工程实践/前端/前端开发.md)的渲染流水线对应。

**反例边界：** 盒模型默认 content-box 时，width 只是内容宽，padding 与 border 往外加，设了 width 100px 加 padding 20px 实际占 140px；border-box 则把 padding 与 border 算进 width。全局设 border-box 是现代工程的默认选择，但改老页面时要逐页核对，尺寸口径变化会让旧布局整体错位。

复算代码（标准库 only，重排耗时为明示假设）：

```python
def spec(ids, classes, elements):
    return (ids, classes, elements)
print('甲(1,1,0) 胜 乙(0,11,0):', spec(1, 1, 0) > spec(0, 11, 0))
print('丙(0,2,1) 胜 丁(0,2,0):', spec(0, 2, 1) > spec(0, 2, 0))
print('读写交替1000次重排毫秒', 1000 * 0.2, '批量读写1次毫秒', 0.2)
print('content-box 实际占宽', 100 + 2 * 20)
```

### 延伸知识

- **层叠层 cascade layers**：用 layer 显式排优先级层级，把第三方样式与业务样式的覆盖关系从三元组战争里解放出来。
- **只动 transform 与 opacity 的动画**不触发重排重绘，走合成层，是动画流畅的低成本路线。
- 与[编译原理](计算机基础/编译原理.md)衔接：CSS 解析同样是词法加语法，浏览器容错解析、坏声明直接丢弃，所以 CSS 写错通常不报错、只是不生效。

### 小技巧与冷知识

- 优先级不进位：再多类选择器也打不过一个 ID。
- 循环里先批量读布局、再批量写样式，避免强制同步重排。

### 面试与自测（新增1问）

1. 一条规则是 1 个 ID 加 1 个类，另一条是 11 个类，哪条生效？为什么？

参考答案：前者生效。优先级按 (ID 数, 类数, 元素数) 三元组逐位比较且不进位，前者第一位是 1、后者是 0，第一位已分胜负，类再多也不进位到 ID 位。

## 深化补充一（2026-12-22）

### 基础知识补充

本节切入盒模型尺寸账。生活类比像寄快递：物品本身、泡沫填充、纸箱边框、外侧留白四层都要占地方。概念补齐：标准盒模型中width只指内容区，元素实际占宽等于width加左右padding加左右border加左右margin；box-sizing设为border-box后width包含padding与border，布局计算直观得多。

```mermaid
flowchart TD
    A[内容区宽度] --> B[加内边距]
    B[加内边距] --> C[加边框]
    C[加边框] --> D[加外边距]
    D[加外边距] --> E[得实际占宽]
```

### 深化知识

**定量账：** width200、padding左右各10、border左右各2、margin左右各15，标准模型实际占宽200加20加4加30=254；border-box下内容区被压到176，占宽230。**边界反例：** 相邻块元素上下margin会折叠取大者而非相加，按相加估算页面高度会系统性高估。

复算代码（标准库 only）：

```python
print('标准模型占宽',200+20+4+30)
print('border-box内容宽',200-20-4,'占宽',200+30)
```

### 延伸知识

- 与[前端开发](工程实践/前端/前端开发.md)衔接：布局体系与响应式设计在此基础上展开。
- 与[Markdown基础语法](效率工具/Markdown基础语法.md)衔接：Markdown最终也渲染成HTML加CSS。

### 小技巧与冷知识

- 全局设border-box是现代CSS的默认起手式。
- 调试布局先开浏览器盒模型面板看四层数值。

### 面试与自测（新增1问）

1. border-box解决了什么计算麻烦？

参考答案：它让width包含内边距与边框，设多宽就占多宽，改padding不再撑破布局。

## 深化补充二（2026-12-22）
### 基础知识补充
本节从 rem 与 px 的缩放账切入：px 是写死的像素，rem 相对根元素字号，改一处全站等比缩放。生活类比像地图比例尺，改比例尺所有距离一起变。逐步算：根字号 16px 时，1.5rem 等于 24px，标题 2rem 等于 32px；用户把浏览器字号调到 20px，1.5rem 自动变 30px、2rem 变 40px，放大 25%，布局随之呼吸；写死 px 的元素则纹丝不动，可能与放大文字挤在一起溢出。
```mermaid
flowchart TD
    A[根元素字号] --> B[rem 按倍数换算]
    B --> C[改根字号]
    C --> D[全站等比缩放]
    D --> E[适配字号偏好]
```
### 深化知识
定量账：移动端常用根字号随屏宽缩放，如 375px 宽设 37.5px，元素宽 10rem 正好满屏；换到 414px 宽根字号变 41.4px，同一元素自动变 414px。边界条件：边框 1px 这类发丝线用 rem 会被放大变粗，宜保留 px；根字号被用户改大时固定高度容器要允许撑开。反例：全站 px 写死，大字号模式下文字溢出按钮、互相遮挡。易错点是混淆 em 与 rem，em 相对父元素会层层叠乘，嵌套三层 1.2em 就放大到约 1.728 倍。
```python
for root in [16, 20]:
    print(root, 1.5 * root, 2 * root)
print(round(1.2 ** 3, 3))
```
输出 16 24.0 32、20 30.0 40 与 1.728，与正文一致。
### 延伸知识
- [前端开发](工程实践/前端/前端开发.md)：响应式布局的整体方案。
- [快捷键速查](工程实践/快捷键速查.md)：浏览器缩放与字号调整操作。
### 小技巧与冷知识
- 设计稿标注除以根字号得 rem，构建工具可自动换算。
- 无障碍规范要求页面在 200% 缩放下仍可用，rem 是达标捷径。
### 面试与自测
问题：rem 与 em 的区别是什么？
**参考答案：** rem 相对根元素字号，全站基准唯一，改一处等比缩放；em 相对父元素字号，嵌套时会层层叠乘放大，层级深时尺寸难以预估，所以布局尺寸多用 rem，局部微调才用 em。

## 深化补充三（2026-12-31）
### 基础知识补充

本节从三栏布局如何分剩余宽度切入，算 flex-grow 的分配账。生活类比像三个人分一笔奖金，按权重分多余部分，本金先各拿各的。逐步算：容器宽 900 像素，三个子项基准宽都是 200 像素，合计 600，剩余空间 300。flex-grow 分别是 1、2、1，权重总和 4。第一步每份权重分得 300 除以 4 等于 75 像素。第二步三项分别多分 75、150、75。第三步最终宽度 275、350、275，合计正好 900。注意 grow 分的只是剩余空间，不是总宽按比例分；基准宽不同时先扣基准再分剩余，最终比例就不等于权重比，这是最常见的误算。

```mermaid
flowchart TD
    A[容器定宽]
    B[扣基准宽]
    C[得剩余空间]
    D[按权重分配]
    E[加回基准宽]
    A --> B
    B --> C
    C --> D
    D --> E
```

### 深化知识

收缩方向的账更绕：容器 450 像素、基准合计 600，要缩掉 150。flex-shrink 的实际权重是 shrink 值乘基准宽，三项 shrink 为 1、2、1、基准都是 200，缩放权重 200、400、200，总和 800，分别缩 37.5、75、37.5，最终 162.5、125、162.5。边界一：子项有 min-width 时缩到下限就冻结，剩余收缩量在其他项间重新分配，可能多轮迭代。边界二：剩余空间为负且 shrink 全为 0 时直接溢出容器。易错点是给子项设 width 百分比又设 grow，两套规则叠加后结果与直觉不符；用 flex 简写时 flex:1 等价于 grow 1、shrink 1、basis 0%，基准归零后才是纯按权重分总宽。

```python
container, bases, grows = 900, [200, 200, 200], [1, 2, 1]
free = container - sum(bases)
final = [b + free * g / sum(grows) for b, g in zip(bases, grows)]
shrinks = [1, 2, 1]
deficit = sum(bases) - 450
weights = [s * b for s, b in zip(shrinks, bases)]
shrunk = [b - deficit * w / sum(weights) for b, w in zip(bases, weights)]
print("grow_final", final, "shrink_final", shrunk)
```
复算输出 `grow_final [275.0, 350.0, 275.0] shrink_final [162.5, 125.0, 162.5]`，与手算一致。

### 延伸知识

- [前端开发](工程实践/前端/前端开发.md)：布局体系在完整前端工程中的位置。
- [Markdown基础语法](效率工具/Markdown基础语法.md)：文档排版与页面布局的对照。

### 小技巧与冷知识

- flex:1 的 basis 是 0%，所以等分的是总宽；只写 flex-grow:1 时 basis 是 auto，分的是剩余空间。
- 子项内容太长撑破布局时，给它加 min-width:0 往往是解药，默认 min-width 是内容宽度。

### 面试与自测

问题：容器 900、三项基准各 200、grow 为 1、2、1，最终宽度各是多少？为什么不是 225、450、225？
**参考答案**：grow 只分剩余空间 300，按权重多分 75、150、75，加回基准得 275、350、275；225、450、225 是按总宽分比例的算法，基准不为零时不成立。
