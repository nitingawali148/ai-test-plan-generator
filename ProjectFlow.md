# Project Flow — Jira → Test Plan Generator

A beginner-friendly visual guide to how this app works from end to end.

---

## 1. The Big Picture — What the App Does

```mermaid
flowchart LR
    U(["👤 You"])
    J(["🟦 Jira\nCloud"])
    G(["🤖 GROQ AI\nFree LLM"])
    P(["📄 Test Plan\n.md file"])

    U -->|"Type ECOM-1\nClick Generate"| J
    J -->|"Returns issue\ndetails"| G
    G -->|"AI writes the\ntest plan"| P
    P -->|"Display + Download"| U
```

> **In plain English:** You give the app a Jira ticket number. The app reads the ticket, sends it to an AI, and the AI writes a complete test plan — which you can download.

---

## 2. System Architecture — The 3 Layers

The codebase is split into three clear layers. Think of it like a restaurant:

```mermaid
flowchart TB
    subgraph L1["Layer 1 — Architecture (The Recipe Book)"]
        direction LR
        A1["📋 architecture/jira-fetch.md\nHow to fetch Jira data"]
        A2["📋 architecture/groq-generate.md\nHow to call GROQ AI"]
        A3["📋 architecture/test-plan-template.md\n13-section plan structure"]
    end

    subgraph L2["Layer 2 — Navigation (The Waiter)"]
        direction LR
        S["🔀 server.js\nExpress Proxy\n• Receives requests from browser\n• Calls the right tool\n• Returns the result"]
    end

    subgraph L3["Layer 3 — Tools (The Kitchen)"]
        direction LR
        T1["🔧 jiraClient.js\nFetch Jira issue"]
        T2["🔧 groqClient.js\nCall GROQ AI"]
        T3["🔧 testPlan.js\nBuild prompt +\nRender Markdown"]
    end

    subgraph FE["Frontend — React UI (The Dining Room)"]
        direction LR
        R["⚛️ React App\nsrc/App.jsx\nGenerator | Settings | TestPlanView"]
    end

    FE -->|"POST /api/generate"| L2
    L2 --> L3
    L3 -.->|"follows rules from"| L1
```

| Layer | What it is | Files |
|---|---|---|
| **Layer 1** | SOPs / rules / templates written in markdown | `architecture/*.md` |
| **Layer 2** | The Express server that routes all requests | `server.js` |
| **Layer 3** | Atomic tools that do one job each | `tools/*.js` |

---

## 3. Step-by-Step Request Flow

What happens the moment you click **Generate**:

```mermaid
sequenceDiagram
    actor You as 👤 You (Browser)
    participant FE as ⚛️ React App<br/>(localhost:5173)
    participant Proxy as 🔀 Express Proxy<br/>(localhost:8787)
    participant Jira as 🟦 Jira Cloud API
    participant GROQ as 🤖 GROQ AI API

    You->>FE: Type "ECOM-1" + click Generate
    FE->>Proxy: POST /api/generate<br/>{ jiraId: "ECOM-1", config: {...} }

    Note over Proxy: Merge credentials from<br/>.env + UI Settings

    Proxy->>Jira: GET /rest/api/3/issue/ECOM-1<br/>(with Basic Auth header)
    Jira-->>Proxy: Raw issue JSON (ADF format)

    Note over Proxy: Flatten ADF → plain text<br/>Normalize to flat object

    Proxy->>GROQ: POST chat/completions<br/>(system prompt + issue data)
    GROQ-->>Proxy: JSON test plan (13 sections)

    Note over Proxy: Validate all 13 fields<br/>Fill missing ones with "TBD"<br/>Render deterministic Markdown

    Proxy-->>FE: { issue, plan, markdown }
    FE-->>You: Display formatted plan<br/>+ Download / Save buttons
```

---

## 4. Data Transformation — How Jira Becomes a Test Plan

Each step transforms the data into a new shape:

```mermaid
flowchart TD
    RAW["📦 Raw Jira API Response\nNested JSON with ADF (rich text) fields\n─────────────────────────────\nfields.description = { type: doc,\n  content: [{ type: paragraph,\n    content: [{ type: text, text: '...' }] }] }"]

    NORM["🔷 Normalized Issue Object\nFlat, plain-text fields\n─────────────────────────────\n{\n  key: 'ECOM-1',\n  summary: 'User Registration and Authentication',\n  description: 'As a user I want to register...',\n  issueType: 'Story',\n  priority: 'High',\n  status: 'In Progress',\n  components: ['Auth', 'Frontend'],\n  labels: ['MVP'],\n  reporter: 'Nitin Gawali'\n}"]

    PROMPT["📝 GROQ Prompt\nSystem + User messages\n─────────────────────────────\nSystem: 'You are a senior QA Lead...\n  never invent facts, use TBD'\nUser: 'Create a test plan for:\n  Key: ECOM-1\n  Summary: User Registration...\n  [full issue fields]\n  [exact JSON schema to return]'"]

    JSON["🧠 GROQ AI Response (JSON)\n13-section structured plan\n─────────────────────────────\n{\n  title: 'Test Plan — User Registration',\n  objective: 'Verify that users can...',\n  scope: { inScope: [...], outOfScope: [...] },\n  testStrategy: [...],\n  risks: [{ risk: '...', mitigation: '...' }],\n  ... 13 sections total\n}"]

    MD["📄 Final Markdown File\nFormatted, downloadable .md\n─────────────────────────────\n# Test Plan — User Registration\n## 1. Objective\nVerify that users can...\n## 2. Scope\n**In Scope**\n- Registration flow\n...\n| Risk | Mitigation |\n| --- | --- |"]

    RAW -->|"jiraClient.js\nflattenAdf() + normalizeIssue()"| NORM
    NORM -->|"testPlan.js\nbuildMessages()"| PROMPT
    PROMPT -->|"groqClient.js\ngroqChat() → GROQ API"| JSON
    JSON -->|"testPlan.js\nrenderMarkdown()"| MD
```

---

## 5. Frontend Component Tree

How the React UI is structured:

```mermaid
flowchart TD
    APP["⚛️ App.jsx\n• Tab state (generate / settings)\n• Config state (from localStorage)\n• Fetches /api/config on load"]

    GEN["📋 Generator.jsx\n• Jira ID input\n• Generate button\n• Download + Save buttons\n• Shows loading / error states"]

    SET["⚙️ Settings.jsx\n• Form for 4 credentials\n• Shows which are set in .env\n• Saves to localStorage"]

    VIEW["🖼️ TestPlanView.jsx\n• Renders 13 sections\n• Toggle: formatted ↔ raw markdown"]

    API["📡 lib/api.js\n• getConfigStatus()\n• generatePlan()\n• savePlan()"]

    APP -->|"tab = generate"| GEN
    APP -->|"tab = settings"| SET
    GEN -->|"result received"| VIEW
    GEN -->|"fetch calls"| API
    SET -->|"fetch calls"| API
```

---

## 6. Credential Flow — Where Your API Keys Go

```mermaid
flowchart LR
    ENV[".env file\nServer-side only\n(never sent to browser)"]
    LS["Browser localStorage\nbast.jira.config\n(Settings tab saves here)"]
    UI["Settings Tab\nForm inputs"]
    MERGE["🔀 mergeConfig()\nin server.js\n\nUI value wins\nif non-empty,\notherwise falls\nback to .env"]
    JIRA["Jira API\nBasic Auth header"]
    GROQ["GROQ API\nBearer token header"]

    ENV -->|"loaded at startup\nvia dotenv"| MERGE
    UI -->|"saved to"| LS
    LS -->|"sent with each\nPOST /api/generate"| MERGE
    MERGE -->|"jiraEmail + jiraToken"| JIRA
    MERGE -->|"groqKey"| GROQ
```

> **Why a proxy?** Jira Cloud blocks browser requests (CORS policy). The Express server acts as a middleman — your browser talks to Express, and Express talks to Jira. Your API tokens never leave the server.

---

## 7. Dev vs Production Mode

```mermaid
flowchart TB
    subgraph DEV["Development — npm run dev"]
        direction LR
        B1["Browser\n:5173"]
        V["Vite Dev Server\n:5173\n(hot reload)"]
        E1["Express Proxy\n:8787"]
        B1 <-->|"React UI"| V
        B1 -->|"POST /api/*\n(proxied)"| E1
    end

    subgraph PROD["Production — npm run build + npm start"]
        direction LR
        B2["Browser\n:8787"]
        E2["Express Server\n:8787\n(serves dist/ + /api)"]
        B2 <-->|"static files\nfrom dist/"| E2
        B2 -->|"POST /api/*\n(same server)"| E2
    end

    subgraph VERCEL["Vercel Deployment — npx vercel deploy --prod"]
        direction LR
        B3["Browser"]
        CDN["Vercel CDN\n(serves React build)"]
        FN["Serverless Functions\napi/config.js\napi/generate.js\napi/save.js (disabled)"]
        B3 <-->|"static files"| CDN
        B3 -->|"POST /api/*"| FN
    end
```

---

## 8. The BLAST Build Protocol

This project was built following the **B.L.A.S.T.** 5-phase framework:

```mermaid
flowchart LR
    B["🔵 B — Blueprint\nDefine vision,\ndata schemas,\nJSON contract"]
    L["🟢 L — Link\nVerify all\nexternal connections\n(handshake test)"]
    A["🟡 A — Architect\nBuild 3-layer structure:\nSOP → Navigation → Tools"]
    S["🟠 S — Stylize\nUI polish:\ndark theme,\nformatted + markdown views"]
    T["🔴 T — Trigger\nDeploy to Vercel,\nset prod env vars,\ngo live"]

    B --> L --> A --> S --> T
```

---

## 9. End-to-End Summary (One Diagram)

```mermaid
flowchart TD
    YOU(["👤 You"])

    subgraph BROWSER["Browser — localhost:5173"]
        APP2["App.jsx\n(tab + config state)"]
        GEN2["Generator.jsx\n(jiraId input + results)"]
        VIEW2["TestPlanView.jsx\n(formatted display)"]
    end

    subgraph SERVER["Express Server — localhost:8787"]
        MERGE2["mergeConfig()\n.env + UI creds"]
        JCLIENT["jiraClient.js\nfetch + flatten ADF"]
        TCLIENT["testPlan.js\nbuild prompt +\nrender markdown"]
        GCLIENT["groqClient.js\nGROQ API call"]
    end

    JIRAC(["🟦 Jira Cloud\nREST API v3"])
    GROC(["🤖 GROQ AI\nopenai/gpt-oss-120b"])
    OUTPUT(["📄 test-plan-ECOM-1.md"])

    YOU -->|"types ECOM-1"| GEN2
    GEN2 -->|"POST /api/generate"| MERGE2
    MERGE2 --> JCLIENT
    JCLIENT -->|"GET /issue/ECOM-1"| JIRAC
    JIRAC -->|"raw JSON"| JCLIENT
    JCLIENT -->|"normalized issue"| TCLIENT
    TCLIENT -->|"chat messages"| GCLIENT
    GCLIENT -->|"POST completions"| GROC
    GROC -->|"JSON plan"| GCLIENT
    GCLIENT -->|"parsed plan"| TCLIENT
    TCLIENT -->|"markdown string"| SERVER
    SERVER -->|"{ issue, plan, markdown }"| GEN2
    GEN2 --> VIEW2
    VIEW2 -->|"Download"| OUTPUT
    OUTPUT -->|"reads it"| YOU
```
