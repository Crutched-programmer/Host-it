# PageKeeper

> A scheduled webpage archiver and offline reading dashboard for your Host-it server. It keeps timestamped snapshots of a reading list, extracts a clean text version of every page, and serves it all on your LAN so you can read anything from any device, even after the original page changes or disappears.

## The Problem It Solves

Browser bookmarks rot. Articles get edited, paywalled, or deleted, and JavaScript-heavy pages rarely reload the same way twice. Existing self-hosted "read it later" tools (ArchiveBox and friends) expect Docker, a database, and headless Chrome, which is too much for an old PC with 4 GB of RAM. The other Host-it modules share files, links, and notes, but nothing archives web content itself. PageKeeper fetches a plain list of URLs on a schedule, stores each fetch as a snapshot, and gives every device on the LAN a dashboard to read them.

## Features

- Scheduled fetch rounds for a list of pages (default every 6 hours), plus a "Fetch all now" button
- Every snapshot is saved twice: raw HTML, and a clean extracted plain-text version for reliable reading
- Auto-prunes old snapshots, keeping a fixed number per page so storage never grows unbounded
- LAN dashboard with per-page status (ok / failed / waiting), last fetch time, size, latency, and error messages
- Read the latest HTML or text of any page from any device on the network
- Add or remove pages from the web UI, no file editing needed
- JSON API at `/api/pages` so other Host-it modules can read the archive state
- Pure Python standard library, single file, zero pip installs

## Tech Stack

- Python 3.7+
- `http.server` (ThreadingHTTPServer dashboard)
- `urllib.request` (page fetching)
- `html.parser` (title and text extraction)
- JSON (index and config storage)

## Requirements

Only Python is needed. Verify it in a terminal:

```bash
python3 --version
```

Anything 3.7 or newer works. Linux or WSL, as for the rest of Host-it.

## Code

Save the following as `pagekeeper.py`:

```python
#!/usr/bin/env python3
"""
PageKeeper: scheduled webpage archiver and offline reading dashboard.

Keeps timestamped snapshots of a list of web pages, extracts a clean text
version of each, and serves a LAN dashboard to browse them. Pure Python 3
standard library, single file.
"""

import html
import json
import os
import re
import shutil
import threading
import time
import urllib.request
from datetime import datetime
from html.parser import HTMLParser
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import parse_qs, unquote

# ----------------------------- CONFIG -----------------------------
PORT = 5500               # dashboard port
FETCH_INTERVAL = 21600    # seconds between fetch rounds (21600 = 6 hours)
FETCH_TIMEOUT = 20        # seconds before a page fetch gives up
FETCH_DELAY = 2           # seconds between fetching two pages
MAX_PAGE_BYTES = 5242880  # 5 MB cap per page, protects old hardware
KEEP_SNAPSHOTS = 10       # snapshots kept per page; older ones are deleted
USER_AGENT = "PageKeeper/1.0"
# -------------------------------------------------------------------

HOME = os.path.expanduser("~/.pagekeeper")
PAGES_FILE = os.path.join(HOME, "pages.json")
PAGES_DIR = os.path.join(HOME, "pages")

DEFAULT_PAGES = [
    "https://news.ycombinator.com/",
]

TEXT_TAGS = {"p", "h1", "h2", "h3", "h4", "h5", "h6", "li", "blockquote",
             "pre", "div", "td", "th", "caption", "figcaption", "dd", "dt",
             "tr", "section", "article"}
SKIP_TAGS = {"script", "style", "noscript", "template", "head"}

_pages = {}  # slug -> {"url", "title", "last": {...}, "snapshots": [ts, ...]}
_lock = threading.Lock()
_fetch_now = threading.Event()


class TextExtractor(HTMLParser):
    """Pull visible text and the <title> out of an HTML document."""

    def __init__(self):
        super().__init__(convert_charrefs=True)
        self.parts = []
        self.title = ""
        self._in_title = False
        self._skip = 0

    def handle_starttag(self, tag, attrs):
        if tag == "title":
            self._in_title = True
        elif tag in SKIP_TAGS:
            self._skip += 1
        elif tag in TEXT_TAGS:
            self.parts.append("\n")

    def handle_endtag(self, tag):
        if tag == "title":
            self._in_title = False
        elif tag in SKIP_TAGS and self._skip > 0:
            self._skip -= 1
        elif tag in TEXT_TAGS:
            self.parts.append("\n")

    def handle_data(self, data):
        if self._in_title:
            self.title += data.strip()
        elif self._skip == 0:
            self.parts.append(data)


def extract_text(page_bytes, headers):
    """Return (title, plain_text) for a fetched page."""
    charset = "utf-8"
    match = re.search(r"charset=([\w\-]+)", headers.get("Content-Type", ""))
    if match:
        charset = match.group(1)
    try:
        text = page_bytes.decode(charset, errors="replace")
    except LookupError:
        text = page_bytes.decode("utf-8", errors="replace")
    parser = TextExtractor()
    try:
        parser.feed(text)
    except Exception:
        pass
    plain = re.sub(r"\n{3,}", "\n\n", "".join(parser.parts))
    return parser.title.strip()[:200], plain.strip()


def slug_for(url):
    """Stable, filesystem-safe name for a URL."""
    s = re.sub(r"^https?://", "", url.strip().lower())
    s = re.sub(r"[^a-z0-9._-]+", "_", s).strip("_")
    return s[:80] or "page"


def fetch_page(url):
    """GET the URL. Returns (body_bytes, headers, latency_ms)."""
    req = urllib.request.Request(url, headers={"User-Agent": USER_AGENT})
    start = time.monotonic()
    with urllib.request.urlopen(req, timeout=FETCH_TIMEOUT) as resp:
        body = resp.read(MAX_PAGE_BYTES)
        headers = resp.headers
    return body, headers, int((time.monotonic() - start) * 1000)


def snapshot(url):
    """Fetch one page, save its html+text snapshots, return a result entry."""
    slug = slug_for(url)
    out_dir = os.path.join(PAGES_DIR, slug)
    os.makedirs(out_dir, exist_ok=True)
    ts = datetime.now().strftime("%Y%m%d-%H%M%S")
    try:
        body, headers, ms = fetch_page(url)
        title, plain = extract_text(body, headers)
        with open(os.path.join(out_dir, ts + ".html"), "wb") as f:
            f.write(body)
        with open(os.path.join(out_dir, ts + ".txt"), "w", encoding="utf-8") as f:
            if title:
                f.write(title + "\n" + "=" * min(len(title), 60) + "\n\n")
            f.write(plain or "(no readable text found)")
        entry = {"ts": ts, "ok": True, "error": "", "title": title,
                 "ms": ms, "size": len(body)}
    except Exception as exc:
        entry = {"ts": ts, "ok": False, "error": str(exc)[:120], "title": "",
                 "ms": 0, "size": 0}
    return slug, entry


def prune(slug, snapshots):
    """Delete the oldest snapshot files past KEEP_SNAPSHOTS."""
    out_dir = os.path.join(PAGES_DIR, slug)
    while len(snapshots) > KEEP_SNAPSHOTS:
        old = snapshots.pop(0)
        for ext in (".html", ".txt"):
            path = os.path.join(out_dir, old + ext)
            if os.path.exists(path):
                os.remove(path)


def save_index():
    tmp = PAGES_FILE + ".tmp"
    with open(tmp, "w") as f:
        json.dump(_pages, f, indent=1)
    os.replace(tmp, PAGES_FILE)


def load():
    if os.path.exists(PAGES_FILE):
        try:
            with open(PAGES_FILE) as f:
                data = json.load(f)
            for slug, rec in data.items():
                rec.setdefault("title", "")
                rec.setdefault("last", {})
                rec.setdefault("snapshots", [])
                _pages[slug] = rec
            return
        except (OSError, ValueError):
            pass
    for url in DEFAULT_PAGES:
        _pages[slug_for(url)] = {"url": url, "title": "", "last": {},
                                 "snapshots": []}
    save_index()


def run_fetcher():
    while True:
        with _lock:
            urls = [rec["url"] for rec in _pages.values()]
        for url in urls:
            slug, entry = snapshot(url)
            with _lock:
                rec = _pages.get(slug)
                if rec is not None and rec["url"] == url:
                    rec["title"] = entry["title"] or rec["title"]
                    rec["last"] = {k: entry[k]
                                   for k in ("ts", "ok", "error", "ms", "size")}
                    if entry["ok"]:
                        rec["snapshots"].append(entry["ts"])
                        prune(slug, rec["snapshots"])
                    save_index()
            time.sleep(FETCH_DELAY)
        _fetch_now.wait(FETCH_INTERVAL)
        _fetch_now.clear()


PAGE = """<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta http-equiv="refresh" content="120">
<title>PageKeeper</title>
<style>
body { font-family: system-ui, sans-serif; background: #111; color: #eee;
       max-width: 760px; margin: 40px auto; padding: 0 16px; }
h1 { font-size: 1.4rem; }
.sub { color: #9aa; }
.card { background: #1c1c1c; border: 1px solid #333; border-radius: 10px;
        padding: 14px 16px; margin: 14px 0; }
.dot { display: inline-block; width: 11px; height: 11px; border-radius: 50%; }
.up { background: #2ecc71; }
.down { background: #e74c3c; }
.wait { background: #888; }
.t { color: #eee; font-weight: 600; text-decoration: none; margin-left: 8px; }
.url { color: #9aa; font-size: 0.85rem; margin-left: 8px; word-break: break-all; }
.meta { color: #bbb; font-size: 0.85rem; margin-top: 8px; }
.err { color: #e74c3c; font-size: 0.85rem; margin-top: 6px; word-break: break-all; }
.links { margin-top: 6px; font-size: 0.85rem; }
.links a { color: #6db3f2; margin-right: 10px; }
.rm { background: none; color: #e74c3c; border: 0; cursor: pointer;
      float: right; font-size: 0.8rem; }
input { background: #111; color: #eee; border: 1px solid #444;
        border-radius: 6px; padding: 6px 8px; margin: 4px 6px 4px 0; width: 60%; }
button { background: #2d6cdf; color: #fff; border: 0; border-radius: 6px;
         padding: 7px 12px; cursor: pointer; }
</style>
</head>
<body>
<h1>PageKeeper</h1>
<p class="sub">__COUNT__ pages, fetch round every __INTERVAL__ seconds</p>
__BODY__
<form method="post" action="/add">
<p><b>Add page</b></p>
<input name="url" placeholder="https://example.com/article" required>
<button>Add</button>
</form>
<form method="post" action="/fetch">
<button>Fetch all now</button>
</form>
</body>
</html>
"""


def fmt_size(n):
    if n >= 1048576:
        return "%.1f MB" % (n / 1048576)
    return "%.0f KB" % (n / 1024)


def render_page():
    with _lock:
        items = [(slug, dict(rec)) for slug, rec in sorted(_pages.items())]
    blocks = []
    for slug, rec in items:
        last = rec["last"]
        title = rec["title"] or rec["url"]
        if not last:
            dot, state = "wait", "no snapshot yet"
        elif last["ok"]:
            dot, state = "up", "ok"
        else:
            dot, state = "down", "failed"
        meta = "%s | %s snapshot%s | fetched %s" % (
            state, len(rec["snapshots"]),
            "" if len(rec["snapshots"]) == 1 else "s",
            last.get("ts", "-"))
        if last.get("size"):
            meta += " | %s | %s ms" % (fmt_size(last["size"]),
                                       last.get("ms", "-"))
        err = ('<div class="err">%s</div>' % html.escape(last["error"])) \
            if last and not last["ok"] else ""
        blocks.append(
            '<div class="card">'
            '<form method="post" action="/remove">'
            '<input type="hidden" name="url" value="%s">'
            '<button class="rm">remove</button></form>'
            '<span class="dot %s"></span><a class="t" href="/view/%s">%s</a>'
            '<span class="url">%s</span>'
            '<div class="meta">%s</div>%s'
            '<div class="links"><a href="/view/%s">latest html</a>'
            '<a href="/text/%s">latest text</a></div>'
            '</div>' % (html.escape(rec["url"]), dot, slug, html.escape(title),
                        html.escape(rec["url"]), meta, err, slug, slug))
    body = "\n".join(blocks) or '<p class="sub">No pages yet. Add one below.</p>'
    return (PAGE.replace("__COUNT__", str(len(items)))
                .replace("__INTERVAL__", str(FETCH_INTERVAL))
                .replace("__BODY__", body))


class Handler(BaseHTTPRequestHandler):
    def _send(self, code, body, ctype):
        self.send_response(code)
        self.send_header("Content-Type", ctype)
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def _latest_file(self, slug, ext):
        with _lock:
            rec = _pages.get(slug)
            snaps = list(rec["snapshots"]) if rec else []
        while snaps:
            path = os.path.join(PAGES_DIR, slug, snaps[-1] + ext)
            if os.path.exists(path):
                with open(path, "rb") as f:
                    return f.read()
            snaps.pop()
        return None

    def do_GET(self):
        path = self.path.split("?")[0].rstrip("/") or "/"
        if path == "/api/pages":
            with _lock:
                data = {k: dict(v) for k, v in _pages.items()}
            self._send(200, json.dumps(data, indent=1).encode(),
                       "application/json")
        elif path.startswith("/view/"):
            slug = unquote(path[len("/view/"):])
            body = self._latest_file(slug, ".html")
            if body is None:
                self._send(404, b"No snapshot yet", "text/plain")
            else:
                self._send(200, body, "text/html; charset=utf-8")
        elif path.startswith("/text/"):
            slug = unquote(path[len("/text/"):])
            body = self._latest_file(slug, ".txt")
            if body is None:
                self._send(404, b"No snapshot yet", "text/plain")
            else:
                text = body.decode("utf-8", errors="replace")
                self._send(200, ("<pre>" + html.escape(text) + "</pre>").encode(),
                           "text/html; charset=utf-8")
        else:
            self._send(200, render_page().encode(), "text/html; charset=utf-8")

    def do_POST(self):
        length = int(self.headers.get("Content-Length", 0))
        form = parse_qs(self.rfile.read(length).decode())
        url = form.get("url", [""])[0].strip()[:500]
        with _lock:
            if self.path == "/add" and url:
                slug = slug_for(url)
                if slug not in _pages:
                    _pages[slug] = {"url": url, "title": "", "last": {},
                                    "snapshots": []}
                save_index()
                _fetch_now.set()
            elif self.path == "/remove" and url:
                slug = slug_for(url)
                rec = _pages.pop(slug, None)
                if rec is not None:
                    shutil.rmtree(os.path.join(PAGES_DIR, slug),
                                  ignore_errors=True)
                save_index()
            elif self.path == "/fetch":
                _fetch_now.set()
        self.send_response(303)
        self.send_header("Location", "/")
        self.end_headers()

    def log_message(self, *args):
        pass


def main():
    os.makedirs(PAGES_DIR, exist_ok=True)
    load()
    threading.Thread(target=run_fetcher, daemon=True).start()
    server = ThreadingHTTPServer(("0.0.0.0", PORT), Handler)
    print("PageKeeper running: http://0.0.0.0:%d" % PORT)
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

# Save the code as pagekeeper.py, then run it
python3 pagekeeper.py
```

The dashboard is at `http://<server-ip>:5500`. The first run creates `~/.pagekeeper/` with one example page. Remove it from the UI and add your real reading list.

## Usage

Open `http://<server-ip>:5500` from any device on the LAN. Each card shows the page title, a status dot (green ok, red failed, gray waiting), the last fetch time, snapshot count, size, and latency, plus the error message if a fetch failed.

- "latest html" opens the raw HTML of the newest snapshot.
- "latest text" opens the extracted plain-text version, which is the reliable way to read the page.
- "Fetch all now" starts an immediate fetch round; the next scheduled round follows `FETCH_INTERVAL` seconds after it finishes.
- Add a page with the form at the bottom. The page is fetched immediately on add.
- Remove a page with the "remove" button on its card; its snapshots are deleted too.

Read the archive state as JSON from other scripts:

```bash
curl http://<server-ip>:5500/api/pages
```

Snapshots also live on disk under `~/.pagekeeper/pages/<page-slug>/`, named by timestamp (`20261214-153000.html` and `.txt`), so you can grep or back them up directly.

## Things to Customize

All options live in the CONFIG block at the top of `pagekeeper.py`:

- `PORT` (5500): dashboard port
- `FETCH_INTERVAL` (21600): seconds between fetch rounds; 21600 is 6 hours
- `FETCH_TIMEOUT` (20): seconds before a slow page counts as failed
- `FETCH_DELAY` (2): pause between two page fetches; raise it to be gentler on the sites you archive
- `MAX_PAGE_BYTES` (5 MB): per-page download cap
- `KEEP_SNAPSHOTS` (10): snapshots kept per page; raise for a deeper history, lower to save disk
- `USER_AGENT`: string sent with every request; some sites serve different content to unknown agents
- `DEFAULT_PAGES`: pages seeded into the UI on first run

## Limitations

- No JavaScript rendering: pages that build their content client-side archive incomplete. The text view shows whatever the raw HTML contains.
- Only HTML is saved, not images or CSS, so the "latest html" view of image-heavy pages looks broken. The text view is the way to read.
- No cookies or login support, so pages behind a sign-in cannot be archived.
- Fetching is sequential; a long watchlist takes a while per round by design (`FETCH_DELAY` between pages).
- Archived HTML is served as-is from the dashboard, so scripts inside archived pages run in the dashboard's origin. Intended for trusted LANs only.
- Slugs are truncated at 80 characters; two URLs that become identical after slugification collide into one entry.
- No authentication on the dashboard; anyone on the LAN can add or remove pages.
- Timestamps use the server's local time.

## Notes

- Data lives in `~/.pagekeeper/`: `pages.json` (the index: URLs, titles, status, snapshot lists) and `pages/<slug>/` (the snapshot files). Delete `pages.json` to reset the index but keep the files, or remove the whole folder for a clean start.
- To start it at boot, add a systemd unit or a `@reboot` cron entry pointing at `python3 /path/to/pagekeeper.py`.
- The `/api/pages` endpoint makes PageKeeper easy to pair with other modules: Uptime-Board can watch `http://127.0.0.1:5500` so you know the archiver itself is alive.
- The fetcher sleeps `FETCH_INTERVAL` between rounds but never mid-round, so changing `FETCH_INTERVAL` takes effect at the next round boundary.
- In WSL, the dashboard is reachable from Windows at `localhost:5500`; other LAN devices need the WSL IP.