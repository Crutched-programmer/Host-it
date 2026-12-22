# CertForge

> A local certificate authority for your Host-it server. One root to trust, then mint browser-valid TLS certificates for any hostname or IP on your LAN, with an expiry dashboard.

## The Problem It Solves

Every Host-it module serves plain HTTP, so anything you type on the LAN crosses the wire in the clear, and every browser shows trust warnings that train you to click through them. Public certificate authorities will not issue certificates for `.lan` hostnames or private IP addresses, so there is no legitimate way to get HTTPS on a home network. CertForge turns the Host-it box into its own certificate authority: you install one root certificate on each device you own, then mint browser-valid certificates for any hostname or IP on the network. Each issued certificate comes with a copy-paste snippet for wrapping any other Host-it module in TLS, and the dashboard shows every certificate with a color-coded expiry countdown.

## Features

- Root CA bootstrap with one command or one click, stored under `~/.certforge`
- Mint certificates with SAN support for any mix of hostnames and IP addresses, via web form or CLI
- Expiry dashboard: every certificate with a color-coded days-remaining countdown (green over 90 days, amber under 90, red under 30)
- Trust page serving the root certificate with install steps for Debian/Ubuntu, Fedora, Windows, macOS, Android and iOS
- Download-ready `.crt` and `.key` files for every issued certificate
- Copy-paste TLS snippet per certificate for wrapping any other Host-it module's HTTP server
- CLI: `init`, `issue`, `list`, `serve`
- JSON API at `/api/certs` so other Host-it modules can look up certificates and expiry
- Python standard library plus the `openssl` CLI only, single file

## Tech Stack

- Python 3.7+ (standard library only: `http.server`, `subprocess`, `json`, `argparse`, `ipaddress`, `threading`)
- `openssl` CLI (1.1.1 or newer) for all key and certificate operations
- JSON file as the certificate index
- Browser side: plain server-rendered HTML, no JavaScript frameworks

## Requirements

```bash
python3 --version        # needs 3.7 or newer
openssl version          # needs 1.1.1 or newer for -addext support
```

Linux or WSL, as for the rest of Host-it. Port 5080 must be free. The `openssl` binary must be on `PATH`.

## Code

Save as `certforge.py`:

```python
#!/usr/bin/env python3
"""
CertForge - local certificate authority for Host-it.

Dashboard : http://<host-ip>:5080   (issue certs, expiry view, trust page)
CLI       : python3 certforge.py init | issue | list | serve

Stores the root CA and every issued certificate under ~/.certforge.
Needs the openssl CLI (1.1.1+) on PATH. Python stdlib otherwise, single file.
"""

import calendar
import html
import ipaddress
import json
import os
import re
import subprocess
import sys
import threading
import time
from datetime import datetime, timezone
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import parse_qs

# ---------------------- Things to customize ----------------------

PORT = 5080                                    # dashboard port
CF_DIR = os.path.expanduser("~/.certforge")    # where keys and certs live
CA_CN = "CertForge Root CA"                    # common name on the root cert
CA_ORG = "Host-it"                             # organization on the root cert
CA_DAYS = 3650                                 # root CA lifetime in days
DEFAULT_DAYS = 825                             # default lifetime for issued certs
KEY_BITS = 2048                                # RSA key size for issued certs

# -----------------------------------------------------------------

CA_KEY = os.path.join(CF_DIR, "ca.key")
CA_CRT = os.path.join(CF_DIR, "ca.crt")
CA_SRL = os.path.join(CF_DIR, "ca.srl")
ISSUED = os.path.join(CF_DIR, "issued")
INDEX = os.path.join(CF_DIR, "index.json")

LOCK = threading.Lock()

MONTHS = {"Jan": 1, "Feb": 2, "Mar": 3, "Apr": 4, "May": 5, "Jun": 6,
          "Jul": 7, "Aug": 8, "Sep": 9, "Oct": 10, "Nov": 11, "Dec": 12}


def openssl(*args):
    """Run the openssl CLI and raise a readable error on failure."""
    p = subprocess.run(["openssl", *args], capture_output=True, text=True)
    if p.returncode != 0:
        detail = (p.stderr.strip() or p.stdout.strip())[:400]
        raise RuntimeError("openssl " + args[0] + " failed: " + detail)
    return p.stdout


def ensure_dirs():
    os.makedirs(ISSUED, exist_ok=True)


def ca_ready():
    return os.path.exists(CA_CRT) and os.path.exists(CA_KEY)


def init_ca():
    """Create the root CA if needed. Returns True when a new CA was made."""
    ensure_dirs()
    if ca_ready():
        return False
    openssl("req", "-x509", "-newkey", "rsa:" + str(KEY_BITS), "-nodes",
            "-keyout", CA_KEY, "-out", CA_CRT,
            "-days", str(CA_DAYS), "-sha256",
            "-subj", "/CN=" + CA_CN + "/O=" + CA_ORG,
            "-addext", "basicConstraints=critical,CA:TRUE",
            "-addext", "keyUsage=critical,keyCertSign,cRLSign")
    return True


def ca_info():
    if not ca_ready():
        return None
    return {"cn": CA_CN, "expires": cert_enddate(CA_CRT), "crt": CA_CRT}


def clean_name(s):
    """Lowercase, keep letters, digits and hyphens only."""
    return re.sub(r"[^a-z0-9-]+", "-", (s or "").lower()).strip("-")


def split_sans(raw):
    """Parse a comma separated list into (kind, value) pairs.
    Values that parse as IP addresses become IP SANs, everything else DNS."""
    out = []
    for part in (raw or "").replace(";", ",").split(","):
        part = part.strip()
        if not part:
            continue
        try:
            ipaddress.ip_address(part)
            out.append(("IP", part))
        except ValueError:
            out.append(("DNS", part.lower()))
    return out


def ext_block(sans):
    """Build the openssl extension file for a server certificate."""
    lines = [
        "basicConstraints=CA:FALSE",
        "keyUsage=critical,digitalSignature,keyEncipherment",
        "extendedKeyUsage=serverAuth",
        "subjectAltName=@alt_names",
        "",
        "[alt_names]",
    ]
    dns = ip = 0
    for kind, val in sans:
        if kind == "IP":
            ip += 1
            lines.append("IP." + str(ip) + " = " + val)
        else:
            dns += 1
            lines.append("DNS." + str(dns) + " = " + val)
    if dns == 0 and ip == 0:
        lines.append("DNS.1 = localhost")
    return "\n".join(lines) + "\n"


def parse_openssl_time(s):
    """Parse 'Dec 21 17:09:13 2028 GMT' into an epoch timestamp, locale-free."""
    m = re.match(r"([A-Z][a-z]{2})\s+(\d{1,2})\s+(\d{2}):(\d{2}):(\d{2})\s+(\d{4})\s+GMT", s or "")
    if not m or m.group(1) not in MONTHS:
        return 0
    mon, day, hh, mm, ss, year = m.groups()
    return calendar.timegm((int(year), MONTHS[m.group(1)], int(day),
                            int(hh), int(mm), int(ss), 0, 0, 0))


def cert_enddate(path):
    """Read the real notAfter date out of a PEM certificate."""
    try:
        out = openssl("x509", "-in", path, "-noout", "-enddate")
    except (RuntimeError, OSError):
        return 0
    for line in out.splitlines():
        if line.startswith("notAfter="):
            return parse_openssl_time(line.split("=", 1)[1].strip())
    return 0


def load_index():
    try:
        with open(INDEX) as f:
            data = json.load(f)
        return data if isinstance(data, dict) else {}
    except (OSError, ValueError):
        return {}


def save_index(idx):
    tmp = INDEX + ".tmp"
    with open(tmp, "w") as f:
        json.dump(idx, f, indent=2)
    os.replace(tmp, INDEX)


def issue_cert(name, cn, sans, days):
    """Mint a key + certificate signed by the root CA and record it."""
    with LOCK:
        ensure_dirs()
        if not ca_ready():
            init_ca()
        name = clean_name(name)
        if not name:
            raise ValueError("certificate name is empty")
        cn = (cn or name).replace("/", "-")
        key = os.path.join(ISSUED, name + ".key")
        csr = os.path.join(CF_DIR, name + ".csr")
        ext = os.path.join(CF_DIR, name + ".ext")
        crt = os.path.join(ISSUED, name + ".crt")
        if os.path.exists(crt):
            raise ValueError("'" + name + "' already exists. Delete its .crt/.key in " + ISSUED + " first.")
        sans = sans or [("DNS", name)]
        openssl("genrsa", "-out", key, str(KEY_BITS))
        openssl("req", "-new", "-key", key, "-out", csr, "-subj", "/CN=" + cn)
        with open(ext, "w") as f:
            f.write(ext_block(sans))
        openssl("x509", "-req", "-in", csr, "-CA", CA_CRT, "-CAkey", CA_KEY,
                "-CAcreateserial", "-out", crt, "-days", str(days), "-sha256",
                "-extfile", ext)
        for p in (csr, ext):
            try:
                os.remove(p)
            except OSError:
                pass
        expires = cert_enddate(crt)
        rec = {
            "name": name,
            "cn": cn,
            "sans": [k + ":" + v for k, v in sans],
            "created": datetime.now(timezone.utc).isoformat(timespec="seconds"),
            "expires": expires,
            "expires_iso": datetime.fromtimestamp(expires, timezone.utc).isoformat(timespec="seconds") if expires else "",
        }
        idx = load_index()
        idx[name] = rec
        save_index(idx)
        return rec


def list_certs():
    """All issued certificates, soonest expiry first, real dates from the PEM files."""
    now_entries = load_index()
    out = []
    for name, rec in now_entries.items():
        rec = dict(rec)
        crt = os.path.join(ISSUED, name + ".crt")
        if os.path.exists(crt):
            real = cert_enddate(crt)
            if real:
                rec["expires"] = real
                rec["expires_iso"] = datetime.fromtimestamp(real, timezone.utc).isoformat(timespec="seconds")
        out.append(rec)
    out.sort(key=lambda r: r.get("expires") or 0)
    return out


def tls_snippet(name):
    """Copy-paste snippet that TLS-wraps any stdlib http.server socket."""
    crt = os.path.join(ISSUED, name + ".crt")
    key = os.path.join(ISSUED, name + ".key")
    return ("import ssl\n"
            "ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)\n"
            "ctx.load_cert_chain('" + crt + "',\n"
            "                     '" + key + "')\n"
            "httpd.socket = ctx.wrap_socket(httpd.socket, server_side=True)")


# ---------------------- Dashboard ----------------------

PAGE = """<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CertForge</title>
<style>
  body { font-family: monospace; margin: 0; background: #111; color: #eee; }
  .wrap { max-width: 880px; margin: 0 auto; padding: 24px 16px 48px; }
  h1 { font-size: 1.4rem; margin-bottom: 4px; }
  .sub { color: #888; font-size: 0.85rem; }
  .card { border: 1px solid #333; border-radius: 8px; padding: 16px; margin-top: 20px; }
  h2 { font-size: 1rem; margin: 0 0 12px; }
  .status { font-size: 0.85rem; color: #aaa; }
  .status b { color: #eee; }
  form.grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  form.grid label { font-size: 0.75rem; color: #999; display: block; margin-bottom: 3px; }
  form.grid input { width: 100%; box-sizing: border-box; background: #1d1d1d; color: #eee;
                    border: 1px solid #444; padding: 8px; font-family: monospace; }
  form.grid .full { grid-column: 1 / -1; }
  button { padding: 8px 20px; background: #444; color: #eee; border: none; cursor: pointer;
           font-family: monospace; font-size: 0.9rem; }
  button:hover { background: #666; }
  table { width: 100%; border-collapse: collapse; font-size: 0.8rem; }
  th, td { text-align: left; padding: 7px 8px; border-bottom: 1px solid #2a2a2a; }
  th { color: #999; font-weight: normal; }
  td.ok { color: #7c6; } td.warn { color: #fb3; } td.bad { color: #f55; }
  td a { color: #7af; margin-right: 8px; }
  .empty { color: #777; }
  .msg { border: 1px solid #855; background: #311; color: #faa; padding: 10px;
         font-size: 0.85rem; margin-top: 12px; border-radius: 6px; }
  details { border-top: 1px solid #2a2a2a; padding: 8px 0; font-size: 0.8rem; }
  summary { cursor: pointer; color: #7af; }
  pre { background: #1d1d1d; border: 1px solid #333; padding: 10px; overflow-x: auto;
        font-size: 0.75rem; white-space: pre-wrap; }
  .trust a { color: #7af; word-break: break-all; }
  .trust li { margin: 8px 0; line-height: 1.5; }
</style>
</head>
<body>
<div class="wrap">
  <h1>CertForge</h1>
  <div class="sub">Local certificate authority for the LAN. @@STATUS@@</div>
  <form method="POST" action="/init" style="margin-top:8px">
    <button type="submit">Initialize root CA</button>
  </form>

  <div class="card">
    <h2>Issue a certificate</h2>
    <form class="grid" method="POST" action="/issue">
      <div><label>Name (file name, lowercase)</label><input name="name" placeholder="hostit-web" required></div>
      <div><label>Common Name</label><input name="cn" placeholder="hostit.lan"></div>
      <div class="full"><label>SANs: comma separated hostnames and/or IPs</label>
        <input name="sans" placeholder="hostit.lan, 192.168.1.10, localhost"></div>
      <div><label>Valid for (days)</label><input name="days" value="__DAYS__"></div>
      <div style="align-self:end"><button type="submit">Mint</button></div>
    </form>
    @@MSG@@
  </div>

  <div class="card">
    <h2>Issued certificates</h2>
    <table>
      <tr><th>Name</th><th>CN</th><th>SANs</th><th>Expires in</th><th>Files</th></tr>
      @@ROWS@@
    </table>
    @@SNIPPETS@@
  </div>

  <div class="card trust">
    <h2>Trust the root CA</h2>
    <p>Download the root certificate: <a href="/ca.crt">ca.crt</a> (@@CAEXP@@)</p>
    <details open><summary>Debian / Ubuntu</summary>
      <pre>sudo cp ca.crt /usr/local/share/ca-certificates/certforge-root.crt
sudo update-ca-certificates</pre></details>
    <details><summary>Fedora / RHEL</summary>
      <pre>sudo cp ca.crt /etc/pki/ca-trust/source/anchors/
sudo update-ca-trust</pre></details>
    <details><summary>Windows</summary>
      <pre>Double-click ca.crt -> Install Certificate -> Local Machine ->
"Trusted Root Certification Authorities" -> finish, then restart the browser.</pre></details>
    <details><summary>macOS</summary>
      <pre>Double-click ca.crt, add it to the System keychain, then in Keychain
Access set Trust -> "Always Trust" for the CertForge root.</pre></details>
    <details><summary>Android</summary>
      <pre>Settings -> Security -> More security settings -> Encryption & credentials
-> Install a certificate -> CA certificate. Install via the browser or files app.</pre></details>
    <details><summary>iOS</summary>
      <pre>Open /ca.crt in Safari to install the profile, then enable it under
Settings -> General -> About -> Certificate Trust Settings.</pre></details>
  </div>

  <div class="card">
    <h2>API</h2>
    <pre>curl http://&lt;host-ip&gt;:5080/api/certs</pre>
  </div>
</div>
</body>
</html>
"""


def esc(s):
    return html.escape(str(s), quote=True)


def render_page(msg=""):
    status_parts = []
    info = ca_info()
    if info:
        left = int(((info["expires"] or 0) - time.time()) / 86400)
        status_parts.append("Root CA <b>" + esc(CA_CN) + "</b> expires in " + str(left) + " days.")
    else:
        status_parts.append('No root CA yet. Use the form below or run <b>python3 certforge.py init</b>.')
    certs = list_certs()
    status_parts.append("<b>" + str(len(certs)) + "</b> certificate(s) issued.")

    now = time.time()
    rows = []
    for r in certs:
        left = int(((r.get("expires") or 0) - now) / 86400)
        cls = "ok" if left > 90 else ("warn" if left > 30 else "bad")
        rows.append(
            "<tr><td>" + esc(r["name"]) + "</td><td>" + esc(r.get("cn", "")) +
            "</td><td>" + esc(", ".join(r.get("sans") or [])) +
            '</td><td class="' + cls + '">' + str(left) + " d</td>" +
            '<td><a href="/file/' + esc(r["name"]) + '.crt">crt</a>' +
            '<a href="/file/' + esc(r["name"]) + '.key">key</a></td></tr>')
    if not rows:
        rows.append('<tr><td colspan="5" class="empty">Nothing issued yet. Mint your first certificate above.</td></tr>')

    snippets = []
    for r in certs:
        snippets.append(
            "<details><summary>TLS snippet: " + esc(r["name"]) + "</summary><pre>" +
            esc(tls_snippet(r["name"])) + "</pre></details>")

    ca_exp = ""
    if info:
        ca_exp = "expires " + datetime.fromtimestamp(info["expires"] or 0, timezone.utc).strftime("%Y-%m-%d")

    body = PAGE
    body = body.replace("__DAYS__", str(DEFAULT_DAYS))
    body = body.replace("@@STATUS@@", " ".join(status_parts))
    body = body.replace("@@ROWS@@", "".join(rows))
    body = body.replace("@@SNIPPETS@@", "".join(snippets))
    body = body.replace("@@CAEXP@@", esc(ca_exp))
    body = body.replace("@@MSG@@", '<div class="msg">' + esc(msg) + "</div>" if msg else "")
    return body


class Handler(BaseHTTPRequestHandler):
    server_version = "CertForge/1.0"

    def log_message(self, fmt, *args):
        sys.stderr.write("[" + self.log_date_time_string() + "] " + (fmt % args) + "\n")

    def _send(self, code, body, ctype="text/html; charset=utf-8", extra=None):
        data = body.encode("utf-8")
        self.send_response(code)
        self.send_header("Content-Type", ctype)
        self.send_header("Content-Length", str(len(data)))
        for k, v in (extra or {}).items():
            self.send_header(k, v)
        self.end_headers()
        self.wfile.write(data)

    def _redirect(self):
        self.send_response(303)
        self.send_header("Location", "/")
        self.end_headers()

    def do_GET(self):
        path = self.path.split("?", 1)[0]
        if path == "/" or path == "/index.html":
            self._send(200, render_page())
        elif path == "/ca.crt":
            if not os.path.exists(CA_CRT):
                self._send(404, "no root CA yet", "text/plain")
                return
            self._send(200, open(CA_CRT).read(), "application/x-pem-file",
                       {"Content-Disposition": 'attachment; filename="certforge-root.crt"'})
        elif path == "/api/certs":
            payload = {"ca": ca_info(), "certs": list_certs()}
            self._send(200, json.dumps(payload, indent=2), "application/json")
        else:
            m = re.fullmatch(r"/file/([a-z0-9-]+)\.(crt|key)", path)
            if m:
                name, extn = m.groups()
                fpath = os.path.join(ISSUED, name + "." + extn)
                if os.path.exists(fpath):
                    self._send(200, open(fpath).read(), "application/x-pem-file",
                               {"Content-Disposition": 'attachment; filename="' + name + "." + extn + '"'})
                    return
            self._send(404, "not found", "text/plain")

    def do_POST(self):
        length = int(self.headers.get("Content-Length") or 0)
        form = parse_qs(self.rfile.read(length).decode("utf-8"))
        if self.path == "/init":
            made = init_ca()
            self._send(200, render_page("Root CA created." if made else "Root CA already exists."))
        elif self.path == "/issue":
            try:
                rec = issue_cert(form.get("name", [""])[0],
                                 form.get("cn", [""])[0],
                                 split_sans(form.get("sans", [""])[0]),
                                 int(form.get("days", [str(DEFAULT_DAYS)])[0] or DEFAULT_DAYS))
                self._send(200, render_page("Issued '" + rec["name"] + "', valid until " +
                                            (rec["expires_iso"] or "?") + "."))
            except (ValueError, RuntimeError) as e:
                self._send(200, render_page(str(e)))
        else:
            self._redirect()


def serve():
    if init_ca():
        print("Created root CA at " + CA_CRT)
    httpd = ThreadingHTTPServer(("0.0.0.0", PORT), Handler)
    print("CertForge dashboard running at http://0.0.0.0:" + str(PORT))
    try:
        httpd.serve_forever()
    except KeyboardInterrupt:
        pass


def main(argv):
    import argparse
    ap = argparse.ArgumentParser(prog="certforge",
                                 description="Local certificate authority for Host-it")
    sub = ap.add_subparsers(dest="cmd")
    sub.add_parser("init", help="create the root CA if it does not exist")
    p_issue = sub.add_parser("issue", help="mint a server certificate")
    p_issue.add_argument("name", help="certificate name (file name)")
    p_issue.add_argument("--cn", default=None, help="common name, defaults to name")
    p_issue.add_argument("--sans", default="", help="comma separated hostnames and IPs")
    p_issue.add_argument("--days", type=int, default=DEFAULT_DAYS)
    sub.add_parser("list", help="list issued certificates and expiry")
    sub.add_parser("serve", help="run the dashboard on port %d" % PORT)
    args = ap.parse_args(argv)

    if args.cmd == "init":
        made = init_ca()
        print("Root CA created at " + CA_CRT if made else "Root CA already exists at " + CA_CRT)
        print("Install it on your devices from the dashboard Trust page or by copying the file.")
    elif args.cmd == "issue":
        rec = issue_cert(args.name, args.cn, split_sans(args.sans), args.days)
        print("Issued '" + rec["name"] + "' (CN=" + rec["cn"] + ", SANs=" + ", ".join(rec["sans"]) + ")")
        print("Valid until: " + (rec["expires_iso"] or "?"))
        print("Files: " + ISSUED + "/" + rec["name"] + ".crt and .key")
        print("TLS snippet:\n" + tls_snippet(rec["name"]))
    elif args.cmd == "list":
        rows = list_certs()
        if not rows:
            print("Nothing issued yet.")
            return
        now = time.time()
        for r in rows:
            left = int(((r.get("expires") or 0) - now) / 86400)
            print("%-20s CN=%-24s expires in %5d days  (%s)" %
                  (r["name"], r.get("cn", ""), left, r.get("expires_iso", "")))
    elif args.cmd == "serve":
        serve()
    else:
        ap.print_help()


if __name__ == "__main__":
    main(sys.argv[1:])
```

## Install & Run

```bash
mkdir -p ~/hostit/certforge && cd ~/hostit/certforge

# Save certforge.py here, then bootstrap the root CA:
python3 certforge.py init

# Start the dashboard:
python3 certforge.py serve
```

Open `http://<host-ip>:5080` from any device on the network.

```bash
# Find your local IP
hostname -I | awk '{print $1}'
```

Run it in the background the same way as other Host-it modules:

```bash
nohup python3 certforge.py serve > /dev/null 2>&1 &
```

## Usage

1. Run `python3 certforge.py init` once. This creates the root CA in `~/.certforge`.
2. Install the root certificate on every device you will use. Open the dashboard, go to the Trust section, download `ca.crt` and follow the steps for that operating system. This is the one manual step per device.
3. Mint a certificate for the Host-it box itself, either from the dashboard form or the CLI:

```bash
python3 certforge.py issue hostit --sans hostit.lan,192.168.1.10,localhost
```

4. Download the `.crt` and `.key` files from the dashboard, or use them directly from `~/.certforge/issued/`.
5. Check expiry any time:

```bash
python3 certforge.py list
# or
curl http://<host-ip>:5080/api/certs
```

6. Serve any Host-it module over HTTPS using the snippet shown on the dashboard for each certificate:

```python
import ssl
ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
ctx.load_cert_chain('/home/you/.certforge/issued/hostit.crt',
                    '/home/you/.certforge/issued/hostit.key')
httpd.socket = ctx.wrap_socket(httpd.socket, server_side=True)
```

Then open that module as `https://<host-ip>:<port>` with no browser warning.

## Things to Customize

- `PORT` (5080): dashboard port
- `CF_DIR` (`~/.certforge`): where the CA and issued certificates live; point backups here
- `CA_CN` and `CA_ORG`: the name shown on the root certificate in trust dialogs, set before running `init`
- `CA_DAYS` (3650) and `DEFAULT_DAYS` (825): lifetimes for the root and issued certificates
- `KEY_BITS` (2048): RSA key size, raise to 4096 on hardware that can afford the slower handshake

## Limitations

- The root CA key is unencrypted on the server. Anyone with access to the box can mint certificates your devices trust. Protect the Host-it machine.
- Trust must be installed manually on every device; there is no way to push it from the server.
- No CRL or OCSP: "revoking" a certificate means deleting its files and index entry. Devices that already hold a copy would keep trusting it until it expires.
- Private keys download over plain HTTP from the dashboard. On a home LAN this is an accepted trade-off; do not expose CertForge to the internet.
- Browsers key off the SAN list, not the CN. Always include the exact hostname and IP you will type into the URL bar.
- Each device OS handles user CAs differently; some Android app traffic ignores user CAs even when the browser trusts them.

## Notes

- Certificates are re-read from the PEM files on every dashboard load, so expiry shown is always the real date, not a cached value.
- `index.json` is the certificate index. Back it up with the `issued/` folder; deleting the CA folder destroys trust for everything issued.
- The `-CAcreateserial` flag manages `ca.srl` automatically so every certificate gets a unique serial.
- Pairs well with AdGate and WakeNode: once the root is trusted, CertForge snippets can put any Host-it dashboard behind HTTPS in three lines.
- Future ideas: signing submitted CSRs, a client-certificate mode for module-to-module auth, and an auto-enrollment endpoint so other Host-it modules fetch certificates themselves.