# FeedDeck

## Name of the solution/contribution

FeedDeck — a self-hosted RSS/Atom reader for the LAN. Subscribe to feeds once on the old PC, let it poll them in the background, and read, star and search the incoming articles from any device in the house.

## The problem it solves

Feed readers went cloud-first: accounts, algorithms deciding the order, and a reading history sitting on someone else's server. Meanwhile the useful stuff (project blogs, changelogs, university announcements, podcast RSS) arrives as plain RSS/Atom anyway. FeedDeck keeps subscriptions, read state and stars in a local SQLite file on your own hardware and shows a clean inbox that any device on the LAN can open. No accounts, no tracking, works offline on the LAN side.

## Features

- RSS 2.0, Atom and RSS 1.0 (RDF) parsing with stdlib xml only
- Background poller thread, per-feed intervals, conditional GETs (ETag / If-Modified-Since, 304 handling)
- Unread / Starred / All filters with per-feed unread counts
- Click a title to open the article in a new tab and mark it read
- Star toggle, read/unread toggle, mark-all-read (whole inbox or one feed)
- Search over titles and summaries (LIKE with proper escaping)
- OPML import from any other reader (CLI)
- Feed errors visible in the dashboard and in the CLI list
- SQLite state in ~/.feeddeck survives restarts; per-feed item cap prunes only read, unstarred items
- `/health` endpoint for Uptime-Board

## Tech Stack

- Python 3, stdlib only: `http.server`, `sqlite3`, `xml.etree.ElementTree`, `urllib`
- Single file: `feeddeck.py`
- Vanilla JS dashboard, no build step, no pip dependencies

## Requirements

```bash
python3 --version        # 3.8+
```

## Code

`feeddeck.py`:

```python
#!/usr/bin/env python3
"""
feeddeck.py — FeedDeck: self-hosted RSS/Atom reader for the LAN.

Subscribe to feeds from any device, poll in the background with
conditional GETs, read/star/search from the web dashboard. SQLite
state, single file, Python stdlib only.

Run:  python3 feeddeck.py serve --port 5140
"""

import argparse
import calendar
import email.utils
import html
import json
import os
import re
import socket
import sqlite3
import threading
import time
import urllib.error
import urllib.parse
import urllib.request
import xml.etree.ElementTree as ET

from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

# ---------- defaults (override with CLI flags) ----------
PORT = 5140
BASE_DIR = os.path.join(os.path.expanduser("~"), ".feeddeck")
DB_PATH = os.path.join(BASE_DIR, "feeddeck.db")
POLL_SWEEP = 300           # seconds between poll sweeps
DEFAULT_INTERVAL = 60      # default per-feed poll interval, minutes
TIMEOUT = 20               # HTTP timeout per fetch, seconds
MAX_FEED_BYTES = 5 * 1024 * 1024
MAX_ITEMS_PER_FEED = 500   # keep at most this many items per feed
SUMMARY_LEN = 400          # stored summary snippet length
PAGE_LIMIT = 100           # dashboard rows per request
USER_AGENT = "FeedDeck/1.0 (+Host-it)"

SCHEMA = """
CREATE TABLE IF NOT EXISTS feeds (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    url TEXT UNIQUE NOT NULL,
    title TEXT NOT NULL DEFAULT '',
    site TEXT NOT NULL DEFAULT '',
    interval_min INTEGER NOT NULL DEFAULT 60,
    last_fetch REAL NOT NULL DEFAULT 0,
    last_ok REAL NOT NULL DEFAULT 0,
    etag TEXT NOT NULL DEFAULT '',
    modified TEXT NOT NULL DEFAULT '',
    error TEXT NOT NULL DEFAULT ''
);
CREATE TABLE IF NOT EXISTS items (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    feed_id INTEGER NOT NULL,
    guid TEXT NOT NULL,
    title TEXT NOT NULL DEFAULT '',
    link TEXT NOT NULL DEFAULT '',
    summary TEXT NOT NULL DEFAULT '',
    published REAL NOT NULL DEFAULT 0,
    fetched REAL NOT NULL,
    read INTEGER NOT NULL DEFAULT 0,
    starred INTEGER NOT NULL DEFAULT 0,
    UNIQUE (feed_id, guid)
);
CREATE INDEX IF NOT EXISTS idx_items_feed ON items (feed_id, read);
"""

DB_LOCK = threading.RLock()
_conn = None


def db():
    global _conn
    if _conn is None:
        os.makedirs(BASE_DIR, exist_ok=True)
        _conn = sqlite3.connect(DB_PATH, check_same_thread=False)
        _conn.row_factory = sqlite3.Row
        _conn.execute("PRAGMA journal_mode=WAL")
    return _conn


def to_int(v, default=0):
    try:
        return int(str(v).strip() or default)
    except (TypeError, ValueError):
        return default


def init_db():
    with DB_LOCK:
        conn = db()
        conn.executescript(SCHEMA)
        conn.commit()


# ---------- XML helpers (namespace-agnostic) ----------
def _local(el):
    if not isinstance(el.tag, str):
        return ""
    return el.tag.rsplit("}", 1)[-1].lower()


def _child(el, name):
    for c in el:
        if _local(c) == name:
            return c
    return None


def _children(el, name):
    return [c for c in el if _local(c) == name]


def _text(el, name):
    c = _child(el, name)
    return (c.text or "").strip() if c is not None else ""


def _link_of(el):
    """Alternate link href (Atom), any href, or the text of <link> (RSS)."""
    links = _children(el, "link")
    for c in links:
        href = (c.get("href") or "").strip()
        if href and (c.get("rel") or "alternate") == "alternate":
            return href
    for c in links:
        href = (c.get("href") or "").strip()
        if href:
            return href
        if (c.text or "").strip():
            return c.text.strip()
    return ""


# ---------- parsing ----------
def strip_html(s):
    s = re.sub(r"(?is)<(script|style).*?>.*?</\1>", " ", s or "")
    s = re.sub(r"<[^>]+>", " ", s)
    s = html.unescape(s)
    return re.sub(r"\s+", " ", s).strip()


def parse_iso(v):
    """Atom ISO-8601 timestamps to epoch seconds (0 if unparsable)."""
    m = re.match(
        r"(\d{4})-(\d{2})-(\d{2})[Tt ](\d{2}):(\d{2}):(\d{2})"
        r"(?:\.(\d+))?\s*(Z|z|[-+]\d{2}:?\d{2})?$",
        v.strip())
    if not m:
        return 0.0
    y, mo, d, h, mi, s = (int(m.group(i)) for i in range(1, 7))
    ts = calendar.timegm((y, mo, d, h, mi, s, 0, 0, 0))
    if m.group(7):
        ts += float("0." + m.group(7))
    off = m.group(8)
    if off and off not in ("Z", "z"):
        sign = 1 if off[0] == "+" else -1
        ts -= sign * (int(off[1:3]) * 3600 + int(off[-2:]) * 60)
    return ts


def parse_date(*vals):
    """RFC-822 first (RSS), then ISO-8601 (Atom). 0.0 if nothing parses."""
    for v in vals:
        if not v:
            continue
        v = v.strip()
        try:
            dt = email.utils.parsedate_to_datetime(v)
            if dt is not None:
                if dt.tzinfo is None:
                    return time.mktime(dt.timetuple())
                return dt.timestamp()
        except (TypeError, ValueError, OverflowError):
            pass
        ts = parse_iso(v)
        if ts:
            return ts
    return 0.0


def parse_entry(it, is_atom):
    title = strip_html(_text(it, "title"))[:200]
    link = _link_of(it)
    if is_atom:
        guid = _text(it, "id") or link or title
        published = parse_date(_text(it, "published"), _text(it, "updated"))
        body = _child(it, "content") or _child(it, "summary")
    else:
        guid = _text(it, "guid") or link or title
        published = parse_date(_text(it, "pubDate"), _text(it, "date"))
        body = _child(it, "description") or _child(it, "encoded")
    summary = ""
    if body is not None:
        summary = strip_html("".join(body.itertext()))[:SUMMARY_LEN]
    return {"guid": guid[:500], "title": title, "link": link,
            "summary": summary, "published": published}


def parse_feed(data):
    """Parse RSS 2.0 / RSS 1.0 (RDF) / Atom bytes -> (title, site, entries)."""
    root = ET.fromstring(data)
    tag = _local(root)
    if tag in ("rss", "rdf"):
        channel = _child(root, "channel") or root
        ftitle = _text(channel, "title")
        site = _link_of(channel)
        entries = [parse_entry(it, False)
                   for it in _children(channel, "item") + _children(root, "item")]
        return ftitle, site, entries
    if tag == "feed":
        ftitle = _text(root, "title")
        site = _link_of(root)
        entries = [parse_entry(it, True) for it in _children(root, "entry")]
        return ftitle, site, entries
    raise ValueError("not an RSS or Atom feed (root <%s>)" % tag)


# ---------- fetching ----------
def fetch_url(url, etag="", modified=""):
    req = urllib.request.Request(url, headers={
        "User-Agent": USER_AGENT,
        "Accept": "application/rss+xml, application/atom+xml,"
                  " application/xml, text/xml, */*",
    })
    if etag:
        req.add_header("If-None-Match", etag)
    if modified:
        req.add_header("If-Modified-Since", modified)
    with urllib.request.urlopen(req, timeout=TIMEOUT) as resp:
        data = resp.read(MAX_FEED_BYTES)
        status = getattr(resp, "status", 200)
        etag_out = resp.headers.get("ETag", "") or ""
        modified_out = resp.headers.get("Last-Modified", "") or ""
    return status, data, etag_out, modified_out


# ---------- poll / store ----------
def prune_feed(conn, feed_id):
    """Keep the newest MAX_ITEMS_PER_FEED per feed; only read+unstarred go."""
    ids = [r["id"] for r in conn.execute(
        "SELECT id FROM items WHERE feed_id=? AND starred=0 ORDER BY id DESC",
        (feed_id,)).fetchall()]
    for iid in ids[MAX_ITEMS_PER_FEED:]:
        conn.execute("DELETE FROM items WHERE read=1 AND id=?", (iid,))


def set_error(feed_id, now, message):
    with DB_LOCK:
        conn = db()
        conn.execute("UPDATE feeds SET last_fetch=?, error=? WHERE id=?",
                     (now, message, feed_id))
        conn.commit()


def poll_feed(feed_id):
    with DB_LOCK:
        row = db().execute("SELECT * FROM feeds WHERE id=?", (feed_id,)).fetchone()
    if row is None:
        return
    now = time.time()
    try:
        status, data, etag, modified = fetch_url(row["url"], row["etag"], row["modified"])
        ftitle, site, entries = parse_feed(data)
        with DB_LOCK:
            conn = db()
            if ftitle and not row["title"]:
                conn.execute("UPDATE feeds SET title=?, site=? WHERE id=?",
                             (ftitle, site, feed_id))
            for e in entries:
                if not e["guid"]:
                    continue
                conn.execute(
                    "INSERT OR IGNORE INTO items"
                    " (feed_id, guid, title, link, summary, published, fetched)"
                    " VALUES (?,?,?,?,?,?,?)",
                    (feed_id, e["guid"], e["title"], e["link"],
                     e["summary"], e["published"], now))
            prune_feed(conn, feed_id)
            conn.execute(
                "UPDATE feeds SET last_fetch=?, last_ok=?, etag=?, modified=?,"
                " error='' WHERE id=?",
                (now, now, etag, modified, feed_id))
            conn.commit()
    except urllib.error.HTTPError as e:
        if e.code == 304:
            with DB_LOCK:
                conn = db()
                conn.execute("UPDATE feeds SET last_fetch=?, error='' WHERE id=?",
                             (now, feed_id))
                conn.commit()
        else:
            set_error(feed_id, now, "HTTP %d" % e.code)
    except (OSError, ValueError, ET.ParseError) as e:
        set_error(feed_id, now, str(e)[:200])


def poll_all(force=False):
    try:
        now = time.time()
        with DB_LOCK:
            if force:
                rows = db().execute("SELECT id FROM feeds").fetchall()
            else:
                rows = db().execute(
                    "SELECT id FROM feeds WHERE last_fetch = 0"
                    " OR (last_fetch + interval_min * 60) <= ?", (now,)).fetchall()
        for r in rows:
            poll_feed(r["id"])
    except Exception:
        pass


def poller():
    while True:
        poll_all()
        time.sleep(POLL_SWEEP)


def opml_urls(path):
    """[(url, title)] for every outline with an xmlUrl in an OPML file."""
    tree = ET.parse(path)
    out = []
    for el in tree.iter():
        if _local(el) == "outline":
            url = el.get("xmlUrl") or ""
            if url:
                out.append((url.strip(), el.get("title") or el.get("text") or ""))
    return out


# ---------- web dashboard ----------
PAGE = """<!doctype html>
<html><head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>FeedDeck</title>
<style>
  :root { color-scheme: dark; }
  * { box-sizing: border-box; }
  body { font-family: system-ui, sans-serif; background:#111; color:#e5e5e5; margin:0; display:flex; min-height:100vh; }
  aside { width:250px; background:#161616; border-right:1px solid #262626; padding:16px 10px; flex-shrink:0; }
  aside h1 { font-size:1.1rem; margin:0 6px 12px; }
  .tabs { display:flex; gap:4px; margin:0 6px 10px; }
  .tabs button { flex:1; }
  .tabs button.sel { background:#1e3a8a; }
  .frow { padding:6px 8px; border-radius:6px; cursor:pointer; font-size:.82rem; display:flex; gap:6px; align-items:baseline; }
  .frow:hover { background:#222; }
  .frow.sel { background:#1e3a8a; }
  .frow .meta { margin-left:auto; color:#6b7280; }
  .frow .err { color:#f87171; font-size:.7rem; }
  .frow button { margin-left:auto; padding:0 7px; font-size:.7rem; }
  form { display:flex; gap:4px; padding:10px 6px 4px; }
  input, button { background:#1b1b1b; color:#eee; border:1px solid #333; border-radius:8px; padding:7px 9px; font-size:.8rem; }
  input[type=text] { flex:1; min-width:0; }
  button { cursor:pointer; }
  button:hover { background:#262626; }
  main { flex:1; padding:18px 22px; min-width:0; }
  .bar { display:flex; gap:10px; margin-bottom:14px; flex-wrap:wrap; }
  .bar input[type=text] { flex:1; min-width:180px; }
  #crumb { color:#9ca3af; font-size:.8rem; align-self:center; }
  .item { border:1px solid #222; border-radius:10px; padding:10px 14px; margin-bottom:8px; background:#141414; }
  .item.unread { border-left:3px solid #3b82f6; }
  .item .t { font-size:.92rem; }
  .item .t a { color:#93c5fd; text-decoration:none; }
  .item.readed .t a { color:#9ca3af; }
  .item .s { color:#9ca3af; font-size:.78rem; margin-top:4px; }
  .item .m { color:#6b7280; font-size:.72rem; margin-top:6px; display:flex; gap:10px; align-items:center; flex-wrap:wrap; }
  .item .m button { padding:2px 8px; font-size:.7rem; }
  .empty { color:#6b7280; padding:30px 0; text-align:center; font-size:.85rem; }
</style></head>
<body>
<aside>
  <h1>FeedDeck</h1>
  <div class="tabs">
    <button id="tab-unread" onclick="setState('unread')">Unread</button>
    <button id="tab-all" onclick="setState('all')">All</button>
    <button id="tab-starred" onclick="setState('starred')">Starred</button>
  </div>
  <div class="frow" onclick="selectFeed(0)"><span>All feeds</span><span class="meta" id="allcount"></span></div>
  <div id="feeds"></div>
  <form onsubmit="return addFeed(event)">
    <input id="newurl" type="text" placeholder="Add feed URL, Enter">
  </form>
  <div class="frow" style="gap:4px; padding:8px 6px;">
    <button style="flex:1" onclick="fetchNow()">Refresh now</button>
    <button style="flex:1" onclick="markAll()">All read</button>
  </div>
</aside>
<main>
  <div class="bar">
    <input id="q" type="text" placeholder="Search titles and summaries">
    <span id="crumb"></span>
  </div>
  <div id="items"><div class="empty">Loading...</div></div>
</main>
<script>
const $ = s => document.querySelector(s);
const esc = s => String(s ?? '').replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const fmtTime = t => t ? new Date(t*1000).toLocaleString() : '';
let state = 'unread', feed = 0, feeds = [], devices = [];

async function api(path, opts) { const r = await fetch(path, opts); return r.json(); }
const post = (path, body) => api(path, {method:'POST', headers:{'Content-Type':'application/json'}, body:JSON.stringify(body || {})});

function setState(s) { state = s; paintTabs(); loadItems(); }
function selectFeed(id) { feed = id; paintFeeds(); loadItems(); }
function paintTabs() {
  for (const s of ['unread', 'all', 'starred']) $('#tab-' + s).className = (s === state) ? 'sel' : '';
}

async function loadFeeds() {
  const r = await api('/api/feeds');
  feeds = r.feeds || [];
  const total = feeds.reduce((a, f) => a + (f.unread || 0), 0);
  $('#allcount').textContent = total || '';
  $('#feeds').innerHTML = feeds.map(f =>
    `<div class="frow${f.id === feed ? ' sel' : ''}" onclick="selectFeed(${f.id})">` +
    `<span>${esc(f.title || f.url)}</span>` +
    (f.error ? `<span class="err" title="${esc(f.error)}">!</span>` : '') +
    `<span class="meta">${f.unread || ''}</span>` +
    `<button onclick="delFeed(event, ${f.id})">x</button></div>`).join('');
}

async function delFeed(ev, id) {
  ev.stopPropagation();
  if (!confirm('Remove this feed and its items?')) return;
  await post('/api/feeds/delete', {id: id});
  if (feed === id) feed = 0;
  loadFeeds(); loadItems();
}

async function loadItems() {
  const q = $('#q').value.trim();
  const r = await api('/api/items?state=' + state + '&feed=' + feed + '&q=' + encodeURIComponent(q));
  const f = feeds.find(x => x.id === feed);
  $('#crumb').textContent = f ? ('feed: ' + (f.title || f.url)) : '';
  $('#items').innerHTML = r.items.map(i =>
    `<div class="item${i.read ? ' readed' : ' unread'}">` +
    `<div class="t"><a href="${esc(i.link || '#')}" target="_blank" rel="noopener" onclick="markRead(${i.id})">${esc(i.title || i.link || '(untitled)')}</a></div>` +
    (i.summary ? `<div class="s">${esc(i.summary)}</div>` : '') +
    `<div class="m"><span>${esc(i.feed)}</span><span>${fmtTime(i.published)}</span>` +
    `<button onclick="toggleRead(${i.id}, ${i.read ? 0 : 1})">${i.read ? 'unread' : 'read'}</button>` +
    `<button onclick="toggleStar(${i.id}, ${i.starred ? 0 : 1})">${i.starred ? 'unstar' : 'star'}</button></div></div>`
  ).join('') || '<div class="empty">Nothing here. Add a feed or change the filter.</div>';
}

async function markRead(id) { await post('/api/read', {id: id, read: 1}); loadFeeds(); }
async function toggleRead(id, val) { await post('/api/read', {id: id, read: val}); loadFeeds(); loadItems(); }
async function toggleStar(id, val) { await post('/api/star', {id: id, starred: val}); loadItems(); }
async function markAll() { await post('/api/read-all', {feed: feed}); loadFeeds(); loadItems(); }

async function fetchNow() {
  await post('/api/fetch', {});
  setTimeout(() => { loadFeeds(); loadItems(); }, 4000);
}

async function addFeed(ev) {
  ev.preventDefault();
  const url = $('#newurl').value.trim();
  if (!url) return false;
  const r = await post('/api/feeds/add', {url: url});
  if (r.error) alert(r.error);
  $('#newurl').value = '';
  feed = 0; state = 'unread';
  paintTabs();
  setTimeout(() => { loadFeeds(); loadItems(); }, 2500);
  return false;
}

let deb;
$('#q').oninput = () => { clearTimeout(deb); deb = setTimeout(loadItems, 250); };

paintTabs(); loadFeeds(); loadItems();
setInterval(() => { loadFeeds(); loadItems(); }, 60000);
</script>
</body></html>
"""


class Handler(BaseHTTPRequestHandler):
    server_version = "FeedDeck/1.0"

    def log_message(self, fmt, *args):
        pass

    def _send(self, code, body, ctype="text/html; charset=utf-8"):
        if isinstance(body, str):
            body = body.encode("utf-8")
        self.send_response(code)
        self.send_header("Content-Type", ctype)
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        try:
            self.wfile.write(body)
        except (BrokenPipeError, ConnectionResetError):
            pass

    def _json(self, obj, code=200):
        self._send(code, json.dumps(obj), "application/json; charset=utf-8")

    def _body(self):
        try:
            length = int(self.headers.get("Content-Length", "0") or "0")
        except ValueError:
            length = 0
        if length <= 0:
            return {}
        try:
            return json.loads(self.rfile.read(length).decode("utf-8"))
        except (ValueError, UnicodeDecodeError):
            return {}

    def do_GET(self):
        parts = urllib.parse.urlparse(self.path)
        path, qs = parts.path, urllib.parse.parse_qs(parts.query)
        try:
            if path == "/":
                self._send(200, PAGE)
            elif path == "/health":
                self._send(200, "ok", "text/plain")
            elif path == "/api/feeds":
                self.api_feeds()
            elif path == "/api/items":
                self.api_items(qs)
            else:
                self._json({"error": "not found"}, 404)
        except Exception as e:
            self._json({"error": str(e)[:200]}, 500)

    def do_POST(self):
        path = urllib.parse.urlparse(self.path).path
        data = self._body()
        try:
            if path == "/api/feeds/add":
                self.api_feed_add(data)
            elif path == "/api/feeds/delete":
                self.api_feed_delete(data)
            elif path == "/api/fetch":
                self.api_fetch()
            elif path == "/api/read":
                self.api_flag(data, "read")
            elif path == "/api/star":
                self.api_flag(data, "starred")
            elif path == "/api/read-all":
                self.api_read_all(data)
            else:
                self._json({"error": "not found"}, 404)
        except Exception as e:
            self._json({"error": str(e)[:200]}, 500)

    def api_feeds(self):
        with DB_LOCK:
            rows = db().execute(
                "SELECT f.id, f.title, f.site, f.url, f.interval_min, f.error,"
                " (SELECT COUNT(*) FROM items i WHERE i.feed_id = f.id AND i.read = 0)"
                " AS unread FROM feeds f"
                " ORDER BY f.title COLLATE NOCASE, f.id").fetchall()
        self._json({"feeds": [dict(r) for r in rows]})

    def api_items(self, qs):
        state = (qs.get("state", ["unread"])[0] or "unread")
        feed = to_int(qs.get("feed", ["0"])[0])
        q = (qs.get("q", [""])[0] or "").strip()
        limit = min(max(to_int(qs.get("limit", [str(PAGE_LIMIT)])[0], PAGE_LIMIT), 1), 500)
        clauses, params = [], []
        if state == "unread":
            clauses.append("i.read = 0")
        elif state == "starred":
            clauses.append("i.starred = 1")
        if feed:
            clauses.append("i.feed_id = ?")
            params.append(feed)
        if q:
            esc_q = q.replace("\\", "\\\\").replace("%", "\\%").replace("_", "\\_")
            like = "%" + esc_q + "%"
            clauses.append("(i.title LIKE ? ESCAPE '\\' OR i.summary LIKE ? ESCAPE '\\')")
            params += [like, like]
        where = (" AND ".join(clauses)) or "1=1"
        with DB_LOCK:
            rows = db().execute(
                "SELECT i.id, i.feed_id, f.title AS feed, i.guid, i.title, i.link,"
                " i.summary, i.published, i.read, i.starred"
                " FROM items i JOIN feeds f ON f.id = i.feed_id"
                " WHERE " + where +
                " ORDER BY i.published DESC, i.id DESC LIMIT " + str(limit),
                params).fetchall()
        self._json({"items": [dict(r) for r in rows]})

    def api_feed_add(self, data):
        url = (data.get("url") or "").strip()
        if not url:
            return self._json({"error": "url required"}, 400)
        if "://" not in url:
            url = "http://" + url
        parsed = urllib.parse.urlparse(url)
        if parsed.scheme not in ("http", "https") or not parsed.netloc:
            return self._json({"error": "bad url"}, 400)
        interval = max(5, to_int(data.get("interval_min"), DEFAULT_INTERVAL))
        with DB_LOCK:
            conn = db()
            existing = conn.execute("SELECT id FROM feeds WHERE url=?", (url,)).fetchone()
            if existing:
                return self._json({"ok": True, "id": existing["id"], "existing": True})
            cur = conn.execute("INSERT INTO feeds (url, interval_min) VALUES (?,?)",
                               (url, interval))
            conn.commit()
            fid = cur.lastrowid
        threading.Thread(target=poll_feed, args=(fid,), daemon=True).start()
        self._json({"ok": True, "id": fid})

    def api_feed_delete(self, data):
        fid = to_int(data.get("id"))
        with DB_LOCK:
            conn = db()
            conn.execute("DELETE FROM items WHERE feed_id=?", (fid,))
            conn.execute("DELETE FROM feeds WHERE id=?", (fid,))
            conn.commit()
        self._json({"ok": True})

    def api_fetch(self):
        threading.Thread(target=poll_all, args=(True,), daemon=True).start()
        self._json({"ok": True, "started": True})

    def api_flag(self, data, field):
        iid = to_int(data.get("id"))
        col = {"read": "read", "starred": "starred"}[field]
        val = 1 if data.get(field) in (True, 1, "1", "true", "on") else 0
        with DB_LOCK:
            conn = db()
            conn.execute("UPDATE items SET %s=? WHERE id=?" % col, (val, iid))
            conn.commit()
        self._json({"ok": True})

    def api_read_all(self, data):
        fid = to_int(data.get("feed"))
        with DB_LOCK:
            conn = db()
            if fid:
                conn.execute("UPDATE items SET read=1 WHERE feed_id=?", (fid,))
            else:
                conn.execute("UPDATE items SET read=1")
            conn.commit()
        self._json({"ok": True})


# ---------- CLI ----------
def lan_ip():
    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    try:
        s.connect(("10.255.255.255", 1))
        return s.getsockname()[0]
    except OSError:
        return "127.0.0.1"
    finally:
        s.close()


def srv_call(path, payload=None):
    url = "http://127.0.0.1:%d%s" % (PORT, path)
    if payload is None:
        with urllib.request.urlopen(url, timeout=TIMEOUT) as r:
            return json.loads(r.read().decode("utf-8"))
    req = urllib.request.Request(
        url, data=json.dumps(payload).encode("utf-8"),
        headers={"Content-Type": "application/json"}, method="POST")
    with urllib.request.urlopen(req, timeout=TIMEOUT) as r:
        return json.loads(r.read().decode("utf-8"))


def cmd_serve(args):
    global PORT, DB_PATH
    PORT = args.port
    if args.db:
        DB_PATH = os.path.abspath(os.path.expanduser(args.db))
    init_db()
    threading.Thread(target=poller, daemon=True).start()
    print("[feeddeck] dashboard http://%s:%d  db=%s" % (lan_ip(), PORT, DB_PATH))
    ThreadingHTTPServer(("0.0.0.0", PORT), Handler).serve_forever()


def cmd_add(args):
    r = srv_call("/api/feeds/add", {"url": args.url})
    if r.get("error"):
        raise SystemExit("error: " + r["error"])
    print("feed id %s%s" % (r["id"], " (already subscribed)" if r.get("existing") else ""))


def cmd_list(args):
    r = srv_call("/api/feeds")
    for f in r["feeds"]:
        err = ("  ERROR: " + f["error"]) if f["error"] else ""
        print("%3d  %-40s unread=%-4d %s%s" % (
            f["id"], (f["title"] or f["url"])[:40], f["unread"], f["url"], err))


def cmd_fetch(args):
    srv_call("/api/fetch", {})
    print("asked the server to poll all feeds now")


def cmd_import(args):
    urls = opml_urls(args.file)
    if not urls:
        raise SystemExit("no feed outlines found in %s" % args.file)
    for url, title in urls:
        r = srv_call("/api/feeds/add", {"url": url})
        if r.get("error"):
            print("%-50s -> error: %s" % (url[:50], r["error"]))
        else:
            print("%-50s -> id %s" % (url[:50], r["id"]))
    print("imported %d feeds" % len(urls))


def main():
    ap = argparse.ArgumentParser(description="FeedDeck — self-hosted RSS/Atom reader")
    sub = ap.add_subparsers(dest="cmd")
    p_serve = sub.add_parser("serve", help="run the server (default)")
    p_serve.add_argument("--port", type=int, default=PORT)
    p_serve.add_argument("--db", default="", help="SQLite database path")
    p_add = sub.add_parser("add", help="subscribe to a feed URL via the running server")
    p_add.add_argument("url")
    sub.add_parser("list", help="list feeds with unread counts and errors")
    sub.add_parser("fetch", help="ask the running server to poll all feeds now")
    p_imp = sub.add_parser("import", help="import feeds from an OPML file")
    p_imp.add_argument("file")
    args = ap.parse_args()
    if args.cmd is None:
        args.cmd = "serve"
        args.port = PORT
        args.db = ""
    {"serve": cmd_serve, "add": cmd_add, "list": cmd_list,
     "fetch": cmd_fetch, "import": cmd_import}[args.cmd](args)


if __name__ == "__main__":
    main()
```

## Install and run

```bash
# 1. Save the code
nano feeddeck.py        # paste the code, save

# 2. Start it
python3 feeddeck.py serve --port 5140
```

First run prints the address:

```
[feeddeck] dashboard http://192.168.1.10:5140  db=/home/you/.feeddeck/feeddeck.db
```

Open `http://<server-ip>:5140` from any device on the LAN.

Optional: run it as a service. Create `/etc/systemd/system/feeddeck.service`:

```ini
[Unit]
Description=FeedDeck RSS/Atom reader
After=network-online.target

[Service]
ExecStart=/usr/bin/python3 /path/to/feeddeck.py serve --port 5140
Restart=always
User=youruser

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable --now feeddeck
```

## Usage

1. **Add a feed**: paste a URL into the sidebar form and press Enter. The first fetch happens immediately in a background thread; the feed's title and unread count appear on the next dashboard refresh (a few seconds). The CLI works too: `python3 feeddeck.py add https://example.com/feed.xml`.
2. **Read**: the dashboard opens on the Unread filter. Click a title to open the article in a new tab and mark it read. The `read`/`unread` button flips the state manually, the `star`/`unstar` button pins an item to the Starred filter, and All shows everything.
3. **Organise**: search matches titles and summaries. `All read` marks the current feed (or the whole inbox) as read. `Refresh now` asks the server to poll every feed immediately; otherwise each feed is polled per its interval by the background thread.
4. **OPML import**: export your subscriptions from any other reader, then `python3 feeddeck.py import subscriptions.opml` (the server must be running). `python3 feeddeck.py list` shows feeds with unread counts and errors.
5. **From other modules**: `GET /api/feeds`, `GET /api/items?state=unread&limit=20`, `GET /api/items?q=exam`, `POST /api/feeds/add` with `{"url": "..."}`, `POST /api/read` with `{"id": 12, "read": 1}`, `POST /api/star`, `POST /api/read-all` with optional `{"feed": 3}`, `POST /api/fetch`. Uptime-Board can poll `http://<server-ip>:5140/health`.

## Things to customize

At the top of `feeddeck.py`:

- `PORT = 5140` — web port (`--port`)
- `DB_PATH` — SQLite database, default `~/.feeddeck/feeddeck.db` (`serve --db`)
- `DEFAULT_INTERVAL = 60` — default per-feed poll interval in minutes (per-feed override via `POST /api/feeds/add` with `interval_min`)
- `POLL_SWEEP = 300` — seconds between poller sweeps
- `MAX_ITEMS_PER_FEED = 500` — per-feed item cap; only read, unstarred items are pruned
- `SUMMARY_LEN = 400` — stored summary snippet length
- `TIMEOUT = 20` — HTTP timeout per fetch
- `USER_AGENT` — sent with every feed request; some sites reject unknown agents

## Limitations

- Public HTTP(S) feeds only: no cookies, no logins, no JavaScript-only "feeds" that are actually HTML pages.
- Feeds with broken or self-signed TLS certificates fail by design; the error shows in the dashboard and CLI.
- Summaries are stored as text snippets; reading the full article opens the source site.
- Polling only: no push (WebSub), so updates arrive at most one poll interval late.
- One shared inbox: no per-user accounts, read state is shared by everyone on the LAN.
- Parsing is best-effort: broken or non-RSS/Atom responses are rejected with an error badge.
- Plain HTTP. Use CertForge to put it behind HTTPS on the LAN.

## Notes

- State lives in `~/.feeddeck/`; back up `feeddeck.db` to move subscriptions and read state.
- The CLI talks to a running server on `127.0.0.1:PORT` (like PullDeck's CLI); start `serve` first.
- Items are deduplicated per feed by guid (falling back to the link, then the title), so re-publishing a corrected entry does not duplicate it.
- The per-feed cap never deletes unread or starred items; mark things read to let pruning work.
- A feed answering 304 Not Modified is normal: it means nothing changed since the last poll.
- SQLite runs in WAL mode with one shared connection guarded by a lock, so the poller threads and the web handlers share state safely on old hardware.
