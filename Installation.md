Get the server and MCP client running in minutes for AI-powered penetration testing, recon automation, and bug bounty workflows.

# Scripted Setup (recommended)

```bash
# Clone first
git clone https://github.com/CommonHuman-Lab/hexstrike-ai-community-edition.git
cd hexstrike-ai-community-edition

# Start here
./nyxstrike.sh -a

# Start and install external tools
./nyxstrike.sh -a -t

# With AI model (~8.4 GB RAM required)
./nyxstrike.sh -a -t -ai

# With smaller AI model (~2.5 GB RAM, low-spec machines)
./nyxstrike.sh -a -t -ai-small
```

If needed, make scripts executable once:

```bash
chmod +x nyxstrike.sh
```

## Flags (All Options)

| Short | What it does |
|---|---|
| `-a` | Start here — update repo + install tools + start server |
| `-s` | Run `git pull --ff-only` on this repo (skips when local changes exist) |
| `-t` | Install external apt/go/cargo tools and sync `git_tools` repos |
| `-b` | Install heavy optional Python deps from `requirements-big.txt` (implies `-t`) |
| `-u` | Pull latest changes for already-cloned repos in `git_tools` (implies `-t`) |
| `-y` | Force reinstall of Python requirements (ignores dependency stamps) |
| `-p` | Choose Python binary (default: `python3`) |
| `-ai` | Install Ollama + pull 9b model + create nyxstrike-qwen (~8.4 GB RAM) |
| `-ai-small` | Install Ollama + pull 4b model + create nyxstrike-qwen (~2.5 GB RAM) |
| `-h` | Show install script help |

## Run
| Flag | What it does |
|---|---|
| `--server` | Start the NyxStrike API server |
| `--mcp` | Start the MCP client (default when no flags given) |
| `--server --mcp` | Start server in background + MCP client |
| `--server-url` | MCP target server URL (default: `http://127.0.0.1:8888`) |
| `--profile` | MCP profile to use (default: `default`) |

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
