# VPN BitTorrent Scripts

Bash and Python tooling to run qBittorrent behind an OpenVPN tunnel on a
Raspberry Pi, with a UFW kill switch and a monitor that shuts torrenting down
the moment the tunnel stops carrying traffic.

There are two front ends over the same machinery:

- **CLI** — `startvpn.sh` brings up the tunnel and hands off to `checkip.sh`
- **Web** — `start_web.sh` serves a dashboard at `http://<pi-ip>:5000`

## How it protects you

- **UFW kill switch** — outgoing traffic defaults to `deny`; only the tunnel,
  the VPN server's endpoint, your LAN, and DNS (port 53 to any host on
  `eth0`/`wlan0`) are allowed out. Applied *before* OpenVPN starts and left up
  when the monitor trips, so a drop is a blackout rather than a leak. A start
  that fails is reset to the base firewall on purpose, with nothing running.
- **DNS leak prevention** — `/etc/resolv.conf` is replaced with Cloudflare
  resolvers and locked with `chattr +i` (web path).
- **IPv6 leak prevention** — IPv6 is disabled at the kernel level before
  OpenVPN starts, and `ufw_base.sh` forces `IPV6=yes` in `/etc/default/ufw` so
  the firewall rules cover IPv6 too.
- **Interface binding** — qBittorrent is bound to `tun0` by name *and* by live
  IP, so it cannot fall back to the physical NIC.
- **Verified start** — torrenting only begins once the tunnel exists, carries
  the default route, and exits on an IP that is not your home IP.

### Failure behaviour: fail-stop, not auto-reconnect

Neither monitor reconnects on its own. On VPN process death, `tun0` going away,
the default route leaving the tunnel, a new global IPv6 address, an exit IP
matching your home IP, or three consecutive failed IP lookups, the monitor
**stops qBittorrent and exits with the kill switch still active**. The web
monitor also stops OpenVPN, and additionally trips on three fast checks in a
row whose command did not answer, a kill switch confirmed off, or three
kill-switch checks in a row that UFW did not answer. You are offline until you
intervene — deliberately, because a silent reconnect loop is exactly when
leaks happen.

One exception: when the trigger is the kill switch **confirmed off**, UFW is
already open and the monitor does not turn it back on — it kills qBittorrent
at once and stops OpenVPN. Re-apply the kill switch (Start VPN does) before
torrenting again. See `TODO.md`.

The web UI has a **Force Reconnect** button for a manual retry. There is no
`MAX_RECONNECT_ATTEMPTS` setting; retries at *startup* are governed by
`MAX_STARTUP_ATTEMPTS`.

## Quick start

```bash
git clone https://github.com/StewartRogers/VPN.git
cd VPN
chmod +x *.sh
./setup_venv.sh     # once — Python dependencies into ./.venv
./startvpn.sh
```

Follow the prompts to install the system packages and select or download a
`.ovpn` config. See [INSTALL.md](INSTALL.md) for the full walkthrough.

### CLI usage

```bash
./startvpn.sh                    # interactive: config, kill switch, VPN, monitor
./stopvpn.sh                     # stop everything, restore base state
./stopvpn.sh --shutdown-only     # non-interactive: tear down, no prompts
```

Non-interactive:

```bash
./startvpn.sh --non-interactive --ovpn-url https://example.com/config.ovpn
```

Flags: `--non-interactive`, `--ovpn-url URL`, `--no-killswitch`, `--help`.
`--no-killswitch` starts the VPN but **not** the monitor — `checkip.sh` refuses
to run without an active kill switch.

### Checking state by hand

```bash
sudo ufw status verbose        # kill switch: look for "deny (outgoing)"
ip route get 8.8.8.8           # should say "dev tun0"
curl -s https://api.ipify.org  # should NOT be your home IP
pgrep -x openvpn && pgrep -x qbittorrent-nox
```

## Web app

```bash
./setup_venv.sh            # once — creates ./.venv from webapp/requirements.txt
./start_web.sh
# open http://<pi-ip>:5000
```

`start_web.sh` reads `webapp/.env` and `vpn_config.conf`, then honours these
environment variables:

| Variable | Default | Purpose |
| --- | --- | --- |
| `VPN_API_TOKEN` | generated | Bearer token required on every API call. Auto-created on first run |
| `BIND_HOST` | `0.0.0.0` | Interface to bind; set to your LAN IP to narrow exposure |
| `PORT` | `5000` | Listen port |
| `HOME_IP` | unset | Pre-configure the monitor's home IP at startup |
| `ACCESS_LOG` | off | Set to `1` to log every HTTP request |

### API token

`start_web.sh` generates a 32-byte token on its first run, prints it, and saves
it to `webapp/.env` (mode 600, gitignored). Later runs reuse that one, so the
token you paste into the dashboard's **Token** dialog keeps working across
restarts — it is stored in the browser's `localStorage`.

```bash
./start_web.sh              # first run prints the new token
./start_web.sh --new-token  # rotate; every browser must re-enter the new one
cat webapp/.env             # look up the current token
```

Setting `VPN_API_TOKEN` in the environment overrides the stored one for that run
only and is never written to disk:

```bash
VPN_API_TOKEN=<token> ./start_web.sh
```

### Workflow

Each step is a separate, deliberate click. Starting the VPN does **not** start
anything else.

First, the **Configuration** panel needs your home IP; every step is refused
until it is saved. On page load the dashboard detects and saves it for you,
except when OpenVPN is already running (detection would return the VPN's IP) —
then enter your ISP IP by hand and click **Save & Apply**.

1. **Step 1 — VPN Config** — download a `.ovpn` by URL, or upload one
2. **Step 2 — VPN** — apply the kill switch and bring up the tunnel
3. **Step 3 — Monitor** — start the leak monitor
4. **Step 4 — qBittorrent** — start the client

The Step 4 button is disabled until the monitor is running and the tunnel is
verified, and `POST /api/qbt/start` enforces the same conditions server-side —
so a stale tab or a stray `curl` cannot start torrents early. Live OpenVPN logs
stream into the dashboard. **Stop All** tears down in reverse order —
qBittorrent, monitor, OpenVPN, then the kill switch — and each process is
confirmed stopped before the next step; if qBittorrent will not die, the kill
switch stays up rather than opening the ISP link under a live client.

`/organizer` is a separate tab for renaming and moving downloaded video files,
and then deleting the source folders they came from — whole folders, with no
confirmation prompt. See "File organizer" in `CLAUDE.md`.

Stop the web app with `bash stop_web.sh`: torrents → OpenVPN → app → DNS/IPv6
→ UFW last. Unlike `stopvpn.sh`, it also restores DNS and IPv6, which only the
web path changes.

## Files

| File | Purpose |
| --- | --- |
| `startvpn.sh` | Interactive/automated startup; hands off to `checkip.sh` |
| `checkip.sh` | Shell monitor — fast process/interface checks + periodic IP checks |
| `stopvpn.sh` | Ordered teardown and system restore |
| `vpn_active.py` | One-shot leak check used by `checkip.sh` |
| `qbt_config.py` | Applies the tun0 bind, save path and download limit to qBittorrent's config (both paths) |
| `ufw_base.sh` | Base UFW state; `UFW_OUT_POLICY` selects the outgoing default |
| `ufw_killswitch.sh` | Kill switch — runs `ufw_base.sh` with `UFW_OUT_POLICY=deny`, then allows the VPN server, the tunnel, DNS and the LAN |
| `remove_killswitch.sh` | Emergency recovery if the kill switch locks you out |
| `start_web.sh` / `stop_web.sh` | Web app lifecycle |
| `webapp/` | Flask dashboard (`app.py`, `monitor.py`, `organizer.py`, `torrent_cleanup.py`) |
| `organize.py` | CLI file organizer, offered by `stopvpn.sh` |
| `setup_venv.sh` | Creates `./.venv` from `webapp/requirements.txt` |
| `py_env.sh` | Sourced by the shell scripts to pick the Python interpreter |
| `vpn_config.conf.example` | Template for optional settings — copy to `vpn_config.conf` (gitignored) or `~/.vpn_config.conf` to use |

The firewall is **UFW exclusively** — `ufw_base.sh` and `ufw_killswitch.sh`
apply it, and `remove_killswitch.sh --disable` (or its fallback) can switch UFW
off. There are no `iptables` calls in this project.

## Configuration

Copy `vpn_config.conf.example` to `vpn_config.conf` (or `~/.vpn_config.conf`)
and edit the values you want to change; `vpn_config.conf` is gitignored so
local edits never show up as diffs. `~/.vpn_config.conf` takes precedence over
`./vpn_config.conf`. Every key below is read by something, with the limits
noted; anything else in the file is inert.

```bash
FAST_CHECK_INTERVAL=2        # CLI monitor: seconds between process/interface/route checks
IP_CHECK_INTERVAL=10         # CLI monitor: seconds between external-IP leak checks
MAX_STARTUP_ATTEMPTS=3       # connection attempts before giving up (both paths)
MAX_SESSIONS=20              # session logs kept in LOG_DIR

# Read by startvpn.sh only. Leave these at their defaults: ufw_killswitch.sh
# and the web app always use /etc/openvpn/client/ and /var/log/openvpn.log, so
# changing them splits the CLI from its own kill switch (see TODO.md).
VPN_CLIENT_HOME="/etc/openvpn/client/"
VPN_LOG_FILE="/var/log/openvpn.log"
PID_DIR="/tmp/vpn_pids"
LOG_DIR="$SCRIPT_DIR/vpn_logs"
BACKUP_DIR="$HOME/.vpn_backups"  # only created by stopvpn.sh; the DNS backup
                                 # always lives in ~/.vpn_backups

QBT_SAVE_PATH="/mnt/hdddisk/"   # blank = qBittorrent's own default
QBT_MAX_ACTIVE_DOWNLOADS=5      # torrents downloading at once; unset = leave
                                # qBittorrent's own queue settings alone
QBT_AUTO_REMOVE=false           # web app: remove finished torrents from
                                # qBittorrent (files always kept; seeding
                                # stops at the next check)
QBT_AUTO_REMOVE_INTERVAL=30     # seconds between checks, minimum 5

# Web app: qBittorrent WebUI login, used only if the passwordless localhost
# path (WebUI\LocalHostAuth=false, set by qbt_config.py) is refused.
# QBT_WEBUI_USER="admin"
# QBT_WEBUI_PASS="..."

# LAN ranges the kill switch allows out on the physical NIC.
# Default is all of RFC1918; narrow it if you want.
# LAN_CIDRS="10.0.0.0/8 172.16.0.0/12 192.168.0.0/16"
```

The two interval keys are read only by the CLI monitor (`checkip.sh`). The web
monitor ignores them and takes its intervals from the **Fast Interval (s)** and
**IP Check (s)** boxes in the dashboard's **Configuration** panel (defaults 2
and 10).

## Logs

| Path | Contents |
| --- | --- |
| `vpn_logs/session_<timestamp>.log` | One `checkip.sh` run; `vpn_logs/latest.log` symlinks the newest |
| `vpn_logs/vpn.log` | `startvpn.sh` / `stopvpn.sh` events; past 10 MB it is gzipped to `vpn.log.1.gz` |
| `/var/log/openvpn.log` | OpenVPN daemon |
| `qbit.log` | qBittorrent stdout |

The web app keeps its log in memory and streams it to the browser.

## Requirements

Debian/Ubuntu (developed on Raspberry Pi OS), `openvpn`, `qbittorrent-nox`,
`ufw`, `python3` (3.10+) and `python3-venv`, plus `curl`, `pgrep`, `ip`, and
`ss`. Python dependencies (`requests`, `flask`, `python-dotenv`, plus `pytest`
and `pip-audit`) install into a project venv via `./setup_venv.sh` — nothing is
installed system-wide. The web app needs
passwordless sudo for several operations — see [INSTALL.md](INSTALL.md).

The shell scripts use `./.venv` when it exists and fall back to the system
`python3` when it does not. The fallback works only if that `python3` has
`requests` (Debian's `python3-requests`); without it the CLI cannot capture
your home IP and stops with "Home IP not captured". Run `./setup_venv.sh`.

## Tests

```bash
./.venv/bin/python -m pytest -q
```

349 tests covering the monitor loop, the kill-switch state machine, leak
detection, the SSRF guard on `.ovpn` downloads, and the torrent start gate. CI
runs `flake8 --select=E9,F`, pytest and `pip-audit` (a known-CVE check of
`webapp/requirements.txt`) on every push and PR to `master`.

## Documentation

- **[INSTALL.md](INSTALL.md)** — installation, sudoers, first run
- **[TROUBLESHOOTING.md](TROUBLESHOOTING.md)** — diagnosis and recovery
- **[ENHANCEMENTS.md](ENHANCEMENTS.md)** — what is implemented, and why
- **[TODO.md](TODO.md)** — open items and known gaps
- **[CLAUDE.md](CLAUDE.md)** — orientation for AI-assisted work

## License

MIT — see [LICENSE](LICENSE).

## Author

Stewart Rogers · Copyright (c) 2022-2026
