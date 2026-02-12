在 Formily（尤其是 **@formily/react + @formily/antd** 或其他 UI 桥接包）中，**新增扩展 / 自定义组件是非常方便且设计上高度友好的**，这也是它在2025–2026年中国企业中后台、自研低代码场景中长期保持极高使用率的核心原因之一。

Formily 把“扩展性”放在非常核心的位置，基本所有常见的扩展需求都可以在**几行到几十行代码**内完成，且基本不破坏原有生态。以下按实际使用频率从高到低排序，列出最主流的几种“新增扩展”方式，以及真实便捷度评估。

### 1. 最常用、最方便的方式：自定义组件（Custom Component）—— 90%+ 场景首选

**便捷度**：★★★★★（最推荐，新增一个组件通常5–15分钟）

**核心机制**：通过 `x-component` 字段指定组件名，前端通过 `component` 属性（或全局注册）注入你想要的 React 组件。

**步骤 & 代码示例**（2025–2026 仍然是标准做法）

```tsx
// 1. 写一个你自己的业务组件（可以是已有组件的包装）
import { observer } from '@formily/react'
import { Input } from 'antd'

const CustomUserInput = observer((props) => {
  const field = useField()  // 可以拿到当前 Field 的完整上下文（value、errors、required 等）

  return (
    <Input
      {...props}
      value={field.value}
      onChange={(e) => field.onInput(e.target.value)}
      addonBefore={<UserOutlined />}
      status={field.invalid ? 'error' : undefined}
      suffix={field.loading ? <Spin size="small" /> : null}  // 联动 loading 状态
    />
  )
})

// 2. 在 Form 或 SchemaField 里使用（局部注入）
<Field
  name="creator"
  title="创建人"
  required
  decorator={[FormItem, { tooltip: '支持搜索选择' }]}
  component={[
    CustomUserInput,               // ← 直接传组件本身
    { placeholder: '输入姓名或工号搜索', allowClear: true }  // 第二个元素是 props
  ]}
/>

// 3. 更推荐：全局注册（一次注册，到处用 x-component）
import { createComponentSchema } from '@formily/antd'  // 或手动维护一张 map

// 在项目入口或 form 提供者里注册
const components = {
  UserInput: CustomUserInput,
  DeptTreeSelect: DeptTreeSelectComponent,   // 你的部门树
  RichTextQuill: QuillWrapper,
  FlowStatusTag: CustomStatusTag,
  // ... 可以无限加
}

// 然后在 Schema 中写：
{
  "creator": {
    "type": "string",
    "title": "创建人",
    "required": true,
    "x-component": "UserInput",           // ← 直接用注册后的名字
    "x-component-props": {
      "placeholder": "输入姓名或工号搜索",
      "allowClear": true
    },
    "x-decorator": "FormItem",
    "x-decorator-props": { "tooltip": "支持模糊搜索" }
  }
}
```

**为什么这么方便？**
- 无需改 Formily 源码
- 组件可以直接使用 Formily 的 `useField()`、`useForm()` 等 hooks，天然拿到校验、联动、loading 等状态
- 支持 `[Component, props]` 元组写法，也支持字符串（全局注册后）
- 几乎所有 antd / semi / element-plus 组件都可以零成本包装后注册

### 2. 扩展 x- 开头的自定义协议字段（x-xxx）

**便捷度**：★★★★☆（中等偏上，适合需要深度定制协议的场景）

Formily 允许你在 schema 里加任意 `x-` 开头的字段，并在渲染组件或 reactions 里读取它们。

**典型用法**（例如新增 x-fetch-on-mount）

```tsx
// 自定义组件里读取
const MySelect = observer((props) => {
  const field = useField()
  const extra = field.props?.['x-fetch-on-mount']   // ← 读取自定义扩展字段

  useEffect(() => {
    if (extra) {
      fetchOptions().then(field.setDataSource)
    }
  }, [])

  return <Select {...props} />
})

// schema 写法
{
  "department": {
    "x-component": "MySelect",
    "x-fetch-on-mount": true,          // ← 自定义扩展字段
    "x-component-props": { ... }
  }
}
```

**再高级一点**：可以用 `mapProps` / `mapReadPretty` 来统一处理自定义 x- 字段（@formily/react 提供的高阶工具）

### 3. 自定义 Decorator（包裹器，如 FormItem 增强）

**便捷度**：★★★★

常用于统一加 tooltip、权限控制、权限水印等。

```tsx
const AuthFormItem = (props) => {
  const hasPermission = checkPermission(props['x-permission-code'])
  if (!hasPermission) return null

  return <FormItem {...props} />
}

// 全局替换或局部使用
{
  "x-decorator": "AuthFormItem",
  "x-decorator-props": { "x-permission-code": "view:creator" }
}
```

### 4. 自定义 Reactions / Effects / 全局 Scope（联动扩展）

**便捷度**：★★★★☆

Formily 的 reactions 系统本身就极强，你可以：

- 写 `x-reactions` 字符串表达式（最简单）
- 写函数 reactions
- 全局注入 scope 方法（例如 `$formatCurrency`、`api.fetchUser` 等）

```json
{
  "price": { "x-reactions": "{{ $self.value * $deps.quantity }}" }
}
```

或在 `<Form scope={{ api, format }}>` 里注入全局工具函数。

### 便捷度总结（2025–2026 真实体验）

| 扩展类型               | 代码量 | 学习成本 | 复用性 | 推荐指数 | 适用场景占比 |
|------------------------|--------|----------|--------|----------|--------------|
| 自定义组件（x-component） | 5–30行 | 低       | ★★★★★  | ★★★★★    | 85%+         |
| 自定义 x- 协议字段     | 10–50行| 中       | ★★★★   | ★★★★     | 常见         |
| 自定义 Decorator       | 10–40行| 低–中    | ★★★★   | ★★★★     | 权限/布局    |
| 自定义 Reactions/Scope | 5–100行| 中–高    | ★★★★★  | ★★★★★    | 复杂联动     |
| 改动 Formily 内核      | —      | 极高     | —      | 不推荐   | 几乎不用     |

**一句话结论**：
在 Formily 里**新增扩展极其方便**，尤其是自定义组件，几乎就是“写个 React 组件 → 注册或直接传 → schema 里写 x-component 名” 三步走。绝大多数企业团队在使用 1–2 周后，就能以极低成本不断新增业务组件（选人、组织树、流程状态、级联选择器、动态表格等），这也是 Formily 比很多其他方案更“经得起折腾”的根本原因。

如果你们已经有具体的业务组件想接入（例如部门级联、人员多选、富文本带权限、附件带预览等），可以告诉我组件的大致 props 和特殊需求，我可以直接给你最简洁的包装 + 注册代码。

产品