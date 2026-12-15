Split the Alibaba Token Plan key and add an `Alibaba free` row. The Alibaba Token Plan is now written as `plans.alibaba-token-plan` (label `Alibaba Token Plan`); the legacy key `plans.alibaba` (label `Alibaba`) still works, and when both exist only `alibaba-token-plan` shows. `plans.alibaba-free` is model-keyed: each child is a model id with its own `utilization` and `reset` (expiry date). It renders as one row after the kind-column rows: the padded label, then one cell per model in file order, `<short id> <pct>% <DD.MM>`, joined by ` · `, with the pct coloured green/yellow/red and no pace or ETA. A status-only `alibaba-free` plan still gets a row like other status-only plans. Same rules in the status-line script and the plugin.
A model id that contains `alibaba-payg` or `alibaba-free` maps to the `alibaba-free` plan (checked before `alibaba`), so the selected free model bolds the `Alibaba free` row. A 100%-used free cell stays red after its expiry date: an expired free bucket is gone, not renewed. The short id is cut to 12 characters, so size suffixes stay (`qwen3.8-2.4t-a95b` → `q3.82.4ta95b`).

---

## Install

### A. Plugin: band above the prompt

Needs Claude Code 2.1.311 or later (plugin mods). At the prompt of a Claude Code session:

```
/plugin install statusline-pace --marketplace vespexx/claude-code-statusline-pace
```

Answer `y`, pick a scope (user — for yourself). If your Claude Code does not know `--marketplace`:

```
claude plugin marketplace add vespexx/claude-code-statusline-pace && claude plugin install statusline-pace@statusline-pace
```

**Open a new Claude Code session** after installing: a running session does not pick up the plugin.

### B. Status line: below the prompt

Download the script:

```
curl -fsSL https://raw.githubusercontent.com/vespexx/claude-code-statusline-pace/v0.4.4/statusline.py -o ~/.claude/statusline-pace.py
chmod +x ~/.claude/statusline-pace.py
```

Then add the `statusLine` key to `~/.claude/settings.json` and restart. `statusLine` replaces the status line you have now.

For the Fable row use the env var `PACE_OAUTH=1` in the command:

```json
"command": "PACE_OAUTH=1 python3 ~/.claude/statusline-pace.py"
```

Full options and the windows file for other plans (Go, Go Free, z.ai, Alibaba Token Plan, Alibaba free, OpenRouter, Gemini): [README](https://github.com/vespexx/claude-code-statusline-pace#readme).
