# OpenSpec 在 Claude Code 中的完整架构图

## 文件和命令依赖关系图

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          OpenSpec 完整依赖架构                               │
└─────────────────────────────────────────────────────────────────────────────┘

    用户输入
        │
        ├─────────────────────────────────────────────────────────────────┐
        │                                                                 │
        ▼                                                                 ▼
   ┌────────────────┐                                          ┌────────────────┐
   │ 斜杠命令方式    │                                          │ AGENTS.md 触发 │
   │ (Claude Code)  │                                          │ (通用方式)     │
   └────────┬───────┘                                          └────────┬───────┘
            │                                                           │
            ▼                                                           ▼
┌──────────────────────────────┐                      ┌──────────────────────────────┐
│  .claude/commands/           │                      │  项目根目录 AGENTS.md         │
│  (斜杠命令定义)               │                      │  (关键词检测)                 │
├──────────────────────────────┤                      └──────────────┬───────────────┘
│ 📄 openspec:proposal.md      │                                     │
│    ↳ 读取 @/openspec/AGENTS.md│                                     │
│    ↳ 创建变更结构             │                                     │
│                              │                                     │
│ 📄 openspec:apply.md         │                                     │
│    ↳ 读取 tasks.md           │                                     │
│    ↳ 实现代码                 │                                     │
│                              │                                     │
│ 📄 openspec:archive.md       │                                     │
│    ↳ 合并规范到 specs/        │                                     │
│    ↳ 归档变更                 │                                     │
└──────────────┬───────────────┘                                     │
               │                                                    │
               └────────────────────────────────┬─────────────────────┘
                                                │
                                                ▼
                    ┌──────────────────────────────────────────────┐
                    │         openspec/AGENTS.md                   │
                    │         (工作流总控手册)                       │
                    ├──────────────────────────────────────────────┤
                    │ • 定义完整工作流                             │
                    │ • 告诉 AI 如何读取其他文件                   │
                    │ • 规定规范格式标准                            │
                    └──────────────┬───────────────────────────────┘
                                   │
                    ┌──────────────┼──────────────┬──────────────┐
                    │              │              │              │
                    ▼              ▼              ▼              ▼
        ┌───────────────┐ ┌───────────────┐ ┌───────────────┐ ┌───────────────┐
        │ project.md    │ │ specs/        │ │ changes/      │ │ AGENTS.md     │
        │ (项目约定)     │ │ (当前规范)     │ │ (变更提案)     │ │ (详细指令)     │
        └───────────────┘ └───────────────┘ └───────┬───────┘ └───────────────┘
                                                       │
                                        ┌──────────────┼──────────────┐
                                        │              │              │
                                        ▼              ▼              ▼
                            ┌─────────────────┐ ┌────────────┐ ┌────────────┐
                            │ active/         │ │ archive/   │ │ (可选)      │
                            │ (活跃变更)       │ │ (已归档)    │ │             │
                            └────────┬────────┘ └────────────┘ └────────────┘
                                     │
                                     ▼
                        ┌─────────────────────────────┐
                        │  变更文件夹结构:             │
                        │  feat-xxx/                  │
                        │  ├── proposal.md (为什么)   │
                        │  ├── tasks.md (做什么)      │
                        │  ├── design.md (怎么做,可选)│
                        │  └── specs/ (增量 delta)    │
                        │      ├── ADDED              │
                        │      ├── MODIFIED           │
                        │      └── REMOVED            │
                        └─────────────────────────────┘
```

## 工作流时序图 (命令视角)

```
阶段 1: 初始化
─────────────────────────────────────────────────────────────
$ openspec init
        │
        ├── 创建 openspec/ 目录结构
        │
        ├── 生成 openspec/AGENTS.md
        │
        ├── 生成 openspec/project.md (模板)
        │
        └── 写入 .claude/commands/
            ├── openspec:proposal.md
            ├── openspec:apply.md
            └── openspec:archive.md


阶段 2: 创建提案
─────────────────────────────────────────────────────────────
用户: /openspec:proposal "添加用户搜索"
        │
        ▼
.claude/commands/openspec:proposal.md 被触发
        │
        ├── 读取 @/openspec/AGENTS.md (工作流指南)
        │
        ├── 读取 @/openspec/project.md (项目约定)
        │
        ├── 读取 @/openspec/specs/ (现有规范)
        │
        └── 创建 openspec/changes/add-user-search/
            ├── proposal.md
            ├── tasks.md
            └── specs/users/spec.md (增量)


阶段 3: 审查与对齐
─────────────────────────────────────────────────────────────
用户: openspec validate add-user-search
        │
        └── OpenSpec CLI 检查格式和结构

用户: openspec show add-user-search
        │
        └── 展示提案详情

用户: "添加角色筛选功能" (对话修改)
        │
        └── AI 更新 proposal.md 和 tasks.md
            (反复迭代直到满意)


阶段 4: 实现任务
─────────────────────────────────────────────────────────────
用户: /openspec:apply add-user-search
        │
        ▼
.claude/commands/openspec:apply.md 被触发
        │
        ├── 读取 openspec/changes/add-user-search/tasks.md
        │
        ├── 逐任务实现:
        │   ├── [ ] 1.1 创建数据模型
        │   ├── [ ] 1.2 实现 API 端点
        │   ├── [ ] 2.1 创建搜索组件
        │   └── ...
        │
        └── 更新任务完成状态


阶段 5: 归档变更
─────────────────────────────────────────────────────────────
用户: /openspec:archive add-user-search
        │
        ▼
.claude/commands/openspec:archive.md 被触发
        │
        ├── 读取 openspec/changes/add-user-search/
        │
        ├── 合并 specs/ 增量到 openspec/specs/
        │
        └── 移动到 openspec/changes/archive/2026-01-12-add-user-search/
```

## 文件依赖关系矩阵

| 文件 | 被谁依赖 | 依赖谁 | 作用 |
|------|---------|--------|------|
| **openspec/AGENTS.md** | 所有斜杠命令、根目录 AGENTS.md | 无 | 工作流总控 |
| **openspec/project.md** | proposal 命令、所有变更提案 | 无 | 项目约定 |
| **openspec/specs/** | proposal 命令、变更提案 | project.md | 当前真相源 |
| **.claude/commands/openspec:proposal.md** | 用户输入 | openspec/AGENTS.md | 创建提案 |
| **.claude/commands/openspec:apply.md** | 用户输入 | changes/*/tasks.md | 实现任务 |
| **.claude/commands/openspec:archive.md** | 用户输入 | changes/* | 归档变更 |
| **changes/*/proposal.md** | tasks.md, specs/ | project.md, specs/ | 变更说明 |
| **changes/*/tasks.md** | apply 命令 | proposal.md | 任务清单 |
| **changes/*/specs/** | archive 命令 | specs/ (参考) | 规范增量 |
| **根目录 AGENTS.md** | AI 工具自动触发 | openspec/AGENTS.md | 通用入口 |

## 数据流向图

```
                    ┌─────────────────┐
                    │   用户输入       │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
        斜杠命令        关键词触发      CLI 命令
              │              │              │
              │         ┌────┴─────┐        │
              │         │          │        │
              ▼         ▼          ▼        ▼
    ┌──────────────┐  触发检测   ┌──────────────┐
    │ .claude/     │  ────────>  │ AGENTS.md    │
    │ commands/    │             │ (根目录)      │
    └──────┬───────┘             └──────┬───────┘
           │                            │
           └────────────┬───────────────┘
                        │
                        ▼
              ┌─────────────────┐
              │ openspec/       │
              │ AGENTS.md       │
              └────────┬────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
        ▼              ▼              ▼
   ┌─────────┐   ┌─────────┐   ┌──────────┐
   │project  │   │ specs/  │   │ changes/ │
   │.md      │   │         │   │          │
   └─────────┘   └─────────┘   └────┬─────┘
                                    │
                        ┌───────────┼───────────┐
                        │           │           │
                        ▼           ▼           ▼
                  ┌─────────┐ ┌─────────┐ ┌──────────┐
                  │proposal │ │ tasks   │ │ specs    │
                  │.md      │ │.md      │ │(增量)    │
                  └─────────┘ └─────────┘ └──────────┘
                        │           │           │
                        └───────────┼───────────┘
                                    │
                        ┌───────────▼───────────┐
                        │   归档后合并到 specs/  │
                        └───────────────────────┘
```

## 关键路径

### 路径 1: 创建提案
```
用户输入 → .claude/commands/openspec:proposal.md
         → openspec/AGENTS.md
         → openspec/project.md
         → openspec/specs/
         → 创建 openspec/changes/feat-xxx/
```

### 路径 2: 实现任务
```
用户输入 → .claude/commands/openspec:apply.md
         → openspec/changes/feat-xxx/tasks.md
         → 编写代码
         → 更新任务状态
```

### 路径 3: 归档变更
```
用户输入 → .claude/commands/openspec:archive.md
         → openspec/changes/feat-xxx/
         → 合并到 openspec/specs/
         → 移动到 openspec/changes/archive/
```

### 路径 4: AGENTS.md 触发 (通用)
```
AI 检测关键词 → 项目根目录 AGENTS.md
              → openspec/AGENTS.md
              → 执行工作流
```

## 核心概念总结

### 1. 双文件夹模型
- **specs/**: 稳定的真相源 (只读除非归档)
- **changes/**: 活跃的提案 (可编辑)

### 2. 三种触发方式
- **斜杠命令** (Claude Code 原生,最佳体验)
- **AGENTS.md** (通用,关键词触发)
- **CLI 命令** (命令行验证)

### 3. 增量格式
只记录变更: ADDED / MODIFIED / REMOVED

### 4. 无需 API 密钥
所有交互通过文件系统完成

---

*本文档展示了 OpenSpec 在 Claude Code 中完整的文件依赖关系和工作流机制*
