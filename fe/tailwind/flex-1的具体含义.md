
- **flex-none**：不会增长和收缩
- **flex-auto**：根据内容大小增长和收缩
- **flex-initial**：flex: 0 auto 允许收缩，不允许增长
```jsx
<div class="flex">
  <div class="w-14 flex-none ...">01</div>
  <div class="w-64 flex-1 ...">02</div>
  <div class="w-32 flex-1 ...">03</div>
</div>
```


## flex-1, flex-2, flex-3... 的含义

这些类实际上对应 CSS 的 `flex` 属性，是 `flex-grow`, `flex-shrink` 和 `flex-basis` 的简写。

- **flex-1**: 等同于 CSS `flex: 1 1 0%`
    - `flex-grow: 1` - 可以增长
    - `flex-shrink: 1` - 可以收缩
    - `flex-basis: 0%` - 基础大小为0%，忽略初始宽度

- **flex-2**: 等同于 CSS `flex: 2 1 0%`
    - 增长比例是 flex-1 的两倍

- **flex-3**: 等同于 CSS `flex: 3 1 0%`
    - 增长比例是 flex-1 的三倍


```jsx
<div class="flex">
  <div class="w-14 flex-none">固定宽度</div>
  <div class="w-64 flex-1">占用剩余空间的一半</div>
  <div class="w-32 flex-1">占用剩余空间的一半</div>
</div>
```


# flex-1

flex-1是：1 1 0%`

在 CSS 中，`flex: X Y Z` 是以下三个属性的简写：
- `flex-grow: X` → **有多余空间时，按比例扩张**
- `flex-shrink: Y` → **空间不足时，按比例压缩**
- `flex-basis: Z` → **“基准大小”——布局前先给它多大？**

`flex-basis: 0%`：<font color="#ff0000">完全忽略</font>设置的宽度，以及内容宽度，完全按照grow的比例
> 即：如果内容较长，直接被阶段

```tsx
<div class="flex w-96">
  <div class="w-64 flex-1 bg-red-300">内容很长但会被压缩</div>
  <div class="w-32 flex-1 bg-blue-300">短</div>
</div>
```


这种强制的截断空间，对于文本会造成换行如换行一类的问题 [[flex-1的换行问题]]



# flex-basis: auto 

## 增长

只瓜分多余的，**但是如果超出了容器，只有auto需要判断是否收缩**

- 先按元素的“自然宽度”（内容宽度 + `width` 设置）作为基础
- **多余空间才按 `flex-grow` 分配**
- **空间不足时才按 `flex-shrink` 压缩**

```jsx
<div class="flex w-96">
  <div class="w-64 flex-auto bg-red-300">宽</div>
  <div class="w-32 flex-auto bg-blue-300">窄</div>
</div>
```

→ 如果 `w-64 + w-32 = 80 + 40 = 120px` 小于容器 `w-96 = 24rem = 384px`， 那么剩余 `384 - 120 = 264px` 会按 `flex-grow`（默认为1）平分。

## 收缩
基本是按照原来的大小，等比例收缩多余的量，最终的效果是相对大小不变
```jsx
<div class="flex w-64"> <!-- 容器 256px -->
  <div class="w-32 flex-auto bg-red-300">A</div>    <!-- 自然宽 128px -->
  <div class="w-64 flex-auto bg-blue-300">B</div>   <!-- 自然宽 256px -->
</div>
```

### 计算过程：

1. **总自然宽度** = 128 + 256 = **384px**
2. **需要收缩总量** = 384 - 256 = **128px**
3. **收缩权重**：
    - A: `1 × 128 = 128`
    - B: `1 × 256 = 256`
    - 总权重 = 128 + 256 = 384
4. **各自收缩量**：
    - A 收缩 = 128 × (128/384) ≈ **42.7px**
    - B 收缩 = 128 × (256/384) ≈ **85.3px**
5. **最终宽度**：
    - A: 128 - 42.7 ≈ **85.3px**
    - B: 256 - 85.3 ≈ **170.7px**

👉 **结果：B 收缩的绝对值是 A 的 2 倍！**

只有当所有项目的 **`flex-basis` 相同** 时，`flex-shrink=1` 才会导致平均收缩，这需要单独设置
```jsx
<div class="flex w-48">
  <div class="basis-32 flex-shrink">A</div>  <!-- flex-basis: 32px -->
  <div class="basis-32 flex-shrink">B</div>  <!-- flex-basis: 32px -->
</div>
```