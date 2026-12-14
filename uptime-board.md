# Uptime-Board

> A service watchdog and status dashboard for your Host-it server. It checks every HTTP service on your LAN on a schedule, records latency and downtime, and shows a live status page with optional webhook alerts.

## The Problem It Solves

Host-it runs many small services (Quick-note, LANBoard, File-Vault, and so on) unattended on an old PC. When one of them crashes, hangs, or stops responding, nothing tells you until you try to use it. Existing modules in this repo already watch devices (NetWatch) and the host machine itself (System-monitor), but nothing watches the services. Uptime-Board polls any HTTP endpoint, keeps a visual downtime history, and can ping a Discord-style webhook the moment a service goes down or comes back. It is the missing piece for the "unified dashboard" goal listed in the repo's future direction.

## Features

- Checks any HTTP endpoint (URL or host:port) on a fixed interval, default 30 seconds
- Live status dashboard: green/red per service, current latency, uptime percentage
- Downtime history bars (last 60 checks) per service, like a mini status page
- Discord-style webhook alert when a service goes down and when it recovers
- Add or remove services from the web UI, no file editing needed
- JSON API at `/api/status` so other Host-it modules can read service health
- History auto-prunes to about 24 hours, so storage never grows unbounded
- Pure Python standard library, single file, no services to install

## Tech Stack

- Python 3.7+
- `http.server` (ThreadingHTTPServer dashboard)
- `urllib.request` (checks and webhook posts)
- `ThreadPoolExecutor` (parallel checks)
- JSON (config and history storage)

## Requirements

Only Python is needed. Verify it in a terminal:

```bash
python3 --version
```

Anything 3.7 or newer works. Linux or WSL recommended, as for the rest of Host-it.

## Code

Save the following as `uptime_board.py`:

```python
#!/usr/bin/env python3
"""
Uptime-Board: service watchdog and status page for your Host-it server.

Checks HTTP services on your LAN on a fixed interval, records latency and
downtime, and serves a live status dashboard with optional webhook alerts.
Pure Python 3 standard library, single file.
"""

import html
import json
import os
import threading
import time
import urllib.error
import urllib.request
from concurrent.futures import ThreadPoolExecutor
from datetime import datetime
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import parse_qs

# ----------------------------- CONFIG -----------------------------
PORT = 5060               # dashboard port
CHECK_INTERVAL = 30       # seconds between checks
HTTP_TIMEOUT = 5          # seconds before a check counts as failed
HISTORY_KEEP = 2880       # checks kept per service (~24h at 30s interval)
ALERT_WEBHOOK = ""        # optional Discord-style webhook for down/up alerts
# -------------------------------------------------------------------

HOME = os.path.expanduser("~/.uptime-board")
SERVICES_FILE = os.path.join(HOME, "services.json")
STATE_FILE = os.path.join(HOME, "state.json")

DEFAULT_SERVICES = [
    {"name": "Example service", "url": "http://127.0.0.1:8080"},
]

PAGE = """<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta http-equiv="refresh" content="60">
<title>Uptime-Board</title>
<style>
body { font-family: system-ui, sans-serif; background: #111; color: #eee;
       max-width: 760px; margin: 40px auto; padding: 0 16px; }
h1 { font-size: 1.4rem; }
.sub { color: #9aa; }
.svc { background: #1c1c1c; border: 1px solid #333; border-radius: 10px;
       padding: 14px 16px; margin: 14px 0; }
.dot { display: inline-block; width: 11px; height: 11px; border-radius: 50%; }
.up { background: #2ecc71; }
.down { background: #e74c3c; }
.url { color: #9aa; font-size: 0.85rem; margin-left: 8px; word-break: break-all; }
.svc-meta { color: #bbb; font-size: 0.85rem; margin-top: 8px; }
.bar { display: inline-block; width: 5px; height: 14px; margin-right: 1px; }
.rm { background: none; color: #e74c3c; border: 0; cursor: pointer;
      float: right; font-size: 0.8rem; }
input { background: #111; color: #eee; border: 1px solid #444;
        border-radius: 6px; padding: 6px 8px; margin: 4px 6px 4px 0; }
button { background: #2d6cdf; color: #fff; border: 0; border-radius: 6px;
         padding: 7px 12px; cursor: pointer; }
</style>
</head>
<body>
<h1>Uptime-Board</h1>
<p class="sub">__COUNT__ services online, checked every __INTERVAL__ seconds</p>
__BODY__
<form method="post" action="/add">
<p><b>Add service</b></p>
<input name="name" placeholder="Name" required>
<input name="url" placeholder="http://192.168.1.10:5050" required>
<button>Add</button>
</form>
</body>
</html>
"""

_lock = threading.Lock()
_services = []   # [{"name": str, "url": str}]
_history = {}    # name -> [{"ts": str, "ok": bool, "ms": int}]
_status = {}     # name -> {"ok": bool, "ms": int, "info": str, "since": str}


def check(url):
    """GET the URL once. Returns (ok, latency_ms, info)."""
    start = time.monotonic()
    try:
        req = urllib.request.Request(url, headers={"User-Agent": "Uptime-Board/1.0"})
        with urllib.request.urlopen(req, timeout=HTTP_TIMEOUT) as resp:
            resp.read(4096)
            code = resp.getcode()
        ms = int((time.monotonic() - start) * 1000)
        return 200 <= code < 400, ms, "HTTP %s" % code
    except urllib.error.HTTPError as exc:
        ms = int((time.monotonic() - start) * 1000)
        return False, ms, "HTTP %s" % exc.code
    except Exception as exc:
        ms = int((time.monotonic() - start) * 1000)
        return False, ms, str(exc)[:80]


def alert(name, ok, info):
    """Post a down/up message to the webhook in the background."""
    if not ALERT_WEBHOOK:
        return
    msg = ("%s is back up (%s)" if ok else "%s is DOWN (%s)") % (name, info)
    payload = json.dumps({"content": "Uptime-Board: " + msg}).encode()
    req = urllib.request.Request(
        ALERT_WEBHOOK, data=payload, headers={"Content-Type": "application/json"})

    def post():
        try:
            urllib.request.urlopen(req, timeout=5)
        except OSError:
            pass

    threading.Thread(target=post, daemon=True).start()


def save_services():
    tmp = SERVICES_FILE + ".tmp"
    with open(tmp, "w") as f:
        json.dump(_services, f, indent=1)
    os.replace(tmp, SERVICES_FILE)


def save_state():
    tmp = STATE_FILE + ".tmp"
    with open(tmp, "w") as f:
        json.dump({"history": _history, "status": _status}, f)
    os.replace(tmp, STATE_FILE)


def load():
    global _services
    try:
        with open(SERVICES_FILE) as f:
            _services = json.load(f)
    except (OSError, ValueError):
        _services = [dict(s) for s in DEFAULT_SERVICES]
        save_services()
    try:
        with open(STATE_FILE) as f:
            data = json.load(f)
        for name, h in data.get("history", {}).items():
            _history[name] = h[-HISTORY_KEEP:]
        for name, st in data.get("status", {}).items():
            st["ok"] = False      # unknown until the first check after restart
            st["silent"] = True   # do not alert on the restart itself
    except (OSError, ValueError):
        pass


def check_one(target):
    name, url = target
    ok, ms, info = check(url)
    return name, ok, ms, info


def run_checks():
    while True:
        with _lock:
            targets = [(s["name"], s["url"]) for s in _services]
        with ThreadPoolExecutor(max_workers=16) as pool:
            results = list(pool.map(check_one, targets))
        for name, ok, ms, info in results:
            now = datetime.now().isoformat(timespec="seconds")
            with _lock:
                st = _status.get(name)
                if st is None or st["ok"] != ok:
                    if st is not None and not st.pop("silent", False):
                        alert(name, ok, info)
                    _status[name] = {"ok": ok, "ms": ms, "info": info, "since": now}
                else:
                    st["ms"], st["info"] = ms, info
                h = _history.setdefault(name, [])
                h.append({"ts": now, "ok": ok, "ms": ms})
                del h[:-HISTORY_KEEP]
                save_state()
        time.sleep(CHECK_INTERVAL)


def render_page():
    with _lock:
        services = [dict(s) for s in _services]
        history = {k: list(v) for k, v in _history.items()}
        status = {k: dict(v) for k, v in _status.items()}
    online = sum(1 for s in services if status.get(s["name"], {}).get("ok"))
    blocks = []
    for svc in services:
        name, url = svc["name"], svc["url"]
        st = status.get(name, {})
        h = history.get(name, [])
        ok = st.get("ok", False)
        pct = round(100.0 * sum(1 for e in h if e["ok"]) / len(h), 2) if h else None
        bars = "".join('<span class="bar %s"></span>' % ("up" if e["ok"] else "down")
                       for e in h[-60:])
        blocks.append(
            '<div class="svc">'
            '<form method="post" action="/remove">'
            '<input type="hidden" name="name" value="%s">'
            '<button class="rm">remove</button></form>'
            '<span class="dot %s"></span><b>%s</b>'
            '<span class="url">%s</span>'
            '<div class="svc-meta">%s<br>latency %s ms | uptime %s %% | since %s</div>'
            '</div>' % (
                html.escape(name), "up" if ok else "down",
                html.escape(name), html.escape(url),
                bars or "waiting for first check...",
                st.get("ms", "-"), pct if pct is not None else "-",
                html.escape(str(st.get("since", "-"))),
            ))
    body = "\n".join(blocks) or '<p class="sub">No services yet. Add one below.</p>'
    return (PAGE.replace("__COUNT__", "%d/%d" % (online, len(services)))
                .replace("__INTERVAL__", str(CHECK_INTERVAL))
                .replace("__BODY__", body))


class Handler(BaseHTTPRequestHandler):
    def _send(self, code, body, ctype):
        self.send_response(code)
        self.send_header("Content-Type", ctype)
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):
        if self.path == "/api/status":
            with _lock:
                data = {
                    "services": [dict(s) for s in _services],
                    "status": {k: dict(v) for k, v in _status.items()},
                    "history": {k: v[-120:] for k, v in _history.items()},
                }
            self._send(200, json.dumps(data).encode(), "application/json")
        else:
            self._send(200, render_page().encode(), "text/html; charset=utf-8")

    def do_POST(self):
        length = int(self.headers.get("Content-Length", 0))
        form = parse_qs(self.rfile.read(length).decode())
        name = form.get("name", [""])[0].strip()[:64]
        url = form.get("url", [""])[0].strip()[:300]
        with _lock:
            if self.path == "/add" and name and url:
                for s in _services:
                    if s["name"] == name:
                        s["url"] = url
                        break
                else:
                    _services.append({"name": name, "url": url})
                save_services()
            elif self.path == "/remove" and name:
                _services[:] = [s for s in _services if s["name"] != name]
                _status.pop(name, None)
                _history.pop(name, None)
                save_services()
                save_state()
        self.send_response(303)
        self.send_header("Location", "/")
        self.end_headers()

    def log_message(self, *args):
        pass


def main():
    os.makedirs(HOME, exist_ok=True)
    load()
    threading.Thread(target=run_checks, daemon=True).start()
    server = ThreadingHTTPServer(("0.0.0.0", PORT), Handler)
    print("Uptime-Board running: http://0.0.0.0:%d" % PORT)
    print("Data directory: %s" % HOME)
    try:
        server.serve_forever()
    except KeyboardInterrupt:
        pass


if __name__ == "__main__":
    main()
```

## Install and Run

```bash
# Clone the repository (or copy the code block above into a file)
git clone https://github.com/Crutched-programmer/Host-it.git
cd Host-it

# Save the code as uptime_board.py, then run it
python3 uptime_board.py
```

The dashboard is at `http://<server-ip>:5060`. The first run creates `~/.uptime-board/` with one example service. Remove it from the UI and add your real services.

## Usage

Open `http://<server-ip>:5060` from any device on the LAN. The page auto-refreshes every 60 seconds and shows, per service: a green or red status dot, the last 60 checks as colored bars, current latency, uptime percentage, and when the service entered its current state.

Add a service with the form at the bottom. Useful things to point it at: LANBoard, File-Vault, Quick-note, your router admin page, your printer, anything with a web UI.

Remove a service with the "remove" button on its card.

Read the same data as JSON from other scripts:

```bash
curl http://<server-ip>:5060/api/status
```

Get alerts: set `ALERT_WEBHOOK` in the config block to a Discord webhook URL. You get one message when a service goes down and one when it recovers. Restarts of Uptime-Board itself do not trigger alerts.

## Things to Customize

All options live in the CONFIG block at the top of `uptime_board.py`:

- `PORT` (5060): dashboard port
- `CHECK_INTERVAL` (30): seconds between check rounds
- `HTTP_TIMEOUT` (5): seconds before a slow service counts as down
- `HISTORY_KEEP` (2880): checks kept per service; 2880 at 30 seconds is 24 hours
- `ALERT_WEBHOOK` (""): Discord-style webhook URL for down/up alerts
- `DEFAULT_SERVICES`: services seeded into the UI on first run

## Limitations

- HTTP(S) checks only; no raw TCP port or ICMP ping probes
- A check marks a service down after `HTTP_TIMEOUT`, so slow-but-alive services can flicker red on a busy network
- No authentication on the dashboard; intended for trusted LANs only
- One status page per instance; no distributed or multi-location checks
- Timestamps use the server's local time
- The page uses meta-refresh, not live push, so state can be up to 60 seconds old

## Notes

- Data lives in `~/.uptime-board/`: `services.json` (what to watch) and `state.json` (history and last status). Delete `state.json` to reset history; keep `services.json` to keep your watchlist.
- To start it at boot, add a systemd unit or a `@reboot` cron entry pointing at `python3 /path/to/uptime_board.py`.
- State is written on every check. With many services on old hardware, put `~/.uptime-board/` on a fast disk or raise `CHECK_INTERVAL`.
- In WSL, the dashboard is reachable from Windows at `localhost:5060`; other LAN devices need the WSL IP.