# Installation Guide

## Requirements

- Debian/Ubuntu-based Linux (developed on Raspberry Pi OS)
- `sudo` access
- An OpenVPN provider that issues `.ovpn` config files

Packages: `openvpn`, `qbittorrent-nox`, `ufw`, `python3` (3.10 or newer),
`python3-venv`, `curl`. The Python libraries (`flask`, `requests`,
`python-dotenv`, plus `pytest` and `pip-audit` for the tests) go into a
project virtualenv, not into the system Python.

There is no `iptables` dependency — the firewall is UFW exclusively.

## 1. Clone and make executable

```bash
git clone https://github.com/StewartRogers/VPN.git
cd VPN
chmod +x *.sh
```

## 2. Install dependencies

`startvpn.sh` can install the system packages for you — answer `y` at the
`Check software installation?` prompt on first run. It installs and updates
`qbittorrent-nox`, `openvpn`, `ufw`, `python3`, and `python3-venv`.

Or do it by hand:

```bash
sudo apt-get update
sudo apt-get install -y openvpn qbittorrent-nox ufw python3 python3-venv curl
```

Then create the project virtualenv. This is required for the web app and for
running the tests; the CLI path uses it too when present:

```bash
./setup_venv.sh
```

It creates `./.venv` and installs `webapp/requirements.txt` into it. Re-run it
any time to refresh the dependencies — an existing venv is reused.

Everything in the project resolves Python through `py_env.sh`, which prefers
`./.venv/bin/python` and falls back to the system `python3` when there is no
venv. Nothing runs Python under `sudo`, so the venv needs no entry in the
sudoers file below.

On Debian 12 (bookworm) and later, the system Python is marked
externally-managed and `pip install` outside a venv is refused, so the venv is
the only supported way to install these dependencies there.

## 3. First qBittorrent run

Run it once on its own to accept the legal disclaimer and note the generated
admin password:

```bash
qbittorrent-nox
# accept the disclaimer, note the temporary password, Ctrl+C to stop
```

Then set a permanent password through the WebUI at `http://<pi-ip>:8080`
(`localhost` only works from a browser on the Pi itself).

This project manages `~/.config/qBittorrent/qBittorrent.conf` at start time
through `qbt_config.py`, which both start paths call. It owns a short list of
keys: the `tun0` bind (by name and live IP), `QBT_SAVE_PATH`, the
`QBT_MAX_ACTIVE_DOWNLOADS` queue limit, `WebUI\LocalHostAuth=false` (so the web
app can use the local API without a stored password) and
`WebUI\ReverseProxySupportEnabled=false` (which keeps that safe). Everything
else in that file is left alone — it is a merge, not an overwrite, so WebUI
credentials, categories and speed limits survive. The tracked
`qBittorrent.conf` in the repo is only a seed for a first run, when no config
exists yet.

**The peer listen port is not managed.** The UFW rules open 19806. Because
the first run above creates qBittorrent's own config, the repo's seed (which
uses 19806) is never copied in, and qBittorrent has picked a random port. Set
**Tools → Options → Connection → Port used for incoming connections** to
`19806` in the WebUI now. If the two ever differ, incoming peers are blocked —
not a leak, just slower torrents. Keep it at 19806, or change `ufw_base.sh` to
match.

qBittorrent reads this file **once at startup** and rewrites all of it on exit,
so settings only take effect on the next start — and editing it underneath a
running client achieves nothing. Stop qBittorrent before changing them.

## 4. VPN configuration file

Get an `.ovpn` file from your provider. Any of these work:

- Let `startvpn.sh` download it — answer `y` to `Download a new OVPN file?` and
  paste the URL
- Pass `--ovpn-url https://…` on the command line
- Drop the file in the project directory and answer `n` to `Download a new
  OVPN file?` — `startvpn.sh` moves it into `/etc/openvpn/client/`, but only
  when that folder has no `.ovpn` yet (answering `y` deletes it instead). The
  web app never looks in the project directory.
- Place it in `/etc/openvpn/client/` yourself

Both paths select the **newest** `.ovpn` in `/etc/openvpn/client/` by mtime.
Downloads must be HTTPS and are validated: private, loopback and reserved
addresses are rejected, and a payload with no `remote` line is refused. The web
app also pins the resolved IP for the fetch; `startvpn.sh --ovpn-url` checks
the address but lets `curl` resolve it again, so it is a check rather than a
pin.

## 5. Configuration file (optional)

```bash
cp vpn_config.conf.example vpn_config.conf   # or ~/.vpn_config.conf
```

`~/.vpn_config.conf` takes precedence over `./vpn_config.conf`. `vpn_config.conf`
is gitignored, so local edits never show up as diffs. See the Configuration
section of [README.md](README.md) for the keys that are actually read;
anything else in the file is inert.

## 6. sudo requirements (web app only)

The CLI path prompts for sudo as needed. The web app cannot, so the user
running it needs passwordless sudo for these operations. Create
`/etc/sudoers.d/vpn-webapp` with `sudo visudo -f /etc/sudoers.d/vpn-webapp`,
substituting your username and the path where you checked this repo out:

```
# OpenVPN and process control
pi ALL=(ALL) NOPASSWD: /usr/sbin/openvpn
pi ALL=(ALL) NOPASSWD: /usr/bin/pkill
pi ALL=(ALL) NOPASSWD: /bin/mv
pi ALL=(ALL) NOPASSWD: /bin/rm
pi ALL=(ALL) NOPASSWD: /bin/chmod
pi ALL=(ALL) NOPASSWD: /bin/chown
pi ALL=(ALL) NOPASSWD: /bin/cat /var/log/openvpn.log

# Kill switch. Both entries are required:
#   ufw           - check_killswitch_active() runs 'sudo ufw status verbose'
#   bash <script> - setup_killswitch()/teardown_killswitch() run the ufw_*.sh
#                   scripts, which must be root to change firewall rules
pi ALL=(ALL) NOPASSWD: /usr/sbin/ufw
pi ALL=(ALL) NOPASSWD: /bin/bash /home/pi/VPN/ufw_base.sh
pi ALL=(ALL) NOPASSWD: /bin/bash /home/pi/VPN/ufw_killswitch.sh

# IPv6 disable/restore
pi ALL=(ALL) NOPASSWD: /sbin/sysctl

# DNS leak prevention
pi ALL=(ALL) NOPASSWD: /usr/bin/tee /etc/resolv.conf
pi ALL=(ALL) NOPASSWD: /usr/bin/chattr
pi ALL=(ALL) NOPASSWD: /bin/cp /etc/resolv.conf *
```

Without the `ufw` and `bash` entries the web app cannot apply the kill switch:
`setup_killswitch()` fails and Start VPN does not complete. qBittorrent is
refused too, because `check_killswitch_active()` returns `False`. A monitor
started anyway gets no answer from UFW and shuts everything down after three
kill-switch checks (about 30 seconds).

Verify, from the checkout directory:

```bash
sudo -n ufw status verbose >/dev/null && echo "ufw: ok" || echo "ufw: MISSING"
for s in ufw_base.sh ufw_killswitch.sh; do
  sudo -n -l /bin/bash "$PWD/$s" >/dev/null 2>&1 \
    && echo "$s: ok" || echo "$s: check the bash path above"
done
```

If your user already has a blanket `NOPASSWD: ALL` grant (the Raspberry Pi OS
default for `pi`), every line passes regardless of this file.

`sudo -l <command>` only asks whether the command is allowed; it does not run
it. Never test the scripts by running them: `ufw_base.sh` takes no options, so
even `ufw_base.sh --help` applies the base firewall and removes the kill
switch.

## Running it

### CLI

```bash
./startvpn.sh
```

The interactive flow: optional software check → qBittorrent save path →
download or select a config → apply the kill switch → start OpenVPN → confirm
the tunnel → hand off to `checkip.sh`, which verifies and then starts
qBittorrent.

Non-interactive:

```bash
./startvpn.sh --non-interactive --ovpn-url https://example.com/config.ovpn
```

| Flag | Effect |
| --- | --- |
| `--non-interactive` | Run without prompts |
| `--ovpn-url URL` | Download the config from URL |
| `--no-killswitch` | Skip the kill switch — **the monitor will not start** |
| `--help` | Usage |

Stop with `./stopvpn.sh`, which prompts to shut down services and then to run
the file organiser. `./stopvpn.sh --shutdown-only` does the teardown with no
prompts at all.

### Web app

```bash
./start_web.sh
# open http://<pi-ip>:5000
```

Configure it with environment variables or `webapp/.env` — see the Web app
section of [README.md](README.md). Stop it with `bash stop_web.sh`, which runs
the same ordered teardown as `stopvpn.sh` and also restores DNS and IPv6 (only
the web path changes them). Do **not** just kill the Flask
process: qBittorrent and OpenVPN keep running with nothing monitoring the
tunnel, and the DNS and IPv6 restore is skipped, leaving `/etc/resolv.conf`
locked. (The kill switch stays up, so traffic is still confined to the
tunnel.)

## Verifying

```bash
sudo ufw status verbose        # kill switch: look for "deny (outgoing)"
ip route get 8.8.8.8           # should say "dev tun0"
pgrep -x openvpn && pgrep -x qbittorrent-nox
curl -s https://api.ipify.org  # should NOT be your home IP

tail -f vpn_logs/latest.log    # monitor session log
```

The web app's status panel shows all of this live.

**IPv6 note:** every "outgoing is blocked" guarantee above assumes UFW is
managing IPv6 as well as IPv4. `ufw_base.sh` checks `/etc/default/ufw` on every
run and corrects `IPV6=no` (or a missing `IPV6=` line) to `IPV6=yes`
automatically. A firewall with `IPV6=no` silently ignores all IPv6 traffic,
which is also why IPv6 is disabled at the kernel level before OpenVPN starts.

## Recovery

If the kill switch locks you out and the web app is unreachable:

```bash
./remove_killswitch.sh             # restore UFW base state (normal recovery)
./remove_killswitch.sh --disable   # last resort: disable UFW entirely
```

It stops the torrent client first, then restores the base firewall state, DNS,
and IPv6. See [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for more.

## Uninstalling

Stop everything with the teardown for the path you used. Only `stop_web.sh`
(and `remove_killswitch.sh`) restore DNS and IPv6; `stopvpn.sh` does not,
because the CLI never changes them.

```bash
bash stop_web.sh                  # web app
./stopvpn.sh --shutdown-only      # CLI
```

Then check the DNS backup is gone **before** deleting anything.
`~/.vpn_backups/resolv.conf.backup` is the only copy of your original
`/etc/resolv.conf`. If it is still there, run `./remove_killswitch.sh`, which
puts it back.

```bash
ls ~/.vpn_backups/resolv.conf.backup     # want "No such file or directory"
sudo rm /etc/sudoers.d/vpn-webapp        # the passwordless sudo grants
sudo apt-get remove openvpn qbittorrent-nox      # optional
rm -rf ~/.vpn_config.conf ~/.vpn_backups ./vpn_logs /tmp/vpn_pids
```

Check the firewall afterwards with `sudo ufw status verbose`: outgoing should
read `allow`. UFW is left **enabled with this project's base rules**, not as
it was before installing: inbound is denied except 22, 443, 32400, 8080, 5000
and 19806 (TCP/UDP), with those service ports also denied on `tun0`. Adjust or
`sudo ufw delete` them to suit.

## Support

- GitHub Issues: https://github.com/StewartRogers/VPN/issues
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) · [ENHANCEMENTS.md](ENHANCEMENTS.md)
