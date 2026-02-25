# MCP Flags

## `compact`
Activate Minimal Mode for the MCP client:

- Loads only the two essential gateway tools: classify_task and run_tool.
- Ideal for lightweight deployments, automation pipelines, or resource-constrained systems.
- Streamlined integration—perfect for embedding HexStrike into other platforms or CI/CD workflows.

**Example usage**
```
hexstrike-env/bin/python3 hexstrike_mcp.py --compact
```

**Example usage**
```{
  "servers": {
    "hexstrike": {
      "type": "stdio",
      "command": "/path/to/hexstrike-ai-community-edition/hexstrike-env/bin/python3",
      "args": [
        "/path/to/hexstrike-ai-community-edition/hexstrike_mcp.py",
        "--server",
        "http://127.0.0.1:8888",
        "--compact"
      ]
    }
  },
  "inputs": []
} 
```


---

## `profile`
Customize your toolset by loading only the categories you need:

- Select one or more profiles for targeted workflows (e.g., web, network, CTF).
- Speeds up scans and reduces resource usage.
- Use `--profile full` for the complete arsenal.
- Uses default for the recommended set, if none specified.

See [Profile Flags](https://github.com/CommonHuman-Lab/hexstrike-ai-community-edition/wiki/Profile-Flags) for more options.

**Example usage**
```
hexstrike-env/bin/python3 hexstrike_mcp.py --profile web_fuzz recon net_scan
```

**Full arsenal**
```{
  "servers": {
    "hexstrike": {
      "type": "stdio",
      "command": "/path/to/hexstrike-ai-community-edition/hexstrike-env/bin/python3",
      "args": [
        "/path/to/hexstrike-ai-community-edition/hexstrike_mcp.py",
        "--server",
        "http://127.0.0.1:8888",
        "--profile",
        "full"
      ]
    }
  },
  "inputs": []
} 
```

# Server flags

## Debug Mode (`--debug`)

> Enables debugmode for the server.
