# Jira → Test Plan Generator

A lightweight web app that turns any Jira issue into a formal, 13-section QA Test Plan in seconds — powered by GROQ AI (free tier).

> Built with the **B.L.A.S.T.** protocol and **A.N.T.** 3-layer architecture.

---

## What It Does

| Step | What happens |
|---|---|
| 1 | You type a Jira issue ID (e.g. `ECOM-1`) |
| 2 | App fetches the issue from your Jira account |
| 3 | GROQ AI reads the issue and writes a structured test plan |
| 4 | You get a formatted, downloadable `.md` file — ready to share |

No manual writing. No copy-pasting. Just a Jira ID in, a professional test plan out.

---

## Prerequisites

| Requirement | Where to get it |
|---|---|
| Node.js 18+ | [nodejs.org](https://nodejs.org) |
| Jira Cloud account | Any Atlassian Jira Cloud instance |
| Jira API token | [id.atlassian.com → Security → API Tokens](https://id.atlassian.com/manage-profile/security/api-tokens) |
| GROQ API key (free) | [console.groq.com/keys](https://console.groq.com/keys) |

---

## Setup

### 1. Install dependencies

```bash
npm install
```

### 2. Configure credentials

Copy the sample env file and fill it in:

```bash
cp .env.sample .env
```

Open `.env` and set all four values:

```env
GROQ_KEY="gsk_..."
JIRA_EMAIL="you@example.com"
JIRA_API_TOKEN="ATATT3x..."
JIRA_URL="https://your-domain.atlassian.net"
```

> You can also skip `.env` entirely and enter credentials in the app's **Settings** tab instead. Both work — Settings tab values override `.env`.

### 3. Verify connectivity

Before starting the full app, confirm both APIs are reachable:

```bash
npm run handshake ECOM-1       # Replace ECOM-1 with a real issue in your Jira
```

Expected output:

```
— Jira handshake —
  PASS: ECOM-1 — "Your Issue Title"
— GROQ handshake —
  PASS: {"ok":true}

LINK OK ✅
```

---

## Running Locally

```bash
npm run dev
```

This starts two processes together:
- **Express proxy** on `http://localhost:8787` — handles API calls to Jira and GROQ
- **Vite dev server** on `http://localhost:5173` — serves the React UI with hot reload

Open your browser at **`http://localhost:5173`**

---

## Using the App

### Generate Tab
1. Type a Jira issue ID in the input (e.g. `ECOM-1`)
2. Click **Generate**
3. Wait a few seconds — the app fetches your issue and asks GROQ to write the plan
4. View the result — toggle between formatted view and raw Markdown
5. Click **Download .md** to save locally, or **Save to server** to write to `output/`

### Settings Tab
Enter your Jira URL, email, API token, and GROQ key here if you did not fill in `.env`. Values are saved in browser `localStorage` and sent with each request.

---

## Generated Test Plan — 13 Sections

| # | Section | Description |
|---|---|---|
| 1 | Objective | What this test plan aims to verify |
| 2 | Scope | What is in and out of scope |
| 3 | Inclusions | Features explicitly included |
| 4 | Test Environments | Where tests will be executed |
| 5 | Defect Reporting | How bugs are logged and tracked |
| 6 | Test Strategy | Types of testing to be performed |
| 7 | Schedule | Phases, owners, and dates |
| 8 | Deliverables | Outputs from the testing effort |
| 9 | Entry Criteria | Conditions required to begin testing |
| 10 | Exit Criteria | Conditions required to stop testing |
| 11 | Tools | Tools and frameworks to be used |
| 12 | Risks & Mitigations | Known risks and how to handle them |
| 13 | Approvals | Sign-off roles and names |

> If Jira lacks information for a field, it appears as **TBD** — the AI never invents facts.

---

## Available Commands

| Command | What it does |
|---|---|
| `npm run dev` | Start dev server (Vite + Express together) |
| `npm run handshake [ID]` | Test Jira + GROQ connectivity |
| `npm run build` | Build React app to `dist/` |
| `npm start` | Serve production build from Express on `:8787` |
| `npm run server` | Run Express proxy only |
| `npm run client` | Run Vite dev server only |

---

## Project Structure

```
chapter_03_BLAST_FW_JIRA_AI_AGENT/
├── src/                    # React frontend
│   ├── components/
│   │   ├── Generator.jsx   # Generate tab UI
│   │   ├── Settings.jsx    # Settings tab UI
│   │   └── TestPlanView.jsx# Plan renderer (formatted + markdown)
│   ├── lib/api.js          # fetch wrappers for /api routes
│   └── App.jsx             # Root: tab routing + config state
├── tools/                  # Backend engines (deterministic)
│   ├── jiraClient.js       # Jira REST API + ADF flattening
│   ├── groqClient.js       # GROQ API wrapper
│   ├── testPlan.js         # Prompt builder + Markdown renderer
│   └── handshake.js        # CLI connectivity verifier
├── architecture/           # Layer 1 SOPs (markdown docs)
├── api/                    # Vercel serverless equivalents of server.js routes
├── output/                 # Saved .md files (local only)
├── server.js               # Express proxy — Layer 2 routing
├── vite.config.js          # Vite config; proxies /api → :8787 in dev
└── .env                    # Your credentials (never commit this)
```

---

## Deploying to Vercel

```bash
npx vercel deploy --prod
```

Set the four environment variables in **Vercel → Project → Settings → Environment Variables**:
`GROQ_KEY`, `JIRA_EMAIL`, `JIRA_API_TOKEN`, `JIRA_URL`

> **Note:** The **Save to server** button is disabled on Vercel (serverless = read-only filesystem). Use **Download .md** instead. Everything else works identically.

AI model: `openai/gpt-oss-120b` on GROQ free tier.
