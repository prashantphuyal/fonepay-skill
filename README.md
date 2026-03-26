# Fonepay Dynamic QR — Claude Code Skill

A skill for [Claude Code](https://claude.ai/claude-code) that lets AI agents implement a complete **Fonepay Dynamic QR** payment integration from scratch — backend, frontend, secrets, deployment, and all the gotchas.

---

## What this skill does

When you ask Claude Code to "add Fonepay payment" or "integrate Fonepay Dynamic QR", this skill kicks in and guides it to build:

| Part | What gets built |
|---|---|
| Backend (Edge Function) | `generate-fonepay-qr` — HMAC-SHA512 signing + Fonepay API call |
| Backend (Edge Function) | `verify-fonepay-payment` — poll payment status by PRN |
| Frontend | QR modal with real-time WebSocket detection |
| Frontend | 3-layer fallback: WebSocket → polling every 3s → manual button |
| Frontend | 5-minute QR expiry countdown + cleanup |

Default stack: **Supabase Edge Functions + React**. Works with other backends (Lambda, etc.) and frontends (Vue, etc.) too.

---

## Install

### Option 1 — Claude Code skills directory

```bash
mkdir -p ~/.claude/skills/fonepay
curl -o ~/.claude/skills/fonepay/SKILL.md \
  https://raw.githubusercontent.com/prashantphuyal/fonepay-skill/main/SKILL.md
```

### Option 2 — Clone

```bash
git clone https://github.com/prashantphuyal/fonepay-skill.git ~/.claude/skills/fonepay
```

Then restart Claude Code. The skill is auto-discovered from `~/.claude/skills/`.

---

## Usage

Once installed, just tell Claude Code:

```
Add Fonepay Dynamic QR payment to my app
```

```
Integrate Fonepay payment — backend is Supabase, frontend is React
```

```
/fonepay backend:lambda frontend:vue
```

Claude will walk through all 5 steps, write the code, and remind you about every common gotcha.

---

## What's covered in the skill

- Full Supabase Edge Function code (TypeScript/Deno) for both endpoints
- HMAC-SHA512 signature reference for generate + verify
- React QR modal with WebSocket + polling fallback
- Secrets setup (Supabase dashboard and CLI)
- Supabase project setup checklist
- Deployment commands
- Debugging table for every common failure
- Architecture diagram

---

## Key gotchas the skill handles

1. **Secrets not set** → `INVALID USERNAME OR PASSWORD` — most common failure
2. **Fonepay returns `localhost` in WebSocket URL** — auto-fixed to `wss://ws.fonepay.com`
3. **`transactionStatus` double-serialized** — parsed correctly
4. **Mobile users drop WebSocket** — polling fallback is mandatory
5. **Success fires twice** — guarded with `successHandled` ref

---

## Full demo project

See the complete working implementation:
[github.com/prashantphuyal/fonepay-dynamic-qr-integration](https://github.com/prashantphuyal/fonepay-dynamic-qr-integration)

---

## License

MIT
