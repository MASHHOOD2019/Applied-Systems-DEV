# Applied Systems

Three production-style Python systems in one repo: a telemetry
ingestion API with a live dashboard, an offline encrypted
credential store, and a browser-based bug tracker for manual QA.
Author: Mashhood Ali

Each system is small, runs locally, and does one job end to end.
There are no demo stubs: the API stores real readings, the vault
really encrypts, and the bug tracker really saves bugs and exports
them.

## Screenshots

![Telemetry dashboard](telemetry-logger/dashboard.png)
![Secure vault CLI](secure-vault/cli.png)
![QA bug tracker](qa-bug-tracker/app.png)

All three screenshots above ship in the repo already, in each
project's own folder. The three below are new captures from a real
run of the code on 11 Dec 2026, opened and read back to check they
show the running systems.

![Telemetry dashboard, live run with 18 readings](../screenshots/Applied-Systems-DEV/telemetry-logger-live.png)
*Live dashboard on 11 Dec 2026: 18 readings stored, latest values
206.16 kPa, 71.59 C, 0.96 mm/s, trend chart drawn from real data.*

![Secure vault CLI, live run](../screenshots/Applied-Systems-DEV/secure-vault-live.png)
*Real terminal session on 11 Dec 2026: init, add, get, list, a wrong
master password refused, delete, and an empty vault at the end. The
generated password printed by `get` is masked with asterisks in this
image; the run really printed a 20-character generated password.*

![QA bug tracker, live run with the 3 seeded bugs](../screenshots/Applied-Systems-DEV/qa-bug-tracker-live.png)
*Live page on 11 Dec 2026, served over local HTTP: 3 seeded bugs,
stats 3 total, 2 open, 1 critical open, 33% fix rate. Clicking Mark
fixed in the same session moved the fix rate to 67%, and Export JSON
downloaded all 3 bugs with the first marked Fixed.*

## What is real, and what is not

Real: the telemetry API stores readings in SQLite and serves a
dashboard that polls it every 3 seconds; the vault encrypts with
Fernet and a PBKDF2-derived key and refuses a wrong master
password; the bug tracker keeps bugs in the browser's localStorage
and exports the whole list as JSON or CSV. The architecture
diagrams in each project's `docs/architecture.svg` match the code.

Not real, or not the whole story: none of the three is a finished
product. The telemetry API has no authentication, so anyone who
can reach the port can post readings. The vault has no sync, no
sharing, and no password recovery: forget the master password and
the vault cannot be opened, by design. The bug tracker lives
entirely in one browser's localStorage, so bugs do not follow you
to another machine or browser, and there is no server backup. The
"production-style" label means the code is written the way these
tools are written in real operations, not that any of them is
deployed in production anywhere.

## The systems

| # | Project | Stack | What it is |
|---|---|---|---|
| 1 | [`telemetry-logger`](telemetry-logger/) | Python, FastAPI, SQLite, JavaScript | Industrial telemetry ingestion API with a live dashboard |
| 2 | [`secure-vault`](secure-vault/) | Python, cryptography | Offline encrypted credential store (PBKDF2 + Fernet) |
| 3 | [`qa-bug-tracker`](qa-bug-tracker/) | HTML, CSS, JavaScript | Bug tracking tool for manual QA with report export |

## 1. Telemetry Logger

Devices POST sensor readings to a REST API, readings are stored in
SQLite, and a dashboard shows live stats, per-sensor trends, and
recent readings.

![Telemetry dashboard](telemetry-logger/dashboard.png)

![Architecture](telemetry-logger/docs/architecture.svg)

```text
Sensors / simulator ──POST──▶ FastAPI API ──▶ SQLite (telemetry.db)
                                              │
Dashboard ◀── GET /api/stats, readings ───────┘
```

### What it does

- **REST ingestion API**: POST readings with validation (sensor
  id, value, unit, timestamp). A non-numeric value is rejected
  with HTTP 422 by Pydantic validation.
- **Live dashboard**: served by the API itself; stats cards, a
  per-sensor trend chart, and a recent-readings table, refreshing
  every 3 seconds.
- **Per-sensor history**: indexed queries power the trend chart.
- **Statistics endpoint**: totals, per-sensor min / max / average,
  and latest value per sensor, aggregated in SQL.
- **Sensor simulator**: generates temperature, pressure, and
  vibration traffic for demos. Temperature reads 62.0-78.0 C,
  pressure 180.0-220.0 kPa, vibration 0.8-3.4 mm/s, one reading
  every 2 seconds from a randomly chosen sensor.
- **Auto-generated API docs**: FastAPI's built-in Swagger UI.

### How it works

`app/main.py` defines the routes and serves the dashboard page
from `static/index.html`. `app/database.py` is plain SQLite with
one table, `readings`, and one index on `(sensor_id,
recorded_at)`; there is no ORM. `app/models.py` is a single
Pydantic model: `sensor_id` (1-64 characters), `value` (a number),
`unit` (1-16 characters), and an optional `recorded_at` that
defaults to the current UTC time. The stats endpoint runs three
SQL queries: a count, a per-sensor group with min / max / average,
and the latest reading per sensor. The dashboard (`static/app.js`)
is vanilla JavaScript: it polls `/api/stats` and
`/api/readings?limit=30`, draws the selected sensor's history on a
canvas line chart, and repeats every 3 seconds. The database file
`telemetry.db` is created next to the app, so the whole system
stays local and portable.

### API

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/readings` | Store one reading (returns 201, `{"id": 1, "status": "stored"}`) |
| GET | `/api/readings?limit=100` | Recent readings, newest first (`limit` must be 1-1000) |
| GET | `/api/sensors/{id}/history?limit=50` | History for one sensor (chart data) |
| GET | `/api/stats` | Totals, per-sensor min/max/avg, latest values |

Example:

```bash
curl -X POST http://127.0.0.1:8000/api/readings \
  -H "Content-Type: application/json" \
  -d '{"sensor_id": "temp-01", "value": 71.5, "unit": "C"}'
# → {"id": 1, "status": "stored"}
```

### Run it

```bash
cd telemetry-logger
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Open http://127.0.0.1:8000 for the dashboard. API docs (Swagger
UI): http://127.0.0.1:8000/docs

Generate demo traffic in a second terminal:

```bash
python simulator.py
```

This simulates temperature, pressure, and vibration sensors
posting every 2 seconds. Watch the dashboard update live. The
simulator posts to port 8000, so the API must be running on 8000
for it to work. The steps above were run on 11 Dec 2026 with the
API on port 8001, because port 8000 was already in use on that
machine: 3 readings posted by hand, a non-numeric value rejected
with HTTP 422, then 15 more readings in the simulator's own ranges,
for 18 in total. POST returned 201 with `{"id": 1, "status":
"stored"}`, `/api/stats` returned the totals and per-sensor
min/max/average, and the dashboard and Swagger UI both returned
HTTP 200.

### Honest limitations

- No authentication on the ingestion endpoints; anyone on the
  network who can reach the port can post readings.
- No alert thresholds (for example, notify when temperature goes
  over 80 C) and no CSV export yet.
- History is per sensor with a limit; there are no multi-day
  charts.

## 2. Secure Vault

An encrypted credential store that runs entirely on your own
machine. No cloud account, no server, nothing leaves the device.

![Secure vault CLI](secure-vault/cli.png)

![Architecture](secure-vault/docs/architecture.svg)

```text
Master password ──PBKDF2──▶ Key ──Fernet──▶ Encrypted vault file
     (never stored)              (~/.secure-vault.json)
```

### What it does

- **Real encryption**: Fernet (AES-128-CBC + HMAC) via the
  `cryptography` package. No home-grown ciphers.
- **Strong key derivation**: PBKDF2-HMAC-SHA256, 600,000
  iterations, random 16-byte salt per vault.
- **Master password never stored**: the encrypted data itself is
  the check; a wrong password simply fails decryption.
- **Secure CLI habits**: passwords read with `getpass` (never in
  shell history or process arguments), auto-generated passwords
  from the `secrets` module.
- **Owner-only file permissions**: vault file created with `0600`.
- **Full entry lifecycle**: create, add, read, list, delete.

### How it works

`crypto_utils.py` holds the encryption layer. `create_vault`
refuses to overwrite an existing vault, generates a random
16-byte salt, derives a key from the master password with
PBKDF2-HMAC-SHA256 (600,000 iterations), and writes an encrypted
empty JSON object to `~/.secure-vault.json` with mode `0600`.
`load_vault` re-derives the key from the password and the stored
salt; a wrong password fails Fernet decryption (`InvalidToken`),
which is how the vault knows the password is wrong without
storing a hash to attack offline. `save_vault` re-encrypts the
whole entry dictionary each time it changes. `vault.py` is the
CLI: `init` asks for the master password twice, `add` prompts for
username, password (blank means a strong 20-character password is
generated from letters, digits and `!@#$%^&*`), and optional
notes, `get` prints one entry, `list` prints entry names only
(never secrets), and `delete` removes one entry.

### Commands

| Command | What it does |
|---|---|
| `python vault.py init` | Create vault, set master password |
| `python vault.py add github` | Store an entry (prompts for details) |
| `python vault.py get github` | Show one entry |
| `python vault.py list` | List entry names (never secrets) |
| `python vault.py delete github` | Remove an entry |

```bash
cd secure-vault
pip install -r requirements.txt
python vault.py init
python vault.py add github
python vault.py get github
python vault.py list
python vault.py delete github
```

Leave the password blank when adding an entry and a strong
20-character password is generated for you. The commands above
were run on 11 Dec 2026: init, add with a blank password, get,
list, a wrong master password refused with "Wrong master
password.", delete, and a final empty list. The vault file was
created with mode 0600.

### Honest limitations

- **Single machine, single user**: no sync, no sharing, no
  recovery.
- **Master password is unrecoverable**: forget it and the vault
  cannot be opened, by design.
- **Memory safety**: decrypted entries exist in process memory
  while the command runs, as with any local tool.
- There is no way to change the master password yet, and no
  entry search or categories.

## 3. QA Bug Tracker

A bug-tracking tool for manual QA work: report defects with
severity and steps to reproduce, triage by filter and search,
track fix rate, and export the report as JSON or CSV for a client
or team. No server, no install, no framework. Just open the page.

![QA bug tracker](qa-bug-tracker/app.png)

![Architecture](qa-bug-tracker/docs/architecture.svg)

```text
Tester ──▶ Browser UI ──▶ localStorage ──▶ JSON / CSV export
              (single page)      (on device)     (deliverable)
```

### What it does

- **Full bug lifecycle**: report, open, fixed, reopen, plus
  delete.
- **Real QA fields**: severity, module, steps to reproduce,
  expected vs. actual result.
- **Triage tools**: live search, severity filter, status filter.
- **Live stats**: total bugs, open count, critical-open count,
  fix rate percentage.
- **Exportable reports**: one-click JSON and CSV export, the
  format a QA tester actually hands to a developer or client.
- **Persistent**: bugs survive refreshes via `localStorage`.
- **Seeded examples**: three realistic sample bugs on first run
  so the workflow is visible immediately (login button
  unresponsive on mobile, cart total ignoring a discount code,
  footer overlapping content on tablet).

### How it works

One page, three files, no build step. `index.html` holds the
report form, the filters, and the export buttons. `app.js` holds
all the logic: bugs are kept as an array in `localStorage` under
the key `qa-bugs`, with three seeded bugs written on first run.
Each bug has an id, title, module, severity (Critical, Major,
Minor, Trivial), status (Open or Fixed), steps to reproduce, and
a creation timestamp. `render()` recomputes the four stat cards
and the visible list on every change: search matches title and
module, and the two dropdowns narrow by severity and status. The
fix rate is the share of bugs marked Fixed, rounded to a whole
percent. Export builds the file in the browser and downloads it:
`bug-report.json` is the full bug list, and `bug-report.csv` has
the columns id, title, module, severity, status, created. Titles
in the list are HTML-escaped before they are drawn, so a bug
title cannot inject markup into the page.

### Severity guide

| Severity | Meaning | Example |
|---|---|---|
| Critical | Blocks core use | Login button does nothing |
| Major | Feature broken, workaround exists | Discount code ignored |
| Minor | Visual / non-blocking | Footer overlaps content |
| Trivial | Cosmetic polish | Typo in a label |

### Run it

Just open `index.html` in a browser. No server, no install, no
build step. Works offline. The live capture above was served over
local HTTP on 11 Dec 2026 and rendered the 3 seeded bugs with the
stats shown.

## Repository structure

```text
.
├── telemetry-logger/   # FastAPI + SQLite + dashboard
├── secure-vault/       # Encrypted CLI credential store
├── qa-bug-tracker/     # Browser-based QA tool (no install)
└── LICENSE             # MIT
```

## Requirements

- Telemetry logger: Python 3.12 (per its README), FastAPI,
  Uvicorn, httpx, from `telemetry-logger/requirements.txt`
- Secure vault: Python 3, `cryptography>=42.0`, from
  `secure-vault/requirements.txt`
- QA bug tracker: any modern browser, nothing to install

## License

MIT - see the repository root `LICENSE`.
