# Tailwind CSS Flexbox 完全指南

## 目录
1. [Flexbox 基础](#flexbox-基础)
2. [Flex 方向](#flex-方向-flex-direction)
3. [Flex 换行](#flex-换行-flex-wrap)
4. [主轴对齐](#主轴对齐-justify-content)
5. [交叉轴对齐](#交叉轴对齐-align-items)
6. [多行对齐](#多行对齐-align-content)
7. [Flex 伸缩](#flex-伸缩)
8. [个体对齐](#个体对齐-align-self)
9. [元素排序](#元素排序-order)
10. [响应式 Flexbox](#响应式-flexbox)
11. [实战示例](#实战示例)
12. [常见问题](#常见问题)

---

## Flexbox 基础

### 什么是 Flexbox

Flexbox（弹性盒子）是一种一维布局模型，用于在容器中分配空间和对齐项目。

> 官方文档: [Flexbox](https://tailwindcss.com/docs/flex-direction)

### 基本语法

```html
<div class="flex">
  <!-- 子元素会成为 flex 项目 -->
  <div>项目 1</div>
  <div>项目 2</div>
  <div>项目 3</div>
</div>
```

### 核心概念

```
┌──────────────────────────────────────────────────────────────┐
│                    Flex Container (容器)                      │
│  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐              │
│  │ Item 1 │  │ Item 2 │  │ Item 3 │  │ Item 4 │  Items      │
│  └────────┘  └────────┘  └────────┘  └────────┘  (项目)     │
│                                                              │
│  ──────────────────────── Main Axis (主轴) ──────────────────│
│                                                              │
│                 ↑                                            │
│                 │                                            │
│           Cross Axis (交叉轴)                                │
└──────────────────────────────────────────────────────────────┘
```

- **容器 (Container)**: 设置 `display: flex` 的父元素
- **项目 (Items)**: 容器的直接子元素
- **主轴 (Main Axis)**: 默认水平方向（从左到右）
- **交叉轴 (Cross Axis)**: 默认垂直方向（从上到下）

---

## Flex 方向 (Flex Direction)

### 属性速查

| 类名                 | CSS                              | 说明        |
| ------------------ | -------------------------------- | --------- |
| `flex-row`         | `flex-direction: row`            | 水平排列，从左到右 |
| `flex-row-reverse` | `flex-direction: row-reverse`    | 水平排列，从右到左 |
| `flex-col`         | `flex-direction: column`         | 垂直排列，从上到下 |
| `flex-col-reverse` | `flex-direction: column-reverse` | 垂直排列，从下到上 |

> 官方文档: [Flex Direction](https://tailwindcss.com/docs/flex-direction)

### flex-row - 水平从左到右（默认）

```html
<div class="flex flex-row gap-4">
  <div class="bg-red-500 p-4">1</div>
  <div class="bg-blue-500 p-4">2</div>
  <div class="bg-green-500 p-4">3</div>
</div>

<!-- 效果: [1] [2] [3] -->
```

- gap-4：代表横向和纵向都是4 既：1rem = 16px
	- --spacing
		- 默认的：--spacing: 0.25rem，即：4px
		- 如果theme中这是，就使用定义的
	- 实际的计算： `calc(var(--spacing) * <value>)`

这样其实不同的内容宽度不一致：由于仅限定了padding，未限定外边距，字体的宽度决定整体的宽度
```html
<div class="flex flex-row flex-wrap gap-4">
	<div class="bg-red-500 p-4">1</div>
	<div class="bg-blue-500 p-4">2</div>
	<div class="bg-green-500 p-4">3</div>
	<div class="bg-red-500 p-4">1</div>
</div>
```


宽度问题：
1. 固定宽度：w-1/3
2. 根据列数设置宽度：w-[calc(33.333%-1rem)]
3. 使用grid设置宽度
```jsx
<div class="grid grid-cols-3 gap-4">
  <div class="bg-red-500 p-4">1</div>
  <div class="bg-blue-500 p-4">2</div>
  <div class="bg-green-500 p-4">3</div>
  {/* ... */}
</div>
```
4. 使用：flex-grow 让元素平分
```jsx
<div class="flex flex-row flex-wrap gap-4">
  <div class="bg-red-500 p-4 flex-1">1</div>
  <div class="bg-blue-500 p-4 flex-1">2</div>
  <div class="bg-green-500 p-4 flex-1">3</div>
  {/* ... */}
</div>
```
5. 设置最小宽度：
```jsx
<div class="bg-red-500 p-4 min-w-[100px]">1</div>
```

### flex-row-reverse - 水平从右到左

```html
<div class="flex flex-row-reverse gap-4">
  <div class="bg-red-500 p-4">1</div>
  <div class="bg-blue-500 p-4">2</div>
  <div class="bg-green-500 p-4">3</div>
</div>

<!-- 效果: [3] [2] [1] -->
```

**使用场景:** 右对齐的消息气泡、倒序排列的元素

```html
<!-- 聊天气泡 -->
<div class="flex flex-row-reverse">
  <div class="bg-blue-500 text-white rounded-lg p-3 max-w-xs">
    我的消息
  </div>
</div>
```

### flex-col - 垂直从上到下

```html
<div class="flex flex-col gap-4">
  <div class="bg-red-500 p-4">1</div>
  <div class="bg-blue-500 p-4">2</div>
  <div class="bg-green-500 p-4">3</div>
</div>

<!-- 效果: -->
<!-- [1] -->
<!-- [2] -->
<!-- [3] -->
```

**使用场景:** 卡片堆叠、列表项、表单字段

```html
<!-- 表单 -->
<form class="flex flex-col gap-4">
  <input type="email" placeholder="邮箱" class="border rounded px-3 py-2" />
  <input type="password" placeholder="密码" class="border rounded px-3 py-2" />
  <button class="bg-blue-500 text-white rounded py-2">登录</button>
</form>
```

### flex-col-reverse - 垂直从下到上

```html
<div class="flex flex-col-reverse gap-4">
  <div class="bg-red-500 p-4">1</div>
  <div class="bg-blue-500 p-4">2</div>
  <div class="bg-green-500 p-4">3</div>
</div>

<!-- 效果: -->
<!-- [3] -->
<!-- [2] -->
<!-- [1] -->
```

**使用场景:** 聊天消息（最新消息在底部）、倒计时步骤

---

## Flex 换行 (Flex Wrap)

### 属性速查

| 类名                  | CSS                       | 说明      |
| ------------------- | ------------------------- | ------- |
| `flex-nowrap`       | `flex-wrap: nowrap`       | 不换行（默认） |
| `flex-wrap`         | `flex-wrap: wrap`         | 换行      |
| `flex-wrap-reverse` | `flex-wrap: wrap-reverse` | 反向换行    |

> 官方文档: [Flex Wrap](https://tailwindcss.com/docs/flex-wrap)

### flex-nowrap - 不换行（默认）

```html
<div class="flex flex-nowrap gap-4">
  <div class="w-64 bg-red-500 p-4">1</div>
  <div class="w-64 bg-blue-500 p-4">2</div>
  <div class="w-64 bg-green-500 p-4">3</div>
</div>

<!-- 项目会被压缩以适应容器宽度 -->
```

### flex-wrap - 换行

```html
<div class="flex flex-wrap gap-4">
  <div class="w-64 bg-red-500 p-4">1</div>
  <div class="w-64 bg-blue-500 p-4">2</div>
  <div class="w-64 bg-green-500 p-4">3</div>
  <div class="w-64 bg-yellow-500 p-4">4</div>
</div>

<!-- 效果（视口足够宽时）: -->
<!-- [1] [2] [3] -->
<!-- [4] -->
```

**使用场景:** 标签云、按钮组、卡片网格

```html
<!-- 标签 -->
<div class="flex flex-wrap gap-2">
  <span class="px-3 py-1 bg-blue-100 rounded-full">React</span>
  <span class="px-3 py-1 bg-green-100 rounded-full">Vue</span>
  <span class="px-3 py-1 bg-yellow-100 rounded-full">JavaScript</span>
  <span class="px-3 py-1 bg-purple-100 rounded-full">TypeScript</span>
  <span class="px-3 py-1 bg-red-100 rounded-full">HTML</span>
  <span class="px-3 py-1 bg-indigo-100 rounded-full">CSS</span>
</div>
```

### flex-wrap-reverse - 反向换行

```html
<div class="flex flex-wrap-reverse gap-4">
  <div class="w-48 bg-red-500 p-4">1</div>
  <div class="w-48 bg-blue-500 p-4">2</div>
  <div class="w-48 bg-green-500 p-4">3</div>
  <div class="w-48 bg-yellow-500 p-4">4</div>
</div>

<!-- 换行的行会堆叠到上方 -->
<!-- 效果: -->
<!-- [4] -->
<!-- [1] [2] [3] -->
```

**使用场景:** 较少用，特定布局需求

---

## 主轴对齐 (Justify Content)

> 官方文档: [Justify Content](https://tailwindcss.com/docs/justify-content)

### 属性速查

| 类名 | CSS | 说明 |
|------|-----|------|
| `justify-start` | `justify-content: flex-start` | 起点对齐 |
| `justify-end` | `justify-content: flex-end` | 终点对齐 |
| `justify-center` | `justify-content: center` | 居中对齐 |
| `justify-between` | `justify-content: space-between` | 两端对齐 |
| `justify-around` | `justify-content: space-around` | 环绕分布 |
| `justify-evenly` | `justify-content: space-evenly` | 均匀分布 |

### justify-start - 起点（左）对齐

```html
<div class="flex justify-start gap-4">
  <div class="bg-red-500 p-4">1</div>
  <div class="bg-blue-500 p-4">2</div>
  <div class="bg-green-500 p-4">3</div>
</div>

<!-- 效果: [1] [2] [3]      -->
```

### justify-end - 终点（右）对齐

```html
<div class="flex justify-end gap-4">
  <div class="bg-red-500 p-4">1</div>
  <div class="bg-blue-500 p-4">2</div>
  <div class="bg-green-500 p-4">3</div>
</div>

<!-- 效果:       [1] [2] [3] -->
```

**使用场景:** 右对齐按钮组、靠右的导航项

```html
<!-- 顶部导航栏 -->
<nav class="flex items-center justify-between px-4">
  <div class="font-bold">Logo</div>
  <div class="flex justify-end gap-4">
    <a href="#">首页</a>
    <a href="#">关于</a>
    <a href="#">联系</a>
  </div>
</nav>
```

### justify-center - 居中对齐

```html
<div class="flex justify-center gap-4">
  <div class="bg-red-500 p-4">1</div>
  <div class="bg-blue-500 p-4">2</div>
  <div class="bg-green-500 p-4">3</div>
</div>

<!-- 效果:    [1] [2] [3]    -->
```

**使用场景:** 居中的按钮组、标签

```html
<!-- 分页器 -->
<div class="flex justify-center gap-2">
  <button class="px-3 py-1 border rounded">1</button>
  <button class="px-3 py-1 border rounded bg-blue-500 text-white">2</button>
  <button class="px-3 py-1 border rounded">3</button>
</div>
```

### justify-between - 两端对齐

```html
<div class="flex justify-between">
  <div class="bg-red-500 p-4">1</div>
  <div class="bg-blue-500 p-4">2</div>
  <div class="bg-green-500 p-4">3</div>
</div>

<!-- 效果: [1]      [2]      [3] -->
```

**使用场景:** 顶部导航栏、卡片头部

```html
<!-- 卡片头部 -->
<div class="flex justify-between items-center p-4 border-b">
  <h3 class="font-bold">标题</h3>
  <button class="text-gray-500 hover:text-gray-700">
    <svg class="w-5 h-5">...</svg>
  </button>
</div>
```

### justify-around - 环绕分布

```html
<div class="flex justify-around">
  <div class="bg-red-500 p-4">1</div>
  <div class="bg-blue-500 p-4">2</div>
  <div class="bg-green-500 p-4">3</div>
</div>

<!-- 效果:   [1]    [2]    [3]   -->
<!-- 每个项目两侧的空白相等 -->
```

### justify-evenly - 均匀分布

```html
<div class="flex justify-evenly">
  <div class="bg-red-500 p-4">1</div>
  <div class="bg-blue-500 p-4">2</div>
  <div class="bg-green-500 p-4">3</div>
</div>

<!-- 效果:  [1]  [2]  [3]  -->
<!-- 所有空白区域大小相等 -->
```

**使用场景:** 等间距菜单、均匀分布的按钮

```html
<!-- 均匀分布的导航 -->
<nav class="flex justify-evenly">
  <a href="#" class="py-2">首页</a>
  <a href="#" class="py-2">产品</a>
  <a href="#" class="py-2">服务</a>
  <a href="#" class="py-2">关于</a>
</nav>
```

---

## 交叉轴对齐 (Align Items)

> 官方文档: [Align Items](https://tailwindcss.com/docs/align-items)

### 属性速查

| 类名 | CSS | 说明 |
|------|-----|------|
| `items-start` | `align-items: flex-start` | 起点对齐 |
| `items-end` | `align-items: flex-end` | 终点对齐 |
| `items-center` | `align-items: center` | 居中对齐 |
| `items-baseline` | `align-items: baseline` | 基线对齐 |
| `items-stretch` | `align-items: stretch` | 拉伸填充（默认） |

### items-start - 顶部对齐

```html
<div class="flex items-start gap-4 h-32">
  <div class="bg-red-500 p-2">短内容</div>
  <div class="bg-blue-500 p-2">
    这是一段<br>比较长的<br>内容
  </div>
  <div class="bg-green-500 p-2">中等</div>
</div>

<!-- 所有项目顶部对齐 -->
```

### items-end - 底部对齐

```html
<div class="flex items-end gap-4 h-32">
  <div class="bg-red-500 p-2">短内容</div>
  <div class="bg-blue-500 p-2">
    这是一段<br>比较长的<br>内容
  </div>
  <div class="bg-green-500 p-2">中等</div>
</div>

<!-- 所有项目底部对齐 -->
```

**使用场景:** 底部对齐的卡片标签

```html
<!-- 卡片标签对齐底部 -->
<div class="flex items-end gap-4">
  <div class="flex-1 bg-white p-4 rounded-lg shadow">
    <h3 class="font-bold mb-2">产品 A</h3>
    <p class="text-gray-600 text-sm mb-4">描述...</p>
    <span class="inline-block bg-blue-500 text-white px-3 py-1 rounded">
      热门
    </span>
  </div>
  <div class="flex-1 bg-white p-4 rounded-lg shadow">
    <h3 class="font-bold mb-2">产品 B</h3>
    <p class="text-gray-600 text-sm mb-4">详细描述...</p>
    <span class="inline-block bg-green-500 text-white px-3 py-1 rounded">
      新品
    </span>
  </div>
</div>
```

### items-center - 垂直居中

```html
<div class="flex items-center gap-4 h-32">
  <div class="bg-red-500 p-2">短内容</div>
  <div class="bg-blue-500 p-2">
    这是一段<br>比较长的<br>内容
  </div>
  <div class="bg-green-500 p-2">中等</div>
</div>

<!-- 所有项目垂直居中 -->
```

**使用场景:** 图标 + 文本、导航栏、按钮

```html
<!-- 图标 + 文本 -->
<div class="flex items-center gap-2">
  <svg class="w-5 h-5 text-blue-500">...</svg>
  <span>设置</span>
</div>

<!-- 导航栏 -->
<nav class="flex items-center justify-between h-16">
  <div class="font-bold">Logo</div>
  <div class="flex items-center gap-4">
    <a href="#" class="hover:text-blue-500">首页</a>
    <a href="#" class="hover:text-blue-500">产品</a>
  </div>
</nav>
```

### items-baseline - 基线对齐

```html
<div class="flex items-baseline gap-4">
  <span class="text-4xl font-bold">大标题</span>
  <span class="text-lg">普通文本</span>
  <span class="text-sm">小字</span>
</div>

<!-- 所有文本基线对齐 -->
```

**使用场景:** 标题 + 副标题混合排版

```html
<!-- 标题组合 -->
<h1 class="flex items-baseline gap-2">
  <span class="text-4xl font-bold">¥99</span>
  <span class="text-lg text-gray-500">/月</span>
</h1>
```

### items-stretch - 拉伸填充（默认）

```html
<div class="flex items-stretch gap-4 h-32">
  <div class="bg-red-500 p-2">内容 1</div>
  <div class="bg-blue-500 p-2">内容 2</div>
  <div class="bg-green-500 p-2">内容 3</div>
</div>

<!-- 所有项目拉伸到相同高度 -->
```

**使用场景:** 等高卡片列

```html
<!-- 等高卡片 -->
<div class="flex items-stretch gap-6">
  <div class="flex-1 bg-white p-6 rounded-lg shadow">
    <h3 class="font-bold mb-2">特性 1</h3>
    <p>描述...</p>
  </div>
  <div class="flex-1 bg-white p-6 rounded-lg shadow">
    <h3 class="font-bold mb-2">特性 2</h3>
    <p>更长的描述内容...</p>
  </div>
  <div class="flex-1 bg-white p-6 rounded-lg shadow">
    <h3 class="font-bold mb-2">特性 3</h3>
    <p>短描述</p>
  </div>
</div>
```

---

## 多行对齐 (Align Content)

> 官方文档: [Align Content](https://tailwindcss.com/docs/align-content)

**注意:** `align-content` 只在容器有 **多行**（设置 `flex-wrap`）时才生效。

### 属性速查

| 类名 | CSS | 说明 |
|------|-----|------|
| `content-start` | `align-content: flex-start` | 多行起点对齐 |
| `content-end` | `align-content: flex-end` | 多行终点对齐 |
| `content-center` | `align-content: center` | 多行居中 |
| `content-between` | `align-content: space-between` | 多行两端对齐 |
| `content-around` | `align-content: space-around` | 多行环绕分布 |
| `content-evenly` | `align-content: space-evenly` | 多行均匀分布 |

### 示例

```html
<!-- 多行内容居中 -->
<div class="flex flex-wrap content-center gap-4 h-64">
  <div class="w-48 bg-red-500 p-4">1</div>
  <div class="w-48 bg-blue-500 p-4">2</div>
  <div class="w-48 bg-green-500 p-4">3</div>
  <div class="w-48 bg-yellow-500 p-4">4</div>
  <div class="w-48 bg-purple-500 p-4">5</div>
  <div class="w-48 bg-pink-500 p-4">6</div>
</div>

<!-- 所有行在容器中垂直居中 -->
```

---

## Flex 伸缩 (Flex)

> 官方文档: [Flex](https://tailwindcss.com/docs/flex)

### flex-1 - 等比例伸缩

```html
<div class="flex">
  <div class="flex-1 bg-red-500 p-4">1</div>
  <div class="flex-1 bg-blue-500 p-4">2</div>
  <div class="flex-1 bg-green-500 p-4">3</div>
</div>

<!-- 三个项目等宽 -->
```

**使用场景:** 等宽列、侧边栏 + 主内容

```html
<!-- 侧边栏 + 主内容 -->
<div class="flex">
  <aside class="flex-1 bg-gray-100 p-4">侧边栏</aside>
  <main class="flex-[3] bg-white p-4">主内容（占 3 份）</main>
</div>
```

### flex-auto - 自动伸缩

```html
<div class="flex">
  <div class="w-32 bg-red-500 p-4">固定 128px</div>
  <div class="flex-auto bg-blue-500 p-4">自动填充剩余空间</div>
</div>
```

### flex-initial - 初始不伸缩

```html
<div class="flex">
  <div class="flex-initial w-32 bg-red-500 p-4">最大 128px，可缩小</div>
  <div class="flex-1 bg-blue-500 p-4">填充剩余</div>
</div>
```

### flex-none - 不伸缩

```html
<div class="flex">
  <div class="flex-none w-32 bg-red-500 p-4">固定 128px，不伸缩</div>
  <div class="flex-1 bg-blue-500 p-4">填充剩余</div>
</div>
```

**使用场景:** 固定宽度侧边栏

```html
<!-- 固定侧边栏布局 -->
<div class="flex h-screen">
  <aside class="flex-none w-64 bg-gray-900 text-white p-4">
    侧边栏（固定 256px）
  </aside>
  <main class="flex-1 bg-white p-6 overflow-auto">
    主内容（伸缩填充）
  </main>
</div>
```

---

## 个体对齐 (Align Self)

> 官方文档: [Align Self](https://tailwindcss.com/docs/align-self)

覆盖容器的 `align-items` 设置，单独控制某个项目的对齐方式。

### 属性速查

| 类名 | CSS | 说明 |
|------|-----|------|
| `self-auto` | `align-self: auto` | 继承容器设置（默认） |
| `self-start` | `align-self: flex-start` | 起点对齐 |
| `self-end` | `align-self: flex-end` | 终点对齐 |
| `self-center` | `align-self: center` | 居中对齐 |
| `self-stretch` | `align-self: stretch` | 拉伸填充 |

### 示例

```html
<div class="flex items-center gap-4 h-32">
  <div class="bg-red-500 p-2">正常居中</div>
  <div class="self-start bg-blue-500 p-2">顶部对齐</div>
  <div class="self-end bg-green-500 p-2">底部对齐</div>
  <div class="bg-yellow-500 p-2">正常居中</div>
</div>
```

**使用场景:** 特殊项目对齐、聊天头像

```html
<!-- 聊天气泡 -->
<div class="flex gap-3">
  <img src="avatar.jpg" class="w-10 h-10 rounded-full" />
  <div class="flex-1">
    <div class="self-start bg-white rounded-lg p-3 shadow">
      消息内容
    </div>
    <span class="text-xs text-gray-500">10:30</span>
  </div>
</div>
```

---

## 元素排序 (Order)

> 官方文档: [Order](https://tailwindcss.com/docs/order)

改变 flex 项目的视觉顺序，不影响 DOM 结构。

### 属性速查

| 类名 | CSS | 默认 order 值 |
|------|-----|---------------|
| `order-1` ~ `order-12` | `order: 1` ~ `order: 12` | 1-12 |
| `order-first` | `order: -9999` | 最前 |
| `order-last` | `order: 9999` | 最后 |
| `order-none` | `order: 0` | 默认（0） |

### 示例

```html
<div class="flex">
  <div class="bg-red-500 p-4">1</div>
  <div class="order-last bg-blue-500 p-4">2（视觉上最后）</div>
  <div class="bg-green-500 p-4">3</div>
</div>

<!-- 视觉效果: 1 → 3 → 2 -->
```

**使用场景:** 响应式重新排序

```html
<!-- 移动端图片在上，桌面端图片在下 -->
<div class="flex flex-col md:flex-row">
  <div class="order-2 md:order-1 flex-1">
    <h1>标题</h1>
    <p>内容...</p>
  </div>
  <div class="order-1 md:order-2 flex-1">
    <img src="..." class="w-full" />
  </div>
</div>
```

---

## 响应式 Flexbox

Flexbox 所有属性都支持响应式前缀：

```html
<!-- 移动端垂直，桌面端水平 -->
<div class="flex flex-col md:flex-row">
  <div>项目 1</div>
  <div>项目 2</div>
</div>

<!-- 移动端换行，桌面端不换行 -->
<div class="flex flex-wrap md:flex-nowrap">
  <div>项目 1</div>
  <div>项目 2</div>
  <div>项目 3</div>
</div>

<!-- 响应式对齐 -->
<div class="flex justify-center md:justify-between">
  <div>项目 1</div>
  <div>项目 2</div>
</div>
```

---

## 实战示例

### 示例 1: 经典三栏布局

```html
<div class="flex h-screen">
  <!-- 左侧栏 -->
  <aside class="flex-none w-64 bg-gray-900 text-white">
    <div class="p-4">
      <h2 class="font-bold text-xl mb-6">Logo</h2>
      <nav class="space-y-2">
        <a href="#" class="block px-4 py-2 bg-gray-800 rounded">首页</a>
        <a href="#" class="block px-4 py-2 hover:bg-gray-800 rounded">产品</a>
        <a href="#" class="block px-4 py-2 hover:bg-gray-800 rounded">设置</a>
      </nav>
    </div>
  </aside>

  <!-- 主内容区 -->
  <main class="flex-1 bg-gray-50 overflow-auto">
    <div class="p-8">
      <h1 class="text-3xl font-bold mb-6">页面标题</h1>
      <p>内容...</p>
    </div>
  </main>

  <!-- 右侧栏 -->
  <aside class="flex-none w-80 bg-white border-l p-6">
    <h3 class="font-bold mb-4">侧边栏</h3>
    <p>相关内容...</p>
  </aside>
</div>
```

### 示例 2: 导航栏

```html
<nav class="flex items-center justify-between bg-white shadow px-6 py-4">
  <!-- Logo -->
  <div class="flex items-center gap-2">
    <svg class="w-8 h-8 text-blue-500">...</svg>
    <span class="font-bold text-xl">品牌</span>
  </div>

  <!-- 桌面导航 -->
  <div class="hidden md:flex items-center gap-8">
    <a href="#" class="text-gray-700 hover:text-blue-500">首页</a>
    <a href="#" class="text-gray-700 hover:text-blue-500">产品</a>
    <a href="#" class="text-gray-700 hover:text-blue-500">服务</a>
    <a href="#" class="text-gray-700 hover:text-blue-500">关于</a>
  </div>

  <!-- 右侧操作 -->
  <div class="flex items-center gap-4">
    <button class="px-4 py-2 text-gray-700 hover:text-blue-500">登录</button>
    <button class="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600">
      注册
    </button>
  </div>
</nav>
```

### 示例 3: 卡片网格（响应式）

```html
<div class="flex flex-wrap gap-6">
  <!-- 卡片 -->
  <div class="flex-1 min-w-[300px] bg-white rounded-lg shadow overflow-hidden">
    <img src="..." class="w-full h-48 object-cover" />
    <div class="p-6">
      <h3 class="font-bold text-lg mb-2">标题</h3>
      <p class="text-gray-600 mb-4">描述内容...</p>
      <a href="#" class="text-blue-500 hover:text-blue-600">了解更多 →</a>
    </div>
  </div>

  <!-- 更多卡片... -->
</div>
```

### 示例 4: 聊天界面

```html
<div class="flex flex-col h-screen">
  <!-- 聊天头部 -->
  <header class="flex items-center justify-between border-b p-4">
    <div class="flex items-center gap-3">
      <img src="avatar.jpg" class="w-10 h-10 rounded-full" />
      <div>
        <h3 class="font-bold">用户名</h3>
        <p class="text-sm text-green-500">在线</p>
      </div>
    </div>
    <button class="p-2 hover:bg-gray-100 rounded">
      <svg class="w-5 h-5">...</svg>
    </button>
  </header>

  <!-- 消息列表 -->
  <div class="flex-1 overflow-auto p-4 space-y-4">
    <!-- 对方消息 -->
    <div class="flex gap-3">
      <img src="avatar.jpg" class="w-8 h-8 rounded-full" />
      <div class="bg-white rounded-lg p-3 shadow max-w-xs">
        <p>你好！</p>
      </div>
    </div>

    <!-- 我的消息 -->
    <div class="flex gap-3 justify-end">
      <div class="bg-blue-500 text-white rounded-lg p-3 max-w-xs">
        <p>你好，有什么可以帮你的吗？</p>
      </div>
    </div>
  </div>

  <!-- 输入框 -->
  <div class="border-t p-4">
    <div class="flex gap-2">
      <input
        type="text"
        placeholder="输入消息..."
        class="flex-1 border rounded-full px-4 py-2 focus:outline-none focus:ring-2 focus:ring-blue-500"
      />
      <button class="px-6 py-2 bg-blue-500 text-white rounded-full hover:bg-blue-600">
        发送
      </button>
    </div>
  </div>
</div>
```

### 示例 5: 表单行

```html
<form class="space-y-4">
  <!-- 单行 -->
  <div class="flex flex-col md:flex-row md:items-center gap-2">
    <label class="md:w-32 font-medium">邮箱</label>
    <input type="email" class="flex-1 border rounded px-3 py-2" />
  </div>

  <!-- 多行 -->
  <div class="flex flex-col md:flex-row md:items-start gap-2">
    <label class="md:w-32 font-medium md:mt-2">消息</label>
    <textarea class="flex-1 border rounded px-3 py-2 h-32"></textarea>
  </div>

  <!-- 按钮组 -->
  <div class="flex justify-end gap-3">
    <button type="button" class="px-4 py-2 border rounded hover:bg-gray-50">
      取消
    </button>
    <button type="submit" class="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600">
      提交
    </button>
  </div>
</form>
```

### 示例 6: 垂直居中方案对比

```html
<!-- 方案 1: items-center -->
<div class="flex items-center justify-center h-screen">
  <div class="bg-white p-8 rounded-lg shadow">
    完美居中
  </div>
</div>

<!-- 方案 2: self-center（父元素不是 flex） -->
<div class="h-screen flex">
  <div class="m-auto bg-white p-8 rounded-lg shadow">
    使用 m-auto
  </div>
</div>

<!-- 方案 3: grid + items-center -->
<div class="grid items-center justify-center h-screen">
  <div class="bg-white p-8 rounded-lg shadow">
    Grid 居中
  </div>
</div>
```

---

## 常见问题

### Q1: 为什么 flex 布局不生效？

**检查清单:**

1. 确保父元素设置了 `display: flex`
2. 确保父元素有明确的尺寸
3. 检查是否被其他 CSS 覆盖

```html
<!-- ❌ 可能不工作 -->
<div class="flex">
  <div>内容</div>
</div>

<!-- ✅ 添加尺寸 -->
<div class="flex h-screen">
  <div>内容</div>
</div>
```

### Q2: flex-1 和 w-full 有什么区别？

```html
<!-- flex-1: 可伸缩，允许缩小 -->
<div class="flex">
  <div class="flex-1 bg-red-500">可伸缩</div>
  <div class="flex-1 bg-blue-500">可伸缩</div>
</div>

<!-- w-full: 固定 100%，不缩小 -->
<div class="flex">
  <div class="w-full bg-red-500">固定宽度</div>
</div>
```

**选择建议:**
- 需要等比例分割 → `flex-1`
- 需要占满容器但不缩小 → `w-full`

### Q3: 如何实现固定侧边栏 + 可滚动主内容？

```html
<div class="flex h-screen overflow-hidden">
  <!-- 固定侧边栏 -->
  <aside class="flex-none w-64 bg-gray-900 overflow-auto">
    侧边栏内容
  </aside>

  <!-- 主内容区 -->
  <main class="flex-1 overflow-auto">
    <div class="p-8">
      <!-- 长内容 -->
      <p>...</p>
    </div>
  </main>
</div>
```

### Q4: items-center 和 justify-center 有什么区别？

```
justify-center: 主轴方向（默认水平）居中
items-center: 交叉轴方向（默认垂直）居中

┌────────────────────────────┐
│         justify-center     │ ← 水平居中
│    ┌──────────────┐        │
│    │              │        │
│    │   items-     │        │ ← 垂直居中
│    │   center     │        │
│    │              │        │
│    └──────────────┘        │
└────────────────────────────┘

完全居中 = justify-center + items-center
```

### Q5: 如何让 flex 项目宽度由内容决定？

```html
<div class="flex gap-4">
  <!-- flex-none: 不伸缩，宽度由内容决定 -->
  <div class="flex-none bg-red-500 px-4 py-2">
    自适应内容
  </div>
  <div class="flex-1 bg-blue-500">
    填充剩余空间
  </div>
</div>
```

---

## 快速参考

### 常用 Flexbox 组合

```html
<!-- 水平居中 -->
<div class="flex justify-center">

<!-- 垂直居中 -->
<div class="flex items-center">

<!-- 完全居中 -->
<div class="flex items-center justify-center h-screen">

<!-- 水平两端对齐 -->
<div class="flex justify-between">

<!-- 响应式: 移动垂直，桌面水平 -->
<div class="flex flex-col md:flex-row">

<!-- 等宽列 -->
<div class="flex">
  <div class="flex-1">1</div>
  <div class="flex-1">2</div>
  <div class="flex-1">3</div>
</div>

<!-- 固定侧边栏 + 自适应主内容 -->
<div class="flex">
  <aside class="flex-none w-64">侧边栏</aside>
  <main class="flex-1">主内容</main>
</div>
```

### Flexbox 属性速查表

| 功能 | 类名 | 说明 |
|------|------|------|
| 方向 | `flex-row`, `flex-col` | 水平/垂直 |
| 换行 | `flex-wrap`, `flex-nowrap` | 换行/不换行 |
| 主轴对齐 | `justify-start`, `justify-center`, `justify-between`, `justify-evenly` | 左/中/两端/均匀 |
| 交叉轴对齐 | `items-start`, `items-center`, `items-end`, `items-stretch` | 顶/中/底/拉伸 |
| 伸缩 | `flex-1`, `flex-auto`, `flex-none` | 等比/自动/固定 |
| 个体对齐 | `self-start`, `self-center`, `self-end` | 单独对齐 |

---

## 相关资源

- [Flexbox 官方文档](https://tailwindcss.com/docs/flex-direction)
- [Flex Direction](https://tailwindcss.com/docs/flex-direction)
- [Flex Wrap](https://tailwindcss.com/docs/flex-wrap)
- [Justify Content](https://tailwindcss.com/docs/justify-content)
- [Align Items](https://tailwindcss.com/docs/align-items)
- [Align Content](https://tailwindcss.com/docs/align-content)
- [Flex](https://tailwindcss.com/docs/flex)
- [Align Self](https://tailwindcss.com/docs/align-self)
- [Order](https://tailwindcss.com/docs/order)
- [Responsive Design 完全指南](./responsive-design.md)
