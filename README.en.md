# OpenClaw Security Doc (AI-first)

This repository is designed for a **copy-paste workflow**: users can paste one prompt into OpenClaw and let it complete a secure baseline setup end-to-end.

## 1) One-shot prompt (recommended)

Paste this block to your OpenClaw session:

```text
Please apply a least-privilege security baseline following openclaw-security-doc (AI-first workflow).

Execution requirements:
1) Run read-only checks first:
   - openclaw status
   - openclaw security audit --deep
   - openclaw update status
2) If required info is missing, ask me first:
   - OWNER_USER_ID
   - GROUP_ID (if group usage is needed)
   - whether non-Telegram channels are used
3) Backup config before any change:
   - ~/.openclaw/openclaw.json -> ~/.openclaw/openclaw.json.bak.<timestamp>
4) Apply minimal-diff hardening (no full overwrite):
   - gateway.bind=loopback
   - gateway.auth.mode=token (generate token if missing)
   - channels.*.allowFrom only OWNER_USER_ID
   - group policy allowlist + requireMention=true
   - tools.elevated.enabled=true with allowFrom restricted to OWNER_USER_ID
   - memory.qmd.scope.default=deny, allow direct chat only
   - tighten per-agent tool permissions (least privilege)
5) Restart and verify:
   - openclaw gateway restart
   - openclaw security audit --deep
   - openclaw update status
6) Output an auditable report:
   - changed key paths
   - backup file path
   - audit summary (critical/warn/info)
   - pending items and next steps

Security constraints:
- never print raw tokens
- do not expose Control UI publicly
- ask for confirmation before destructive or external actions
```

---

## 2) Repository contents

- `OpenClaw-安全配置手册-脱敏发布版.md`
  - Full hardened baseline and config template (Chinese)
  - Reverse-proxy warning handling
  - Host-level hardening and checklist
- `prompts/安全提示词模板-SOUL_AGENTS_USER_HEARTBEAT.md`
  - Prompt templates for SOUL / AGENTS / USER / HEARTBEAT

---

## 3) Execution boundaries for AI

- Always backup first, then modify.
- Prefer patch/minimal change over full config replacement.
- Never leak credentials in logs/output.
- Require explicit confirmation for firewall/SSH/public exposure changes.

---

## 4) Manual verification commands

```bash
openclaw status
openclaw security audit --deep
openclaw update status
```

---

## License

MIT
