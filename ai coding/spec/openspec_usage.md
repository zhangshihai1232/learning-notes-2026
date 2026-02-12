# OpenSpec 使用指南

## 1. 快速开始

### 1.1 安装

```bash
# 全局安装 OpenSpec CLI
npm install -g @fission-ai/openspec@latest

# 验证安装
openspec --version
```

### 1.2 初始化项目

```bash
# 进入项目目录
cd your-project

# 初始化 OpenSpec（交互式选择 AI 工具）
openspec init

# 或非交互式模式
openspec init --tools "all"              # 配置所有工具
openspec init --tools "claude,cursor"    # 配置特定工具
openspec init --tools "none"             # 跳过工具配置
```

初始化后创建的目录结构：

```
openspec/
├── AGENTS.md              # AI 助手详细指令
├── project.md             # 项目上下文（需要填写）
├── specs/                 # 当前规范（真相源）
└── changes/               # 活跃变更提案
    └── archive/           # 已完成的变更
```

---

## 2. 完整工作流

OpenSpec 的四阶段工作流：

```
┌────────────────────┐
│ 1. Draft Proposal  │ 起草变更提案
└────────┬───────────┘
         │
         ▼
┌────────────────────┐
│ 2. Review & Align  │ 审查与对齐
└────────┬───────────┘
         │
         ▼
┌────────────────────┐
│ 3. Implement       │ 实现任务
└────────┬───────────┘
         │
         ▼
┌────────────────────┐
│ 4. Archive         │ 归档与更新
└────────────────────┘
```

---

## 3. 阶段一：创建提案

### 方式一：使用斜杠命令（推荐）

在 Claude Code 中输入：

```
/openspec:proposal 添加用户搜索功能
```

### 方式二：普通对话

```
我想添加用户搜索功能，帮我创建一个 OpenSpec 变更提案
```

### AI 执行的操作

AI 会自动创建以下结构：

```
openspec/changes/add-user-search/
├── proposal.md          # 为什么需要这个变更
├── tasks.md             # 实现任务清单
├── design.md            # 技术决策（可选）
└── specs/               # 规范增量（delta）
    └── users/
        └── spec.md      # ADDED/MODIFIED/REMOVED
```

### proposal.md 格式

```markdown
## Why
（为什么需要这个变更）

## What Changes
（具体要改变什么）

## Impact
（对系统的影响）
```

### tasks.md 格式

```markdown
## 1. Implementation
- [ ] 1.1 创建数据模型
- [ ] 1.2 实现 API 端点
- [ ] 1.3 编写单元测试

## 2. Frontend
- [ ] 2.1 创建搜索组件
- [ ] 2.2 集成 API
```

### specs 增量格式

```markdown
## ADDED Requirements
### Requirement: 用户搜索
系统必须提供用户搜索功能。

#### Scenario: 关键词搜索
- **WHEN** 用户输入关键词
- **THEN** 显示匹配的用户列表

## MODIFIED Requirements
### Requirement: 用户列表
原有的用户列表必须支持搜索过滤。

#### Scenario: 搜索过滤
- **WHEN** 应用搜索条件
- **THEN** 只显示匹配用户
```

---

## 4. 阶段二：审查与对齐

### 查看变更

```bash
# 列出所有活跃变更
openspec list

# 查看特定变更详情
openspec show add-user-search

# 验证格式是否正确
openspec validate add-user-search --strict
```

### 与 AI 迭代修改

反复与 Claude Code 对话调整：

```
请在任务中添加性能优化的验收标准
```

```
修改 proposal.md，增加对缓存策略的说明
```

```
为用户搜索场景添加空结果处理
```

直到你对提案满意为止。

---

## 5. 阶段三：实现任务

### 方式一：斜杠命令

```
/openspec:apply add-user-search
```

### 方式二：普通对话

```
规范看起来不错，让我们实现 add-user-search 这个变更
```

### AI 执行的操作

1. 读取 `openspec/changes/add-user-search/tasks.md`
2. 按照任务清单编写代码
3. 标记完成的任务
4. 可能运行的命令示例：

```bash
# AI 可能执行的命令
npm run test
npm run build
git status
```

---

## 6. 阶段四：归档变更

### 方式一：斜杠命令

```
/openspec:archive add-user-search
```

### 方式二：CLI 命令

```bash
# 交互式归档
openspec archive

# 直接归档特定变更
openspec archive add-user-search --yes

# 归档时不更新主规范
openspec archive add-user-search --skip-specs
```

### 归档过程

1. 验证变更的格式和任务完成状态
2. 将 delta 合并到 `openspec/specs/`
3. 将变更文件夹移动到 `openspec/changes/archive/YYYY-MM-DD-add-user-search/`

---

## 7. CLI 命令参考

### 基础命令

| 命令 | 说明 |
|------|------|
| `openspec init` | 初始化项目 |
| `openspec list` | 列出活跃变更 |
| `openspec show <change>` | 显示变更详情 |
| `openspec validate <change>` | 验证格式 |
| `openspec archive <change>` | 归档变更 |

### 高级用法

```bash
# 全文搜索规范
rg -n "Requirement:|Scenario:" openspec/specs

# 搜索变更
rg -n "^#|Requirement:" openspec/changes

# 列出变更（长格式）
openspec list --long

# 非交互式归档
openspec archive add-user-search --yes
```

---

## 8. 斜杠命令速查

### Claude Code

| 命令 | 功能 |
|------|------|
| `/openspec:proposal <描述>` | 创建变更提案 |
| `/openspec:apply <变更名>` | 实现变更 |
| `/openspec:archive <变更名>` | 归档变更 |

### Cursor

| 命令 | 功能 |
|------|------|
| `/openspec-proposal <描述>` | 创建变更提案 |
| `/openspec-apply <变更名>` | 实现变更 |
| `/openspec-archive <变更名>` | 归档变更 |

---

## 9. 实际示例

### 示例：添加双因素认证

```bash
# 1. 创建提案
/openspec:proposal 添加双因素认证功能

# AI 创建：
# openspec/changes/add-2fa/
#   ├── proposal.md
#   ├── tasks.md
#   └── specs/auth/spec.md

# 2. 查看和验证
openspec list
openspec validate add-2fa
openspec show add-2fa

# 3. 迭代改进
"为角色和团队过滤器添加验收标准"

# 4. 实现变更
/openspec:apply add-2fa

# AI 执行 tasks.md 中的任务...

# 5. 归档
/openspec:archive add-2fa
```

---

## 10. 最佳实践

### 10.1 项目上下文 (project.md)

初始化后，首先填充 `openspec/project.md`：

```markdown
# 项目上下文

## 技术栈
- 前端: React + TypeScript
- 后端: Node.js + Express
- 数据库: PostgreSQL

## 架构约定
- 使用 RESTful API
- 遵循单一职责原则
- 所有 API 返回统一格式

## 代码风格
- 使用 ESLint + Prettier
- 组件使用函数式组件
```

让 Claude Code 帮你填充：

```
读取 openspec/project.md，帮我填写项目的技术栈和约定
```

### 10.2 变更命名规范

使用 kebab-case，动词开头：

```
✓ add-user-search
✓ update-payment-flow
✓ remove-deprecated-api
✓ fix-auth-bug

✗ user-search
✗ payment
✗ api-fix
```

### 10.3 任务清单粒度

将任务分解到可在一小时内完成：

```markdown
## 1. Backend
- [ ] 1.1 定义 UserSearch 接口
- [ ] 1.2 实现 searchUsers 服务
- [ ] 1.3 添加数据库索引
- [ ] 1.4 编写单元测试

## 2. Frontend
- [ ] 2.1 创建 SearchBar 组件
- [ ] 2.2 实现 UserList 组件
- [ ] 2.3 添加搜索防抖
```

### 10.4 规范增量

只记录变更部分，不复制整个规范：

```markdown
## ADDED Requirements
# 只写新增的部分

## MODIFIED Requirements
# 只写修改后的完整需求

## REMOVED Requirements
# 只写被移除的需求
```

---

## 11. 故障排除

### 问题：斜杠命令不生效

**解决方案**：重启 AI IDE，确保命令文件已加载

```bash
# 检查命令文件是否存在
ls .claude/commands/openspec-*
```

### 问题：验证失败

**解决方案**：检查增量格式

```bash
# 详细验证输出
openspec validate <change-name> --strict

# 常见错误：
# - 缺少 Scenario 块
# - 需求标题格式错误
# - 缩进不正确
```

### 问题：归档后 specs 未更新

**解决方案**：检查 delta 格式

```bash
# 手动应用变更
openspec archive <change-name> --yes

# 检查合并结果
cat openspec/specs/<domain>/spec.md
```

---

## 12. 相关资源

- [OpenSpec specs/ 目录来源详解](openspec_specs_origin.md) - specs/ 目录从哪里来？初始状态、归档合并机制、首个规范如何诞生
- [OpenSpec GitHub 仓库](https://github.com/Fission-AI/OpenSpec)
- [OpenSpec 官方文档](https://openspec.dev/)
- [OpenSpec 原理研究](openspec_research.md)
- [OpenSpec 工作流原理](openspec_workflow_internals.md)
