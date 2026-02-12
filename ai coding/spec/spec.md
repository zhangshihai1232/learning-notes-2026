
[openspec](https://github.com/Fission-AI/OpenSpec)

## 相关文档

- [OpenSpec specs/ 目录来源详解](openspec_specs_origin.md) - specs/ 目录从哪里来？初始状态、归档合并机制、首个规范如何诞生
- [OpenSpec 使用指南](openspec_usage.md) - OpenSpec 安装、完整工作流、CLI 命令、斜杠命令速查表和实际示例
- [OpenSpec 原理研究](openspec_research.md) - OpenSpec 核心概念、目录结构、增量格式、命令参考等完整研究
- [OpenSpec 工作流原理深度解析](openspec_workflow_internals.md) - AI IDE 集成机制、斜杠命令、AGENTS.md 触发原理等深度解析
- [Spec Kit 使用指南](speckit_usage.md) - Spec Kit 安装、基本用法、完整工作流示例和斜杠命令参考


核心概念：
1. change
2. spec

```
openspec/
├── specs/                              ← 📋 当前的系统规范（真相）
│   └── (空的！没有任何文件)             ← 这才是系统"现在有什么功能"
│
├── changes/                            ← 🔄 变更提案（将要做什么）
│   └── (空的 - 所有变更都归档了)
│
└── changes/archive/                    ← 📚 变更历史（曾经做过什么）
    └── 2025-12-31-remove-quiz-usage-tips/
        ├── proposal.md                 ← 提案说明
        ├── tasks.md                    ← 任务清单
        └── specs/                      ← 📝 这个变更的增量（delta）
            └── demo-ui/
                └── spec.md             ← 记录"这次变更想移除什么"
```
