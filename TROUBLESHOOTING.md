# Troubleshooting Guide

The firewall is **UFW exclusively**. If you find yourself reaching for
`iptables` here, you are in the wrong place — UFW keeps its rules in its own
`ufw-user-output` chain, so the kernel's plain `OUTPUT` chain shows nothing
useful, and flushing it breaks UFW without disabling it. Use
`sudo ufw status verbose`.

## Emergency recovery

Kill switch on, no internet, web app unreachable:

```bash
./remove_killswitch.sh             # normal recovery: restore UFW base state
./remove_killswitch.sh --disable   # last resort: disable UFW entirely
```

It stops the torrent client first and waits until it has actually exited,
restores the base firewall state, then restores DNS and IPv6. It does not stop
OpenVPN; run `./stopvpn.sh --shutdown-only` or `bash stop_web.sh` for that. If
even that fails, do the same steps by hand, **in this order, waiting at each
`while` line until it returns** — opening the firewall while qBittorrent is
still running hands it your ISP connection, and it can take up to 30s to save
its settings and exit:

```bash
sudo pkill -x qbittorrent-nox
while pgrep -x qbittorrent-nox; do sleep 1; done   # prints PIDs until it exits
sudo pkill -x checkip.sh                           # CLI monitor, if running
sudo pkill -x openvpn
while pgrep -x openvpn; do sleep 1; done
sudo ufw --force disable
sudo chattr -i /etc/resolv.conf
sudo mv ~/.vpn_backups/resolv.conf.backup /etc/resolv.conf   # if it exists
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=0
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=0
```

Use `mv`, not `cp`, for the DNS backup: a leftover backup makes the web app's
next start believe DNS protection is already applied and skip it. Re-enable
the firewall afterwards with `sudo bash ufw_base.sh`.

## First-line diagnosis

```bash
sudo ufw status verbose        # "deny (outgoing)" = kill switch on
ip route get 8.8.8.8           # should say "dev tun0"
ip addr show tun0              # tunnel interface and its IP
curl -s https://api.ipify.org  # should NOT be your home IP
pgrep -ax 'openvpn|qbittorrent-nox|checkip.sh'   # checkip.sh = CLI path only
cat /etc/resolv.conf && lsattr /etc/resolv.conf   # 'i' flag = locked
```

Logs:

| Path | Contents |
| --- | --- |
| `vpn_logs/latest.log` | Newest `checkip.sh` session (symlink) |
| `vpn_logs/vpn.log` | `startvpn.sh` / `stopvpn.sh` events (gzipped to `vpn.log.1.gz` past 10 MB) |
| `/var/log/openvpn.log` | OpenVPN daemon (`sudo tail -f`) |
| `qbit.log` | qBittorrent stdout |

The web app streams its own log to the browser and keeps it in memory only.

---

## VPN connection

### VPN won't connect

1. **Read the OpenVPN log — it almost always says why:**
   ```bash
   sudo tail -50 /var/log/openvpn.log
   ```
2. **Check the config was installed:**
   ```bash
   ls -lt /etc/openvpn/client/*.ovpn
   ```
   Both paths use the **newest** file by mtime. If you have several, an old one
   is not the problem, but a stale one you thought you replaced might be.
3. **Verify credentials** with your provider. `--auth-nocache` means they are
   never cached, so a bad credential fails every attempt identically.
   Two lines that mean "this server, not your setup":
   - `AUTH: Received control message: AUTH_FAILED` — the server refused you.
     The web app stops retrying at once (every retry dials the same server).
     Several VPN Gate servers in a row doing it can mean you are being
     rate-limited; wait a few minutes before the next one.
   - `VERIFY X509NAME ERROR` — the server's certificate is not the
     `opengw.net` one VPN Gate servers present. Both paths refuse it on
     purpose (`--verify-x509-name`); do not remove the check, pick another
     server.
4. **Try a different server** — download another `.ovpn` and start again.
   `startvpn.sh` asks "Download a new OVPN file?" at the start of every
   attempt, so answer `y` there on the next retry. In the web app, press
   **Cancel & Reset** first: config downloads and uploads are refused while a
   start is in progress.
5. **Test the plain internet path** with the kill switch down:
   ```bash
   sudo bash ufw_base.sh
   ping -c3 1.1.1.1
   ```

### Kill switch blocks the connection itself

`ufw_killswitch.sh` allows out only to the VPN server IP/port parsed from the
`remote` line of the config it picks. Two things break this:

- **A hostname that resolves to a rotating pool.** The rule pins one IP,
  resolved once. If the provider hands OpenVPN a different address, the
  connection is denied. Re-run `ufw_killswitch.sh` to re-resolve.
- **A config with multiple `remote` lines.** Only the first is whitelisted.

Check what was actually allowed:

```bash
sudo ufw status verbose | grep "VPN server"
sudo sh -c 'grep "^remote " /etc/openvpn/client/*.ovpn'   # root-only files
```

### Connected, but no internet

1. **Is the default route on the tunnel?**
   ```bash
   ip route get 8.8.8.8      # want "dev tun0"
   ```
   `tun0` existing is not enough — the monitor requires the route too, and so
   should you.
2. **DNS:**
   ```bash
   cat /etc/resolv.conf       # web path pins 1.1.1.1 / 1.0.0.1
   nslookup google.com
   ```
   If `/etc/resolv.conf` is empty or wrong and locked, unlock it first:
   `sudo chattr -i /etc/resolv.conf`.
3. **Is the kill switch allowing the tunnel out?**
   ```bash
   sudo ufw status verbose | grep tun0    # want "ALLOW OUT ... on tun0"
   ```

### IP leak detected

The monitor reports this when the external IP equals the home IP it was given.
Before assuming the worst, check the home IP is still correct — if your ISP
rotated your address, the comparison is meaningless in both directions.

```bash
ip route get 8.8.8.8
curl -s https://api.ipify.org
dig +short myip.opendns.com @resolver1.opendns.com   # DNS-level check
```

A browser-based test such as https://dnsleaktest.com only measures the machine
the browser runs on, so it says nothing about a headless Pi — use the commands
above on the Pi itself.

To restart cleanly:

```bash
./stopvpn.sh --shutdown-only
sleep 5
./startvpn.sh
```

---

## Monitoring

### The monitor keeps shutting everything down

**This is the designed behaviour, not a fault.** Neither monitor reconnects on
its own. Any of the following stops qBittorrent and exits:

- OpenVPN process gone
- `tun0` gone
- default route no longer on `tun0`
- a global IPv6 address appeared
- external IP matches the home IP
- three consecutive failed external-IP lookups
- three fast checks in a row (OpenVPN process, `tun0`, route) whose command
  did not answer (web monitor only)
- the kill switch confirmed off, or three kill-switch checks in a row that UFW
  did not answer (web monitor only — `checkip.sh` checks the kill switch only
  at startup)

The kill switch is left up on every trigger but one. When the trigger is the
kill switch **confirmed off**, UFW is already open: the monitor kills
qBittorrent at once and stops OpenVPN, but does not turn the kill switch back
on. Re-apply it (Start VPN does) before torrenting again. The dashboard log
still says "kill switch remains active" on that path; it is wrong there (see
`TODO.md`).

The `CRITICAL` line names which one fired — in `vpn_logs/latest.log` for the
CLI monitor, in the dashboard log for the web one. There
is no `MAX_RECONNECT_ATTEMPTS` setting to raise; it does not exist in this
codebase. `MAX_STARTUP_ATTEMPTS` only governs retries during initial connection.

If the trigger is repeated IP-lookup failures on an otherwise healthy tunnel,
read the diagnosis line logged with it: both monitors resolve a name and
connect to a literal address to say which layer broke. The usual cause is
**DNS**, not the lookup services: a nameserver outside your LAN that is not a
public resolver (typically your ISP's) is reached through the tunnel, refuses
queries from the VPN's exit IP, and every lookup hangs. `startvpn.sh` warns
about this before it starts. Use a public resolver (1.1.1.1, 8.8.8.8) or one
inside `LAN_CIDRS` — see "DNS placement" in `CLAUDE.md`. A longer check
interval does not fix this.

If the services really are just slow, widen the check interval. In the web
app, raise **IP Check (s)** in the dashboard's **Configuration** panel and
click **Save & Apply** (refused while qBittorrent is running; it replaces the
monitor, so start the monitor again afterwards). The web monitor never reads
the interval from the config file. For the CLI monitor:

```bash
# vpn_config.conf
IP_CHECK_INTERVAL=30
```

### Monitor won't start

`checkip.sh` disables IPv6 itself, then refuses to run if a global IPv6
address is still present or the kill switch is not active. It says so and
exits:

```bash
sudo ufw status verbose | grep "deny (outgoing)"   # must match
sudo bash ufw_killswitch.sh                        # if not
./checkip.sh <your_home_ip>
```

If you started with `--no-killswitch`, the monitor is intentionally not started.

### Web app: "Refusing to start qBittorrent"

`POST /api/qbt/start` returns 409 with the reason. Each maps to one
precondition:

| Reason | Fix |
| --- | --- |
| the monitor is not running | Start step 3 before step 4 |
| OpenVPN is not running | Start the VPN (step 2) |
| VPN interface (tun0) is down | Tunnel did not come up — check the OpenVPN log |
| Traffic is not routing through tun0 | Route did not move; restart the VPN |
| Kill switch is not active | Check sudoers, then re-apply |
| Could not confirm the external IP | IP services unreachable; retry |
| External IP … is the home IP | Tunnel is not carrying traffic — do not override |

The last one is a real leak indication. Everything else is a precondition.

A client that is **already running** is a separate case: the web app accepts
it only if its peer port is confirmed bound to `tun0`. Otherwise it logs
CRITICAL ("already running but its tunnel bind is …") and refuses. Stop the
client and start it again from the dashboard, which applies the config first.

### Web app can't apply the kill switch

Almost always missing sudoers entries. Verify, from the checkout directory:

```bash
sudo -n ufw status verbose >/dev/null && echo "ufw: ok" || echo "ufw: MISSING"
for s in ufw_base.sh ufw_killswitch.sh; do
  sudo -n -l /bin/bash "$PWD/$s" >/dev/null 2>&1 \
    && echo "$s: ok" || echo "$s: MISSING"
done
```

`sudo -l` only checks permission. If your user already has a blanket
`NOPASSWD: ALL` grant (the Raspberry Pi OS default for `pi`), every line passes
whatever `/etc/sudoers.d/vpn-webapp` contains, so this check cannot tell you
whether that file is right. Do not "test" `ufw_base.sh` by running it —
it takes no options, and any run applies the base firewall, removing the kill
switch.

The `bash` paths in `/etc/sudoers.d/vpn-webapp` must be the **absolute paths to
this checkout**. See [INSTALL.md](INSTALL.md).

---

## qBittorrent

### Won't start

1. **Already running?**
   ```bash
   pgrep -x qbittorrent-nox
   ```
   Neither path starts a second one. `checkip.sh` treats a running client as
   success; the web app accepts it only if its bind to `tun0` is confirmed
   (see "Refusing to start qBittorrent" above).
2. **Read its output.** Both paths send the client's stdout and stderr to
   `qbit.log` in the checkout:
   ```bash
   tail -50 qbit.log
   ```
   Do not start `qbittorrent-nox` by hand to see the error. That skips the
   tunnel checks and the config apply, so if the kill switch is down your
   queued torrents resume on the ISP link at once. While it runs, Start VPN
   and `ufw_base.sh` also refuse to run.
3. **WebUI port taken?**
   ```bash
   sudo ss -tulpn | grep 8080
   ```
4. **Reset its config** (the settings this project owns are re-applied on the
   next start; anything you set in the WebUI is not):
   ```bash
   mv ~/.config/qBittorrent ~/.config/qBittorrent.backup
   ```

### Traffic might not be going through the tunnel

The session is bound to `tun0` by name *and* by its live IP. Confirm:

```bash
grep -E "Interface|InterfaceAddress|Session.Port" ~/.config/qBittorrent/qBittorrent.conf
sudo ss -tlnp | grep qbittorrent    # listening sockets
ip addr show tun0
```

Only the **peer port** (`Session\Port`) has to be on the tun0 address. The
WebUI listener (8080) is meant to be on `0.0.0.0` so the LAN can reach it, and
WebUI or local API connections show LAN or `127.0.0.1` addresses — none of
those is a leak.

The peer listen port must match the UFW rules, which open 19806
(`ufw_base.sh`). `qbt_config.py` does **not** manage the port, so changing it
in the WebUI (Tools → Options → Connection) quietly breaks the match: incoming
peers are then blocked — not a leak, but slower torrents. If `Session\Port`
above is not 19806, set it back in the WebUI, or change `ufw_base.sh` to
match.

The bind is applied at start time from the tun0 address live at that moment.
A reconnect cannot leave a stale one behind: `/api/reconnect` is refused while
qBittorrent runs, Force Reconnect restarts the client with a fresh bind, and
the web app refuses a running client whose bind it cannot confirm.

### The settings in the file are right, but qBittorrent's UI disagrees

If the config says `Session\Interface=tun0` while **Tools → Options → Advanced**
shows *Network Interface: Any* and *Optional IP address to bind to: All
addresses*, the running client never read that file. qBittorrent loads its
config **once at startup** and rewrites the whole thing on exit, so:

- a client started before the config was applied keeps the old settings in
  memory, ignores the file, and overwrites it on shutdown;
- a client started while `tun0` was down cannot bind to it and falls back to
  listening on everything — the kill switch is what keeps that contained.

Either way it is not bound to the tunnel. Stop qBittorrent (the dashboard's
qBittorrent step, or `sudo pkill -x qbittorrent-nox` and wait for
`pgrep -x qbittorrent-nox` to print nothing — it can take up to 30s to save
its settings and exit), then start it again through the web app's qBittorrent
step (or `checkip.sh`), which applies the config *before* launching the
process. There is no need to run `qbt_config.py` by hand.

`qbt_config.py` warns on stderr if qBittorrent is already running, precisely
because that write would be ignored and then discarded.

---

## System

### Can't reach the LAN

The kill switch allows all of RFC1918 out on `eth0`/`wlan0` by default. Check
what is actually allowed and narrow or widen it via config, not by hand:

```bash
sudo ufw status verbose | grep -E "10\.|172\.|192\.168"
```

```bash
# ./vpn_config.conf in the checkout
LAN_CIDRS="10.0.0.0/8 172.16.0.0/12 192.168.0.0/16"
```

Put it in the checkout's `vpn_config.conf`. `ufw_killswitch.sh` runs under
`sudo`, where `$HOME` is `/root`, so it never sees `~/.vpn_config.conf`.

Re-apply with `sudo bash ufw_killswitch.sh`. Rules added by hand are wiped the
next time the kill switch is applied — it resets UFW first.

### Internet still broken after shutdown

```bash
sudo ufw status verbose        # outgoing should read "allow"
lsattr /etc/resolv.conf        # 'i' means still locked
cat /etc/resolv.conf
```

Restore:

```bash
sudo bash ufw_base.sh
sudo chattr -i /etc/resolv.conf
sudo mv ~/.vpn_backups/resolv.conf.backup /etc/resolv.conf   # if it exists
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=0
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=0
```

Check `pgrep -x qbittorrent-nox` prints nothing first: `ufw_base.sh` refuses
to run while the client is alive. `./remove_killswitch.sh` does all of this in
the right order.

The usual cause is killing the web app directly instead of running
`bash stop_web.sh` — `pkill` skips the app's `restore_dns()` and
`restore_ipv6()` and orphans qBittorrent.

### IPv6 concerns

```bash
grep IPV6 /etc/default/ufw           # must be IPV6=yes
sysctl net.ipv6.conf.all.disable_ipv6  # 1 while the VPN is up
ip -6 addr show scope global         # should be empty while the VPN is up
```

`ufw_base.sh` corrects `IPV6=no` automatically on every run. If a global IPv6
address appears while the monitor is running, that is one of its shutdown
triggers.

### Permission denied

```bash
chmod +x *.sh
sudo -v
```

---

## Performance

### High CPU from monitoring

Widen the intervals. In the web app that is the **Fast Interval (s)** and **IP
Check (s)** boxes in the dashboard's **Configuration** panel; the config file
keys below are read only by the CLI monitor:

```bash
FAST_CHECK_INTERVAL=5
IP_CHECK_INTERVAL=30
```

Also check for duplicates — a stale monitor from a previous session:

```bash
pgrep -ax checkip.sh
pgrep -ax qbittorrent-nox
```

### Slow throughput

Try a different VPN server first; it is the usual answer. Then reduce
qBittorrent's connection limits and try disabling µTP. Do **not** disable the
IPv6 or DNS protections to chase speed — they are not the bottleneck.

---

## Reporting a problem

```bash
{
  sudo ufw status verbose
  ip route show
  ip route get 8.8.8.8
  ip addr show tun0
  pgrep -ax openvpn
  curl -s https://api.ipify.org; echo
  cat /etc/resolv.conf
  sudo tail -30 /var/log/openvpn.log
  tail -30 vpn_logs/latest.log
} > diagnostic.txt 2>&1
```

Redact your home IP and the VPN server address before posting. Open an issue at
https://github.com/StewartRogers/VPN/issues with expected vs actual behaviour.
