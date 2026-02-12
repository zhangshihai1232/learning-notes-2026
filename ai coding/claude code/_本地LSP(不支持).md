
typescript：vtsls
```bash
 npm install -g vtsls
```
  
Claude Code 配置
```json
  {
    "languageServers": {
      "typescript": {
        "command": "vtsls",
        "args": ["--stdio"],
        "filetypes": ["typescript", "typescriptreact"]
      }
    }
  }
```

提升优先级：

1. always use LSP for navigation
2. grep替换为：ripgrep