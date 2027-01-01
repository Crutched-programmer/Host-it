# QRDrop

> Scan-to-open LAN sharing for your Host-it server. Share text, links, Wi-Fi join codes, contacts and files from the old PC to any phone: every drop gets a QR code and a short link that opens a phone-sized page.

## The Problem It Solves

Getting a link, a photo, a Wi-Fi password or a contact from a computer to a phone is still awkward: messaging yourself, typing long URLs, or fumbling with cables and cloud uploads. QRDrop turns the Host-it box into the sharing endpoint. Create a drop on the server, point any phone camera at the QR code, and the phone opens the content natively: links open in the browser, Wi-Fi QR codes join the network straight from the camera app, contacts offer to save themselves. Every drop has a lifetime and an optional one-shot mode, so nothing lingers on the LAN.

## Features

- Five drop kinds: text, link, Wi-Fi join code, contact card (vCard) and file
- Wi-Fi drops encode the `WIFI:` join URI itself, so camera apps join the network without opening a page
- Contact drops encode the vCard directly (up to 1500 characters) or fall back to a short link with a `.vcf` download
- File drops upload raw bytes, up to 50 MB, and download with the original filename
- TTLs of 5 minutes, 1 hour, 1 day or 7 days, plus a one-shot mode that deletes the drop after first use
- Web dashboard on port 5120: live QR thumbnails, open/download counters, copy, delete, 3-second refresh
- CLI for everything: `add`, `url`, `wifi`, `vcard`, `file`, `list`, and `qr` to print a drop QR as ASCII right in the terminal
- State survives restarts in `~/.qrdrop/drops.json`; expired drops and orphaned files are reaped automatically
- Board stays small: oldest drops are pruned past the 100-drop cap
- JSON API (`/api/drops`, `/health`) and a phone-sized page for every drop

## Tech Stack

- Python 3.7+ standard library: `http.server`, `threading`, `json`, `uuid`, `socket`
- The `qrcode` package for QR generation (SVG output, no Pillow needed)
- Browser side: plain HTML + JavaScript using `fetch`, no frameworks
- JSON file for state, plain files for shared files

## Requirements

```bash
python3 --version        # needs 3.7 or newer
pip install qrcode       # QR generation (SVG, no Pillow needed)
```

Linux or WSL, as for the rest of Host-it. Port 5120 must be free. Phones only need to be on the same network as the server.

## Code

Save as `qrdrop.py`:

```python
#!/usr/bin/env python3
"""
QRDrop - scan-to-open LAN sharing.

Share text, links, Wi-Fi join codes, contacts and files from the Host-it box
to any phone: every drop gets a QR code and a short link that opens a
phone-sized page on the LAN.

Deps: Python 3 stdlib + the `qrcode` package (SVG output, no Pillow needed):
    pip install qrcode
"""

import argparse
import html
import io
import json
import os
import re
import socket
import sys
import threading
import time
import uuid
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import parse_qs, unquote, urlparse

try:
    import qrcode
    import qrcode.image.svg
except ImportError:
    qrcode = None

PORT = 5120
BASE_DIR = os.path.expanduser('~/.qrdrop')
STATE_FILE = os.path.join(BASE_DIR, 'drops.json')
FILE_DIR = os.path.join(BASE_DIR, 'files')

MAX_DROPS = 100
MAX_FILE_MB = 50
REAP_INTERVAL = 30
VCARD_QR_LIMIT = 1500
DEFAULT_TTL = '1d'
TTL_CHOICES = {'5m': 300, '1h': 3600, '1d': 86400, '7d': 604800}

DROPS = {}
LOCK = threading.RLock()


# ---------------------------------------------------------------- state

def load_state():
    global DROPS
    if not os.path.exists(STATE_FILE):
        return
    try:
        with open(STATE_FILE, 'r', encoding='utf-8') as f:
            data = json.load(f)
        drops = data.get('drops', {})
        if isinstance(drops, dict):
            DROPS = drops
    except (OSError, ValueError):
        pass


def save_state():
    with LOCK:
        tmp = STATE_FILE + '.tmp'
        with open(tmp, 'w', encoding='utf-8') as f:
            json.dump({'drops': DROPS}, f, ensure_ascii=False, indent=1)
        os.replace(tmp, STATE_FILE)


def drop_file_path(did):
    return os.path.join(FILE_DIR, did)


def remove_drop(did):
    with LOCK:
        d = DROPS.pop(did, None)
        if d:
            try:
                if d.get('file') and os.path.exists(drop_file_path(did)):
                    os.remove(drop_file_path(did))
            except OSError:
                pass
        save_state()


def sweep_orphans():
    if not os.path.isdir(FILE_DIR):
        return
    with LOCK:
        known = set(DROPS.keys())
    for name in os.listdir(FILE_DIR):
        if name not in known:
            try:
                os.remove(os.path.join(FILE_DIR, name))
            except OSError:
                pass


def reap_loop():
    while True:
        time.sleep(REAP_INTERVAL)
        now = time.time()
        with LOCK:
            expired = [did for did, d in DROPS.items()
                       if d.get('expires', 0) and now > d['expires']]
        for did in expired:
            remove_drop(did)


# ---------------------------------------------------------------- helpers

def lan_ip():
    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    try:
        s.connect(('10.255.255.255', 1))
        ip = s.getsockname()[0]
    except OSError:
        ip = '127.0.0.1'
    finally:
        s.close()
    return ip


def safe_name(name, fallback='file'):
    name = os.path.basename(name.replace('\\', '/')).strip()
    name = re.sub(r'[\x00-\x1f]', '', name)
    return name[:150] or fallback


def wifi_uri(ssid, password='', enc='WPA'):
    def esc(s):
        return re.sub(r'([\\;,:"\'])', r'\\\1', s)
    parts = ['WIFI:T:%s' % enc, 'S:%s' % esc(ssid)]
    if password and enc != 'nopass':
        parts.append('P:%s' % esc(password))
    return ';'.join(parts) + ';;'


def vcard_text(name, phone='', email='', org=''):
    lines = ['BEGIN:VCARD', 'VERSION:3.0', 'FN:' + name]
    if org:
        lines.append('ORG:' + org)
    if phone:
        lines.append('TEL;TYPE=CELL:' + phone)
    if email:
        lines.append('EMAIL:' + email)
    lines.append('END:VCARD')
    return '\r\n'.join(lines)


def qr_payload(d):
    """What the QR code itself encodes: native content where phones can act
    on it directly, a short link for everything else."""
    did = d['id']
    short = 'http://%s:%d/d/%s' % (lan_ip(), PORT, did)
    kind = d['kind']
    if kind == 'url':
        return d['content']
    if kind == 'wifi':
        return d['content']
    if kind == 'vcard' and len(d['content']) <= VCARD_QR_LIMIT:
        return d['content']
    return short


def make_qr_svg(text):
    if qrcode is None:
        return None
    try:
        qr = qrcode.QRCode(
            error_correction=qrcode.constants.ERROR_CORRECT_M,
            box_size=10, border=2,
            image_factory=qrcode.image.svg.SvgPathImage)
        qr.add_data(text)
        qr.make(fit=True)
        img = qr.make_image()
        try:
            buf = io.BytesIO()
            img.save(buf)
            return buf.getvalue()
        except TypeError:
            out = io.StringIO()
            img.save(out, kind='svg')
            return out.getvalue().encode('utf-8')
    except Exception:
        return None


def print_qr_ascii(text):
    if qrcode is None:
        print('qrcode package not installed - run: pip install qrcode')
        return
    qr = qrcode.QRCode(border=2)
    qr.add_data(text)
    qr.make(fit=True)
    qr.print_ascii(out=sys.stdout, invert=True)


# ---------------------------------------------------------------- creation

def create_drop(kind, title='', content='', ttl_key=DEFAULT_TTL,
                oneshot=False, file_name=None, file_bytes=None, file_type=''):
    if kind not in ('text', 'url', 'wifi', 'vcard', 'file'):
        raise ValueError('unknown kind: %s' % kind)
    if ttl_key not in TTL_CHOICES:
        ttl_key = DEFAULT_TTL
    with LOCK:
        did = uuid.uuid4().hex[:8]
        now = time.time()
        d = {
            'id': did,
            'kind': kind,
            'title': (title or '').strip()[:100],
            'content': content or '',
            'ttl': ttl_key,
            'created': now,
            'expires': now + TTL_CHOICES[ttl_key],
            'oneshot': bool(oneshot),
            'opens': 0,
            'downloads': 0,
        }
        if kind == 'file':
            if file_bytes is None:
                raise ValueError('file content missing')
            os.makedirs(FILE_DIR, exist_ok=True)
            with open(drop_file_path(did), 'wb') as f:
                f.write(file_bytes)
            d['file_name'] = safe_name(file_name or 'file')
            d['file_size'] = len(file_bytes)
            d['file_type'] = file_type or 'application/octet-stream'
        DROPS[did] = d
        # keep the board small: drop the oldest entries past the cap
        while len(DROPS) > MAX_DROPS:
            oldest = min(DROPS, key=lambda k: DROPS[k]['created'])
            if oldest == did:
                break
            remove_drop(oldest)
        save_state()
        return dict(d)


# ---------------------------------------------------------------- pages

DROP_PAGE = """<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>__TITLE__</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: system-ui, sans-serif; background: #0f1420; color: #e8ecf4;
         display: flex; justify-content: center; padding: 24px 16px; }
  .card { width: 100%; max-width: 420px; background: #171e2e; border-radius: 14px;
          padding: 24px; text-align: center; }
  .badge { display: inline-block; font-size: 12px; letter-spacing: 1px;
           text-transform: uppercase; color: #7fa6ff; margin-bottom: 12px; }
  h1 { font-size: 20px; margin-bottom: 16px; word-break: break-word; }
  .qr { background: #fff; border-radius: 12px; padding: 12px; display: inline-block;
        margin-bottom: 16px; }
  .qr img { display: block; width: 220px; height: 220px; }
  .body { font-size: 15px; line-height: 1.5; word-break: break-word; margin-bottom: 16px; }
  pre.body { white-space: pre-wrap; text-align: left; background: #0f1420;
             border-radius: 8px; padding: 12px; }
  .meta { font-size: 12px; color: #8a93a8; margin-bottom: 16px; }
  a.btn, button.btn { display: inline-block; background: #3b82f6; color: #fff;
      text-decoration: none; border: 0; border-radius: 8px; padding: 12px 22px;
      font-size: 15px; margin: 4px; cursor: pointer; }
  .warn { font-size: 12px; color: #f0a24b; margin-top: 14px; }
</style>
</head>
<body>
  <div class="card">
    <div class="badge">QRDrop &middot; __KIND__</div>
    <h1>__TITLE__</h1>
    <div class="qr"><img src="/qr/__ID__.svg" alt="QR code"></div>
    <div class="body">__BODY__</div>
    <div class="meta">__META__</div>
    __ACTIONS__
    <div class="warn">__ONESHOT__</div>
  </div>
</body>
</html>
"""

PAGE = """<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>QRDrop</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: system-ui, sans-serif; background: #0f1420; color: #e8ecf4; }
  .wrap { max-width: 900px; margin: 0 auto; padding: 24px 16px 60px; }
  h1 { font-size: 26px; margin-bottom: 4px; }
  .sub { color: #8a93a8; font-size: 14px; margin-bottom: 20px; }
  .panel { background: #171e2e; border-radius: 12px; padding: 18px; margin-bottom: 24px; }
  label { display: block; font-size: 12px; color: #8a93a8; margin: 10px 0 4px; }
  input, select, textarea { width: 100%; background: #0f1420; color: #e8ecf4;
      border: 1px solid #2a3448; border-radius: 8px; padding: 9px 10px; font-size: 14px; }
  textarea { min-height: 70px; resize: vertical; font-family: inherit; }
  .row { display: flex; gap: 10px; flex-wrap: wrap; }
  .row > div { flex: 1 1 140px; }
  .chk { display: flex; align-items: center; gap: 8px; margin-top: 12px; font-size: 14px; }
  .chk input { width: auto; }
  button.go { margin-top: 14px; background: #3b82f6; border: 0; color: #fff;
      border-radius: 8px; padding: 11px 22px; font-size: 15px; cursor: pointer; }
  .msg { font-size: 13px; margin-top: 10px; color: #7fd49a; min-height: 18px; }
  .kind-fields { display: none; }
  .kind-fields.on { display: block; }
  .drop { display: flex; gap: 14px; background: #171e2e; border-radius: 12px;
          padding: 14px; margin-bottom: 12px; align-items: center; }
  .drop img { width: 84px; height: 84px; background: #fff; border-radius: 8px; padding: 5px; }
  .drop .info { flex: 1; min-width: 0; }
  .drop .t { font-size: 15px; margin-bottom: 2px; word-break: break-word; }
  .drop .m { font-size: 12px; color: #8a93a8; }
  .drop .acts { display: flex; gap: 6px; flex-wrap: wrap; margin-top: 6px; }
  .drop button { background: #232c42; color: #cdd6ea; border: 0; border-radius: 6px;
      padding: 6px 10px; font-size: 12px; cursor: pointer; }
  .drop button.danger { background: #4b2028; color: #f0a7b3; }
  .gone { text-align: center; color: #8a93a8; font-size: 14px; padding: 30px 0; }
</style>
</head>
<body>
<div class="wrap">
  <h1>QRDrop</h1>
  <div class="sub">Scan-to-open sharing on the LAN. Everything here also shows a QR code any phone camera can open.</div>

  <div class="panel">
    <div class="row">
      <div><label>Kind</label>
        <select id="kind">
          <option value="text">Text</option>
          <option value="url">Link</option>
          <option value="wifi">Wi-Fi join</option>
          <option value="vcard">Contact</option>
          <option value="file">File</option>
        </select>
      </div>
      <div><label>Label (optional)</label><input type="text" id="title" maxlength="100"></div>
      <div><label>Expires in</label>
        <select id="ttl">
          <option value="5m">5 minutes</option>
          <option value="1h">1 hour</option>
          <option value="1d" selected>1 day</option>
          <option value="7d">7 days</option>
        </select>
      </div>
    </div>
    <div class="kind-fields on" data-kind="text">
      <label>Text</label><textarea id="f-text"></textarea>
    </div>
    <div class="kind-fields" data-kind="url">
      <label>URL</label><input type="url" id="f-url" placeholder="https://...">
    </div>
    <div class="kind-fields" data-kind="wifi">
      <div class="row">
        <div><label>Network name (SSID)</label><input type="text" id="f-ssid"></div>
        <div><label>Password</label><input type="text" id="f-pass"></div>
        <div><label>Security</label>
          <select id="f-enc">
            <option value="WPA">WPA/WPA2/WPA3</option>
            <option value="WEP">WEP</option>
            <option value="nopass">Open</option>
          </select>
        </div>
      </div>
    </div>
    <div class="kind-fields" data-kind="vcard">
      <div class="row">
        <div><label>Name</label><input type="text" id="f-name"></div>
        <div><label>Phone</label><input type="text" id="f-phone"></div>
      </div>
      <div class="row">
        <div><label>Email</label><input type="text" id="f-email"></div>
        <div><label>Organisation</label><input type="text" id="f-org"></div>
      </div>
    </div>
    <div class="kind-fields" data-kind="file">
      <label>File (up to 50 MB)</label><input type="file" id="f-file">
    </div>
    <div class="chk"><input type="checkbox" id="oneshot"> One-shot (drop disappears after first use)</div>
    <button class="go" id="go">Create drop</button>
    <div class="msg" id="msg"></div>
  </div>

  <div id="list"></div>
  <div class="gone" id="gone" style="display:none">No active drops.</div>
</div>

<script>
const kindSel = document.getElementById('kind');
kindSel.addEventListener('change', () => {
  document.querySelectorAll('.kind-fields').forEach(el => {
    el.classList.toggle('on', el.dataset.kind === kindSel.value);
  });
});

const val = id => document.getElementById(id).value.trim();

document.getElementById('go').addEventListener('click', async () => {
  const msg = document.getElementById('msg');
  const kind = kindSel.value;
  const ttl = document.getElementById('ttl').value;
  const oneshot = document.getElementById('oneshot').checked ? '1' : '0';
  msg.textContent = '';
  try {
    let res;
    if (kind === 'file') {
      const f = document.getElementById('f-file').files[0];
      if (!f) { msg.textContent = 'Pick a file first.'; return; }
      res = await fetch('/api/create?kind=file&ttl=' + ttl + '&oneshot=' + oneshot +
        '&name=' + encodeURIComponent(f.name), { method: 'POST', body: await f.arrayBuffer() });
    } else {
      const payload = { kind: kind, title: val('title') };
      if (kind === 'text') payload.content = document.getElementById('f-text').value;
      if (kind === 'url') payload.content = val('f-url');
      if (kind === 'wifi') { payload.ssid = val('f-ssid'); payload.password = document.getElementById('f-pass').value; payload.enc = val('f-enc'); }
      if (kind === 'vcard') { payload.name = val('f-name'); payload.phone = val('f-phone'); payload.email = val('f-email'); payload.org = val('f-org'); }
      res = await fetch('/api/create?ttl=' + ttl + '&oneshot=' + oneshot, {
        method: 'POST', headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload) });
    }
    const out = await res.json();
    if (!res.ok) { msg.textContent = out.error || 'Failed.'; return; }
    msg.textContent = 'Created drop ' + out.id + ' - open http://' + location.host + '/d/' + out.id;
    refresh();
  } catch (e) { msg.textContent = 'Request failed: ' + e; }
});

function copyText(text, btn) {
  const done = () => { btn.textContent = 'Copied'; setTimeout(() => { btn.textContent = 'Copy'; }, 1200); };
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

const cards = new Map();
function buildCard(d) {
  const el = document.createElement('div');
  el.className = 'drop';
  const img = document.createElement('img');
  img.src = '/qr/' + d.id + '.svg';
  img.alt = 'QR';
  el.appendChild(img);
  const info = document.createElement('div');
  info.className = 'info';
  const t = document.createElement('div'); t.className = 't';
  const m = document.createElement('div'); m.className = 'm';
  const acts = document.createElement('div'); acts.className = 'acts';
  const open = document.createElement('button'); open.textContent = 'Open';
  open.addEventListener('click', () => window.open('/d/' + d.id, '_blank'));
  const copy = document.createElement('button'); copy.textContent = 'Copy';
  copy.addEventListener('click', () => copyText(d.qrtext || '', copy));
  const del = document.createElement('button'); del.textContent = 'Delete'; del.className = 'danger';
  del.addEventListener('click', async () => {
    await fetch('/api/delete/' + d.id, { method: 'POST' }); refresh();
  });
  acts.appendChild(open); acts.appendChild(copy); acts.appendChild(del);
  info.appendChild(t); info.appendChild(m); info.appendChild(acts);
  el.appendChild(info);
  cards.set(d.id, { el: el, t: t, m: m });
  return el;
}

async function refresh() {
  try {
    const res = await fetch('/api/drops');
    const list = await res.json();
    const box = document.getElementById('list');
    const seen = new Set();
    for (const d of list) {
      seen.add(d.id);
      let c = cards.get(d.id);
      if (!c) { c = buildCard(d); box.appendChild(c.el); }
      c.t.textContent = d.title || d.short;
      const bits = [d.kind, d.ttl];
      if (d.oneshot) bits.push('one-shot');
      bits.push(d.opens + ' opens');
      if (d.kind === 'file') bits.push(d.downloads + ' downloads');
      bits.push('expires ' + d.expires_in);
      c.m.textContent = bits.join(' | ');
    }
    for (const [id, c] of cards) {
      if (!seen.has(id)) { c.el.remove(); cards.delete(id); }
    }
    document.getElementById('gone').style.display = list.length ? 'none' : 'block';
  } catch (e) {}
}
refresh();
setInterval(refresh, 3000);
</script>
</body>
</html>
"""


def drop_page(d):
    kind = d['kind']
    did = d['id']
    title = d['title'] or {'text': 'Text drop', 'url': 'Link drop',
                           'wifi': 'Wi-Fi join', 'vcard': 'Contact',
                           'file': 'File drop'}.get(kind, 'Drop')
    if kind == 'text':
        body = '<pre class="body">%s</pre>' % html.escape(d['content'])
        actions = ('<button class="btn" id="cp">Copy text</button>'
                   '<script>document.getElementById("cp").addEventListener('
                   '"click",function(){var t=%s;'
                   'if(navigator.clipboard){navigator.clipboard.writeText(t);}'
                   'else{var a=document.createElement("textarea");a.value=t;'
                   'document.body.appendChild(a);a.select();'
                   'document.execCommand("copy");document.body.removeChild(a);}'
                   'this.textContent="Copied";});</script>'
                   % json.dumps(d['content']).replace('</', '<\\/'))
    elif kind == 'url':
        body = '<a href="%s" style="color:#7fa6ff;word-break:break-all">%s</a>' % (
            html.escape(d['content'], quote=True), html.escape(d['content']))
        actions = '<a class="btn" href="%s">Open link</a>' % html.escape(d['content'], quote=True)
    elif kind == 'wifi':
        ssid = re.search(r'S:((?:\\.|[^;])*)', d['content'])
        pwd = re.search(r'P:((?:\\.|[^;])*)', d['content'])
        shown = 'Network: <b>%s</b><br>Password: <b>%s</b><br><br>Scan the QR code with your camera to join.' % (
            html.escape(unquote_escape(ssid.group(1))) if ssid else '?',
            html.escape(unquote_escape(pwd.group(1))) if pwd else '(open network)')
        body = shown
        actions = ''
    elif kind == 'vcard':
        body = '<pre class="body">%s</pre>' % html.escape(d['content'])
        actions = '<a class="btn" href="/d/%s?dl=1">Save contact (.vcf)</a>' % did
    else:
        size = d.get('file_size', 0)
        body = 'File: <b>%s</b><br>Size: %s<br><br>Scan the QR code to download.' % (
            html.escape(d.get('file_name', 'file')), human_size(size))
        actions = '<a class="btn" href="/file/%s">Download</a>' % did
    meta = 'Expires in %s &middot; opened %d time(s)' % (
        d['ttl'], d.get('opens', 0))
    if kind == 'file':
        meta += ' &middot; downloaded %d time(s)' % d.get('downloads', 0)
    oneshot = ''
    if d.get('oneshot'):
        oneshot = ('One-shot drop: this %s disappears after you use it once.'
                   % ('download' if kind == 'file' else 'page'))
    page = (DROP_PAGE
            .replace('__TITLE__', html.escape(title))
            .replace('__KIND__', kind)
            .replace('__ID__', did)
            .replace('__BODY__', body)
            .replace('__META__', meta)
            .replace('__ACTIONS__', actions)
            .replace('__ONESHOT__', oneshot))
    return page


def unquote_escape(s):
    return re.sub(r'\\(.)', r'\1', s or '')


def human_ttl(seconds):
    seconds = max(0, int(seconds))
    if seconds < 60:
        return '%ds' % seconds
    m = seconds // 60
    if m < 60:
        return '%dm' % m
    h = m // 60
    if h < 48:
        return '%dh' % h
    return '%dd' % (h // 24)


def human_size(n):
    for unit in ('B', 'KB', 'MB', 'GB'):
        if n < 1024:
            return '%.1f %s' % (n, unit) if unit != 'B' else '%d B' % n
        n /= 1024.0
    return '%.1f TB' % n


# ---------------------------------------------------------------- server

class QRDropHandler(BaseHTTPRequestHandler):
    server_version = 'QRDrop/1.0'

    def log_message(self, fmt, *args):
        pass

    def _send(self, code, body, ctype='application/json; charset=utf-8', extra=None):
        self.send_response(code)
        self.send_header('Content-Type', ctype)
        self.send_header('Content-Length', str(len(body)))
        self.send_header('Cache-Control', 'no-store')
        for k, v in (extra or {}).items():
            self.send_header(k, v)
        self.end_headers()
        self.wfile.write(body)

    def _json(self, obj, code=200):
        self._send(code, json.dumps(obj).encode('utf-8'))

    def _not_found(self, msg='Not found'):
        self._json({'error': msg}, 404)

    def _redirect_target(self, did):
        return '/d/%s' % did

    def do_GET(self):
        parsed = urlparse(self.path)
        path = parsed.path
        qs = parse_qs(parsed.query)
        if path == '/':
            self._send(200, PAGE.encode('utf-8'), 'text/html; charset=utf-8')
            return
        if path == '/health':
            with LOCK:
                alive = [d for d in DROPS.values()
                         if not (d.get('expires', 0) and time.time() > d['expires'])]
            self._json({'ok': True, 'service': 'qrdrop', 'drops': len(alive)})
            return
        if path == '/api/drops':
            now = time.time()
            out = []
            with LOCK:
                items = sorted(DROPS.values(), key=lambda d: d['created'], reverse=True)
                for d in items:
                    if d.get('expires', 0) and now > d['expires']:
                        continue
                    dd = dict(d)
                    dd.pop('content', None)
                    dd['short'] = 'http://%s:%d/d/%s' % (lan_ip(), PORT, d['id'])
                    dd['qrtext'] = qr_payload(d)
                    dd['expires_in'] = human_ttl(d['expires'] - now)
                    out.append(dd)
            self._json(out)
            return
        m = re.match(r'^/api/drop/([0-9a-f]+)$', path)
        if m:
            with LOCK:
                d = DROPS.get(m.group(1))
                dd = dict(d) if d else None
            if not dd:
                self._not_found('No such drop')
                return
            self._json(dd)
            return
        m = re.match(r'^/api/qrtext/([0-9a-f]+)$', path)
        if m:
            with LOCK:
                d = DROPS.get(m.group(1))
                dd = dict(d) if d else None
            if not dd:
                self._not_found('No such drop')
                return
            self._json({'id': dd['id'], 'qrtext': qr_payload(dd)})
            return
        m = re.match(r'^/qr/([0-9a-f]+)\.svg$', path)
        if m:
            with LOCK:
                d = DROPS.get(m.group(1))
                dd = dict(d) if d else None
            if not dd:
                self._not_found('No such drop')
                return
            svg = make_qr_svg(qr_payload(dd))
            if svg is None:
                self._json({'error': 'qrcode package not installed'}, 500)
                return
            self._send(200, svg, 'image/svg+xml')
            return
        m = re.match(r'^/d/([0-9a-f]+)$', path)
        if m:
            self.handle_open(m.group(1), bool(qs.get('dl')))
            return
        m = re.match(r'^/file/([0-9a-f]+)$', path)
        if m:
            self.handle_file(m.group(1))
            return
        self._not_found()

    def handle_open(self, did, dl):
        with LOCK:
            d = DROPS.get(did)
            if not d:
                self._not_found('No such drop (it may be one-shot and already used)')
                return
            if d.get('expires', 0) and time.time() > d['expires']:
                remove_drop(did)
                self._not_found('This drop has expired')
                return
            d['opens'] = d.get('opens', 0) + 1
            if dl and d['kind'] == 'vcard':
                body = d['content'].encode('utf-8')
                consume = bool(d.get('oneshot'))
                if consume:
                    remove_drop(did)
                else:
                    save_state()
                self._send(200, body, 'text/vcard; charset=utf-8',
                           {'Content-Disposition': 'attachment; filename="contact.vcf"'})
                return
            consume = bool(d.get('oneshot')) and d['kind'] != 'file'
            page = drop_page(d)
            if consume:
                remove_drop(did)
            else:
                save_state()
        self._send(200, page.encode('utf-8'), 'text/html; charset=utf-8')

    def handle_file(self, did):
        with LOCK:
            d = DROPS.get(did)
            if not d or d['kind'] != 'file':
                self._not_found('No such file drop')
                return
            if d.get('expires', 0) and time.time() > d['expires']:
                remove_drop(did)
                self._not_found('This drop has expired')
                return
            fp = drop_file_path(did)
            if not os.path.exists(fp):
                self._not_found('File missing on disk')
                return
            consume = bool(d.get('oneshot'))
        try:
            with open(fp, 'rb') as f:
                data = f.read()
        except OSError:
            self._not_found('File missing on disk')
            return
        fname = d.get('file_name', 'file')
        try:
            fname.encode('ascii')
            disp = 'attachment; filename="%s"' % fname.replace('"', '')
        except UnicodeEncodeError:
            from urllib.parse import quote as _q
            disp = "attachment; filename*=UTF-8''%s" % _q(fname)
        with LOCK:
            d2 = DROPS.get(did)
            if d2:
                d2['downloads'] = d2.get('downloads', 0) + 1
                if consume:
                    remove_drop(did)
                else:
                    save_state()
        self._send(200, data, d.get('file_type', 'application/octet-stream'),
                   {'Content-Disposition': disp})

    def do_POST(self):
        parsed = urlparse(self.path)
        path = parsed.path
        qs = parse_qs(parsed.query)
        m = re.match(r'^/api/delete/([0-9a-f]+)$', path)
        if m:
            remove_drop(m.group(1))
            self._json({'ok': True})
            return
        if path == '/api/create':
            self.handle_create(qs)
            return
        self._not_found()

    def handle_create(self, qs):
        try:
            length = int(self.headers.get('Content-Length') or 0)
        except ValueError:
            length = 0
        kind = (qs.get('kind', ['text'])[0] or 'text').lower()
        ttl_key = qs.get('ttl', [DEFAULT_TTL])[0]
        oneshot = (qs.get('oneshot', ['0'])[0] or '0') in ('1', 'true', 'yes')
        title = ''
        try:
            if kind == 'file':
                if length > MAX_FILE_MB * 1024 * 1024:
                    self._json({'error': 'File too large (max %d MB)' % MAX_FILE_MB}, 413)
                    return
                data = self.rfile.read(length)
                name = unquote(qs.get('name', ['file'])[0])
                ftype = self.headers.get('Content-Type', '') or ''
                d = create_drop('file', title=name, ttl_key=ttl_key, oneshot=oneshot,
                                file_name=name, file_bytes=data, file_type=ftype)
            else:
                raw = self.rfile.read(length).decode('utf-8', 'replace')
                try:
                    obj = json.loads(raw)
                    if not isinstance(obj, dict):
                        obj = {}
                except ValueError:
                    obj = {'content': raw}
                kind = (obj.get('kind') or kind).lower()
                title = obj.get('title', '')
                if kind == 'wifi':
                    content = wifi_uri(obj.get('ssid', ''), obj.get('password', ''),
                                       obj.get('enc', 'WPA') or 'WPA')
                    if not obj.get('ssid'):
                        self._json({'error': 'SSID required'}, 400)
                        return
                elif kind == 'vcard':
                    if not obj.get('name'):
                        self._json({'error': 'Name required'}, 400)
                        return
                    content = vcard_text(obj.get('name', ''), obj.get('phone', ''),
                                         obj.get('email', ''), obj.get('org', ''))
                else:
                    content = obj.get('content', '')
                    if not content:
                        self._json({'error': 'Content required'}, 400)
                        return
                d = create_drop(kind, title=title, content=content,
                                ttl_key=ttl_key, oneshot=oneshot)
        except ValueError as e:
            self._json({'error': str(e)}, 400)
            return
        out = dict(d)
        out['short'] = 'http://%s:%d/d/%s' % (lan_ip(), PORT, d['id'])
        self._json(out, 201)


def serve(port):
    os.makedirs(BASE_DIR, exist_ok=True)
    os.makedirs(FILE_DIR, exist_ok=True)
    load_state()
    sweep_orphans()
    t = threading.Thread(target=reap_loop, daemon=True)
    t.start()
    httpd = ThreadingHTTPServer(('0.0.0.0', port), QRDropHandler)
    ip = lan_ip()
    print('QRDrop running:')
    print('  dashboard : http://%s:%d' % (ip, port))
    print('  local     : http://127.0.0.1:%d' % port)
    print('  drops dir : %s' % BASE_DIR)
    try:
        httpd.serve_forever()
    except KeyboardInterrupt:
        pass


# ---------------------------------------------------------------- CLI

def http_get(path):
    import urllib.request
    with urllib.request.urlopen('http://127.0.0.1:%d%s' % (PORT, path), timeout=10) as r:
        return json.loads(r.read().decode('utf-8'))


def http_post(path, body, ctype='application/json'):
    import urllib.request
    req = urllib.request.Request('http://127.0.0.1:%d%s' % (PORT, path),
                                 data=body, method='POST')
    if ctype:
        req.add_header('Content-Type', ctype)
    with urllib.request.urlopen(req, timeout=60) as r:
        return json.loads(r.read().decode('utf-8'))


def cli_list():
    rows = http_get('/api/drops')
    if not rows:
        print('No active drops.')
        return
    for d in rows:
        label = d.get('title') or d.get('short')
        print('%-9s %-7s %-40s %-10s opens:%-4s %s' % (
            d['id'], d['kind'], label[:40], d['expires_in'], d['opens'],
            'one-shot' if d['oneshot'] else ''))


def cli_add(kind, content, title, ttl, oneshot):
    out = http_post('/api/create?ttl=%s&oneshot=%s' % (ttl, '1' if oneshot else '0'),
                    json.dumps({'kind': kind, 'content': content, 'title': title}).encode('utf-8'))
    print('Created %s drop %s' % (out['kind'], out['id']))
    print('  page : %s' % out['short'])
    print('  QR   : http://127.0.0.1:%d/qr/%s.svg' % (PORT, out['id']))


def cli_wifi(args):
    uri = wifi_uri(args.ssid, args.password, args.enc)
    out = http_post('/api/create?ttl=%s&oneshot=%s' % (args.ttl, '1' if args.oneshot else '0'),
                    json.dumps({'kind': 'wifi', 'title': 'Wi-Fi: ' + args.ssid, 'ssid': args.ssid,
                                'password': args.password, 'enc': args.enc}).encode('utf-8'))
    print('Created Wi-Fi drop %s' % out['id'])
    print('  page : %s' % out['short'])
    print('  QR   : http://127.0.0.1:%d/qr/%s.svg' % (PORT, out['id']))


def cli_vcard(args):
    out = http_post('/api/create?ttl=%s&oneshot=%s' % (args.ttl, '1' if args.oneshot else '0'),
                    json.dumps({'kind': 'vcard', 'title': args.name, 'name': args.name,
                                'phone': args.phone, 'email': args.email,
                                'org': args.org}).encode('utf-8'))
    print('Created contact drop %s' % out['id'])
    print('  page : %s' % out['short'])
    print('  QR   : http://127.0.0.1:%d/qr/%s.svg' % (PORT, out['id']))


def cli_file(args):
    import urllib.parse
    with open(args.path, 'rb') as f:
        data = f.read()
    if len(data) > MAX_FILE_MB * 1024 * 1024:
        print('File larger than %d MB - refused.' % MAX_FILE_MB)
        return
    name = os.path.basename(args.path)
    out = http_post('/api/create?kind=file&ttl=%s&oneshot=%s&name=%s'
                    % (args.ttl, '1' if args.oneshot else '0', urllib.parse.quote(name)),
                    data, ctype='application/octet-stream')
    print('Created file drop %s (%s)' % (out['id'], name))
    print('  page : %s' % out['short'])
    print('  QR   : http://127.0.0.1:%d/qr/%s.svg' % (PORT, out['id']))


def cli_qr(args):
    out = http_get('/api/qrtext/%s' % args.id)
    print('QR payload: %s' % out['qrtext'])
    print_qr_ascii(out['qrtext'])


def main():
    parser = argparse.ArgumentParser(description='QRDrop - scan-to-open LAN sharing')
    sub = parser.add_subparsers(dest='command')

    p_serve = sub.add_parser('serve', help='run the QRDrop server (default)')
    p_serve.add_argument('--port', type=int, default=PORT)

    p_add = sub.add_parser('add', help='share text')
    p_add.add_argument('text')
    p_add.add_argument('--title', default='')
    p_add.add_argument('--ttl', default=DEFAULT_TTL, choices=sorted(TTL_CHOICES))
    p_add.add_argument('--oneshot', action='store_true')

    p_url = sub.add_parser('url', help='share a link')
    p_url.add_argument('link')
    p_url.add_argument('--title', default='')
    p_url.add_argument('--ttl', default=DEFAULT_TTL, choices=sorted(TTL_CHOICES))
    p_url.add_argument('--oneshot', action='store_true')

    p_wifi = sub.add_parser('wifi', help='share a Wi-Fi join QR')
    p_wifi.add_argument('--ssid', required=True)
    p_wifi.add_argument('--password', default='')
    p_wifi.add_argument('--enc', default='WPA', choices=['WPA', 'WEP', 'nopass'])
    p_wifi.add_argument('--ttl', default=DEFAULT_TTL, choices=sorted(TTL_CHOICES))
    p_wifi.add_argument('--oneshot', action='store_true')

    p_vc = sub.add_parser('vcard', help='share a contact card')
    p_vc.add_argument('--name', required=True)
    p_vc.add_argument('--phone', default='')
    p_vc.add_argument('--email', default='')
    p_vc.add_argument('--org', default='')
    p_vc.add_argument('--ttl', default=DEFAULT_TTL, choices=sorted(TTL_CHOICES))
    p_vc.add_argument('--oneshot', action='store_true')

    p_file = sub.add_parser('file', help='share a file')
    p_file.add_argument('path')
    p_file.add_argument('--ttl', default=DEFAULT_TTL, choices=sorted(TTL_CHOICES))
    p_file.add_argument('--oneshot', action='store_true')

    sub.add_parser('list', help='list active drops')

    p_qr = sub.add_parser('qr', help='print a drop QR as ASCII in the terminal')
    p_qr.add_argument('id')

    args = parser.parse_args()
    if not args.command:
        serve(PORT)
        return
    if args.command == 'serve':
        serve(args.port)
    elif args.command == 'add':
        cli_add('text', args.text, args.title, args.ttl, args.oneshot)
    elif args.command == 'url':
        cli_add('url', args.link, args.title, args.ttl, args.oneshot)
    elif args.command == 'wifi':
        cli_wifi(args)
    elif args.command == 'vcard':
        cli_vcard(args)
    elif args.command == 'file':
        cli_file(args)
    elif args.command == 'list':
        cli_list()
    elif args.command == 'qr':
        cli_qr(args)


if __name__ == '__main__':
    main()
```

## Install and run

```bash
# 1. install the one dependency
pip install qrcode

# 2. start the server
python3 qrdrop.py serve

# 3. open the dashboard from any device on the LAN
#    http://<host-ip>:5120
```

The dashboard prints its LAN address on startup. Point a phone camera at any QR to test.

## Usage

Web dashboard:

- Pick a kind (text, link, Wi-Fi, contact, file), fill the fields, choose a lifetime, optionally tick one-shot, and press Create drop
- Each drop appears with its QR code, open/download counters, an Open button, a Copy button (copies what the QR encodes) and Delete
- Click Open to see exactly what the phone will see

CLI (talks to a running server on 127.0.0.1:5120):

```bash
python3 qrdrop.py add "meeting notes draft" --title Notes --ttl 1h
python3 qrdrop.py url https://example.com/some-long-link --oneshot
python3 qrdrop.py wifi --ssid HomeNet --password s3cret --ttl 7d
python3 qrdrop.py vcard --name "Sashant Sankar" --phone +911234567890
python3 qrdrop.py file ./report.pdf --ttl 1d
python3 qrdrop.py list
python3 qrdrop.py qr <drop-id>      # ASCII QR straight in the terminal
```

Phone side: scan any QR (dashboard, terminal, or printed). The short link form is `http://<host-ip>:5120/d/<id>`; file drops download directly from `http://<host-ip>:5120/file/<id>`.

One-shot behaviour: non-file drops disappear the moment the page is opened; file drops disappear after the first download.

## Things to Customize

| Variable | Default | Effect |
| --- | --- | --- |
| `PORT` | `5120` | Dashboard and API port (also `--port` on `serve`) |
| `BASE_DIR` / `STATE_FILE` / `FILE_DIR` | `~/.qrdrop` | Where state and shared files live |
| `MAX_DROPS` | `100` | Oldest drops are deleted past this cap |
| `MAX_FILE_MB` | `50` | Upload cap per file (HTTP 413 beyond it) |
| `REAP_INTERVAL` | `30` | Seconds between expiry sweeps |
| `DEFAULT_TTL` | `'1d'` | Lifetime used when none is chosen |
| `TTL_CHOICES` | `5m/1h/1d/7d` | Allowed lifetimes in seconds |
| `VCARD_QR_LIMIT` | `1500` | vCards up to this size are encoded in the QR itself; bigger ones fall back to a short link |

## Limitations

- No authentication: anyone on the LAN can open, download or delete drops. Same trade-off as the rest of Host-it; do not expose it past your router
- HTTP only: phone cameras happily scan `http://` QR codes on a LAN, but browsers will mark the dashboard as not secure
- Text drops encode a short link, not the text itself, so the phone needs network access to the server to read them
- Wi-Fi QR joining depends on the phone's camera app supporting `WIFI:` URIs (most Android and iOS versions do)
- QR payloads grow with content: a very long URL makes a dense QR that some cameras struggle with; use one-shot short links instead
- Files are held in memory during download, so keep `MAX_FILE_MB` modest on old hardware
- The `qrcode` package must be installed or the dashboard cannot render QR images

## Notes

- State is JSON, saved atomically on every change, so a crash mid-write cannot corrupt it
- On startup the server sweeps `~/.qrdrop/files` and deletes any file not referenced by a live drop (crash cleanup)
- The CLI only talks to `127.0.0.1:5120` and never touches the state file, so you can run it from the same machine while the server runs
- `python3 qrdrop.py wifi` prints the same `WIFI:` URI the QR encodes; test it by scanning the terminal ASCII QR with a phone
- `/health` returns `{"ok": true, ...}` and is compatible with Uptime-Board
- Everything is deleted automatically at TTL end; deleting from the dashboard is instant and removes the stored file too

