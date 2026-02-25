# OpenClaw Security Doc (AI-first)

English version: [README.en.md](README.en.md)

这份仓库是给 **“直接丢给 OpenClaw 让它做”** 的安全配置文档。目标：
- 最小暴露（控制面不裸奔）
- 最小权限（agent/工具按角色分级）
- 可审计（改完可立即复核）

## 1) 一句话用法（推荐）

把下面整段话**原样发给你的 OpenClaw**（私聊里执行）：

```text
请按 openclaw-security-doc 仓库规范，帮我落地一套最小权限安全配置（AI-first 执行）。

执行要求：
1) 先读取当前配置并做只读体检：
   - openclaw status
   - openclaw security audit --deep
   - openclaw update status
2) 若缺少必要信息，先问我并等待回答：
   - OWNER_USER_ID
   - GROUP_ID（如果我要在群里使用）
   - 是否使用 Telegram 以外通道
3) 在改配置前，先备份：
   - ~/.openclaw/openclaw.json -> ~/.openclaw/openclaw.json.bak.<timestamp>
4) 使用“最小变更”原则应用安全配置（不要整文件覆盖）：
   - gateway.bind=loopback
   - gateway.auth.mode=token（若无 token 则生成）
   - channels.*.allowFrom 仅保留 OWNER_USER_ID
   - 群聊策略 allowlist + requireMention=true
   - tools.elevated.enabled=true 且 allowFrom 限定 OWNER_USER_ID
   - memory.qmd.scope.default=deny，仅 direct 放行
   - 按角色收紧 agent 工具权限（最小权限）
5) 重启并复核：
   - openclaw gateway restart
   - openclaw security audit --deep
   - openclaw update status
6) 最后输出“可审计报告”：
   - 改了哪些键（key path 列表）
   - 备份文件路径
   - 审计结果（critical/warn/info）
   - 未完成项和下一步建议

安全要求：
- 不输出任何 token 明文
- 不把控制面改成公网监听
- 任何破坏性或外发操作先征求我确认
```

---

## 2) 仓库内容

- `OpenClaw-安全配置手册-脱敏发布版.md`
  - 完整安全基线与配置模板
  - 反代 warning 处理
  - 主机层加固与 checklist
- `prompts/安全提示词模板-SOUL_AGENTS_USER_HEARTBEAT.md`
  - SOUL / AGENTS / USER / HEARTBEAT 的安全提示词模板

---

## 3) 给 AI 的执行边界（建议固定）

- 必须先备份，再改配置。
- 优先 `config.patch` / 最小改动，避免覆盖用户已有配置。
- 不泄露密钥、不打印明文 token。
- 若涉及防火墙/SSH/公网暴露，必须先确认。

---

## 4) 手动复核命令（人类可直接运行）

```bash
openclaw status
openclaw security audit --deep
openclaw update status
```

---

## 5) 常见场景

- **本机单用户（推荐）**：保持 `gateway.bind=loopback`。
- **反向代理场景**：配置 `gateway.trustedProxies`，仅信任代理 IP。
- **多 agent**：每个 agent 单独配置工具白名单，默认 deny 高风险能力。

---

## License

MIT
