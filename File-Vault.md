# File-Vault

## Name of the solution/contribution

FileVault v2 — a self-hosted file vault for the LAN. Upload files from any device, organise them into a virtual folder tree, find them again with search, and download them from any other device. Your old PC becomes a personal cloud.

> Version 2 rewrite. The old doc shipped a "minimal starter" whose code did not match its prose. This version implements what it describes: folders, search, dedup, a working UI, and port 5400 to match the site tile.
>
> Device menu update: uploads now record which device dropped each file (a typed label, or the device hostname resolved from its IP), and a Devices section in the sidebar filters the vault by device.

## The problem it solves

Files pile up in Downloads with no structure. Sharing them around the LAN means chat messages, email, or USB sticks, and finding "that PDF from last month" means remembering which machine got it. FileVault gives every file a folder, searchable tags and notes, and a link that works from any device on the network.

## Features

- Virtual folder tree (folders are an index layer; the disk stays flat, so moving is instant)
- Multi-file upload from the browser with a per-file report
- MD5 dedup: uploading identical content again skips it and names the existing file
- Prefix search: plain words ANDed over name/tags/notes, plus `tag:`, `type:`, `folder:` filters
- Scope switch per search: current folder + subfolders, or the whole vault
- Rename, move, edit tags/notes, delete (files and folders)
- Automatic category detection (image, video, audio, document, archive, code) from the extension
- Device menu: uploads record the dropping device (typed label or auto hostname from its IP), with a sidebar Devices filter and a `device:` search prefix
- Optional shared-passphrase login (`--password`)
- JSON API and `/raw/<id>` download links, so other Host-it modules can use the vault
- `/health` endpoint for Uptime-Board

## Tech Stack

- Python 3 + Flask (the only pip dependency)
- SQLite (stdlib `sqlite3`) for the index: `folders` and `files` tables
- Single file: `server.py`; files on disk in a flat `vault/` folder with token-prefixed stored names

## Requirements

```bash
python3 --version        # 3.8+
pip install flask
```

## Code

`server.py`:

```python
#!/usr/bin/env python3
"""
server.py — FileVault v2: self-hosted file vault.

Virtual folders over a flat disk, MD5 dedup, prefix search, multi-file
upload, optional shared-passphrase login. Flask + SQLite, single file.

Run:  python3 server.py --port 5400
"""

import argparse
import hashlib
import os
import re
import secrets
import socket
import sqlite3
import time
import uuid

from flask import (
    Flask, g, jsonify, make_response, redirect,
    render_template_string, request, send_file,
)

# ---------- defaults (override with CLI flags) ----------
PORT = 5400
BASE_DIR = os.path.dirname(os.path.abspath(__file__))
VAULT_DIR = os.path.join(BASE_DIR, "vault")       # flat disk: stored blobs only
DB_PATH = os.path.join(BASE_DIR, "filevault.db")  # index + virtual folders
PASSWORD = ""                                     # empty = open to the LAN
SEARCH_LIMIT = 500

SCHEMA = """
CREATE TABLE IF NOT EXISTS folders (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    path TEXT UNIQUE NOT NULL
);
CREATE TABLE IF NOT EXISTS files (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    folder TEXT NOT NULL DEFAULT '',
    stored TEXT NOT NULL UNIQUE,
    sha TEXT NOT NULL,
    size INTEGER NOT NULL,
    category TEXT NOT NULL DEFAULT 'other',
    tags TEXT NOT NULL DEFAULT '',
    notes TEXT NOT NULL DEFAULT '',
    created REAL NOT NULL,
    updated REAL NOT NULL,
    device TEXT NOT NULL DEFAULT '',
    device_auto INTEGER NOT NULL DEFAULT 0
);
"""

CATEGORY_EXTS = {
    "image": {"jpg", "jpeg", "png", "gif", "webp", "bmp", "svg", "ico"},
    "video": {"mp4", "mkv", "webm", "avi", "mov", "m4v"},
    "audio": {"mp3", "wav", "ogg", "flac", "m4a", "aac"},
    "document": {"pdf", "txt", "md", "doc", "docx", "odt", "rtf"},
    "archive": {"zip", "tar", "gz", "bz2", "7z", "rar", "xz"},
    "code": {"py", "js", "ts", "html", "css", "json", "c", "cpp", "h", "java", "sh", "go", "rs"},
}

SESSIONS = set()  # valid login tokens (in-memory: a restart means re-login)

app = Flask(__name__)


# ---------- database ----------
def init_db():
    os.makedirs(VAULT_DIR, exist_ok=True)
    conn = sqlite3.connect(DB_PATH)
    conn.executescript(SCHEMA)
    # migration: add device columns to a pre-device database
    cols = {r[1] for r in conn.execute("PRAGMA table_info(files)")}
    if "device" not in cols:
        conn.execute("ALTER TABLE files ADD COLUMN device TEXT NOT NULL DEFAULT ''")
    if "device_auto" not in cols:
        conn.execute("ALTER TABLE files ADD COLUMN device_auto INTEGER NOT NULL DEFAULT 0")
    conn.commit()
    conn.close()


def get_db():
    if "db" not in g:
        g.db = sqlite3.connect(DB_PATH)
        g.db.row_factory = sqlite3.Row
    return g.db


@app.teardown_appcontext
def close_db(exc):
    db = g.pop("db", None)
    if db is not None:
        db.close()


# ---------- auth (optional) ----------
@app.before_request
def require_auth():
    if not PASSWORD or request.path == "/login":
        return None
    if request.cookies.get("fv_auth", "") not in SESSIONS:
        if request.path.startswith("/api/") or request.path == "/upload":
            return jsonify({"error": "login required"}), 401
        if request.path.startswith("/raw/"):
            return jsonify({"error": "login required"}), 401
        return render_template_string(LOGIN_PAGE), 401
    return None


@app.route("/login", methods=["GET", "POST"])
def login():
    if request.method == "POST":
        if request.form.get("password", "") == PASSWORD:
            token = secrets.token_hex(16)
            SESSIONS.add(token)
            resp = make_response(redirect("/"))
            resp.set_cookie("fv_auth", token, httponly=True)
            return resp
        return render_template_string(LOGIN_PAGE, error="Wrong passphrase"), 403
    return render_template_string(LOGIN_PAGE)


# ---------- virtual folder helpers ----------
def clean_segment(s):
    s = (s or "").strip().strip("/")
    if not s or s in (".", "..") or "/" in s:
        return None
    return s


def clean_path(p):
    """Normalize a virtual folder path. '' = root, None = invalid."""
    p = (p or "").strip().strip("/")
    if not p:
        return ""
    parts = p.split("/")
    if any(not x or x in (".", "..") for x in parts):
        return None
    return "/".join(parts)


def folder_set():
    return {r["path"] for r in get_db().execute("SELECT path FROM folders")}


def as_id(data):
    try:
        return int(data.get("id", 0))
    except (TypeError, ValueError):
        return 0


# ---------- naming / categories ----------
def safe_name(name):
    name = os.path.basename((name or "file").replace("\\", "/"))
    name = re.sub(r"[^\w.\- ()\[\]]", "_", name)
    return name.strip(". ") or "file"


def categorize(name):
    ext = name.rsplit(".", 1)[-1].lower() if "." in name else ""
    for cat, exts in CATEGORY_EXTS.items():
        if ext in exts:
            return cat
    return "other"


# ---------- devices ----------
DEVICE_TTL = 3600          # seconds a resolved device name is cached
DEVICE_CACHE = {}          # ip -> (name, resolved_at)


def auto_device(ip):
    """Best-effort hostname for an uploader IP; falls back to the IP itself."""
    hit = DEVICE_CACHE.get(ip)
    if hit and time.time() - hit[1] < DEVICE_TTL:
        return hit[0]
    try:
        name = socket.gethostbyaddr(ip)[0].split(".")[0]
    except (OSError, IndexError):
        name = ip
    DEVICE_CACHE[ip] = (name, time.time())
    return name


# ---------- search ----------
def search_where(folder, scope, q):
    """Words are ANDed over name/tags/notes. tag:/type:/folder:/device: are filters."""
    clauses, params = [], []
    if scope != "vault" and folder:
        clauses.append("(folder = ? OR folder LIKE ?)")
        params += [folder, folder + "/%"]
    for tok in q.split():
        if tok.startswith("tag:") and len(tok) > 4:
            clauses.append("tags LIKE ?")
            params.append(f"%{tok[4:]}%")
        elif tok.startswith("type:") and len(tok) > 5:
            clauses.append("category = ?")
            params.append(tok[5:])
        elif tok.startswith("folder:") and len(tok) > 7:
            f = clean_path(tok[7:]) or ""
            clauses.append("(folder = ? OR folder LIKE ?)")
            params += [f, (f + "/%") if f else "%"]
        elif tok.startswith("device:") and len(tok) > 7:
            clauses.append("device = ?")
            params.append(tok[7:])
        else:
            like = f"%{tok}%"
            clauses.append("(name LIKE ? OR tags LIKE ? OR notes LIKE ?)")
            params += [like, like, like]
    return (" AND ".join(clauses) or "1=1"), params


# ---------- routes ----------
@app.get("/")
def index():
    return render_template_string(PAGE)


@app.get("/health")
def health():
    return "ok", 200, {"Content-Type": "text/plain"}


@app.get("/api/tree")
def tree():
    db = get_db()
    paths = [""] + sorted(r["path"] for r in db.execute("SELECT path FROM folders"))
    counts = {r["folder"]: r["n"] for r in db.execute(
        "SELECT folder, COUNT(*) AS n FROM files GROUP BY folder")}
    return jsonify({"folders": paths, "counts": counts})


@app.get("/api/devices")
def devices():
    db = get_db()
    rows = db.execute(
        "SELECT device, COUNT(*) AS n, SUM(device_auto) AS autos FROM files"
        " WHERE device != '' GROUP BY device ORDER BY n DESC, device").fetchall()
    return jsonify({"devices": [dict(r) for r in rows]})


@app.get("/api/list")
def list_files():
    folder = clean_path(request.args.get("folder", ""))
    if folder is None:
        return jsonify({"error": "bad folder"}), 400
    q = (request.args.get("q") or "").strip()
    scope = request.args.get("scope", "subtree")
    device = (request.args.get("device") or "").strip()
    db = get_db()
    clauses, params = [], []
    if device:
        clauses.append("device = ?")
        params.append(device)
    if q:
        where, sparams = search_where(folder, scope, q)
        clauses.append("(" + where + ")")
        params += sparams
    elif not device:
        if folder:
            clauses.append("(folder = ? OR folder LIKE ?)")
            params += [folder, folder + "/%"]
        else:
            clauses.append("folder = ''")
    where = " AND ".join(clauses) or "1=1"
    rows = db.execute(
        f"SELECT * FROM files WHERE {where} ORDER BY updated DESC LIMIT {SEARCH_LIMIT}",
        params).fetchall()
    return jsonify({"files": [dict(r) for r in rows]})


@app.post("/upload")
def upload():
    folder = clean_path(request.form.get("folder", ""))
    if folder is None:
        return jsonify({"error": "bad folder"}), 400
    if folder and folder not in folder_set():
        return jsonify({"error": "folder does not exist"}), 404
    typed = (request.form.get("device") or "").strip()[:64]
    if typed:
        device, auto = typed, 0
    else:
        fwd = request.headers.get("X-Forwarded-For", "") or ""
        ip = (fwd.split(",")[0].strip() if fwd else (request.remote_addr or "?")) or "?"
        device, auto = auto_device(ip), 1
    db = get_db()
    report = []
    for f in request.files.getlist("files"):
        original = f.filename or "file"
        data = f.read()
        sha = hashlib.md5(data).hexdigest()
        dup = db.execute("SELECT name FROM files WHERE sha=?", (sha,)).fetchone()
        if dup:
            report.append({"name": original, "status": "duplicate", "existing": dup["name"]})
            continue
        stored = f"{uuid.uuid4().hex[:8]}_{safe_name(original)}"
        with open(os.path.join(VAULT_DIR, stored), "wb") as out:
            out.write(data)
        now = time.time()
        cur = db.execute(
            "INSERT INTO files (name, folder, stored, sha, size, category, device, device_auto, created, updated)"
            " VALUES (?,?,?,?,?,?,?,?,?,?)",
            (safe_name(original), folder, stored, sha, len(data), categorize(original),
             device, auto, now, now))
        report.append({"name": original, "status": "ok", "id": cur.lastrowid})
    db.commit()
    return jsonify({"report": report})


@app.post("/api/folder/new")
def folder_new():
    data = request.get_json(silent=True) or {}
    parent = clean_path(data.get("parent", ""))
    name = clean_segment(data.get("name", ""))
    if parent is None or name is None:
        return jsonify({"error": "bad folder name"}), 400
    path = f"{parent}/{name}" if parent else name
    db = get_db()
    if path in folder_set():
        return jsonify({"error": "folder already exists"}), 409
    db.execute("INSERT INTO folders (path) VALUES (?)", (path,))
    db.commit()
    return jsonify({"ok": True, "path": path})


@app.post("/api/folder/rename")
def folder_rename():
    data = request.get_json(silent=True) or {}
    old = clean_path(data.get("path", ""))
    new_name = clean_segment(data.get("name", ""))
    if not old or new_name is None:
        return jsonify({"error": "cannot rename root or bad name"}), 400
    parent, _, _ = old.rpartition("/")
    new = f"{parent}/{new_name}" if parent else new_name
    db = get_db()
    if new in folder_set():
        return jsonify({"error": "target folder already exists"}), 409
    rows = db.execute(
        "SELECT path FROM folders WHERE path = ? OR path LIKE ?", (old, old + "/%")).fetchall()
    for r in rows:
        db.execute("UPDATE folders SET path=? WHERE path=?",
                   (new + r["path"][len(old):], r["path"]))
    db.execute(
        "UPDATE files SET folder = ? || substr(folder, ?)"
        " WHERE folder = ? OR folder LIKE ?",
        (new, len(old) + 1, old, old + "/%"))
    db.commit()
    return jsonify({"ok": True, "path": new})


@app.post("/api/folder/delete")
def folder_delete():
    data = request.get_json(silent=True) or {}
    path = clean_path(data.get("path", ""))
    if not path:
        return jsonify({"error": "cannot delete root"}), 400
    db = get_db()
    doomed = db.execute(
        "SELECT id, stored FROM files WHERE folder = ? OR folder LIKE ?",
        (path, path + "/%")).fetchall()
    for f in doomed:
        db.execute("DELETE FROM files WHERE id=?", (f["id"],))
        p = os.path.join(VAULT_DIR, f["stored"])
        if os.path.exists(p):
            os.remove(p)
    db.execute("DELETE FROM folders WHERE path = ? OR path LIKE ?", (path, path + "/%"))
    db.commit()
    return jsonify({"ok": True, "deleted_files": len(doomed)})


@app.post("/api/move")
def move():
    data = request.get_json(silent=True) or {}
    folder = clean_path(data.get("folder", ""))
    if folder is None:
        return jsonify({"error": "bad folder"}), 400
    if folder and folder not in folder_set():
        return jsonify({"error": "folder does not exist"}), 404
    db = get_db()
    cur = db.execute("UPDATE files SET folder=?, updated=? WHERE id=?",
                     (folder, time.time(), as_id(data)))
    db.commit()
    return jsonify({"ok": cur.rowcount == 1})


@app.post("/api/rename")
def rename():
    data = request.get_json(silent=True) or {}
    db = get_db()
    cur = db.execute("UPDATE files SET name=?, updated=? WHERE id=?",
                     (safe_name(data.get("name", "")), time.time(), as_id(data)))
    db.commit()
    return jsonify({"ok": cur.rowcount == 1})


@app.post("/api/edit")
def edit():
    data = request.get_json(silent=True) or {}
    tags = ",".join(t.strip() for t in (data.get("tags") or "").split(",") if t.strip())
    db = get_db()
    cur = db.execute(
        "UPDATE files SET tags=?, notes=?, updated=? WHERE id=?",
        (tags, (data.get("notes") or "").strip(), time.time(), as_id(data)))
    db.commit()
    return jsonify({"ok": cur.rowcount == 1})


@app.post("/api/delete")
def delete():
    data = request.get_json(silent=True) or {}
    db = get_db()
    row = db.execute("SELECT stored FROM files WHERE id=?", (as_id(data),)).fetchone()
    if not row:
        return jsonify({"error": "not found"}), 404
    db.execute("DELETE FROM files WHERE id=?", (as_id(data),))
    db.commit()
    p = os.path.join(VAULT_DIR, row["stored"])
    if os.path.exists(p):
        os.remove(p)
    return jsonify({"ok": True})


@app.get("/api/file/<int:fid>")
def file_meta(fid):
    row = get_db().execute("SELECT * FROM files WHERE id=?", (fid,)).fetchone()
    if not row:
        return jsonify({"error": "not found"}), 404
    return jsonify(dict(row))


@app.get("/raw/<int:fid>")
def raw(fid):
    row = get_db().execute("SELECT * FROM files WHERE id=?", (fid,)).fetchone()
    if not row:
        return jsonify({"error": "not found"}), 404
    path = os.path.join(VAULT_DIR, row["stored"])
    if not os.path.exists(path):
        return jsonify({"error": "file missing on disk"}), 404
    return send_file(path, as_attachment=True, download_name=row["name"])


# ---------- pages ----------
LOGIN_PAGE = """<!doctype html>
<html><head><meta charset="utf-8"><title>FileVault login</title>
<style>
  :root { color-scheme: dark; }
  body { font-family: system-ui, sans-serif; background:#111; color:#eee;
         display:flex; align-items:center; justify-content:center; height:100vh; margin:0; }
  form { background:#1b1b1b; padding:24px; border-radius:12px; border:1px solid #333;
         display:flex; flex-direction:column; gap:10px; }
  input, button { background:#262626; color:#eee; border:1px solid #333; border-radius:8px; padding:10px; }
  .err { color:#f87171; font-size:.8rem; }
</style></head>
<body><form method="post">
  <h1>FileVault</h1>
  <input type="password" name="password" placeholder="Passphrase" autofocus>
  <button>Unlock</button>
  {% if error %}<div class="err">{{ error }}</div>{% endif %}
</form></body></html>
"""

PAGE = """<!doctype html>
<html><head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>FileVault</title>
<style>
  :root { color-scheme: dark; }
  * { box-sizing: border-box; }
  body { font-family: system-ui, sans-serif; background:#111; color:#e5e5e5; margin:0; display:flex; min-height:100vh; }
  aside { width:240px; background:#161616; border-right:1px solid #262626; padding:16px 10px; flex-shrink:0; }
  aside h1 { font-size:1.1rem; margin:0 6px 14px; }
  .frow { padding:5px 8px; border-radius:6px; cursor:pointer; font-size:.85rem; display:flex; gap:6px; }
  .frow:hover { background:#222; }
  .frow.sel { background:#1e3a8a; }
  .fbtns { display:flex; gap:4px; padding:8px 6px 0; flex-wrap:wrap; }
  .devhd { color:#9ca3af; font-size:.72rem; margin:16px 6px 4px; text-transform:uppercase; letter-spacing:.05em; }
  main { flex:1; padding:20px; min-width:0; }
  #crumb { font-size:1.1rem; font-weight:600; margin-bottom:12px; word-break:break-all; }
  .toolbar { display:flex; gap:8px; flex-wrap:wrap; margin-bottom:12px; }
  input[type=text], input[type=file], select { background:#1b1b1b; color:#eee; border:1px solid #333; border-radius:8px; padding:8px; }
  input[type=text] { flex:1; min-width:160px; }
  button { background:#262626; color:#eee; border:1px solid #333; border-radius:8px; padding:6px 10px; cursor:pointer; font-size:.78rem; }
  button:hover { background:#333; }
  table { width:100%; border-collapse:collapse; font-size:.82rem; }
  td, th { text-align:left; padding:6px 8px; border-bottom:1px solid #222; vertical-align:top; }
  th { color:#9ca3af; font-weight:500; }
  td a { color:#93c5fd; text-decoration:none; word-break:break-all; }
  .meta { color:#6b7280; font-size:.75rem; }
  .acts { white-space:nowrap; }
  .acts button { margin-right:4px; padding:3px 7px; font-size:.72rem; }
  #report { margin-top:10px; font-size:.78rem; }
  #report div { padding:3px 0; }
  .ok { color:#4ade80; } .dup { color:#fbbf24; }
</style></head>
<body>
<aside>
  <h1>FileVault</h1>
  <div id="tree"></div>
  <div class="fbtns">
    <button onclick="newFolder()">+ Folder</button>
    <button onclick="renameFolder()">Rename</button>
    <button onclick="deleteFolder()">Delete</button>
  </div>
  <div class="devhd">Devices</div>
  <div id="devices"></div>
</aside>
<main>
  <div id="crumb">/</div>
  <div class="toolbar">
    <input id="q" type="text" placeholder="Search: words, tag:x, type:y, folder:z">
    <select id="scope">
      <option value="subtree">this folder + subfolders</option>
      <option value="vault">whole vault</option>
    </select>
  </div>
  <div class="toolbar">
    <input id="pick" type="file" multiple>
    <input id="device" type="text" placeholder="Your device name (optional)" style="flex:0 1 190px">
    <button onclick="doUpload()">Upload to /<span id="upfolder"></span></button>
  </div>
  <div id="report"></div>
  <table>
    <thead><tr><th>Name</th><th>Type</th><th>Size</th><th>Device</th><th>Tags</th><th>Notes</th><th>Updated</th><th></th></tr></thead>
    <tbody id="files"></tbody>
  </table>
</main>
<script>
const $ = s => document.querySelector(s);
const esc = s => String(s ?? '').replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const fmtSize = b => b >= 1e9 ? (b/1e9).toFixed(2)+' GB' : b >= 1e6 ? (b/1e6).toFixed(1)+' MB' : b >= 1e3 ? (b/1e3).toFixed(0)+' KB' : b+' B';
const fmtTime = t => new Date(t*1000).toLocaleString();

let current = '';
let folders = [''];
let device = '';
let devices = [];

async function api(path, opts) {
  const r = await fetch(path, opts);
  if (r.status === 401) { location.reload(); throw new Error('login required'); }
  return r.json();
}
const post = (path, body) => api(path, {
  method: 'POST',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify(body)
});

async function loadTree() {
  const t = await api('/api/tree');
  folders = t.folders;
  $('#tree').innerHTML = folders.map((f, i) => {
    const depth = f ? f.split('/').length - 1 : 0;
    const count = t.counts[f] || 0;
    return `<div class="frow${f === current ? ' sel' : ''}" style="padding-left:${8 + depth * 14}px" onclick="selectFolder(${i})">
      <span>${esc(f || '/')}</span><span class="meta">${count}</span></div>`;
  }).join('');
  $('#upfolder').textContent = current;
}

function selectFolder(i) { current = folders[i]; device = ''; loadTree(); loadDevices(); loadFiles(); }

function selectDevice(i) { device = devices[i] ? devices[i].device : ''; current = ''; loadTree(); loadDevices(); loadFiles(); }

async function loadDevices() {
  const r = await api('/api/devices');
  devices = r.devices || [];
  $('#devices').innerHTML = devices.map((d, i) =>
    `<div class="frow${d.device === device ? ' sel' : ''}" onclick="selectDevice(${i})">` +
    `<span>${esc(d.device)}</span><span class="meta">${d.n}</span></div>`).join('');
}

async function loadFiles() {
  const q = $('#q').value.trim();
  const scope = $('#scope').value;
  let url = '/api/list?folder=' + encodeURIComponent(current)
    + '&q=' + encodeURIComponent(q) + '&scope=' + scope;
  if (device) url += '&device=' + encodeURIComponent(device);
  const r = await api(url);
  $('#crumb').textContent = device ? ('device: ' + device) : ('/' + current);
  $('#files').innerHTML = r.files.map(f => `<tr>
    <td><a href="/raw/${f.id}" download>${esc(f.name)}</a></td>
    <td>${esc(f.category)}</td>
    <td>${fmtSize(f.size)}</td>
    <td class="meta">${esc(f.device || '')}${f.device_auto ? ' (auto)' : ''}</td>
    <td>${esc(f.tags)}</td>
    <td>${esc(f.notes)}</td>
    <td class="meta">${fmtTime(f.updated)}</td>
    <td class="acts">
      <button onclick="renameFile(${f.id})">Rename</button>
      <button onclick="editFile(${f.id})">Tags</button>
      <button onclick="moveFile(${f.id})">Move</button>
      <button onclick="deleteFile(${f.id})">Delete</button>
    </td></tr>`).join('')
    || '<tr><td colspan="8" class="meta">Nothing here yet.</td></tr>';
}

async function newFolder() {
  const name = prompt('New folder name (inside /' + current + '):');
  if (!name) return;
  const r = await post('/api/folder/new', {parent: current, name});
  if (r.error) alert(r.error);
  loadTree();
}

async function renameFolder() {
  if (!current) return alert('Root cannot be renamed.');
  const name = prompt('New name for /' + current + ':', current.split('/').pop());
  if (!name) return;
  const r = await post('/api/folder/rename', {path: current, name});
  if (r.error) alert(r.error);
  else current = r.path;
  loadTree(); loadFiles();
}

async function deleteFolder() {
  if (!current) return alert('Root cannot be deleted.');
  if (!confirm('Delete /' + current + ' and EVERYTHING inside it? Files are permanently removed.')) return;
  const r = await post('/api/folder/delete', {path: current});
  if (r.error) alert(r.error);
  else current = current.split('/').slice(0, -1).join('/');
  loadTree(); loadFiles();
}

async function doUpload() {
  const input = $('#pick');
  if (!input.files.length) return alert('Choose files first.');
  const fd = new FormData();
  for (const f of input.files) fd.append('files', f);
  fd.append('folder', current);
  const dev = $('#device').value.trim();
  fd.append('device', dev);
  if (dev) { try { localStorage.setItem('fv_device', dev); } catch (e) {} }
  const r = await (await fetch('/upload', {method: 'POST', body: fd})).json();
  $('#report').innerHTML = (r.report || []).map(x =>
    x.status === 'ok'
      ? `<div class="ok">saved: ${esc(x.name)}</div>`
      : `<div class="dup">skipped (duplicate of ${esc(x.existing || x.name)}): ${esc(x.name)}</div>`
  ).join('') || '<div class="meta">No files in the request.</div>';
  input.value = '';
  loadTree(); loadFiles();
}

async function renameFile(id) {
  const name = prompt('New file name:');
  if (!name) return;
  await post('/api/rename', {id, name});
  loadFiles();
}

async function editFile(id) {
  const tags = prompt('Tags (comma separated):');
  if (tags === null) return;
  const notes = prompt('Notes:');
  if (notes === null) return;
  await post('/api/edit', {id, tags, notes});
  loadFiles();
}

async function moveFile(id) {
  const folder = prompt('Destination folder (empty = root):', current);
  if (folder === null) return;
  const r = await post('/api/move', {id, folder});
  if (r.error) alert(r.error);
  loadTree(); loadFiles();
}

async function deleteFile(id) {
  if (!confirm('Delete this file permanently?')) return;
  await post('/api/delete', {id});
  loadTree(); loadFiles();
}

let deb;
$('#q').oninput = () => { clearTimeout(deb); deb = setTimeout(loadFiles, 200); };
$('#scope').onchange = loadFiles;

try { $('#device').value = localStorage.getItem('fv_device') || ''; } catch (e) {}
loadTree(); loadDevices(); loadFiles();
</script>
</body></html>
"""


def lan_ip():
    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    try:
        s.connect(("10.255.255.255", 1))
        return s.getsockname()[0]
    except OSError:
        return "127.0.0.1"
    finally:
        s.close()


def main():
    global PORT, VAULT_DIR, DB_PATH, PASSWORD
    ap = argparse.ArgumentParser(description="FileVault v2 — self-hosted file vault")
    ap.add_argument("--port", type=int, default=PORT)
    ap.add_argument("--vault", default=VAULT_DIR, help="flat folder for stored blobs")
    ap.add_argument("--db", default=DB_PATH, help="SQLite index path")
    ap.add_argument("--password", default=PASSWORD, help="optional shared passphrase")
    args = ap.parse_args()
    PORT = args.port
    VAULT_DIR = os.path.abspath(os.path.expanduser(args.vault))
    DB_PATH = os.path.abspath(os.path.expanduser(args.db))
    PASSWORD = args.password
    init_db()
    print(f"[filevault] http://{lan_ip()}:{PORT}  vault={VAULT_DIR}  db={DB_PATH}")
    app.run(host="0.0.0.0", port=PORT, threaded=True)


if __name__ == "__main__":
    main()
```

## Install and run

```bash
# 1. Save the code
nano server.py        # paste the code, save

# 2. Install the one dependency
pip install flask

# 3. Start it
python3 server.py --port 5400
```

First run prints the address:

```
[filevault] http://192.168.1.10:5400  vault=/home/you/Host-it/vault  db=/home/you/Host-it/filevault.db
```

Open `http://<server-ip>:5400` from any device on the LAN.

With a shared passphrase:

```bash
python3 server.py --password 'something-only-your-house-known'
```

Optional: run it as a service. Create `/etc/systemd/system/filevault.service`:

```ini
[Unit]
Description=FileVault file vault
After=network-online.target

[Service]
ExecStart=/usr/bin/python3 /path/to/server.py --port 5400
Restart=always
User=youruser

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable --now filevault
```

## Usage

1. **Folders**: click "+ Folder" in the sidebar to create one inside the selected folder. Click a folder to browse it. Rename and Delete work on the selected folder; deleting a folder deletes everything inside it, permanently.
2. **Upload**: pick the destination folder, choose one or more files, click Upload. Each file gets a report line: saved, or skipped as a duplicate of an existing file.
3. **Search**: type in the search box. Plain words match name, tags or notes (all words must match). Filters: `tag:receipts`, `type:document`, `folder:work`. The scope select chooses between the current folder + subfolders and the whole vault.
4. **Per file**: click the name to download, Rename to change the name, Tags to edit tags and notes, Move to change folder, Delete to remove permanently.
5. **Devices**: every upload records the device that dropped it. Type your device name in the upload bar (it is remembered in your browser), or leave it empty and FileVault resolves the hostname from your IP, falling back to the IP itself. The sidebar Devices section lists every device with file counts; click one to browse everything it dropped across the vault (click a folder to go back to folder browsing). `device:phone` also works as a search filter, and `GET /api/devices` lists them for other modules.
6. **From other modules**: `GET /api/list?folder=work&q=tag:receipts`, `GET /api/list?device=phone`, `GET /api/file/<id>` for metadata, `GET /raw/<id>` for the bytes, `POST /upload` (multipart, field `files`, plus `folder` and optional `device`) to add files over HTTP.

## Things to customize

At the top of `server.py` (CLI flags override the first four):

- `PORT = 5400` — web port (`--port`)
- `VAULT_DIR` — flat folder for stored blobs, default `vault/` next to `server.py` (`--vault`)
- `DB_PATH` — SQLite index, default `filevault.db` next to `server.py` (`--db`)
- `PASSWORD = ""` — shared passphrase; empty means open to the LAN (`--password`)
- `SEARCH_LIMIT = 500` — maximum rows returned per list/search call
- `CATEGORY_EXTS` — extension to category map; add your own types
- `DEVICE_TTL = 3600` — seconds a reverse-DNS device name is cached before it is looked up again

## Limitations

- Delete is permanent: there is no trash. Folder delete removes every file inside it.
- Dedup is by content hash: identical bytes are skipped, but same name with different bytes is allowed and stored separately.
- Search is substring matching, not fuzzy; `tag:` filters are substring matches on the tags field, not exact tag equality.
- Folders are virtual: the disk stays flat, so backing up means copying `vault/` and `filevault.db` together.
- Login is one shared passphrase with in-memory sessions: a restart logs everyone out, and there are no per-user accounts.
- Device labels are recorded per upload and cannot be renamed afterwards; devices whose IP does not resolve in reverse DNS fall back to showing their IP address.
- Plain HTTP. Use CertForge to put it behind HTTPS on the LAN.
- Version 2 starts a fresh database: the old `File-Vault.db` is not read, and files already sitting in `vault/` from v1 are not indexed. Re-upload anything you want indexed.

## Notes

- Migration from v1: v2 uses `filevault.db` and starts empty. Keep the old database file as a backup; re-upload files you want in the new index.
- Disk layout: `vault/` holds blobs named `<token>_<original name>`; the original display name, folder, tags and notes live only in the database.
- Uptime-Board can poll `http://<server-ip>:5400/health`.
- Device columns are added to an existing `filevault.db` automatically on first start; files uploaded before this update keep an empty device until they are re-uploaded.
- `GET /api/devices` returns `{"devices": [{"device": name, "n": count, "autos": auto-detected count}]}` for other Host-it modules.
- The old doc's code used port 6060; v2 uses 5400 to match the site tile.
- Renaming a folder rewrites the path prefix over the folders and files tables in one transaction, so nested contents move with it.