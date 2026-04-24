# NyxStrike Plugin System

> Extend NyxStrike without touching core code. Drop a folder into the right
> type directory, register it in `plugins.yaml`, and restart the server.

---

## Overview

The NyxStrike plugin system lets contributors and operators add new security
tools and capabilities without modifying the core server. Each plugin is a
self-contained folder that registers:

- A **Flask API endpoint** — consumed by the NyxStrike REST API and dashboard.
- A **FastMCP tool** — exposed directly to AI agents via the MCP protocol.

The server reads `plugins/plugins.yaml` at startup, loads every enabled plugin,
and skips any that fail — so bad plugins never prevent the server from starting.

---

## Directory Layout

```
plugins/
├── plugins.yaml              ← root manifest (edit this to register plugins)
├── tools/                    ← tool plugin type
│   └── example_net_ping/     ← one folder per plugin; copy this as a template
│       ├── plugin.yaml       ← metadata, check, params
│       ├── server_api.py     ← Flask Blueprint
│       └── mcp_tool.py       ← FastMCP registration
└── README.md
```

---

## Plugin Types

| Type | Description | Status |
|------|-------------|--------|
| `tools` | Adds a Flask API endpoint **and** a FastMCP tool that AI agents can call | Available |
| `workflows` | Multi-step automated workflows | Planned |
| `agents` | Autonomous agent definitions | Planned |
| `reports` | Custom report generators | Planned |

---

## Quick Start — Creating a Tool Plugin

1. **Copy the reference plugin:**
   ```bash
   cp -r plugins/tools/example_net_ping plugins/tools/my_tool
   ```

2. **Edit the three files** inside `plugins/tools/my_tool/`:
   - `plugin.yaml` — set name, endpoint, mcp_tool_name, check, params
   - `server_api.py` — implement your Flask Blueprint logic
   - `mcp_tool.py` — implement the `register(mcp, api_client, logger)` function

3. **Register in `plugins/plugins.yaml`:**
   ```yaml
   tools:
     - name: my_tool
       enabled: true
   ```

4. **Restart the server:**
   ```bash
   ./nyxstrike.sh -a
   ```

The new endpoint and MCP tool are live immediately.

---

## plugins.yaml — Root Manifest

`plugins/plugins.yaml` is the single file that controls which plugins load.

```yaml
tools:
  - name: example_net_ping   # folder name under plugins/tools/
    enabled: false           # set to true to activate

  - name: my_tool
    enabled: true
```

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `name` | yes | — | Folder name inside the type directory |
| `enabled` | no | `true` | Set `false` to disable without deleting the folder |

---

## plugin.yaml — Plugin Metadata

Each plugin folder contains a `plugin.yaml` that describes the plugin and
declares its API contract.

### Top-level Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | yes | Display name and registry key |
| `version` | yes | Semver string, e.g. `"1.0.0"` |
| `description` | yes | One-line description shown in the dashboard |
| `author` | yes | Author name or handle |
| `category` | yes | Dashboard category |
| `tags` | no | List of freeform tags for filtering |
| `endpoint` | yes | Flask route, e.g. `/api/plugins/my_tool` |
| `mcp_tool_name` | yes | Python identifier exposed to AI agents, e.g. `nyxstrike_my_tool` |
| `effectiveness` | no | Float `0.0–1.0` used by the Intelligent Decision Engine |
| `check` | yes | How to verify the underlying tool is installed (see below) |
| `params` | yes | Required request parameters |
| `optional` | no | Optional request parameters with defaults |

### check Block

The `check` block tells NyxStrike how to verify that the underlying binary or
package is present. If omitted set to `type: builtin`, the plugin is always
reported as available (appropriate for pure-Python plugins with no external
dependencies).

**Supported check types:**

| Type | Probe Method | When to Use |
|------|-------------|-------------|
| `builtin` | Always passes — no probe | Pure-Python plugins, no binary needed |
| `which` | `which <binary>` | Tools on `$PATH` |
| `dpkg` | `dpkg -s <package>` | Debian/Ubuntu apt packages |
| `pip` | `pip list` contains package | Python packages |
| `gem` | `gem list` contains package | Ruby gems |
| `cargo` | `cargo install --list` contains package | Rust crates |

**check block fields:**

| Field | Required | Description |
|-------|----------|-------------|
| `type` | yes | One of `builtin`, `which`, `dpkg`, `pip`, `gem`, `cargo` |
| `binary` | no | Binary or package name to probe. Omit if it matches `mcp_tool_name` |
| `install` | no | Human-readable hint shown in the dashboard when the tool is missing |

**Examples:**

```yaml
# Binary on $PATH
check:
  type: which
  binary: nmap
  install: "apt install nmap"

# Debian package
check:
  type: dpkg
  binary: hashcat-utils
  install: "apt install hashcat-utils"

# Python package
check:
  type: pip
  binary: pwntools
  install: "pip install pwntools"

# Ruby gem
check:
  type: gem
  binary: zsteg
  install: "gem install zsteg"

# Rust crate
check:
  type: cargo
  binary: x8
  install: "cargo install x8"

# Pure-Python — no external binary
check:
  type: builtin
```

### params and optional Blocks

```yaml
params:
  target:
    required: true
    description: "Hostname or IP address to ping"

optional:
  count:
    default: 4
    description: "Number of ICMP packets to send"
  timeout:
    default: 10
    description: "Timeout in seconds per ping packet"
```

- `params` — required request parameters; the server returns a `400` if any
  are missing.
- `optional` — optional parameters; each entry must include a `default` value.

---

## server_api.py — Flask Blueprint

`server_api.py` implements the server-side logic for the plugin.

**Contract:**

- Must expose a module-level `blueprint` — a `flask.Blueprint` instance.
- The plugin loader registers the blueprint with the Flask app automatically.
- Use `server_core.command_executor.execute_command` to run external binaries.
- Return JSON via `flask.jsonify`; always include a `"success"` boolean key.

**Minimal structure:**

```python
from flask import Blueprint, request, jsonify
from server_core.command_executor import execute_command

blueprint = Blueprint("plugin_my_tool", __name__)

@blueprint.route("/api/plugins/my_tool", methods=["POST"])
def my_tool():
    data = request.get_json(force=True) or {}
    target = (data.get("target") or "").strip()
    if not target:
        return jsonify({"error": "Missing required parameter: target", "success": False}), 400

    result = execute_command(f"mytool {target}", use_cache=False, timeout=30)
    return jsonify({
        "success": result.get("success", False),
        "output": result.get("stdout") or result.get("stderr") or "",
    })
```

---

## mcp_tool.py — MCP Tool Registration

`mcp_tool.py` exposes the plugin to AI agents through FastMCP.

**Contract:**

- Must expose a module-level `register(mcp, api_client, logger)` function.
- The plugin MCP loader calls it automatically during server setup.
- Call the Flask endpoint through `api_client.safe_post(path, payload)`.
- Use `asyncio.get_running_loop().run_in_executor` to keep the async loop
  unblocked during blocking HTTP calls.

**Minimal structure:**

```python
import asyncio
from typing import Dict, Any

def register(mcp, api_client, logger):

    @mcp.tool()
    async def nyxstrike_my_tool(
        target: str,
        count: int = 4,
    ) -> Dict[str, Any]:
        """
        One-line description of what this tool does.

        Args:
            target: Hostname or IP address to target
            count:  Number of iterations (default 4)

        Returns:
            Tool results as a dictionary
        """
        try:
            loop = asyncio.get_running_loop()
            response = await loop.run_in_executor(
                None,
                lambda: api_client.safe_post(
                    "api/plugins/my_tool",
                    {"target": target, "count": count},
                ),
            )
            return response
        except Exception as e:
            logger.error("nyxstrike_my_tool failed: %s", e)
            return {"error": str(e), "success": False}
```

---

## Reference Example: example_net_ping

`plugins/tools/example_net_ping/` is the canonical reference plugin. Copy it
as a starting point for any new tool plugin.

It pings a host using the system `ping` binary, parses the output, and returns
structured latency and packet-loss statistics.

### plugin.yaml (example)

```yaml
name: example_net_ping
version: "1.0.0"
description: "ICMP ping a host and return latency, packet loss, and round-trip stats."
author: "community"
category: net_scan
tags:
  - network
  - recon
  - ping
endpoint: /api/plugins/net_ping
mcp_tool_name: nyxstrike_net_ping
effectiveness: 0.55

check:
  type: which
  binary: ping
  install: "pre-installed on most systems; on Debian: apt install iputils-ping"

params:
  target:
    required: true
    description: "Hostname or IP address to ping"
optional:
  count:
    default: 4
    description: "Number of ICMP packets to send"
  timeout:
    default: 10
    description: "Timeout in seconds per ping packet"
```

### server_api.py (example)

The Blueprint route at `POST /api/plugins/net_ping` accepts:

```json
{
  "target":  "192.168.1.1",
  "count":   4,
  "timeout": 10
}
```

And returns:

```json
{
  "success":      true,
  "output":       "<raw ping output>",
  "packets_sent": 4,
  "packets_recv": 4,
  "packet_loss":  "0%",
  "rtt_min":      "0.123 ms",
  "rtt_avg":      "0.456 ms",
  "rtt_max":      "0.789 ms"
}
```

Key implementation details:
- `count` is clamped to `1–20`.
- `timeout` is clamped to `1–60` seconds.
- RTT and packet-loss stats are parsed from `ping` stdout with regex.
- `execute_command` is called with `use_cache=False` to ensure fresh results.

### mcp_tool.py (example)

Registers `nyxstrike_net_ping` as a FastMCP tool with three parameters:
`target` (required), `count` (default 4), `timeout` (default 10).

---

## Error Handling & Load Failures

Any plugin that fails to load is **skipped with a warning** logged to the
server console. The server always starts cleanly regardless of plugin errors.

Common causes of load failure:

| Cause | What to Check |
|-------|---------------|
| Invalid YAML | Validate `plugin.yaml` and `plugins.yaml` syntax |
| Missing `blueprint` | Ensure `server_api.py` defines a module-level `blueprint` |
| Missing `register` | Ensure `mcp_tool.py` defines a module-level `register(mcp, api_client, logger)` |
| Import error | Check that all imports in `server_api.py` / `mcp_tool.py` are available |
| Duplicate endpoint | Ensure no two plugins share the same `endpoint` value |
| Missing `check` block | Every plugin must have a `check` block (or explicitly `type: builtin`) |

---

## Available Categories

Use one of the existing category keys to slot your plugin into an existing
dashboard row, or introduce a new key to create a dedicated row.

| Key | Description |
|-----|-------------|
| `essential` | Core utilities |
| `network_recon` | Network reconnaissance |
| `web_recon` | Web content discovery |
| `web_vuln` | Web vulnerability scanning |
| `brute_force` | Credential brute-forcing |
| `binary` | Binary analysis and reverse engineering |
| `forensics` | Digital forensics |
| `cloud` | Cloud and container security |
| `osint` | Open-source intelligence |
| `exploitation` | Exploitation frameworks |
| `api` | API security testing |
| `wifi_pentest` | Wi-Fi penetration testing |
| `database` | Database security |
| `active_directory` | Active Directory enumeration |
| `fingerprint` | Technology fingerprinting |
| `intelligence` | AI / Intelligent Decision Engine |
| `ai_assist` | AI-assisted tooling |
| `data_processing` | Data transformation utilities |
| `ops` | Operational / infrastructure tooling |

---

## Future Plugin Types

The following plugin types are planned and will each have their own
subdirectory under `plugins/` and their own section in `plugins.yaml`:

- **workflows** — multi-step automated security workflows
- **agents** — autonomous agent definitions
- **reports** — custom report generators and formatters
