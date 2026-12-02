# TailorJobhunt: RenderCV Tailoring & Automated Outreach Studio

A production-ready platform that combines [RenderCV](https://github.com/rendercv/rendercv.git) with targeted company research and tailored email outreach.

---

## Architecture & Workflow

```mermaid
flowchart LR
    A[Candidate Input / ZIP] --> B[Target Company & Role]
    B --> C[1. Company Research]
    C --> D[2. Truthful LLM Tailoring]
    D --> E[3. RenderCV PDF Compilation]
    E --> F[4. Review CV & Email in Dashboard]
    F --> G[5. Controlled Email Send with PDF Attachment]
```

1. **Candidate Management**:
   - Add individual candidate profiles with validated RenderCV YAML.
   - Bulk import up to 500 candidate CVs in a single `.zip` file containing `.yaml` / `.yml` files (requires `cv.name` and `cv.email`).
2. **Company & Role Research**:
   - Analyzes target company website, mission, and required tech stack.
   - Incorporates custom job descriptions and role requirements.
   - Uses supported job sources plus public employer websites for job and contact research.
3. **Truthful LLM Tailoring**:
   - Calls your configured OpenAI-compatible endpoint.
   - Strict hallucination guardrails: preserves candidate identity, degrees, employment history, and factual details while tailoring wording to match the company's culture and role.
   - Generates valid RenderCV YAML conforming to RenderCV specifications.
4. **RenderCV PDF Compilation**:
   - Compiles tailored YAML directly using RenderCV v2.8 and Typst.
   - Bundled offline Font Awesome icon assets and custom typography.
   - Generates professional, publication-quality PDF resumes.
5. **Interactive Dashboard**:
   - Modern, tabbed web interface (Applications, New Application, Candidates, Settings).
   - Side-by-side split screen with interactive PDF preview, YAML viewer, and research insights.
   - Editable email subject & body before sending.
   - Connection test buttons for both LLM API and SMTP servers.
6. **Controlled Email Dispatch**:
   - Requires explicit human review and approval.
   - Dispatches one personalized email with the tailored RenderCV PDF attached through Resend or SMTP.
   - Permanent lock preventing accidental duplicate sending.
   - Comprehensive audit trail for every action.

---

## Quickstart

### 1. Install & Setup Environment
Ensure Python 3.12+ is installed, then install requirements:
```bash
pip install -r requirements.txt
pip install "rendercv[full]"
```

### 2. Configure Environment (`.env`)
Copy `.env.example` to `.env` or configure via the Dashboard:
```ini
DATABASE_URL=sqlite:///./data/tailorjobhunt.db
APP_SECRET=your-random-secret
ENVIRONMENT=development
ALLOWED_HOSTS=localhost,127.0.0.1

# LLM Endpoint
BASE_URL=http://127.0.0.1:31415
API_KEY=your-api-key
LLM_MODEL=auto

# Email Delivery (configure when ready to send real mail)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=your-email@gmail.com
SMTP_PASSWORD=your-app-password
SMTP_FROM=your-email@gmail.com
SMTP_USE_TLS=true
```

### 3. Schedule the free daily batch

Set `OUTREACH_CANDIDATE_ID`, `OUTREACH_QUERY`, and `OUTREACH_TARGET_ROLE` in the production environment. The runner uses enabled job providers, public employer websites, your configured AI endpoint, local RenderCV, and your configured mail provider.

```bash
python -m app.daily_outreach
```

Run that command once per day using your host scheduler (for example, Windows Task Scheduler). It searches enabled job providers with `OUTREACH_QUERY`, deduplicates listings, finds only public role/generic employer mailboxes, prepares a job-specific CV and email, and skips listings already linked to a campaign. The timezone-aware send budget prevents more than the configured daily limit from being sent, even if the runner is triggered twice. Set `OUTREACH_AUTO_SEND=true` only after verifying the workflow and sender compliance; otherwise campaigns remain `ready` for dashboard review.

On Windows, install the daily task after configuring the production environment:

```powershell
.\scripts\install-daily-outreach-task.ps1 -Time "09:00"
```

### 4. Start the Web Dashboard
```bash
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```
Open [http://localhost:8000](http://localhost:8000) in your browser.

### 5. Production VPS

The production Compose stack uses PostgreSQL, non-root application execution, container health checks, persistent artifact storage, and an internal-only application port for a TLS reverse proxy. Deployment, Caddy, systemd daily-worker, and backup instructions are in [deploy/README.md](deploy/README.md). Do not copy development SQLite or secrets to the VPS; create its `.env` from `.env.example` there.

---

## Running Tests

### Automated Test Suite
```bash
python -m pytest -v
```

### End-to-End A-to-Z Pipeline Verification
```bash
python test_e2e_live.py
```
This script executes the complete lifecycle: candidate registration, target application creation, research, truthful tailoring, RenderCV PDF compilation (verifying PDF magic bytes & size), email review/editing, and approved SMTP dispatch with duplicate-send protection.

---

## Job Search & Outreach

The **Jobs** dashboard tab searches enabled, published job APIs and stores normalized results inside the active workspace. A job’s **Apply** button always opens the provider’s canonical application/listing URL. **Find company email** searches only public company pages that permit the fetch, then stores public role/generic mailboxes with the source URL and DNS-MX result. It never guesses personal addresses, probes SMTP, bypasses a login wall, or scrapes social networks.

**Tailor & Email** does not send immediately. It creates a normal campaign from the job title and description, queues the existing research → truthful LLM tailoring → RenderCV PDF flow, and opens the existing review page. Sending still requires explicit approval and is subject to the workspace send budget, suppression list, duplicate-send lock, and `CONTACT_COOLDOWN_DAYS` (30 by default).

| Provider | Configuration | Integration and operational limit |
| --- | --- | --- |
| Himalayas | Keyless (`ENABLE_HIMALAYAS=true`) | Public search API; country ISO alpha-2, canonical `applicationLink`; optional free key increases the published allowance to 60 req/min and 10,000/day. |
| Remotive | Keyless | Public remote-jobs API; cache is required and the provider advises no more than 2 requests/minute / about 4 refreshes/day. |
| Arbeitnow | Keyless | Public paginated board API; filters are applied client-side where the API has no corresponding parameter. |
| Jobicy | Keyless | Public remote API returns a canonical Jobicy listing; direct ATS links require its commercial key. Keep source attribution and do not poll more than hourly. |
| EURES | `ENABLE_EURES=true` after health check | European Job Mobility portal listing adapter for 31 covered European countries. It uses an unofficial, reverse-engineered public-portal endpoint, so it is disabled by default and one provider failure remains isolated. |
| The Muse | Keyless; `THE_MUSE_API_KEY` optional | Public jobs API. |
| Adzuna | `ADZUNA_APP_ID`, `ADZUNA_APP_KEY` | Official country-index search API; useful for on-site and non-IT roles. |
| Jooble | `JOOBLE_API_KEY` | Official `POST /api/{key}` search. Free plan and country-key conditions are controlled by Jooble; their current help page states 100 requests/day per country key. |
| JobSpy | `ENABLE_JOBSPY=true`, optional `JOBSPY_PROXIES` | Optional package adapter for supported boards; runs in a bounded worker thread and non-fatal 429/timeouts are shown in provider status. Respect every source’s terms. |
| `jamiemaguiredotnet/RemoteJobs` | Disabled reference adapter | The repository is a .NET aggregator that writes a local JSON file, not a hosted public feed. It is documented as a source-pattern reference and is never scraped. |

Set the corresponding keys and toggles in `.env`; leave unavailable providers blank. `JOB_CACHE_TTL_SECONDS` defaults to 900, `JOB_PROVIDER_TIMEOUT_SECONDS` to 30, and `CONTACT_COOLDOWN_DAYS` to 30. Provider status chips disclose skipped, cached, failed, and successful partial searches so one source cannot hide results from the others.
