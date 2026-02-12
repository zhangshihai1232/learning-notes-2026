# Spec Kit 使用指南

## 简介

Spec Kit 是一个支持**规范驱动开发（Spec-Driven Development）**的工具，让团队专注于产品场景，通过生成可执行的规范和实现来提高开发效率。

- **GitHub 仓库**: https://github.com/github/spec-kit
- **代码示例数量**: 304+
- **文档评分**: 58.6

---

## 安装

### 方式一：全局安装 CLI 工具（推荐）

```bash
# 使用 uv 工具全局安装
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git

# 检查版本
specify version

# 检查已安装工具和支持的 AI 代理
specify check
```

### 方式二：一次性使用（无需安装）

```bash
# 使用 uvx 直接运行
uvx --from git+https://github.com/github/spec-kit.git specify init <PROJECT_NAME>
```

---

## 基本用法

### 初始化项目

```bash
# 创建新项目（交互式选择 AI）
specify init my-project

# 指定 AI 代理
specify init my-project --ai claude
specify init my-project --ai gemini
specify init my-project --ai copilot

# 在当前目录初始化
specify init . --ai claude
# 或使用 --here 标志
specify init --here --ai claude

# 强制合并到非空目录
specify init --here --force --ai claude

# 跳过 git 初始化
specify init my-project --ai claude --no-git
```

### 支持的 AI 代理

- `claude` - Anthropic Claude
- `gemini` - Google Gemini
- `copilot` - GitHub Copilot
- `cursor-agent` - Cursor
- `qwen` - 通义千问
- `opencode` - OpenCode
- `codex` - OpenAI Codex
- `windsurf` - Windsurf
- `kilocode` - KiloCode
- `auggie` - Auggie
- `roo` - Roo
- `codebuddy` - CodeBuddy
- `amp` - Amp
- `shai` - Shai
- `bob` - Bob
- `qoder` - Qoder
- `q` - Q

---

## 完整工作流示例

以下是一个完整的功能开发流程示例：

```bash
# 步骤 0: 初始化项目
specify init task-manager --ai claude
cd task-manager

# 步骤 1: 建立项目原则
/speckit.constitution Create principles focused on simplicity, testability, and user-first design. Prefer native solutions over libraries. Maintain <50ms response time for all user interactions.

# 步骤 2: 创建功能规范
/speckit.specify Build a task management app where users can create tasks, assign priorities (high/medium/low), set due dates, and mark tasks complete. Tasks should be filterable by priority and due date. Include a dashboard showing task statistics.

# 步骤 3: 可选的澄清步骤（当规范有 [NEEDS CLARIFICATION] 标记时）
/speckit.clarify

# 步骤 4: 创建实现计划
/speckit.plan Use vanilla JavaScript with Web Components for UI. Store data in IndexedDB. Use Chart.js for statistics visualization. No backend - fully client-side.

# 步骤 5: 可选的一致性分析
/speckit.analyze

# 步骤 6: 生成任务分解
/speckit.tasks
```

---

## 斜杠命令（Slash Commands）

在 IDE（如 Cursor、Windsurf、Claude Code 等）中，Spec Kit 提供以下斜杠命令，用于与 AI 交互完成开发流程：

### 1. `/speckit.constitution` - 建立项目原则

定义项目的核心价值观和设计原则，指导后续所有开发决策。

**示例输入：**
```
/speckit.constitution
Create principles focused on:
- Simplicity: 代码简洁优先
- Testability: 一切可测试
- User-first: 用户需求第一
- Performance: 保持 <50ms 响应时间
- Native solutions: 优先使用原生方案，避免过度依赖库
```

**生成文件：** `.spec-kit/constitution.md`

---

### 2. `/speckit.specify` - 创建功能规范

用自然语言描述你想要构建的功能，AI 会生成结构化的规范文档。

**示例输入：**
```
/speckit.specify
Build a task management app where:
- Users can create tasks
- Assign priorities (high/medium/ow)
- Set due dates
- Mark tasks complete
- Filter tasks by priority and due date
- Dashboard showing task statistics
```

**生成文件：** `specs/task-app.spec.md`

---

### 3. `/speckit.clarify` - 澄清疑问

当规范中包含 `[NEEDS CLARIFICATION]` 标记时，使用此命令回答 AI 的问题，完善规范。

**使用场景：**
- 规范中有模糊的需求
- AI 需要确认技术选型
- 需要明确边界条件

---

### 4. `/speckit.plan` - 创建实现计划

基于已有的规范，生成详细的实现计划和技术方案。

**示例输入：**
```
/speckit.plan
技术栈方案：
- 前端：vanilla JavaScript + Web Components
- 数据存储：IndexedDB
- 可视化：Chart.js
- 部署：纯客户端，无后端
```

**生成文件：** `specs/implementation-plan.md`

---

### 5. `/speckit.analyze` - 一致性分析

检查规范与原则之间、规范与计划之间的一致性，发现潜在冲突。

**检查项目：**

| 检查项 | 说明 | 示例问题 |
|--------|------|----------|
| 原则一致性 | 功能是否违反项目原则？ | 原则要求"原生优先"，计划却用了重框架 |
| 技术合理性 | 技术选型是否匹配需求？ | 用 SQL 存储少量任务，过度设计 |
| 需求完整性 | 是否有遗漏的功能点？ | 任务管理没有编辑功能 |
| 计划可行性 | 计划能否真正落地？ | 缺少状态管理方案，UI 无法更新 |

---

### 6. `/speckit.tasks` - 任务分解

将实现计划拆解为可执行的开发任务。

**生成内容：**
- 按优先级排序的任务列表
- 每个任务的依赖关系
- 预估完成顺序
- 具体实现步骤

**生成文件：** `.spec-kit/tasks.md`

---

### 典型工作流

```bash
# 1️⃣ 先定原则（一次性）
/speckit.constitution <你的项目原则>

# 2️⃣ 写规范（每个功能）
/speckit.specify <功能描述>

# 3️⃣ 如有疑问，澄清
/speckit.clarify

# 4️⃣ 制定计划
/speckit.plan <技术方案>

# 5️⃣ 分析一致性
/speckit.analyze

# 6️⃣ 生成任务
/speckit.tasks
```

---

## 高级选项

### 企业环境配置

```bash
# 使用 GitHub Token 进行 API 请求（企业环境）
specify init my-project --ai claude --github-token ghp_your_token_here
```

### 调试模式

```bash
# 启用调试输出
specify init my-project --ai claude --debug
```

### Windows PowerShell 支持

```bash
# 使用 PowerShell 脚本初始化（Windows）
specify init my-project --ai copilot --script ps
```

---

## 目录结构

初始化后的项目通常包含：

```
my-project/
├── .spec-kit/          # Spec Kit 配置目录
├── specs/              # 规范文件目录
├── AGENTS.md           # AI 代理配置
└── ...
```

---

## 核心概念

1. **Spec-Driven Development**: 规范驱动开发，先写规范再实现
2. **Executable Specifications**: 可执行的规范，直接关联到实现
3. **AI Agent Integration**: 与多个 AI 代理集成，自动化开发流程
4. **Incremental Format**: 增量格式，支持渐进式开发

---

## 相关链接

- [OpenSpec 原理研究](openspec_research.md)
- [OpenSpec 工作流原理深度解析](openspec_workflow_internals.md)
- [官方仓库](https://github.com/github/spec-kit)
