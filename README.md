# n8n Automation Workflows

Production-ready n8n workflow templates for German-speaking small businesses.
Clone, configure, and deploy — each workflow imports into any n8n instance in under 2 hours.

## Workflows

| # | Name | Trigger | What it does | Best for |
|---|------|---------|--------------|----------|
| 1 | [Appointment Reminder](./1-appointment-reminder/) | Schedule every 15 min | Sends 48h + 24h email reminders before each appointment | Medical, dental, physiotherapy |
| 2 | [Quote Follow-Up](./2-quote-followup/) | Google Sheet trigger | Follows up on open quotes on Day 3 and Day 7, stops when won/lost | Electricians, plumbers, contractors |
| 3 | [Lead Qualifier](./3-lead-qualifier/) | Webhook (website form) | Auto-replies, scores lead 0–10, sends HOT/WARM alert to agent | Real estate agencies |

Each workflow ships with:
- `workflow.json` — import directly into n8n
- `.env.example` — all required variables documented with descriptions
- Appointment Reminder also includes `workflow-eu.json` — DSGVO-compliant variant via Brevo (EU email)

---

## Deploy n8n

You need a running n8n instance before importing any workflow. Choose one option:

### Option 1 — n8n Cloud (easiest, no server needed)

1. Sign up at [n8n.io](https://n8n.io) (free trial available)
2. Import any `workflow.json` via the n8n UI (⋯ menu → Import from file)
3. Connect credentials and activate

**Good for:** Getting started fast, no DevOps knowledge required.
**Note:** Data is processed on n8n's servers. For clients with strict DSGVO requirements, use Option 3.

---

### Option 2 — Docker locally (for testing and development)

```bash
git clone https://github.com/MfFischer/automations_projects.git
cd automations_projects
docker-compose up -d
```

Open [http://localhost:5678](http://localhost:5678) — login: `admin` / `changeme`

Change the default password before connecting any real credentials.

**Good for:** Testing workflows before deploying to a client. Note: webhooks (Lead Qualifier) won't be publicly reachable from localhost.

---

### Option 3 — VPS with Docker (recommended for client production)

Workflows run 24/7, webhooks are publicly reachable, and you control the data.

**Recommended provider:** [Hetzner Cloud](https://www.hetzner.com/cloud) — German company, German datacenters, DSGVO-friendly, from €4.15/month (CX11).

```bash
# On your server (Ubuntu 22.04)
apt update && apt install -y docker.io docker-compose-v2

git clone https://github.com/MfFischer/automations_projects.git
cd automations_projects
```

Edit `docker-compose.yml` and set `WEBHOOK_URL` to your public domain or IP:

```yaml
- WEBHOOK_URL=https://your-domain.com/
```

Then start:

```bash
docker-compose up -d
```

Open port 5678 in your Hetzner firewall. For production, put n8n behind a reverse proxy (nginx or Caddy) with HTTPS.

**One n8n instance can serve multiple clients** — each client gets their own workflow and their own Google Sheet. No separate servers needed.

---

## Import a Workflow

1. Open your n8n instance
2. Click **+** → New workflow
3. Click ⋯ → **Import from file**
4. Select `workflow.json` (or `workflow-eu.json` for DSGVO variant)
5. Connect credentials (Google Sheets OAuth2 + Gmail OAuth2 or Brevo API key)
6. In every Google Sheets node, replace `YOUR_GOOGLE_SHEET_ID` with your real Sheet ID
   - The Sheet ID is the string between `/d/` and `/edit` in the Google Sheets URL
7. Add environment variables from `.env.example` in n8n (Settings → Variables)
8. Run a manual test
9. Toggle the workflow **Active**

---

## Configuration

### 1. Appointment Reminder — `1-appointment-reminder/`

**Google Sheet structure — Tab: `Appointments`**

| Column | Format / Notes |
|--------|---------------|
| `appointment_id` | Unique ID, used to avoid duplicate sends |
| `patient_name` | Used in email greeting |
| `patient_email` | Where the reminder is sent |
| `appointment_datetime` | ISO 8601: `2025-06-15T14:30:00` |
| `practice_name` | Shown in email body and signature |
| `practice_address` | Shown in email body |
| `practice_phone` | Shown in email body |
| `practice_email` | Shown in email body |
| `reminded_48h` | Leave blank — workflow sets `true` after sending |
| `reminded_24h` | Leave blank — workflow sets `true` after sending |
| `last_reminded_at` | Auto-filled by workflow |

**Google Sheet structure — Tab: `Send Log`** (auto-filled by workflow)

| Column | Notes |
|--------|-------|
| `timestamp` | ISO timestamp of send |
| `patient_name` | |
| `patient_email` | |
| `reminder_type` | `48h` or `24h` |
| `appointment_time` | |
| `status` | Always `sent` |

See `.env.example` for all required environment variables.

---

### 2. Quote Follow-Up — `2-quote-followup/`

**Google Sheet structure — Tab: `Quote Log`**

| Column | Format / Notes |
|--------|---------------|
| `quote_id` | Unique ID per quote |
| `client_name` | Prospect name |
| `client_email` | Where follow-ups are sent |
| `client_phone` | Optional |
| `company_name` | Your company name (shown in email) |
| `company_phone` | Your contact number |
| `company_email` | Your email |
| `quote_amount` | Displayed in follow-up email |
| `sent_date` | Date the quote was issued |
| `status` | `sent` / `won` / `lost` / `on-hold` — workflow stops if not `sent` |
| `followup1_sent` | Blank → workflow sets `true` on Day 3 |
| `followup1_at` | Auto-filled |
| `followup2_sent` | Blank → workflow sets `true` on Day 7 |
| `followup2_at` | Auto-filled |

**Testing tip:** The workflow waits 3 real days, then 4 more days. For testing, temporarily set both Wait nodes to **3 minutes**. Reset to days before going live.

---

### 3. Lead Qualifier — `3-lead-qualifier/`

**Webhook trigger:** POST to `/webhook/lead-qualifier` on your n8n instance.

**Example payload:**

```json
{
  "name": "Hans Mustermann",
  "email": "hans@example.com",
  "phone": "+49 171 1234567",
  "message": "Ich interessiere mich für Ihre Immobilien.",
  "property_ref": "BN-2024-001",
  "source": "immoscout24"
}
```

**Lead scoring logic:**

| Signal | Points |
|--------|--------|
| Budget > 400k | +3 |
| Budget 200k–400k | +2 |
| Budget < 200k | +1 |
| Timeline < 3 months | +3 |
| Timeline 3–6 months | +2 |
| Timeline 6–12 months | +1 |
| Own use | +2 |
| Investment | +1 |
| Phone number provided | +1 |
| Specific property referenced | +2 |

**Tiers:** HOT ≥7 (call within 1h) · WARM 4–6 (call same day) · COLD ≤3 (nurture list)

**Google Sheet structure — Tab: `Leads`**

| Column | Notes |
|--------|-------|
| `lead_id` | Auto-generated |
| `received_at` | Timestamp |
| `name` / `email` / `phone` / `message` | From webhook payload |
| `property_ref` / `source` | From webhook payload |
| `budget` / `timeline` / `purpose` | From qualification form answers |
| `form_submitted` | Blank → `true` after form filled |
| `lead_score` | 0–10, filled after 48h |
| `lead_tier` | HOT / WARM / COLD |
| `status` | `new` → updated by agent |

**Testing tip:** Set the Wait node to **5 minutes** for testing. Reset to **48 hours** before going live.

---

## DSGVO / Data Privacy

For clients who handle sensitive personal data (medical practices, clinics):

**Use `workflow-eu.json`** for the Appointment Reminder. It sends via [Brevo](https://www.brevo.com) instead of Gmail — an EU-based transactional email provider (French company, EU servers, no US data transfer).

**Brevo setup (5 minutes):**

1. Client creates a free account at [brevo.com](https://www.brevo.com) — free tier allows 300 emails/day, enough for any small practice
2. Client verifies their sender email (Settings → Senders & IP → Senders)
3. Client generates an API key (top-right menu → SMTP & API → API Keys)
4. Add `BREVO_API_KEY` to n8n environment variables

See `1-appointment-reminder/.env.eu.example` for the full variable list.

**AVV (Auftragsverarbeitungsvertrag):** Before processing any client's personal data, sign a data processing agreement with them. This is required under DSGVO Art. 28 regardless of which tools you use.

**Hosting for EU data residency:** Use Option 3 (VPS) with [Hetzner](https://www.hetzner.com) (Germany) or another EU provider. This keeps all workflow execution and data on EU infrastructure.

---

## Google Sheets Credentials

All workflows use Google Sheets OAuth2. Set this up once, reuse for all clients:

1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Create a project → Enable **Google Sheets API** + **Gmail API**
3. Create OAuth2 credentials (Desktop app)
4. In n8n: Settings → Credentials → Add → Google OAuth2 API
5. Paste Client ID + Client Secret → connect

---

## Requirements

- n8n v1.0+ (Docker image: `docker.n8n.io/n8nio/n8n`)
- Google account with Sheets API and Gmail API enabled
- For Brevo variant: Brevo account with verified sender address
- For Lead Qualifier webhook: n8n must be publicly reachable (Option 2 local won't work for production)

---

## License

MIT
