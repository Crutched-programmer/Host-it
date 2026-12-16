# AdGate

> A LAN-wide DNS ad blocker for your Host-it server. Point your router's DNS at the Host-it box and ads and trackers disappear on every device on the network: phones, TVs, consoles, laptops, everything, with zero clients to install.

## The Problem It Solves

Ad blockers are per-device and per-browser. Phones, smart TVs, consoles and IoT gadgets have no usable ad blocking at all, and installing something on every laptop is a losing game. Dedicated network blockers (Pi-hole, AdGuard Home) want Docker, databases and a web stack, which is more than an old 4 GB PC should carry. No other Host-it module filters network traffic: NetWatch only lists devices and SysWatch only reads local metrics. AdGate turns the Host-it box into the network's DNS server. It answers every query, hands back `0.0.0.0` for known ad and tracker domains, and forwards everything else upstream with a cache in front. One service, every device filtered.

## Features

- Full LAN DNS server: answers A, AAAA and every other record type for any device pointed at it
- Blocks ad and tracker domains using the StevenBlack hosts blocklist (auto-downloaded on first run, auto-refreshed weekly)
- Suffix matching, so blocking `doubleclick.net` also blocks `stats.doubleclick.net`
- Allowlist overrides for false positives, editable from the dashboard or from a text file
- In-memory answer cache that honors real TTLs (capped), so repeat queries never leave the box
- TCP fallback on the same port: oversized replies (huge TXT/HTTPS records) are served over DNS-over-TCP instead of failing
- Live web dashboard: total, blocked, cached and failed query counts, top blocked domains, uptime
- Add allowlist entries and flush the cache from the dashboard
- Stats survive restarts via a JSON state file
- Zero dependencies beyond the Python standard library

## Tech Stack

- Python 3.8+ (standard library only: `socket`, `socketserver`, `http.server`, `struct`, `json`, `urllib`)
- StevenBlack unified hosts blocklist (~150k domains, plain text)
- DNS on port 53 (UDP with TCP fallback), dashboard HTTP on port 8053

## Requirements

```bash
python3 --version        # needs 3.8 or newer
sudo apt install dnsutils    # optional, for dig testing
curl -sI https://raw.githubusercontent.com | head -1    # outbound access for the blocklist download
```

## Code

Save as `adgate.py`:

```python
#!/usr/bin/env python3
"""
AdGate - LAN-wide DNS ad blocker for Host-it.
Stdlib only. Python 3.8+.
DNS on :53 (UDP + TCP), dashboard on :8053.
"""

import json
import os
import re
import socket
import socketserver
import struct
import threading
import time
from collections import Counter
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.request import urlopen

# ----------------------- Things to customize -----------------------
DNS_HOST          = "0.0.0.0"   # bind address for the DNS server
DNS_PORT          = 53          # standard DNS port; needs root on Linux
WEB_HOST          = "0.0.0.0"
WEB_PORT          = 8053        # stats dashboard
UPSTREAM_DNS      = "1.1.1.1"   # primary upstream resolver
UPSTREAM_DNS2     = "8.8.8.8"   # retry resolver
BLOCKLIST_URL     = "https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts"
BLOCK_TTL         = 300         # TTL (seconds) served for blocked answers
CACHE_LIMIT       = 4096        # max cached upstream answers
CACHE_TTL_CAP     = 3600        # never cache an answer longer than this (seconds)
BLOCKLIST_MAX_AGE = 7 * 86400   # re-download blocklist after this many seconds
STATS_SAVE_EVERY  = 300         # persist stats every N seconds
TOP_N             = 20          # top blocked domains shown on dashboard
# -------------------------------------------------------------------

HERE = os.path.dirname(os.path.abspath(__file__))
BLOCKLIST_FILE = os.path.join(HERE, "blocklist.hosts")
ALLOWLIST_FILE = os.path.join(HERE, "allowlist.txt")
STATE_FILE     = os.path.join(HERE, "adgate_state.json")

QTYPE_A, QTYPE_AAAA = 1, 28

stats = {"total": 0, "blocked": 0, "cached": 0, "failed": 0, "started": time.time()}
stats_lock = threading.Lock()
top_blocked = Counter()

block_set = set()
allow_set = set()
cache = {}                      # (name_lower, qtype) -> (expiry_epoch, payload_after_header)
cache_lock = threading.Lock()
DOMAIN_RE = re.compile(r"^[a-z0-9._-]+$")


# ------------------------------ DNS -------------------------------

def read_name(data, off):
    """Decode a (possibly compressed) DNS name, return (name, next_offset)."""
    labels = []
    while True:
        length = data[off]
        if length & 0xC0 == 0xC0:
            return ".".join(labels), off + 2
        off += 1
        if length == 0:
            return ".".join(labels), off
        labels.append(data[off:off + length].decode("latin-1"))
        off += length


def skip_name(data, off):
    """Walk over a DNS name without decoding; return the end offset."""
    while True:
        length = data[off]
        if length & 0xC0 == 0xC0:
            return off + 2
        off += 1
        if length == 0:
            return off
        off += length


def min_answer_ttl(payload):
    """Smallest TTL across the answer records of a raw response (bytes from offset 12)."""
    try:
        qd, an = struct.unpack_from("!H", payload, 4)[0], struct.unpack_from("!H", payload, 6)[0]
        off = 12
        for _ in range(qd):
            off = skip_name(payload, off) + 4
        smallest = None
        for _ in range(an):
            off = skip_name(payload, off)
            _rtype, _rclass, ttl, rdlen = struct.unpack_from("!HHIH", payload, off)
            off += 10 + rdlen
            if smallest is None or ttl < smallest:
                smallest = ttl
        return smallest
    except Exception:
        return None


def is_blocked(qname):
    name = qname.lower().rstrip(".")
    parts = name.split(".")
    for i in range(len(parts)):
        if ".".join(parts[i:]) in allow_set:
            return False
    for i in range(len(parts)):
        if ".".join(parts[i:]) in block_set:
            return True
    return False


def build_blocked(id_bytes, question, qtype):
    """Synthesize a reply: 0.0.0.0 / :: for A/AAAA, NXDOMAIN for everything else."""
    if qtype in (QTYPE_A, QTYPE_AAAA):
        if qtype == QTYPE_A:
            rtype, rdata = 1, socket.inet_aton("0.0.0.0")
        else:
            rtype, rdata = 28, socket.inet_pton(socket.AF_INET6, "::")
        answer = b"\xc0\x0c" + struct.pack("!HHIH", rtype, 1, BLOCK_TTL, len(rdata)) + rdata
        flags, counts = 0x8180, (1, 1, 0, 0)      # QR+RD+RA, 1 answer
    else:
        answer = b""
        flags, counts = 0x8183, (1, 0, 0, 0)      # QR+RD+RA+NXDOMAIN
    return id_bytes + struct.pack("!HHHHHH", flags, *counts) + question + answer


def forward_upstream(data, qname, qtype):
    """Forward a query upstream, with a TTL-aware cache in front. Returns (payload, was_cached)."""
    key = (qname.lower(), qtype)
    now = time.time()
    with cache_lock:
        hit = cache.get(key)
        if hit and hit[0] > now:
            return hit[1], True
    for server in (UPSTREAM_DNS, UPSTREAM_DNS2):
        try:
            s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
            s.settimeout(3.0)
            s.sendto(data, (server, 53))
            resp, _ = s.recvfrom(8192)
            s.close()
            if len(resp) < 12:
                continue
            payload = resp[12:]
            ttl = min_answer_ttl(payload)
            ttl = CACHE_TTL_CAP if ttl is None else max(1, min(ttl, CACHE_TTL_CAP))
            with cache_lock:
                if len(cache) >= CACHE_LIMIT:
                    expired = [k for k, v in cache.items() if v[0] <= now]
                    for k in expired[:max(1, len(expired))] or [next(iter(cache))]:
                        cache.pop(k, None)
                cache[key] = (now + ttl, payload)
            return payload, False
        except OSError:
            continue
    return None, False


class DNSHandler(socketserver.BaseRequestHandler):
    def handle(self):
        data, sock = self.request
        reply = process_query(data)
        if reply is not None:
            try:
                sock.sendto(reply, self.client_address)
            except OSError:
                pass


def process_query(data):
    """Parse a raw DNS query, apply blocking/cache/upstream, return reply bytes (or None)."""
    try:
        if len(data) < 12:
            return None
        if struct.unpack_from("!H", data, 2)[0] & 0x8000:
            return None                            # a response, not a query
        if struct.unpack_from("!H", data, 4)[0] < 1:
            return None
        qname, off = read_name(data, 12)
        if off + 4 > len(data):
            return None
        qtype, _qclass = struct.unpack_from("!HH", data, off)
        question = data[12:off + 4]                # raw question section, echoed back as-is
    except Exception:
        return None
    qname = qname.rstrip(".")
    with stats_lock:
        stats["total"] += 1

    if is_blocked(qname):
        with stats_lock:
            stats["blocked"] += 1
        top_blocked[qname.lower()] += 1
        return build_blocked(data[:2], question, qtype)
    payload, was_cached = forward_upstream(data, qname, qtype)
    if payload is None:
        with stats_lock:
            stats["failed"] += 1
        return data[:2] + struct.pack("!HHHHHH", 0x8182, 1, 0, 0, 0, 0) + question
    if was_cached:
        with stats_lock:
            stats["cached"] += 1
    return data[:2] + payload


class DNSServer(socketserver.ThreadingUDPServer):
    allow_reuse_address = True
    daemon_threads = True


class DNSTCPServer(socketserver.ThreadingTCPServer):
    allow_reuse_address = True
    daemon_threads = True


class TCPDNSHandler(socketserver.BaseRequestHandler):
    """DNS-over-TCP: 2-byte length-prefixed queries, same processing as UDP."""
    def handle(self):
        try:
            header = b""
            while len(header) < 2:
                chunk = self.request.recv(2 - len(header))
                if not chunk:
                    return
                header += chunk
            (length,) = struct.unpack("!H", header)
            data = b""
            while len(data) < length:
                chunk = self.request.recv(length - len(data))
                if not chunk:
                    return
                data += chunk
        except OSError:
            return
        reply = process_query(data)
        if reply is None or len(reply) > 0xFFFF:
            return
        try:
            self.request.sendall(struct.pack("!H", len(reply)) + reply)
        except OSError:
            pass


# --------------------------- Blocklist ----------------------------

def load_blocklist():
    """Download the blocklist if missing or stale, then parse it into a domain set."""
    stale = (not os.path.exists(BLOCKLIST_FILE)
             or time.time() - os.path.getmtime(BLOCKLIST_FILE) > BLOCKLIST_MAX_AGE)
    if stale:
        try:
            data = urlopen(BLOCKLIST_URL, timeout=30).read().decode("utf-8", "ignore")
            with open(BLOCKLIST_FILE, "w", encoding="utf-8") as f:
                f.write(data)
            print("[adgate] blocklist downloaded")
        except OSError as e:
            print(f"[adgate] blocklist download failed ({e}); using cached copy if any")
    blocked = set()
    if os.path.exists(BLOCKLIST_FILE):
        with open(BLOCKLIST_FILE, encoding="utf-8", errors="ignore") as f:
            for line in f:
                line = line.strip()
                if not line or line.startswith("#"):
                    continue
                parts = line.split()
                dom = parts[1] if len(parts) >= 2 and parts[0] in ("0.0.0.0", "127.0.0.1", "::") else parts[0]
                dom = dom.lower().strip(".")
                if dom and "." in dom and dom != "localhost":
                    blocked.add(dom)
    return blocked


def load_allowlist():
    if os.path.exists(ALLOWLIST_FILE):
        with open(ALLOWLIST_FILE, encoding="utf-8") as f:
            return {line.strip().lower() for line in f
                    if line.strip() and not line.strip().startswith("#")}
    return set()


def refresh_loop():
    """Hourly check: re-download the blocklist when it goes stale."""
    global block_set
    while True:
        time.sleep(3600)
        try:
            if (not os.path.exists(BLOCKLIST_FILE)
                    or time.time() - os.path.getmtime(BLOCKLIST_FILE) > BLOCKLIST_MAX_AGE):
                fresh = load_blocklist()
                if fresh:
                    block_set = fresh
                    print(f"[adgate] blocklist refreshed: {len(fresh)} domains")
        except Exception as e:
            print(f"[adgate] refresh error: {e}")


# ----------------------------- Stats ------------------------------

def save_state():
    with stats_lock:
        snapshot = dict(stats)
        top = top_blocked.most_common(TOP_N)
    tmp = STATE_FILE + ".tmp"
    try:
        with open(tmp, "w", encoding="utf-8") as f:
            json.dump({"stats": snapshot, "top": top}, f)
        os.replace(tmp, STATE_FILE)
    except OSError as e:
        print(f"[adgate] state save failed: {e}")


def load_state():
    if not os.path.exists(STATE_FILE):
        return
    try:
        with open(STATE_FILE, encoding="utf-8") as f:
            state = json.load(f)
        saved = state.get("stats", {})
        for key in ("total", "blocked", "cached", "failed"):
            stats[key] = max(stats[key], int(saved.get(key, 0)))
        if saved.get("started"):
            stats["started"] = float(saved["started"])
        for dom, count in state.get("top", []):
            top_blocked[dom] += int(count)
    except (OSError, ValueError, json.JSONDecodeError) as e:
        print(f"[adgate] state load failed: {e}")


def stats_saver():
    while True:
        time.sleep(STATS_SAVE_EVERY)
        save_state()


# --------------------------- Dashboard ----------------------------

class WebHandler(BaseHTTPRequestHandler):
    def log_message(self, fmt, *args):
        pass

    def do_GET(self):
        path, _, query = self.path.partition("?")
        if path == "/stats":
            self.send_json(self.stats_payload())
        elif path == "/allow":
            self.handle_allow(query)
        elif path == "/flush":
            with cache_lock:
                cache.clear()
            self.redirect("/")
        else:
            self.send_html(self.render_dashboard())

    def handle_allow(self, query):
        params = dict(p.split("=", 1) for p in query.split("&") if "=" in p)
        dom = params.get("d", "").lower().strip(".")
        if dom and DOMAIN_RE.match(dom) and dom not in allow_set:
            allow_set.add(dom)
            with open(ALLOWLIST_FILE, "a", encoding="utf-8") as f:
                f.write(dom + "\n")
            print(f"[adgate] allowlisted {dom}")
        self.redirect("/")

    def stats_payload(self):
        with stats_lock:
            snap = dict(stats)
        return {
            "uptime_seconds": int(time.time() - snap["started"]),
            "total": snap["total"],
            "blocked": snap["blocked"],
            "cached": snap["cached"],
            "failed": snap["failed"],
            "blocklist_size": len(block_set),
            "allowlist_size": len(allow_set),
            "top_blocked": top_blocked.most_common(TOP_N),
        }

    def render_dashboard(self):
        s = self.stats_payload()
        rows = "".join(
            f"<tr><td>{d}</td><td class='n'>{c}</td></tr>" for d, c in s["top_blocked"]
        ) or "<tr><td colspan='2'>nothing blocked yet</td></tr>"
        return f"""<!doctype html><html><head><meta charset="utf-8">
<title>AdGate</title><meta name="viewport" content="width=device-width,initial-scale=1">
<style>
body{{font-family:monospace;margin:2rem;max-width:640px;background:#111;color:#ddd}}
h1{{color:#6f6}} .cards{{display:flex;gap:1rem;flex-wrap:wrap}}
.card{{background:#1c1c1c;padding:1rem;border-radius:6px;flex:1;min-width:120px;text-align:center}}
.card b{{display:block;font-size:1.6rem;color:#6f6}} table{{width:100%;border-collapse:collapse;margin-top:1rem}}
td{{padding:4px 8px;border-bottom:1px solid #333}} .n{{text-align:right;color:#6f6}}
form,input,button{{font-family:inherit}} input{{background:#222;color:#ddd;border:1px solid #444;padding:4px}}
a{{color:#6f6}} small{{color:#888}}
</style></head><body>
<h1>AdGate</h1>
<div class="cards">
<div class="card"><b>{s['total']}</b>queries</div>
<div class="card"><b>{s['blocked']}</b>blocked</div>
<div class="card"><b>{s['cached']}</b>cached</div>
<div class="card"><b>{s['failed']}</b>failed</div>
</div>
<p><small>uptime {s['uptime_seconds']}s | blocklist {s['blocklist_size']} domains | allowlist {s['allowlist_size']} entries</small></p>
<form action="/allow"><input name="d" placeholder="allow domain e.g. cdn.example.com"><button>Allow</button></form>
<p><a href="/flush">flush cache</a> | <a href="/stats">stats json</a></p>
<h2>Top blocked</h2><table>{rows}</table>
</body></html>"""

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


# ------------------------------ Main ------------------------------

def main():
    global allow_set, block_set
    allow_set = load_allowlist()
    block_set = load_blocklist()
    load_state()
    print(f"[adgate] {len(block_set)} blocked domains, {len(allow_set)} allowlisted")

    threading.Thread(target=stats_saver, daemon=True).start()
    threading.Thread(target=refresh_loop, daemon=True).start()

    web = ThreadingHTTPServer((WEB_HOST, WEB_PORT), WebHandler)
    web.daemon_threads = True
    threading.Thread(target=web.serve_forever, daemon=True).start()
    print(f"[adgate] dashboard on http://{WEB_HOST}:{WEB_PORT}")

    dns = DNSServer((DNS_HOST, DNS_PORT), DNSHandler)
    tcp = DNSTCPServer((DNS_HOST, DNS_PORT), TCPDNSHandler)
    threading.Thread(target=tcp.serve_forever, daemon=True).start()
    print(f"[adgate] DNS listening on {DNS_HOST}:{DNS_PORT} (UDP+TCP, upstream {UPSTREAM_DNS})")
    try:
        dns.serve_forever()
    except KeyboardInterrupt:
        print("[adgate] shutting down")
    finally:
        save_state()


if __name__ == "__main__":
    main()
```

## Install and run

```bash
# 1. create a folder and save the code above as adgate.py
mkdir -p ~/hostit/adgate && cd ~/hostit/adgate
nano adgate.py        # paste, save

# 2. free port 53 if systemd-resolved owns it (Ubuntu/Debian)
sudo mkdir -p /etc/systemd/resolved.conf.d
printf '[Resolve]\nDNSStubListener=no\n' | sudo tee /etc/systemd/resolved.conf.d/no-stub.conf
sudo systemctl restart systemd-resolved

# 3. open both DNS ports in the firewall (TCP is the fallback path)
sudo ufw allow 53/udp
sudo ufw allow 53/tcp

# 4. run it (port 53 needs root)
sudo python3 adgate.py
```

Optional: run it as a service that survives reboots:

```bash
sudo tee /etc/systemd/system/adgate.service > /dev/null <<'EOF'
[Unit]
Description=AdGate DNS ad blocker
After=network.target

[Service]
WorkingDirectory=/home/YOURUSER/hostit/adgate
ExecStart=/usr/bin/python3 adgate.py
Restart=always

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable --now adgate
```

On WSL2: it works for the WSL host itself, but LAN devices cannot reach it because of WSL's NAT. Run it on bare Linux for network-wide effect.

## Usage

1. In your router's DHCP/LAN settings, set the DNS server to the Host-it box's LAN IP (for example `192.168.1.10`). Devices pick it up on their next DHCP renewal; reconnect a device to force it.
2. Test from any machine:

```bash
dig @192.168.1.10 doubleclick.net     # -> 0.0.0.0 (blocked)
dig @192.168.1.10 example.com         # -> real answer (forwarded)
dig +tcp @192.168.1.10 example.com    # same over TCP (fallback path)
curl http://192.168.1.10:8053/        # dashboard
curl http://192.168.1.10:8053/stats   # stats as JSON
```

3. Dashboard actions: type a domain and click Allow to whitelist it (appends to `allowlist.txt`, effective immediately), click flush cache to drop all cached answers after rule changes.
4. To stop blocking a device, set its DNS back to automatic or to your router.

## Things to customize

All at the top of `adgate.py`:

- `UPSTREAM_DNS` / `UPSTREAM_DNS2`: resolvers used for non-blocked queries. Use your router, or an encrypted upstream is not supported yet (see Limitations), so plain `1.1.1.1` or `9.9.9.9`.
- `BLOCKLIST_URL`: any hosts-format list. Alternatives: the OISD list (`https://hosts.oisd.nl/`) or a smaller StevenBlack variant (fakenews, gambling editions).
- `BLOCK_TTL`: seconds a blocked answer is cached by clients. Higher = less traffic, slower un-blocking after allowlisting (flush the cache after changes).
- `CACHE_TTL_CAP` and `CACHE_LIMIT`: cache ceiling per entry and total entries. Lower these if RAM is tight; the set alone needs roughly 10-15 MB for 150k domains.
- `BLOCKLIST_MAX_AGE`: refresh interval for the blocklist download (default weekly).
- `WEB_PORT`: dashboard port if 8053 clashes with another module.
- `allowlist.txt`: one domain per line, edited by hand needs a restart; dashboard additions apply immediately.

## Limitations

- Oversized replies now fall back to DNS-over-TCP on the same port, but a firewall that blocks TCP 53 removes that fallback for clients that need it.
- Any device with a hardcoded DNS (manual `8.8.8.8`) or with DNS-over-HTTPS enabled (Firefox, some phones) bypasses AdGate entirely. Router-level DoH forcing is the only complete fix and is out of scope.
- Whole-domain blocking only. A domain serving both ads and content (some CDNs) must be allowlisted, which unblocks everything on it.
- No DNSSEC validation; upstream answers are passed through as-is.
- Cache and in-memory counters reset on restart. Persistent totals and the top-blocked list are saved every `STATS_SAVE_EVERY` seconds, so the last few minutes can be lost.
- Blocking is all-or-nothing per domain for every device; there are no per-device rules.
- On IPv6 networks, devices may learn DNS servers from router advertisements; make sure those also point at the Host-it box.

## Notes

- First run downloads the blocklist, roughly 2-3 MB; the parsed set costs about 10-15 MB of RAM. Comfortable on a 4 GB machine alongside the other modules.
- The state file, blocklist and allowlist live next to the script, so the whole folder is portable and easy to back up with SyncDrop.
- To check which domains a misbehaving device is hitting, watch the dashboard's top-blocked list or query `/stats` from a script; per-device logging is deliberately absent to keep it light.
- If nothing gets blocked after setup, the client device is probably still using its old DNS: run `dig @<host-ip> doubleclick.net` first to confirm AdGate itself works, then renew DHCP on the device.
- Port 53 conflicts are the number one startup failure: the systemd-resolved stub fix in Install and run handles Ubuntu/Debian; on other distros check `sudo ss -ulpn 'sport = :53'` first.