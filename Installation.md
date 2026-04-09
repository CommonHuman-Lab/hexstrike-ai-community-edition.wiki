Get the server and MCP client running in minutes for AI-powered penetration testing, recon automation, and bug bounty workflows.

# Scripted Setup (recommended)

```bash
# Clone first
git clone https://github.com/CommonHuman-Lab/hexstrike-ai-community-edition.git
cd hexstrike-ai-community-edition

# Recommended default: update + install tools + start server
./scripts/install.sh -a

# Equivalent long form
# ./scripts/install.sh -s -t -r
```

If needed, make scripts executable once:

```bash
chmod +x scripts/install.sh scripts/run.sh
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

Use `./scripts/install.sh -y` to force reinstall of Python requirements.

Use `./scripts/install.sh -t -b` to also install heavy optional Python packages.

Use `./scripts/install.sh -u` to do a `git pull --ff-only` for already-cloned repos (implies `-t`).

Use `./scripts/install.sh -r` to run `./scripts/run.sh --server` automatically after install.

# Manual Setup

```bash
# 1) Clone
git clone https://github.com/CommonHuman-Lab/hexstrike-ai-community-edition.git
cd hexstrike-ai-community-edition

# 2) Create and activate venv
python3 -m venv hexstrike-env
source hexstrike-env/bin/activate

# 3) Install dependencies
pip3 install -r requirements.txt

# 4) Start API server + dashboard (http://localhost:8888)
python3 hexstrike_server.py

# 5) In a second terminal, start MCP client
hexstrike-env/bin/python3 hexstrike_mcp.py --server http://localhost:8888 --profile full
```
