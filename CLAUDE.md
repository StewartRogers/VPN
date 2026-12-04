# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with
code in this repository.

## Project Overview

VPN monitoring and kill-switch system for a Raspberry Pi running OpenVPN +
qBittorrent. It monitors VPN connectivity, detects IP leaks, and shuts
torrenting down if the tunnel is compromised.

## Two paths, one job

There are two independent implementations of the same flow. Changing one
usually means checking the other.

| | CLI | Web |
| --- | --- | --- |
| Entry point | `startvpn.sh` | `start_web.sh` → `webapp/app.py` |
| Monitor | `checkip.sh` (bash) | `VPNMonitor._run()` in `webapp/monitor.py` |
| Leak check | `vpn_active.py` | `VPNMonitor.get_external_ip()` |
| Teardown | `stopvpn.sh` | `stop_web.sh` |
| qBittorrent config | `qbt_config.py` | `qbt_config.py` |
| Finished-torrent removal | — | `webapp/torrent_cleanup.py` |

Known drift between them is tracked in `TODO.md` — read it before assuming a
difference is a bug you just found.

## Running

```bash
./startvpn.sh                  # CLI: config → kill switch → VPN → monitor → qbit
./start_web.sh                 # web dashboard on :5000
./checkip.sh <home_ip>         # monitor, then qBittorrent (kill switch must be up)
./setup_venv.sh                # create ./.venv from webapp/requirements.txt

.venv/bin/python vpn_active.py <home_ip>   # one-shot; exit 0 = secure, 1 = leak, 2 = error
.venv/bin/python qbt_config.py    # apply the qBittorrent settings by hand
.venv/bin/python -m pytest -q     # 354 tests
.venv/bin/pip-audit               # known-CVE scan of the venv (CI audits requirements.txt)
```

`start_web.sh` generates a `VPN_API_TOKEN` on first run and saves it to
`webapp/.env` (mode 600, gitignored), reusing it on later starts; `--new-token`
rotates it. Persisting is the point: the dashboard keeps the token in the
browser's `localStorage`, so regenerating it on every launch would lock the
browser out on every restart. A `VPN_API_TOKEN` already in the environment wins
for that run and is never written to disk. Nothing is unauthenticated by
default any more — `_auth()` still no-ops on an empty token, which is only
reachable by running `webapp/app.py` directly.

The shell scripts resolve their interpreter by sourcing `py_env.sh`, which sets
`VPN_PYTHON` to `./.venv/bin/python` when that exists and to `python3`
otherwise. Call Python through `"$VPN_PYTHON"` in shell, never `python3`
directly. Nothing in this project runs Python under `sudo` — every privileged
call is a bash-level `sudo` of a system tool: `ufw`, `openvpn`, `pkill`,
`sysctl`, `bash` on the two `ufw_*.sh` scripts, and file tools for the DNS pin
and the `.ovpn` install (`chattr`, `cp`, `tee`, `mv`, `rm`, `chmod`, `chown`,
`cat /var/log/openvpn.log`). Keep it that way: `sudo` resets `PATH` and drops
the venv, which would force absolute interpreter paths into
`/etc/sudoers.d/vpn-webapp`.

Live state, without any of the above:

```bash
sudo ufw status verbose        # kill switch: look for "deny (outgoing)"
ip route get 8.8.8.8           # should say "dev tun0"
curl -s https://api.ipify.org  # should NOT be your home IP
```

## Architecture

### Monitoring loop

Both monitors run the same two-tier loop:

- **Fast tier** (`FAST_CHECK_INTERVAL`, default 2s) — OpenVPN process, `tun0`
  presence, default route on `tun0`, no global IPv6 address. All cheap local
  checks, no network calls.
- **Slow tier** (`IP_CHECK_INTERVAL`, default 10s) — external IP lookup
  compared against the home IP. The web monitor also re-verifies the kill
  switch on this cadence (a `sudo` call, hence not on the 2s tier);
  `checkip.sh` still checks it only at startup.

The kill-switch check goes through `probe_killswitch()`, which is **tri-state**:
`"active"`, `"inactive"`, or `"unknown"` when UFW does not answer (timeout,
non-zero exit, missing sudo). Keep the third state. `ufw status verbose` is a
Python program that shells out to iptables — ~0.5s on an idle Pi, slower under
load — and when it was collapsed into a bool, a call that merely ran long was
indistinguishable from a torn-down firewall and fail-stopped a healthy session
(2026-08-14: tunnel up, exit IP correct, killed anyway). Results are cached for
`KILLSWITCH_CACHE_TTL` and shared under a lock, because `/api/status` calls this
on every 3s browser poll and concurrent `ufw` runs contend on the xtables lock.

`check_killswitch_active()` is the bool wrapper: it returns True only for
`"active"`, so everything gated on it still fails closed on an inconclusive
probe. Its only callers are `torrent_start_blocked()` and the `/api/status`
display. The web monitor has **no** kill-switch check at startup: `/api/start`
checks only OpenVPN and tun0, and `_run()` does not ask UFW until its first
slow-tier pass, so a monitor started without the kill switch runs until
`KILLSWITCH_MAX_UNKNOWN` unanswered (or one confirmed-inactive) probes
fail-stop it. The CLI's startup check is a separate bash function in
`checkip.sh`.

The fast-tier checks are tri-state for the same reason
(`probe_openvpn_process`, `probe_vpn_interface`, `probe_default_route` return
True/False/None). `except: return False` meant a command that merely timed out
under torrent load read as "the tunnel is gone" — on 2026-08-14 11:32 the
monitor logged "VPN interface down" and tore everything down while OpenVPN's
log shows tun0 up continuously. `FAST_MAX_UNKNOWN` retries an unanswered probe;
a definite False still trips at once. When tun0 cannot be read the route is
unknown, never "bypassing the tunnel". `check_ipv6_leak()` is the exception: it
still returns False ("no leak") on any exception — see `TODO.md`.

## Failure response: fail-stop

**Neither monitor reconnects on its own.** On any fast-tier failure, an exit IP
matching the home IP, a *confirmed* inactive kill switch, three consecutive
failed IP lookups, or three consecutive inconclusive kill-switch probes, the
monitor stops qBittorrent and exits **with the kill switch still active**. The
web monitor additionally stops OpenVPN, and also trips on `FAST_MAX_UNKNOWN`
consecutive unanswered fast-tier probes. The box goes offline until the user
intervenes.

The exception is the *confirmed inactive* trigger: UFW is already open and the
fail-stop path does not re-apply it, so that exit leaves the kill switch
**down**, although the log still says "kill switch remains active". Tracked in
`TODO.md`.

Note the asymmetry, and preserve it: a *confirmed* answer trips on the first
check, an *unanswered* one gets `KILLSWITCH_MAX_UNKNOWN` attempts first. The
retry tolerance applies only to "I could not ask" — never soften it into a
grace period for "the kill switch is gone".

There is no `MAX_RECONNECT_ATTEMPTS`. Do not reintroduce one, and do not
"fix" the fail-stop into a retry loop — a silent reconnect loop is exactly
when leaks slip through. `MAX_STARTUP_ATTEMPTS` governs retries during
*initial* connection only. `attempt_reconnect()` in `webapp/monitor.py` exists
solely for the manual **Force Reconnect** button.

### Web start-up retries: every failure resets, then starts over

`start_vpn()` → `_start_with_retries()` runs up to `MAX_STARTUP_ATTEMPTS`
(never fewer than 1). **Every attempt that fails is followed by
`_reset_after_failed_start()`, which is `stop_vpn()`** — qBittorrent
confirmed gone → OpenVPN confirmed gone → UFW, IPv6, DNS restored — so each
attempt starts from the same clean state as the first. Giving up after the
last attempt resets too. If a reset cannot be confirmed, retrying stops at
once with the kill switch up. "Confirmed" covers the two processes only:
`teardown_killswitch()`, `restore_ipv6()` and `restore_dns()` report nothing,
so a failed `ufw_base.sh` still counts as a confirmed reset (see `TODO.md`).

`_openvpn_start()` does **not** clean up after itself; the caller does. It used
to call `_revert_killswitch_after_failed_start()`, which opened UFW and left the
`openvpn --daemon` it had just launched dialling with no kill switch behind it
— and since that process was alive, the UI then refused Start VPN as "already
running". Do not put a firewall teardown back inside `_openvpn_start()`.
`attempt_reconnect()` resets on failure the same way.

**Cancel & Reset** (`/api/vpn/cancel-retry`, `cancel_retry()`) works for the
whole start, not only the pause between attempts: `_openvpn_start()` checks
`_retry_cancel` on every `TUN0_POLL_INTERVAL` poll, so the attempt is
abandoned within ~2s, the reset runs, and the loop ends ready for a new
`.ovpn`. A reset in progress is never interrupted. `cancel_retry()` is a no-op
(409) when nothing is starting, and both entry points clear the event, so a
stray cancel cannot abort a later start.

Problems waiting cannot fix — no `.ovpn`, qBittorrent running — end the loop
via `_start_blocker()` before an attempt, with nothing to reset.

The tun0 wait ends early on two things, both checked every poll. A
**confirmed** OpenVPN exit (`probe_openvpn_process()` is False) fails the
attempt at once; an unanswered probe keeps waiting, same rule as the fast tier.
An **`AUTH_FAILED`** line in the OpenVPN log sets `_start_refused`, fails the
attempt, and `_start_with_retries()` resets and stops instead of retrying:
every attempt dials the same `.ovpn`, so the same server refuses again, and
the extra tries risk VPN Gate rate-limiting the home IP. Before 2026-11-18 a
refused or crashed OpenVPN sat out the full ~28s wait, then retried.

### Ordering invariants

These are the load-bearing rules of the project. Any change that reorders them
is a leak:

0. **Teardown is step-by-step, and each step must be *confirmed* before the
   next one starts**: qBittorrent → monitor → OpenVPN → restore (UFW, IPv6,
   DNS). `stop_qbittorrent()` returns True only when the process is actually
   gone — it used to return `None` and set `status["qbittorrent"] = False`
   even after a SIGKILL that failed, so callers advanced on an assumption. Any
   step that cannot be confirmed **halts the sequence** with the kill switch
   left up and a CRITICAL log; it never proceeds on faith. `stop_all()` also
   `join()`s the monitor thread rather than just setting the stop event.
   Once `stop_vpn()` confirms every step, `stop_all()` runs one `ping
   google.com` as a plain post-teardown sanity check — ordinary internet
   access at that point, not a tunnel or leak check — and logs only that it
   ran and whether it passed or failed, not the raw ping output, before
   logging the "Stop All complete" line. A failed or halted teardown skips
   the ping entirely; there is nothing to sanity-check if the kill switch
   never came down.

   That confirmation is only as good as `is_qbittorrent_running()`, which now
   fails in the **opposite direction to the tunnel probes** and must keep doing
   so. `probe_qbittorrent()` is tri-state; the bool wrapper treats an
   unanswered probe as *still running*. For `check_openvpn_process()` an
   unanswered probe means "not confirmed up" and fail-stops, which is safe;
   here the answer decides whether `teardown_killswitch()` opens UFW, so
   "could not ask" must never read as "confirmed gone". It used to catch every
   exception and return `False`, so a `pgrep` that merely timed out under
   torrent load let `stop_qbittorrent()` report success without sending a
   signal, and both gates in `stop_vpn()` then passed.

   Every check and kill matches the client by exact process name (`pgrep -x` /
   `pkill -x qbittorrent-nox`), never `-f` — except one place still open in
   `TODO.md`: `stopvpn.sh`'s `stop_service_by_pid` falls back to `pgrep -f` /
   `pkill -f "$service"` when there is no PID file. `-f` matched any command
   line containing the text, so a terminal or editor that merely mentioned it
   read as a live client and stopped a VPN start on 2026-11-18. Safe in
   direction, but wrong, and `pkill -f` could signal those bystanders.

   The same rule applies in bash. `stopvpn.sh`, `stop_web.sh` and
   `remove_killswitch.sh` each re-check `pgrep -x qbittorrent-nox` after their
   SIGKILL and **halt rather than touch the firewall** if it is still there;
   `startvpn.sh`'s `cleanup_on_error` waits for the client to exit before
   running `ufw_base.sh`. It was written for a Ctrl+C reaching `checkip.sh`
   mid-grace-window, but `checkip.sh` is started with `&` from a
   non-interactive shell and so ignores SIGINT; the wait matters for a client
   left over from an earlier session. It does not wait for OpenVPN, a
   `--daemon` that is still running when UFW opens (`TODO.md`).

   How qBittorrent is stopped depends on whether traffic is currently exposed:

   - **Kill switch confirmed inactive** → `stop_qbittorrent(urgent=True)`,
     straight to SIGKILL. UFW is passing traffic, so the client is egressing on
     the ISP link right now and unsaved settings are the cheaper loss.
   - **Every other trigger** (VPN down, tun0 gone, IP leak, inconclusive probe)
     → SIGTERM and up to `QBT_STOP_GRACE` (30s) to exit cleanly, SIGKILL only as
     a backstop. The kill switch is still up on these paths, so nothing can leak
     while we wait, and qBittorrent needs those seconds to rewrite
     `qBittorrent.conf` — the only copy of everything set via its WebUI.

   Do not shorten the grace period to make teardown feel snappier. A 5s window
   is what truncated the config write on 2026-08-14. The bash teardowns honour
   it too: `stop_web.sh` and `remove_killswitch.sh` wait `QBT_STOP_GRACE`, and
   `stopvpn.sh` sends SIGTERM only (`stop_service_by_pid ... term-only`) and
   leaves the wait to `confirm_qbittorrent_stopped()`. Until 2026-09-23 they
   SIGKILLed after 5s and 1s respectively.

1. **The kill switch goes up before OpenVPN starts** (`startvpn.sh
   --no-killswitch` is the one deliberate exception: OpenVPN with no kill
   switch, and so no monitor and no qBittorrent) and comes down only after
   qBittorrent and OpenVPN are confirmed stopped. Every teardown path
   (`stopvpn.sh`, `stop_web.sh`, `remove_killswitch.sh`, `stop_vpn()`) stops
   clients first, relaxes the firewall last. *Confirmed* is the operative word:
   issuing the stops in the right order is not the same as them having worked,
   so `stop_vpn()` polls both processes to exit (escalating to SIGKILL) and
   skips `teardown_killswitch()` entirely if qBittorrent is still alive —
   opening UFW under a live client hands it the ISP link. It logs CRITICAL and
   leaves the kill switch up instead. The bash teardowns confirm qBittorrent
   but not OpenVPN (`pkill`, then `sleep 2`), and `remove_killswitch.sh` never
   stops OpenVPN at all — both tracked in `TODO.md`.
2. **`ufw_base.sh` applies its outgoing policy before `ufw --force enable`.**
   `UFW_OUT_POLICY=deny` (passed by `ufw_killswitch.sh`) must never be applied
   after enabling — that was a fail-open window on every kill-switch
   application.

   That does **not** make applying the kill switch fail-closed on its own.
   `ufw --force reset`, the script's first step, *disables* an already-enabled
   UFW (ufw's `frontend.reset()` calls `set_enabled(False)`), and nothing
   filters until `enable` 14 calls later. So `ufw_base.sh` **refuses to run
   while `qbittorrent-nox` is alive** — the one choke point every kill-switch
   application and every teardown goes through. Start VPN and
   `/api/configure` refuse the same state earlier with a clearer message, and
   `remove_killswitch.sh` re-checks before its `ufw disable` fallback so a
   refusal never escalates into an unfirewalled host.
3. **Web torrenting starts only through `torrent_start_blocked()`**, which
   requires monitor running → OpenVPN alive → `tun0` up → default route on
   `tun0` → kill switch active → external IP resolves and differs from home IP.
   The CLI has no single gate: `checkip.sh` runs its own inline checks before
   starting the client.
4. **Tunnel verification is route-based, not interface-based.** `tun0`
   existing proves nothing; require the default route on it *and* a non-home
   exit IP.

There is no status script. `vpn_status.sh` was removed — nothing called it, and
it reported the kill switch by grepping the kernel's plain `OUTPUT` chain, which
never matches because UFW keeps its rules in `ufw-user-output`.

The web path's step ordering is under "Web UI step ordering" below.

## qBittorrent configuration

`qbt_config.py` is the one place either path touches
`~/.config/qBittorrent/qBittorrent.conf`, and it is shared rather than
duplicated — this is the only part of the two-path split that does not drift.

It **merges**; it does not install the repo template over the live file. That
matters for two reasons: qBittorrent rewrites its entire config on exit, so
everything set through its WebUI (credentials, categories, limits) exists only
in that file; and the client reads the file *once at startup*, so a write under
a running instance is ignored now and discarded later. Apply before launching,
never after. `qbt_config.py` warns when the client is already running.

The keys it owns, and nothing else:

- `Session\Interface`, `Session\InterfaceName`, `Session\InterfaceAddress` —
  the tunnel bind. The address bind is the load-bearing one: a name bind is a
  preference, an address bind is enforced by the kernel. When tun0 has no
  address the stale key is removed rather than left pointing at a dead IP.
- `Session\DefaultSavePath` — from `QBT_SAVE_PATH`.
- `Session\QueueingSystemEnabled`, `Session\MaxActiveDownloads`,
  `Session\MaxActiveTorrents` — from `QBT_MAX_ACTIVE_DOWNLOADS`. `MaxActiveTorrents`
  caps downloads *and* seeds together, so it is raised to downloads + the
  existing upload slots; it is never lowered. With no configured value,
  queueing is left untouched — no limit is hardcoded here.
- `WebUI\LocalHostAuth=false` — lets `apply_tunnel_bind()` use the local API
  without a stored password. Any local process gets the API too (see
  `TODO.md`).
- `WebUI\ReverseProxySupportEnabled=false` — the guard that keeps the line
  above meaning "the TCP peer is 127.0.0.1". With proxy support on, 5.1.0
  takes the client address from `X-Forwarded-For`, so a spoofed `127.0.0.1`
  through a trusted proxy skips the login (Debian #1151739, fixed upstream in
  5.3.0 only). Nothing here uses a proxy; keep it pinned off at least until
  the client is ≥ 5.3.0, and even then only lift it together with
  `LocalHostAuth`.

The `[Preferences] Queueing\*` and `Downloads\SavePath` entries in older config
files are pre-4.0 leftovers that qBittorrent migrated once and no longer reads.
Leave them alone; writing there does nothing.

## Firewall

**UFW exclusively.** There are no `iptables` calls in this project;
`ufw_base.sh` and `ufw_killswitch.sh` are the only things that apply firewall
rules (`remove_killswitch.sh` can also `ufw --force disable`). Do not add
`iptables` commands, including in documentation or troubleshooting steps — they
read as authoritative and are actively harmful here (flushing `OUTPUT` breaks
UFW without disabling it).

UFW only covers IPv6 if `/etc/default/ufw` has `IPV6=yes`. `ufw_base.sh` checks
and auto-corrects this on every run — it is the single line every kill-switch
guarantee depends on. IPv6 is also disabled at the kernel level
(`sysctl -w` of `net.ipv6.conf.all.disable_ipv6=1` and
`net.ipv6.conf.default.disable_ipv6=1`) before OpenVPN starts, as defense in
depth.

### Nothing is reachable over the tunnel but the peer port

`ufw_base.sh` denies 22, 443, 32400, 8080 and the dashboard `PORT` inbound
**on tun0**, ahead of the interface-less allows for the same ports (ufw uses
the first match). It used to end with a blanket `allow in on tun0`, so another
client on the VPN server's subnet could reach SSH, the qBittorrent WebUI and
the dashboard, whose `/` page carries the home IP. LAN access is unchanged;
replies to our own connections pass via ufw's conntrack rules.

## DNS placement

`redirect-gateway def1` moves the default route onto `tun0`, so any nameserver
**outside `LAN_CIDRS` is reached through the tunnel** and must be willing to
answer a query arriving from the VPN's exit IP. Public anycast resolvers
(8.8.8.8, 1.1.1.1) are; an ISP's resolver is not — it drops the query, nothing
comes back, and `getaddrinfo` blocks for its full retry budget rather than
returning an error. Three lookups then take ~60s and surface as "could not
reach IP services" while the tunnel is provably healthy (2026-08-14, RPI5 on
Shaw's resolvers: ICMP through `tun0` fine at 1400 bytes, every hostname dead).

A nameserver inside `LAN_CIDRS` is safe by construction — `ufw_killswitch.sh`
allows it out on the physical interface, so it never enters the tunnel. That
is also a DNS leak: those queries go to the ISP in the clear while torrenting.

`startvpn.sh` warns about off-LAN, non-public resolvers before starting, via
`vpn_active.py --check-resolvers`. It is **advisory only and must stay that
way** — 8.8.8.8 is off-LAN too and is exactly what you want. Note that testing
DNS *before* the VPN starts proves nothing: those queries leave on the physical
interface and an ISP resolver answers them happily. Only the routing
arrangement is diagnosable up front.

This section describes the resolver you already have, which is what the CLI
path uses. The **web path** sidesteps it: `setup_dns()` backs up
`/etc/resolv.conf` to `~/.vpn_backups/resolv.conf.backup`, writes Cloudflare's
1.1.1.1 / 1.0.0.1 into it and locks it with `chattr +i`; `restore_dns()` moves
the backup back on teardown. A leftover backup makes the next `setup_dns()`
assume the pin is already applied and skip it, so restore with `mv`, never
`cp`.

When an IP check fails, `vpn_active.diagnose_ip_failure()` resolves a name and
connects to a literal address to say which layer broke. Both monitors call it —
`checkip.sh` on every `error` result, the web monitor only on the third
consecutive failure, since it costs ~10s and would otherwise stall the loop.

## Configuration

`~/.vpn_config.conf` takes precedence over `./vpn_config.conf`; both paths use
that search order. `vpn_config.conf` is gitignored (local edits never show up
as diffs); `vpn_config.conf.example` is the tracked template — copy it to
either path to use it. **Several keys in it are read by nothing**
(`SETUP_KILLSWITCH`, `PREVENT_DNS_LEAK`, `DISABLE_IPV6`,
`BIND_TO_VPN_INTERFACE`, `DEFAULT_VIDEO_DEST`, `VPN_HOME`) — see `TODO.md`.
`SETUP_KILLSWITCH=false` in particular is a leftover from the iptables era and
describes the opposite of current behaviour: the kill switch is mandatory.

Live keys: `FAST_CHECK_INTERVAL`, `IP_CHECK_INTERVAL`, `MAX_STARTUP_ATTEMPTS`,
`MAX_SESSIONS`, `PID_DIR`, `LOG_DIR`, `QBT_SAVE_PATH`,
`QBT_MAX_ACTIVE_DOWNLOADS`, `QBT_AUTO_REMOVE`, `QBT_AUTO_REMOVE_INTERVAL`,
`LAN_CIDRS`, and `QBT_WEBUI_USER` / `QBT_WEBUI_PASS` (web path; the fallback
login when the localhost API path is refused).

Live with limits:

- `VPN_CLIENT_HOME`, `VPN_LOG_FILE` — read by `startvpn.sh` only.
  `ufw_killswitch.sh` and the web app hardcode `/etc/openvpn/client/` and
  `/var/log/openvpn.log`, so changing `VPN_CLIENT_HOME` makes the CLI dial one
  `.ovpn` while its kill switch whitelists another (`TODO.md`).
- `BACKUP_DIR` — only `mkdir`ed by `stopvpn.sh`. The DNS backup always lives
  in `~/.vpn_backups` (`monitor.py`, `stop_web.sh`, `remove_killswitch.sh`).
- `LAN_CIDRS` — read by `ufw_killswitch.sh` under `sudo`, where `$HOME` is
  `/root`, so only the checkout's `./vpn_config.conf` counts for it.
- `QBT_STOP_GRACE` — not in the example file, but the bash scripts source the
  config first, so a value there overrides the 30s grace. It must not be set
  lower (see invariant 0).
- `BIND_HOST`, `PORT`, `HOME_IP`, `ACCESS_LOG` — `start_web.sh` sources the
  config and passes these through to the web app.

`FAST_CHECK_INTERVAL` and `IP_CHECK_INTERVAL` are live for `checkip.sh` only.
The web monitor takes `fast_interval` / `ip_interval` from `/api/configure`,
i.e. the dashboard's Configuration panel (defaults 2 and 10 in `index.html`),
and never reads the config file for them.

## Logs

- `vpn_logs/session_<timestamp>.log` — one `checkip.sh` run; `latest.log`
  symlinks the newest; pruned to `MAX_SESSIONS`
- `vpn_logs/vpn.log` — `startvpn.sh` / `stopvpn.sh`; past 10 MB it is moved
  to `vpn.log.1` and gzipped to `vpn.log.1.gz`
- `/var/log/openvpn.log` — OpenVPN daemon
- `qbit.log` — qBittorrent stdout

The web app keeps its log in memory and streams it over SSE.

## Dependencies

`python3` (3.10+) and `python3-venv`; `openvpn`, `qbittorrent-nox`, `ufw`; and
`pgrep`, `ip`, `curl`, `ss`, `sudo`, `ping` (Stop All's sanity check),
`getent` (`ufw_killswitch.sh`) and `chattr` (web DNS pin).

`requests`, `flask` and `python-dotenv` are **not** system packages — they live
in `./.venv`, created by `setup_venv.sh` from `webapp/requirements.txt`. The
venv is created without `--system-site-packages` on purpose, so
`requirements.txt` is the one source of truth rather than the venv
half-inheriting apt's `python3-requests`. `webapp/app.py` imports
`python-dotenv` unconditionally, but `start_web.sh` only checks for `requests`
and `flask`.

## sudo requirements (web app)

The user running the web app needs passwordless sudo for OpenVPN, `pkill`,
`ufw`, both `ufw_*.sh` scripts, `sysctl`, the DNS tools (`chattr`, `cp`,
`tee`), and the `.ovpn` install and log tools (`mv`, `rm`, `chmod`, `chown`,
`cat /var/log/openvpn.log`). The full
`/etc/sudoers.d/vpn-webapp` template lives in **INSTALL.md** — keep it there,
not duplicated here, and adjust the two `bash` paths to this checkout.

Without the `ufw` and `bash` entries, `setup_killswitch()` fails and
`check_killswitch_active()` returns `False`, so qBittorrent is refused. A
monitor started anyway gets `"unknown"` from every probe and fail-stops after
`KILLSWITCH_MAX_UNKNOWN` slow-tier checks (~30s).

## Binding qBittorrent to the tunnel

**Whether the config file does this depends on the qBittorrent version.**

- **4.2.5: it does not.** Values written to `Session\Interface`,
  `Session\InterfaceAddress` and `Session\Port` are *preserved in the file* but
  never applied. The client reports `current_network_interface = ''`, picks a
  random listen port, and listens on every address. This was silently true for
  a long stretch of the project — the kill switch was the only layer actually
  working, and the UFW rules for the configured peer port never matched the
  port in use.
- **5.1.0 (Debian trixie's `5.1.0-2`, the version on the Pi now): it does.**
  Re-checked 2026-11-06 with a throwaway `--profile` holding only
  `Session\Interface=lo`, `Session\InterfaceAddress=127.0.0.1` and
  `Session\Port=46991` (no torrents, DHT/PeX/LSD/UPnP off): the API reported
  `lo` / `127.0.0.1` / `46991`, and `ss` showed the peer sockets on
  `127.0.0.1%lo:46991` only — nothing on `0.0.0.0`. Tested with `lo`, not
  `tun0`; the mechanism is the same.

On 5.1.0 that means the CLI path (`checkip.sh`, which writes the keys via
`qbt_config.py` but never calls the API) is bound too, which it never was on
4.2.5. It still does not *verify* the bind the way the web path does.

`apply_tunnel_bind()` in `webapp/monitor.py` sets it over the WebUI API
(`/api/v2/app/setPreferences`) after startup, then **reads the preferences back
and compares** — a 200 means the request was accepted, not that the bind took,
which is exactly how the file approach failed unnoticed. Auth tries the
unauthenticated localhost path first (`WebUI\LocalHostAuth=false`) and falls
back to `QBT_WEBUI_USER` / `QBT_WEBUI_PASS` from `vpn_config.conf`. If the bind
cannot be applied and confirmed over the API, qBittorrent is stopped. (The
socket check that follows is softer — see "Verifying the tunnel bind".)

Keep `apply_tunnel_bind()` even though 5.1.0 honours the file. Its job is
the read-back, not only the write: an older client, a package downgrade, or a
config that qBittorrent rewrote on exit would otherwise go unnoticed, exactly
as the 4.2.5 failure did. Writing the keys is still not the same as having
confirmed the bind.

### Verifying the tunnel bind

`verify_tunnel_bind()` checks **only the BitTorrent peer port** (`Session\Port`,
via `_qbt_peer_port()`). qBittorrent has two listeners and they have opposite
requirements:

- `Session\Port` — peer traffic, **must** be on the tun0 address. 19806 in the
  seed config and the UFW rules, but `qbt_config.py` does not own it, so read
  the live file: on 2026-11-16 the client was on 19917, with UFW still opening
  19806.
- `WebUI\Port` (8080) with `WebUI\Address=*` — the dashboard, **correctly** on
  `0.0.0.0` so it is reachable over the LAN.

Judging every qbittorrent socket flags the healthy WebUI listener and kills a
correctly bound client (2026-08-14 11:18: config applied and bound to
10.211.1.225, killed 0.5s later anyway).

The probe is tri-state for the same reason as the kill-switch one. libtorrent
opens its peer socket seconds after the process starts, so a socket that is not
there yet is `"unknown"` and gets retried for `QBT_BIND_CONFIRM`; only a socket
that is open on the wrong address is `"unbound"`. Absent is not the same as
wrong. If it is still `"unknown"` when `QBT_BIND_CONFIRM` runs out, the client
is **kept** with a WARNING ("Could not confirm the tunnel bind"); only
`"unbound"` stops it. With no `Session\Port` in the live file the probe stays
`"unknown"` permanently, while `apply_tunnel_bind()` falls back to 19806.

## Auto-removing finished torrents (web path only)

`webapp/torrent_cleanup.py` runs one background thread, started once from
`app.py`'s `__main__` block (never at import, so tests get no live poller).
Every `QBT_AUTO_REMOVE_INTERVAL` seconds, when `QBT_AUTO_REMOVE` is true, it
lists `filter=completed` torrents over the WebUI API and removes each with
`deleteFiles=false`, one per call, logging `Removed torrent (files kept):
<name>`. Both keys are re-read every cycle.

- **`deleteFiles` is hardcoded `"false"`.** No setting may change it.
- States `moving`, `checkingUP` and `checkingResumeData` are skipped for a
  later cycle, and `progress < 1` is never removed whatever the filter says.
- It goes through the module-level `qbt_api()` in `monitor.py` (lifted from
  `VPNMonitor._qbt_api`, which is now a wrapper), because it must work while
  `monitor` is `None`. It logs to the current monitor's dashboard log, or
  stdout when none exists yet.
- Silent while `qbittorrent-nox` is not running. When it is running but the
  API fails, one WARNING after `OUTAGE_GRACE_CYCLES` (2) consecutive failures
  — the WebUI is briefly unreachable after every launch — and one line on
  recovery. A client stopping mid-outage clears it silently.
- It touches nothing safety-relevant: localhost only, no tunnel, kill-switch
  or `qBittorrent.conf` changes.

## Web UI step ordering

The web UI has four separate steps: config, VPN, monitor, qBittorrent. Starting
the VPN starts **only** the VPN — it does not chain into the monitor or the
client. That is deliberate; an earlier revision chained all three and it took
the ordering away from the operator. The safety that chaining provided lives in
`torrent_start_blocked()`'s monitor-running check instead. The CLI path does
still chain (`startvpn.sh` → `checkip.sh` → qBittorrent), because it is one
foreground session the operator is watching.

Start order is VPN -> monitor -> qBittorrent; stop order is the reverse, and a
layer may only be stopped once everything above it is already stopped. This is
enforced in two places, and both are required:

- `applyButtonState()` in `templates/index.html` disables the buttons and puts
  the reason in the tooltip.
- `_ordering_violation()` in `app.py` returns 409 on `/api/vpn/start`,
  `/api/vpn/stop`, `/api/stop` and `/api/reconnect`. `/api/configure` runs the
  `configure` check — `monitor_stop`'s qBittorrent rule, because it replaces
  (and so stops) the monitor, plus a start-in-progress rule.
- **While a VPN start is in progress** (`vpn_starting`), `/api/vpn/stop`,
  `/api/stop-all`, `/api/reconnect`, `/api/configure` and both `.ovpn`
  download/upload routes return 409. The retry loop would otherwise re-apply
  the kill switch and relaunch OpenVPN behind a Stop VPN or Stop All, or race a
  config install that deletes the old `.ovpn` first. Cancel & Reset is the way
  out of that state.

Start VPN is refused while qBittorrent is running, not only while OpenVPN is.
It reapplies the kill switch, and see invariant 2 for why that must never
happen under a live client — reachable after a fail-stop that halted with the
client still up.

The server check is the real control. A disabled button is a hint that curl, a
stale tab, or a state change between 3s status polls all bypass.

## File organizer

Four steps: scan -> rename -> move -> delete. Rename and Move both unlock after
a scan — renaming is optional — and Delete unlocks only once a move job reports
`complete`.

There are **two destinations, Movies and TV**, mirroring `organize.py`'s
interactive prompt, and every scanned row is tagged with one of them (or Skip).
`/api/files/move` takes a `destinations` map of label -> folder plus a `dest`
label per operation, and resolves every path against that map: an operation can
only land in a folder the request declared up front, so a crafted `dest` cannot
write outside the chosen roots. The older single `output_dir` form is still
accepted and becomes the label `output`. Rows set to Skip are simply left out
of the operations list, which is also what keeps their source folders out of
step 4 — the delete step only visits folders the job reported as `moved`.

An unset destination is rejected on the **raw string, before `os.path.realpath`**.
`realpath("")` returns the process's working directory rather than `""`, so a
blank folder box used to resolve to wherever the web app was started from — the
repo checkout — and files were moved into it while the job reported success.

**A destination may sit inside the source tree.** Filing `/mnt/media` into
`/mnt/media/Movies` is the normal library layout, and refusing it made the move
step unusable for exactly the arrangement most people have. Only a destination
*equal to* the source is refused, because `dst` would equal `src` for every file
at the root (and `/`, which is treated as unset). The nesting was never the
hazard — the delete step was, and three guards address it directly. Keep all
three; each one alone is insufficient:

1. `scan_directory(exclude_paths=...)` keeps the destinations out of the walk,
   so an already-filed library never enters the operation list. Matched **by
   path, not by basename** — excluding `Movies` by name would drop every
   unrelated folder sharing it.
2. `_plan()` refuses a source already inside a destination
   (`Already in the '<label>' folder`). Without it a rescan re-files the
   library, which marks the destination as a `moved` source folder.
3. `cleanup_source(..., exclude_roots=dest_roots)` never descends into a
   destination root, whatever the results list claims. This one lives in
   `cleanup_source()` and not in its caller, and that placement is the point:
   `files_cleanup()` only sees the *source folder* of each moved file, and can
   therefore only reject a folder **inside** a destination. A source folder is
   just as often an **ancestor** of one — source `/mnt/media`, Movies
   `/mnt/media/Library/Movies`, a scanned file at `/mnt/media/Library/film.mkv`
   — which passes the caller's check and then walks straight down into the
   library. Guards 1 and 2 do not help: they keep destination files from being
   *scanned and moved*, not a parent folder from being *cleaned*.

The thing being protected: `cleanup_source()` deletes a source folder and
*everything* in it, so walking a destination would delete the library itself.

`dest_roots` is every Movies/TV folder the operator has **configured**, not
just the ones the job used. The page sends both as `protect`, stored on the job
as `protected`. `destinations` only carries labels some row is tagged with, so
a movies-only job used to leave the TV library unprotected whenever a cleaned
folder was an ancestor of it.

The move job reports `done_bytes`/`total_bytes` **and** `current_bytes`/
`current_total`/`done_files`/`total_files`, because the UI draws two bars. On a
single 20GB file the overall bar does not move for several minutes, which reads
as a hang; the per-file bar is what shows it is alive.

Job records are mirrored to `organizer_jobs.json` (gitignored; override with
`ORGANIZER_JOBS_FILE`) so a move outlives the browser tab and the web app.
`GET /api/files/move` lists them newest first and the page reattaches to a
running one on load — before that the job id lived only in a JavaScript
variable, so a reload during a 20GB copy left the copy running with nothing
able to see it and step 4 permanently locked. Polls read the in-memory
`_jobs`; the file is for `_load_jobs()` at the next start. Writes happen per
file, not per chunk, and go through a temp file plus `os.replace` so a crash
mid-write never leaves `_load_jobs()` a half-written record.

A job ends in one of three states, and `state == "complete"` is what unlocks
step 4 — so it has to mean something:

- **`interrupted`** — still marked `running` at load time, so its copy thread
  died with the old process. Never silently promoted to `complete`; the
  operator rescans and moves again. Files that finished had their source
  removed, so the rescan simply no longer lists them. The file that was
  mid-copy left a truncated destination behind, and the retry reports
  "Destination exists with different size" until it is deleted by hand — an
  open gap (`TODO.md`).
- **`failed`** — at least one file errored and none moved (skipped duplicates
  do not count either way). It used to report `complete` regardless, so a job
  that moved nothing presented as a success with a live Delete button.
  `/api/files/cleanup` returns 409 on it.
- **`complete`** — everything else: at least one file moved, or nothing
  errored. A *partial* success stays `complete` on purpose: the files that did
  move are real, and cleanup only ever visits folders reported as `moved`. A
  job whose files were all skipped is also `complete`; cleanup then answers
  "Nothing was moved".

The copy is deliberately in-process rather than `rsync`: `move_file()` verifies
the destination size before unlinking the source, and that verification is what
step 4 is gated on. Shelling out to `rsync` would mean parsing its progress
output and trusting its exit status for the same guarantee.

`move_file()` cannot use `os.rename` alone: the output folder is often on a
different mount from the source and rename fails with EXDEV across filesystems.
It may equally be on the *same* mount, nested in the source — both layouts are
supported, and `os.rename` is still tried first. The fallback copies, fsyncs,
verifies the destination size, and only then unlinks the source — so a failed
or partial copy leaves the source intact. That verification is what makes the
delete step safe, and it is why the delete step is gated on the move job
reporting `state == "complete"` rather than on the request having returned.

`scan_directory(skip_junk=True)` is what the junk definition (`_JUNK_EXTS`,
`_JUNK_DIRS`, `_JUNK_NAME_RE`) actually decides: when the scan picked up
`Sample/sample.mkv`, the move put a 30-second sample in the output folder.
Anything the scan returns must never be classified as junk.
`cleanup_source()` now uses it only to label what it deleted.

`cleanup_source()` never touches the source root itself and refuses any path
outside it. Within that, **once a video has moved out of a folder, the whole
folder goes** — subtitles, `.nfo`, artwork, unrelated files, and any video
still in it, including one whose copy errored, a type the scan does not know
(`.ts`, `.iso`), or a half-finished `.!qB` download. That is the operator's
explicit choice (2026-09-23), made knowing an unmoved video there is lost. Do
not reintroduce content-based keeps without asking. What stays is structural
only: the source root, destinations (guard 3), and symlink targets — links are
unlinked, never followed. There is deliberately **no confirmation prompt**:
the operator tried one and asked for it to go.

Note what "folder" means: the parent directory of each moved file **before
step 2 touched it**. The rename step flattens a subfolder file to the source
root by default (the "flatten" box is pre-ticked), so at move time its parent
is the root, which cleanup never removes. `files_organize()` therefore records
each flattened file's release folder in `_flattened` (server-side, in memory),
the move job copies it onto the result as `from_folder`, and
`files_cleanup()` cleans that folder too. Until 2026-09-23 it did not, so with
the default settings Delete never removed a single release folder. The client
cannot supply `from_folder`; after a web-app restart a flattened file's
folder is simply left alone.

For a torrent saved in its own release folder that folder is the release
folder; for a file sitting in a shared `Downloads/` subfolder of the source,
it is all of `Downloads/`.

`_jobs` is module-level and the copy runs on a daemon thread that goes on
calling `_save_jobs()` after the test that started it returns.
`tests/test_organizer_move.py` therefore points `_JOBS_FILE` at a temp path for
the whole **session**, as well as per test: a per-test `monkeypatch` alone is
undone at teardown and the still-running thread's next write then lands in the
repo's real `organizer_jobs.json`. The per-test fixture also clears `_jobs`,
without which `_save_jobs()` rewrites every job from every earlier test on each
file copied and the suite eventually times itself out.

The folder browser (`/api/files/browse`) intentionally browses anywhere the web
app user can read — the user chose that over an allowlist. It is still behind
`VPN_API_TOKEN`; do not add a path that skips `_auth()`.

## Notes for changes

- **`vpn_config.conf` is `source`d — by `ufw_killswitch.sh` as root.** Every
  writer must single-quote with `'\''` escaping: `persist_config_value` in
  `startvpn.sh`, and `write_config_value()` in `webapp/monitor.py`, which also
  refuses control characters. The Python writer used `KEY="value"` until
  2026-09-23, so a web-UI save path of `$(cmd)` ran as root, and one with `"`
  plus a newline could append `LAN_CIDRS="0.0.0.0/0"`. Readers go through
  `qbt_config.parse_shell_value()` (shlex), which undoes that quoting and drops
  a trailing `# comment`.

- `--script-security 0` is intentional, on **both** paths, and must come
  after `--config` so it overrides the `.ovpn`. `startvpn.sh` lost it in
  `cf7ca2d` and ran any `up` line in a downloaded config as root until
  2026-09-23. Commit `4c165a2` claimed it breaks the
  tunnel; the confirmed-working tree still contains it, so the theory does not
  hold. On OpenVPN 2.6 interface setup goes through netlink, not external `ip`
  calls. Keep it.
- `--pull-filter ignore ping-restart` is what makes `--ping-exit 60` real, on
  **both** paths. VPN Gate servers push `ping 3, ping-restart 10`; OpenVPN
  keeps only one of `ping-exit`/`ping-restart`, and the pushed one arrives
  last. Without the filter OpenVPN reconnects silently after 10s of silence,
  and the `.ovpn`'s `persist-tun` holds tun0 and its route up throughout, so
  no fast-tier check sees it — the reconnect loop the fail-stop design rules
  out, happening underneath it. Found in a `PUSH_REPLY` on 2026-11-18.
- The web path stops OpenVPN with `pkill -x openvpn`, as the CLI always did.
  `pkill -f openvpn` also signalled anything mentioning it, e.g.
  `tail -f /var/log/openvpn.log` or an editor on a `.ovpn`.
- `--remote-cert-tls server --verify-x509-name opengw.net name`, on **both**
  paths. A VPN Gate `.ovpn` trusts ISRG Root X1 alone, so without the name
  check any Let's Encrypt certificate for any domain passes as the server;
  `--remote-cert-tls` by itself does not help, since every Let's Encrypt
  certificate is a server certificate. Use the exact `name` form, never
  `name-prefix` — `opengw.net.attacker.example` is one free certificate away.
  It stops strangers, not other VPN Gate operators, who presumably hold the
  same certificate.
- `--user nobody --group nogroup` drops root after setup, on **both** paths:
  these are volunteer servers. OpenVPN 2.6 keeps `CAP_NET_ADMIN` across the
  drop, so it still removes its routes, tun0 address and host route on exit —
  confirmed on hardware 2026-11-18: no errors, and `ip route` back to the LAN
  default only. The drop is delayed until after `PUSH_REPLY` (`UID set to
  nobody` follows the push in the log); that is OpenVPN's normal behaviour for
  a pulling client.
- **Every external-IP lookup and every local WebUI call ignores proxy
  variables** via `trust_env = False` — `direct_session()` in
  `webapp/monitor.py`, the same two lines in `vpn_active.py`. Not
  `proxies={"http": None, "https": None}`: that covers the first request only,
  and on a redirect `requests` re-reads `HTTP(S)_PROXY` and sends the follow-up
  through the proxy (tested against 2.34.2; `TestDirectSession` proves it with
  local servers). Through a proxy the leak check measures the proxy's exit IP
  and passes while traffic is on the ISP link. The `.ovpn` fetch keeps
  `proxies=None` safely because it follows redirects itself
  (`allow_redirects=False`).
- Leak detection in both paths rests on `external_ip != home_ip`. If the ISP
  rotates the home address mid-session, neither monitor notices a later drop.
  Fixing that properly means asserting the exit IP *matches the VPN server*, a
  design change rather than a patch.
- The `.ovpn` fetch has an SSRF guard (HTTPS only, private/reserved addresses
  rejected, DNS pinned, proxies disabled, redirects re-validated, 1 MB cap). Do
  not loosen it for convenience. `startvpn.sh --ovpn-url` has the bash
  equivalent — `validate_url()` requires `https://`, `reject_private_host()`
  refuses a host resolving outside global address space, and the `curl` call
  pins the scheme across redirects with a 1 MB cap and a `remote`-line check on
  the payload. It is weaker than the web path in one respect: the name is
  resolved for the check and again by `curl`, so it is a check, not a pin. It is
  *stricter* in another: `is_global` also rejects CGNAT `100.64.0.0/10`, which
  the web path's private/reserved test lets through (`TODO.md`). This URL
  decides which server the tunnel terminates at *and* which endpoint
  `ufw_killswitch.sh` whitelists, so it accepted plain `http://` for far too
  long.
- `ufw_killswitch.sh` and `ufw_base.sh` **verify what they applied and exit
  non-zero if it did not take.** Every `ufw` call in both is silenced and
  unchecked, and both scripts used to end on an `echo`, so they exited 0
  unconditionally — while `startvpn.sh`'s `KS_RC` and `monitor.py`'s
  `setup_killswitch()` both read that status as proof the kill switch was up.
  A failed `default deny outgoing` followed by a successful `enable` produced a
  live firewall with outgoing **allowed**, reported as ACTIVE. Keep the
  `ufw status verbose` assertions at the end of both.
- `organize.py` (the CLI organizer) has the web path's guard 3, not guards 1 and
  2 (`TODO.md`): `_touches_destination()` refuses to `rmtree` a folder that is,
  contains, or sits inside a Movies/TV destination — with the nested library
  layout above, that folder *is* the library it just filed into. The delete
  prompt also never defaults to yes, and counts every surviving file rather than
  only the videos that were skipped, so subtitles and artwork are no longer
  deleted unmentioned. `_dest_dir_prompt()` rejects a blank folder on the raw
  string, for the same `realpath("") == cwd` reason as the web path.
