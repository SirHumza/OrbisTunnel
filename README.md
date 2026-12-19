# OrbisTunnel

Tailscale on a jailbroken PS4. OrbisTunnel runs Tailscale entirely in
userspace (`tsnet` + netstack), so the console joins your tailnet without a
tun/tap device. It stays resident as a low-priority daemon and forwards
tailnet TCP connections and selected UDP ports to services listening on the
console.

> **Unofficial and experimental.** Not affiliated with or endorsed by
> Tailscale Inc. or Sony. It runs homebrew with full privileges on a
> jailbroken console; use at your own risk.
>
> **Verified on PS4 firmware 9.00 (GoldHEN) only.** See
> [Verification](#verification).

## Features

- **Tailnet node on PS4** using real Tailscale userspace networking
  (`tailscale.com/tsnet`), with a stable `100.x` address and MagicDNS name.
- **Inbound TCP forwarding**: every TCP port listening on the console is
  reachable at the PS4's tailnet address or MagicDNS name.
- **Inbound UDP forwarding**: configurable ports listened on the tailnet
  address and relayed to `127.0.0.1` (default: Remote Play
  `9295, 9296, 9297, 9302`).
- **Outbound forwards**: relay a localhost TCP/UDP port on the console to a
  tailnet host, for apps that cannot speak tailnet addresses themselves.
- **Status page and JSON API** on `:8888` with login, settings, config,
  diagnostics, logs, and graceful stop (`/api/quit`).
- **Headless auth key + persistent login** in `/data/tailscale/`; no browser
  step is needed when `authKey` is configured.
- **Safe restart**: a lock file prevents duplicate daemons; starting the
  payload again stops the old instance and reuses the login and settings.
- **PS4-friendly resources**: `GOMAXPROCS=4`, `GOGC=50`,
  `GOMEMLIMIT=128MiB`, lowest scheduling priority by default. No busy-spin
  threads.
- **Taildrop receive**, optional outbound HTTP proxy, and optional update
  notification checks (off by default).

## Requirements

- Jailbroken PS4 with GoldHEN (verified on firmware **9.00**).
- An ELF loader that accepts the `file:/path` command on TCP port `9021`
  (GoldHEN / elfldr as used on the test console).
- A Tailscale account and either a reusable auth key or a browser to
  complete login.
- Optional: GoldHEN FTP server on port `2121` to copy files and read logs.

## Install

Release files:

- `orbistunnel.elf` — small PS4 launcher, loaded by the ELF loader.
- `orbistunnel.go` — multi-megabyte Go PIE image loaded by the launcher from
  `/data/tailscale/orbistunnel.go`.

1. Copy both files to `/data/tailscale/` on the console (GoldHEN FTP on port
   2121, USB, or your payload manager):

   ```bash
   # example with curl over GoldHEN FTP
   curl -T orbistunnel.elf --user anonymous: ftp://<ps4-lan-ip>:2121/data/tailscale/orbistunnel.elf
   curl -T orbistunnel.go  --user anonymous: ftp://<ps4-lan-ip>:2121/data/tailscale/orbistunnel.go
   ```

2. Create `/data/tailscale/config.json` with your settings. Only `authKey`
   is required for headless login; everything else has defaults:

   ```json
   {
     "hostname": "ps4",
     "webAddr": ":8888",
     "authKey": "tskey-auth-REPLACE_ME",
     "udpPorts": [9295, 9296, 9297, 9302],
     "acceptRoutes": false,
     "priority": "low",
     "checkUpdates": false
   }
   ```

   Keep this file private (`0600`); it contains the auth key. If you omit
   `authKey`, open the status page and log in with the link/QR code.

3. Start the payload by telling the ELF loader on port 9021 to load the
   launcher:

   ```bash
   python3 - <<'EOF'
   import socket
   s = socket.create_connection(("<ps4-lan-ip>", 9021), 5)
   s.sendall(b"file:/data/tailscale/orbistunnel.elf\n")
   s.shutdown(socket.SHUT_WR)
   s.close()
   EOF
   ```

4. Open `http://<ps4-lan-ip>:8888/` on the LAN, or
   `http://<ps4-tailnet-ip>:8888/` from another tailnet device. Approve the
   console in the Tailscale admin console if your tailnet requires device
   approval.

5. Optional autostart: point GoldHEN AutoRun / your payload manager at
   `/data/tailscale/orbistunnel.elf`. Keep `orbistunnel.go` next to it; the
   launcher always reads `/data/tailscale/orbistunnel.go`.

### Updating

Replace both `orbistunnel.elf` and `orbistunnel.go` in `/data/tailscale/` and
start the launcher again. Settings and login state are preserved. Automatic
in-page installation is not part of the PS4 0.1.0 release; update checking
is off by default.

## Configuration

Settings live in `/data/tailscale/config.json` and can be edited on the
status page. Fields are optional unless noted.

| Field | Default | Meaning |
| --- | --- | --- |
| `hostname` | `"ps4"` | Node name on the tailnet and MagicDNS label. |
| `authKey` | empty | Reusable Tailscale auth key for headless login. Keep secret. |
| `webAddr` | `":8888"` | Status page listen address. |
| `passwordHash` | empty | Hashed status-page password; set from the page. |
| `httpProxyAddr` | empty | Optional local outbound HTTP proxy listen address; disabled when empty. |
| `controlURL` | empty | Alternate coordination server. |
| `listenPort` | `0` | Fixed WireGuard UDP port; `0` picks one at start. |
| `staticEndpoints` | empty | Extra public `ip:port` endpoints for direct connections behind NAT. |
| `acceptRoutes` | `false` | Use subnet routes advertised by other tailnet devices. |
| `sunshineHosts` | empty | Sunshine hosts (Tailscale addresses) to relay from localhost. |
| `forwards` | empty | Extra localhost→tailnet TCP/UDP forwards. |
| `udpPorts` | `[9295,9296,9297,9302]` | Console UDP ports reachable from the tailnet; `[]` disables inbound UDP. |
| `blockedPorts` | empty | Local TCP ports never exposed to the tailnet. |
| `allowFrom` | `"all"` | `"own"` restricts access to devices owned by the same user. |
| `receiveDir` | `"/data/tailscale/received"` | Taildrop receive folder. |
| `priority` | `"low"` | `"low"` or `"high"` scheduling class; applied at start. |
| `checkUpdates` | `false` | Periodically check GitHub for a newer release. |
| `verbose` | `false` | Include Tailscale's verbose log in the main log. |

Runtime files under `/data/tailscale/`:

| Path | Purpose |
| --- | --- |
| `config.json` | Settings and auth key. |
| `state/` | Tailscale login and tsnet state. |
| `tailscale.log` | Main daemon log. |
| `tailscale-debug.log` | Tailscale debug log. |
| `launcher.log` | Launcher/PID/lock messages and early runtime errors. |
| `tailscale.pid` | PID file, held under an exclusive `flock` for the process lifetime. |
| `received/` | Files received via Taildrop. |

## Status page and API

The web UI is served at `http://<console>:8888/`.

- `GET /api/ping` — liveness and version, no auth.
- `GET /api/status` — state, addresses, peers, forwards, ports, uptime.
- `GET /api/config` / `POST /api/config` — read/save settings.
- `POST /api/quit` — graceful shutdown (also used by restart/dedupe).
- `GET /api/diagnostics`, `/api/logs`, `/api/files` — diagnostics and files.

State-changing requests require the header `X-OrbisTunnel: 1`. When a
password is set, requests from other hosts need a valid session cookie.
Never paste your `config.json` or auth key into a public issue/report.

## Remote Play

The default UDP list is the PS4 Remote Play set (`9295`, `9296`, `9297`,
`9302`), while TCP `9295` is forwarded by the generic TCP handler.

1. On the PS4, enable **Remote Play** (Settings → Remote Play Connection
   Settings) and log in to PSN if required.
2. Register your Remote Play client with the console; the easiest way is on
   the same LAN first.
3. In the client, add the console manually using its tailnet IP or MagicDNS
   name and connect from any device on your tailnet.

If Remote Play works on the LAN but not through the tailnet, check
`/data/tailscale/tailscale.log` for `forward ... -> localhost:9295` and
confirm the UDP ports are listed in `/api/status`.

## Security notes

- By default the status page has **no password**; anyone who can reach port
  `8888` on the LAN or tailnet can open it. Set a password under Settings.
- All TCP ports listening on the console become reachable from the tailnet,
  including the ELF loader (`9021`) and FTP (`2121`). Use
  `blockedPorts` and Tailscale ACLs, or set `allowFrom: "own"`.
- The web UI is plain HTTP on the LAN; the password is not encrypted there.
  Over Tailscale, traffic is encrypted by WireGuard.
- The auth key and login state are stored in `/data/tailscale/`; protect that
  folder and never commit it.

## Verification

Verified on **PS4 firmware 9.00 with GoldHEN** on 2026-12-19:

- Payload launch (`elfldr:9021`), headless login, stable tailnet `100.x`
  address, and MagicDNS name.
- Tailnet HTTP status/API (`8888`), FTP (`2121`), Remote Play TCP (`9295`),
  and TCP forward to a temporary localhost listener (`9090`).
- Tailnet UDP round-trips for `9295`, `9296`, `9297`, and `9302` to a
  temporary localhost echo listener.
- Config save/restore and `/api/quit` graceful shutdown over the tailnet,
  followed by relaunch; lock-file restart/dedupe tested.
- Process monitor: 9 threads, ~60–65 MB RSS, sleeping state, no pending
  signals; `GOMAXPROCS=4`, `GOGC=50`, `GOMEMLIMIT=128MiB`.
- Actual Remote Play video session could not be completed on the test
  console because its Remote Play service did not return a session ID even
  over LAN; the tailnet transport to TCP/UDP 9295–9297/9302 was verified
  separately. Enable Remote Play on the console before testing Chiaki.

Not verified: other PS4 firmware versions, other jailbreaks, other Remote
Play clients.

## Building

See [docs/BUILDING.md](docs/BUILDING.md). The Go toolchain patch is in
[patches/go1.27.1-orbistunnel.patch](patches/go1.27.1-orbistunnel.patch).
Architecture notes are in [docs/TECHNICAL.md](docs/TECHNICAL.md).

## Credits

- [Tailscale](https://github.com/tailscale/tailscale) — `tsnet` and the
  Tailscale client code.
- John Törnblom's [ps4-payload-sdk](https://github.com/ps4-payload-dev/sdk)
  and [elfldr](https://github.com/ps4-payload-dev/elfldr).
- [holdmysocks/ps5-tailscale](https://github.com/holdmysocks/ps5-tailscale)
  — inspiration for running Tailscale as a userspace payload and the
  status-page design. This is a separate PS4 project, not a fork.

## License

GNU General Public License v3.0 or later — see [LICENSE](LICENSE).
OrbisTunnel links GPL-licensed ps4-payload-sdk startup code. Tailscale is
BSD-3-Clause; its dependencies keep their own licenses.
"Tailscale" is a trademark of Tailscale Inc. "PlayStation" and "PS4" are
trademarks of Sony Interactive Entertainment Inc.
