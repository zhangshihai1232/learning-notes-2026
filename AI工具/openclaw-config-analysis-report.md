# OpenClaw 配置系统深度分析报告

## 目录

1. [执行摘要](#一执行摘要)
2. [全局配置定义](#二全局配置定义)
3. [配置存储位置详解](#三配置存储位置详解)
4. [dist目录的角色](#四dist目录的角色)
5. [配置加载优先级](#五配置加载优先级)
6. [Web UI配置机制](#六web-ui配置机制)
7. [Gateway配置机制](#七gateway配置机制)
8. [插件系统配置](#八插件系统配置)
9. [Skills系统配置](#九skills系统配置)
10. [配置热重载机制](#十配置热重载机制)
11. [配置安全与敏感信息](#十一配置安全与敏感信息)
12. [不同环境的配置差异](#十二不同环境的配置差异)
13. [配置验证与错误处理](#十三配置验证与错误处理)
14. [Web UI配置同步](#十四web-ui配置同步)
15. [核心发现与建议](#十五核心发现与建议)

---

## 一、执行摘要

### 1.1 核心结论

| 问题              | 答案                                                 |
| --------------- | -------------------------------------------------- |
| **全局配置在哪里**     | `~/.openclaw/` 目录（或环境变量覆盖的路径）                      |
| **dist目录用于配置吗** | **否**，dist仅用于构建输出，不存储配置                            |
| **配置依赖dist吗**   | **否**，配置系统完全独立于dist目录                              |
| **启动时如何加载配置**   | 通过 `src/config/paths.ts` 和 `src/config/io.ts` 动态解析 |

### 1.2 关键发现

1. **配置与代码完全分离**：所有配置存储在用户主目录，不随代码构建而变化
2. **多层覆盖机制**：环境变量 > CLI参数 > 配置文件 > 默认值
3. **向后兼容**：支持旧版 `~/.clawdbot/` 目录
4. **热重载支持**：大部分配置可热加载，关键配置需重启

---

## 二、全局配置定义

### 2.1 什么是全局配置

**全局配置**必须具备以下特征：

| 特征 | 说明 |
|------|------|
| **跨会话持久化** | 不依赖于特定对话或会话 |
| **应用级设置** | 影响整个OpenClaw应用行为 |
| **用户级共享** | 同一用户的所有agent共享 |
| **独立于构建目录** | 不依赖于 `dist/` 目录位置 |
| **可环境覆盖** | 支持环境变量覆盖 |

### 2.2 全局配置包含的内容

```typescript
// OpenClawConfig 主配置类型
type OpenClawConfig = {
  meta?: { lastTouchedVersion?: string; lastTouchedAt?: string };
  env?: { vars?: Record<string, string>; shellEnv?: {...} };
  wizard?: { lastRunAt?: string; lastRunVersion?: string };
  gateway?: GatewayConfig;        // 网关配置
  channels?: ChannelsConfig;      // 频道配置
  models?: ModelsConfig;          // AI模型配置
  agents?: AgentsConfig;          // Agent配置
  skills?: SkillsConfig;          // Skills配置
  plugins?: PluginsConfig;        // 插件配置
  auth?: AuthConfig;              // 认证配置
  logging?: LoggingConfig;        // 日志配置
  cron?: CronConfig;              // 定时任务配置
  hooks?: HooksConfig;            // Webhook配置
  bindings?: BindingsConfig;      // 路由绑定配置
  // ... 更多配置段
};
```

---

## 三、配置存储位置详解

### 3.1 主要配置目录结构

```
~/.openclaw/                          # 主状态目录（可环境变量覆盖）
├── openclaw.json                     # 主配置文件（JSON5格式）
├── openclaw.json.bak                 # 自动备份（最多5个）
├── openclaw.json.bak.1               # 历史备份
├── .env                              # 环境变量文件
├── credentials/                      # OAuth凭证目录
│   └── oauth.json                    # OAuth令牌存储
├── skills/                           # 用户安装的skills
│   ├── my-skill-1/
│   │   └── SKILL.md
│   └── my-skill-2/
│       └── SKILL.md
├── agents/                           # Agent会话数据
│   └── {agentId}/
│       ├── sessions/
│       └── state/
├── logs/                             # 日志文件
│   ├── gateway.log
│   └── gateway.err.log
└── extensions/                       # 用户插件目录
    └── {plugin-name}/

~/.clawdbot/                          # 旧版状态目录（向后兼容）
├── clawdbot.json                     # 旧版配置文件
└── ...

{project-root}/                       # 项目根目录
├── skills/                           # 内置skills目录
│   ├── commit/
│   ├── debug/
│   └── ...
├── extensions/                       # 插件源码目录
│   ├── memory-lancedb/
│   ├── telegram/
│   └── ...
└── dist/                             # 构建输出目录
    ├── control-ui/                   # Web UI静态资源
    └── extensions/                   # 构建后的插件
```

### 3.2 配置文件搜索路径解析

**代码位置**: `src/config/paths.ts`

```typescript
// 状态目录优先级（从高到低）：
// 1. OPENCLAW_STATE_DIR / CLAWDBOT_STATE_DIR 环境变量
// 2. ~/.openclaw （新版默认）
// 3. ~/.clawdbot （旧版兼容）
// 4. ~/.moltbot, ~/.moldbot （更早版本）

export function resolveStateDir(
  env: NodeJS.ProcessEnv = process.env,
  homedir: () => string = os.homedir,
): string {
  const override = env.OPENCLAW_STATE_DIR?.trim() || env.CLAWDBOT_STATE_DIR?.trim();
  if (override) return resolveUserPath(override);

  const newDir = path.join(homedir(), ".openclaw");
  const legacyDirs = [".clawdbot", ".moltbot", ".moldbot"].map(d => path.join(homedir(), d));

  // 如果新版目录存在，使用它
  if (fs.existsSync(newDir)) return newDir;

  // 否则查找存在的旧版目录
  const existingLegacy = legacyDirs.find(dir => fs.existsSync(dir));
  if (existingLegacy) return existingLegacy;

  // 默认使用新版目录
  return newDir;
}

// 配置文件路径优先级：
// 1. OPENCLAW_CONFIG_PATH / CLAWDBOT_CONFIG_PATH 环境变量
// 2. $STATE_DIR/openclaw.json
// 3. $STATE_DIR/clawdbot.json （旧版兼容）

export function resolveConfigPath(
  env: NodeJS.ProcessEnv = process.env,
  stateDir: string = resolveStateDir(env, os.homedir),
): string {
  const override = env.OPENCLAW_CONFIG_PATH?.trim() || env.CLAWDBOT_CONFIG_PATH?.trim();
  if (override) return resolveUserPath(override);

  return path.join(stateDir, "openclaw.json");
}
```

### 3.3 环境变量覆盖体系

| 环境变量 | 用途 | 优先级 |
|----------|------|--------|
| `OPENCLAW_STATE_DIR` / `CLAWDBOT_STATE_DIR` | 覆盖状态目录 | 最高 |
| `OPENCLAW_CONFIG_PATH` / `CLAWDBOT_CONFIG_PATH` | 覆盖配置文件路径 | 最高 |
| `OPENCLAW_OAUTH_DIR` | OAuth凭证目录 | 高 |
| `OPENCLAW_GATEWAY_PORT` / `CLAWRDBOT_GATEWAY_PORT` | 网关端口 | 高 |
| `OPENCLAW_GATEWAY_TOKEN` | 网关认证令牌 | 高 |
| `OPENCLAW_GATEWAY_PASSWORD` | 网关密码 | 高 |
| `OPENCLAW_NIX_MODE` | Nix模式标志 | 中 |
| `OPENCLAW_PROFILE` | 配置文件名 | 中 |
| `OPENCLAW_CONTROL_UI_BASE_PATH` | Web UI基础路径 | 中 |
| `OPENCLAW_BUNDLED_SKILLS_DIR` | 内置skills目录覆盖 | 中 |
| `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, etc. | AI提供商API密钥 | 中 |

---

## 四、dist目录的角色

### 4.1 dist目录的真实用途

**dist目录仅用于构建输出，不用于配置存储**：

```
dist/                                 # 构建输出目录
├── index.js                          # CLI入口
├── entry.js                          # 程序入口
├── plugin-sdk/                       # 插件SDK
│   └── index.js
├── control-ui/                       # Web UI静态资源（Vite构建输出）
│   ├── index.html
│   ├── assets/
│   │   ├── index-xxx.js
│   │   └── index-xxx.css
│   └── ...
└── extensions/                       # 构建后的插件（可选）
```

### 4.2 各组件与dist目录的关系

| 组件 | 是否使用dist | 使用方式 | 配置来源 |
|------|-------------|----------|----------|
| **Gateway** | ⚠️ 间接 | 仅读取control-ui静态资源 | `~/.openclaw/openclaw.json` |
| **Web UI** | ✅ 运行 | 从dist/control-ui加载 | Gateway API注入 |
| **CLI** | ✅ 运行 | 从dist加载JS文件 | `~/.openclaw/openclaw.json` |
| **插件** | ⚠️ 可选 | 可从dist/extensions加载 | `~/.openclaw/openclaw.json` |
| **Skills** | ❌ 否 | 明确忽略dist | `~/.openclaw/skills/` 或源码 |

### 4.3 为什么配置不存储在dist目录

**设计原则**：

1. **分离关注点**：代码（dist）与配置（~/.openclaw）分离
2. **持久化**：dist可能被删除或重建，配置必须持久
3. **多环境**：同一代码可在不同环境使用不同配置
4. **权限**：dist通常是只读的，配置需要读写
5. **版本控制**：dist内容不提交到git，配置是用户数据

### 4.4 Gateway如何找到control-ui（与dist的关系）

**代码位置**: `src/gateway/control-ui.ts`

```typescript
function resolveControlUiRoot(): string | null {
  const here = path.dirname(fileURLToPath(import.meta.url));
  const execDir = (() => {
    try {
      return path.dirname(fs.realpathSync(process.execPath));
    } catch {
      return null;
    }
  })();

  const candidates = [
    // 1. 打包应用：control-ui与可执行文件同级
    execDir ? path.resolve(execDir, "control-ui") : null,
    // 2. 从dist运行：dist/gateway/control-ui.js -> dist/control-ui
    path.resolve(here, "../control-ui"),
    // 3. 从源码运行：src/gateway/control-ui.ts -> dist/control-ui
    path.resolve(here, "../../dist/control-ui"),
    // 4. 开发回退：cwd/dist/control-ui
    path.resolve(process.cwd(), "dist", "control-ui"),
  ].filter((dir): dir is string => Boolean(dir));

  for (const dir of candidates) {
    if (fs.existsSync(path.join(dir, "index.html"))) return dir;
  }
  return null;
}
```

**关键结论**：
- Gateway**不依赖**固定的dist路径
- 使用多路径候选策略适配不同运行环境
- 实际配置仍然来自 `~/.openclaw/openclaw.json`

---

## 五、配置加载优先级

### 5.1 完整优先级顺序（从高到低）

```
┌─────────────────────────────────────────────────────────────┐
│  1. 命令行参数（--config, --port, --bind等）                  │
│     例：openclaw gateway --port 8080                         │
├─────────────────────────────────────────────────────────────┤
│  2. 环境变量（OPENCLAW_* / CLAWDBOT_*）                      │
│     例：OPENCLAW_GATEWAY_PORT=8080                          │
├─────────────────────────────────────────────────────────────┤
│  3. 运行时配置覆盖（applyConfigOverrides）                    │
│     代码中动态设置的覆盖值                                     │
├─────────────────────────────────────────────────────────────┤
│  4. 主配置文件（~/.openclaw/openclaw.json）                  │
│     用户的主要配置存储                                         │
├─────────────────────────────────────────────────────────────┤
│  5. $include 引用的模块化配置                                 │
│     配置文件中通过$include包含的其他文件                        │
├─────────────────────────────────────────────────────────────┤
│  6. 配置中的环境变量（config.env.vars）                       │
│     openclaw.json中env.vars段定义的环境变量                    │
├─────────────────────────────────────────────────────────────┤
│  7. .env文件（CWD/.env 和 ~/.openclaw/.env）                 │
│     本地环境变量文件                                            │
├─────────────────────────────────────────────────────────────┤
│  8. 环境变量默认值（env.defaults）                            │
│     配置中定义的默认环境变量                                    │
├─────────────────────────────────────────────────────────────┤
│  9. 代码硬编码默认值（src/config/defaults.ts）               │
│     程序内置的默认值                                            │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 配置加载代码流程

**代码位置**: `src/config/io.ts`

```typescript
export function createConfigIO(overrides: ConfigIoDeps = {}) {
  const deps = normalizeDeps(overrides);

  // 确定配置路径
  const requestedConfigPath = resolveConfigPathForDeps(deps);
  const candidatePaths = deps.configPath
    ? [requestedConfigPath]
    : resolveDefaultConfigCandidates(deps.env, deps.homedir);

  const configPath = candidatePaths.find(c => deps.fs.existsSync(c)) ?? requestedConfigPath;

  function loadConfig(): OpenClawConfig {
    // 1. 检查文件存在性
    if (!deps.fs.existsSync(configPath)) {
      // 尝试shell环境fallback
      if (shouldEnableShellEnvFallback(deps.env)) {
        loadShellEnvFallback({ configPath, ... });
      }
      return {};
    }

    // 2. 读取和解析 JSON5
    const raw = deps.fs.readFileSync(configPath, "utf-8");
    const parsed = deps.json5.parse(raw);

    // 3. 处理 $include 指令（模块化配置）
    const resolved = resolveConfigIncludes(parsed, configPath, { ... });

    // 4. 应用 config.env 到 process.env（支持 ${VAR} 引用）
    if (resolved?.env) {
      applyConfigEnv(resolved, deps.env);
    }

    // 5. 环境变量替换 ${VAR}
    const substituted = resolveConfigEnvVars(resolved, deps.env);

    // 6. 验证配置
    const validated = validateConfigObjectWithPlugins(substituted);

    // 7. 应用多级默认值
    const cfg = applyModelDefaults(
      applyCompactionDefaults(
        applyContextPruningDefaults(
          applyAgentDefaults(
            applySessionDefaults(applyLoggingDefaults(applyMessageDefaults(validated.config)))
          )
        )
      )
    );

    // 8. 应用运行时覆盖
    return applyConfigOverrides(cfg);
  }
}
```

### 5.3 $include 模块化配置

**代码位置**: `src/config/includes.ts`

支持通过 `$include` 指令实现配置模块化：

```json5
// ~/.openclaw/openclaw.json
{
  "$include": "./base.json5",           // 单文件包含
  "gateway": {
    "port": 18789
  }
}

// 或包含多个文件
{
  "$include": ["./base.json5", "./channels.json5"],
  "gateway": {
    "port": 18789
  }
}
```

**特性**：
- 最大嵌套深度: 10层 (`MAX_INCLUDE_DEPTH`)
- 支持循环引用检测
- 深度合并策略：数组合并，对象递归合并

---

## 六、Web UI配置机制

### 6.1 Web UI架构

```
┌─────────────────────────────────────────────────────────────┐
│                     Web UI (Browser)                         │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Lit-based Web Components                              │  │
│  │  - 配置编辑器                                          │  │
│  │  - Agent管理界面                                       │  │
│  │  - 日志查看器                                          │  │
│  └───────────────────────────────────────────────────────┘  │
│                         │                                    │
│              WebSocket  │  HTTP                              │
│                         ▼                                    │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                     Gateway Server                           │
│  ┌─────────────────────┐  ┌─────────────────────────────┐  │
│  │  WebSocket Handler  │  │  Control-UI Static Server   │  │
│  │  - config.get       │  │  - index.html               │  │
│  │  - config.set       │  │  - assets/*                 │  │
│  │  - config.apply     │  │  - 配置注入                 │  │
│  └─────────────────────┘  └─────────────────────────────┘  │
│                         │                                    │
│                         ▼                                    │
│              ┌──────────────────────┐                       │
│              │  ~/.openclaw/        │                       │
│              │  - openclaw.json     │                       │
│              │  - credentials/      │                       │
│              └──────────────────────┘                       │
└─────────────────────────────────────────────────────────────┘
```

### 6.2 Web UI入口与构建

**入口文件**: `ui/src/main.ts`

```typescript
import "./styles.css";
import "./ui/app.ts";
```

**HTML模板**: `ui/index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>OpenClaw Control</title>
  </head>
  <body>
    <openclaw-app></openclaw-app>
    <script type="module" src="/src/main.ts"></script>
  </body>
</html>
```

**构建配置**: `ui/vite.config.ts`

```typescript
export default defineConfig(({ command }) => {
  const envBase = process.env.OPENCLAW_CONTROL_UI_BASE_PATH?.trim();
  const base = envBase ? normalizeBase(envBase) : "./";
  return {
    base,
    build: {
      outDir: path.resolve(here, "../dist/control-ui"),  // 构建到dist/control-ui
      emptyOutDir: true,
      sourcemap: true,
    },
    server: {
      host: true,
      port: 5173,
      strictPort: true,
    },
  };
});
```

### 6.3 配置注入机制

**服务器端注入** (`src/gateway/control-ui.ts`):

```typescript
function injectControlUiConfig(html: string, opts: ControlUiInjectionOpts): string {
  const { basePath, assistantName, assistantAvatar } = opts;
  const script =
    `<script>` +
    `window.__OPENCLAW_CONTROL_UI_BASE_PATH__=${JSON.stringify(basePath)};` +
    `window.__OPENCLAW_ASSISTANT_NAME__=${JSON.stringify(assistantName ?? DEFAULT_ASSISTANT_IDENTITY.name)};` +
    `window.__OPENCLAW_ASSISTANT_AVATAR__=${JSON.stringify(assistantAvatar ?? DEFAULT_ASSISTANT_IDENTITY.avatar)};` +
    `</script>`;
  return html.replace("<head>", `<head>${script}`);
}
```

**客户端读取** (`ui/src/ui/app.ts`):

```typescript
const basePath = (window as any).__OPENCLAW_CONTROL_UI_BASE_PATH__ ?? "/";
```

### 6.4 运行时配置获取

客户端通过 **WebSocket API** 从Gateway获取配置：

```typescript
// ui/src/ui/controllers/config.ts
export async function loadConfig(state: ConfigState) {
  if (!state.client || !state.connected) return;
  state.configLoading = true;
  try {
    const res = (await state.client.request("config.get", {})) as ConfigSnapshot;
    applyConfigSnapshot(state, res);
  } catch (err) {
    state.lastError = String(err);
  } finally {
    state.configLoading = false;
  }
}
```

**配置快照结构**:

```typescript
interface ConfigSnapshot {
  exists: boolean;      // 配置文件是否存在
  valid: boolean;       // 配置是否有效
  config: object;       // 解析后的配置对象
  raw: string;          // 原始配置内容（JSON5）
  hash: string;         // 配置哈希（用于乐观锁）
  issues: unknown[];    // 验证问题列表
}
```

### 6.5 Web UI的本地存储

**浏览器LocalStorage** (`ui/src/ui/storage.ts`):

```typescript
const KEY = "openclaw.control.settings.v1";

export type UiSettings = {
  gatewayUrl: string;
  token: string;
  sessionKey: string;
  lastActiveSessionKey: string;
  theme: ThemeMode;
  chatFocusMode: boolean;
  chatShowThinking: boolean;
  splitRatio: number;
  navCollapsed: boolean;
};

export function loadSettings(): UiSettings {
  const defaultUrl = (() => {
    const proto = location.protocol === "https:" ? "wss" : "ws";
    return `${proto}://${location.host}`;
  })();

  const raw = localStorage.getItem(KEY);
  if (!raw) return { ...DEFAULT_SETTINGS, gatewayUrl: defaultUrl };

  try {
    return { ...DEFAULT_SETTINGS, ...JSON.parse(raw), gatewayUrl: defaultUrl };
  } catch {
    return { ...DEFAULT_SETTINGS, gatewayUrl: defaultUrl };
  }
}
```

---

## 七、Gateway配置机制

### 7.1 Gateway启动流程

```
┌─────────────────────────────────────────────────────────────┐
│                     Gateway启动流程                          │
├─────────────────────────────────────────────────────────────┤
│  1. CLI参数解析 (src/cli/gateway-cli/run.ts)                 │
│     - 解析 --port, --bind, --token 等参数                    │
│     - 检测 dev 模式 (OPENCLAW_PROFILE=dev)                   │
│                                                              │
│  2. 开发模式初始化 (ensureDevGatewayConfig)                  │
│     - 创建默认dev工作区                                       │
│     - 设置 gateway.mode=local                                │
│                                                              │
│  3. 加载配置 (loadConfig)                                    │
│     - 读取 ~/.openclaw/openclaw.json                        │
│     - 解析 $include                                          │
│     - 应用环境变量                                           │
│     - 验证配置                                               │
│                                                              │
│  4. 配置验证                                                  │
│     - 检查 gateway.mode === "local"                         │
│     - 验证必需配置                                            │
│                                                              │
│  5. 初始化插件系统                                            │
│     - 加载插件                                                │
│     - 验证插件配置                                            │
│                                                              │
│  6. 启动Sidecars                                             │
│     - 浏览器控制 (Browser Control)                           │
│     - Gmail监视器                                             │
│     - 频道插件                                                │
│     - Cron服务                                                │
│                                                              │
│  7. 启动WebSocket服务器                                       │
│     - 绑定端口 (默认18789)                                    │
│     - 启动配置热重载监听                                       │
│     - 开始接受连接                                            │
└─────────────────────────────────────────────────────────────┘
```

### 7.2 Gateway入口文件

**CLI入口**: `src/cli/gateway-cli/run.ts`

```typescript
async function runGatewayCommand(opts: GatewayRunOpts) {
  // 1. 开发模式检测
  const isDevProfile = process.env.OPENCLAW_PROFILE?.trim().toLowerCase() === "dev";
  const devMode = Boolean(opts.dev) || isDevProfile;

  // 2. 日志和调试设置
  setConsoleTimestampPrefix(true);
  setVerbose(Boolean(opts.verbose));

  // 3. 开发模式配置初始化
  if (devMode) {
    await ensureDevGatewayConfig({ reset: Boolean(opts.reset) });
  }

  // 4. 核心配置加载
  const cfg = loadConfig();

  // 5. 端口解析（环境变量 > CLI参数 > 配置文件 > 默认值18789）
  const portOverride = parsePort(opts.port);
  const port = portOverride ?? resolveGatewayPort(cfg);

  // 6. 配置验证（必须设置 gateway.mode=local）
  const mode = cfg.gateway?.mode;
  if (!opts.allowUnconfigured && mode !== "local") {
    if (!configExists) {
      defaultRuntime.error(`Missing config. Run \`openclaw setup\`...`);
    } else {
      defaultRuntime.error(`Gateway start blocked: set gateway.mode=local...`);
    }
    defaultRuntime.exit(1);
  }

  // 7. 启动Gateway
  await runGatewayLoop({ start: () => startGatewayServer(port, { ... }), runtime: defaultRuntime });
}
```

### 7.3 配置验证流程

```typescript
const cfg = loadConfig();
const mode = cfg.gateway?.mode;

// 必须设置 gateway.mode=local 才能启动
if (mode !== "local") {
  defaultRuntime.error(`Gateway start blocked: set gateway.mode=local`);
  defaultRuntime.exit(1);
}
```

### 7.4 端口解析优先级

**代码位置**: `src/config/paths.ts`

```typescript
export function resolveGatewayPort(cfg?: OpenClawConfig, env = process.env): number {
  // 1. 环境变量
  const envRaw = env.OPENCLAW_GATEWAY_PORT?.trim() || env.CLAWDBOT_GATEWAY_PORT?.trim();
  if (envRaw) {
    const parsed = Number.parseInt(envRaw, 10);
    if (Number.isFinite(parsed) && parsed > 0) return parsed;
  }

  // 2. 配置文件
  const configPort = cfg?.gateway?.port;
  if (typeof configPort === "number" && Number.isFinite(configPort)) {
    if (configPort > 0) return configPort;
  }

  // 3. 默认值
  return DEFAULT_GATEWAY_PORT;  // 18789
}
```

---

## 八、插件系统配置

### 8.1 插件目录结构

```
extensions/                          # 插件源码目录
├── memory-lancedb/                  # 内存插件
│   ├── index.ts                     # 插件入口
│   ├── config.ts                    # 配置schema
│   ├── openclaw.plugin.json         # 插件清单
│   └── package.json
├── telegram/                        # Telegram频道插件
│   ├── index.ts
│   ├── openclaw.plugin.json
│   └── package.json
├── voice-call/                      # 语音通话插件
│   ├── index.ts
│   ├── src/config.ts
│   ├── openclaw.plugin.json
│   └── package.json
└── ...

dist/extensions/                     # 构建后的插件（可选）
```

### 8.2 插件发现顺序（优先级从高到低）

**代码位置**: `src/plugins/discovery.ts`

```typescript
export function discoverOpenClawPlugins(params: {
  workspaceDir?: string;
  extraPaths?: string[];
}): PluginDiscoveryResult {
  // 1. 配置路径 (config.plugins.loadPaths)
  for (const extraPath of extra) {
    discoverFromPath({ origin: "config", ... });
  }

  // 2. 工作区目录 (.openclaw/extensions/)
  discoverInDirectory({
    dir: path.join(workspaceRoot, ".openclaw", "extensions"),
    origin: "workspace"
  });

  // 3. 全局目录 (~/.clawdbot/extensions/)
  discoverInDirectory({
    dir: path.join(resolveConfigDir(), "extensions"),
    origin: "global"
  });

  // 4. 捆绑目录 (dist/extensions/)
  discoverInDirectory({
    dir: bundledDir,
    origin: "bundled"
  });
}
```

### 8.3 插件配置加载流程

```
┌─────────────────────────────────────────────────────────────┐
│                     插件配置加载流程                          │
├─────────────────────────────────────────────────────────────┤
│  1. 配置规范化 (normalizePluginsConfig)                      │
│     - 解析 enabled, allow, deny, loadPaths                   │
│     - 解析 slots, entries                                    │
│                                                              │
│  2. 插件发现 (discoverOpenClawPlugins)                       │
│     - 扫描所有来源的插件候选                                   │
│     - 优先级：config > workspace > global > bundled         │
│                                                              │
│  3. Manifest加载 (loadPluginManifestRegistry)                │
│     - 读取 openclaw.plugin.json                             │
│     - 验证 configSchema                                      │
│     - 缓存 (200ms TTL)                                       │
│                                                              │
│  4. 插件加载循环                                              │
│     - 检查启用状态 (resolveEnableState)                      │
│     - 验证配置schema                                          │
│     - JITI加载模块                                            │
│     - 解析导出                                                │
│     - 验证配置值 (validatePluginConfig)                      │
│     - 调用 register(api) 注册插件                            │
└─────────────────────────────────────────────────────────────┘
```

### 8.4 插件配置存储位置

插件配置存储在**全局配置文件**中：

```json5
// ~/.openclaw/openclaw.json
{
  "plugins": {
    "enabled": ["memory-lancedb", "telegram"],  // 启用列表
    "allow": [],      // 允许列表（白名单）
    "deny": [],       // 拒绝列表（黑名单）
    "loadPaths": [],  // 额外加载路径
    "slots": {
      "memory": "memory-lancedb"  // 插槽分配
    },
    "entries": {
      // 插件专属配置
      "memory-lancedb": {
        "enabled": true,
        "config": {
          "embedding": {
            "provider": "openai",
            "apiKey": "${OPENAI_API_KEY}",
            "model": "text-embedding-3-small"
          },
          "dbPath": "~/.openclaw/memory/lancedb"
        }
      },
      "telegram": {
        "enabled": true,
        "config": {}  // 空配置
      }
    }
  }
}
```

### 8.5 插件如何获取配置

```typescript
// 插件注册时接收API对象
const plugin = {
  id: "memory-lancedb",
  configSchema: memoryConfigSchema,

  register(api: OpenClawPluginApi) {
    // api.config - 全局配置
    const globalConfig = api.config;
    const channels = globalConfig.channels;

    // api.pluginConfig - 插件专属配置
    const pluginCfg = api.pluginConfig;
    const dbPath = api.resolvePath(pluginCfg.dbPath ?? "~/.openclaw/memory");

    // 使用配置初始化
    const db = new MemoryDB(dbPath);
  }
};
```

---

## 九、Skills系统配置

### 9.1 Skills目录结构

```
skills/                              # 内置skills目录（项目根）
├── commit/                          # 提交skill
│   └── SKILL.md
├── debug/                           # 调试skill
├── docker/                          # Docker skill
├── git/                             # Git skill
├── pr/                              # PR skill
└── ...

~/.openclaw/skills/                  # 用户skills目录
├── my-custom-skill/
│   └── SKILL.md
└── ...

{workspace}/skills/                  # 工作区skills目录（最高优先级）
└── project-specific-skill/
    └── SKILL.md
```

### 9.2 Skills加载来源（优先级从低到高）

**代码位置**: `src/agents/skills/workspace.ts`

```typescript
function loadSkillEntries(workspaceDir: string, opts?: {...}): SkillEntry[] {
  const managedSkillsDir = opts?.managedSkillsDir ?? path.join(CONFIG_DIR, "skills");
  const workspaceSkillsDir = path.join(workspaceDir, "skills");
  const bundledSkillsDir = opts?.bundledSkillsDir ?? resolveBundledSkillsDir();
  const extraDirsRaw = opts?.config?.skills?.load?.extraDirs ?? [];
  const pluginSkillDirs = resolvePluginSkillDirs({...});

  // 加载所有来源
  const extraSkills = mergedExtraDirs.flatMap((dir) => loadSkills({ dir, source: "openclaw-extra" }));
  const bundledSkills = bundledSkillsDir ? loadSkills({ dir: bundledSkillsDir, source: "openclaw-bundled" }) : [];
  const managedSkills = loadSkills({ dir: managedSkillsDir, source: "openclaw-managed" });
  const workspaceSkills = loadSkills({ dir: workspaceSkillsDir, source: "openclaw-workspace" });

  // 合并优先级: extra < bundled < managed < workspace
  const merged = new Map<string, Skill>();
  for (const skill of extraSkills) merged.set(skill.name, skill);
  for (const skill of bundledSkills) merged.set(skill.name, skill);
  for (const skill of managedSkills) merged.set(skill.name, skill);
  for (const skill of workspaceSkills) merged.set(skill.name, skill);

  return Array.from(merged.values());
}
```

### 9.3 Bundled Skills目录解析

**代码位置**: `src/agents/skills/bundled-dir.ts`

```typescript
export function resolveBundledSkillsDir(): string | undefined {
  // 1. 环境变量覆盖
  const override = process.env.OPENCLAW_BUNDLED_SKILLS_DIR?.trim();
  if (override) return override;

  // 2. 可执行文件同级目录
  try {
    const execDir = path.dirname(process.execPath);
    const sibling = path.join(execDir, "skills");
    if (fs.existsSync(sibling)) return sibling;
  } catch { /* ignore */ }

  // 3. 包根目录（项目根目录的skills/）
  try {
    const moduleDir = path.dirname(fileURLToPath(import.meta.url));
    const root = path.resolve(moduleDir, "..", "..", "..");
    const candidate = path.join(root, "skills");
    if (fs.existsSync(candidate)) return candidate;
  } catch { /* ignore */ }

  return undefined;
}
```

**关键结论**：
- Skills从**源代码目录**加载，不依赖dist目录
- Bundled skills位于**项目根目录**的 `skills/`
- 环境变量 `OPENCLAW_BUNDLED_SKILLS_DIR` 可覆盖

### 9.4 Skills Watch模式

**代码位置**: `src/agents/skills/refresh.ts`

```typescript
export function ensureSkillsWatcher(params: { workspaceDir: string; config?: OpenClawConfig }) {
  const watchEnabled = params.config?.skills?.load?.watch !== false;
  const debounceMs = params.config?.skills?.load?.watchDebounceMs ?? 250;

  const watcher = chokidar.watch(watchPaths, {
    ignoreInitial: true,
    awaitWriteFinish: {
      stabilityThreshold: debounceMs,
      pollInterval: 100,
    },
    // 明确忽略dist目录
    ignored: [
      /(^|[\/])\.git([\/]|$)/,
      /(^|[\/])node_modules([\/]|$)/,
      /(^|[\/])dist([\/]|$)/,
    ],
  });
}
```

**关键发现**：Skills文件监听器**明确忽略dist目录**，确保从源代码加载。

### 9.5 Skills配置存储

```json5
// ~/.openclaw/openclaw.json
{
  "skills": {
    "allowBundled": ["commit", "debug", "docker"],  // 允许的内置skills
    "load": {
      "extraDirs": ["/path/to/custom/skills"],      // 额外加载目录
      "watch": true,                                   // 启用文件监听
      "watchDebounceMs": 250                          // 防抖毫秒
    },
    "entries": {
      // Skill专属配置
      "my-skill": {
        "enabled": true,
        "apiKey": "${MY_SKILL_API_KEY}",
        "env": {
          "CUSTOM_VAR": "value"
        },
        "config": {
          "customOption": true
        }
      }
    }
  }
}
```

---

## 十、配置热重载机制

### 10.1 热重载模式

**代码位置**: `src/config/types.gateway.ts`

```typescript
export type GatewayReloadMode = "off" | "restart" | "hot" | "hybrid";

export type GatewayReloadConfig = {
  mode?: GatewayReloadMode;      // 默认: hybrid
  debounceMs?: number;           // 默认: 300
};
```

| 模式 | 说明 |
|------|------|
| **hybrid** (默认) | 热应用安全变更；关键变更需要重启 |
| **hot** | 仅应用热安全变更；需要重启时记录日志 |
| **restart** | 任何配置变更都重启Gateway |
| **off** | 禁用热重载 |

### 10.2 配置文件监听

**代码位置**: `src/gateway/config-reload.ts`

```typescript
const watcher = chokidar.watch(opts.watchPath, {
  ignoreInitial: true,
  awaitWriteFinish: { stabilityThreshold: 200, pollInterval: 50 },
  usePolling: Boolean(process.env.VITEST),
});

watcher.on("add", schedule);
watcher.on("change", schedule);
watcher.on("unlink", schedule);
```

### 10.3 重载规则定义

```typescript
const BASE_RELOAD_RULES: ReloadRule[] = [
  // 支持热重载的配置
  { prefix: "hooks.gmail", kind: "hot", actions: ["restart-gmail-watcher"] },
  { prefix: "hooks", kind: "hot", actions: ["reload-hooks"] },
  { prefix: "cron", kind: "hot", actions: ["restart-cron"] },
  { prefix: "browser", kind: "hot", actions: ["restart-browser-control"] },
  { prefix: "web", kind: "hot", actions: ["restart-channels", { channel: "whatsapp" }] },
  { prefix: "channels.telegram", kind: "hot", actions: ["restart-channels", { channel: "telegram" }] },
  { prefix: "channels.discord", kind: "hot", actions: ["restart-channels", { channel: "discord" }] },
  { prefix: "channels.signal", kind: "hot", actions: ["restart-channels", { channel: "signal" }] },
  { prefix: "channels.imessage", kind: "hot", actions: ["restart-channels", { channel: "imessage" }] },
  { prefix: "agents.defaults.heartbeat", kind: "hot", actions: ["restart-heartbeat"] },
  { prefix: "agent.heartbeat", kind: "hot", actions: ["restart-heartbeat"] },

  // 无操作的配置（仅客户端使用）
  { prefix: "gateway.remote", kind: "none" },
  { prefix: "gateway.reload", kind: "none" },
  { prefix: "identity", kind: "none" },
  { prefix: "wizard", kind: "none" },
  { prefix: "logging", kind: "none" },
  { prefix: "ui", kind: "none" },

  // 需要重启的配置
  { prefix: "plugins", kind: "restart" },
  { prefix: "gateway", kind: "restart" },
  { prefix: "discovery", kind: "restart" },
  { prefix: "canvasHost", kind: "restart" },
];
```

### 10.4 热重载执行流程

```typescript
const runReload = async () => {
  const snapshot = await opts.readSnapshot();
  if (!snapshot.valid) {
    opts.log.warn(`config reload skipped (invalid config)`);
    return;
  }

  const nextConfig = snapshot.config;
  const changedPaths = diffConfigPaths(currentConfig, nextConfig);
  if (changedPaths.length === 0) return;

  const plan = buildGatewayReloadPlan(changedPaths);

  if (settings.mode === "off") {
    opts.log.info("config reload disabled");
    return;
  }

  if (settings.mode === "restart" || plan.restartGateway) {
    opts.onRestart(plan, nextConfig);
    return;
  }

  await opts.onHotReload(plan, nextConfig);
};
```

---

## 十一、配置安全与敏感信息

### 11.1 敏感信息存储位置

| 位置 | 用途 | 推荐权限 |
|------|------|----------|
| `~/.openclaw/credentials/oauth.json` | OAuth凭据 | 0o600 |
| `~/.openclaw/auth-profiles.json` | API Key配置 | 0o600 |
| macOS Keychain | Claude Code/Codex CLI凭据 | OS保护 |
| 环境变量 | 运行时敏感信息 | 内存 |

### 11.2 配置脱敏机制

**代码位置**: `src/logging/redact.ts`

```typescript
export type RedactSensitiveMode = "off" | "tools";
const DEFAULT_REDACT_MODE: RedactSensitiveMode = "tools";

// 脱敏模式（默认）：只脱敏工具调用中的敏感信息
```

**18种敏感信息模式**：

| 模式 | 正则表达式 | 匹配内容 |
|------|-----------|----------|
| OpenAI | `\b(sk-[A-Za-z0-9_-]{8,})\b` | OpenAI API keys |
| GitHub | `\b(ghp_[A-Za-z0-9]{20,})\b` | GitHub PAT |
| Bearer | `\bBearer\s+([A-Za-z0-9._\-=+]{18,})\b` | Bearer令牌 |
| PEM | `-----BEGIN [A-Z ]*PRIVATE KEY-----...` | 私钥块 |
| Slack | `\b(xox[baprs]-[A-Za-z0-9-]{10,})\b` | Slack tokens |

**掩码规则**：
```typescript
const DEFAULT_REDACT_MIN_LENGTH = 18;
const DEFAULT_REDACT_KEEP_START = 6;  // 保留前6位
const DEFAULT_REDACT_KEEP_END = 4;    // 保留后4位

// 示例：sk-abc123def456ghi789 → sk-abc…hi789
```

### 11.3 文件权限安全

**代码位置**: `src/security/fix.ts`

```typescript
export const SECURITY_FIX_RECOMMENDATIONS: SecurityRecommendation[] = [
  { pathType: "state-dir", path: stateDir, mode: 0o700 },      // rwx------
  { pathType: "config", path: CONFIG_PATH, mode: 0o600 },      // rw-------
  { pathType: "oauth-dir", path: oauthDir, mode: 0o700 },      // rwx------
  { pathType: "auth-profiles", path: authProfilesPath, mode: 0o600 },
  { pathType: "agent-state", path: agentStateDir, mode: 0o700 },
];
```

### 11.4 安全审计检查

**代码位置**: `src/security/audit.ts`

| 检查ID | 严重程度 | 说明 |
|--------|----------|------|
| `fs.config.perms_world_readable` | critical | 配置文件全局可读 |
| `fs.state_dir.perms_world_writable` | critical | 状态目录全局可写 |
| `gateway.bind_no_auth` | critical | 网关绑定非loopback且无认证 |
| `gateway.loopback_no_auth` | critical | loopback网关缺少认证 |
| `gateway.control_ui.device_auth_disabled` | critical | 设备认证被禁用 |
| `logging.redact_off` | warn | 敏感信息脱敏已关闭 |
| `config.secrets.gateway_password_in_config` | warn | 网关密码存储在配置中 |

### 11.5 敏感信息最佳实践

```json5
// openclaw.json - 使用环境变量引用
{
  "gateway": {
    "auth": {
      // 推荐：使用环境变量
      "token": "${OPENCLAW_GATEWAY_TOKEN}",
      "password": "${OPENCLAW_GATEWAY_PASSWORD}"
    }
  },
  "models": {
    "providers": {
      "anthropic": {
        // 推荐：使用环境变量
        "apiKey": "${ANTHROPIC_API_KEY}"
      },
      "openai": {
        "apiKey": "${OPENAI_API_KEY}"
      }
    }
  },
  "plugins": {
    "entries": {
      "memory-lancedb": {
        "config": {
          "embedding": {
            "apiKey": "${OPENAI_API_KEY}"
          }
        }
      }
    }
  }
}
```

---

## 十二、不同环境的配置差异

### 12.1 开发环境（Dev）

**环境变量**：
- `OPENCLAW_PROFILE=dev`
- `OPENCLAW_GATEWAY_PORT=19001`（默认dev端口）

**自动初始化** (`src/cli/gateway-cli/dev.ts`)：

```typescript
export async function ensureDevGatewayConfig(opts: { reset?: boolean }) {
  // 1. 创建dev工作区 ~/.openclaw/workspace-dev
  // 2. 设置 gateway.mode=local
  // 3. 创建C3-PO身份代理
  // 4. 初始化workspace文件：AGENTS.md, SOUL.md, TOOLS.md, IDENTITY.md, USER.md
}
```

**Dev工作区位置**：`~/.openclaw/workspace-dev`

### 12.2 Docker环境

**docker-compose.yml**：

```yaml
services:
  openclaw-gateway:
    image: ${OPENCLAW_IMAGE:-openclaw:local}
    environment:
      HOME: /home/node
      OPENCLAW_GATEWAY_TOKEN: ${OPENCLAW_GATEWAY_TOKEN}
    volumes:
      - ${OPENCLAW_CONFIG_DIR}:/home/node/.openclaw
      - ${OPENCLAW_WORKSPACE_DIR}:/home/node/.openclaw/workspace
    ports:
      - "${OPENCLAW_GATEWAY_PORT:-18789}:18789"
    command: [
      "node", "dist/index.js", "gateway",
      "--bind", "${OPENCLAW_GATEWAY_BIND:-lan}",
      "--port", "${OPENCLAW_GATEWAY_PORT:-18789}"
    ]
```

**Docker特性**：
- 使用非root `node`用户（uid 1000）
- 配置目录挂载到 `/home/node/.openclaw`
- `NODE_ENV=production`

### 12.3 Nix模式

**代码位置**: `src/config/paths.ts`

```typescript
export function resolveIsNixMode(env: NodeJS.ProcessEnv = process.env): boolean {
  return env.OPENCLAW_NIX_MODE === "1";
}
```

**Nix模式特性**：
- 禁用自动安装流程
- 配置为只读（由Nix管理）
- UI显示只读Nix模式横幅
- 依赖缺失时显示Nix特定的修复建议

### 12.4 打包应用（macOS App）

**LaunchAgent配置**：

```typescript
const GATEWAY_LAUNCHD_LABEL = "ai.openclaw.gateway";
const GATEWAY_LAUNCHD_PLIST_PATH = "~/Library/LaunchAgents/ai.openclaw.gateway.plist";

// 日志路径
const logDir = path.join(stateDir, "logs");
const stdoutPath = path.join(logDir, "gateway.log");
const stderrPath = path.join(logDir, "gateway.err.log");
```

**Profile支持**：
- 默认profile：`~/.openclaw`
- Named profile：`~/.openclaw-<profile>`
- LaunchAgent label per profile：`ai.openclaw.<profile>`

### 12.5 测试/CI环境

**代码位置**: `test/test-env.ts`

```typescript
export function installTestEnv() {
  const tempHome = fs.mkdtempSync(
    path.join(os.tmpdir(), "openclaw-test-home-")
  );

  process.env.HOME = tempHome;
  process.env.OPENCLAW_TEST_HOME = tempHome;
  process.env.OPENCLAW_TEST_FAST = "1";

  // 清理敏感环境变量
  delete process.env.OPENCLAW_CONFIG_PATH;
  delete process.env.OPENCLAW_STATE_DIR;
  delete process.env.OPENAI_API_KEY;
  // ...
}
```

---

## 十三、配置验证与错误处理

### 13.1 Zod Schema验证

**代码位置**: `src/config/zod-schema.ts`

```typescript
export const OpenClawSchema = z
  .object({
    meta: z.object({...}).optional(),
    gateway: GatewaySchema.optional(),
    channels: ChannelsSchema.optional(),
    agents: AgentsSchema.optional(),
    skills: SkillsSchema.optional(),
    plugins: PluginsSchema.optional(),
    // ...
  })
  .strict()  // 禁止未识别键
  .superRefine((cfg, ctx) => {
    // 跨字段验证
    const agents = cfg.agents?.list ?? [];
    const agentIds = new Set(agents.map((agent) => agent.id));

    // 验证broadcast中的agent ID是否存在
    for (const [peerId, ids] of Object.entries(broadcast)) {
      for (const agentId of ids) {
        if (!agentIds.has(agentId)) {
          ctx.addIssue({
            code: z.ZodIssueCode.custom,
            path: ["broadcast", peerId],
            message: `Unknown agent id "${agentId}"`,
          });
        }
      }
    }
  });
```

### 13.2 配置迁移系统

**代码位置**: `src/config/legacy.migrations.part-1.ts`

```typescript
export const LEGACY_CONFIG_MIGRATIONS_PART_1: LegacyConfigMigration[] = [
  {
    id: "bindings.match.provider->bindings.match.channel",
    describe: "Move bindings[].match.provider to bindings[].match.channel",
    apply: (raw, changes) => {
      // 迁移逻辑
      if (touched) {
        changes.push("Moved bindings[].match.provider → bindings[].match.channel.");
      }
    },
  },
  // ... 30+ 迁移规则
];
```

### 13.3 Doctor命令

**代码位置**: `src/commands/doctor.ts`

```typescript
export async function doctorCommand(runtime: RuntimeEnv, options: DoctorOptions) {
  // 1. 检查更新
  await maybeOfferUpdateBeforeDoctor({...});

  // 2. 加载并迁移配置
  const configResult = await loadAndMaybeMigrateDoctorConfig({...});

  // 3. 检查gateway配置
  if (!cfg.gateway?.mode) { /* 提示配置 */ }

  // 4. 认证配置健康检查
  cfg = await maybeRepairAnthropicOAuthProfileId(cfg, prompter);

  // 5. 安全检查
  await noteSecurityWarnings(cfg);

  // 6. Gateway健康检查
  const { healthOk } = await checkGatewayHealth({...});

  // 7. 写入修复后的配置
  if (shouldWriteConfig) {
    await writeConfigFile(cfg);
  }
}
```

---

## 十四、Web UI配置同步

### 14.1 WebSocket API接口

**代码位置**: `src/gateway/server-methods/config.ts`

| 方法 | 功能 | 权限 |
|------|------|------|
| `config.get` | 获取当前配置快照 | operator |
| `config.set` | 设置完整配置 | operator.admin |
| `config.patch` | 增量更新配置 | operator.admin |
| `config.apply` | 应用配置并重启Gateway | operator.admin |
| `config.schema` | 获取配置模式定义 | operator |

### 14.2 配置应用流程（带重启）

```typescript
"config.apply": async ({ params, respond }) => {
  // 1. 验证参数
  // 2. 检查基础哈希（乐观锁）
  if (!requireConfigBaseHash(params, snapshot, respond)) return;

  // 3. 解析配置内容
  const parsedRes = parseConfigJson5(rawValue);

  // 4. 应用遗留迁移
  const migrated = applyLegacyMigrations(parsedRes.parsed);

  // 5. 验证配置对象
  const validated = validateConfigObjectWithPlugins(resolved);
  if (!validated.ok) {
    respond(false, undefined, errorShape(...));
    return;
  }

  // 6. 写入配置文件
  await writeConfigFile(validated.config);

  // 7. 创建重启哨兵
  const payload: RestartSentinelPayload = {
    kind: "config-apply",
    status: "ok",
    ts: Date.now(),
    sessionKey,
    message: note ?? null,
  };
  const sentinelPath = await writeRestartSentinel(payload);

  // 8. 计划Gateway重启
  const restart = scheduleGatewaySigusr1Restart({
    delayMs: restartDelayMs,
    reason: "config.apply",
  });

  // 9. 响应
  respond(true, {
    ok: true,
    config: validated.config,
    restart,
    sentinel: { path: sentinelPath, payload },
  }, undefined);
};
```

### 14.3 乐观锁机制

```typescript
function requireConfigBaseHash(params, snapshot, respond): boolean {
  const snapshotHash = resolveConfigSnapshotHash(snapshot);
  const baseHash = resolveBaseHash(params);

  // 哈希不匹配，配置已被修改
  if (baseHash !== snapshotHash) {
    respond(false, undefined, errorShape(
      ErrorCodes.INVALID_REQUEST,
      "config changed since last load"
    ));
    return false;
  }

  return true;
}
```

---

## 十五、核心发现与建议

### 15.1 与dist目录的关系总结

| 组件 | 是否依赖dist | 使用方式 | 配置来源 |
|------|-------------|----------|----------|
| **Gateway配置加载** | ❌ 否 | 完全不依赖 | `~/.openclaw/openclaw.json` |
| **Web UI静态资源** | ⚠️ 间接 | 多路径解析找control-ui | Gateway API注入 |
| **CLI运行** | ✅ 是 | 从dist加载JS | `~/.openclaw/openclaw.json` |
| **插件加载** | ⚠️ 可选 | 可从dist/extensions加载 | `~/.openclaw/openclaw.json` |
| **Skills加载** | ❌ 否 | 明确忽略dist | `~/.openclaw/skills/` 或源码 |
| **全局配置** | ❌ 否 | 全部在用户主目录 | `~/.openclaw/` |

### 15.2 全局配置定义（最终版）

**全局配置** = 存储在用户主目录（`~/.openclaw/`）、不依赖构建输出的配置：

```
~/.openclaw/
├── openclaw.json          ← 主配置文件（JSON5格式）
├── .env                   ← 环境变量文件
├── credentials/           ← OAuth凭据
├── skills/               ← 用户skills
├── agents/               ← Agent会话数据
└── logs/                 ← 日志文件
```

### 15.3 配置加载优先级（最终版）

```
1. 命令行参数（--config, --port等）
2. 环境变量（OPENCLAW_* / CLAWDBOT_*）
3. 运行时配置覆盖
4. 配置文件（$OPENCLAW_CONFIG_PATH 或 ~/.openclaw/openclaw.json）
5. $include 引用的模块化配置
6. 配置中的env.vars
7. .env文件（CWD/.env 和 ~/.openclaw/.env）
8. 代码硬编码默认值
```

### 15.4 关键设计优点

1. **配置与代码完全分离** - 配置不依赖dist目录
2. **多层覆盖机制** - 环境变量 > CLI > 配置文件 > 默认值
3. **热重载支持** - 大部分配置可热加载，关键配置需重启
4. **安全配置** - 文件权限600/700，敏感信息脱敏
5. **向后兼容** - 支持旧版`~/.clawdbot/`目录
6. **模块化配置** - 支持`$include`指令拆分配置文件

### 15.5 给开发者的建议

**如何正确使用全局配置**：

1. **读取配置**：始终使用 `loadConfig()` 而非直接读取文件
2. **路径解析**：使用 `resolveStateDir()` 和 `resolveConfigPath()`
3. **敏感信息**：使用 `${ENV_VAR}` 语法引用环境变量
4. **环境变量**：为新功能添加 `OPENCLAW_*` 前缀的环境变量覆盖
5. **默认值**：在 `src/config/defaults.ts` 中提供合理的默认值

**示例代码**：

```typescript
import { loadConfig, resolveStateDir } from "../config/io.js";
import { resolveGatewayPort } from "../config/paths.js";

// 正确：使用配置系统加载
const cfg = loadConfig();
const port = resolveGatewayPort(cfg, process.env);

// 正确：使用环境变量引用敏感信息
const apiKey = process.env.OPENAI_API_KEY || cfg.models?.providers?.openai?.apiKey;

// 错误：不要硬编码配置路径
const configPath = "~/.openclaw/openclaw.json";  // ❌ 不要这样
```

---

## 附录：关键文件路径汇总

| 功能 | 文件路径 |
|------|----------|
| 配置路径解析 | `src/config/paths.ts` |
| 配置IO | `src/config/io.ts` |
| 默认值 | `src/config/defaults.ts` |
| Zod Schema | `src/config/zod-schema.ts` |
| 配置验证 | `src/config/validation.ts` |
| 配置迁移 | `src/config/legacy.migrations.part-1.ts` |
| 环境变量加载 | `src/infra/dotenv.ts` |
| 配置CLI | `src/cli/config-cli.ts` |
| Gateway配置重载 | `src/gateway/config-reload.ts` |
| Skills刷新 | `src/agents/skills/refresh.ts` |
| 插件加载器 | `src/plugins/loader.ts` |
| 安全审计 | `src/security/audit.ts` |
| 敏感信息脱敏 | `src/logging/redact.ts` |
| Doctor命令 | `src/commands/doctor.ts` |

---

**报告完成**

*生成时间：2026年1月*
*分析对象：OpenClaw 配置系统*
