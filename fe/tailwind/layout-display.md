# Tailwind CSS Display 完全指南

## 目录
1. [什么是 Display](#什么是-display)
2. [Display 属性详解](#display-属性详解)
3. [响应式 Display](#响应式-display)
4. [打印样式](#打印样式)
5. [实战示例](#实战示例)
6. [常见问题](#常见问题)
7. [最佳实践](#最佳实践)

---

## 什么是 Display

Display 属性控制元素的显示类型，决定元素如何布局以及其子元素如何与之交互。

> 官方文档: [Display](https://tailwindcss.com/docs/display)

### CSS Display 基础回顾

在 Tailwind 中，每个 display 类直接映射到对应的 CSS 属性：

```html
<!-- Tailwind -->
<div class="flex">

<!-- 等同于 -->
<div style="display: flex">
```

---

## Display 属性详解

### 1. block - 块级元素

```html
<div class="block">
  块级元素，独占一行
</div>
```

**CSS 输出:**
```css
.block {
  display: block;
}
```

**特性:**
- 独占一行，宽度默认 100%
- 可以设置 width、height、margin、padding
- 常见元素: `<div>`, `<p>`, `<h1>`~`<h6>`, `<ul>`, `<li>`, `<section>`

**使用场景:**
```html
<!-- 段落 -->
<p class="block">这是一个段落</p>

<!-- 容器 -->
<div class="block bg-white p-4">
  <h2 class="text-xl font-bold">标题</h2>
  <p>内容</p>
</div>
```

---

### 2. inline-block - 行内块级元素

```html
<span class="inline-block bg-blue-500 text-white px-4 py-2">
  行内块级元素
</span>
```

**CSS 输出:**
```css
.inline-block {
  display: inline-block;
}
```

**特性:**
- 不独占一行，可以在同一行排列
- 可以设置 width、height、margin、padding
- 宽度由内容决定，除非显式设置

**使用场景:**
```html
<!-- 按钮组 -->
<div>
  <button class="inline-block px-4 py-2 bg-blue-500 text-white rounded">
    按钮 1
  </button>
  <button class="inline-block px-4 py-2 bg-gray-500 text-white rounded">
    按钮 2
  </button>
</div>

<!-- 标签 -->
<span class="inline-block px-3 py-1 bg-green-100 text-green-800 rounded-full text-sm">
  标签
</span>
```

---

### 3. inline - 行内元素

```html
<span class="inline text-blue-600">
  行内元素
</span>
```

**CSS 输出:**
```css
.inline {
  display: inline;
}
```

**特性:**
- 不独占一行
- **不能**设置 width、height（设置无效）
- 垂直方向的 margin、padding 会被部分忽略
- 宽高由内容决定

**使用场景:**
```html
<p>
  这是一段文本，<span class="inline text-red-500 font-bold">红色强调文字</span>
  继续后面的内容。
</p>

<a href="#" class="inline text-blue-600 underline hover:text-blue-800">
  链接
</a>
```

**⚠️ 注意:** `inline` 比较少用，大多数情况应该用 `inline-block`。

---

### 4. flex - 弹性盒子

```html
<div class="flex items-center justify-between">
  <div>左侧</div>
  <div>右侧</div>
</div>
```

**CSS 输出:**
```css
.flex {
  display: flex;
}
```

**特性:**
- 一维布局系统（行或列）
- 子元素可以弹性伸缩
- 强大的对齐和分布能力

**详细文档:** 参见 [Flexbox 完全指南](./layout-flexbox.md)

**基础示例:**
```html
<!-- 水平排列 -->
<div class="flex gap-4">
  <div>项目 1</div>
  <div>项目 2</div>
  <div>项目 3</div>
</div>

<!-- 垂直排列 -->
<div class="flex flex-col gap-4">
  <div>项目 1</div>
  <div>项目 2</div>
  <div>项目 3</div>
</div>

<!-- 居中对齐 -->
<div class="flex items-center justify-center h-64 bg-gray-100">
  <div>居中内容</div>
</div>
```

---

### 5. inline-flex - 行内弹性盒子

```html
<div class="inline-flex items-center gap-2 bg-gray-100 rounded px-3 py-1">
  <span>🔔</span>
  <span>通知</span>
  <span class="bg-red-500 text-white text-xs rounded-full px-2">3</span>
</div>
```

**CSS 输出:**
```css
.inline-flex {
  display: inline-flex;
}
```

**特性:**
- 类似 flex，但自身是 inline-block 特性
- 不独占一行
- 常用于小组件、徽章、按钮组

**使用场景:**
```html
<!-- 徽章 -->
<span class="inline-flex items-center gap-1 bg-blue-100 text-blue-800 px-2 py-1 rounded">
  <svg class="w-4 h-4">...</svg>
  <span>New</span>
</span>

<!-- 按钮组 -->
<div class="inline-flex rounded-md shadow-sm">
  <button class="px-4 py-2 bg-white border rounded-l">前一个</button>
  <button class="px-4 py-2 bg-white border-t border-b rounded-r">后一个</button>
</div>

<!-- 图标 + 文本 -->
<a href="#" class="inline-flex items-center gap-2 text-blue-600 hover:text-blue-800">
  <svg class="w-5 h-5">...</svg>
  <span>查看详情</span>
</a>
```

---

### 6. grid - 网格布局

```html
<div class="grid grid-cols-3 gap-4">
  <div>1</div>
  <div>2</div>
  <div>3</div>
  <div>4</div>
  <div>5</div>
  <div>6</div>
</div>
```

**CSS 输出:**
```css
.grid {
  display: grid;
}
```

**特性:**
- 二维布局系统（行和列同时控制）
- 强大的模板语法
- 支持重叠和对齐

**详细文档:** 参见 [Grid 完全指南](./layout-grid.md)

**基础示例:**
```html
<!-- 简单网格 -->
<div class="grid grid-cols-4 gap-4">
  <div>1</div>
  <div>2</div>
  <div>3</div>
  <div>4</div>
</div>

<!-- 响应式网格 -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
  <!-- 卡片内容 -->
</div>

<!-- 不等宽列 -->
<div class="grid grid-cols-[200px_1fr_100px] gap-4">
  <div>侧边栏</div>
  <div>主内容</div>
  <div>广告</div>
</div>
```

---

### 7. inline-grid - 行内网格

```html
<div class="inline-grid grid-cols-2 gap-2 bg-gray-100 p-2">
  <div class="bg-white p-2">1</div>
  <div class="bg-white p-2">2</div>
  <div class="bg-white p-2">3</div>
  <div class="bg-white p-2">4</div>
</div>
```

**CSS 输出:**
```css
.inline-grid {
  display: inline-grid;
}
```

**使用场景:** 较少使用，主要用于小型的嵌入式网格组件。

---

### 8. hidden - 隐藏元素

```html
<div class="hidden">
  这个元素不会显示
</div>
```

**CSS 输出:**
```css
.hidden {
  display: none;
}
```

**特性:**
- 元素完全不显示，不占据空间
- 在可访问性树中仍然存在（屏幕阅读器可读）

**如果要让屏幕阅读器也不读取:**
```html
<div class="hidden sr-only">
  使用 sr-only 代替
</div>
```

**使用场景:**
```html
<!-- 移动端隐藏，桌面端显示 -->
<nav class="hidden md:block">
  桌面导航
</nav>

<!-- 条件渲染 -->
<div class="hidden" id="modal">
  模态框（默认隐藏，通过 JS 显示）
</div>

<!-- Tab 切换 -->
<div class="hidden" id="tab1">标签页 1 内容</div>
<div class="hidden" id="tab2">标签页 2 内容</div>
```

---

### 9. contents - 子元素提升

```html
<div class="contents">
  <div>直接成为父容器的子元素</div>
  <div>而不是嵌套在 div 中</div>
</div>
```

**CSS 输出:**
```css
.contents {
  display: contents;
}
```

**特性:**
- 父元素本身不渲染，但子元素正常显示
- 子元素"提升"到父元素的位置
- 常用于简化 grid 或 flex 的层级结构

**使用场景:**
```html
<!-- 在 Grid 中使用 -->
<div class="grid grid-cols-3 gap-4">
  <div>正常子元素 1</div>

  <!-- contents 容器不占用网格单元格 -->
  <div class="contents">
    <div>直接占据单元格</div>
    <div>直接占据单元格</div>
  </div>

  <div>正常子元素 2</div>
</div>

<!-- 实际效果: -->
<!-- 单元格 1: "正常子元素 1" -->
<!-- 单元格 2: "直接占据单元格" -->
<!-- 单元格 3: "直接占据单元格" -->
<!-- 单元格 4: "正常子元素 2" -->
```

**⚠️ 注意:** `contents` 元素不能设置样式（因为不渲染）。

---

### 10. table / table-row / table-cell 等表格属性

Tailwind 提供了完整的表格 display 属性：

| 类名 | CSS | 用途 |
|------|-----|------|
| `table` | `display: table` | 表格容器 |
| `table-caption` | `display: table-caption` | 表格标题 |
| `table-cell` | `display: table-cell` | 表格单元格 |
| `table-column` | `display: table-column` | 表格列 |
| `table-column-group` | `display: table-column-group` | 列组 |
| `table-footer-group` | `display: table-footer-group` | 表脚组 |
| `table-header-group` | `display: table-header-group` | 表头组 |
| `table-row` | `display: table-row` | 表格行 |
| `table-row-group` | `display: table-row-group` | 行组 |

**使用场景:** 当你想使用表格布局但不想使用 `<table>` 元素时（语义化原因）：

```html
<!-- 不使用 table 标签，但使用表格布局 -->
<div class="table w-full">
  <div class="table-header-group">
    <div class="table-row">
      <div class="table-cell p-2 bg-gray-200 font-bold">姓名</div>
      <div class="table-cell p-2 bg-gray-200 font-bold">年龄</div>
      <div class="table-cell p-2 bg-gray-200 font-bold">城市</div>
    </div>
  </div>
  <div class="table-row-group">
    <div class="table-row">
      <div class="table-cell p-2 border">张三</div>
      <div class="table-cell p-2 border">25</div>
      <div class="table-cell p-2 border">北京</div>
    </div>
    <div class="table-row">
      <div class="table-cell p-2 border">李四</div>
      <div class="table-cell p-2 border">30</div>
      <div class="table-cell p-2 border">上海</div>
    </div>
  </div>
</div>
```

---

## 响应式 Display

Display 属性完全支持响应式前缀：

```html
<!-- 移动端隐藏，桌面端显示 -->
<div class="hidden md:block">
  桌面端专属内容
</div>

<!-- 移动端块级，桌面端 flex -->
<div class="block md:flex">
  <div>项目 1</div>
  <div>项目 2</div>
</div>

<!-- 移动端垂直排列，桌面端水平排列 -->
<div class="flex flex-col md:flex-row">
  <div>项目 1</div>
  <div>项目 2</div>
</div>
```

> 官方文档: [Responsive Variants](https://tailwindcss.com/docs/display#responsive-variants)

### 常见响应式模式

```html
<!-- 模式 1: 移动端隐藏，桌面端显示 -->
<div class="hidden md:block">桌面内容</div>

<!-- 模式 2: 移动端显示，桌面端隐藏 -->
<div class="block md:hidden">移动内容</div>

<!-- 模式 3: 移动端 block，桌面端 flex -->
<div class="block md:flex md:items-center">
  <span>图标</span>
  <span>文本</span>
</div>

<!-- 模式 4: 移动端垂直，桌面端水平 -->
<div class="flex flex-col md:flex-row gap-4">
  <div>项目 1</div>
  <div>项目 2</div>
  <div>项目 3</div>
</div>

<!-- 模式 5: 渐进显示 -->
<div class="hidden sm:block md:hidden">
  只在小屏显示
</div>
```

---

## 打印样式

使用 `print:` 前缀控制打印时的显示：

```html
<!-- 屏幕显示，打印隐藏 -->
<div class="block print:hidden">
  打印时隐藏的内容（如按钮、导航）
</div>

<!-- 屏幕隐藏，打印显示 -->
<div class="hidden print:block">
  只在打印时显示的内容（如版权信息）
</div>
```

> 官方文档: [Print Variants](https://tailwindcss.com/docs/display#print-variants)

**实用示例:**
```html
<nav class="bg-white shadow print:hidden">
  <!-- 导航栏打印时隐藏 -->
  <a href="/">首页</a>
  <a href="/about">关于</a>
</nav>

<main class="container mx-auto px-4 py-8">
  <h1 class="text-2xl font-bold">文章标题</h1>
  <article class="prose">
    <p>文章内容...</p>
  </article>
</main>

<footer class="hidden print:block mt-8 pt-4 border-t text-center text-sm text-gray-600">
  <!-- 页脚只在打印时显示 -->
  &copy; 2024 公司名称. 保留所有权利.
  <br>
  打印日期: <span id="print-date"></span>
</footer>

<script>
  window.addEventListener('beforeprint', () => {
    document.getElementById('print-date').textContent = new Date().toLocaleDateString();
  });
</script>
```

---

## 实战示例

### 示例 1: 响应式导航栏

```html
<nav class="bg-white shadow">
  <div class="container mx-auto px-4">
    <div class="flex items-center justify-between h-16">
      <!-- Logo -->
      <div class="flex-shrink-0">
        <a href="/" class="text-xl font-bold">Logo</a>
      </div>

      <!-- 桌面导航 -->
      <div class="hidden md:block">
        <div class="ml-10 flex items-baseline space-x-4">
          <a href="#" class="hover:bg-gray-100 px-3 py-2 rounded">首页</a>
          <a href="#" class="hover:bg-gray-100 px-3 py-2 rounded">产品</a>
          <a href="#" class="hover:bg-gray-100 px-3 py-2 rounded">关于</a>
        </div>
      </div>

      <!-- 移动端菜单按钮 -->
      <div class="md:hidden">
        <button class="p-2 rounded hover:bg-gray-100">
          <svg class="w-6 h-6">...</svg>
        </button>
      </div>
    </div>
  </div>
</nav>
```

### 示例 2: 响应式卡片网格

```html
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
  <!-- 移动端 1 列，平板 2 列，桌面 3 列，大屏 4 列 -->
  <div class="bg-white rounded-lg shadow-md overflow-hidden">
    <img src="..." class="w-full h-48 object-cover" />
    <div class="p-4">
      <h3 class="font-bold text-lg mb-2">标题</h3>
      <p class="text-gray-600">描述</p>
    </div>
  </div>
  <!-- 更多卡片... -->
</div>
```

### 示例 3: 条件渲染组件

```html
<div>
  <!-- 移动端：显示图标 -->
  <div class="md:hidden">
    <button class="p-2 rounded hover:bg-gray-100">
      <svg class="w-6 h-6">...</svg>
    </button>
  </div>

  <!-- 桌面端：显示完整按钮 -->
  <div class="hidden md:block">
    <button class="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600">
      点击操作
    </button>
  </div>
</div>
```

### 示例 4: 标签页切换

```html
<div>
  <!-- 标签按钮 -->
  <div class="flex border-b">
    <button
      class="px-4 py-2 border-b-2 border-blue-500 text-blue-600"
      onclick="showTab('tab1')">
      标签 1
    </button>
    <button
      class="px-4 py-2 border-b-2 border-transparent hover:border-gray-300"
      onclick="showTab('tab2')">
      标签 2
    </button>
    <button
      class="px-4 py-2 border-b-2 border-transparent hover:border-gray-300"
      onclick="showTab('tab3')">
      标签 3
    </button>
  </div>

  <!-- 内容区域 -->
  <div class="mt-4">
    <div id="tab1" class="block">
      标签页 1 内容
    </div>
    <div id="tab2" class="hidden">
      标签页 2 内容
    </div>
    <div id="tab3" class="hidden">
      标签页 3 内容
    </div>
  </div>
</div>

<script>
  function showTab(tabId) {
    // 隐藏所有标签页
    document.querySelectorAll('[id^="tab"]').forEach(el => {
      el.classList.add('hidden');
      el.classList.remove('block');
    });

    // 显示选中的标签页
    const selectedTab = document.getElementById(tabId);
    selectedTab.classList.remove('hidden');
    selectedTab.classList.add('block');
  }
</script>
```

### 示例 5: Toast 通知

```html
<!-- Toast 容器 -->
<div id="toast" class="hidden fixed bottom-4 right-4 bg-gray-800 text-white px-6 py-3 rounded-lg shadow-lg">
  <div class="flex items-center gap-3">
    <svg class="w-5 h-5 text-green-400">...</svg>
    <span>操作成功！</span>
    <button onclick="hideToast()" class="ml-4 hover:text-gray-300">&times;</button>
  </div>
</div>

<script>
  function showToast(message) {
    const toast = document.getElementById('toast');
    toast.querySelector('span').textContent = message;
    toast.classList.remove('hidden');
    toast.classList.add('flex');

    setTimeout(() => {
      hideToast();
    }, 3000);
  }

  function hideToast() {
    const toast = document.getElementById('toast');
    toast.classList.add('hidden');
    toast.classList.remove('flex');
  }
</script>
```

### 示例 6: 加载状态

```html
<div>
  <!-- 加载中 -->
  <div id="loading" class="flex items-center justify-center py-12">
    <div class="inline-block animate-spin rounded-full h-8 w-8 border-b-2 border-blue-500"></div>
    <span class="ml-3 text-gray-600">加载中...</span>
  </div>

  <!-- 内容 -->
  <div id="content" class="hidden">
    <h1 class="text-2xl font-bold mb-4">标题</h1>
    <p>内容...</p>
  </div>

  <!-- 错误状态 -->
  <div id="error" class="hidden text-center py-12">
    <p class="text-red-500">加载失败，请重试</p>
    <button class="mt-4 px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600">
      重试
    </button>
  </div>
</div>

<script>
  // 模拟数据加载
  setTimeout(() => {
    document.getElementById('loading').classList.add('hidden');
    document.getElementById('content').classList.remove('hidden');
  }, 2000);
</script>
```

---

## 常见问题

### Q1: hidden 和 invisible 有什么区别？

```html
<!-- hidden: display: none -->
<!-- 元素完全不显示，不占据空间 -->
<div class="hidden">内容</div>

<!-- invisible: visibility: hidden -->
<!-- 元素不可见，但仍然占据空间 -->
<div class="invisible">内容</div>
```

| 特性 | hidden | invisible |
|------|--------|-----------|
| CSS | `display: none` | `visibility: hidden` |
| 占据空间 | ❌ 不占据 | ✅ 占据 |
| 可交互 | ❌ 不可交互 | ❌ 不可交互 |
| 屏幕阅读器 | ✅ 可读 | ✅ 可读 |
| 动画过渡 | ❌ 不支持 | ✅ 支持 |

**使用建议:**
- 需要完全移除元素 → `hidden`
- 需要隐藏但保持布局（如动画） → `invisible`

### Q2: 如何在 React 中条件渲染？

```jsx
// ❌ 不推荐：完全从 DOM 移除
{show && <div>内容</div>}

// ✅ 推荐：使用 hidden 切换显示状态
<div className={show ? 'block' : 'hidden'}>内容</div>

// 或使用 clsx/cn
import { cn } from '@/lib/utils';

<div className={cn(
  'block',
  !show && 'hidden'
)}>内容</div>
```

### Q3: 为什么 flex 布局不生效？

确保父元素有明确的高度：

```html
<!-- ❌ 可能不居中：父元素高度不明确 -->
<div class="flex items-center justify-center">
  <div>居中内容</div>
</div>

<!-- ✅ 正确：给父元素设置高度 -->
<div class="flex items-center justify-center h-64">
  <div>居中内容</div>
</div>
```

### Q4: contents 和 hidden 有什么区别？

```html
<!-- contents: 父元素不渲染，子元素正常显示 -->
<div class="contents">
  <div>这些子元素会"提升"到父元素位置</div>
</div>

<!-- hidden: 父元素和子元素都不显示 -->
<div class="hidden">
  <div>这些子元素也被隐藏</div>
</div>
```

### Q5: 如何实现响应式隐藏？

```html
<!-- 只在特定范围显示 -->
<div class="hidden md:block lg:hidden">
  只在中屏（平板）显示
</div>

<!-- 使用任意值精确控制 -->
<div class="hidden min-[800px]:block min-[1200px]:hidden">
  800px-1200px 之间显示
</div>
```

---

## 最佳实践

### 1. 优先使用语义化 HTML

```html
<!-- ❌ 避免：用 div 模拟按钮 -->
<div class="block" onclick="...">点击</div>

<!-- ✅ 推荐：使用 button 元素 -->
<button class="block">点击</button>
```

### 2. 响应式设计使用 hidden/block

```html
<!-- ✅ 移动端/桌面端分别实现 -->
<nav class="md:hidden">移动导航</nav>
<nav class="hidden md:block">桌面导航</nav>
```

### 3. 状态切换使用 hidden

```html
<!-- ✅ 使用 hidden 而非完全卸载组件 -->
<div id="modal" class="hidden">模态框</div>

<script>
  // 显示
  modal.classList.remove('hidden');

  // 隐藏
  modal.classList.add('hidden');
</script>
```

### 4. 打印友好的样式

```html
<!-- ✅ 打印时隐藏不必要的元素 -->
<nav class="print:hidden">导航</nav>
<button class="print:hidden">按钮</button>

<footer class="hidden print:block">打印页脚</footer>
```

---

## 快速参考

### Display 属性速查表

| 类名 | CSS | 用途 |
|------|-----|------|
| `block` | `display: block` | 块级元素 |
| `inline-block` | `display: inline-block` | 行内块级 |
| `inline` | `display: inline` | 行内元素 |
| `flex` | `display: flex` | 弹性盒子 |
| `inline-flex` | `display: inline-flex` | 行内弹性盒子 |
| `grid` | `display: grid` | 网格布局 |
| `inline-grid` | `display: inline-grid` | 行内网格 |
| `hidden` | `display: none` | 隐藏元素 |
| `contents` | `display: contents` | 子元素提升 |

### 响应式 Display 常用模式

```html
<!-- 移动端显示，桌面端隐藏 -->
<div class="block md:hidden">移动内容</div>

<!-- 移动端隐藏，桌面端显示 -->
<div class="hidden md:block">桌面内容</div>

<!-- 移动端垂直，桌面端水平 -->
<div class="flex flex-col md:flex-row">内容</div>
```

---

## 相关资源

- [Display 官方文档](https://tailwindcss.com/docs/display)
- [Flexbox 完全指南](./layout-flexbox.md)
- [Grid 完全指南](./layout-grid.md)
- [Responsive Design 完全指南](./responsive-design.md)
- [Visibility 官方文档](https://tailwindcss.com/docs/visibility)
