# Tailwind CSS Grid 完全指南

## 目录
1. [Grid 基础](#grid-基础)
2. [Grid 模板列](#grid-模板列-grid-template-columns)
3. [Grid 模板行](#grid-模板行-grid-template-rows)
4. [Grid 列/行位置](#grid-列行位置-grid-column--grid-row)
5. [间距 (Gap)](#间距-gap)
6. [对齐方式](#对齐方式)
7. [自动布局](#自动布局)
8. [子网格 (Subgrid)](#子网格-subgrid)
9. [响应式 Grid](#响应式-grid)
10. [实战示例](#实战示例)
11. [Grid vs Flexbox](#grid-vs-flexbox)
12. [常见问题](#常见问题)

---

## Grid 基础

### 什么是 CSS Grid

CSS Grid 是一种二维布局系统，可以同时处理行和列，适合复杂的页面布局。

> 官方文档: [Grid Layout](https://tailwindcss.com/docs/grid-template-columns)

### 基本语法

```html
<div class="grid grid-cols-3 gap-4">
  <div>项目 1</div>
  <div>项目 2</div>
  <div>项目 3</div>
  <div>项目 4</div>
  <div>项目 5</div>
  <div>项目 6</div>
</div>

<!-- 创建 3 列网格 -->
```

### 核心概念

```
┌──────────────────────────────────────────────────────────────┐
│                    Grid Container (网格容器)                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │   Cell   │  │   Cell   │  │   Cell   │  │   Cell   │    │
│  │    1     │  │    2     │  │    3     │  │    4     │ ← Row 1
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │   Cell   │  │   Cell   │  │   Cell   │  │   Cell   │ ← Row 2
│  │    5     │  │    6     │  │    7     │  │    8     │    │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘    │
│   Column 1      Column 2      Column 3      Column 4       │
└──────────────────────────────────────────────────────────────┘
```

- **网格容器 (Grid Container)**: 设置 `display: grid` 的父元素
- **网格项 (Grid Items)**: 容器的直接子元素
- **网格线 (Grid Lines)**: 构成网格结构的分界线
- **网格单元格 (Grid Cell)**: 行和列交叉形成的最小单位

---

## Grid 模板列 (Grid Template Columns)

> 官方文档: [Grid Template Columns](https://tailwindcss.com/docs/grid-template-columns)

### 固定列数

```html
<!-- 2 列 -->
<div class="grid grid-cols-2 gap-4">
  <div>1</div>
  <div>2</div>
  <div>3</div>
  <div>4</div>
</div>

<!-- 3 列 -->
<div class="grid grid-cols-3 gap-4">
  <div>1</div>
  <div>2</div>
  <div>3</div>
  <div>4</div>
  <div>5</div>
  <div>6</div>
</div>

<!-- 12 列（类似 Bootstrap） -->
<div class="grid grid-cols-12 gap-4">
  <div class="col-span-4">占 4 列</div>
  <div class="col-span-8">占 8 列</div>
</div>
```

### 支持的列数

Tailwind 支持从 `grid-cols-1` 到 `grid-cols-12`：

| 类名 | 列数 | CSS |
|------|------|-----|
| `grid-cols-1` | 1 | `grid-template-columns: repeat(1, minmax(0, 1fr))` |
| `grid-cols-2` | 2 | `grid-template-columns: repeat(2, minmax(0, 1fr))` |
| ... | ... | ... |
| `grid-cols-12` | 12 | `grid-template-columns: repeat(12, minmax(0, 1fr))` |
| `grid-cols-none` | 无 | `grid-template-columns: none` |

### 任意值列数 (Arbitrary Values)

```html
<!-- 任意列数 -->
<div class="grid grid-cols-7 gap-2">
  <!-- 一周 7 天的日历 -->
  <div>周一</div>
  <div>周二</div>
  <div>周三</div>
  <div>周四</div>
  <div>周五</div>
  <div>周六</div>
  <div>周日</div>
</div>

<!-- 使用任意值语法 -->
<div class="grid grid-cols-[200px_1fr_100px] gap-4">
  <div>固定 200px</div>
  <div>自适应剩余</div>
  <div>固定 100px</div>
</div>

<!-- 重复模式 -->
<div class="grid grid-cols-[repeat(3,100px)] gap-2">
  <!-- 3 列，每列 100px -->
</div>

<!-- 自动填充 -->
<div class="grid grid-cols-[repeat(auto-fill,minmax(200px,1fr))] gap-4">
  <!-- 自动填充，每列最小 200px -->
  <div>卡片 1</div>
  <div>卡片 2</div>
  <div>卡片 3</div>
  <div>卡片 4</div>
</div>

<!-- 自动适应 -->
<div class="grid grid-cols-[repeat(auto-fit,minmax(200px,1fr))] gap-4">
  <!-- 自动适应，每列最小 200px，列会拉伸填满 -->
</div>
```

**使用场景:**

```html
<!-- 仪表盘布局 -->
<div class="grid grid-cols-[250px_1fr_300px] gap-6 h-screen">
  <aside class="bg-gray-100">侧边栏</aside>
  <main class="bg-white">主内容</main>
  <aside class="bg-gray-50">右侧栏</aside>
</div>

<!-- 日历 -->
<div class="grid grid-cols-7 gap-1">
  <!-- 表头 -->
  <div class="text-center font-bold">一</div>
  <div class="text-center font-bold">二</div>
  <div class="text-center font-bold">三</div>
  <div class="text-center font-bold">四</div>
  <div class="text-center font-bold">五</div>
  <div class="text-center font-bold">六</div>
  <div class="text-center font-bold">日</div>

  <!-- 日期 -->
  <div class="text-center p-2">1</div>
  <div class="text-center p-2">2</div>
  <!-- ... -->
</div>

<!-- 相册网格 -->
<div class="grid grid-cols-[repeat(auto-fill,minmax(150px,1fr))] gap-4">
  <img src="..." class="aspect-square object-cover rounded" />
  <img src="..." class="aspect-square object-cover rounded" />
  <img src="..." class="aspect-square object-cover rounded" />
  <!-- 更多图片... -->
</div>
```

### 混合固定与弹性宽度

```html
<!-- 固定 + 弹性 + 固定 -->
<div class="grid grid-cols-[200px_1fr_200px] gap-4">
  <div class="bg-red-500">固定 200px</div>
  <div class="bg-blue-500">自适应剩余</div>
  <div class="bg-green-500">固定 200px</div>
</div>

<!-- 多个弹性列 -->
<div class="grid grid-cols-[1fr_2fr_1fr] gap-4">
  <div class="bg-red-500">占 1 份</div>
  <div class="bg-blue-500">占 2 份</div>
  <div class="bg-green-500">占 1 份</div>
</div>

<!-- 百分比 -->
<div class="grid grid-cols-[30%_1fr_30%] gap-4">
  <div>30%</div>
  <div>剩余</div>
  <div>30%</div>
</div>
```

---

## Grid 模板行 (Grid Template Rows)

> 官方文档: [Grid Template Rows](https://tailwindcss.com/docs/grid-template-rows)

### 固定行数

```html
<!-- 2 行 -->
<div class="grid grid-rows-2 gap-4">
  <div>1</div>
  <div>2</div>
  <div>3</div>
  <div>4</div>
</div>

<!-- 4 行 -->
<div class="grid grid-rows-4 gap-4">
  <div>1</div>
  <div>2</div>
  <div>3</div>
  <div>4</div>
  <div>5</div>
  <div>6</div>
  <div>7</div>
  <div>8</div>
</div>
```

### 任意值行高

```html
<!-- 混合行高 -->
<div class="grid grid-rows-[auto_1fr_auto] gap-4 h-screen">
  <header class="bg-gray-100">头部（高度自适应）</header>
  <main class="bg-white">主内容（填充剩余）</main>
  <footer class="bg-gray-200">页脚（高度自适应）</footer>
</div>

<!-- 固定行高 -->
<div class="grid grid-rows-[100px_200px_100px] gap-2">
  <div class="bg-red-500">100px 高</div>
  <div class="bg-blue-500">200px 高</div>
  <div class="bg-green-500">100px 高</div>
</div>

<!-- 最小高度 -->
<div class="grid grid-rows-[minmax(100px,auto)] gap-2">
  <div class="bg-red-500">最小 100px</div>
  <div class="bg-blue-500">最小 100px</div>
</div>
```

---

## Grid 列/行位置 (Grid Column / Grid Row)

> 官方文档: [Grid Column](https://tailwindcss.com/docs/grid-column) | [Grid Row](https://tailwindcss.com/docs/grid-row)

### col-span-* - 跨列

```html
<!-- 跨 2 列 -->
<div class="grid grid-cols-3 gap-4">
  <div class="col-span-2 bg-blue-500">占 2 列</div>
  <div class="bg-red-500">占 1 列</div>
  <div class="bg-green-500">占 1 列</div>
  <div class="bg-yellow-500">占 1 列</div>
</div>

<!-- 效果: -->
<!-- [    占 2 列    ] [ 占 1 列 ] -->
<!-- [ 占 1 列 ] [ 占 1 列 ] [ 占 1 列 ] -->

<!-- 跨所有列（全宽） -->
<div class="grid grid-cols-4 gap-4">
  <div class="col-span-full bg-purple-500">占满整行</div>
  <div>1</div>
  <div>2</div>
  <div>3</div>
  <div>4</div>
</div>
```

### row-span-* - 跨行

```html
<!-- 跨 2 行 -->
<div class="grid grid-rows-3 grid-flow-col gap-4">
  <div class="row-span-2 bg-blue-500">占 2 行</div>
  <div class="bg-red-500">1</div>
  <div class="bg-green-500">2</div>
  <div class="bg-yellow-500">3</div>
</div>

<!-- 效果（横向流动）: -->
<!-- [ 占 2 行 ] [ 1 ] [ 2 ] -->
<!-- [          ] [ 3 ] [    ] -->
```

### 任意值跨度

```html
<!-- 跨任意列数 -->
<div class="grid grid-cols-6 gap-2">
  <div class="col-span-3 bg-red-500">跨 3 列</div>
  <div class="col-span-2 bg-blue-500">跨 2 列</div>
  <div class="bg-green-500">1 列</div>
  <div class="col-span-[5] bg-yellow-500">跨 5 列</div>
  <div class="bg-purple-500">1 列</div>
</div>
```

### 实战示例

```html
<!-- 网页布局 -->
<div class="grid grid-cols-[200px_1fr] grid-rows-[auto_1fr_auto] min-h-screen gap-4">
  <!-- 头部跨所有列 -->
  <header class="col-span-full bg-white shadow p-4">
    <h1 class="text-2xl font-bold">网站标题</h1>
  </header>

  <!-- 侧边栏 -->
  <aside class="bg-gray-100 p-4">
    <nav>
      <a href="#" class="block py-2">首页</a>
      <a href="#" class="block py-2">产品</a>
      <a href="#" class="block py-2">关于</a>
    </nav>
  </aside>

  <!-- 主内容 -->
  <main class="bg-white p-6">
    <h2 class="text-xl font-bold mb-4">主要内容</h2>
    <p>内容...</p>
  </main>

  <!-- 页脚跨所有列 -->
  <footer class="col-span-full bg-gray-800 text-white p-4 text-center">
    &copy; 2024 版权所有
  </footer>
</div>

<!-- 卡片网格布局 -->
<div class="grid grid-cols-4 gap-6">
  <!-- 大卡片 -->
  <article class="col-span-2 row-span-2 bg-white rounded-lg shadow p-6">
    <img src="..." class="w-full h-48 object-cover rounded mb-4" />
    <h3 class="text-xl font-bold mb-2">特色文章</h3>
    <p class="text-gray-600">这是一篇重要的特色文章...</p>
  </article>

  <!-- 小卡片 -->
  <article class="bg-white rounded-lg shadow p-4">
    <h4 class="font-bold mb-2">文章 2</h4>
    <p class="text-sm text-gray-600">简短描述</p>
  </article>
  <article class="bg-white rounded-lg shadow p-4">
    <h4 class="font-bold mb-2">文章 3</h4>
    <p class="text-sm text-gray-600">简短描述</p>
  </article>
  <article class="bg-white rounded-lg shadow p-4">
    <h4 class="font-bold mb-2">文章 4</h4>
    <p class="text-sm text-gray-600">简短描述</p>
  </article>
  <article class="bg-white rounded-lg shadow p-4">
    <h4 class="font-bold mb-2">文章 5</h4>
    <p class="text-sm text-gray-600">简短描述</p>
  </article>
</div>
```

---

## 间距 (Gap)

> 官方文档: [Gap](https://tailwindcss.com/docs/gap)

### 基础间距

```html
<!-- 统一间距 -->
<div class="grid grid-cols-3 gap-4">
  <!-- 行和列都是 1rem (16px) -->
  <div>1</div>
  <div>2</div>
  <div>3</div>
</div>

<!-- 分开设置 -->
<div class="grid grid-cols-3 gap-x-6 gap-y-2">
  <!-- 列间距 24px，行间距 8px -->
  <div>1</div>
  <div>2</div>
  <div>3</div>
</div>
```

### Gap 属性速查

| 类名 | 说明 |
|------|------|
| `gap-0` | 无间距 |
| `gap-px` | 1px |
| `gap-0.5` | 0.125rem (2px) |
| `gap-1` | 0.25rem (4px) |
| `gap-2` | 0.5rem (8px) |
| `gap-3` | 0.75rem (12px) |
| `gap-4` | 1rem (16px) |
| `gap-5` | 1.25rem (20px) |
| `gap-6` | 1.5rem (24px) |
| `gap-8` | 2rem (32px) |
| `gap-10` | 2.5rem (40px) |
| `gap-12` | 3rem (48px) |
| `gap-x-*` | 只设置列间距 |
| `gap-y-*` | 只设置行间距 |

### 任意值间距

```html
<!-- 自定义间距 -->
<div class="grid grid-cols-3 gap-[7px]">
  <div>1</div>
  <div>2</div>
  <div>3</div>
</div>

<!-- 不同行列间距 -->
<div class="grid grid-cols-3 gap-x-[15px] gap-y-[5px]">
  <div>1</div>
  <div>2</div>
  <div>3</div>
</div>
```

---

## 对齐方式

Grid 提供了多种对齐方式，分为容器级别和项目级别。

### Justify Items - 水平对齐项目

> 官方文档: [Justify Items](https://tailwindcss.com/docs/justify-items)

| 类名 | CSS | 说明 |
|------|-----|------|
| `justify-items-start` | `justify-items: start` | 起点对齐 |
| `justify-items-end` | `justify-items: end` | 终点对齐 |
| `justify-items-center` | `justify-items: center` | 居中对齐 |
| `justify-items-stretch` | `justify-items: stretch` | 拉伸填充（默认） |

```html
<!-- 项目水平居中 -->
<div class="grid grid-cols-3 gap-4 justify-items-center">
  <div class="bg-red-500">内容</div>
  <div class="bg-blue-500">内容</div>
  <div class="bg-green-500">内容</div>
</div>

<!-- 项目水平拉伸（默认行为） -->
<div class="grid grid-cols-3 gap-4 justify-items-stretch">
  <div class="bg-red-500">填满单元格</div>
  <div class="bg-blue-500">填满单元格</div>
  <div class="bg-green-500">填满单元格</div>
</div>
```

### Align Items - 垂直对齐项目

> 官方文档: [Align Items](https://tailwindcss.com/docs/align-items)

| 类名 | CSS | 说明 |
|------|-----|------|
| `items-start` | `align-items: start` | 顶部对齐 |
| `items-end` | `align-items: end` | 底部对齐 |
| `items-center` | `align-items: center` | 垂直居中 |
| `items-stretch` | `align-items: stretch` | 拉伸填充（默认） |

```html
<!-- 项目垂直居中 -->
<div class="grid grid-cols-3 gap-4 items-center h-64">
  <div class="bg-red-500 p-4">内容</div>
  <div class="bg-blue-500 p-4">内容</div>
  <div class="bg-green-500 p-4">内容</div>
</div>
```

### Justify Self - 单个项目水平对齐

> 官方文档: [Justify Self](https://tailwindcss.com/docs/justify-self)

| 类名 | CSS | 说明 |
|------|-----|------|
| `justify-self-auto` | `justify-self: auto` | 继承容器 |
| `justify-self-start` | `justify-self: start` | 起点 |
| `justify-self-end` | `justify-self: end` | 终点 |
| `justify-self-center` | `justify-self: center` | 居中 |
| `justify-self-stretch` | `justify-self: stretch` | 拉伸 |

```html
<div class="grid grid-cols-3 gap-4">
  <div class="bg-red-500">正常</div>
  <div class="justify-self-center bg-blue-500">居中</div>
  <div class="bg-green-500">正常</div>
</div>
```

### Align Self - 单个项目垂直对齐

> 官方文档: [Align Self](https://tailwindcss.com/docs/align-self)

| 类名 | CSS | 说明 |
|------|-----|------|
| `self-auto` | `align-self: auto` | 继承容器 |
| `self-start` | `align-self: start` | 顶部 |
| `self-end` | `align-self: end` | 底部 |
| `self-center` | `align-self: center` | 居中 |
| `self-stretch` | `align-self: stretch` | 拉伸 |

```html
<div class="grid grid-cols-3 gap-4 items-center h-32">
  <div class="bg-red-500 p-4">正常居中</div>
  <div class="self-end bg-blue-500 p-4">底部对齐</div>
  <div class="bg-green-500 p-4">正常居中</div>
</div>
```

### Justify Content - 整体水平分布

> 官方文档: [Justify Content](https://tailwindcss.com/docs/justify-content)

当网格总宽度小于容器时，控制整体水平分布。

```html
<div class="grid grid-cols-2 gap-4 justify-center w-full">
  <!-- 网格整体在容器中水平居中 -->
  <div>1</div>
  <div>2</div>
</div>
```

### Align Content - 整体垂直分布

> 官方文档: [Align Content](https://tailwindcss.com/docs/align-content)

当网格总高度小于容器时，控制整体垂直分布。

```html
<div class="grid grid-cols-2 gap-4 content-center h-screen">
  <!-- 网格整体在容器中垂直居中 -->
  <div>1</div>
  <div>2</div>
</div>
```

---

## 自动布局

### auto-flow - 自动流动方向

Grid 项目的默认放置方向。

| 类名 | CSS | 说明 |
|------|-----|------|
| `grid-flow-row` | `grid-auto-flow: row` | 逐行填充（默认） |
| `grid-flow-col` | `grid-auto-flow: column` | 逐列填充 |
| `grid-flow-row-dense` | `grid-auto-flow: row dense` | 逐行紧凑填充 |
| `grid-flow-col-dense` | `grid-auto-flow: column dense` | 逐列紧凑填充 |

> 官方文档: [Auto Flow](https://tailwindcss.com/docs/grid-auto-flow)

```html
<!-- 逐行填充（默认） -->
<div class="grid grid-cols-3 grid-flow-row gap-4">
  <div class="col-span-2 bg-red-500">1（跨 2 列）</div>
  <div class="bg-blue-500">2</div>
  <div class="bg-green-500">3</div>
  <div class="bg-yellow-500">4</div>
</div>

<!-- 逐列填充 -->
<div class="grid grid-cols-3 grid-flow-col gap-4">
  <div class="row-span-2 bg-red-500">1（跨 2 行）</div>
  <div class="bg-blue-500">2</div>
  <div class="bg-green-500">3</div>
  <div class="bg-yellow-500">4</div>
</div>

<!-- 紧凑填充（填充空隙） -->
<div class="grid grid-cols-3 grid-flow-row-dense gap-4">
  <div class="col-span-2 bg-red-500">1（跨 2 列）</div>
  <div class="bg-blue-500">2</div>
  <div class="bg-green-500">3</div>
  <div class="bg-yellow-500">4</div>
  <div class="col-span-2 bg-purple-500">5（跨 2 列，自动填充到空隙）</div>
</div>
```

---

## 子网格 (Subgrid)

> 官方文档: [Subgrid](https://tailwindcss.com/docs/grid-template-columns#subgrid)

子网格允许嵌套的网格继承父网格的列/行定义。

```html
<!-- 父网格 -->
<div class="grid grid-cols-3 gap-4">
  <div class="bg-red-500">1</div>

  <!-- 子网格：继承父网格的列 -->
  <div class="grid grid-cols-subgrid gap-4 col-span-2">
    <div class="bg-blue-500">2.1</div>
    <div class="bg-green-500">2.2</div>
  </div>

  <div class="bg-yellow-500">3</div>
  <div class="bg-purple-500">4</div>
  <div class="bg-pink-500">5</div>
</div>
```

**使用场景:** 嵌套卡片、表格行内嵌套

---

## 响应式 Grid

Grid 所有属性都支持响应式前缀：

```html
<!-- 响应式列数 -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
  <!-- 移动: 1列, 平板: 2列, 桌面: 3列, 大屏: 4列 -->
  <div class="bg-white p-4 rounded shadow">卡片 1</div>
  <div class="bg-white p-4 rounded shadow">卡片 2</div>
  <div class="bg-white p-4 rounded shadow">卡片 3</div>
  <div class="bg-white p-4 rounded shadow">卡片 4</div>
</div>

<!-- 响应式跨度 -->
<div class="grid grid-cols-4 gap-4">
  <div class="col-span-4 md:col-span-2 lg:col-span-1 bg-red-500">
    响应式跨度
  </div>
</div>

<!-- 响应式间距 -->
<div class="grid grid-cols-2 gap-2 md:gap-4 lg:gap-6">
  <div>1</div>
  <div>2</div>
</div>
```

---

## 实战示例

### 示例 1: 响应式卡片网格

```html
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
  <!-- 卡片 1 -->
  <article class="bg-white rounded-lg shadow-md overflow-hidden hover:shadow-lg transition">
    <img src="..." alt="..." class="w-full h-48 object-cover" />
    <div class="p-4">
      <h3 class="font-bold text-lg mb-2">卡片标题</h3>
      <p class="text-gray-600 text-sm">卡片描述内容...</p>
      <a href="#" class="inline-block mt-4 text-blue-500 hover:text-blue-600">
        了解更多 →
      </a>
    </div>
  </article>

  <!-- 更多卡片... -->
</div>
```

### 示例 2: 仪表盘布局

```html
<div class="grid grid-cols-12 gap-6 p-6">
  <!-- 侧边栏 -->
  <aside class="col-span-12 lg:col-span-3 bg-white rounded-lg shadow p-4">
    <h3 class="font-bold mb-4">导航</h3>
    <nav class="space-y-2">
      <a href="#" class="block px-4 py-2 bg-blue-50 text-blue-600 rounded">
        仪表盘
      </a>
      <a href="#" class="block px-4 py-2 hover:bg-gray-50 rounded">
        用户管理
      </a>
      <a href="#" class="block px-4 py-2 hover:bg-gray-50 rounded">
        设置
      </a>
    </nav>
  </aside>

  <!-- 主内容区 -->
  <main class="col-span-12 lg:col-span-9 space-y-6">
    <!-- 统计卡片 -->
    <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
      <div class="bg-white rounded-lg shadow p-6">
        <h4 class="text-gray-500 text-sm">总用户</h4>
        <p class="text-3xl font-bold mt-2">1,234</p>
      </div>
      <div class="bg-white rounded-lg shadow p-6">
        <h4 class="text-gray-500 text-sm">活跃用户</h4>
        <p class="text-3xl font-bold mt-2">567</p>
      </div>
      <div class="bg-white rounded-lg shadow p-6">
        <h4 class="text-gray-500 text-sm">新增用户</h4>
        <p class="text-3xl font-bold mt-2">89</p>
      </div>
    </div>

    <!-- 图表区域 -->
    <div class="bg-white rounded-lg shadow p-6">
      <h3 class="font-bold mb-4">数据趋势</h3>
      <!-- 图表组件 -->
    </div>
  </main>
</div>
```

### 示例 3: 图片画廊

```html
<div class="grid grid-cols-[repeat(auto-fill,minmax(200px,1fr))] gap-4">
  <div class="group relative overflow-hidden rounded-lg aspect-square">
    <img
      src="..."
      alt="..."
      class="w-full h-full object-cover group-hover:scale-110 transition duration-300"
    />
    <div class="absolute inset-0 bg-black/50 opacity-0 group-hover:opacity-100 transition flex items-center justify-center">
      <button class="bg-white text-black px-4 py-2 rounded">查看</button>
    </div>
  </div>
  <!-- 更多图片... -->
</div>
```

### 示例 4: 产品特性网格

```html
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
  <div class="flex gap-4">
    <div class="flex-shrink-0 w-12 h-12 bg-blue-100 rounded-lg flex items-center justify-center">
      <svg class="w-6 h-6 text-blue-600">...</svg>
    </div>
    <div>
      <h3 class="font-bold text-lg mb-2">快速</h3>
      <p class="text-gray-600">极速加载，秒级响应</p>
    </div>
  </div>

  <div class="flex gap-4">
    <div class="flex-shrink-0 w-12 h-12 bg-green-100 rounded-lg flex items-center justify-center">
      <svg class="w-6 h-6 text-green-600">...</svg>
    </div>
    <div>
      <h3 class="font-bold text-lg mb-2">安全</h3>
      <p class="text-gray-600">企业级安全保障</p>
    </div>
  </div>

  <div class="flex gap-4">
    <div class="flex-shrink-0 w-12 h-12 bg-purple-100 rounded-lg flex items-center justify-center">
      <svg class="w-6 h-6 text-purple-600">...</svg>
    </div>
    <div>
      <h3 class="font-bold text-lg mb-2">可靠</h3>
      <p class="text-gray-600">99.9% 可用性保证</p>
    </div>
  </div>
</div>
```

### 示例 5: 复杂的杂志布局

```html
<div class="grid grid-cols-12 gap-6 auto-rows-min">
  <!-- 头条文章 -->
  <article class="col-span-12 lg:col-span-8 row-span-2 bg-white rounded-lg shadow overflow-hidden">
    <img src="..." class="w-full h-80 object-cover" />
    <div class="p-6">
      <span class="text-sm text-blue-600 font-semibold">头条</span>
      <h2 class="text-2xl font-bold mt-2 mb-3">主要标题</h2>
      <p class="text-gray-600">这是一篇重要的头条文章内容...</p>
    </div>
  </article>

  <!-- 侧边文章 -->
  <article class="col-span-12 lg:col-span-4 bg-white rounded-lg shadow p-4">
    <img src="..." class="w-full h-40 object-cover rounded mb-3" />
    <h3 class="font-bold mb-2">次要标题 1</h3>
    <p class="text-sm text-gray-600">简要描述...</p>
  </article>

  <article class="col-span-12 lg:col-span-4 bg-white rounded-lg shadow p-4">
    <img src="..." class="w-full h-40 object-cover rounded mb-3" />
    <h3 class="font-bold mb-2">次要标题 2</h3>
    <p class="text-sm text-gray-600">简要描述...</p>
  </article>

  <!-- 更多文章列表 -->
  <article class="col-span-12 lg:col-span-4 bg-white rounded-lg shadow p-4">
    <h4 class="font-bold mb-2">文章 3</h4>
    <p class="text-sm text-gray-600">描述...</p>
  </article>
  <article class="col-span-12 lg:col-span-4 bg-white rounded-lg shadow p-4">
    <h4 class="font-bold mb-2">文章 4</h4>
    <p class="text-sm text-gray-600">描述...</p>
  </article>
  <article class="col-span-12 lg:col-span-4 bg-white rounded-lg shadow p-4">
    <h4 class="font-bold mb-2">文章 5</h4>
    <p class="text-sm text-gray-600">描述...</p>
  </article>
</div>
```

### 示例 6: 定价表

```html
<div class="grid grid-cols-1 md:grid-cols-3 gap-8 max-w-6xl mx-auto">
  <!-- 基础版 -->
  <div class="bg-white rounded-2xl shadow-lg p-8 border-2 border-transparent hover:border-blue-500 transition">
    <h3 class="text-xl font-bold mb-2">基础版</h3>
    <p class="text-gray-600 mb-6">适合个人使用</p>
    <div class="mb-6">
      <span class="text-4xl font-bold">¥99</span>
      <span class="text-gray-500">/月</span>
    </div>
    <ul class="space-y-3 mb-8">
      <li class="flex items-center gap-2">
        <svg class="w-5 h-5 text-green-500">✓</svg>
        5个项目
      </li>
      <li class="flex items-center gap-2">
        <svg class="w-5 h-5 text-green-500">✓</svg>
        基础支持
      </li>
      <li class="flex items-center gap-2">
        <svg class="w-5 h-5 text-green-500">✓</svg>
        1GB存储
      </li>
    </ul>
    <button class="w-full py-3 border-2 border-blue-500 text-blue-500 rounded-lg font-semibold hover:bg-blue-50 transition">
      选择计划
    </button>
  </div>

  <!-- 专业版 -->
  <div class="bg-blue-600 rounded-2xl shadow-xl p-8 text-white transform scale-105">
    <div class="flex justify-between items-center mb-2">
      <h3 class="text-xl font-bold">专业版</h3>
      <span class="bg-yellow-400 text-yellow-900 text-xs font-bold px-2 py-1 rounded">推荐</span>
    </div>
    <p class="text-blue-200 mb-6">适合小团队</p>
    <div class="mb-6">
      <span class="text-4xl font-bold">¥199</span>
      <span class="text-blue-200">/月</span>
    </div>
    <ul class="space-y-3 mb-8">
      <li class="flex items-center gap-2">
        <svg class="w-5 h-5">✓</svg>
        无限项目
      </li>
      <li class="flex items-center gap-2">
        <svg class="w-5 h-5">✓</svg>
        优先支持
      </li>
      <li class="flex items-center gap-2">
        <svg class="w-5 h-5">✓</svg>
        10GB存储
      </li>
      <li class="flex items-center gap-2">
        <svg class="w-5 h-5">✓</svg>
        团队协作
      </li>
    </ul>
    <button class="w-full py-3 bg-white text-blue-600 rounded-lg font-semibold hover:bg-gray-50 transition">
      选择计划
    </button>
  </div>

  <!-- 企业版 -->
  <div class="bg-white rounded-2xl shadow-lg p-8 border-2 border-transparent hover:border-blue-500 transition">
    <h3 class="text-xl font-bold mb-2">企业版</h3>
    <p class="text-gray-600 mb-6">适合大型组织</p>
    <div class="mb-6">
      <span class="text-4xl font-bold">¥499</span>
      <span class="text-gray-500">/月</span>
    </div>
    <ul class="space-y-3 mb-8">
      <li class="flex items-center gap-2">
        <svg class="w-5 h-5 text-green-500">✓</svg>
        无限一切
      </li>
      <li class="flex items-center gap-2">
        <svg class="w-5 h-5 text-green-500">✓</svg>
        24/7支持
      </li>
      <li class="flex items-center gap-2">
        <svg class="w-5 h-5 text-green-500">✓</svg>
        无限存储
      </li>
      <li class="flex items-center gap-2">
        <svg class="w-5 h-5 text-green-500">✓</svg>
        定制服务
      </li>
    </ul>
    <button class="w-full py-3 border-2 border-blue-500 text-blue-500 rounded-lg font-semibold hover:bg-blue-50 transition">
      联系销售
    </button>
  </div>
</div>
```

---

## Grid vs Flexbox

### 何时使用 Grid

✅ **二维布局**（同时控制行和列）
✅ **复杂的整体布局**（页面框架）
✅ **需要对齐的网格**（仪表盘、图库）
✅ **重叠布局**

### 何时使用 Flexbox

✅ **一维布局**（只控制行或列）
✅ **内容驱动的布局**（导航、卡片列表）
✅ **简单的对齐需求**

### 对比示例

```html
<!-- Grid: 二维布局 -->
<div class="grid grid-cols-3 gap-4">
  <div class="col-span-2 row-span-2">大项目</div>
  <div>小项目</div>
  <div>小项目</div>
</div>

<!-- Flexbox: 一维布局 -->
<div class="flex flex-wrap gap-4">
  <div>项目 1</div>
  <div>项目 2</div>
  <div>项目 3</div>
  <div>项目 4</div>
</div>
```

---

## 常见问题

### Q1: Grid 和 Flexbox 可以混用吗？

可以！Grid 容器内可以包含 Flexbox 子元素：

```html
<div class="grid grid-cols-2 gap-4">
  <div class="flex items-center justify-center bg-red-500">
    Flexbox 在 Grid 内
  </div>
  <div class="bg-blue-500">普通 Grid 项目</div>
</div>
```

### Q2: 如何实现自动填充列？

使用 `auto-fill` 或 `auto-fit`：

```html
<!-- auto-fill: 创建空列 -->
<div class="grid grid-cols-[repeat(auto-fill,minmax(200px,1fr))] gap-4">
  <div>项目</div>
</div>

<!-- auto-fit: 拉伸现有列 -->
<div class="grid grid-cols-[repeat(auto-fit,minmax(200px,1fr))] gap-4">
  <div>项目</div>
</div>
```

### Q3: col-span-full 的作用是什么？

`col-span-full` 让项目跨越所有列，相当于全宽：

```html
<div class="grid grid-cols-4 gap-4">
  <div class="col-span-full bg-purple-500">跨所有列</div>
  <div>1</div>
  <div>2</div>
  <div>3</div>
</div>
```

### Q4: 如何实现等高卡片？

Grid 默认等高，Flexbox 需要 `items-stretch`：

```html
<!-- Grid: 自动等高 -->
<div class="grid grid-cols-3 gap-4">
  <div class="bg-white p-4">短内容</div>
  <div class="bg-white p-4">
    很长的内容...<br>更多内容...
  </div>
  <div class="bg-white p-4">中等内容</div>
</div>

<!-- Flexbox: 需要设置 -->
<div class="flex items-stretch gap-4">
  <div class="flex-1 bg-white p-4">短内容</div>
  <div class="flex-1 bg-white p-4">很长的内容...</div>
  <div class="flex-1 bg-white p-4">中等内容</div>
</div>
```

### Q5: 为什么 grid-auto-rows 很少用？

`grid-auto-rows` 控制自动创建的行高，但大多数情况使用 `grid-template-rows` 或让内容决定高度：

```html
<!-- 很少需要这样 -->
<div class="grid grid-auto-rows-fr">

<!-- 更常见 -->
<div class="grid grid-rows-[auto_1fr_auto]">

<!-- 或让内容决定 -->
<div class="grid grid-cols-3">
```

---

## 快速参考

### 常用 Grid 模式

```html
<!-- 响应式网格 -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">

<!-- 自动填充 -->
<div class="grid grid-cols-[repeat(auto-fill,minmax(200px,1fr))] gap-4">

<!-- 固定侧边栏 -->
<div class="grid grid-cols-[250px_1fr] gap-6">

<!-- 跨列 -->
<div class="col-span-2">

<!-- 跨行 -->
<div class="row-span-2">

<!-- 全宽 -->
<div class="col-span-full">

<!-- 等高卡片 -->
<div class="grid grid-cols-3 gap-4 items-stretch">
```

### Grid 属性速查表

| 功能 | 类名 | 说明 |
|------|------|------|
| 列数 | `grid-cols-1` ~ `grid-cols-12` | 1-12 列 |
| 行数 | `grid-rows-1` ~ `grid-rows-6` | 1-6 行 |
| 跨列 | `col-span-1` ~ `col-span-full` | 跨 1-12 列或全宽 |
| 跨行 | `row-span-1` ~ `row-span-full` | 跨行 |
| 间距 | `gap-1` ~ `gap-12` | 2px-48px |
| 列间距 | `gap-x-*` | 只设置列间距 |
| 行间距 | `gap-y-*` | 只设置行间距 |
| 自动流动 | `grid-flow-row`, `grid-flow-col` | 逐行/逐列填充 |

---

## 相关资源

- [Grid Template Columns 官方文档](https://tailwindcss.com/docs/grid-template-columns)
- [Grid Template Rows 官方文档](https://tailwindcss.com/docs/grid-template-rows)
- [Grid Column 官方文档](https://tailwindcss.com/docs/grid-column)
- [Grid Row 官方文档](https://tailwindcss.com/docs/grid-row)
- [Gap 官方文档](https://tailwindcss.com/docs/gap)
- [Justify Items](https://tailwindcss.com/docs/justify-items)
- [Align Items](https://tailwindcss.com/docs/align-items)
- [Auto Flow](https://tailwindcss.com/docs/grid-auto-flow)
- [Responsive Design 完全指南](./responsive-design.md)
- [Flexbox 完全指南](./layout-flexbox.md)
