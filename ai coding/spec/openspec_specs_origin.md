# OpenSpec specs/ 目录来源详解

## 核心问题

**`openspec/specs/` 目录下的规范文件是从哪里来的？**

---

## 答案总结

| 阶段 | specs/ 状态 | 来源 |
|------|------------|------|
| **初始化后** | 空目录 | `openspec init` 创建空目录 |
| **第一次归档** | 创建首个 spec 文件 | `openspec archive` 合并 changes/ 中的增量 |
| **后续归档** | 更新现有 spec 文件 | `openspec archive` 合并新的增量 |

---

## 完整流程图

```
┌─────────────────────────────────────────────────────────────────┐
│                    OpenSpec specs/ 演变过程                       │
└─────────────────────────────────────────────────────────────────┘

第 1 步：初始化
──────────────────────────────────────────────────────────────────
$ openspec init

创建目录结构：
openspec/
├── specs/              ← 空目录！没有任何文件
├── changes/
│   └── archive/
├── AGENTS.md
└── project.md


第 2 步：创建第一个变更提案
──────────────────────────────────────────────────────────────────
/openspec:proposal 添加用户登录功能

AI 创建：
openspec/changes/add-user-login/
├── proposal.md
├── tasks.md
└── specs/
    └── auth/
        └── spec.md          ← 这是增量（ADDED Requirements）
                               记录"要添加什么功能"


第 3 步：实现代码
──────────────────────────────────────────────────────────────────
/openspec:apply add-user-login

AI 编写代码，完成任务清单。


第 4 步：归档（关键！）
──────────────────────────────────────────────────────────────────
$ openspec archive add-user-login

发生什么：
1. 读取 changes/add-user-login/specs/auth/spec.md 的增量
2. 将增量合并到 specs/auth/spec.md（首次创建）
3. 移动 changes/add-user-login/ 到 archive/

结果：
openspec/
├── specs/              ← 不再是空！
│   └── auth/
│       └── spec.md     ← 首个规范文件诞生
└── changes/
    └── archive/
        └── 2025-12-31-add-user-login/
            ├── proposal.md
            ├── tasks.md
            └── specs/
                └── auth/
                    └── spec.md


第 5 步：第二个变更
──────────────────────────────────────────────────────────────────
/openspec:proposal 添加双因素认证

创建：
openspec/changes/add-2fa/
└── specs/
    └── auth/
        └── spec.md          ← 增量（ADDED/MODIFIED Requirements）


第 6 步：第二次归档
──────────────────────────────────────────────────────────────────
$ openspec archive add-2fa

发生什么：
1. 读取 specs/auth/spec.md（现有规范）
2. 读取 changes/add-2fa/specs/auth/spec.md（增量）
3. 合并：将增量应用到现有规范
4. 更新 specs/auth/spec.md

结果：specs/auth/spec.md 包含：
- 用户登录（第一个变更）
- 双因素认证（第二个变更）
```

---

## 实际示例

### 初始状态（运行 `openspec init` 后）

```bash
$ ls openspec/specs/
# 空目录，没有任何文件
```

### 创建第一个变更

```bash
$ /openspec:proposal 添加用户认证

# AI 创建：
openspec/changes/add-auth/
├── proposal.md
├── tasks.md
└── specs/
    └── auth/
        └── spec.md    # 内容：## ADDED Requirements...
```

### 归档第一个变更

```bash
$ openspec archive add-auth

# CLI 输出：
Applying changes to openspec/specs/auth/spec.md:
  + 3 added
Specs updated successfully.
Change 'add-auth' archived as '2025-12-31-add-auth'.

# 现在 specs/ 目录：
$ ls openspec/specs/
auth/
└── spec.md    # 首个规范文件诞生！
```

### 创建第二个变更

```bash
$ /openspec:proposal 添加双因素认证

# AI 创建：
openspec/changes/add-2fa/
└── specs/
    └── auth/
        └── spec.md    # 内容：## ADDED Requirements (2FA)
                         #       ## MODIFIED Requirements (登录)
```

### 归档第二个变更

```bash
$ openspec archive add-2fa

# CLI 输出：
Applying changes to openspec/specs/auth/spec.md:
  + 1 added
  ~ 1 modified
Specs updated successfully.

# specs/auth/spec.md 现在包含：
# - 用户认证（来自第一个变更）
# - 双因素认证（来自第二个变更）
# - 更新后的登录流程（MODIFIED）
```

---

## 关键理解

### 1. specs/ 从空开始

```bash
$ openspec init
# specs/ 是空目录

# 只有在第一次 archive 后才有内容
```

### 2. 增量合并机制

```
changes/add-feature/specs/auth/spec.md  (增量)
              ↓ archive
              ↓ 合并
              ↓
specs/auth/spec.md                      (真相源)
```

### 3. 归档操作的核心逻辑

根据 [GitHub Issue #363](https://github.com/Fission-AI/OpenSpec/issues/363) 和官方文档：

```bash
$ openspec archive <change-name>

# 执行步骤：
1. 验证变更格式
2. 读取 changes/<change-name>/specs/ 中的增量文件
3. 解析增量操作（ADDED/MODIFIED/REMOVED/RENAMED）
4. 应用到 specs/ 目录：
   - ADDED: 添加新需求
   - MODIFIED: 替换现有需求
   - REMOVED: 删除需求
   - RENAMED: 重命名需求
5. 将变更移动到 archive/
```

---

## 常见问题

### Q1: 如果我有一个现有项目，specs/ 应该是空的？

**A**: 是的。即使是现有项目（棕地项目），`openspec init` 创建的 `specs/` 也是空的。

你有两个选择：

#### 选项 1：从零开始（推荐）
```bash
# 第一个变更归档后会自动创建初始规范
/openspec:proposal 为现有功能创建初始规范
# 实现所有任务后
openspec archive initial-specs
```

#### 选项 2：手动创建初始规范
```bash
# 手动创建 specs/<domain>/spec.md
# 记录现有系统的功能
```

### Q2: 多个 Feature 同时开发，specs/ 会冲突吗？

**A**: 不会。每个 feature 是独立的变更文件夹：

```
changes/
├── add-feature-a/
│   └── specs/auth/spec.md    # Feature A 的增量
├── add-feature-b/
│   └── specs/auth/spec.md    # Feature B 的增量
```

归档时按顺序合并：
```bash
openspec archive add-feature-a    # 先归档 A
openspec archive add-feature-b    # 再归档 B
```

### Q3: 可以不更新 specs/ 吗？

**A**: 可以，使用 `--skip-specs` 标志：

```bash
openspec archive add-feature --skip-specs

# 只归档变更到 archive/，不更新 specs/
# 适用于：工具性变更、配置修改等不影响规范的更改
```

---

## 来源验证

### 官方文档证据

1. **[GitHub Issue #363](https://github.com/Fission-AI/OpenSpec/issues/363)** (2025-12-13)
   - 明确提到 "empty `openspec/specs/` directories"
   - 证实初始化后 specs/ 为空

2. **[Dev.to OpenSpec 教程](https://dev.to/webdeveloperhyper/how-to-make-ai-follow-your-instructions-more-for-free-openspec-2c85)** (2025-10-25)
   - 完整展示了从空 specs/ 到首个规范的创建过程
   - Step 3: Archive 明确说明会更新 specs/

3. **[OpenSpec AGENTS.md](https://github.com/Fission-AI/OpenSpec/blob/main/openspec/AGENTS.md)**
   - 定义了归档流程："Move `changes/[name]/` → `changes/archive/YYYY-MM-DD-[name]/`"
   - "Update `specs/` if capabilities changed"

---

## 总结

| 概念 | 说明 |
|------|------|
| **specs/ 初始状态** | 空目录（由 `openspec init` 创建） |
| **第一个规范的来源** | 第一次 `openspec archive` 合并 changes/ 中的增量 |
| **后续规范的更新** | 每次归档将新的增量合并到现有规范 |
| **增量 vs 完整** | changes/ 中是增量，specs/ 中是完整规范 |
| **谁是真相源** | specs/ 目录是单一真相源（Source of Truth） |

---

## 相关文档

- [OpenSpec 使用指南](openspec_usage.md)
- [OpenSpec 原理研究](openspec_research.md)
- [OpenSpec 工作流原理](openspec_workflow_internals.md)
- [GitHub: Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec)
