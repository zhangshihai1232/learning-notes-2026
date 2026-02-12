![[Pasted image 20260105111940.png]]

#### 代码
```tsx
<div className="flex gap-4">
	<div className="relative">
	  <div className="px-1 py-4 bg-gradient-to-br from-blue-400 to-blue-600 text-white font-bold rounded-lg shadow-md">
		短文字
	  </div>
	  <div className="absolute -bottom-8 left-1/2 -translate-x-1/2 text-xs text-gray-500 whitespace-nowrap">
		保持内容尺寸
	  </div>
	</div>
	
	<div className="relative">
	  <div className="px-6 py-4 bg-gradient-to-br from-green-400 to-green-600 text-white font-bold rounded-lg shadow-md">
		中等长度的
	  </div>
	  <div className="absolute -bottom-8 left-1/2 -translate-x-1/2 text-xs text-gray-500 whitespace-nowrap">
		保持内容尺寸
	  </div>
	</div>
	
	<div className="relative">
	  <div className="px-6 py-4 bg-gradient-to-br from-red-400 to-red-600 text-white font-bold rounded-lg shadow-md">
		很长很长的文字内容需要更多空间
	  </div>
	  <div className="absolute -bottom-8 left-1/2 -translate-x-1/2 text-xs text-gray-500 whitespace-nowrap">
		保持内容尺寸
	  </div>
	</div>
</div>
```


收缩现象
1. 假设蓝色部分持续增大：
```
总宽度 = 左 padding + 内容宽度 + 右 padding
px-10:  40px + 内容 + 40px
px-20:  80px + 内容 + 80px  ← 更宽
```
2. flex空间不足：会触发收缩(flex-shrink: 1)，内部可用宽度变小
3. 当收缩后，div空间可能被压缩的很窄，会换行

默认flex：
```css
flex-grow: 0    /* 不增长 */
flex-shrink: 1  /* 会收缩 ← 这是默认值！ */
flex-basis: auto /* 基于内容 */
```


方案
- 禁止换行
- 设置最小宽度
- 禁止收缩：

## 默认等比例收缩

1. 计算超出多少：比如实际需要: 632px > 600px (空间不足！)，那就是32px
2. 计算各自收缩多少：按照各自横向的比例， 分摊32px的收缩

假设有一个 flex 容器，宽度 **600px**，里面有 3 个元素：

```
容器总宽度: 600px
┌─────────────────────────────────────────┐
│  Flex Container                         │
│  ┌────┐ ┌─────────┐ ┌───────────────┐  │
│  │ A  │ │    B    │ │       C       │  │
│  │100px│ │  200px  │ │    300px      │  │
│  └────┘ └─────────┘ └───────────────┘  │
└─────────────────────────────────────────┘

原始总宽度: 100 + 200 + 300 = 600px
gap-4: 16px * 2 = 32px
实际需要: 632px > 600px (空间不足！)
```

### 🔄 收缩计算

**需要收缩的空间** = 632px - 600px = **32px**


三个元素的收缩比例：

- A: 100 / 600 = 0.167 (16.7%)
- B: 200 / 600 = 0.333 (33.3%)
- C: 300 / 600 = 0.5 (50%)

**每个元素收缩的量**：

- A 收缩: 32px × 0.167 = **5.34px**
- B 收缩: 32px × 0.333 = **10.66px**
- C 收缩: 32px × 0.5 = **16px**

**收缩后**：

- A: 100px - 5.34px = **94.66px**
- B: 200px - 10.66px = **189.34px**
- C: 300px - 16px = **284px**