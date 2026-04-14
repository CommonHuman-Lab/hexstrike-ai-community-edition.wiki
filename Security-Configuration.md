# Security Configuration

## Default Binding

By default, NyxStrike binds to `127.0.0.1` (localhost only). The API is not accessible from the network unless explicitly configured.

---

## API Token Authentication

Set `NYXSTRIKE_API_TOKEN` to require Bearer token authentication on every endpoint:

```bash
export NYXSTRIKE_API_TOKEN=your-secret-token
python3 nyxstrike_server.py
```

All requests must then include the header:

```
Authorization: Bearer your-secret-token
```

The MCP client accepts the token via `--auth-token`:

```bash
nyxstrike-env/bin/python3 nyxstrike_mcp.py \
  --server http://127.0.0.1:8888 \
  --auth-token your-secret-token \
  --profile full
```

---

## Network Binding

To expose the server on the local network (e.g. for a shared test VM):

```bash
export NYXSTRIKE_HOST=0.0.0.0
export NYXSTRIKE_API_TOKEN=your-secret-token   # always set a token when binding externally
export NYXSTRIKE_PORT=8888
python3 nyxstrike_server.py
```

> Never expose NyxStrike to an untrusted network without a token. The server executes real security tools with the privileges of the process owner.

---

## SSL / TLS

NyxStrike does not terminate TLS itself. To use HTTPS, place it behind a reverse proxy (nginx, Caddy, etc.) that handles TLS.

If your proxy uses a self-signed certificate, pass `--disable-ssl-verify` to the MCP client:

```bash
nyxstrike-env/bin/python3 nyxstrike_mcp.py \
  --server https://your-proxy-host:8888 \
  --disable-ssl-verify \
  --profile full
```

---

## Permissions and Privilege

Some tools require elevated privileges for specific scan modes:

| Tool | Why |
|---|---|
| nmap (`-sS`, `-sU`, OS detection) | Raw socket access |
| masscan | Raw socket access |
| airmon-ng / airodump-ng | Wireless monitor mode |
| aireplay-ng | Packet injection |
| arp-scan | Raw ARP frames |
| responder | Binding to privileged ports and raw sockets |

Recommendations:
- Run on a dedicated security testing VM, not your primary machine.
- Use least-privilege where possible — many tools work without root for basic modes.
- Never run with `sudo` against systems you do not own or have written authorization to test.

---

## Persistent Data

All server-side data is stored in `.nyxstrike_data/` (configurable via `NYXSTRIKE_DATA_DIR`):

| File / Dir | Contents |
|---|---|
| `nyxstrike.db` | SQLite database: run history, tool stats, sessions |
| `config_local.json` | Local config overrides (takes precedence over `config.py`) |

To reset all history and data:

```bash
rm -rf .nyxstrike_data/
```