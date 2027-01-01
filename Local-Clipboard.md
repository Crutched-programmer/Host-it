<h1>Local-Clipboard (ClipStack v2)</h1>
<h2>A local clipboard history manager, rebuilt: every copy saved to SQLite, deduplicated, searchable from a LAN web dashboard on port 7050 or a terminal TUI.</h2>

---

## The Problem It Solves

You copied something, then copied something else over it. It's gone. ClipStack means it's never gone. And because the clipboard is trapped on one machine, the v2 rebuild adds the missing half: a web dashboard, so you can search and re-copy old clips from any device on the LAN, not just the machine you copied on.

---

## Features

- Background watcher captures every clipboard change into SQLite (`~/.clipstack/clips.db`)
- Exact-duplicate guard: re-copying the newest clip does not create a second entry (older clips deliberately re-surface at the top)
- History capped at 2000 clips, oldest pruned automatically
- Web dashboard on port 7050: live search, preview panel, Copy and Delete from any LAN device
- Copy works from plain-HTTP pages: `navigator.clipboard` with an `execCommand` fallback
- Terminal TUI (`pick`): type to filter, arrows to move, Enter to re-copy
- One-time migration of the old `clips.txt` format (JSON lines) into SQLite
- `/health` endpoint for Uptime-Board

---

## Tech Stack

- Python 3.7+ standard library: `http.server`, `sqlite3`, `threading`, `curses`
- `pyperclip` for clipboard access (needs `xclip` or `xsel` on Linux)
- Plain HTML + JavaScript dashboard, no frameworks

---

## Requirements

```bash
python3 --version        # needs 3.7 or newer
pip install pyperclip    # clipboard access
sudo apt install xclip   # or xsel; needed by pyperclip on Linux
```

Port 7050 must be free.

---

## Code

Save as `clipstack.py`:

```python
#!/usr/bin/env python3
"""
ClipStack - persistent clipboard history with SQLite storage and a LAN dashboard.

Every copy is saved to SQLite, deduplicated, searchable from a web dashboard
on port 7050 or a terminal TUI.

Deps: Python 3 stdlib + pyperclip (needs xclip or xsel on Linux):
    pip install pyperclip
"""

import argparse
import curses
import hashlib
import json
import os
import sqlite3
import sys
import threading
import time
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import parse_qs, urlparse

try:
    import pyperclip
except ImportError:
    pyperclip = None

PORT = 7050
BASE_DIR = os.path.expanduser('~/.clipstack')
DB_PATH = os.path.join(BASE_DIR, 'clips.db')
MIGRATE_MARKER = os.path.join(BASE_DIR, '.migrated_from_txt')

MAX_CLIPS = 2000
POLL_INTERVAL = 1.0
SEARCH_LIMIT = 300

_search_lock = threading.Lock()


# ---------------------------------------------------------------- database

def db_connect():
    conn = sqlite3.connect(DB_PATH)
    conn.execute('PRAGMA journal_mode=WAL')
    return conn


def db_init():
    os.makedirs(BASE_DIR, exist_ok=True)
    conn = db_connect()
    with conn:
        conn.execute('''CREATE TABLE IF NOT EXISTS clips (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            ts REAL NOT NULL,
            chars INTEGER NOT NULL,
            hash TEXT NOT NULL,
            text TEXT NOT NULL
        )''')
        conn.execute('CREATE INDEX IF NOT EXISTS idx_clips_ts ON clips (ts)')
    conn.close()


def insert_clip(text, ts=None):
    """Insert a clip unless it is an exact duplicate of the newest one.
    Re-copying an older clip on purpose re-surfaces it at the top."""
    if not text:
        return None
    if ts is None:
        ts = time.time()
    h = hashlib.sha256(text.encode('utf-8', 'replace')).hexdigest()
    conn = db_connect()
    try:
        row = conn.execute('SELECT hash FROM clips ORDER BY id DESC LIMIT 1').fetchone()
        if row and row[0] == h:
            return None
        cur = conn.execute('INSERT INTO clips (ts, chars, hash, text) VALUES (?, ?, ?, ?)',
                           (ts, len(text), h, text))
        conn.execute('''DELETE FROM clips WHERE id NOT IN
                        (SELECT id FROM clips ORDER BY id DESC LIMIT ?)''',
                     (MAX_CLIPS,))
        conn.commit()
        return cur.lastrowid
    finally:
        conn.close()


def search_clips(query, limit=SEARCH_LIMIT):
    conn = db_connect()
    try:
        if query:
            esc = (query.replace('\\', '\\\\')
                        .replace('%', '\\%')
                        .replace('_', '\\_'))
            rows = conn.execute(
                '''SELECT id, ts, chars, text FROM clips
                   WHERE text LIKE '%' || ? || '%' ESCAPE '\\'
                   ORDER BY id DESC LIMIT ?''', (esc, limit)).fetchall()
        else:
            rows = conn.execute(
                '''SELECT id, ts, chars, text FROM clips
                   ORDER BY id DESC LIMIT ?''', (limit,)).fetchall()
        return rows
    finally:
        conn.close()


def get_clip(cid):
    conn = db_connect()
    try:
        return conn.execute(
            'SELECT id, ts, chars, text FROM clips WHERE id = ?', (cid,)).fetchone()
    finally:
        conn.close()


def delete_clip(cid):
    conn = db_connect()
    try:
        with conn:
            conn.execute('DELETE FROM clips WHERE id = ?', (cid,))
    finally:
        conn.close()


def count_clips():
    conn = db_connect()
    try:
        return conn.execute('SELECT COUNT(*) FROM clips').fetchone()[0]
    finally:
        conn.close()


# ---------------------------------------------------------------- migration

def migrate_clips_txt():
    """One-time import of the old clips.txt format (JSON lines with ts/text)."""
    if os.path.exists(MIGRATE_MARKER):
        return
    candidates = [os.path.join(os.getcwd(), 'clips.txt'),
                  os.path.join(BASE_DIR, 'clips.txt')]
    path = next((p for p in candidates if os.path.exists(p)), None)
    if path:
        try:
            with open(path, 'r', encoding='utf-8', errors='replace') as f:
                lines = [ln for ln in f.read().splitlines() if ln.strip()]
            imported = 0
            for ln in lines:
                try:
                    obj = json.loads(ln)
                except ValueError:
                    obj = None
                if isinstance(obj, dict) and obj.get('text'):
                    ts = obj.get('ts')
                    if not isinstance(ts, (int, float)):
                        ts = 0
                    insert_clip(str(obj['text']), ts=ts)
                    imported += 1
            if not imported and lines:
                insert_clip('\n'.join(lines), ts=0)
                imported = 1
            if imported:
                print('ClipStack: imported %d clip(s) from %s' % (imported, path))
        except OSError as e:
            print('ClipStack: could not read %s (%s)' % (path, e))
    with open(MIGRATE_MARKER, 'w', encoding='utf-8') as f:
        f.write('migrated\n')


# ---------------------------------------------------------------- watcher

def watch_loop():
    if pyperclip is None:
        print('pyperclip is not installed - run: pip install pyperclip')
        return
    last = pyperclip.paste()
    while True:
        time.sleep(POLL_INTERVAL)
        try:
            current = pyperclip.paste()
        except Exception:
            continue
        if current and current != last:
            last = current
            insert_clip(current)


# ---------------------------------------------------------------- dashboard

PAGE = """<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>ClipStack</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: system-ui, sans-serif; background: #101418; color: #e6eaef; }
  .wrap { max-width: 1000px; margin: 0 auto; padding: 24px 16px 60px; }
  h1 { font-size: 26px; margin-bottom: 4px; }
  .sub { color: #8a93a3; font-size: 14px; margin-bottom: 18px; }
  input.search { width: 100%; background: #171d24; color: #e6eaef; border: 1px solid #2a3440;
      border-radius: 8px; padding: 10px 12px; font-size: 15px; margin-bottom: 16px; }
  .layout { display: flex; gap: 14px; align-items: flex-start; }
  .list { flex: 1; min-width: 0; }
  .clip { background: #171d24; border: 1px solid #222b36; border-radius: 10px;
      padding: 10px 12px; margin-bottom: 8px; cursor: pointer; }
  .clip:hover { border-color: #3b82f6; }
  .clip.sel { border-color: #3b82f6; background: #182233; }
  .clip .prev { font-size: 13px; white-space: nowrap; overflow: hidden;
      text-overflow: ellipsis; }
  .clip .meta { font-size: 11px; color: #77808f; margin-top: 3px; }
  .detail { width: 380px; background: #171d24; border: 1px solid #222b36;
      border-radius: 10px; padding: 14px; position: sticky; top: 16px; }
  .detail h2 { font-size: 14px; color: #8a93a3; font-weight: 500; margin-bottom: 8px; }
  .detail pre { white-space: pre-wrap; word-break: break-word; font-size: 13px;
      line-height: 1.45; max-height: 420px; overflow: auto; }
  .detail .acts { margin-top: 12px; display: flex; gap: 8px; }
  .detail button { border: 0; border-radius: 7px; padding: 8px 14px; font-size: 13px;
      cursor: pointer; }
  .copy { background: #3b82f6; color: #fff; }
  .del { background: #3a2027; color: #f0a7b3; }
  .empty { color: #77808f; font-size: 14px; text-align: center; padding: 30px 0; }
  @media (max-width: 800px) { .layout { flex-direction: column; }
      .detail { width: 100%; position: static; } }
</style>
</head>
<body>
<div class="wrap">
  <h1>ClipStack</h1>
  <div class="sub">Everything copied on this machine, newest first.</div>
  <input class="search" id="q" type="text" placeholder="Search clips...">
  <div class="layout">
    <div class="list" id="list"></div>
    <div class="detail" id="detail" style="display:none">
      <h2 id="d-meta"></h2>
      <pre id="d-text"></pre>
      <div class="acts">
        <button class="copy" id="d-copy">Copy</button>
        <button class="del" id="d-del">Delete</button>
      </div>
    </div>
  </div>
  <div class="empty" id="empty" style="display:none">No clips yet.</div>
</div>
<script>
let selected = null;
let timer = null;

function esc(s) { return s.replace(/&/g, '&amp;').replace(/</g, '&lt;'); }

async function load() {
  const q = document.getElementById('q').value;
  const res = await fetch('/api/clips?q=' + encodeURIComponent(q));
  const rows = await res.json();
  const box = document.getElementById('list');
  box.innerHTML = '';
  document.getElementById('empty').style.display = rows.length ? 'none' : 'block';
  for (const r of rows) {
    const el = document.createElement('div');
    el.className = 'clip' + (r.id === selected ? ' sel' : '');
    el.innerHTML = '<div class="prev">' + esc(r.preview) + '</div>' +
      '<div class="meta">#' + r.id + ' | ' + r.when + ' | ' + r.chars + ' chars</div>';
    el.addEventListener('click', () => { selected = r.id; show(); load(); });
    box.appendChild(el);
  }
}

async function show() {
  const panel = document.getElementById('detail');
  if (selected === null) { panel.style.display = 'none'; return; }
  const res = await fetch('/api/clip/' + selected);
  if (!res.ok) { selected = null; panel.style.display = 'none'; return; }
  const c = await res.json();
  panel.style.display = 'block';
  document.getElementById('d-meta').textContent =
    'Clip #' + c.id + ' | ' + c.chars + ' chars';
  document.getElementById('d-text').textContent = c.text;
}

function copyFull(text, btn) {
  const done = () => { btn.textContent = 'Copied';
    setTimeout(() => { btn.textContent = 'Copy'; }, 1200); };
  if (navigator.clipboard && window.isSecureContext) {
    navigator.clipboard.writeText(text).then(done).catch(() => fallback(text, done));
  } else { fallback(text, done); }
}
function fallback(text, done) {
  const ta = document.createElement('textarea');
  ta.value = text; document.body.appendChild(ta); ta.select();
  try { document.execCommand('copy'); } catch (e) {}
  document.body.removeChild(ta); done();
}

document.getElementById('d-copy').addEventListener('click', async (e) => {
  if (selected === null) return;
  const res = await fetch('/api/clip/' + selected);
  const c = await res.json();
  copyFull(c.text, e.target);
});
document.getElementById('d-del').addEventListener('click', async () => {
  if (selected === null) return;
  await fetch('/api/delete/' + selected, { method: 'POST' });
  selected = null;
  document.getElementById('detail').style.display = 'none';
  load();
});
document.getElementById('q').addEventListener('input', () => {
  clearTimeout(timer);
  timer = setTimeout(load, 250);
});

load();
setInterval(load, 10000);
</script>
</body>
</html>
"""


def when_str(ts):
    if not ts:
        return 'imported'
    delta = time.time() - ts
    if delta < 60:
        return 'just now'
    if delta < 3600:
        return '%d min ago' % (delta // 60)
    if delta < 86400:
        return '%d h ago' % (delta // 3600)
    return time.strftime('%Y-%m-%d %H:%M', time.localtime(ts))


class ClipStackHandler(BaseHTTPRequestHandler):
    server_version = 'ClipStack/2.0'

    def log_message(self, fmt, *args):
        pass

    def _send(self, code, body, ctype='application/json; charset=utf-8'):
        self.send_response(code)
        self.send_header('Content-Type', ctype)
        self.send_header('Content-Length', str(len(body)))
        self.send_header('Cache-Control', 'no-store')
        self.end_headers()
        self.wfile.write(body)

    def _json(self, obj, code=200):
        self._send(code, json.dumps(obj).encode('utf-8'))

    def do_GET(self):
        parsed = urlparse(self.path)
        path = parsed.path
        if path == '/':
            self._send(200, PAGE.encode('utf-8'), 'text/html; charset=utf-8')
            return
        if path == '/health':
            self._json({'ok': True, 'service': 'clipstack', 'clips': count_clips()})
            return
        if path == '/api/clips':
            qs = parse_qs(parsed.query)
            q = (qs.get('q', [''])[0] or '').strip()
            rows = search_clips(q)
            out = [{'id': r[0], 'ts': r[1], 'chars': r[2],
                    'preview': r[3].replace('\n', ' ')[:120],
                    'when': when_str(r[1])} for r in rows]
            self._json(out)
            return
        import re
        m = re.match(r'^/api/clip/(\d+)$', path)
        if m:
            row = get_clip(int(m.group(1)))
            if not row:
                self._json({'error': 'No such clip'}, 404)
                return
            self._json({'id': row[0], 'ts': row[1], 'chars': row[2], 'text': row[3]})
            return
        self._json({'error': 'Not found'}, 404)

    def do_POST(self):
        parsed = urlparse(self.path)
        import re
        m = re.match(r'^/api/delete/(\d+)$', parsed.path)
        if m:
            delete_clip(int(m.group(1)))
            self._json({'ok': True})
            return
        self._json({'error': 'Not found'}, 404)


# ---------------------------------------------------------------- TUI

def pick_tui(stdscr):
    curses.curs_set(1)
    query = ''
    offset = 0
    selected = 0
    while True:
        rows = search_clips(query, limit=200)
        stdscr.erase()
        h, w = stdscr.getmaxyx()
        stdscr.addnstr(0, 0, 'ClipStack - type to search, arrows to move, '
                            'Enter to copy, Esc to quit', w - 1,
                       curses.A_REVERSE)
        list_h = max(1, h - 3)
        selected = max(0, min(selected, len(rows) - 1))
        if selected < offset:
            offset = selected
        if selected >= offset + list_h:
            offset = selected - list_h + 1
        for i, row in enumerate(rows[offset:offset + list_h]):
            idx = offset + i
            line = '#%-5d %s' % (row[0], row[3].replace('\n', ' ')[:w - 14])
            attr = curses.A_REVERSE if idx == selected else 0
            try:
                stdscr.addnstr(i + 1, 0, line, w - 1, attr)
            except curses.error:
                pass
        stdscr.addnstr(h - 1, 0, 'Search: ' + query, w - 1, curses.A_BOLD)
        stdscr.refresh()
        key = stdscr.getch()
        if key in (27,):  # ESC
            return None
        if key in (curses.KEY_DOWN,):
            selected = min(selected + 1, max(0, len(rows) - 1))
        elif key in (curses.KEY_UP,):
            selected = max(0, selected - 1)
        elif key in (curses.KEY_ENTER, 10, 13):
            if rows:
                return rows[selected][0]
        elif key in (curses.KEY_BACKSPACE, 127, 8):
            query = query[:-1]
            selected = 0
        elif 32 <= key <= 126:
            query += chr(key)
            selected = 0


def cmd_pick():
    if pyperclip is None:
        print('pyperclip is not installed - run: pip install pyperclip')
        return
    cid = curses.wrapper(pick_tui)
    if cid is not None:
        row = get_clip(cid)
        if row:
            pyperclip.copy(row[3])
            print('Copied clip #%d to the clipboard.' % cid)


# ---------------------------------------------------------------- entry

def cmd_serve():
    db_init()
    migrate_clips_txt()
    threading.Thread(target=watch_loop, daemon=True).start()
    httpd = ThreadingHTTPServer(('0.0.0.0', PORT), ClipStackHandler)
    print('ClipStack running:')
    print('  dashboard : http://127.0.0.1:%d' % PORT)
    print('  database  : %s' % DB_PATH)
    print('  clips     : %d' % count_clips())
    try:
        httpd.serve_forever()
    except KeyboardInterrupt:
        pass


def cmd_watch():
    db_init()
    migrate_clips_txt()
    watch_loop()


def cmd_init():
    db_init()
    migrate_clips_txt()
    print('ClipStack ready at %s (%d clips)' % (DB_PATH, count_clips()))


def main():
    parser = argparse.ArgumentParser(
        description='ClipStack - persistent clipboard history (SQLite + web dashboard)')
    parser.add_argument('command', nargs='?', default='serve',
                        choices=['serve', 'watch', 'pick', 'init'],
                        help='serve = watcher + dashboard (default), '
                             'watch = watcher only, pick = TUI, init = create database')
    args = parser.parse_args()
    if args.command == 'serve':
        cmd_serve()
    elif args.command == 'watch':
        cmd_watch()
    elif args.command == 'pick':
        cmd_pick()
    elif args.command == 'init':
        cmd_init()


if __name__ == '__main__':
    main()
```

---

## Install and Run

```bash
# 1. install dependencies
pip install pyperclip
sudo apt install xclip

# 2. start the watcher + web dashboard (the default command)
python3 clipstack.py serve

# 3. open the dashboard from any device on the LAN
#    http://<host-ip>:7050
```

The first `serve` (or `watch`, `pick`, `init`) run creates the database and imports an old `clips.txt` if one sits in the current directory or in `~/.clipstack`.

---

## Usage

```bash
python3 clipstack.py serve   # watcher + web dashboard on :7050 (default)
python3 clipstack.py watch   # watcher only, no dashboard
python3 clipstack.py pick    # terminal TUI: type to filter, Enter to copy
python3 clipstack.py init    # create/verify the database, run the migration
```

Dashboard: type in the search box to filter clips (live, debounced), click a clip to preview it in the side panel, then Copy to put the full text back on the clipboard or Delete to remove it. The list refreshes every 10 seconds.

TUI: type to search, up/down to move, Enter to copy the selected clip back to the clipboard, Esc to quit.

---

## Things to Customize

| Variable | Default | Effect |
| --- | --- | --- |
| `PORT` | `7050` | Web dashboard port |
| `BASE_DIR` / `DB_PATH` | `~/.clipstack` | Database location |
| `MAX_CLIPS` | `2000` | History size; older clips are pruned past it |
| `POLL_INTERVAL` | `1.0` | Seconds between clipboard polls |
| `SEARCH_LIMIT` | `300` | Maximum results returned by a search |

---

## Limitations

- Text only: no image or file clipboard support (pyperclip limitation)
- Linux (X11) and WSL only, via `xclip`/`xsel`; Wayland sessions need a clipboard bridge such as `wl-clipboard` with a compatibility layer
- No authentication on the dashboard: anyone on the LAN can read your clip history. Do not expose it past your router
- Search is substring-based (`LIKE`); no full-text index or fuzzy matching
- Duplicate detection compares against the newest clip only; re-copying an older clip intentionally moves it back to the top
- The dashboard poller re-reads the clipboard every second, which costs a negligible but nonzero amount of CPU on old hardware

---

## Notes

- This is a full rewrite of the old watcher.py + picker.py + clips.txt version: storage is now SQLite, the dashboard replaces the plain JSON dump, and the port is 7050
- The old `clips.txt` is read once (JSON lines with `ts` and `text`), imported oldest to newest, then marked done with `~/.clipstack/.migrated_from_txt`; the original file is left untouched
- Deduplication is hash-based (SHA-256), so identical re-copies of the newest clip never grow the database
- The database uses WAL mode, so the watcher and the dashboard can hit it at the same time safely
- `/health` returns `{"ok": true, "service": "clipstack", "clips": N}` for Uptime-Board

