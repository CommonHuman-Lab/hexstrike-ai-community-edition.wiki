Get the server and MCP client running in minutes for AI-powered penetration testing, recon automation, and bug bounty workflows.

# Scripted Setup (recommended)

```bash
# Clone first
git clone https://github.com/CommonHuman-Lab/hexstrike-ai-community-edition.git
cd hexstrike-ai-community-edition

# Recommended default: install tools + start server
./scripts/install.sh -t -r
```

Optional:

```bash
# Install only core Python env (no external tools)
./scripts/install.sh

# Install tools but do not start server
./scripts/install.sh -t

# Start MCP client only
./scripts/run.sh --mcp --server-url http://127.0.0.1:8888 --profile full

# Start both (server in background, MCP in foreground)
./scripts/run.sh --server --mcp --server-url http://127.0.0.1:8888 --profile full
```

## What the scripts do

- `scripts/install.sh`: Creates `hexstrike-env` and installs Python requirements.
- `scripts/run.sh`: Starts the API server and/or MCP client (`--server`, `--mcp`).


Use `./scripts/install.sh -t` to install external tools.

Use `./scripts/install.sh -t -b` to also install heavy optional Python packages.

Use `./scripts/install.sh -u` to do a `git pull --ff-only` for already-cloned repos (implies `-t`).

Use `./scripts/install.sh -r` to run `./scripts/run.sh --server` automatically after install.