# OpenSpec 原理研究

## 1. 概述

OpenSpec 是一个**面向 AI 编码助手的规范驱动开发（Spec-Driven Development, SDD）**框架。它的核心理念是在编写任何代码之前，让人类和 AI 助手对要构建的内容达成一致。

**无需 API 密钥** - 这是 OpenSpec 的重要特性之一。

---

## 2. 核心原理

### 2.1 问题背景

AI 编码助手虽然强大，但当需求只存在于聊天历史中时，其行为变得**不可预测**。OpenSpec 通过一个轻量级的规范工作流，在实现之前锁定意图，从而产生**可确定、可审查的输出**。

### 2.2 三大核心成果

| 成果 | 说明 |
|------|------|
| **事前对齐** | 人类和 AI 利益相关者在工作开始前就达成规范一致 |
| **结构化变更** | 变更文件夹（提案、任务、规范更新）保持范围明确和可审计 |
| **共享可见性** | 对已提出、活跃或已归档的内容有共同视角 |

---

## 3. 目录结构原理

OpenSpec 采用**双文件夹模型**，这是其设计的核心创新：

```
openspec/
├── specs/          # 当前真相源 (Source of Truth)
│   └── auth/
│       └── spec.md # 当前认证规范
└── changes/        # 拟议更新 (Proposed Updates)
    └── add-2fa/    # AI 创建整个结构
        ├── proposal.md  # 为什么和什么变更
        ├── tasks.md     # 实现检查清单
        ├── design.md    # 技术决策（可选）
        └── specs/
            └── auth/
                └── spec.md # 增量显示添加内容
```

### 3.1 分离原理

| 目录 | 作用 | 状态 |
|------|------|------|
| `openspec/specs/` | 存储当前系统规范，是单一真相源 | 稳定、只读（除非归档更新） |
| `openspec/changes/` | 存储所有变更提案及其相关文件 | 活跃、可编辑 |

**设计优势**：
- **0→1（绿地项目）**: 两个工具都表现良好
- **1→n（棕地项目）**: OpenSpec 表现突出，特别是当更新跨越多个规范时

---

## 4. 工作流原理

OpenSpec 定义了一个清晰的四阶段工作流：

```
┌────────────────────┐
│ 1. Draft Change    │ 起草变更提案
│    Proposal        │ 与 AI 共享意图
└────────┬───────────┘
         │
         ▼
┌────────────────────┐
│ 2. Review & Align  │ 审查与对齐
│    (edit specs/    │ ◀──── 反馈循环 ─────┐
│     tasks)         │                      │
└────────┬───────────┘                      │
         │ 批准的计划                      │
         ▼                                  │
┌────────────────────┐                      │
│ 3. Implement Tasks │ 实现任务              │
│    (AI writes      │ ←────────────────────┘
│     code)          │ AI 编写代码
└────────┬───────────┘
         │
         ▼
┌────────────────────┐
│ 4. Archive &       │ 归档与更新
│    Update Specs    │ 将批准的更新合并回真相源
└────────────────────┘
```

### 4.1 阶段详解

#### 阶段 1: 起草提案 (Draft Proposal)
- 用户描述需求
- AI 创建变更文件夹结构
- 生成 `proposal.md`、初始 `tasks.md` 和规范增量

#### 阶段 2: 审查与对齐 (Review & Align)
- **反馈循环**: 用户和 AI 反复编辑规范和任务
- 直到双方对要构建的内容达成一致

#### 阶段 3: 实现任务 (Implement Tasks)
- AI 参照 agreed specs 执行任务
- 标记任务完成状态

#### 阶段 4: 归档与更新 (Archive & Update)
- 将已批准的变更合并回 `openspec/specs/`
- 更新真相源
- 变更文件夹归档

---

## 5. 增量格式原理

OpenSpec 使用**增量（Delta）**格式表示规范变更：

### 5.1 增量类型

```markdown
## ADDED Requirements
### Requirement: 新功能名称
系统必须 [描述新功能]

#### Scenario: 场景名称
- WHEN [触发条件]
- THEN [预期结果]
```

```markdown
## MODIFIED Requirements
### Requirement: 现有功能名称
[完整更新后的功能描述]

#### Scenario: 修改后的场景
- WHEN [新的触发条件]
- THEN [新的预期结果]
```

```markdown
## REMOVED Requirements
### Requirement: 废弃功能名称
[被移除的功能描述]
```

### 5.2 格式要求

| 规则 | 说明 |
|------|------|
| 需求标题 | 使用 `### Requirement: <name>` |
| 场景块 | 每个需求至少需要一个 `#### Scenario:` 块 |
| 关键词 | 使用 SHALL/MUST 表示强制性要求 |

---

## 6. AI 工具集成原理

### 6.1 原生斜杠命令 (Native Slash Commands)

支持的 AI 工具可使用内置命令：

| 命令 | 功能 |
|------|------|
| `/openspec:proposal` | 创建变更提案 |
| `/openspec:apply` | 应用变更并实现 |
| `/openspec:archive` | 归档已完成的变更 |

### 6.2 AGENTS.md 兼容性

不支持原生斜杠命令的工具可以读取 `openspec/AGENTS.md` 文件，该文件包含工作流指令。

**兼容工具**: Amp, Jules 等

### 6.3 多工具协作原理

OpenSpec 允许团队成员使用不同的 AI 工具（Claude Code, CodeBuddy, Cursor 等），同时共享相同的规范。

运行 `openspec update` 可确保代理获取最新指令和斜杠命令绑定。

---

## 7. 与其他工具的比较

### 7.1 vs. spec-kit

| 特性 | OpenSpec | spec-kit |
|------|----------|----------|
| 文件夹模型 | 双文件夹（specs/changes） | 单一模型 |
| 优势 | 1→n 场景，跨规范更新 | 0→1 绿地项目 |
| 变更跟踪 | 提案、任务、增量共存 | 结构较少 |

### 7.2 vs. Kiro.dev

| 特性 | OpenSpec | Kiro.dev |
|------|----------|----------|
| 变更组织 | 单一文件夹 `changes/feature-name/` | 分散在多个规范文件夹 |
| 功能跟踪 | 相关规范、任务、设计集中 | 跟踪较困难 |

### 7.3 vs. 无规范方法

| 特性 | 有规范 (OpenSpec) | 无规范 |
|------|------------------|--------|
| 可预测性 | 高 - 编码前达成一致 | 低 - 模糊提示生成代码 |
| 需求遗漏 | 少 | 多 |
| 意外功能 | 少 | 多 |

---

## 8. 命令参考

```bash
openspec list               # 查看活跃变更文件夹
openspec view               # 规范和变更的交互式仪表板
openspec show <change>      # 显示变更详情（提案、任务、规范更新）
openspec validate <change>  # 检查规范格式和结构
openspec archive <change> [--yes|-y]  # 归档已完成的变更（--yes 非交互式）
openspec init               # 在项目中初始化 OpenSpec
openspec update             # 刷新代理指令和斜杠命令
```

---

## 9. 项目上下文 (project.md)

`openspec/project.md` 用于定义：
- 项目级约定
- 标准
- 架构模式
- 其他应在所有变更中遵循的指南

---

## 10. 核心设计原则总结

| 原则 | 描述 |
|------|------|
| **轻量级** | 简单工作流，无 API 密钥，最少设置 |
| **棕地优先** | 超越 0→1，适用于现有项目 |
| **变更跟踪** | 提案、任务、增量共存 |
| **工具无关** | 可与任何 AI 工具配合使用 |
| **确定性输出** | 编码前锁定意图 |

---

## 11. 实际示例流程

### 示例：添加双因素认证

```bash
# 1. 用户请求
"添加双因素认证功能"

# 2. AI 创建的文件结构
openspec/
├── specs/
│   └── auth/
│       └── spec.md
└── changes/
    └── add-2fa/
        ├── proposal.md
        ├── tasks.md
        ├── design.md
        └── specs/
            └── auth/
                └── spec.md

# 3. 验证和审查
openspec list
openspec validate add-2fa
openspec show add-2fa

# 4. 迭代改进
"能为角色和团队过滤器添加验收标准吗？"

# 5. 实现变更
"规范看起来不错，让我们实现这个变更。"

# 6. 归档完成的变更
openspec archive add-2fa --yes
```

---

## 12. 技术实现细节

### 12.1 初始化过程

```bash
npm install -g @fission-ai/openspec@latest
openspec init
```

初始化时发生：
1. 提示选择原生支持的 AI 工具
2. 自动配置斜杠命令
3. 写入托管的 `AGENTS.md`
4. 创建 `openspec/` 目录结构

### 12.2 归档机制

归档操作 (`openspec archive`) 将：
1. 将变更文件夹中的增量合并到 `openspec/specs/`
2. 更新真相源
3. 将变更文件夹移动到 `openspec/archive/`

---

## 13. 团队采用策略

1. **初始化 OpenSpec** - 在仓库中运行 `openspec init`
2. **从新功能开始** - 让 AI 捕获即将进行的工作作为变更提案
3. **增量增长** - 每个变更归档到记录系统的活动规范中
4. **保持灵活** - 不同队友可使用不同 AI 工具，同时共享相同规范

---

*本文档基于 OpenSpec 官方文档深入研究分析整理。*
