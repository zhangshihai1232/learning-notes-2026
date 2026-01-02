# Tailwind CSS 学习总览

## 官方文档
- [官方文档](https://tailwindcss.com/docs)
- [中文文档](https://www.tailwindcss.cn/docs)

---

## 一、核心概念 (Core Concepts)


### 1.2 响应式设计
- [Responsive Design](https://tailwindcss.com/docs/responsive-design)
- 断点系统: `sm:`, `md:`, `lg:`, `xl:`, `2xl:`
- Mobile-first 默认策略

### 1.3 深色模式
- [Dark Mode](https://tailwindcss.com/docs/dark-mode)
- `dark:` 前缀
- class 策略 vs media 策略

### 1.4 状态变体
- [Hover, Focus, & Other States](https://tailwindcss.com/docs/hover-focus-and-other-states)
- 伪类: `hover:`, `focus:`, `active:`, `visited:`
- 伪元素: `before:`, `after:`
- 表单状态: `focus-within:`, `focus-visible:`

---

## 二、布局系统 (Layout)

### 2.1 Container
- [Container](https://tailwindcss.com/docs/container)
- 响应式容器

### 2.2 Display
- [Display](https://tailwindcss.com/docs/display)
- `block`, `inline-block`, `flex`, `grid`, `hidden`, etc.

### 2.3 Flexbox
- [Flex Direction](https://tailwindcss.com/docs/flex-direction)
- [Flex Wrap](https://tailwindcss.com/docs/flex-wrap)
- [Flex](https://tailwindcss.com/docs/flex) - grow/shrink
- [Flex Grow/Shrink](https://tailwindcss.com/docs/flex-grow)
- [Order](https://tailwindcss.com/docs/order)
- [Justify Content](https://tailwindcss.com/docs/justify-content)
- [Justify Items](https://tailwindcss.com/docs/justify-items)
- [Justify Self](https://tailwindcss.com/docs/justify-self)
- [Align Content](https://tailwindcss.com/docs/align-content)
- [Align Items](https://tailwindcss.com/docs/align-items)
- [Align Self](https://tailwindcss.com/docs/align-self)

### 2.4 Grid
- [Grid Template Columns](https://tailwindcss.com/docs/grid-template-columns)
- [Grid Template Rows](https://tailwindcss.com/docs/grid-template-rows)
- [Grid Column/Row](https://tailwindcss.com/docs/grid-column)
- [Gap](https://tailwindcss.com/docs/gap)
- [Justify Items/Content](https://tailwindcss.com/docs/justify-items)

---

## 三、间距系统 (Spacing)

### 3.1 Padding
- [Padding](https://tailwindcss.com/docs/padding)
- `p-*`, `px-*`, `py-*`, `pt-*`, `pr-*`, `pb-*`, `pl-*`

### 3.2 Margin
- [Margin](https://tailwindcss.com/docs/margin)
- `m-*`, `mx-*`, `my-*`, `mt-*`, `mr-*`, `mb-*`, `ml-*`
- `-auto` 用于居中

### 3.3 Space Between
- [Space Between](https://tailwindcss.com/docs/space)
- `space-x-*`, `space-y-*` - 子元素间距

### 3.4 间距比例
```
0: 0px
0.5: 0.125rem (2px)
1: 0.25rem (4px)
2: 0.5rem (8px)
3: 0.75rem (12px)
4: 1rem (16px)
5: 1.25rem (20px)
6: 1.5rem (24px)
8: 2rem (32px)
10: 2.5rem (40px)
12: 3rem (48px)
16: 4rem (64px)
20: 5rem (80px)
24: 6rem (96px)
32: 8rem (128px)
40: 10rem (160px)
48: 12rem (192px)
56: 14rem (224px)
64: 16rem (256px)
72: 18rem (288px)
80: 20rem (320px)
96: 24rem (384px)
```

---

## 四、尺寸系统 (Sizing)

### 4.1 Width
- [Width](https://tailwindcss.com/docs/width)
- `w-*`: 固定宽度、百分比、特殊值 (auto, full, screen, min, max)

### 4.2 Height
- [Height](https://tailwindcss.com/docs/height)
- `h-*`: 同上

### 4.3 Max-Width/Height
- [Max-Width](https://tailwindcss.com/docs/max-width)
- [Max-Height](https://tailwindcss.com/docs/max-height)

### 4.4 Min-Width/Height
- [Min-Width](https://tailwindcss.com/docs/min-width)
- [Min-Height](https://tailwindcss.com/docs/min-height)

---

## 五、排版 (Typography)

### 5.1 字体
- [Font Family](https://tailwindcss.com/docs/font-family)
- `font-sans`, `font-serif`, `font-mono`

### 5.2 字体大小
- [Font Size](https://tailwindcss.com/docs/font-size)
- `text-xs` 到 `text-9xl`

### 5.3 字重
- [Font Weight](https://tailwindcss.com/docs/font-weight)
- `font-thin` 到 `font-black`

### 5.4 行高与字母间距
- [Line Height](https://tailwindcss.com/docs/line-height)
- `leading-*`
- [Letter Spacing](https://tailwindcss.com/docs/letter-spacing)
- `tracking-*`

### 5.5 文本样式
- [Text Alignment](https://tailwindcss.com/docs/text-align)
- `text-left`, `text-center`, `text-right`, `text-justify`
- [Text Color](https://tailwindcss.com/docs/text-color)
- `text-*`
- [Text Decoration](https://tailwindcss.com/docs/text-decoration)
- `underline`, `line-through`, `no-underline`
- [Text Transform](https://tailwindcss.com/docs/text-transform)
- `uppercase`, `lowercase`, `capitalize`
- [Text Overflow](https://tailwindcss.com/docs/text-overflow)
- `truncate`, `text-ellipsis`, `text-clip`

### 5.6 列表样式
- [List Style Type](https://tailwindcss.com/docs/list-style-type)
- [List Style Position](https://tailwindcss.com/docs/list-style-position)

---

## 六、背景与边框 (Backgrounds & Borders)

### 6.1 背景颜色
- [Background Color](https://tailwindcss.com/docs/background-color)
- `bg-*`

### 6.2 背景图片
- [Background Image](https://tailwindcss.com/docs/background-image)
- `bg-gradient-to-*` 渐变

### 6.3 边框半径
- [Border Radius](https://tailwindcss.com/docs/border-radius)
- `rounded-*`: 从 `rounded-none` 到 `rounded-3xl`

### 6.4 边框样式/宽度/颜色
- [Border Width](https://tailwindcss.com/docs/border-width)
- [Border Color](https://tailwindcss.com/docs/border-color)
- [Border Style](https://tailwindcss.com/docs/border-style)

### 6.5 阴影
- [Box Shadow](https://tailwindcss.com/docs/box-shadow)
- `shadow-sm` 到 `shadow-2xl`, `shadow-inner`, `shadow-none`

### 6.6 透明度
- [Opacity](https://tailwindcss.com/docs/opacity)
- `opacity-*`

---

## 七、效果 (Effects)

### 7.1 混合模式
- [Mix Blend Mode](https://tailwindcss.com/docs/mix-blend-mode)
- [Background Blend Mode](https://tailwindcss.com/docs/background-blend-mode)

### 7.2 滤镜
- [Blur](https://tailwindcss.com/docs/blur)
- [Brightness](https://tailwindcss.com/docs/brightness)
- [Contrast](https://tailwindcss.com/docs/contrast)
- [Drop Shadow](https://tailwindcss.com/docs/drop-shadow)
- [Grayscale](https://tailwindcss.com/docs/grayscale)
- [Hue Rotate](https://tailwindcss.com/docs/hue-rotate)
- [Invert](https://tailwindcss.com/docs/invert)
- [Saturate](https://tailwindcss.com/docs/saturate)
- [Sepia](https://tailwindcss.com/docs/sepia)

---

## 八、变换与过渡 (Transforms & Transitions)

### 8.1 变换
- [Transform Origin](https://tailwindcss.com/docs/transform-origin)
- [Scale](https://tailwindcss.com/docs/scale)
- [Rotate](https://tailwindcss.com/docs/rotate)
- [Translate](https://tailwindcss.com/docs/translate)
- [Skew](https://tailwindcss.com/docs/skew)

### 8.2 过渡与动画
- [Transition Property](https://tailwindcss.com/docs/transition-property)
- [Transition Duration](https://tailwindcss.com/docs/transition-duration)
- [Transition Timing Function](https://tailwindcss.com/docs/transition-timing-function)
- [Transition Delay](https://tailwindcss.com/docs/transition-delay)
- [Animation](https://tailwindcss.com/docs/animation)
- `spin`, `ping`, `pulse`, `bounce`

---

## 九、交互 (Interactivity)

### 9.1 光标
- [Cursor](https://tailwindcss.com/docs/cursor)
- `cursor-pointer`, `cursor-not-allowed`, etc.

### 9.2 用户选择
- [User Select](https://tailwindcss.com/docs/user-select)
- `select-none`, `select-text`, `select-all`

### 9.3 指针事件
- [Pointer Events](https://tailwindcss.com/docs/pointer-events)
- `pointer-events-none`, `pointer-events-auto`

### 9.4 其他
- [Resize](https://tailwindcss.com/docs/resize)
- [Scroll Behavior](https://tailwindcss.com/docs/scroll-behavior)
- [Scroll Snap](https://tailwindcss.com/docs/scroll-snap)

---

## 十、SVG (SVG)

### 10.1 SVG 填充与描边
- [Fill](https://tailwindcss.com/docs/fill)
- [Stroke](https://tailwindcss.com/docs/stroke)
- [Stroke Width](https://tailwindcss.com/docs/stroke-width)

---

## 十一、高级功能 (Advanced Features)

### 11.1 配置
- [Configuration](https://tailwindcss.com/docs/configuration)
- `tailwind.config.js` 自定义主题

### 11.2 任意值 (JIT Mode)
- [Arbitrary Values](https://tailwindcss.com/docs/adding-custom-styles#using-arbitrary-values)
- `w-[137px]`, `bg-[#1da1f2]`, `grid-cols-[repeat(auto-fit,minmax(200px,1fr))]`

### 11.3 任意变体
- [Arbitrary Variants](https://tailwindcss.com/docs/features#arbitrary-variants)
- `[&:nth-child(3)]:bg-red-500`

### 11.4 任意属性
- [Arbitrary Properties](https://tailwindcss.com/docs/adding-custom-styles#arbitrary-properties)
- `[mask-type:luminance]`, `[--scroll-offset:56px]`

### 11.5 @apply 指令
- [Functions & Directives](https://tailwindcss.com/docs/functions-and-directives)
- 提取组件类

### 11.6 层级
- [Layer](https://tailwindcss.com/docs/using-with-preprocessors#css-layers)
- `@layer base`, `@layer components`, `@layer utilities`

---

## 十二、主题定制 (Theme Customization)

### 12.1 颜色
- [Colors](https://tailwindcss.com/docs/customizing-colors)
- 预设颜色色板

### 12.2 间距比例
- [Spacing](https://tailwindcss.com/docs/customizing-spacing)
- 自定义间距比例

### 12.3 断点
- [Breakpoints](https://tailwindcss.com/docs/screens)
- 自定义断点

### 12.4 字体
- [Font Family](https://tailwindcss.com/docs/font-family)
- 自定义字体栈

---

## 十三、插件生态 (Plugins)

### 13.1 官方插件
- [Typography Plugin](https://tailwindcss.com/docs/typography-plugin)
- [Forms Plugin](https://tailwindcss.com/docs/forms)
- [Aspect Ratio](https://tailwindcss.com/docs/aspect-ratio)
- [Container Queries](https://tailwindcss.com/docs/container-queries)

### 13.2 社区插件
- [tailwindcss-animate](https://github.com/motion-canvas/motion-canvas)
- [tailwind-merge](https://github.com/dcastil/tailwind-merge)
- [tailwind-variants](https://github.com/nerdbird/tailwind-variants)

---

## 十四、最佳实践 (Best Practices)

1. **Mobile-First**: 从默认样式开始,逐步添加断点
2. **组件抽象**: 使用 `@apply` 或组件库提取重复样式
3. **任意值谨慎使用**: JIT 模式虽强大,但应优先使用预设值保持一致性
4. **类名排序**: 使用 [Prettier Plugin](https://github.com/tailwindlabs/prettier-plugin-tailwindcss) 自动排序
5. **CSS-in-JS 结合**: 在 React 中可使用 [clsx](https://github.com/lukeed/clsx) 或 [cn](https://github.com/dcastil/tailwind-merge) 工具

---

## 十五、学习路径推荐

```
1. 核心概念 (Utility-First, 响应式, 状态变体)
   ↓
2. 布局系统 (Flex, Grid)
   ↓
3. 间距与尺寸 (Spacing, Sizing)
   ↓
4. 排版 (Typography)
   ↓
5. 背景与边框
   ↓
6. 效果与过渡
   ↓
7. 高级功能 (任意值, @apply, 配置)
   ↓
8. 插件生态
```

---

## 十六、常用速查代码片段

```html
<!-- Flex 居中 -->
<div class="flex items-center justify-center">

<!-- Grid 网格 -->
<div class="grid grid-cols-3 gap-4">

<!-- 响应式卡片 -->
<div class="p-6 bg-white rounded-lg shadow-md hover:shadow-lg transition-shadow">

<!-- 渐变背景 -->
<div class="bg-gradient-to-r from-purple-500 to-pink-500">

<!-- 固定头部 + 内容区域 -->
<div class="fixed top-0 w-full bg-white z-50">
<div class="pt-20">
```
