# Tailwind CSS 响应式设计完全指南

## 目录
1. [核心理念](#核心理念)
2. [断点系统](#断点系统)
3. [Mobile-First 策略](#mobile-first-策略)
4. [响应式前缀用法](#响应式前缀用法)
5. [常见场景示例](#常见场景示例)
6. [自定义断点](#自定义断点)
7. [最佳实践](#最佳实践)

---

## 核心理念

Tailwind CSS 的响应式设计遵循 **Mobile-First（移动优先）** 策略。

> 官方文档: [Responsive Design](https://tailwindcss.com/docs/responsive-design)

### 什么是 Mobile-First？

- **默认样式** = 移动端样式（最小屏幕）
- **断点前缀** = 从小到大逐步增强
- 不写前缀的类，在所有屏幕尺寸都生效

```html
<!-- 移动端: text-center, 中等及以上: text-left -->
<h1 class="text-center md:text-left">
  标题在移动端居中，桌面端左对齐
</h1>
```

---

## 断点系统

### 默认断点配置

Tailwind 预设了以下断点，单位为 `em`（约等于像素）：

| 断点名 | 最小宽度 | 常见设备 | CSS 源码 |
|--------|----------|----------|----------|
| `sm` | 640px | 手机横屏、小平板 | `@media (min-width: 640px)` |
| `md` | 768px | 平板竖屏 | `@media (min-width: 768px)` |
| `lg` | 1024px | 平板横屏、小笔记本 | `@media (min-width: 1024px)` |
| `xl` | 1280px | 桌面显示器 | `@media (min-width: 1280px)` |
| `2xl` | 1536px | 大屏显示器 | `@media (min-width: 1536px)` |

> 官方文档: [Screens / Breakpoints](https://tailwindcss.com/docs/screens)

### 断点工作原理

每个断点都是 **min-width（最小宽度）** 条件：

```css
/* sm: 断点实际生成的 CSS */
@media (min-width: 640px) {
  .sm\:text-left {
    text-align: left;
  }
}
```

这意味着：
- `sm:` 在 ≥640px 时生效
- `md:` 在 ≥768px 时生效（同时也包含了 lg、xl、2xl 的情况）

---

## Mobile-First 策略

### 思维模型

```
┌─────────────────────────────────────────────────────────────┐
│                    2xl (≥1536px)                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                  xl (≥1280px)                          │  │
│  │  ┌─────────────────────────────────────────────────┐  │  │
│  │  │                lg (≥1024px)                      │  │  │
│  │  │  ┌───────────────────────────────────────────┐  │  │  │
│  │  │  │             md (≥768px)                    │  │  │  │
│  │  │  │  ┌────────────────────────────────────┐   │  │  │  │
│  │  │  │  │        sm (≥640px)                  │   │  │  │  │
│  │  │  │  │  ┌─────────────────────────────┐    │   │  │  │  │
│  │  │  │  │  │   默认 (0px ~ 639px)         │    │   │  │  │  │
│  │  │  │  │  │   Mobile Base Styles        │    │   │  │  │  │
│  │  │  │  │  └─────────────────────────────┘    │   │  │  │  │
│  │  │  │  └───────────────────────────────────────┘   │  │  │  │
│  │  │  └─────────────────────────────────────────────────┘  │  │  │
│  │  └───────────────────────────────────────────────────────┘  │  │
│  └─────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

### 实际含义

```html
<div class="
  w-full        /* 0px ~ ∞: 所有屏幕都是 100% 宽度 */
  md:w-1/2      /* 768px ~ ∞: 平板及以上占 50% */
  lg:w-1/3      /* 1024px ~ ∞: 桌面及以上占 33.33% */
">
```

---

## 响应式前缀用法

### 基本语法

```html
<!-- 语法: [断点]:[类名] -->
<div class="[断点]:[utility-class]">
```

### 多断点叠加

```html
<!-- 可以叠加多个响应式类 -->
<div class="
  text-sm       /* 默认: 小字体 */
  md:text-base  /* md: 中等字体 */
  lg:text-lg    /* lg: 大字体 */
  xl:text-xl    /* xl: 更大字体 */
">
```

### 堆叠顺序不重要

```html
<!-- 两种写法完全等价 -->
<div class="w-full md:w-1/2 lg:w-1/3">
<div class="lg:w-1/3 md:w-1/2 w-full">
```

---

## 常见场景示例

### 场景 1: 响应式布局

```html
<!-- 移动端: 垂直堆叠; 平板及以上: 横向排列 -->
<div class="flex flex-col md:flex-row gap-4">
  <div class="flex-1">左侧内容</div>
  <div class="flex-1">右侧内容</div>
</div>
```

### 场景 2: 响应式网格

```html
<!-- 移动: 1列; 平板: 2列; 桌面: 3列; 大屏: 4列 -->
<div class="
  grid
  grid-cols-1
  md:grid-cols-2
  lg:grid-cols-3
  xl:grid-cols-4
  gap-4
">
```

### 场景 3: 响应式导航

```html
<!-- 移动端隐藏文字只显示图标, 桌面端显示完整导航 -->
<nav class="flex items-center gap-4">
  <Icon class="block" />
  <span class="hidden md:inline">首页</span>
  <span class="hidden md:inline">关于</span>
  <span class="hidden md:inline">联系</span>
</nav>
```

### 场景 4: 响应式间距

```html
<!-- 移动端紧凑间距, 桌面端宽松间距 -->
<div class="space-y-2 md:space-y-4 lg:space-y-6">
  <p>段落 1</p>
  <p>段落 2</p>
  <p>段落 3</p>
</div>
```

### 场景 5: 响应式显示/隐藏

```html
<!-- 移动端隐藏, 桌面端显示 -->
<div class="hidden md:block">
  这是桌面端专属内容
</div>

<!-- 桌面端隐藏, 移动端显示 -->
<div class="block md:hidden">
  这是移动端专属内容
</div>
```

> 官方文档: [Display - Responsive Variants](https://tailwindcss.com/docs/display#responsive-variants)

### 场景 6: 响应式容器

```html
<!-- 内容区域随屏幕调整 -->
<div class="
  max-w-full
  sm:max-w-sm      /* 640px+: 最大 384px */
  md:max-w-md      /* 768px+: 最大 448px */
  lg:max-w-2xl     /* 1024px+: 最大 672px */
  mx-auto
">
```

### 场景 7: 响应式字号与行高

```html
<h1 class="
  text-2xl leading-tight    /* 移动: 24px */
  md:text-4xl md:leading-snug   /* 平板: 36px */
  lg:text-5xl lg:leading-normal  /* 桌面: 48px */
">
  响应式标题
</h1>
```

---

## 自定义断点

### 在 tailwind.config.js 中配置

```javascript
// tailwind.config.js
export default {
  theme: {
    screens: {
      // 覆盖默认断点
      'sm': '640px',
      'md': '768px',
      'lg': '1024px',
      'xl': '1280px',
      '2xl': '1536px',

      // 添加自定义断点
      'xs': '480px',           // 小手机横屏
      'tablet': '800px',       // 自定义平板断点
      'laptop': '1200px',      // 笔记本
      'desktop': '1400px',     // 桌面

      // 使用 min-width 和 max-width 范围
      'sm-only': {'min': '640px', 'max': '767px'},
      'md-only': {'min': '768px', 'max': '1023px'},

      // 使用媒体查询字符串
      'portrait': {'raw': '(orientation: portrait)'},
      'print': {'raw': 'print'},
    },
  },
}
```

> 官方文档: [Customizing Screens](https://tailwindcss.com/docs/screens#custom-screens)

### 使用自定义断点

```html
<!-- 使用自定义的 'xs' 断点 -->
<div class="text-xs md:text-base">...</div>

<!-- 使用范围断点 -->
<div class="sm-only:hidden md-only:block">
  只在小屏到中屏显示
</div>

<!-- 使用媒体查询断点 -->
<div class="portrait:block landscape:hidden">
  竖屏显示，横屏隐藏
</div>
```

---

## 最佳实践

### 1. 始终从移动端开始设计

```html
<!-- ✅ 推荐: Mobile-First -->
<div class="w-full md:w-1/2">

<!-- ❌ 避免: 试图覆盖大屏样式 -->
<div class="md:w-1/2 w-full">
```

### 2. 只在需要时添加断点

```html
<!-- ✅ 推荐: 只在真正变化的地方添加响应式 -->
<div class="p-4 md:p-8 lg:p-12">

<!-- ❌ 避免: 在所有地方都堆砌断点 -->
<div class="
  p-2 sm:p-3 md:p-4 lg:p-5 xl:p-6 2xl:p-7
">
```

### 3. 使用语义化的断点组合

```html
<!-- 常见的模式 -->
<div class="
  flex-col          /* 移动: 垂直 */
  md:flex-row       /* 平板+: 横向 */
">

<div class="
  grid-cols-1       /* 移动: 1列 */
  md:grid-cols-2    /* 平板: 2列 */
  lg:grid-cols-4    /* 桌面: 4列 */
">
```

### 4. 隐藏元素的正确方式

```html
<!-- ✅ 推荐 -->
<div class="hidden md:block">    <!-- 移动隐藏，桌面显示 -->
<div class="block md:hidden">    <!-- 移动显示，桌面隐藏 -->

<!-- ❌ 避免（可能导致冲突） -->
<div class="hidden lg:block md:hidden">
```

### 5. 容器查询优先（现代方案）

对于组件级别的响应式，优先考虑容器查询而非视口断点：

> 官方文档: [Container Queries](https://tailwindcss.com/docs/container-queries)

```html
<!-- 父容器 -->
<div class="@container">

  <!-- 子元素基于父容器响应 -->
  <div class="@sm:w-1/2 @lg:w-1/3">
    内容
  </div>
</div>
```

---

## 断点参考速查表

```markdown
断点     | 最小宽度   | 媒体查询                    | 常见设备
--------|-----------|----------------------------|------------------
默认     | 0px       | -                          | 所有手机
sm      | 640px     | @media (min-width: 640px)  | 手机横屏、小平板
md      | 768px     | @media (min-width: 768px)  | 平板竖屏
lg      | 1024px    | @media (min-width: 1024px) | 平板横屏、笔记本
xl      | 1280px    | @media (min-width: 1280px) | 桌面显示器
2xl     | 1536px    | @media (min-width: 1536px) | 大屏显示器
```

---

## 相关资源

- [Responsive Design 官方文档](https://tailwindcss.com/docs/responsive-design)
- [Screens / Breakpoints 配置](https://tailwindcss.com/docs/screens)
- [Display - Responsive Variants](https://tailwindcss.com/docs/display#responsive-variants)
- [Container Queries](https://tailwindcss.com/docs/container-queries)
- [Dark Mode - Responsive Variants](https://tailwindcss.com/docs/dark-mode#toggling-dark-mode-manually)
