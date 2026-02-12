# OpenClaw UI "Unknown Channel" 错误分析报告

## 问题描述

在 Web UI 中使用 `message` 工具时出现错误：
```json
{
  "status": "error",
  "tool": "message",
  "error": "Unknown Channel"
}
```

但通过 CLI 发送消息工作正常：
```bash
pnpm openclaw message send --channel discord --target "user:881734814204571708" --message "测试"
```

## 根本原因

### 代码路径分析

1. **UI 调用链：**
   - UI → WebSocket → `chat.send` 方法
   - `chat.send` → `dispatchInboundMessage` → `getReplyFromConfig`
   - `getReplyFromConfig` → `handleInlineActions` → `createOpenClawTools`

2. **关键问题在 `chat.send` 方法** (`src/gateway/server-methods/chat.ts:446-462`)：
   ```typescript
   const ctx: MsgContext = {
     Provider: INTERNAL_MESSAGE_CHANNEL,  // = "webchat"
     Surface: INTERNAL_MESSAGE_CHANNEL,    // = "webchat"
     OriginatingChannel: INTERNAL_MESSAGE_CHANNEL,
     ...
   };
   ```

3. **工具创建时** (`src/auto-reply/reply/get-reply-inline-actions.ts:167-176`)：
   ```typescript
   const channel = resolveGatewayMessageChannel(ctx.Surface)
                ?? resolveGatewayMessageChannel(ctx.Provider)
                ?? undefined;
   // 两者都是 "webchat"，无法解析为任何实际频道（如 "discord"）

   const tools = createOpenClawTools({
     agentSessionKey: sessionKey,
     agentChannel: channel,  // = undefined
     ...
   });
   ```

4. **message 工具执行时** (`src/infra/outbound/message-action-runner.ts`)：
   ```typescript
   const explicitChannel = typeof params.channel === "string" ? params.channel.trim() : "";
   if (!explicitChannel) {
     const inferredChannel = normalizeMessageChannel(input.toolContext?.currentChannelProvider);
     // currentChannelProvider 是 undefined，无法推断
     if (inferredChannel && isDeliverableMessageChannel(inferredChannel)) {
       params.channel = inferredChannel;
     }
   }
   // params.channel 仍然是 undefined

   const selection = await resolveMessageChannelSelection({
     cfg,
     channel: channelHint,  // undefined
   });
   // 无法找到默认频道，抛出错误
   ```

### 为什么 CLI 能工作？

CLI 直接调用 `runMessageAction` 并明确传递了 `--channel discord` 参数，所以 `params.channel` 有值。

### 为什么 UI 不能自动推断频道？

- UI 使用 `chat.send` 方法，这是一个通用的聊天接口
- `chat.send` 不知道用户想要发送消息到哪个频道
- `MsgContext.Provider` 和 `Surface` 被设置为 `"webchat"`（内部频道），不是实际的目标频道（如 `"discord"`）

## 解决方案

### 方案 1：在消息中明确指定频道（推荐）

在 UI 中发送消息时明确指定频道参数：

```
请使用 Discord 频道发送消息给用户 881734814204571708："你好"
```

或者使用工具参数格式：

```
/message channel=discord target="user:881734814204571708" message="你好"
```

### 方案 2：设置默认频道

在配置中设置默认频道，这样就不需要每次都指定：

**通过命令行：**
```bash
pnpm openclaw config set channels.default discord
```

**或直接编辑配置文件** `~/.openclaw/openclaw.json`：
```json
{
  "channels": {
    "default": "discord"
  }
}
```

然后重启 gateway。

### 方案 3：修改 session 配置

为特定 session 设置默认频道：

```bash
pnpm openclaw config set sessions.main.channel discord
```

## 验证步骤

1. 确认 Discord 插件已正确配置：
   ```bash
   pnpm openclaw channels status --probe
   ```

2. 测试 CLI 发送（验证基础功能）：
   ```bash
   pnpm openclaw message send --channel discord --target "user:881734814204571708" --message "测试"
   ```

3. 在 UI 中使用明确指定频道的消息

## 技术细节

### 相关文件

- `src/gateway/server-methods/chat.ts` - chat.send 方法实现
- `src/auto-reply/reply/get-reply-inline-actions.ts` - 工具创建逻辑
- `src/infra/outbound/message-action-runner.ts` - message 工具执行逻辑
- `src/infra/outbound/channel-selection.ts` - 频道选择逻辑
- `src/utils/message-channel.ts` - 频道工具函数
- `src/channels/plugins/index.ts` - 插件注册表

### 插件系统

- Discord 插件位置：`extensions/discord/`
- 插件定义：`extensions/discord/index.ts`
- 频道插件：`extensions/discord/src/channel.ts`
- 插件会在 gateway 启动时通过 `loadOpenClawPlugins` 加载

### INTERNAL_MESSAGE_CHANNEL

```typescript
export const INTERNAL_MESSAGE_CHANNEL = "webchat" as const;
```

这是 Web UI 的内部频道标识，用于表示消息来自 web 界面，而不是来自实际的通讯频道（如 Discord、Telegram 等）。

## 总结

这个问题的本质是：**Web UI (`chat.send`) 是一个通用聊天接口，不知道用户想要发送消息到哪个频道。**

解决方案是：
1. **短期**：在消息中明确指定 `channel` 参数
2. **长期**：在配置中设置默认频道

这是一个架构设计问题，而不是 bug。`chat.send` 方法设计用于一般聊天场景，当需要发送到特定频道时，需要明确指定目标频道。
