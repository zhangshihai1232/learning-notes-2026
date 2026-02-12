
```bash
CLAUDE.md (入口)
    ↓ 指向
openspec/AGENTS.md (流程)
    ↓ 依赖
    ├─→ project.md (约定)
    ├─→ specs/ (现状)
    └─→ changes/ (变更)
         ├─→ proposal.md (为什么)
         ├─→ tasks.md (做什么)
         └─→ design.md (怎么做)
```

**关键点**：
- CLAUDE.md 是**入口**，不包含内容，只指向 AGENTS.md
- AGENTS.md 是**流程手册**，告诉你按什么顺序读其他文件
- project.md 是**项目约定**，所有提案都依赖它
- proposal.md/tasks.md/design.md 是**具体提案**，依赖 project.md