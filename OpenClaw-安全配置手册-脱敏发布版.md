# OpenClaw 安全配置手册（脱敏发布版）

> 版本：v1.0  
> 适用：个人/小团队自托管 OpenClaw（Linux 主机优先）

## 1) 安全目标

- **最小暴露**：Gateway 默认仅本机可访问（loopback），不直接暴露公网。
- **最小权限**：不同 agent 拥有不同工具权限，避免超权限执行。
- **最小入口**：消息入口按账号/群组白名单限制，群内要求 @ 提及。
- **可审计**：变更后可用标准命令复核（audit / status / update status）。

---

## 2) 推荐安全基线

### A. Gateway 控制面

- `gateway.bind=loopback`
- `gateway.auth.mode=token`
- `gateway.tailscale.mode=off`（按需开启）

含义：默认只允许本机访问控制面，且必须携带 token。

### B. 消息入口（以 Telegram 为例）

- `allowFrom` 限定可控用户 ID
- 群聊使用 `groupPolicy=allowlist`
- 群内 `requireMention=true`，防串扰
- 非主 bot 的 DM 可按需关闭（降低被私聊滥用风险）

### C. 工具与执行权限

- `tools.elevated.enabled=true`，但仅允许指定用户触发
- `exec.ask=off`（仅在你完全信任入口身份时使用）

### D. Agent 隔离

- `main`：管理总控
- 业务 agent：按职责配置工具白名单，显式 deny 高风险能力（如 `write/edit/browser/sessions_spawn`）

### E. 记忆访问范围

- memory scope 默认拒绝：`default=deny`
- 仅在 `direct` 私聊放行（避免群聊上下文写入记忆）

### F. 插件最小化

- 仅启用必要插件（例如 `telegram`、`memory-core`）
- 不启用未使用插件

---

## 3) 可复用“安全模板”（请替换占位符）

> 文件：`~/.openclaw/openclaw.json`（不要把真实 token 提交到 Git）

```json
{
  "gateway": {
    "bind": "loopback",
    "auth": {
      "mode": "token",
      "token": "<RANDOM_HEX_TOKEN>"
    },
    "tailscale": {
      "mode": "off"
    }
  },
  "tools": {
    "elevated": {
      "enabled": true,
      "allowFrom": {
        "telegram": ["<OWNER_USER_ID>"]
      }
    },
    "exec": {
      "ask": "off"
    }
  },
  "channels": {
    "telegram": {
      "enabled": true,
      "allowFrom": ["<OWNER_USER_ID>"],
      "groupPolicy": "allowlist",
      "accounts": {
        "main": {
          "groupPolicy": "allowlist",
          "groups": {
            "<GROUP_ID>": {
              "groupPolicy": "allowlist",
              "requireMention": true,
              "allowFrom": ["<OWNER_USER_ID>"]
            }
          }
        }
      }
    }
  },
  "memory": {
    "qmd": {
      "scope": {
        "default": "deny",
        "rules": [
          { "action": "allow", "match": { "chatType": "direct" } }
        ]
      }
    }
  }
}
```

---

## 4) 部署步骤（新用户可直接执行）

1. 备份原配置

```bash
cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.bak.$(date +%F-%H%M%S)
```

2. 编辑并应用配置（替换占位符后保存）

3. 重启 Gateway

```bash
openclaw gateway restart
```

4. 执行安全审计与版本检查

```bash
openclaw security audit --deep
openclaw update status
```

---

## 5) 常见 warning 说明（反代场景）

- `gateway.trusted_proxies_missing`
  - 含义：若通过反向代理暴露控制面，需要配置 `gateway.trustedProxies`
  - 处理原则：
    - **本机自用（推荐）**：保持 `bind=loopback`，不对外暴露
    - **必须走反代**：仅信任代理源 IP，配置 `trustedProxies`

示例（仅反代场景）：

```json
{
  "gateway": {
    "trustedProxies": ["127.0.0.1", "::1", "<REVERSE_PROXY_IP>"]
  }
}
```

---

## 6) 主机层（OpenClaw 之外）最低建议

> 注意：以下不由 OpenClaw 自动完成，需要主机管理员自行配置。

- 开启系统防火墙（UFW / nftables / 云安全组）
- SSH 仅密钥登录，禁用 root 直登
- 开启自动安全更新
- 开启全盘加密（FileVault/LUKS/BitLocker）
- 定期可恢复备份（系统盘 + 配置）

---

## 7) 日常巡检节奏（建议）

- 每周一次：`openclaw security audit --deep`
- 每周一次：`openclaw update status`
- 每次改配置后：`openclaw gateway restart` + 立即复核 audit

---

## 8) 一页 Checklist（交付版）

- [ ] Gateway 仅 loopback
- [ ] Gateway token 已设置且未泄露
- [ ] 入口 allowFrom 已限制
- [ ] 群聊 allowlist + requireMention 开启
- [ ] agent 工具权限已分级（最小权限）
- [ ] memory scope 默认 deny，仅 direct 放行
- [ ] 插件仅保留必要项
- [ ] `openclaw security audit --deep` 无 critical
- [ ] `openclaw update status` 已确认更新策略
- [ ] 主机防火墙/SSH/自动更新/备份已完成

---

## 9) 交付说明（抄作业指南）

- 先照抄模板，再按自己环境替换：`<OWNER_USER_ID>`、`<GROUP_ID>`、`<TOKEN>`。
- 切忌直接复制他人的 bot token / gateway token。
- 如果不是强需求，不要把 OpenClaw 控制面直接暴露到公网。
