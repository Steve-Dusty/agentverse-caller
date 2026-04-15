---
name: fetch-agents
description: Call Fetch.ai Agentverse agents by address. Search the Agentverse marketplace, browse a curated catalog of top agents (Tavily Search, ASI1-Mini, DALL-E 3, Technical Analysis, Asset Signal, Translator, Statistics, Github), and send ChatMessages to any agent. Use when working with Fetch.ai, Agentverse, uAgents, decentralized AI agents, or when the user wants to discover or message an agent on the Fetch.ai network.
---

# Fetch Agents

Search, discover, and call Fetch.ai Agentverse agents.

## Catalog

```bash
python3 {baseDir}/scripts/catalog.py
```

Returns JSON array of 8 curated top agents with name, address, description, and example usage.

## Search

```bash
python3 {baseDir}/scripts/search.py "query"
python3 {baseDir}/scripts/search.py "stock analysis" -n 5
```

Searches the live Agentverse marketplace. Returns JSON. `-n` controls result count (default: 10).

## Call an Agent

```bash
python3 {baseDir}/scripts/call.py stats "10, 20, 30, 40, 50"
python3 {baseDir}/scripts/call.py translate "Hello world to Japanese"
python3 {baseDir}/scripts/call.py stocks "AAPL"
python3 {baseDir}/scripts/call.py "Weather Agent" "forecast for NYC"
python3 {baseDir}/scripts/call.py agent1qdhaqxdvjhtchfmra6ycwjt7p3dj7ucq2ccnx2ppk4pa5mde4kc0ghep43j "explain quantum computing"
```

Accepts three formats:
- **Shortcut key**: `stats`, `search`, `asi`, `image`, `stocks`, `signals`, `translate`, `github`
- **Agent name**: any name (e.g. `"Weather Agent"`) — auto-searches Agentverse and uses top match
- **Full address**: `agent1q...`

Options: `--timeout <seconds>` (default: 90), `--seed <seed>` (custom agent identity).

Logs go to stderr, response to stdout.

**First run:** visit the Agent Inspector URL from logs, click **Connect > Mailbox** to enable response delivery. One-time setup. See [references/mailbox-setup.md](references/mailbox-setup.md).

Requires `pip install uagents uagents-core`.

## Agent Catalog

| Shortcut | Agent | Use For |
|----------|-------|---------|
| `stats` | Average Agent (92k interactions) | Mean, median, mode, variance, std dev |
| `signals` | Asset Signal (74k) | BUY/SELL/WAIT trading signals |
| `stocks` | Technical Analysis (66k) | Stock SMA/EMA/WMA indicators |
| `image` | DALL-E 3 Generator (60k) | Image generation from text |
| `asi` | ASI1-Mini (55k) | General-purpose AI chat |
| `translate` | OpenAI Translator (50k) | Text translation, auto language detection |
| `github` | Github Organisation (47k) | GitHub org metadata (repos, followers) |
| `search` | Tavily Search (46k) | Web search with ranked results |
