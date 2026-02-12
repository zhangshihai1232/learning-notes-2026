# Moltbot (Clawdbot) 飞书/Lark 配置指南

> **项目说明**: Moltbot 前身为 Clawdbot，于 2026年1月底因商标原因更名。配置逻辑完全相同，只是命令从 `clawdbot` 变为 `moltbot`。
>
> - 官网: https://molt.bot
> - 文档: https://docs.molt.bot
> - GitHub: https://github.com/moltbot/moltbot

---

## 目录

1. [前置条件](#前置条件)
2. [方案一：自定义机器人 Webhook（单向推送，最简单）](#方案一自定义机器人-webhook单向推送最简单)
3. [方案二：社区插件（双向交互，推荐）](#方案二社区插件双向交互推荐)
4. [方案三：自建应用 + 事件订阅（高级）](#方案三自建应用--事件订阅高级)
5. [配置示例](#配置示例)
6. [常见问题排查](#常见问题排查)

---

## 前置条件

- 已安装并运行 Moltbot（本地或 VPS）
- 拥有飞书/Lark 账号，并有群聊管理权限
- 了解基本的 JSON/YAML 配置格式

### 安装 Moltbot

```bash
# Mac 一键安装
npm i -g moltbot

# 或使用 Docker
docker pull moltbot/moltbot

# 启动
doltbot dashboard  # 浏览器访问 http://127.0.0.1:18789
```

---

## 方案一：自定义机器人 Webhook（单向推送，最简单）

适用于：Moltbot 向飞书群发送通知、提醒、任务结果等**单向推送**场景。

### 步骤 1：在飞书中创建自定义机器人

1. 打开飞书客户端，进入目标群聊
2. 点击右上角 **群设置** → **机器人** → **添加机器人**
3. 选择 **自定义机器人**（Custom Bot）
4. 设置机器人名称（如 "Moltbot 助手"）和头像
5. 创建成功后，**立即复制 Webhook 地址**
   - 格式：`https://open.feishu.cn/open-apis/bot/v2/hook/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`
   - ⚠️ **重要**：此 URL 相当于密码，勿泄露

6. （可选但推荐）启用 **签名验证**，获取 Secret/Sign Key

### 步骤 2：在 Moltbot 中配置 Webhook

编辑 Moltbot 配置文件（默认路径 `~/.moltbot/moltbot.json` 或 `~/.moltbot/config.yaml`）：

**JSON 格式：**
```json
{
  "plugins": {
    "feishu": {
      "enabled": true,
      "webhook": "https://open.feishu.cn/open-apis/bot/v2/hook/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "secret": "your-sign-secret-if-enabled",
      "message_type": "text"
    }
  }
}
```

**YAML 格式：**
```yaml
plugins:
  feishu:
    enabled: true
    webhook: "https://open.feishu.cn/open-apis/bot/v2/hook/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
    secret: "your-sign-secret-if-enabled"  # 可选
    message_type: "text"  # 可选: text, interactive, card
```

### 步骤 3：测试推送

**使用 curl 测试 Webhook：**
```bash
curl -X POST -H "Content-Type: application/json" \
  -d '{"msg_type":"text","content":{"text":"Hello from Moltbot!"}}' \
  https://open.feishu.cn/open-apis/bot/v2/hook/your-token-here
```

**在 Moltbot 中发送消息：**
```bash
# 通过 Moltbot 命令
moltbot notify feishu "测试消息"

# 或在任意已连接的通道（如 Telegram）中
@moltbot send test notification to feishu
```

### 消息格式示例

**纯文本：**
```json
{
  "msg_type": "text",
  "content": {
    "text": "任务已完成！"
  }
}
```

**富文本卡片（推荐）：**
```json
{
  "msg_type": "interactive",
  "card": {
    "config": {
      "wide_screen_mode": true
    },
    "header": {
      "title": {
        "tag": "plain_text",
        "content": "Moltbot 通知"
      }
    },
    "elements": [
      {
        "tag": "div",
        "text": {
          "tag": "lark_md",
          "content": "**任务状态**: 完成\n**耗时**: 5分钟"
        }
      }
    ]
  }
}
```

**@所有人：**
```json
{
  "msg_type": "text",
  "content": {
    "text": "<at id=all></at> 重要通知！"
  }
}
```

---

## 方案二：社区插件（双向交互，推荐）

适用于：在飞书中 @机器人进行对话，实现**双向交互**。

### 安装插件

```bash
# 安装社区 Feishu 插件
clawdbot plugins install @m1heng-clawd/feishu
# 或
moltbot plugins install @m1heng-clawd/feishu

# 搜索确认插件名称
moltbot plugins search feishu
```

### 配置插件

**方式一：通过命令行配置（推荐）**
```bash
moltbot config set channels.feishu.enabled true
moltbot config set channels.feishu.appId "cli_xxxxxxxxxxxxxxx"
moltbot config set channels.feishu.appSecret "xxxxxxxxxxxxxxxxxxxxxxxxxxxx"
moltbot config set channels.feishu.verificationToken "your-token"
moltbot config set channels.feishu.encryptKey "your-encrypt-key"
```

**方式二：直接编辑配置文件**

```yaml
channels:
  feishu:
    enabled: true
    appId: "cli_xxxxxxxxxxxxxxx"          # 飞书自建应用 App ID
    appSecret: "xxxxxxxxxxxxxxxxxxxxxxxx" # 飞书自建应用 App Secret
    verificationToken: "your-token"       # 可选，事件安全校验
    encryptKey: "your-encrypt-key"        # 可选，事件加密
    events:
      im.message.receive_v1: true          # 接收群聊/私聊消息
      im.message: true
```

### 飞书开放平台配置

1. 访问 https://open.feishu.cn/ 创建**自建应用**
2. 在**凭证与基础信息**页获取 App ID 和 App Secret
3. 在**事件订阅**页配置请求 URL：
   - 格式：`http://your-moltbot-host:port/feishu/events`
   - 需要公网可访问（可用 ngrok / Cloudflare Tunnel / Tailscale Funnel）
4. 开启权限：
   - `im:message` - 发送消息
   - `im:resource` - 消息资源
   - `im:message.receive_v1` - 接收消息事件
5. 申请企业管理员审批（内部租户通常秒过）

### 工作流程

```
用户@机器人 → 飞书开放平台 → HTTP POST 到 Moltbot → LLM 处理 → 调用飞书 API 回复
```

---

## 方案三：自建应用 + 事件订阅（高级）

适用于：需要完全自定义逻辑，或插件不满足需求时。

### Moltbot 端配置

启用 Webhook 接收：

```json
{
  "hooks": {
    "enabled": true,
    "token": "your-shared-secret",
    "path": "/hooks"
  }
}
```

### 飞书端配置

1. 创建应用并启用机器人能力
2. 添加事件订阅：
   - `im.message.receive.normal` - 普通消息
   - `im.message.receive_v1` - 消息事件 v1
3. 设置事件请求 URL：
   - `https://your-domain/hooks/feishu`
4. 实现验证逻辑（处理飞书的 challenge 验证）
5. 使用 App ID + Secret 获取 tenant_access_token 调用 API

### 安全建议

- 开启签名验证或加密（verificationToken / encryptKey）
- 使用 HTTPS 传输
- 限制 IP 白名单（如可能）
- 定期轮换 App Secret

---

## 配置示例

### 完整配置文件示例（YAML）

```yaml
# ~/.moltbot/config.yaml

# 基础配置
name: "My Moltbot"
model: "claude-3-5-sonnet"

# 插件配置
plugins:
  # 方案一：Webhook 推送
  feishu_webhook:
    enabled: true
    webhook: "https://open.feishu.cn/open-apis/bot/v2/hook/xxxx"
    secret: "your-secret"
    message_type: "interactive"

  # 方案二：社区插件
  feishu:
    enabled: false  # 与 webhook 方案二选一
    appId: "cli_xxxx"
    appSecret: "xxxx"

# 通道配置
channels:
  telegram:
    enabled: true
    botToken: "your-telegram-bot-token"

  feishu:
    enabled: true
    appId: "cli_xxxxxxxxxxxxxxx"
    appSecret: "xxxxxxxxxxxxxxxxxxxxxxxxxxxx"
    verificationToken: "your-verification-token"
    encryptKey: "your-encrypt-key"

# Webhook 接收（用于方案三）
hooks:
  enabled: true
  token: "your-shared-secret"
  path: "/hooks"
```

### 环境变量方式

```bash
export MOLTBOT_FEISHU_APP_ID="cli_xxxxxxxxxxxxxxx"
export MOLTBOT_FEISHU_APP_SECRET="xxxxxxxxxxxxxxxxxxxxxxxxxxxx"
export MOLTBOT_FEISHU_WEBHOOK="https://open.feishu.cn/open-apis/bot/v2/hook/xxxx"
```

---

## 常见问题排查

| 问题 | 可能原因 | 解决方案 |
|------|----------|----------|
| 消息没发送到群 | Webhook URL 错误或过期 | 检查 URL，重新创建机器人 |
| 签名验证失败 | Secret 不匹配 | 确认 Feishu 安全设置与配置一致 |
| 事件接收不到 | 服务器非公网可访问 | 使用 ngrok / Cloudflare Tunnel 暴露 |
| 插件安装失败 | 名称变更或网络问题 | 尝试 `moltbot plugins search feishu` 查找正确名称 |
| 旧配置不生效 | 重命名后路径变化 | 检查 `~/.moltbot/` 而非 `~/.clawdbot/` |
| 权限不足 | 未申请权限或审批 | 在飞书开放平台申请所需权限并等待审批 |
| Challenge 验证失败 | 验证逻辑错误 | 确保正确返回 challenge 值 |

### 调试技巧

1. **查看 Moltbot 日志：**
   ```bash
   moltbot logs -f
   ```

2. **测试 Webhook：**
   ```bash
   curl -X POST -H "Content-Type: application/json" \
     -d '{"msg_type":"text","content":{"text":"test"}}' \
     your-webhook-url
   ```

3. **检查插件状态：**
   ```bash
   moltbot plugins list
   moltbot plugins info @m1heng-clawd/feishu
   ```

---

## 参考资源

- **Moltbot 官方文档**: https://docs.molt.bot
- **飞书开放平台**: https://open.feishu.cn/
  - 自定义机器人指南: https://open.feishu.cn/document/ukTMukTMukTM/ucTM5YjL3ETO24yNxkjN
  - 消息卡片文档: https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/message-card/overview
- **社区插件仓库**: https://github.com/m1heng/clawdbot-feishu
- **视频教程**: YouTube 搜索 "Clawdbot 飞书集成" 或 "Moltbot Lark 教程"

---

## 总结对比

| 方案 | 复杂度 | 方向 | 适用场景 |
|------|--------|------|----------|
| 自定义机器人 Webhook | ⭐ 低 | Moltbot → 飞书 | 通知、提醒、任务结果推送 |
| 社区插件 | ⭐⭐ 中 | 双向 | 在飞书中与 Moltbot 对话 |
| 自建应用 | ⭐⭐⭐ 高 | 双向 | 完全自定义、企业级部署 |

**推荐路径**：
- 仅需通知 → 方案一（Webhook）
- 需要对话交互 → 方案二（社区插件）
- 大规模企业部署 → 方案三（自建应用）
