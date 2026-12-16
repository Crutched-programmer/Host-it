# WakeNode

> A Wake-on-LAN power manager for your Host-it server. Register every machine on your LAN once, then wake any of them from a dashboard or a one-line CLI command, without walking to the machine.

## The Problem It Solves

The whole point of Host-it is old hardware switched off when not needed, but nothing in the stack can turn a machine back on. Uptime-Board can tell you a service is down because its host is off; it cannot press the power button for you. Magic packets are usually fired by hand with `wakeonlan` one-liners, which means digging the MAC address out of `arp` every time. WakeNode keeps a persistent registry of your machines (name, MAC, IP), sends wake-on-LAN magic packets from the web dashboard or CLI, and shows which devices are currently up via ping. NetWatch tells you what is on the network; WakeNode changes it.

## Features

- One-click wake from the LAN dashboard
- CLI: `python3 wakenode.py wake <name-or-MAC>` works without the dashboard running
- Persistent device registry (name, MAC, IP, note) saved to JSON
- Magic packets sent to the LAN broadcast address and to the device's IP
- Live up/down status per device via one-ping checks, cached so the dashboard stays fast
- Add and remove devices from the web UI
- JSON API at `/api/devices` for other Host-it modules
- Pure Python standard library, single file

## Tech Stack

- Python 3.8+ (standard library only: `http.server`, `socket`, `subprocess`, `json`, `threading`)
- Wake-on-LAN magic packets over UDP (ports 7/9 convention)
- Ping-based status checks via `subprocess`
- Web dashboard on port 5600

## Requirements

```bash
python3 --version    # needs 3.8 or newer
ping -c 1 localhost  # ping must exist (it does on Linux/WSL)
```

On each machine you want to wake: Wake-on-LAN must be enabled in BIOS/UEFI (often called "Power On by PCI-E Device", "Resume by LAN" or "WOL") and, on Linux, the interface must allow it:

```bash
sudo ethtool eth0 | grep Wake-on    # want: Supports Wake-on: ...g  /  Wake-on: g
sudo ethtool -s eth0 wol g          # enable it if needed
```

## Code

Save as `wakenode.py`:

```python
#!/usr/bin/env python3
"""
WakeNode - Wake-on-LAN power manager for Host-it.
Stdlib only. Python 3.8+.
Dashboard on :5600, CLI for waking and listing devices.
"""

import json
import os
import re
import socket
import subprocess
import sys
import threading
import time
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import quote

# ----------------------- Things to customize -----------------------
WEB_HOST   = "0.0.0.0"          # dashboard bind address
WEB_PORT   = 5600               # dashboard port
WOL_PORT   = 9                  # UDP port for magic packets (7 or 9)
BROADCAST  = "255.255.255.255"  # LAN broadcast address
PING_ARGS  = ("-c", "1", "-W", "1")   # one ping, 1 s timeout (Linux/WSL)
STATUS_TTL = 15                 # seconds a ping result is reused
# -------------------------------------------------------------------

HERE = os.path.dirname(os.path.abspath(__file__))
STATE_FILE = os.path.join(HERE, "wakenode.json")

MAC_RE  = re.compile(r"^([0-9A-Fa-f]{2}[:-]){5}[0-9A-Fa-f]{2}$")
NAME_RE = re.compile(r"^[\w][\w .-]{0,31}$")

devices = []              # {"name": str, "mac": str, "ip": str, "note": str}
dev_lock = threading.Lock()
status_cache = {}         # name -> (expiry_epoch, True | False | None)


# ----------------------------- Registry ----------------------------

def load_state():
    global devices
    if os.path.exists(STATE_FILE):
        try:
            with open(STATE_FILE, encoding="utf-8") as f:
                devices = json.load(f)
        except (OSError, ValueError):
            devices = []


def save_state():
    with dev_lock:
        snapshot = json.dumps(devices, indent=2)
    tmp = STATE_FILE + ".tmp"
    try:
        with open(tmp, "w", encoding="utf-8") as f:
            f.write(snapshot)
        os.replace(tmp, STATE_FILE)
    except OSError as e:
        print(f"[wakenode] state save failed: {e}")


def find_device(key):
    """Match a registry entry by name or MAC (case-insensitive, - and : equal)."""
    k = key.strip().lower().replace("-", ":")
    if not k:
        return None
    with dev_lock:
        for d in devices:
            if d["name"].lower() == k or d["mac"].lower() == k:
                return dict(d)
    return None


def add_device(params):
    name = params.get("name", "").strip()
    mac = params.get("mac", "").strip().upper().replace("-", ":")
    ip = params.get("ip", "").strip()
    note = params.get("note", "").strip()
    if not (NAME_RE.match(name) and MAC_RE.match(mac)):
        print("[wakenode] add rejected: bad name or MAC")
        return
    with dev_lock:
        if any(d["name"].lower() == name.lower() or d["mac"] == mac for d in devices):
            return
        devices.append({"name": name, "mac": mac, "ip": ip, "note": note})
    save_state()
    print(f"[wakenode] added {name} ({mac})")


def remove_device(name):
    key = name.strip().lower()
    with dev_lock:
        before = len(devices)
        devices[:] = [d for d in devices if d["name"].lower() != key]
        removed = len(devices) != before
    if removed:
        status_cache.pop(key, None)
        save_state()
        print(f"[wakenode] removed {name}")


# ------------------------------ Waking -----------------------------

def wake(key):
    """Send magic packets for a registry name or raw MAC. Returns packets sent."""
    dev = find_device(key)
    if dev:
        mac = dev["mac"]
    elif MAC_RE.match(key.strip()):
        mac = key.strip().upper().replace("-", ":")
    else:
        return 0
    packet = b"\xff" * 6 + bytes.fromhex(mac.replace(":", "")) * 16
    targets = [BROADCAST]
    if dev and dev.get("ip"):
        targets.append(dev["ip"])
    sent = 0
    for addr in targets:
        s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
        try:
            s.setsockopt(socket.SOL_SOCKET, socket.SO_BROADCAST, 1)
            s.settimeout(2)
            s.sendto(packet, (addr, WOL_PORT))
            sent += 1
        except OSError:
            pass
        finally:
            s.close()
    return sent


# ----------------------------- Status ------------------------------

def is_up(ip):
    if not ip:
        return None
    try:
        r = subprocess.run(("ping",) + PING_ARGS + (ip,),
                           stdout=subprocess.DEVNULL,
                           stderr=subprocess.DEVNULL, timeout=3)
        return r.returncode == 0
    except Exception:
        return None


def device_status(name):
    """Cached ping result: True up, False down, None unknown."""
    key = name.strip().lower()
    now = time.time()
    hit = status_cache.get(key)
    if hit and hit[0] > now:
        return hit[1]
    dev = find_device(name)
    up = is_up(dev.get("ip")) if dev else None
    status_cache[key] = (now + STATUS_TTL, up)
    return up


# ---------------------------- Dashboard ----------------------------

def esc(s):
    return s.replace("&", "&amp;").replace("<", "&lt;").replace(">", "&gt;")


def render_dashboard():
    with dev_lock:
        devs = [dict(d) for d in devices]
    rows = ""
    for d in devs:
        up = device_status(d["name"])
        badge = ("<span class='up'>up</span>" if up is True else
                 "<span class='down'>down</span>" if up is False else
                 "<span class='unk'>?</span>")
        n = quote(d["name"])
        rows += (f"<tr><td>{esc(d['name'])}</td><td class='mono'>{esc(d['mac'])}</td>"
                 f"<td class='mono'>{esc(d.get('ip') or '-')}</td><td>{badge}</td>"
                 f"<td><a href='/wake?name={n}'>wake</a> | "
                 f"<a href='/remove?name={n}'>remove</a></td></tr>")
    rows = rows or "<tr><td colspan='5'>no devices yet - add one below</td></tr>"
    return f"""<!doctype html><html><head><meta charset="utf-8">
<title>WakeNode</title><meta name="viewport" content="width=device-width,initial-scale=1">
<style>
body{{font-family:monospace;margin:2rem;max-width:760px;background:#111;color:#ddd}}
h1{{color:#fc0}} table{{width:100%;border-collapse:collapse;margin-top:1rem}}
td,th{{padding:6px 8px;border-bottom:1px solid #333;text-align:left}}
.mono{{color:#9ad}} .up{{color:#6f6}} .down{{color:#f66}} .unk{{color:#888}}
form,input,button{{font-family:inherit}} input{{background:#222;color:#ddd;border:1px solid #444;padding:4px}}
a{{color:#fc0}} small{{color:#888}}
</style></head><body>
<h1>WakeNode</h1>
<p><small>{len(devs)} devices | magic packets to UDP {WOL_PORT}</small></p>
<table><tr><th>name</th><th>mac</th><th>ip</th><th>status</th><th>actions</th></tr>{rows}</table>
<h2>Add device</h2>
<form action="/add">
<input name="name" placeholder="name e.g. oldpc" required>
<input name="mac" placeholder="AA:BB:CC:DD:EE:FF" required>
<input name="ip" placeholder="192.168.1.50 (optional)">
<input name="note" placeholder="note (optional)">
<button>Add</button></form>
<p><a href="/api/devices">devices json</a></p>
</body></html>"""


def api_payload():
    with dev_lock:
        devs = [dict(d) for d in devices]
    for d in devs:
        up = device_status(d["name"])
        d["status"] = "up" if up else ("down" if up is False else "unknown")
    return {"devices": devs}


class WebHandler(BaseHTTPRequestHandler):
    def log_message(self, fmt, *args):
        pass

    def do_GET(self):
        path, _, query = self.path.partition("?")
        params = dict(p.split("=", 1) for p in query.split("&") if "=" in p)
        if path == "/wake":
            dev = find_device(params.get("name", ""))
            if dev:
                wake(dev["name"])
                print(f"[wakenode] wake sent to {dev['name']} ({dev['mac']})")
            self.redirect("/")
        elif path == "/remove":
            remove_device(params.get("name", ""))
            self.redirect("/")
        elif path == "/add":
            add_device(params)
            self.redirect("/")
        elif path == "/api/devices":
            self.send_json(api_payload())
        else:
            self.send_html(render_dashboard())

    def send_html(self, body):
        raw = body.encode("utf-8")
        self.send_response(200)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        self.send_header("Content-Length", str(len(raw)))
        self.end_headers()
        self.wfile.write(raw)

    def send_json(self, obj):
        raw = json.dumps(obj).encode("utf-8")
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(raw)))
        self.end_headers()
        self.wfile.write(raw)

    def redirect(self, to):
        self.send_response(302)
        self.send_header("Location", to)
        self.end_headers()


# ------------------------------- CLI -------------------------------

def cli(args):
    cmd = args[0]
    if cmd == "list":
        with dev_lock:
            devs = [dict(d) for d in devices]
        if not devs:
            print("no devices registered; add some from the dashboard")
            return 0
        for d in devs:
            up = device_status(d["name"])
            state = {True: "up", False: "down", None: "?"}[up]
            print(f"{d['name']:<16} {d['mac']}  {d.get('ip') or '-':<15} [{state}]")
        return 0
    if cmd == "wake":
        if len(args) < 2:
            print("usage: python3 wakenode.py wake <name-or-MAC>")
            return 1
        sent = wake(args[1])
        if sent:
            print(f"magic packet sent ({sent} packet(s))")
            return 0
        print("no device matched and argument is not a valid MAC, or send failed")
        return 1
    print("commands: serve (default) | list | wake <name-or-MAC>")
    return 1


# ------------------------------- Main ------------------------------

def serve():
    save_state()
    web = ThreadingHTTPServer((WEB_HOST, WEB_PORT), WebHandler)
    web.daemon_threads = True
    print(f"[wakenode] dashboard on http://{WEB_HOST}:{WEB_PORT} | {len(devices)} device(s)")
    try:
        web.serve_forever()
    except KeyboardInterrupt:
        print("[wakenode] shutting down")


def main():
    load_state()
    args = sys.argv[1:]
    cmd = args[0] if args else "serve"
    if cmd in ("serve", "--serve", "-s"):
        serve()
    else:
        sys.exit(cli(args))


if __name__ == "__main__":
    main()
```

## Install and run

```bash
# 1. create a folder and save the code above as wakenode.py
mkdir -p ~/hostit/wakenode && cd ~/hostit/wakenode
nano wakenode.py       # paste, save

# 2. run it (no root needed)
python3 wakenode.py serve
# open http://<host-ip>:5600 and add your machines
```

Optional: run it as a service that survives reboots:

```bash
sudo tee /etc/systemd/system/wakenode.service > /dev/null <<'EOF'
[Unit]
Description=WakeNode Wake-on-LAN manager
After=network.target

[Service]
WorkingDirectory=/home/YOURUSER/hostit/wakenode
ExecStart=/usr/bin/python3 wakenode.py serve
Restart=always

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable --now wakenode
```

On WSL2: the dashboard and CLI run fine, but broadcast packets from WSL may not reach the physical LAN because of WSL's NAT. Run it on bare Linux for reliable waking.

## Usage

1. Find the MAC address of each machine you want to wake: on the target run `ip link`, or read it from your router's DHCP leases (NetWatch's dashboard also shows it).
2. Add the device on the dashboard: name, MAC, optional IP (used for a second, directed packet and for ping status) and an optional note.
3. Wake it:

```bash
python3 wakenode.py wake oldpc                 # by registry name
python3 wakenode.py wake AA:BB:CC:DD:EE:FF     # or a raw MAC, no registry needed
python3 wakenode.py list                       # devices with up/down status
curl http://<host-ip>:5600/api/devices
```

4. Or click `wake` next to the device on the dashboard, then watch its status flip from `down` to `up` once it boots.
5. Pair with Uptime-Board: if it reports a service down because its host is switched off, wake the host here first.

## Things to customize

All at the top of `wakenode.py`:

- `WOL_PORT`: magic-packet destination port. 9 is standard; some BIOSes listen on 7. Try 7 if waking fails.
- `BROADCAST`: leave as `255.255.255.255` for one subnet. If your LAN is subnetted, set it to your subnet broadcast (for example `192.168.1.255`).
- `PING_ARGS`: ping flags. `-W 1` is seconds on Linux; if the box is very slow, raise it.
- `STATUS_TTL`: how long a ping result is reused. Raise it if you have many devices and a weak CPU.
- `WEB_PORT`: dashboard port if 5600 clashes with another module.
- `wakenode.json`: the registry. Editable by hand while the service is stopped; it is plain JSON.

## Limitations

- Wake only. It cannot shut down or suspend a machine; that needs SSH access to the target and is left for a future version.
- Targets must support Wake-on-LAN and have it enabled in firmware. Wired Ethernet wakes reliably; Wi-Fi WOL depends on the card and driver and often does not survive a full shutdown.
- Magic packets do not route across subnets. WakeNode wakes devices on the same LAN as the Host-it box only; no directed-broadcast relay.
- Status comes from ping. Devices that drop ICMP show `?` even when they are up.
- Waking is fire-and-forget: UDP has no delivery confirmation, so a `wake` click means "packets sent", not "machine is on". Watch the status badge to confirm.
- Devices are registered by hand; there is no automatic MAC discovery (NetWatch already lists them, though).

## Notes

- The registry file, `wakenode.json`, lives next to the script, so the folder is portable and easy to back up with SyncDrop.
- A machine must have been shut down softly at least once after WOL was enabled in firmware for the NIC to stay armed; a hard power cut can clear it.
- Waking from the CLI works even when the dashboard is not running, because the CLI path never binds port 5600.
- If a wake does nothing: confirm `ethtool` shows `Wake-on: g` on the target, try `WOL_PORT = 7`, and check that the Host-it box and the target are on the same subnet.
- The dashboard is plain GET forms on purpose, like AdGate's; no JavaScript, no framework, works from any phone browser.
