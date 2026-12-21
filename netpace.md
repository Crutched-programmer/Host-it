# NetPace

> A LAN bandwidth speed test for your Host-it server. Latency, download and upload from any device's browser or one CLI command, with a raw TCP machine-to-machine tester and result history.

## The Problem It Solves

You never really know how fast your LAN is until a file copy crawls. Public speedtest sites measure your internet connection, not your LAN, and they need an external service to do it. When SyncDrop feels slow, a SnapStack transfer stalls, or a StreamDrop stream stutters, there is nothing on the Host-it box that answers the basic question: how many Mbit/s can this device actually push to or pull from the server? NetPace turns the Host-it machine into the test endpoint. Any device on the LAN opens the dashboard and gets latency, download and upload numbers; two machines can also test each other directly with the raw TCP tester and CLI client, bypassing HTTP entirely. Results are saved to a history file so you can compare devices and spot a degrading link.

## Features

- Browser tests from any device: latency, download and upload at 1, 10 or 100 MB
- Raw TCP tester on a second port for machine-to-machine checks without HTTP overhead
- CLI client: `python3 netpace.py client <server-ip> [mb]` tests and reports in one command
- Latency measured as the median of repeated round trips, immune to a single slow packet
- Zeros payload so results are never inflated by compression
- Results saved to a history file on disk, capped at the 500 most recent
- JSON API at `/api/results` so other Host-it modules can read test history
- Dashboard shows the 20 most recent results from all sources
- Pure Python standard library, single file

## Tech Stack

- Python 3.7+ (standard library only: `http.server`, `socketserver`, `socket`, `threading`, `json`, `urllib.request`)
- Browser side: plain HTML + JavaScript using `fetch` and streaming reads, no frameworks
- JSON file for result history

## Requirements

```bash
python3 --version        # needs 3.7 or newer
```

No other dependencies. Linux or WSL, as for the rest of Host-it. Ports 5090 (dashboard) and 5091 (raw TCP tester) need to be free.

## Code

Save as `netpace.py`:

```python
#!/usr/bin/env python3
"""
NetPace - LAN bandwidth speed test for Host-it.

Dashboard  : http://<host-ip>:5090   (browser tests + result history)
Raw tester : tcp://<host-ip>:5091    (PING / DOWN / UP line protocol)
CLI client : python3 netpace.py client <server-ip> [mb]

Pure Python 3 standard library, single file.
"""

import json
import os
import socket
import socketserver
import sys
import threading
import time
import urllib.request
from datetime import datetime
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

# ---------------------- Things to customize ----------------------

DASH_PORT = 5090            # web dashboard port
RAW_PORT = 5091             # raw TCP test port
SIZES_MB = [1, 10, 100]     # payload sizes offered as dashboard buttons
MAX_MB = 100                # hard cap for any single test
HISTORY_FILE = os.path.expanduser("~/.netpace/history.json")
MAX_HISTORY = 500           # results kept on disk
CHUNK = b"\x00" * 65536     # 64 KB zero payload chunk
MiB = 1024 * 1024

# -----------------------------------------------------------------

HIST_LOCK = threading.Lock()
ZERO_CHUNK = CHUNK


def fmt(v):
    return "%.1f" % v if v is not None else "n/a"


def clamp_mb(mb):
    return max(1, min(int(mb), MAX_MB))


# --------------------------- History -----------------------------

def load_history():
    try:
        with open(HISTORY_FILE, "r", encoding="utf-8") as f:
            data = json.load(f)
        return data if isinstance(data, list) else []
    except (OSError, ValueError):
        return []


def save_result(entry):
    with HIST_LOCK:
        history = load_history()
        history.append(entry)
        history = history[-MAX_HISTORY:]
        tmp = HISTORY_FILE + ".tmp"
        with open(tmp, "w", encoding="utf-8") as f:
            json.dump(history, f, indent=1)
        os.replace(tmp, HISTORY_FILE)


# -------------------------- Raw tester ---------------------------

class RawTester(socketserver.BaseRequestHandler):
    """Line protocol:
       PING          -> PONG
       DOWN <mb>     -> READY <mb>, then <mb> MiB of zeros
       UP <mb>       -> READY <mb>, client sends <mb> MiB, then OK
       QUIT          -> close
    """

    def handle(self):
        try:
            self.request.setsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY, 1)
            self.request.settimeout(300)
            buf = b""
            while True:
                while b"\n" not in buf:
                    d = self.request.recv(4096)
                    if not d:
                        return
                    buf += d
                line, buf = buf.split(b"\n", 1)
                cmd = line.decode("utf-8", "ignore").strip()
                if cmd == "PING":
                    self.request.sendall(b"PONG\n")
                elif cmd.startswith("DOWN"):
                    mb = clamp_mb(self._arg(cmd))
                    self.request.sendall(("READY %d\n" % mb).encode())
                    remaining = mb * MiB
                    while remaining > 0:
                        n = min(remaining, len(ZERO_CHUNK))
                        self.request.sendall(ZERO_CHUNK[:n])
                        remaining -= n
                elif cmd.startswith("UP"):
                    mb = clamp_mb(self._arg(cmd))
                    self.request.sendall(("READY %d\n" % mb).encode())
                    # bytes already buffered count toward the payload
                    remaining = mb * MiB - len(buf)
                    buf = b""
                    while remaining > 0:
                        d = self.request.recv(262144)
                        if not d:
                            return
                        remaining -= len(d)
                    self.request.sendall(b"OK\n")
                elif cmd == "QUIT":
                    return
                else:
                    return
        except OSError:
            pass

    @staticmethod
    def _arg(cmd):
        try:
            return int(cmd.split()[1])
        except (IndexError, ValueError):
            return 1


class RawServer(socketserver.ThreadingTCPServer):
    allow_reuse_address = True
    daemon_threads = True


# --------------------------- Dashboard ---------------------------

PAGE = """<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>NetPace - LAN speed test</title>
<style>
 body{font-family:system-ui,sans-serif;background:#0f172a;color:#e2e8f0;margin:0;padding:24px}
 h1{margin:0 0 4px} .sub{color:#94a3b8;margin-bottom:24px}
 .card{background:#1e293b;border-radius:10px;padding:16px;margin-bottom:16px;max-width:760px}
 button{background:#38bdf8;border:0;color:#0f172a;font-weight:600;padding:10px 18px;border-radius:8px;margin-right:8px;cursor:pointer;font-size:15px}
 button:disabled{opacity:.5;cursor:wait}
 table{width:100%;border-collapse:collapse;font-size:14px}
 th,td{text-align:left;padding:6px 8px;border-bottom:1px solid #334155}
 th{color:#94a3b8;font-weight:500}
 .big{font-size:26px;font-weight:700} .lbl{color:#94a3b8;font-size:13px}
 #status{margin-top:10px;color:#94a3b8;min-height:20px}
 .row{display:flex;gap:32px;margin-top:12px;flex-wrap:wrap}
</style>
</head>
<body>
<h1>NetPace</h1>
<div class="sub">LAN speed test against this server. A raw TCP tester also runs on port __RAWPORT__.</div>
<div class="card">
 __BUTTONS__
 <div id="status"></div>
 <div class="row">
  <div><div class="big" id="lat">-</div><div class="lbl">latency ms</div></div>
  <div><div class="big" id="down">-</div><div class="lbl">down Mbit/s</div></div>
  <div><div class="big" id="up">-</div><div class="lbl">up Mbit/s</div></div>
 </div>
</div>
<div class="card">
 <div class="lbl" style="margin-bottom:8px">Recent results</div>
 <table><thead><tr><th>When</th><th>Source</th><th>Mode</th><th>MB</th><th>Latency</th><th>Down</th><th>Up</th></tr></thead>
 <tbody id="hist"></tbody></table>
</div>
<script>
const $ = id => document.getElementById(id);
async function latency(){
  const s=[];
  for(let i=0;i<5;i++){
    const t0=performance.now();
    await fetch('/ping?x='+Math.random(),{cache:'no-store'});
    s.push(performance.now()-t0);
  }
  s.sort((a,b)=>a-b);return s[2];
}
async function download(mb){
  const t0=performance.now();
  const r=await fetch('/down?mb='+mb,{cache:'no-store'});
  const rd=r.body.getReader();let bytes=0;
  for(;;){const {done,value}=await rd.read();if(done)break;bytes+=value.length;}
  return (bytes*8/1e6)/((performance.now()-t0)/1000);
}
async function upload(mb){
  const chunk=new Uint8Array(1024*1024);
  const parts=[];for(let i=0;i<mb;i++)parts.push(chunk);
  const t0=performance.now();
  await fetch('/up?mb='+mb,{method:'POST',body:new Blob(parts),cache:'no-store'});
  return (mb*1024*1024*8/1e6)/((performance.now()-t0)/1000);
}
async function run(mb){
  document.querySelectorAll('button').forEach(b=>b.disabled=true);
  $('status').textContent='Measuring latency...';
  try{
    const lat=await latency();$('lat').textContent=lat.toFixed(1);
    $('status').textContent='Downloading '+mb+' MB...';
    const d=await download(mb);$('down').textContent=d.toFixed(1);
    $('status').textContent='Uploading '+mb+' MB...';
    const u=await upload(mb);$('up').textContent=u.toFixed(1);
    await fetch('/api/results',{method:'POST',headers:{'Content-Type':'application/json'},
      body:JSON.stringify({source:'browser',mode:'http',mb:mb,
        latency_ms:+lat.toFixed(1),down_mbps:+d.toFixed(1),up_mbps:+u.toFixed(1)})});
    loadHistory();
    $('status').textContent='Done.';
  }catch(e){$('status').textContent='Test failed: '+e;}
  document.querySelectorAll('button').forEach(b=>b.disabled=false);
}
async function loadHistory(){
  const rows=(await (await fetch('/api/results')).json()).slice(-20).reverse();
  $('hist').innerHTML=rows.map(r=>
    '<tr><td>'+r.ts+'</td><td>'+r.source+'</td><td>'+r.mode+'</td><td>'+r.mb+'</td><td>'+
    (r.latency_ms??'-')+'</td><td>'+(r.down_mbps??'-')+'</td><td>'+(r.up_mbps??'-')+'</td></tr>').join('');
}
loadHistory();
</script>
</body>
</html>
"""


class DashHandler(BaseHTTPRequestHandler):
    server_version = "NetPace/1.0"

    def log_message(self, fmt, *args):
        pass  # keep the console quiet

    def _send(self, code, body, ctype):
        self.send_response(code)
        self.send_header("Content-Type", ctype)
        self.send_header("Content-Length", str(len(body)))
        self.send_header("Cache-Control", "no-store")
        self.end_headers()
        self.wfile.write(body)

    @staticmethod
    def _query_mb(query, default=1):
        for part in query.split("&"):
            if part.startswith("mb="):
                try:
                    return clamp_mb(int(part[3:]))
                except ValueError:
                    return default
        return default

    def do_GET(self):
        path, _, query = self.path.partition("?")
        if path == "/":
            buttons = "".join(
                '<button onclick="run(%d)">%d MB</button>' % (s, s)
                for s in SIZES_MB)
            body = (PAGE
                    .replace("__BUTTONS__", buttons)
                    .replace("__RAWPORT__", str(RAW_PORT))).encode("utf-8")
            self._send(200, body, "text/html; charset=utf-8")
        elif path == "/ping":
            self._send(200, b"ok", "text/plain")
        elif path == "/down":
            mb = self._query_mb(query)
            self.send_response(200)
            self.send_header("Content-Type", "application/octet-stream")
            self.send_header("Content-Length", str(mb * MiB))
            self.send_header("Cache-Control", "no-store")
            self.end_headers()
            remaining = mb * MiB
            try:
                while remaining > 0:
                    n = min(remaining, len(ZERO_CHUNK))
                    self.wfile.write(ZERO_CHUNK[:n])
                    remaining -= n
            except OSError:
                pass  # client hung up mid-test; that is fine
        elif path == "/api/results":
            self._send(200, json.dumps(load_history()).encode(), "application/json")
        else:
            self._send(404, b"not found", "text/plain")

    def do_POST(self):
        path, _, _query = self.path.partition("?")
        try:
            length = int(self.headers.get("Content-Length") or 0)
        except ValueError:
            length = 0
        if path == "/up":
            remaining = length
            while remaining > 0:
                buf = self.rfile.read(min(remaining, 262144))
                if not buf:
                    break
                remaining -= len(buf)
            body = json.dumps({"received": length}).encode()
            self._send(200, body, "application/json")
        elif path == "/api/results":
            raw = self.rfile.read(length) if length else b"{}"
            try:
                data = json.loads(raw.decode("utf-8"))
            except (ValueError, UnicodeDecodeError):
                self._send(400, b"bad json", "text/plain")
                return

            def num(x, digits=2):
                try:
                    return round(float(x), digits)
                except (TypeError, ValueError):
                    return None

            entry = {
                "ts": datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
                "source": str(data.get("source", "unknown"))[:20],
                "mode": str(data.get("mode", "http"))[:10],
                "mb": num(data.get("mb"), 0) or 0,
                "latency_ms": num(data.get("latency_ms"), 1),
                "down_mbps": num(data.get("down_mbps")),
                "up_mbps": num(data.get("up_mbps")),
            }
            save_result(entry)
            self._send(200, json.dumps(entry).encode(), "application/json")
        else:
            self._send(404, b"not found", "text/plain")


# ------------------------------ CLI ------------------------------

class BufSock:
    """Buffered line reader over a socket, for the test protocol."""

    def __init__(self, sock):
        self.s = sock
        self.buf = b""

    def readline(self):
        while b"\n" not in self.buf:
            d = self.s.recv(4096)
            if not d:
                raise ConnectionError("server closed the connection")
            self.buf += d
        line, self.buf = self.buf.split(b"\n", 1)
        return line.strip()

    def read_exact(self, n):
        data, self.buf = self.buf, b""
        while len(data) < n:
            d = self.s.recv(min(262144, n - len(data)))
            if not d:
                break
            data += d
        return data


def client(host, mb):
    mb = max(1, int(mb))
    print("Testing against %s (raw port %d)..." % (host, RAW_PORT))
    sock = socket.create_connection((host, RAW_PORT), timeout=600)
    sock.setsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY, 1)
    bs = BufSock(sock)

    samples = []
    for _ in range(10):
        t0 = time.perf_counter()
        sock.sendall(b"PING\n")
        if bs.readline() == b"PONG":
            samples.append((time.perf_counter() - t0) * 1000.0)
        time.sleep(0.05)
    latency = sorted(samples)[len(samples) // 2] if samples else None
    print("Latency : %s ms" % fmt(latency))

    sock.sendall(("DOWN %d\n" % mb).encode())
    ready = bs.readline().split()
    if not ready or ready[0] != b"READY":
        sys.exit("Unexpected server reply, aborting.")
    eff = int(ready[1].decode()) if len(ready) > 1 else mb
    t0 = time.perf_counter()
    data = bs.read_exact(eff * MiB)
    down = (len(data) * 8 / 1e6) / (time.perf_counter() - t0) if data else None
    print("Download: %s Mbit/s (%d MB)" % (fmt(down), eff))

    sock.sendall(("UP %d\n" % mb).encode())
    ready = bs.readline().split()
    if not ready or ready[0] != b"READY":
        sys.exit("Unexpected server reply, aborting.")
    eff = int(ready[1].decode()) if len(ready) > 1 else mb
    t0 = time.perf_counter()
    sent = 0
    while sent < eff * MiB:
        n = min(eff * MiB - sent, len(ZERO_CHUNK))
        sock.sendall(ZERO_CHUNK[:n])
        sent += n
    up = (sent * 8 / 1e6) / (time.perf_counter() - t0)
    bs.readline()  # consume the server's OK
    print("Upload  : %s Mbit/s (%d MB)" % (fmt(up), eff))
    sock.close()

    entry = {
        "ts": datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
        "source": "cli",
        "mode": "tcp",
        "mb": eff,
        "latency_ms": round(latency, 1) if latency is not None else None,
        "down_mbps": round(down, 2) if down else None,
        "up_mbps": round(up, 2),
    }
    try:
        req = urllib.request.Request(
            "http://%s:%d/api/results" % (host, DASH_PORT),
            data=json.dumps(entry).encode(),
            headers={"Content-Type": "application/json"})
        urllib.request.urlopen(req, timeout=10).read()
        print("Result saved to server history.")
    except OSError:
        print("Could not save result (dashboard on port %d unreachable)." % DASH_PORT)


def serve():
    os.makedirs(os.path.dirname(HISTORY_FILE), exist_ok=True)
    dash = ThreadingHTTPServer(("0.0.0.0", DASH_PORT), DashHandler)
    dash.daemon_threads = True
    raw = RawServer(("0.0.0.0", RAW_PORT), RawTester)
    raw.daemon_threads = True
    threading.Thread(target=raw.serve_forever, daemon=True).start()
    print("NetPace dashboard : http://0.0.0.0:%d" % DASH_PORT)
    print("NetPace raw tester: tcp port %d" % RAW_PORT)
    print("History file      : %s" % HISTORY_FILE)
    try:
        dash.serve_forever()
    except KeyboardInterrupt:
        pass


def main():
    import argparse
    parser = argparse.ArgumentParser(
        description="NetPace - LAN bandwidth speed test for Host-it")
    sub = parser.add_subparsers(dest="cmd")
    sub.add_parser("serve", help="run the NetPace server (dashboard + raw tester)")
    c = sub.add_parser("client", help="run a test against a NetPace server")
    c.add_argument("host", help="server IP or hostname")
    c.add_argument("mb", nargs="?", type=int, default=10,
                   help="payload size in MB (default 10)")
    args = parser.parse_args()
    if args.cmd == "client":
        client(args.host, args.mb)
    else:
        serve()


if __name__ == "__main__":
    main()
```

## Install and run

```bash
# 1. create a folder and save the code above as netpace.py
# 2. run it on the Host-it box
python3 netpace.py serve
# 3. open the dashboard from any device on the LAN
#    http://<host-ip>:5090
```

## Usage

**Browser test:** open `http://<host-ip>:5090` from any device on the LAN, pick 1, 10 or 100 MB, and read latency, download and upload. The result is saved and appears in the Recent results table.

**Machine-to-machine test from another Linux box:**

```bash
python3 netpace.py client 192.168.1.10        # 10 MB by default
python3 netpace.py client 192.168.1.10 100    # 100 MB payload
```

The CLI prints latency, download and upload, then posts the result to the server's history so it shows on the dashboard.

**Read history from other modules:**

```bash
curl http://192.168.1.10:5090/api/results
```

## Things to Customize

- `DASH_PORT` and `RAW_PORT`: the two listening ports (defaults 5090 and 5091)
- `SIZES_MB`: payload sizes shown as dashboard buttons
- `MAX_MB`: hard cap for a single test; the server rejects larger requests
- `HISTORY_FILE`: where results are stored (default `~/.netpace/history.json`)
- `MAX_HISTORY`: how many results are kept (default 500)
- `CHUNK`: payload chunk size; 64 KB zeros is a good fit for old hardware

## Limitations

- Measures the slowest link between the two endpoints; a Wi-Fi hop caps the whole test
- Browser tests carry HTTP overhead; the raw TCP tester gives the cleaner number
- Wi-Fi results swing with signal, interference and power save; run several tests
- Single-stream only: a gigabit link may show less than wire speed without parallel streams
- The CLI client posts results over HTTP, so the dashboard port must be reachable from the client
- History is a single JSON file rewritten on every result; fine for hundreds, not thousands
- No authentication; it is a LAN tool, same trade-off as the rest of Host-it

## Notes

- First run creates `~/.netpace/`; delete the folder to reset all history.
- The payload is zeros on purpose: compression or dedup along the path would inflate results.
- Latency is the median of 10 (CLI) or 5 (browser) round trips, so one lost packet does not skew it.
- Uptime-Board pairs well here: point a check at `http://<host-ip>:5090/ping` to know NetPace itself is alive.
- If the dashboard loads but a test fails on an old browser, the streaming `fetch` reader is the usual culprit; the CLI client works everywhere Python runs.
