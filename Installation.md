Get the server and MCP client running in minutes for AI-powered penetration testing, recon automation, and bug bounty workflows.

# Scripted Setup (recommended)

```bash
# Clone first
git clone https://github.com/CommonHuman-Lab/hexstrike-ai-community-edition.git
cd hexstrike-ai-community-edition

# Base install: update repo + install tools + start server
./scripts/install.sh -a

# With local AI model (~8.4 GB RAM required)
./scripts/install.sh -a -ai

# With smaller local AI model (~2.5 GB RAM, low-spec machines)
./scripts/install.sh -a -ai-small
```

If needed, make scripts executable once:

```bash
chmod +x scripts/install.sh scripts/run.sh
```

## Flags (All Options)

| Short | Long | What it does |
|---|---|---|
| `-a` | `--all` | Shortcut for `-s -t -r` |
| `-t` | `--install-tools` | Install external apt/go/cargo tools and sync `git_tools` repos |
| `-b` | `--install-big-packages` | Install heavy optional Python deps from `requirements-big.txt` (implies `-t`) |
| `-u` | `--update-git-tools` | Pull latest changes for already-cloned repos in `git_tools` (implies `-t`) |
| `-y` | `--update-python-packages` | Force reinstall of Python requirements (ignores dependency stamps) |
| `-p` | `--python <bin>` | Choose Python binary (default: `python3`) |
| `-s` | `--update-self` | Run `git pull --ff-only` on this repo (skips when local changes exist) |
| `-r` | `--run` | Start server after install (`./scripts/run.sh --server`) |
| `-ai` | `-ai` | Install Ollama + pull 9b model + create nyxstrike-qwen (~8.4 GB RAM) |
| `-ai-small` | `-ai-small` | Install Ollama + pull 4b model + create nyxstrike-qwen (~2.5 GB RAM) |
| `-h` | `--help` | Show install script help |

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
