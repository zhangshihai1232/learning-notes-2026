
# 创建一个简答的tiptap扩展

版本信息
```
nextjs：15
react: 18
tailwind: 4.1
tiptap3.0
shadcn
```


**第一步**：完全创建nextjs
```bash
npx create-next-app@15.5.9 ./
```


**第二步**：安装tiptap依赖
```
npm install @tiptap/react @tiptap/pm @tiptap/starter-kit
```


**第三步**：集成tiptap
```ts
'use client'

import { useEditor, EditorContent } from '@tiptap/react'
import StarterKit from '@tiptap/starter-kit'

const Tiptap = () => {
  const editor = useEditor({
    extensions: [StarterKit],
    content: '<p>Hello World! 🌎️</p>',
    // Don't render immediately on the server to avoid SSR issues
    immediatelyRender: false,
  })

  return <EditorContent editor={editor} />
}

export default Tiptap
```



