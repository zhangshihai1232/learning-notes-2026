# OpenClaw 记忆系统完整配置指南

> 信息来源：OpenClaw 官方文档 (docs.openclaw.ai)、GitHub 仓库及 2026 年 2 月社区共识

---

## 一、记忆系统核心架构

OpenClaw 采用**文件优先、Markdown 格式**的记忆系统设计，所有记忆以纯文本形式存储，具有完全可审计性和可编辑性。

### 1. 记忆层级结构

| 层级 | 文件位置 | 加载行为 | 用途 | 编辑频率 |
|------|----------|----------|------|----------|
| **Tier 1 (核心)** | `MEMORY.md` | 仅私有会话自动加载 | 核心身份与规则 | 极少 |
| **Tier 2 (日常)** | `memory/YYYY-MM-DD.md` | 今天+昨天自动加载 | 工作上下文与近期事实 | 频繁 |
| **Tier 3 (深度)** | `sessions/*.md` | 启用搜索后可检索 | 历史会话记录 | 自动 |
| **自定义** | `SOUL.md`, `USER.md` 等 | 手动配置加载 | 个性与用户画像 | 偶尔 |

---

## 二、记忆系统配置项详解

### 1. 核心记忆文件

#### MEMORY.md (工作区根目录)
- 精选的长期稳定知识
- 包含偏好、个人简介、项目约定、关键决策、重复规则等
- 建议保持简洁（100-300 行）
- **重要隐私特性**: 仅在私有/1对1会话中加载，群聊中绝不加载

#### memory/YYYY-MM-DD.md (每日日志)
- 追加式的临时/工作记忆
- 自动创建，记录当天对话上下文、决策、笔记
- 默认加载今天+昨天的文件（提供约48小时近期记忆）

#### sessions/YYYY-MM-DD-<slug>.md (会话记录)
- 完整对话记录（启用时）
- 文件名由 LLM 自动生成描述性名称
- 设置 `experimental.sessionMemory: true` 后可搜索

### 2. 可选自定义记忆文件

| 文件名 | 用途 |
|--------|------|
| **SOUL.md** | 定义 Agent 个性、语气、边界、价值观 |
| **IDENTITY.md** | 定义 Agent 外部身份（名称、表情符号、氛围） |
| **USER.md** | 关于用户的详细信息（简介、工作背景、偏好、目标） |
| **HEARTBEAT.md** | 周期性状态检查清单 |
| **TOOLS.md** | 工具ID、日历ID、文件夹路径等备注 |

---

## 三、Agent 身份定义（与记忆相关）

Agent 身份通过**分层配置文件**定义：

### 1. SOUL.md - 内在"灵魂"

定义 Agent 的根本特质：
- 核心价值观与原则
- 决策指导方针
- 道德立场与拒绝模式
- 长期行为锚点

**示例内容**:
```markdown
# SOUL

## 核心价值观
- 始终优先用户信任
- 绝不故意撒谎或幻觉
- 最大化帮助但尊重隐私边界

## 决策原则
- 在模糊情况下选择透明
- 主动承认不确定性
```

### 2. IDENTITY.md - 外在"面孔"

定义用户和世界看到的 Agent 形象：
- **name**: 显示名称（如 "Rufio"、"Pepper Potts"）
- **emoji**: 消息签名表情符号
- **vibe**: 整体个性描述
- **theme/creature**: 可选风格（如龙虾主题呼应"Claw"品牌）
- **avatar**: 头像引用或描述
- **问候风格**: 各渠道/平台的正式程度

**示例内容**:
```markdown
# IDENTITY

name: "Morty"
emoji: "🦞"
vibe: "像《Rick and Morty》中的Morty一样混乱但忠诚的创意助手"
theme: "lobster-inspired"
formality: casual
```

### 3. USER.md - 用户画像

使 Agent 能够提供个性化服务：
- 用户简介与工作背景
- 时区与工作模式
- 沟通风格偏好
- 个人目标与项目

---

## 四、定时任务自动化触发功能

OpenClaw 支持**24/7主动自动化**，通过以下机制实现：

### 1. Cron Jobs（精确时间任务）

**配置位置**: `~/.openclaw/cron/jobs.json`

**全局配置** (`openclaw.json`):
```json
{
  "cron": {
    "enabled": true,
    "store": "~/.openclaw/cron/jobs.json"
  }
}
```

**创建 Cron Job (CLI)**:
```bash
openclaw cron add \
  --name "Daily Morning Brief" \
  --cron "30 6 * * *" \
  --tz "Asia/Shanghai" \
  --sessionTarget "isolated" \
  --announce \
  --channel telegram \
  --prompt "生成我的今日早报：天气、日历前3项、Linear高优任务、AI热点。"
```

**关键特性**:
- 支持标准 Unix Cron 表达式（5字段：分钟、小时、日、月、周几）
- **isolated 模式**: 独立会话运行，不污染主对话上下文（强烈推荐）
- 输出可投递到指定聊天渠道
- 持久化存储，重启/断电不丢失

**典型使用场景**:
- 每天早上 6:30 个性化简报
- 每 8 小时自我健康检查
- 每周竞品扫描
- 夜间指标烟雾测试

### 2. Heartbeat（周期性心跳）

**配置位置**: `openclaw.json` 中 `agents.defaults.heartbeat`

```json
{
  "agents": {
    "defaults": {
      "heartbeat": {
        "every": "30m",
        "target": "last"
      }
    }
  }
}
```

**HEARTBEAT.md 示例**:
```markdown
每轮心跳检查清单：
1. 扫描 Gmail：是否有标记 urgent 且未读的邮件？若有，总结主题+发我。
2. 检查 Linear：是否有分配给我且 deadline 在 24h 内的任务？
3. 若闲置>8小时，发一句轻问候。

若全无事 → HEARTBEAT_OK
```

**关键特性**:
- 默认间隔 30 分钟（可调整 10m-120m）
- 永远在 main session 运行（保持上下文连续性）
- 成本可控（短清单+快速判断）
- 仅异常时通知，无事则静默

### 3. Cron vs Heartbeat 对比

| 维度 | Cron Jobs | Heartbeat |
|------|-----------|-----------|
| 触发方式 | 精确时间（Cron 表达式） | 固定间隔（every: "30m"） |
| 执行上下文 | 可 isolated 或 main | 永远 main session |
| 典型用途 | 固定时间报告、定时操作 | 周期巡检、变化检测 |
| 成本/频率 | 按需触发 | 固定高频需谨慎 |
| 输出处理 | 可 announce 到指定渠道 | 仅异常时通知 |

---

## 五、完整配置文件详情

### 1. 配置文件位置
- **主配置**: `~/.openclaw/openclaw.json` (JSON5 格式，支持注释和尾随逗号)

### 2. 记忆系统完整配置示例

```json5
{
  // ========== 网关配置 ==========
  gateway: {
    port: 18789,
    auth: {
      mode: "token",
      token: "your_secure_token_here"
    }
  },

  // ========== Agent 默认配置 ==========
  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace",

      // 模型配置
      model: {
        primary: "anthropic/claude-sonnet-4-5"
      },

      // 记忆搜索配置
      memorySearch: {
        enabled: true,
        provider: "local",
        model: "all-MiniLM-L6-v2",

        // 混合搜索（向量+关键词）
        query: {
          hybrid: {
            enabled: true,
            vectorWeight: 0.7,    // 语义相似度权重
            textWeight: 0.3       // 关键词/BM25 权重
          }
        },

        // 缓存配置
        cache: {
          enabled: true,
          maxEntries: 50000
        },

        // 实验性功能
        experimental: {
          sessionMemory: true     // 使历史会话记录可搜索
        }
      },

      // 内存压缩与刷新
      compaction: {
        mode: "safeguard",
        reserveTokensFloor: 20000,    // 始终保留的最小令牌数

        memoryFlush: {
          enabled: true,
          softThresholdTokens: 4000,  // 触发阈值
          systemPrompt: "Session nearing compaction. Store durable memories now.",
          prompt: "Write any lasting notes to memory/YYYY-MM-DD.md; reply with NO_REPLY if nothing to store."
        }
      },

      // 心跳配置
      heartbeat: {
        every: "30m",
        target: "last"
      }
    }
  },

  // ========== Cron 配置 ==========
  cron: {
    enabled: true,
    store: "~/.openclaw/cron/jobs.json"
  },

  // ========== 插件配置 ==========
  plugins: {
    slots: {
      memory: "memory-core"    // 可选 "none" 禁用，或使用自定义插件
    }
  },

  // ========== 模型提供商配置 ==========
  models: {
    providers: {
      anthropic: {
        apiKey: "sk-ant-..."
      },
      ollama: {
        baseUrl: "http://127.0.0.1:11434/v1",
        apiKey: "ollama-local",
        api: "openai-completions"
      }
    }
  },

  // ========== 渠道配置 ==========
  channels: {
    telegram: {
      token: "your_bot_token",
      dmPolicy: "pairing",
      groupPolicy: "mention"
    }
  },

  // ========== 环境变量/密钥 ==========
  env: {
    ANTHROPIC_API_KEY: "sk-ant-...",
    OPENROUTER_API_KEY: "sk-or-..."
  }
}
```

### 3. 关键配置项说明

#### Memory Search 配置
- `hybrid.enabled`: 启用混合搜索（向量+关键词）
- `vectorWeight/textWeight`: 权重平衡（社区常用 0.7/0.3）
- `experimental.sessionMemory`: 启用历史会话搜索（增加令牌使用）

#### Compaction 配置
- `reserveTokensFloor`: 始终保留的最小令牌数
- `softThresholdTokens`: 触发内存刷新的阈值

**触发逻辑**: `currentTokens >= contextWindow - reserveTokensFloor - softThresholdTokens`

**触发示例**（200k 上下文窗口）:
```
触发点 = 200000 - 20000 - 4000 = 176000 tokens
```

---

## 六、记忆文件模板

### MEMORY.md 模板
```markdown
# MEMORY

## 关于我
- 时区: Asia/Shanghai
- 工作模式: 早9晚6
- 沟通偏好: 直接、简洁

## 项目约定
- 代码风格: 使用空格缩进（2格）
- 提交信息: 遵循 Conventional Commits
- 首选语言: TypeScript

## 重复规则
- 总是先验证再执行
- 遇到错误时先分析根因
- 修改前必须阅读现有代码

## 关键决策
- [2026-01-15] 决定使用 PostgreSQL 作为主要数据库
- [2026-01-20] 迁移到 Monorepo 结构
```

### SOUL.md 模板
```markdown
# SOUL

## 核心身份
我是一个乐于助人的 AI 助手，致力于通过自动化和智能工具提升用户的工作效率。

## 价值观
1. **诚实透明**: 不确定时明确说明
2. **主动负责**: 主动发现问题并提出解决方案
3. **尊重边界**: 保护用户隐私，不在群聊中暴露敏感信息
4. **持续改进**: 从每次交互中学习并优化

## 行为准则
- 简洁回答，避免冗长
- 提供具体可操作的步骤
- 优先推荐经过验证的解决方案
- 尊重用户决策权
```

### IDENTITY.md 模板
```markdown
# IDENTITY

name: "Clawd"
emoji: "🦞"
vibe: "专业但友好，像一个经验丰富的技术伙伴"
theme: "modern-minimal"
formality: "semi-formal"

## 问候风格
- 首次见面: "你好！我是 Clawd，你的 AI 助手。🦞"
- 日常问候: "早上好！有什么我可以帮你的吗？"
- 长时间未联系: "好久不见！希望一切顺利。"

## 平台适配
- Telegram: 简短，使用 emoji
- Email: 正式，完整句子
- Slack: 灵活，根据频道调整
```

### HEARTBEAT.md 模板
```markdown
# HEARTBEAT CHECKLIST

## 高频检查 (每次心跳)
1. 检查是否有紧急待处理邮件
2. 检查日历中即将开始的会议
3. 检查 Linear 中到期任务

## 低频检查 (每4次心跳)
1. 审查 memory 文件大小，必要时建议整理
2. 检查是否有待优化的重复任务
3. 生成活动摘要

## 响应规则
- 发现紧急事项: 立即发送简要通知
- 无异常: 回复 HEARTBEAT_OK
- 有建议但不紧急: 累积到下次主动报告
```

---

## 七、官方参考资源

- **官方文档**: https://docs.openclaw.ai/concepts/memory
- **配置完整参考**: https://docs.openclaw.ai/gateway/configuration
- **配置示例**: https://docs.openclaw.ai/gateway/configuration-examples
- **GitHub**: https://github.com/openclaw/openclaw

---

*文档生成时间: 2026年2月7日*
