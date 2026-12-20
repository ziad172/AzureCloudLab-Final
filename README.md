# Campus Lab Equipment & Calibration Hub

CSE363 Cloud Computing project. A small web application that lets a university keep track of its
laboratory equipment: where each item is, whether it is calibrated, its calibration/repair history,
and the calibration certificate files. Deployed as two Docker containers on an AWS EC2 instance in a
custom VPC, with Postgres data on a separate EBS volume and certificates in a private, versioned S3 bucket.
**Bonus:** an MCP server and an in-app AI agent, served over HTTPS (see [Bonus: AI agent and MCP server](#bonus-ai-agent-and-mcp-server)).

**Users and workflows**

| User | Workflow |
|---|---|
| Students / lab users (public) | Search equipment by asset code, lab room or status; open an item to see its status and calibration history; download its certificate through a short-lived presigned link. |
| Lab staff (staff token) | Add/edit equipment, change status, record calibrations and repairs, upload a certificate PDF/PNG/JPG (new uploads to the same log create a new S3 version). |

## Architecture

![Architecture](docs/architecture.svg)

- **VPC** `10.0.0.0/16` in `us-east-1`. **Public subnet** `10.0.1.0/24` routes `0.0.0.0/0` to the Internet
  Gateway and hosts the EC2 instance. **Private subnet** `10.0.2.0/24` has only the local route (no IGW,
  no NAT); it is reserved for internal-tier resources.
- **Security group**: inbound `443/tcp` from anywhere, `22/tcp` from the admin IP only. No rule for `80`, `5432`,
  `8000` or `8001` (port 80 was open until the bonus moved the site to HTTPS).
- **EC2** `t3.small`, Amazon Linux 2023, `LabInstanceProfile` (LabRole). IMDSv2 required, hop limit 2.
- **Docker Compose**: `proxy` (Caddy, the only published port: `443`, Let's Encrypt certificate), `app`
  (FastAPI, our Dockerfile), `mcp` (MCP server, same image) and `db` (Postgres 16). Only the proxy is
  published; the others are reachable only on the `labnet` Compose network.
- **EBS** 10 GiB gp3 data volume, XFS, mounted at `/data` (fstab by UUID); Postgres files in `/data/pgdata`.
- **S3** bucket for certificates: Block Public Access on, versioning on, SSE-S3 encryption. The app uses the
  instance role (no access keys) and hands out presigned URLs that expire after 300 s.

## Repository layout

| Path | Contents |
|---|---|
| `app/` | FastAPI application (API, HTML pages, S3 storage, seed data, bearer-token auth, AI agent) |
| `mcpserver/` | MCP server (bonus): 5 tools that call the app API |
| `Caddyfile` | Reverse proxy and automatic HTTPS (bonus) |
| `Dockerfile`, `.dockerignore`, `compose.yaml`, `.env.example` | Container build and stack |
| `scripts/` | AWS CLI automation, numbered in run order (see below) |
| `docs/` | Architecture diagrams, IAM matrix, cost estimate, design decisions, test results, report, submission checklist |
| `evidence/` | Command outputs captured during deployment and testing (no secrets) |

## Prerequisites

- An AWS Academy Learner Lab session (region `us-east-1`).
- On your machine: Bash (Linux/macOS, or Git Bash on Windows), OpenSSH, `curl`, AWS CLI v1 or v2.
  On Windows without the AWS CLI: `python -m venv .venv && .venv/Scripts/pip install awscli`, then
  `export AWS_CLI="$PWD/.venv/Scripts/aws"`.
- Docker Desktop only if you want to run locally (the EC2 deployment does not need it).

## Credentials

Learner Lab gives temporary keys (valid for the session, about 4 hours). In the lab page open
**AWS Details → AWS CLI: Show** and paste the block into `~/.aws/credentials` yourself. Check with
`aws sts get-caller-identity`. Never commit these keys, never put them in `.env`, and never paste them in
chat or screenshots. On EC2 nothing is needed: the instance profile supplies credentials to the app.

## Run locally

```bash
cp .env.example .env            # then replace every change-me value
docker compose up -d --build
docker compose exec app python -m app.seed
# open https://localhost/  (set TLS_ISSUER=internal in .env: Caddy then uses its own local certificate,
#   so the browser shows a warning once; API docs at /docs). S3 shows "degraded" locally (no instance role).
```

Without Docker (development only, SQLite, no S3):

```bash
python -m venv .venv && .venv/Scripts/pip install -r requirements.txt   # bin/ on Linux/macOS
DATABASE_URL=sqlite:///./local.db STAFF_TOKEN=dev-token .venv/Scripts/python -m app.seed
DATABASE_URL=sqlite:///./local.db STAFF_TOKEN=dev-token .venv/Scripts/python -m uvicorn app.main:app --port 8000
```

## Deploy to AWS

Run from the repository root. Each script is idempotent and records the IDs it creates in `state.env`
(git-ignored), which the later scripts read.

| Step | Command | What it does |
|---|---|---|
| 1 | `bash scripts/01-network.sh` | VPC, public + private subnets, IGW, route tables, security group (SSH from your current IP) |
| 2 | `bash scripts/02-s3.sh` | Private, versioned, encrypted certificate bucket |
| 3 | `bash scripts/03-ec2.sh` | Key pair (`~/.ssh/campus-lab-hub-key.pem`), EC2 with LabInstanceProfile; `bootstrap.sh` installs Docker + Compose |
| 4 | `bash scripts/04-ebs.sh` | 10 GiB gp3 volume, attach, format XFS (only if empty), mount at `/data`, add to fstab |
| 5 | `bash scripts/05-deploy.sh` | Copy source, generate `.env` **on the instance**, `docker compose up -d --build`, seed, health check |
| 6 | `bash scripts/06-checks.sh` | Read-only status report: EC2, EBS, S3, CloudWatch, Docker (saved to `evidence/`) |
| 7 | `bash scripts/07-snapshot-restore.sh` | Snapshot `/data`, restore to a new volume, verify a marker file, delete the temporary volume |
| 8 | `bash scripts/08-tests.sh` | Automated tests T1–T4, T6 (network + IAM), T8 (saved to `evidence/`) |
| 9 | `bash scripts/09-stop-start-test.sh` | Stop/start the instance and prove the data survives (stops it for ~2 min) |
| 10 | `bash scripts/10-https.sh` | Bonus: Elastic IP + `<ip>.sslip.io` hostname; security group 443 in, 80 out. Then re-run step 5 |
| 11 | `bash scripts/11-tokens.sh` | Bonus: per-user bearer tokens created on the instance (only hashes in `.env`) |
| 12 | `bash scripts/12-bonus-tests.sh` | Bonus: 401/403, network exposure, TLS, tool scoping, validation, audit-log tests |
| 98 | `bash scripts/98-cleanup-test.sh` | Tests the cleanup script on a separate throwaway stack (real stack untouched) |
| 99 | `CONFIRM=yes bash scripts/99-cleanup.sh` | Delete everything above, in dependency order |

The app is then at `https://<PUBLIC_HOST>/` (`PUBLIC_HOST` is in `state.env`, e.g. `35-153-86-60.sslip.io`).
Before step 10 it was `http://<PUBLIC_IP>/`.

**Staff token.** It is generated on the instance and never leaves it. To use the Staff page:
`ssh -i ~/.ssh/campus-lab-hub-key.pem ec2-user@<PUBLIC_IP> "grep STAFF_TOKEN /opt/campus-lab-hub/.env"`

**After a lab session restarts** the instance is stopped. Start it
(`aws ec2 start-instances --instance-ids <INSTANCE_ID>`). With the Elastic IP from step 10 the address and
the HTTPS hostname stay the same; `/data` is remounted from fstab and all containers restart
(`restart: unless-stopped`). (Without an Elastic IP the IP changes: re-run `03-ec2.sh` and `05-deploy.sh`.)
If your own IP changed, update the SSH rule (re-create it with the new `/32`).

## Testing

The test plan and results (T1–T8) are in [docs/test-results.md](docs/test-results.md); the raw outputs are
in `evidence/`. Quick checks:

```bash
curl https://<PUBLIC_HOST>/health                    # {"status":"ok","db":"ok","s3":"ok"}
bash scripts/06-checks.sh                             # full status report
```

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `Unable to locate credentials` / `ExpiredToken` | Learner Lab keys expired. Copy fresh ones from AWS Details into `~/.aws/credentials`. |
| `/health` says `"s3":"degraded"` | `S3_BUCKET` missing in `/opt/campus-lab-hub/.env`, or the container cannot reach instance metadata: the instance needs `HttpPutResponseHopLimit=2` (set by `03-ec2.sh`). |
| SSH times out | Your public IP changed; the security group only allows the IP recorded as `ADMIN_CIDR`. |
| App container `unhealthy` / restarting | `docker compose logs app`; usually the database is not ready or `.env` is wrong. `docker compose up -d` after fixing. |
| `db` will not start after a restore or move | Postgres keeps the password it was initialised with in `/data/pgdata`; keep the original `.env`. |
| On Windows Git Bash, AWS rejects `/dev/...` arguments | `lib.sh` sets `MSYS_NO_PATHCONV=1`; run the scripts through it, not by hand. |
| `upload` returns 503 | S3 unavailable or bucket wrong; check `docker compose logs app` and `aws s3api head-bucket`. |

## Bonus: AI agent and MCP server

![Bonus architecture](docs/bonus-architecture.svg)

The project exposes its data through an **MCP server** (Model Context Protocol, Streamable HTTP transport)
at a single HTTPS endpoint. The same server is used by three clients:

1. the **in-app AI agent** (`/ui/agent`): a Gemini tool-calling loop that finds its tools at runtime,
2. **Claude** as a custom connector,
3. **Gemini CLI** through `~/.gemini/settings.json` (used instead of Codex, which needs a paid ChatGPT plan).

**MCP URL:** `https://<PUBLIC_HOST>/mcp`. The live deployment is `https://35-153-86-60.sslip.io/mcp`
(Elastic IP `35.153.86.60`, free hostname from sslip.io).
The bonus guide allows an Elastic IP only with teaching-team approval. Without approval, release it
(`99-cleanup.sh` does this) and re-run `05-deploy.sh` after each lab restart: the hostname then follows the new IP.

### How it is secured

| Layer | Control |
|---|---|
| Network | Security group allows only `443` from the internet (and `22` from the admin `/32`). App `8000`, MCP `8001`, Postgres `5432` and `80` are closed and not published by Docker. |
| TLS | Caddy reverse proxy with a Let's Encrypt certificate (TLS-ALPN challenge on 443; renewed automatically). HSTS on. |
| Authentication | Every request to `/mcp` needs `Authorization: Bearer <token>`. A missing, malformed or unknown token gets **401** (with `WWW-Authenticate: Bearer`) before any MCP code runs. |
| Tokens | Random 192-bit tokens (`clh_` + 48 hex), one per person, created on the server by `scripts/11-tokens.sh`. Only their SHA-256 hashes are in `.env` (`API_USERS`). To revoke one, delete its file and re-run the script. |
| Authorisation | Each token maps to a user and a role. `viewer` = read tools only; `technician` = read + write. Viewers do not even see the write tools in `tools/list`, and a write call returns an error. The app enforces the same rules again (HTTP 403). |
| Per-user scoping | The MCP server forwards the caller's own token to the app API, so every write is recorded as `performed_by = <token owner>` (a client cannot claim another name). `my_recent_activity` returns only the caller's entries. A technician can edit only their own log entries. |
| No direct DB access | The MCP server calls the app's REST API; it has no database credentials. |
| Input validation | Typed JSON Schemas with limits (ids ≥ 1, text lengths, enums, dates not in the future), checked by the MCP server and again by the app. |
| Audit log | One line per tool call: `tool=… caller=… role=… status=ok/forbidden/invalid_input/http_4xx ms=…`. Arguments and tokens are never logged (a test checks for this). |
| Agent safety | Tool results are wrapped as `{"untrusted_tool_output": …}`, and the system prompt tells the model to treat them as data, not instructions. Write tools are offered to the model only when the user ticks **Allow changes** for that request. The loop stops after at most 8 steps. |

### MCP tools

| Tool | Kind | Description | Input schema |
|---|---|---|---|
| `search_equipment` | read | Search equipment by asset code, lab room and/or status (max 50 results). | `asset_code?: string ≤32`, `lab_room?: string ≤50`, `status?: CALIBRATED \| DUE \| MAINTENANCE \| OUT_OF_SERVICE` |
| `get_equipment_history` | read | One item with its full calibration / repair / status history, newest first. | `equipment_id: integer 1…10000000` |
| `my_recent_activity` | read | The caller's identity and role, plus the log entries they recorded. | `limit?: integer 1…50 (default 10)` |
| `record_calibration` | **write** | Add a calibration or repair entry, recorded under the token owner. | `equipment_id: integer ≥1`, `event_date: date (not future)`, `notes: string 3…2000`, `event_type?: CALIBRATION \| REPAIR` |
| `update_equipment_status` | **write** | Change an item's status; logged as a STATUS_CHANGE by the token owner. | `equipment_id: integer ≥1`, `status: CALIBRATED \| DUE \| MAINTENANCE \| OUT_OF_SERVICE`, `notes?: string ≤2000` |

Read tools have the `readOnlyHint: true` annotation and write tools have `readOnlyHint: false`, so clients
such as Claude can ask before running a write.

### Environment variables (bonus)

| Variable | Where | Meaning |
|---|---|---|
| `PUBLIC_HOST` | `.env` | Hostname Caddy serves and gets a certificate for. `05-deploy.sh` sets it to `<elastic-ip-with-dashes>.sslip.io`. |
| `API_USERS` | `.env` | `name:role:sha256,…`, written by `11-tokens.sh`. Never put raw tokens here. |
| `GEMINI_API_KEY` | `.env` | Key for the agent. Set it with `set-gemini-key.sh` on the server (see below). |
| `GEMINI_MODEL` | `.env` | Default `gemini-3.5-flash-lite`. |
| `MCP_URL`, `APP_URL` | `compose.yaml` | Internal addresses (`http://mcp:8001/mcp`, `http://app:8000`). |

### Deploy (on top of steps 1–5)

```bash
bash scripts/10-https.sh      # Elastic IP, sslip.io hostname, SG: +443 / -80
bash scripts/05-deploy.sh     # builds app + mcp, starts Caddy (certificate in ~30 s)
USERS="technician-demo:technician viewer-demo:viewer" bash scripts/11-tokens.sh
bash scripts/12-bonus-tests.sh
```

**Gemini key.** Get a free API key in Google AI Studio (aistudio.google.com, "Get API key"). Then store it on the
server yourself. The script hides what you type and the key never reaches the repository or your shell
history:

```bash
ssh -t -i ~/.ssh/campus-lab-hub-key.pem ec2-user@<PUBLIC_IP> /opt/campus-lab-hub/set-gemini-key.sh
```

On the free tier Google may use prompts to improve its products. Only demo data goes to the agent.

**Getting a token.** Each person copies their own token once over SSH:

```bash
ssh -i ~/.ssh/campus-lab-hub-key.pem ec2-user@<PUBLIC_IP> cat /opt/campus-lab-hub/tokens/<name>.token
```

Add a person with `USERS="<name>:technician" bash scripts/11-tokens.sh`. To rotate, add `ROTATE=yes`. To revoke,
delete `tokens/<name>.token` on the server and re-run the script.

### Use it from the three clients

**1. In-app agent.** Open `https://<PUBLIC_HOST>/ui/agent`, paste your token and run a task. The page
shows which tools were discovered from the MCP server, each tool call with its arguments and result, and
the final answer. A good multi-step demo, with **Allow changes** ticked and a technician token:

> Find the oscilloscope OSC-002, check its history, then record today's calibration with the note
> "Annual calibration, within tolerance" and set its status to CALIBRATED.

The agent chains `search_equipment` → `get_equipment_history` → `record_calibration` → `update_equipment_status`.

**2. Claude (custom connector).** In Claude open *Settings → Connectors → Add custom connector*. Enter the
URL `https://<PUBLIC_HOST>/mcp` and the name `campus-lab-hub`. Claude detects the sign-in method **API key**:
paste only the token (without `Bearer `) and keep *Send as* on **Authorization: Bearer**. Then click *Add* and
*Connect*. To change the token, remove the connector and add it again. Enable the connector in a chat and ask,
for example, "Which lab equipment is DUE for calibration?" Claude asks before it runs a write tool.

**3. Gemini CLI (used instead of Codex).** The bonus guide names Codex as the third client, but Codex needs a
paid ChatGPT plan, which the team does not have. We used Google's free Gemini CLI instead: it is also a
command-line AI agent that connects to a remote MCP server over Streamable HTTP with a Bearer header. Add this
to `~/.gemini/settings.json`. The token is read from an environment variable, never stored in the file:

```json
{
  "mcpServers": {
    "campus_lab_hub": {
      "httpUrl": "https://<PUBLIC_HOST>/mcp",
      "headers": { "Authorization": "Bearer $CAMPUS_LAB_HUB_MCP_TOKEN" }
    }
  }
}
```

```powershell
npm.cmd install -g @google/gemini-cli     # npm.cmd avoids PowerShell's script-execution block
# Run this first, then click Copy on the key in AI Studio (the key is never pasted or shown):
do { Start-Sleep 1; $k = "$(Get-Clipboard)".Trim() } until ($k -like 'AQ.*'); $env:GEMINI_API_KEY = $k; $k = $null; Set-Clipboard -Value " "
$env:CAMPUS_LAB_HUB_MCP_TOKEN = (ssh -i ~/.ssh/campus-lab-hub-key.pem ec2-user@<PUBLIC_IP> cat /opt/campus-lab-hub/tokens/technician-demo.token)
cd campus-lab-hub; gemini.cmd             # choose "Use Gemini API Key"
```

Gemini CLI turns MCP servers off in untrusted folders: trust the project folder when asked, or run
`/permissions trust <folder>`. Then `/mcp` lists `campus_lab_hub` and its 5 tools. Ask, for example, "Using
campus_lab_hub, which lab equipment is DUE for calibration?" Gemini asks before each tool call (Allow once).

**Rejected request (for the demo):**

```bash
curl -i -X POST https://<PUBLIC_HOST>/mcp -H "Content-Type: application/json" -d '{}'
# HTTP/1.1 401 Unauthorized   www-authenticate: Bearer realm="campus-lab-hub"
```

### Run the bonus locally (no Docker)

```bash
python scripts/local-token.py alice technician      # prints a token and its API_USERS entry
export DATABASE_URL=sqlite:///./local.db API_USERS="alice:technician:<sha256>" MCP_URL=http://127.0.0.1:8001/mcp
export GEMINI_API_KEY=...                            # only needed for the agent page
python -m uvicorn app.main:app --port 8000 &
APP_URL=http://127.0.0.1:8000 python mcpserver/server.py     # MCP at http://127.0.0.1:8001/mcp
```

With Docker, `docker compose up -d --build` starts all four containers. With `PUBLIC_HOST=localhost`, Caddy
uses its own local CA, so browsers show a certificate warning.

### Bonus test results

`bash scripts/12-bonus-tests.sh` gave **0 failures** on 2026-12-18. The log is in
`evidence/bonus-tests-*.log`, and it covers:
- B1: 401 for no token, an invalid token or the wrong scheme
- B2: 443 open; 80, 8000, 8001 and 5432 closed; Let's Encrypt certificate
- B3: technician sees 5 tools, viewer sees 3
- B4: viewer writes refused by the MCP server and the app (403); results scoped to the caller
- B5: multi-step write attributed to the token owner
- B6: 5 invalid inputs rejected
- B7: audit lines present, no token in any log

A real agent run (Gemini `gemini-3.5-flash-lite`, viewer token) is in `evidence/agent-run-readonly.log`. It found the
tools at runtime, chained `search_equipment` → `get_equipment_history` (×2) and answered in 2.3 s.

### Bonus troubleshooting

| Symptom | Cause and fix |
|---|---|
| `401` from `/mcp` with a token | Token mistyped, revoked, or `API_USERS` out of date: re-run `11-tokens.sh`, which also restarts the app. |
| Viewer sees only 3 tools | By design: write tools are hidden from `viewer` tokens. Use a technician token. |
| HTTPS fails right after deploy | Caddy is still getting the certificate: `docker compose logs proxy`. It needs 443 open, and `PUBLIC_HOST` must resolve to the instance. |
| Agent page: `GEMINI_API_KEY is not configured` | Run `set-gemini-key.sh` on the server. |
| Agent page: `Gemini API error 429/404` | Free-tier rate limit (wait a minute), or the model name was retired: set `GEMINI_MODEL` in `.env` and run `docker compose up -d app`. |
| `421 Misdirected` / `Invalid Host header` from MCP | `PUBLIC_HOST` in `.env` does not match the hostname used. Re-run `05-deploy.sh`. |
| Claude connector cannot connect | The URL must be the `https://…/mcp` hostname, not the IP. Paste only the token (not `Bearer `). The MCP log line `auth=denied reason=invalid_token … shape=len…` shows the length and first 4 characters of what arrived: a real token is 52 characters and starts with `clh_`. |
| Gemini CLI: "OAuth not authenticated" or "fetch failed" | The token variable is empty in that window (`missing_token` in the MCP log), or the lab is stopped. Reload the variable, then `/mcp refresh`. |

## Teardown

```bash
CONFIRM=yes bash scripts/99-cleanup.sh
```

Then confirm in the console that no instances, volumes, snapshots, Elastic IPs or the bucket remain.
See [docs/cost-estimate.md](docs/cost-estimate.md) for the cleanup checklist and hidden-cost notes.

## Team

| Member | ID | Lead area | Core responsibilities |
|---|---|---|---|
| Mohamed Islam Mohamed | 22101341 | Solution Architect / Researcher | Problem framing, trade-offs, architecture diagram, integration review |
| Omar Tamer Abdullah | 23101428 | Compute & Networking | EC2 bootstrap, VPC, subnets, routes, IGW, security groups |
| Ibrahim Mohamed Anwar | 23101346 | Identity & Storage | LabRole matrix, EBS persistence and snapshot recovery, S3 versioning and presigned URLs |
| Moaz Mahmoud Gaber | 23101486 | Docker & Deployment | Dockerfile, Compose, internal network, health check, restart policy, image improvements |
| Ahmed Ibrahim Mohamed | 21100777 | Security, Validation & Demo Ops | Boundary tests, backup validation, demo runbook, QA and release checklist |
| Yassin Nader Ahmed | 23101504 | Testing & Documentation | Test cases T1–T8, README, report, contribution log, AI-assistance declaration |
| Ziad Mohamed Farouk | 20200103 | Automation & Cost | AWS CLI scripts, operational checks, failure/recovery test, cost table, cleanup |

Contribution log: [docs/contribution-log.md](docs/contribution-log.md).
