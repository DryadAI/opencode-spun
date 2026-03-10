# opencode-spun

Autonomous loop engine plugin for OpenCode. Replaces the ~/bin/ralph-* shell
scripts with a native OpenCode plugin that runs inside the editor process.

## What This Is

A TypeScript plugin for OpenCode that:
- Drives autonomous multi-iteration coding loops (formerly "Ralph Wiggum Method")
- Exposes a REST API + mini dashboard on port 7331
- Escalates models when stuck, guards NIM spend, sends desktop notifications
- Integrates with dryad-portal (the Dryad web UI) at http://madhatter:3080

## Stack

- Runtime: Bun + TypeScript (strict)
- Framework: Hono (HTTP server, port 7331)
- Validation: Zod
- Plugin API: @opencode-ai/plugin, @opencode-ai/sdk
- Test runner: bun test

## Key Files

```
src/
├── index.ts          ← SpunPlugin default export
├── config.ts         ← reads ~/.config/opencode/spun.config.json
├── state.ts          ← read/write ~/ralph/*/spun-state.json
├── loop.ts           ← session.idle handler (main loop engine)
├── prompt.ts         ← iteration prompt builder
├── escalation.ts     ← model escalation logic
├── nimguard.ts       ← NIM spend guard (max 10 NIM iterations)
├── notify.ts         ← notify-send wrapper, fail-silent
├── server.ts         ← Hono REST API + mini dashboard
└── commands/
    ├── spun-start.ts
    ├── spun-stop.ts
    ├── spun-status.ts
    ├── spun-hint.ts
    ├── spun-model.ts
    ├── spun-rollback.ts
    └── spun-list.ts
test/
├── state.test.ts
├── prompt.test.ts
├── escalation.test.ts
└── nimguard.test.ts
```

## State File: ~/ralph/{project}/spun-state.json

```json
{
  "project": "string",
  "startedAt": "ISO datetime",
  "iteration": 0,
  "maxIterations": 500,
  "model": "qwen-coder-fast",
  "stepTimeout": 120,
  "status": "running|stopping|done|error",
  "lastCommit": null,
  "lastCommitAt": null,
  "stuckCount": 0,
  "stuckThreshold": 5,
  "nimIterations": 0
}
```

## Loop Stop Conditions (checked each session.idle)

1. `status === "stopping"` → write done, notify, exit
2. `iteration >= maxIterations` → write done, notify, exit
3. `nimIterations > 10` → swap to qwen-coder-fast, warn
4. `stuckCount >= stuckThreshold` → escalate model, reset stuckCount
5. Last assistant message contains `<spun:done>` → write done, notify, exit

## Model Escalation Ladder

qwen-coder-fast → qwen-coder-deep → deepseek-reason → stays + inject hint

## REST API (port 7331)

```
GET  /                    → mini HTML dashboard (HTMX, auto-refresh 10s)
GET  /api/loops           → all spun-state.json files as JSON array
GET  /api/loops/:project  → single project state
GET  /api/projects        → ~/ralph/ dirs containing GOAL.md
POST /api/loops           → create state + inject start message
POST /api/loops/:p/stop   → set status: "stopping"
POST /api/loops/:p/hint   → body: {message} → write spun-hint.txt
POST /api/loops/:p/model  → body: {model} → patch spun-state.json
POST /api/loops/:p/rollback → body: {commits} → git revert + reset stuckCount
```

## Config: ~/.config/opencode/spun.config.json

```json
{
  "spunRoot": "~/ralph",
  "uiPort": 7331,
  "uiEnabled": true,
  "defaultModel": "qwen-coder-fast",
  "defaultMaxIterations": 500,
  "defaultStepTimeout": 120,
  "stuckThreshold": 5,
  "nimIterationLimit": 10,
  "notifications": true,
  "models": {
    "fast": "qwen-coder-fast",
    "deep": "qwen-coder-deep",
    "reason": "deepseek-reason",
    "cloud": "nim-deepseek"
  }
}
```

## Host Context (madhatter)

- OpenCode binary: /home/katalyst/.opencode/bin/opencode (v1.2.15)
- OpenCode config: ~/.config/opencode/opencode.json
- OpenCode service: ~/.config/systemd/user/opencode.service (port 4096)
- LiteLLM gateway: http://localhost:4000 (dryad-litellm container)
- Ralph root: ~/ralph/ (each project is ~/ralph/{name}/)
- AI data root: /mnt/ai_engine/ (never write large files elsewhere)
- Bun location: confirm with `which bun` before assuming path

## Available LiteLLM Model Aliases

- `qwen-coder-fast` → ollama/qwen2.5-coder:7b (default, fast)
- `qwen-coder-deep` → ollama/qwen2.5-coder:14b-instruct (slow, complex tasks)
- `deepseek-reason` → ollama/deepseek-r1:14b (reasoning/debugging)
- `embeddings` → ollama/nomic-embed-text (RAG)
- `nim-deepseek` → nvidia/deepseek-v3.2 (NIM cloud fallback — costs money)

## Dryad Design Rules (INVIOLABLE)

- R1: dryad-litellm is the ONLY LiteLLM instance. Never add a second.
- R2: All AI data lives on /mnt/ai_engine/. Nothing large on OS drive.
- R3: 16 GB RAM hard ceiling. Every container needs explicit mem_limit.
- R4: One Redis instance (dryad-redis). Password: in ~/dryad-brain/.env
- R5: Caddy is the only reverse proxy. Nothing else binds 80/443.
- R6: One MCP server per capability.
- R7: pick-nim-model wrapper only for free-coding-models.
- R8: Never generate dnsmasq/K3s/Talos configs until cluster hardware arrives.

## Success Conditions

1. `bun run build` exits 0
2. `bun run lint` exits 0
3. `bun run test` exits 0
4. Plugin loads in OpenCode without errors (`journalctl --user -u opencode`)
5. `curl http://localhost:7331/api/loops` returns valid JSON
6. `/spun-start dryad-build` runs without error in OpenCode chat
7. `/spun-status dryad-build` shows correct state
