# JobDeck

> A scheduled command runner with a web dashboard for your Host-it server. Cron for people who don't edit crontabs: interval and daily jobs, run history, per-run logs and timeouts, managed from any device on the LAN.

## The Problem It Solves

A self-hosted automation box eventually means running commands on a schedule: backups, prune scripts, fetch rounds, cleanup. On a headless old PC, raw crontab is opaque. Nothing shows you what ran, when, whether it failed, or what it printed; editing entries means SSH and `crontab -e`, and a typo silently kills the schedule. The existing Host-it modules each do one job on their own internal timer (PageKeeper fetches, Uptime-Board checks), but nothing gives you a general place to schedule your own commands. JobDeck is that place: add a shell command, give it an interval or a daily time, and manage it from a dashboard with history, logs and timeouts. It reads the same jobs file other tools could, and exposes a JSON API so other Host-it modules can see job state.

## Features

- Interval schedules (`every 300s`) and daily schedules (`daily at 03:00`)
- Add, run now, enable/disable and delete jobs from the web UI, no file editing
- Run history per job: timestamp, exit code, duration, last 20 runs kept
- Per-run log files on disk (stdout + stderr), auto-pruned per job
- Overlapping-run guard: a job never runs twice at the same time
- Timeouts kill runaway commands (default 1 hour, per-job override)
- Live dashboard: next run time per job, last result, currently-running marker
- JSON API at `/api/jobs` so other Host-it modules can read job state
- Jobs persist in a single JSON file; pure Python standard library, single file

## Tech Stack

- Python 3.8+ (standard library only: `http.server`, `subprocess`, `threading`, `json`, `datetime`)
- Shell commands executed via `subprocess.run` with captured output
- JSON for job and history storage, plain text logs on disk

## Requirements

```bash
python3 --version        # needs 3.8 or newer
```

No other dependencies. Linux or WSL, as for the rest of Host-it. Only port 5070 needs to be free.

## Code

Save as `jobdeck.py`:

```python
#!/usr/bin/env python3
"""
JobDeck - scheduled command runner with a web dashboard for Host-it.

Runs shell commands on interval or daily schedules, keeps run history
and per-run logs, and serves a LAN dashboard to manage everything.
Pure Python 3 standard library, single file.
"""

import html
import json
import os
import re
import subprocess
import threading
import time
from datetime import datetime, timedelta
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import parse_qs, quote

# ---------------------- Things to customize ----------------------
PORT            = 5070     # dashboard port
TICK_SECONDS    = 20       # scheduler wake-up resolution
DEFAULT_TIMEOUT = 3600     # seconds before a run is killed
HISTORY_KEEP    = 20       # run records and log files kept per job
LOG_TAIL_CHARS  = 100000   # max characters of output stored per run log
# -----------------------------------------------------------------

HOME      = os.path.expanduser("~/.jobdeck")
JOBS_FILE = os.path.join(HOME, "jobs.json")
RUNS_DIR  = os.path.join(HOME, "runs")

_lock = threading.Lock()
_jobs = []          # job dicts (see load())
_running = set()    # names currently executing
_wake = threading.Event()


def safe_name(name):
    s = re.sub(r"[^a-zA-Z0-9._-]+", "_", name.strip())
    return s[:60] or "job"


def pretty_schedule(sched):
    kind, _, arg = sched.partition(":")
    if kind == "daily":
        return "daily at " + arg
    try:
        secs = int(arg)
    except ValueError:
        return sched
    if secs % 86400 == 0:
        return "every %d days" % (secs // 86400)
    if secs % 3600 == 0:
        return "every %dh" % (secs // 3600)
    if secs % 60 == 0:
        return "every %dm" % (secs // 60)
    return "every %ds" % secs


def compute_next(job):
    """Next epoch time a job should run, from its schedule string."""
    kind, _, arg = job.get("schedule", "interval:3600").partition(":")
    if kind == "daily":
        try:
            h, m = (int(x) for x in arg.split(":"))
        except ValueError:
            h, m = 3, 0
        cand = datetime.now().replace(hour=h, minute=m, second=0, microsecond=0)
        if cand <= datetime.now():
            cand += timedelta(days=1)
        return cand.timestamp()
    try:
        return time.time() + max(30, int(arg))
    except ValueError:
        return time.time() + 3600


def find(name):
    for j in _jobs:
        if j["name"] == name:
            return j
    return None


def save():
    tmp = JOBS_FILE + ".tmp"
    with open(tmp, "w") as f:
        json.dump(_jobs, f, indent=1)
    os.replace(tmp, JOBS_FILE)


def load():
    global _jobs
    if os.path.exists(JOBS_FILE):
        try:
            with open(JOBS_FILE) as f:
                data = json.load(f)
            if isinstance(data, list):
                for j in data:
                    j.setdefault("timeout", DEFAULT_TIMEOUT)
                    j.setdefault("enabled", True)
                    j.setdefault("last", {})
                    j.setdefault("history", [])
                    j.setdefault("next", 0)
                    if not j["next"] and j["schedule"].startswith("daily"):
                        j["next"] = compute_next(j)   # don't fire daily jobs on boot
                _jobs = data
                return
        except (OSError, ValueError):
            pass
    _jobs = [{
        "name": "example-job",
        "cmd": "echo JobDeck is alive",
        "schedule": "interval:3600",
        "timeout": DEFAULT_TIMEOUT,
        "enabled": True,
        "last": {},
        "history": [],
        "next": 0,
    }]
    save()


def run_job(job):
    """Execute one job in a worker thread, record the result, write the log."""
    name = job["name"]
    stamp = datetime.now().strftime("%Y%m%d-%H%M%S")
    ts = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    with _lock:
        _running.add(name)
    start = time.monotonic()
    out, ok, code, err = "", True, 0, ""
    try:
        proc = subprocess.run(job["cmd"], shell=True, capture_output=True,
                              text=True, timeout=job.get("timeout", DEFAULT_TIMEOUT))
        code = proc.returncode
        out = (proc.stdout or "") + (proc.stderr or "")
        ok = code == 0
    except subprocess.TimeoutExpired:
        ok, code = False, -1
        err = "timed out after %ss" % job.get("timeout", DEFAULT_TIMEOUT)
        out = err
    except Exception as exc:
        ok, code = False, -1
        err = str(exc)[:200]
        out = err
    ms = int((time.monotonic() - start) * 1000)

    log_dir = os.path.join(RUNS_DIR, safe_name(name))
    try:
        os.makedirs(log_dir, exist_ok=True)
        with open(os.path.join(log_dir, stamp + ".log"), "w",
                  encoding="utf-8", errors="replace") as f:
            f.write("$ %s\n\n%s" % (job["cmd"], out[-LOG_TAIL_CHARS:] or err or "(no output)"))
        for old in sorted(os.listdir(log_dir))[:-HISTORY_KEEP]:
            try:
                os.remove(os.path.join(log_dir, old))
            except OSError:
                pass
    except OSError:
        pass

    rec = {"ts": ts, "ok": ok, "code": code, "ms": ms}
    with _lock:
        job["last"] = rec
        job["history"].append(rec)
        del job["history"][:-HISTORY_KEEP]
        save()
        _running.discard(name)
    print("[jobdeck] %s: %s (%d ms)" % (name, "ok" if ok else "FAILED code %s" % code, ms))


def scheduler():
    while True:
        now = time.time()
        with _lock:
            for j in _jobs:
                if not j.get("enabled") or j.get("next", 0) > now:
                    continue
                if j["name"] in _running:
                    continue                      # skip this tick, never overlap
                j["next"] = compute_next(j)
                threading.Thread(target=run_job, args=(j,), daemon=True).start()
        _wake.wait(TICK_SECONDS)
        _wake.clear()


# --------------------------- Dashboard ---------------------------

STYLE = """body{font-family:system-ui,sans-serif;background:#111;color:#eee;max-width:820px;margin:40px auto;padding:0 16px}
h1{font-size:1.4rem}.sub{color:#9aa}table{width:100%;border-collapse:collapse}
td,th{padding:7px 8px;border-bottom:1px solid #333;text-align:left;vertical-align:top;font-size:.9rem}
.cmd{font-family:monospace;color:#9cf;word-break:break-all}.fail{color:#e74c3c}.ok{color:#2ecc71}
a{color:#6cf;text-decoration:none;margin-right:6px}.del{color:#e74c3c}
input,select,button{background:#1c1c1c;color:#eee;border:1px solid #444;border-radius:6px;padding:6px 8px;margin:3px 4px 3px 0}
button{background:#2d6cdf;border:0;cursor:pointer}"""


def render_rows():
    rows = []
    for j in _jobs:
        last = j.get("last") or {}
        if last:
            cls = "ok" if last.get("ok") else "fail"
            state = "ok" if last.get("ok") else "FAIL (%s)" % last.get("code", "?")
            last_s = "<span class='%s'>%s</span> %s, %d ms" % (
                cls, state, html.escape(str(last.get("ts", "?"))), last.get("ms", 0))
        else:
            last_s = "never"
        if not j.get("enabled"):
            nxt = "disabled"
        elif j["name"] in _running:
            nxt = "running now"
        else:
            nxt = datetime.fromtimestamp(j.get("next", time.time())).strftime("%d %b %H:%M")
        n = quote(j["name"])
        rows.append(
            "<tr><td><b>%s</b></td><td class='cmd'>%s</td><td>%s</td><td>%s</td><td>%s</td>"
            "<td><a href='/run?name=%s'>run</a><a href='/toggle?name=%s'>%s</a>"
            "<a class='del' href='/del?name=%s'>del</a></td></tr>"
            % (html.escape(j["name"]), html.escape(j["cmd"][:90]),
               html.escape(pretty_schedule(j["schedule"])), last_s, nxt,
               n, n, "disable" if j.get("enabled") else "enable", n))
    return "".join(rows) or "<tr><td colspan='6'>no jobs yet</td></tr>"


def render_page():
    active = sum(1 for j in _jobs if j.get("enabled"))
    return """<!DOCTYPE html><html><head><meta charset="utf-8">
<meta http-equiv="refresh" content="30"><title>JobDeck</title>
<style>%s</style></head><body>
<h1>JobDeck</h1>
<p class="sub">%d jobs, %d enabled, %d running</p>
<table><tr><th>job</th><th>command</th><th>schedule</th><th>last run</th><th>next run</th><th></th></tr>
%s</table>
<form method="post" action="/add">
<p><b>Add job</b></p>
<input name="name" placeholder="name" required>
<input name="cmd" placeholder="command to run" size="44" required>
<select name="kind"><option value="interval">every N sec</option><option value="daily">daily</option></select>
<input name="ival" placeholder="3600" size="6">
<input name="dtime" placeholder="03:00" size="6">
<button>Add</button>
</form>
</body></html>""" % (STYLE, len(_jobs), active, len(_running), render_rows())


class Handler(BaseHTTPRequestHandler):
    def log_message(self, fmt, *args):
        pass

    def redirect(self):
        self.send_response(302)
        self.send_header("Location", "/")
        self.end_headers()

    def do_GET(self):
        path, _, qs = self.path.partition("?")
        name = parse_qs(qs).get("name", [""])[0]
        if path == "/api/jobs":
            return self.send_json()
        with _lock:
            job = find(name)
            if job and path == "/run":
                threading.Thread(target=run_job, args=(job,), daemon=True).start()
            elif job and path == "/toggle":
                job["enabled"] = not job.get("enabled", True)
                save()
            elif job and path == "/del" and name not in _running:
                _jobs.remove(job)
                save()
        self.redirect()

    def do_POST(self):
        if self.path != "/add":
            return self.redirect()
        length = int(self.headers.get("Content-Length", 0) or 0)
        p = parse_qs(self.rfile.read(length).decode("utf-8", "replace"))
        name = (p.get("name", [""])[0] or "").strip()
        cmd = (p.get("cmd", [""])[0] or "").strip()
        kind = p.get("kind", ["interval"])[0]
        if kind == "daily":
            t = (p.get("dtime", [""])[0] or "").strip()
            sched = "daily:%s" % (t if re.match(r"^\d{1,2}:\d{2}$", t) else "03:00")
        else:
            try:
                sched = "interval:%d" % max(30, int(p.get("ival", ["3600"])[0]))
            except ValueError:
                sched = "interval:3600"
        if name and cmd:
            with _lock:
                if find(name) is None:
                    _jobs.append({"name": name, "cmd": cmd, "schedule": sched,
                                  "timeout": DEFAULT_TIMEOUT, "enabled": True,
                                  "last": {}, "history": [], "next": 0})
                    save()
        self.redirect()

    def send_json(self):
        with _lock:
            payload = [{"name": j["name"], "cmd": j["cmd"], "schedule": j["schedule"],
                        "enabled": j.get("enabled", True),
                        "running": j["name"] in _running,
                        "last": j.get("last", {}), "next_run": j.get("next", 0),
                        "history": j.get("history", [])[-5:]} for j in _jobs]
        raw = json.dumps(payload).encode()
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(raw)))
        self.end_headers()
        self.wfile.write(raw)


# ------------------------------ Main ------------------------------

def main():
    os.makedirs(RUNS_DIR, exist_ok=True)
    load()
    threading.Thread(target=scheduler, daemon=True).start()
    web = ThreadingHTTPServer(("0.0.0.0", PORT), Handler)
    web.daemon_threads = True
    print("[jobdeck] %d jobs loaded, dashboard on http://0.0.0.0:%d" % (len(_jobs), PORT))
    try:
        web.serve_forever()
    except KeyboardInterrupt:
        print("[jobdeck] shutting down")


if __name__ == "__main__":
    main()
```

## Install and run

```bash
# 1. create a folder and save the code above as jobdeck.py
mkdir -p ~/hostit/jobdeck && cd ~/hostit/jobdeck
nano jobdeck.py        # paste, save

# 2. run it
python3 jobdeck.py

# 3. open the dashboard from any device on the LAN
#    http://<host-ip>:5070
```

Optional: run it as a service that survives reboots:

```bash
sudo tee /etc/systemd/system/jobdeck.service > /dev/null <<'EOF'
[Unit]
Description=JobDeck scheduled command runner
After=network.target

[Service]
WorkingDirectory=/home/YOURUSER/hostit/jobdeck
ExecStart=/usr/bin/python3 jobdeck.py
Restart=always

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable --now jobdeck
```

No root needed unless your commands themselves need it.

## Usage

1. Open `http://<host-ip>:5070`. A harmless `example-job` shows how the table reads.
2. Add a job: name it, type the command, pick `every N sec` (e.g. `3600`) or `daily` with a `HH:MM` time.
3. Actions per job: `run` fires it immediately without touching the schedule, `toggle` pauses or resumes it, `del` removes it (blocked while it is running).
4. The `last run` column shows ok or the exit code and duration; click nothing, read it. Full output of every run lives in `~/.jobdeck/runs/<job>/<timestamp>.log`.
5. Other modules read state from `GET /api/jobs` (JSON, includes last result, next run and recent history).

Example jobs worth adding on a Host-it box:

```bash
# nightly prune of PageKeeper-style folders
find ~/hostit/tmp -type f -mtime +7 -delete        # daily at 03:30

# hourly ping of the router into a log
ping -c 4 192.168.1.1 >> ~/hostit/netlog.txt       # every 3600 s

# refresh the AdGate blocklist out-of-band
curl -s -o ~/hostit/adgate/blocklist.hosts https://hosts.oisd.nl/   # weekly: 604800
```

## Things to customize

All at the top of `jobdeck.py`:

- `PORT`: dashboard port if 5070 clashes (Uptime-Board is 5060).
- `DEFAULT_TIMEOUT`: kill threshold per run; per-job overrides are not in the UI yet, edit `timeout` in `jobs.json`.
- `TICK_SECONDS`: schedule resolution; lower it if you need sub-20s precision (costs a tiny bit of CPU).
- `HISTORY_KEEP`: run records and log files kept per job; lower it if disk is tight.
- `LOG_TAIL_CHARS`: how much output is stored per run log.
- `~/.jobdeck/jobs.json`: the job list. Editable by hand (same shape the UI writes); changes are picked up only on restart.

## Limitations

- Shell commands only. No dependency chains, no retries on failure, no failure hooks yet.
- Schedule resolution is `TICK_SECONDS` (20 s); a job can start up to one tick late.
- Timeout kills the shell, but child processes the shell spawned may survive on Linux.
- Interval schedules drift slightly: the next run is computed when the previous one is queued, not when it finishes. A long-running job effectively runs at (duration + interval) spacing.
- Jobs and history live in one JSON file rewritten on every change; fine for dozens of jobs, not thousands.
- Commands run as the user running JobDeck. There is no per-job user separation; anything requiring root needs JobDeck itself run with sudo.
- The dashboard uses form GETs for run/toggle/del, so a browser prefetch could in theory trigger an action; local LAN tool, same trade-off as Uptime-Board.

## Notes

- First run creates `~/.jobdeck/` with `jobs.json` and an empty `runs/` folder plus one example job; the whole folder is portable and easy to back up with SyncDrop.
- Interval jobs fire once immediately on a fresh boot (handy as a smoke test); daily jobs wait for their scheduled time, never firing on boot.
- A job that fails keeps its schedule; check the dashboard's FAIL marker and the run log in `~/.jobdeck/runs/`.
- Uptime-Board and JobDeck pair well: Uptime-Board watches long-running services, JobDeck runs the periodic chores. Point an Uptime-Board check at JobDeck's dashboard URL to know the scheduler itself is alive.
- If a job seems to never run, confirm it is enabled and that its next run time in the dashboard is in the past; a paused (disabled) job shows `disabled` in the next-run column.
