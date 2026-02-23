# MCP Flags

## `compact`
Activate Minimal Mode for the MCP client:

- Loads only the two essential gateway tools: classify_task and run_tool.
- Ideal for lightweight deployments, automation pipelines, or resource-constrained systems.
- Streamlined integration—perfect for embedding HexStrike into other platforms or CI/CD workflows.

### Example usage
`hexstrike-env/bin/python3 hexstrike_mcp.py --server http://localhost:8888 --compact`

---

## `profile`
Customize your toolset by loading only the categories you need:

- Select one or more profiles for targeted workflows (e.g., web, network, CTF).
- Speeds up scans and reduces resource usage.
- Available profiles:
core_network, web_app, monitoring, vuln_intel, [visual](vscode-file://vscode-app/usr/share/code/resources/app/out/vs/code/electron-browser/workbench/workbench.html), ai_agents, wordlist, bot, database, cloud_container, file_payload, python_env, additional_security, binary, ctf
- Use `--profile full` for the complete arsenal, or `--profile default` for the recommended set.

See [Profile Flags](https://github.com/CommonHuman-Lab/hexstrike-ai-community-edition/wiki/Profile-Flags) for more options.

### Example usage
`hexstrike-env/bin/python3 hexstrike_mcp.py --server http://localhost:8888 --profile web_fuzz recon net_scan`
