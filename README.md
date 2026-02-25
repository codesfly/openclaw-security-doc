# OpenClaw Security Doc

OpenClaw 自托管安全配置文档（脱敏发布版），用于帮助其他用户快速搭建**最小暴露、最小权限、可审计**的运行环境。

## 内容

- `OpenClaw-安全配置手册-脱敏发布版.md`
  - 推荐安全基线（Gateway / 消息入口 / Agent 权限 / Memory Scope）
  - 可复用配置模板（占位符可直接替换）
  - 部署与复核命令
  - 反代场景 warning 处理
  - 主机层加固建议
  - 一页 Checklist

## 快速开始

1. 复制模板并替换占位符：
   - `<RANDOM_HEX_TOKEN>`
   - `<OWNER_USER_ID>`
   - `<GROUP_ID>`
2. 备份原配置：

```bash
cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.bak.$(date +%F-%H%M%S)
```

3. 应用配置后重启：

```bash
openclaw gateway restart
```

4. 运行审计：

```bash
openclaw security audit --deep
openclaw update status
```


## 额外内容：安全提示词模板

- `prompts/安全提示词模板-SOUL_AGENTS_USER_HEARTBEAT.md`
  - 提供 SOUL / AGENTS / USER / HEARTBEAT 四类脱敏模板
  - 用于统一“外发先确认、破坏性先确认、最小权限、脱敏记录”等安全行为

## 安全原则

- 不要把真实 token / bot key / 私有 IP 提交到仓库
- 默认 `gateway.bind=loopback`，非必要不公网暴露
- 工具权限按 agent 分级，避免全量授权

## License

MIT
