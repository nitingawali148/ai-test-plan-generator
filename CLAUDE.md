# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install dependencies
npm install

# Development (runs Express proxy on :8787 + Vite dev server on :5173 concurrently)
npm run dev

# Verify Jira and GROQ connectivity before full runs
npm run handshake            # Uses default issue VWO-48
node tools/handshake.js ABC-123   # Custom Jira ID

# Production build + serve
npm run build                # Emits to dist/
npm start                    # Express serves dist/ on :8787
```

No test suite exists. Verification is done via `npm run handshake`.

## Environment Setup

Copy `.env.sample` to `.env` and populate all four values before running:

| Variable | Source |
|---|---|
| `GROQ_KEY` | https://console.groq.com/keys (free tier) |
| `JIRA_EMAIL` | Your Atlassian account email |
| `JIRA_API_TOKEN` | https://id.atlassian.com/manage-profile/security/api-tokens |
| `JIRA_URL` | `https://your-domain.atlassian.net` |

Alternatively, credentials can be entered in the app's **Settings** tab and are stored in `localStorage` under the key `blast.jira.config`. UI-provided values override `.env` values at request time.

## Architecture: A.N.T. 3-Layer Model

The codebase is organized into three strict layers:

**Layer 1 — Architecture (SOPs):** `architecture/*.md` — Markdown documents defining procedures, schemas, and the test plan template. These are the source of truth for the system's behavior rules.

**Layer 2 — Navigation (Routing):** `server.js` — Express proxy that routes requests between client and tools, merges config from `.env` and UI, and prevents browser CORS issues with Jira. In dev, Vite proxies `/api/*` to Express on `:8787`.

**Layer 3 — Tools (Atomic engines):** `tools/` — Three deterministic modules:
- [tools/jiraClient.js](tools/jiraClient.js) — Fetches Jira issue via REST API v3, recursively flattens Atlassian Document Format (ADF) to plain text, returns a normalized flat object.
- [tools/groqClient.js](tools/groqClient.js) — Thin GROQ API wrapper (OpenAI-compatible). Always requests `json_object` response format. Model: `openai/gpt-oss-120b`.
- [tools/testPlan.js](tools/testPlan.js) — Builds the LLM prompt, calls GROQ, normalizes the JSON response, and deterministically renders Markdown. **Key constraint:** GROQ produces content (JSON); all Markdown/file I/O is deterministic code — never ask the LLM to produce Markdown directly.

## Request Flow

```
Browser POST /api/generate { jiraId, config }
  → server.js mergeConfig()          (UI config overrides .env)
  → jiraClient.fetchIssue()          (Jira REST API → normalized issue object)
  → testPlan.generateTestPlan()      (GROQ prompt → JSON plan, defensive normalization)
  → testPlan.renderMarkdown()        (deterministic Markdown string)
  → response { issue, plan, markdown }
```

## Key Design Constraints

- **No fabrication:** The GROQ system prompt instructs the model to use `"TBD"` for any missing fields. `generateTestPlan()` also defensively normalizes every field so `renderMarkdown()` never crashes on a missing key.
- **Deterministic boundary:** `renderMarkdown()` is pure code. The LLM only produces the JSON plan content; Markdown structure is never delegated to the LLM.
- **CORS proxy:** The Express server exists specifically to proxy Jira API calls server-side. Never call Jira directly from the browser.
- **Config precedence:** UI-entered credentials override `.env` at request time inside `mergeConfig()`. The `/api/config` endpoint exposes only non-secret fields (URL, email, presence booleans) for UI prefilling.

## Vercel Deployment

`api/` contains serverless function equivalents of the Express routes for Vercel. The `/api/save` route is disabled on Vercel (read-only filesystem) — users must use the client-side download button instead.

```bash
npx vercel deploy --prod
```
