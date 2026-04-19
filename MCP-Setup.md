NyxStrike exposes all 185+ tools as MCP functions. Any MCP-compatible AI client can connect to a running NyxStrike server and orchestrate full security assessments through natural language.

## Prerequisites

1. NyxStrike server running (`./nyxstrike.sh -a` or `python3 nyxstrike_server.py`)
2. Verify it's up: `curl http://localhost:8888/health`

---

## Universal MCP Command

Works with any client that accepts a stdio MCP server:

```bash
/path/to/nyxstrike/nyxstrike-env/bin/python3 \
  /path/to/nyxstrike/nyxstrike_mcp.py \
  --server http://127.0.0.1:8888 \
  --profile full
```

### Profile modes

| Flag | Description |
|---|---|
| `--profile full` | All 185+ tools (default for most use cases) |
| `--profile compact` | Lightweight subset, better for smaller/local LLMs |
| `--profile recon` | Recon and OSINT tools only |

---

## OpenCode

Add to your `~/.config/opencode/config.json` (or project-level `.opencode.json`):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "nyxstrike": {
      "type": "local",
      "command": [
        "/path/to/nyxstrike/nyxstrike-env/bin/python3",
        "/path/to/nyxstrike/nyxstrike_mcp.py",
        "--server",
        "http://127.0.0.1:8888",
        "--profile",
        "full"
      ],
      "enabled": true
    }
  }
}
```

---

## Claude Desktop / Cursor

Edit `~/.config/Claude/claude_desktop_config.json` (Claude Desktop) or the equivalent Cursor MCP config:

```json
{
  "mcpServers": {
    "nyxstrike": {
      "command": "/path/to/nyxstrike/nyxstrike-env/bin/python3",
      "args": [
        "/path/to/nyxstrike/nyxstrike_mcp.py",
        "--server",
        "http://localhost:8888",
        "--profile",
        "full"
      ],
      "description": "NyxStrike — AI penetration testing platform",
      "timeout": 300,
      "disabled": false
    }
  }
}
```

---

## VS Code Copilot

Add to `.vscode/settings.json` in your workspace, or to your user settings:

```json
{
  "github.copilot.chat.mcp.servers": {
    "nyxstrike": {
      "type": "stdio",
      "command": "/path/to/nyxstrike/nyxstrike-env/bin/python3",
      "args": [
        "/path/to/nyxstrike/nyxstrike_mcp.py",
        "--server",
        "http://localhost:8888",
        "--profile",
        "full"
      ]
    }
  }
}
```

---

## Roo Code / other clients

Use the universal stdio command. Point `command` at `nyxstrike-env/bin/python3` and pass `nyxstrike_mcp.py` with `--server` and `--profile` as args. Any client that supports MCP over stdio will work.

---

## Security Configuration

By default the server binds to `127.0.0.1` (localhost only). For any non-localhost deployment, enable bearer auth:

```bash
export NYXSTRIKE_API_TOKEN=your-secret-token

# Optionally expose to the network (not recommended without a token)
export NYXSTRIKE_HOST=0.0.0.0

python3 nyxstrike_server.py
```

Pass the token to the MCP client with `--auth-token`:

```bash
/path/to/nyxstrike-env/bin/python3 nyxstrike_mcp.py \
  --server http://your-host:8888 \
  --profile full \
  --auth-token your-secret-token
```

> Full security reference: [Wiki — Security Configuration](https://github.com/CommonHuman-Lab/hexstrike-ai-community-edition/wiki/Security-Configuration)
