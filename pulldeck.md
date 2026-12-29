# PullDeck

> A LAN download queue manager for your Host-it server. Add URLs from any device, pause and resume, resume interrupted downloads across restarts, and grab finished files from any device.

## The Problem It Solves

Big downloads over the LAN usually mean keeping a browser tab open on one machine and starting over when the connection drops or the tab is closed. Public download managers want accounts, cloud sync or an always-on machine of their own. PullDeck turns the Host-it box into the download endpoint: paste a URL from any device on the LAN, and the file downloads on the server while you do anything else. Interrupted downloads resume from where they stopped, even across reboots, and finished files can be picked up from any device.

## Features

- Add URLs from the web dashboard or one CLI command: `python3 pulldeck.py add <url>`
- Pause, resume, retry, cancel and remove from the dashboard
- HTTP Range resume: interrupted downloads continue from the `.part` file, even across restarts
- Auto-retry up to 3 times when a connection fails before any bytes arrive
- Server filename support via Content-Disposition, plus collision-safe final names
- Size cap per download (default 2 GB), enforced during the download too
- Finished files listed and streamed back over the LAN
- JSON API at `/api/queue` and `/health` for Uptime-Board
- Pure Python standard library, single file

## Tech Stack

- Python 3.7+ (standard library only: `http.server`, `urllib.request`, `threading`, `json`)
- Browser side: plain HTML + JavaScript using `fetch`, no frameworks
- JSON file for the queue, `.part` files for in-progress downloads

## Requirements

```bash
python3 --version        # needs 3.7 or newer
```

No other dependencies. Linux or WSL, as for the rest of Host-it. Port 5110 needs to be free.

## Code

Save as `pulldeck.py`:

```python
#!/usr/bin/env python3
"""
PullDeck - LAN download queue manager for Host-it.

Dashboard : http://<host-ip>:5110   (add URLs, watch progress, grab files)
CLI       : python3 pulldeck.py add <url> | list | serve

Pure Python 3 standard library, single file.
"""

import json
import os
import re
import sys
import threading
import time
import urllib.error
import urllib.parse
import urllib.request
import uuid
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

# ---------------------- Things to customize ----------------------

PORT = 5110                      # dashboard port
BASE_DIR = os.path.expanduser("~/.pulldeck")
QUEUE_FILE = os.path.join(BASE_DIR, "queue.json")
DOWNLOAD_DIR = os.path.join(BASE_DIR, "downloads")
MAX_CONCURRENT = 1               # parallel downloads; old hardware: keep at 1
MAX_TRIES = 3                    # auto-retries only when zero bytes downloaded
MAX_SIZE_MB = 2048               # hard cap per download
CHUNK = 64 * 1024                # copy block size
HOST = "0.0.0.0"

# -----------------------------------------------------------------

LOCK = threading.RLock()
QUEUE = []                       # persisted items (plain dicts)
RUNTIME = {}                     # id -> {"go": Event, "cancel": Event, "thread": Thread}
MiB = 1024 * 1024


def now_ts():
    return time.strftime("%Y-%m-%d %H:%M:%S")


# --------------------------- storage -----------------------------

def load_queue():
    global QUEUE
    try:
        with open(QUEUE_FILE, "r", encoding="utf-8") as f:
            data = json.load(f)
        QUEUE = data if isinstance(data, list) else []
    except (OSError, ValueError):
        QUEUE = []
    # Downloads interrupted by a restart become queued again;
    # the worker resumes them from the .part file on disk.
    for item in QUEUE:
        if item.get("status") in ("downloading", "paused"):
            item["status"] = "queued"
        RUNTIME[item["id"]] = {"go": threading.Event(), "cancel": threading.Event()}


def save_queue():
    with LOCK:
        tmp = QUEUE_FILE + ".tmp"
        with open(tmp, "w", encoding="utf-8") as f:
            json.dump(QUEUE, f, indent=1)
        os.replace(tmp, QUEUE_FILE)


def find_item(item_id):
    with LOCK:
        for item in QUEUE:
            if item["id"] == item_id:
                return item
    return None


def public_item(item):
    keep = ("id", "url", "name", "status", "got", "total",
            "tries", "error", "added", "done")
    return {k: item.get(k) for k in keep}


# --------------------------- naming ------------------------------

def name_from_url(url):
    path = urllib.parse.urlparse(url).path
    return os.path.basename(urllib.parse.unquote(path)) or None


def name_from_headers(headers, url):
    cd = headers.get("Content-Disposition", "")
    m = re.search(r"filename\*?=(?:UTF-8''|\")?([^\";]+)", cd)
    if m:
        name = os.path.basename(urllib.parse.unquote(m.group(1).strip()))
        if name:
            return name
    return name_from_url(url)


def unique_name(name):
    """Collision-safe final name inside DOWNLOAD_DIR."""
    name = re.sub(r"[^\w.\- ]", "_", name or "download").strip() or "download"
    if not os.path.exists(os.path.join(DOWNLOAD_DIR, name)):
        return name
    stem, dot, ext = name.rpartition(".")
    if not dot:
        stem, ext = name, ""
    i = 2
    while True:
        candidate = "%s-%d%s%s" % (stem, i, dot, ext)
        if not os.path.exists(os.path.join(DOWNLOAD_DIR, candidate)):
            return candidate
        i += 1


# --------------------------- downloads ---------------------------

def content_length(resp):
    try:
        return int(resp.headers.get("Content-Length") or 0)
    except (TypeError, ValueError):
        return 0


def part_size(item):
    path = os.path.join(DOWNLOAD_DIR, item["part"])
    return os.path.getsize(path) if os.path.exists(path) else 0


def open_response(item):
    """Open the URL, resuming from the .part file when possible.

    Returns (resp, got, mode, total):
      mode "ab"   - resumed, append to the .part file
      mode "wb"   - fresh download, overwrite the .part file
      mode "done" - the .part file is already complete (resp is None)
    Falls back to a full download when the server ignores the Range
    header, and restarts from zero when the part is beyond the end.
    """
    part_path = os.path.join(DOWNLOAD_DIR, item["part"])
    for attempt in range(2):
        got = os.path.getsize(part_path) if os.path.exists(part_path) else 0
        headers = {"Range": "bytes=%d-" % got} if got > 0 else {}
        req = urllib.request.Request(item["url"], headers=headers)
        try:
            resp = urllib.request.urlopen(req, timeout=60)
        except urllib.error.HTTPError as e:
            if e.code == 416 and attempt == 0 and got > 0:
                # Range start beyond the end: the part may already be
                # complete. Ask for the real size with a plain request.
                total = 0
                try:
                    probe = urllib.request.urlopen(item["url"], timeout=60)
                    total = content_length(probe)
                    probe.close()
                except Exception:
                    pass
                if total and got == total:
                    return None, got, "done", total
                try:
                    os.remove(part_path)
                except OSError:
                    pass
                continue
            raise
        status = getattr(resp, "status", 200)
        if got > 0 and status == 206:
            m = re.search(r"/(\d+)$", resp.headers.get("Content-Range", ""))
            total = int(m.group(1)) if m else 0
            return resp, got, "ab", total
        if got > 0:
            got = 0  # server ignored Range: start over
        return resp, got, "wb", content_length(resp)
    raise IOError("could not open the download")


def handle_failure(item, error):
    got = part_size(item)
    item["got"] = got
    if got == 0 and item.get("tries", 0) < MAX_TRIES:
        item["tries"] = item.get("tries", 0) + 1
        item["status"] = "queued"
        item["error"] = "attempt %d failed: %s" % (item["tries"], error)
    else:
        item["status"] = "failed"
        item["error"] = error
    save_queue()


def finalize(item, part_path, got):
    """Rename the completed .part file to a collision-safe final name."""
    try:
        with LOCK:
            final = unique_name(item.get("name"))
            os.replace(part_path, os.path.join(DOWNLOAD_DIR, final))
            item["name"] = final
            item["status"] = "done"
            item["done"] = now_ts()
            item["got"] = got
            if not item["total"]:
                item["total"] = got
            save_queue()
    except OSError as e:
        item["status"] = "failed"
        item["error"] = str(e)
        save_queue()


def download_worker(item):
    """Never let a worker crash leave an item stuck in 'downloading'."""
    try:
        _download_worker(item)
    except Exception as e:
        try:
            item["status"] = "failed"
            item["error"] = "worker error: %s" % e
            save_queue()
        except Exception:
            pass


def _download_worker(item):
    rt = RUNTIME[item["id"]]
    part_path = os.path.join(DOWNLOAD_DIR, item["part"])
    try:
        resp, got, mode, total = open_response(item)
    except Exception as e:
        handle_failure(item, str(e))
        return

    if mode == "done":
        # The .part file survived a restart already complete:
        # skip the download and finalize directly.
        item["total"] = total
        finalize(item, part_path, got)
        return

    if total and total > MAX_SIZE_MB * MiB:
        resp.close()
        item["got"] = 0
        item["status"] = "failed"
        item["error"] = "exceeds the %d MB cap" % MAX_SIZE_MB
        save_queue()
        return
    item["got"] = got
    item["total"] = total
    if mode == "wb":
        # fresh start: prefer the server's Content-Disposition name
        item["name"] = name_from_headers(resp.headers, item["url"])
    save_queue()

    try:
        with open(part_path, mode) as f:
            while True:
                if rt["cancel"].is_set():
                    resp.close()
                    try:
                        os.remove(part_path)
                    except OSError:
                        pass
                    item["got"] = 0
                    item["status"] = "cancelled"
                    save_queue()
                    return
                rt["go"].wait()  # blocked while paused
                if rt["cancel"].is_set():
                    continue
                chunk = resp.read(CHUNK)
                if not chunk:
                    break
                f.write(chunk)
                got += len(chunk)
                item["got"] = got
                if total and got > total:
                    break
                if got % (4 * MiB) < CHUNK:
                    save_queue()  # throttle disk writes
                if got > MAX_SIZE_MB * MiB:
                    raise IOError("exceeds the %d MB cap" % MAX_SIZE_MB)
    except Exception as e:
        resp.close()
        handle_failure(item, str(e))
        return
    resp.close()
    finalize(item, part_path, got)


def dispatcher():
    """Starts queued items while fewer than MAX_CONCURRENT workers run."""
    while True:
        with LOCK:
            active = sum(1 for rt in RUNTIME.values()
                         if rt.get("thread") and rt["thread"].is_alive())
            if active < MAX_CONCURRENT:
                nxt = next((i for i in QUEUE if i["status"] == "queued"), None)
                if nxt is not None:
                    nxt["status"] = "downloading"
                    rt = RUNTIME[nxt["id"]]
                    rt["cancel"].clear()
                    rt["go"].set()
                    t = threading.Thread(target=download_worker,
                                         args=(nxt,), daemon=True)
                    rt["thread"] = t
                    t.start()
                    save_queue()
        time.sleep(1)


# ---------------------------- actions ----------------------------

def add_url(url):
    url = (url or "").strip()
    if not re.match(r"^https?://", url):
        return "only http:// and https:// URLs are accepted"
    with LOCK:
        for item in QUEUE:
            if item["url"] == url and item["status"] in (
                    "queued", "downloading", "paused"):
                return "already in the queue"
        item = {
            "id": uuid.uuid4().hex[:8],
            "url": url,
            "name": name_from_url(url),
            "status": "queued",
            "got": 0,
            "total": 0,
            "tries": 0,
            "error": "",
            "part": uuid.uuid4().hex[:8] + ".part",
            "added": now_ts(),
            "done": None,
        }
        QUEUE.append(item)
        RUNTIME[item["id"]] = {"go": threading.Event(),
                               "cancel": threading.Event()}
        save_queue()
    return "ok"


def do_action(item_id, action):
    item = find_item(item_id)
    if item is None:
        return "no such item"
    rt = RUNTIME.get(item_id)
    status = item["status"]
    with LOCK:
        if action == "pause":
            if status != "downloading":
                return "cannot pause a %s item" % status
            rt["go"].clear()
            item["status"] = "paused"
        elif action == "resume":
            if status != "paused":
                return "cannot resume a %s item" % status
            rt["go"].set()
            item["status"] = "downloading"
        elif action == "cancel":
            if status not in ("downloading", "paused", "queued"):
                return "cannot cancel a %s item" % status
            if rt:
                rt["cancel"].set()
                rt["go"].set()
            if status == "queued":
                item["status"] = "cancelled"
                part = os.path.join(DOWNLOAD_DIR, item["part"])
                if os.path.exists(part):
                    os.remove(part)
            # downloading/paused: the worker thread finalizes as cancelled
        elif action == "retry":
            if status not in ("failed", "cancelled"):
                return "cannot retry a %s item" % status
            item["status"] = "queued"
            item["tries"] = 0
            item["error"] = ""
            if rt:
                rt["cancel"].clear()
                rt["go"].set()
        elif action == "remove":
            if status == "downloading":
                return "cancel it first"
            if rt:
                rt["cancel"].set()
                rt["go"].set()
            if status != "done":
                part = os.path.join(DOWNLOAD_DIR, item["part"])
                if os.path.exists(part):
                    os.remove(part)
            QUEUE.remove(item)  # a done item's file stays in downloads/
        else:
            return "unknown action"
        save_queue()
    return "ok"


# --------------------------- dashboard ---------------------------

PAGE = """<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>PullDeck - download queue</title>
<style>
 body{font-family:system-ui,sans-serif;background:#0f172a;color:#e2e8f0;margin:0;padding:24px}
 h1{margin:0 0 4px} .sub{color:#94a3b8;margin-bottom:24px}
 .card{background:#1e293b;border-radius:10px;padding:16px;margin-bottom:16px;max-width:900px}
 input{background:#0f172a;border:1px solid #334155;color:#e2e8f0;padding:10px;border-radius:8px;font-size:14px;max-width:100%}
 button{background:#38bdf8;border:0;color:#0f172a;font-weight:600;padding:10px 18px;border-radius:8px;cursor:pointer;font-size:14px}
 button.mini{padding:4px 10px;font-size:12px;margin-right:4px;background:#334155;color:#e2e8f0}
 table{width:100%;border-collapse:collapse;font-size:13px}
 th,td{text-align:left;padding:6px 8px;border-bottom:1px solid #334155;vertical-align:top}
 th{color:#94a3b8;font-weight:500}
 .lbl{color:#94a3b8;font-size:13px;margin-bottom:8px}
 .bar{background:#0f172a;border-radius:4px;height:8px;width:140px;display:inline-block;vertical-align:middle;margin-right:6px}
 .bar div{background:#38bdf8;height:8px;border-radius:4px}
 .err{color:#f87171;font-size:12px;margin-top:4px}
 a{color:#38bdf8}
 #msg{margin-top:8px;color:#94a3b8;min-height:18px;font-size:13px}
 td.st-downloading{color:#38bdf8} td.st-done{color:#4ade80} td.st-failed,td.st-cancelled{color:#f87171} td.st-paused{color:#fbbf24}
</style>
</head>
<body>
<h1>PullDeck</h1>
<div class="sub">Download queue on this host. Finished files land in __DOWNLOAD_DIR__ and can be grabbed from any device.</div>
<div class="card">
 <input id="url" placeholder="https://example.com/big-file.iso" size="60">
 <button onclick="add()">Add to queue</button>
 <div id="msg"></div>
</div>
<div class="card">
 <div class="lbl">Queue</div>
 <table><thead><tr><th>Status</th><th>URL</th><th>Progress</th><th>Actions</th></tr></thead>
 <tbody id="queue"></tbody></table>
</div>
<div class="card">
 <div class="lbl">Finished files</div>
 <table><thead><tr><th>Name</th><th>Size</th></tr></thead>
 <tbody id="files"></tbody></table>
</div>
<script>
const $ = id => document.getElementById(id);
const esc = s => String(s == null ? '' : s).replace(/[&<>"']/g,
  c => {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]);
function fmt(b){
  if(!b && b !== 0) return '-';
  const u = ['B','KB','MB','GB']; let i = 0;
  while(b >= 1024 && i < u.length-1){ b /= 1024; i++; }
  return b.toFixed(1) + ' ' + u[i];
}
async function add(){
  const r = await fetch('/api/add',{method:'POST',
    headers:{'Content-Type':'application/x-www-form-urlencoded'},
    body:'url='+encodeURIComponent($('url').value)});
  const j = await r.json();
  $('msg').textContent = j.error && j.error !== 'ok' ? j.error : 'Added: '+$('url').value;
  $('url').value = ''; refresh();
}
async function action(id,a){
  const r = await fetch('/api/action',{method:'POST',
    headers:{'Content-Type':'application/x-www-form-urlencoded'},
    body:'id='+id+'&action='+a});
  const j = await r.json();
  if(j.error && j.error !== 'ok') $('msg').textContent = j.error;
  refresh();
}
function btn(id,a,label){ return '<button class="mini" onclick="action(&quot;'+id+'&quot;,&quot;'+a+'&quot;)">'+label+'</button>'; }
async function refresh(){
  const q = await (await fetch('/api/queue')).json();
  $('queue').innerHTML = q.map(i=>{
    const pct = i.total ? Math.min(100, Math.round(100*i.got/i.total)) : 0;
    const bar = '<span class="bar"><div style="width:'+pct+'%"></div></span>';
    let actions = '';
    if(i.status==='downloading') actions = btn(i.id,'pause','Pause')+btn(i.id,'cancel','Cancel');
    if(i.status==='paused') actions = btn(i.id,'resume','Resume')+btn(i.id,'cancel','Cancel');
    if(i.status==='queued') actions = btn(i.id,'cancel','Cancel');
    if(i.status==='failed'||i.status==='cancelled') actions = btn(i.id,'retry','Retry')+btn(i.id,'remove','Remove');
    if(i.status==='done') actions = btn(i.id,'remove','Remove');
    return '<tr><td class="st-'+i.status+'">'+esc(i.status)+'</td>'+
      '<td style="word-break:break-all">'+esc(i.url)+'</td>'+
      '<td>'+bar+' '+fmt(i.got)+' / '+fmt(i.total)+'</td>'+
      '<td>'+actions+(i.error?'<div class="err">'+esc(i.error)+'</div>':'')+'</td></tr>';
  }).join('') || '<tr><td colspan="4">Queue is empty</td></tr>';
  const f = await (await fetch('/api/files')).json();
  $('files').innerHTML = f.map(x=>'<tr><td><a href="/files/'+encodeURIComponent(x.name)+'">'+esc(x.name)+'</a></td><td>'+fmt(x.size)+'</td></tr>').join('') || '<tr><td>No files yet</td></tr>';
}
setInterval(refresh, 2000); refresh();
</script>
</body>
</html>
"""


class Handler(BaseHTTPRequestHandler):
    server_version = "PullDeck/1.0"

    def log_message(self, fmt, *args):
        pass  # keep the console quiet

    def _send(self, code, body, ctype="application/json"):
        if isinstance(body, str):
            body = body.encode("utf-8")
        self.send_response(code)
        self.send_header("Content-Type", ctype)
        self.send_header("Content-Length", str(len(body)))
        self.send_header("Cache-Control", "no-store")
        self.end_headers()
        self.wfile.write(body)

    def _json(self, obj, code=200):
        self._send(code, json.dumps(obj))

    def _form(self):
        try:
            length = int(self.headers.get("Content-Length") or 0)
        except ValueError:
            length = 0
        raw = self.rfile.read(length) if length else b""
        return urllib.parse.parse_qs(raw.decode("utf-8", "ignore"))

    def do_GET(self):
        path, _, _query = self.path.partition("?")
        if path == "/":
            body = PAGE.replace("__DOWNLOAD_DIR__", DOWNLOAD_DIR)
            self._send(200, body, "text/html; charset=utf-8")
        elif path == "/health":
            self._send(200, "ok", "text/plain")
        elif path == "/api/queue":
            with LOCK:
                self._json([public_item(i) for i in QUEUE])
        elif path == "/api/files":
            files = []
            for name in sorted(os.listdir(DOWNLOAD_DIR)):
                if name.endswith(".part"):
                    continue
                fpath = os.path.join(DOWNLOAD_DIR, name)
                if os.path.isfile(fpath):
                    files.append({"name": name,
                                  "size": os.path.getsize(fpath)})
            self._json(files)
        elif path.startswith("/files/"):
            name = os.path.basename(urllib.parse.unquote(path[7:]))
            fpath = os.path.join(DOWNLOAD_DIR, name)
            if not os.path.isfile(fpath):
                self._send(404, "not found", "text/plain")
                return
            self.send_response(200)
            self.send_header("Content-Type", "application/octet-stream")
            self.send_header("Content-Disposition",
                             "attachment; filename=\"%s\"" % name)
            self.send_header("Content-Length", str(os.path.getsize(fpath)))
            self.end_headers()
            with open(fpath, "rb") as f:
                while True:
                    chunk = f.read(CHUNK)
                    if not chunk:
                        break
                    try:
                        self.wfile.write(chunk)
                    except OSError:
                        break
        else:
            self._send(404, "not found", "text/plain")

    def do_POST(self):
        path, _, _query = self.path.partition("?")
        form = self._form()
        if path == "/api/add":
            error = add_url(form.get("url", [""])[0])
            self._json({"error": error})
        elif path == "/api/action":
            error = do_action(form.get("id", [""])[0],
                              form.get("action", [""])[0])
            self._json({"error": error})
        else:
            self._send(404, "not found", "text/plain")


# ------------------------------ CLI ------------------------------

def cli_add(url):
    data = urllib.parse.urlencode({"url": url}).encode()
    req = urllib.request.Request(
        "http://127.0.0.1:%d/api/add" % PORT, data=data)
    try:
        reply = json.loads(urllib.request.urlopen(req, timeout=10).read())
    except OSError as e:
        sys.exit("Cannot reach PullDeck on port %d (%s).\n"
                 "Start it first: python3 pulldeck.py serve" % (PORT, e))
    print("Added: " + url if reply.get("error") == "ok"
          else "Not added: " + reply.get("error", ""))


def cli_list():
    try:
        items = json.loads(urllib.request.urlopen(
            "http://127.0.0.1:%d/api/queue" % PORT, timeout=10).read())
    except OSError as e:
        sys.exit("Cannot reach PullDeck on port %d (%s)." % (PORT, e))
    if not items:
        print("Queue is empty.")
        return
    for i in items:
        print("%-8s %-12s %10d/%-10d %s" % (
            i["id"], i["status"], i["got"], i["total"], i["url"]))


def serve():
    os.makedirs(DOWNLOAD_DIR, exist_ok=True)
    load_queue()
    threading.Thread(target=dispatcher, daemon=True).start()
    server = ThreadingHTTPServer((HOST, PORT), Handler)
    server.daemon_threads = True
    print("PullDeck dashboard : http://%s:%d" % (HOST, PORT))
    print("Queue file         : %s" % QUEUE_FILE)
    print("Downloads          : %s" % DOWNLOAD_DIR)
    try:
        server.serve_forever()
    except KeyboardInterrupt:
        pass


def main():
    import argparse
    parser = argparse.ArgumentParser(
        description="PullDeck - LAN download queue manager for Host-it")
    sub = parser.add_subparsers(dest="cmd")
    sub.add_parser("serve", help="run the dashboard and worker (default)")
    c = sub.add_parser("add", help="add a URL to the running queue")
    c.add_argument("url")
    sub.add_parser("list", help="list the queue of the running server")
    args = parser.parse_args()
    if args.cmd == "add":
        cli_add(args.url)
    elif args.cmd == "list":
        cli_list()
    else:
        serve()


if __name__ == "__main__":
    main()

```

## Install and run

```bash
# 1. save the code above as pulldeck.py
# 2. start the dashboard and the download worker
python3 pulldeck.py serve
# 3. open the dashboard from any device on the LAN
#    http://<host-ip>:5110
```

## Usage

**From the dashboard:** open `http://<host-ip>:5110` from any device, paste a URL, and press Add to queue. Progress bars update every 2 seconds. Pause or cancel a running download, retry a failed one, and grab finished files from the Finished files list.

**From the CLI on the Host-it box:**

```bash
python3 pulldeck.py add https://example.com/big.iso   # queue a download
python3 pulldeck.py list                              # show queue status
```

**From other modules:**

```bash
curl http://<host-ip>:5110/api/queue     # queue as JSON
curl http://<host-ip>:5110/health        # "ok" for Uptime-Board
curl -O http://<host-ip>:5110/files/big.iso
```

## Things to Customize

- `PORT`: dashboard port (default 5110)
- `BASE_DIR`: where the queue and downloads live (default `~/.pulldeck`)
- `MAX_CONCURRENT`: parallel downloads (default 1; old hardware: keep at 1)
- `MAX_TRIES`: auto-retries when zero bytes have been downloaded (default 3)
- `MAX_SIZE_MB`: hard cap per download (default 2048)
- `CHUNK`: copy block size (default 64 KB)

## Limitations

- One download at a time by default; raise `MAX_CONCURRENT` cautiously on old hardware
- Resume needs the source server to support HTTP Range; otherwise the download restarts from zero
- Auto-retry only fires when zero bytes arrived; mid-download failures need a manual Retry
- No authentication; it is a LAN tool, same trade-off as the rest of Host-it
- Queue and files live on the host disk in `~/.pulldeck`; deleting the folder resets everything
- The dashboard polls every 2 seconds; there are no push updates

## Notes

- First run creates `~/.pulldeck/` with `queue.json` and `downloads/`; in-progress downloads are stored as `<token>.part` files and renamed on completion
- The `.part` file on disk is the source of truth for resume, so a crash between queue saves never loses progress
- A download interrupted by a restart is requeued automatically and resumes with a Range request
- Uptime-Board pairs well here: point a check at `http://<host-ip>:5110/health`
- Removing a done item from the queue keeps the finished file in `downloads/`
