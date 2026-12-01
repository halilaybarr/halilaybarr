<div align="center">
  <a href="https://integration-demo-dun.vercel.app/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
      <img alt="Halil Aybar — Solutions Engineer and Full-Stack Developer" src="./assets/header-dark.svg" width="100%" />
    </picture>
  </a>

  <br />
  <br />

  <a href="https://integration-demo-dun.vercel.app/">
    <img src="https://img.shields.io/badge/Live_Demo-SE_Playground-10B981?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo — SE Playground" />
  </a>
  <a href="https://integration-demo-dun.vercel.app/resume">
    <img src="https://img.shields.io/badge/Resume-View_Online-1F2937?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Resume" />
  </a>
  <a href="https://www.linkedin.com/in/halil-aybar">
    <img src="https://img.shields.io/badge/LinkedIn-halil--aybar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:halilaybar0@gmail.com">
    <img src="https://img.shields.io/badge/Email-halilaybar0%40gmail.com-374151?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</div>

<br />

I build integration tools, REST APIs, and customer-facing workflows that hold up in production. Alongside full-stack engineering in **Node.js, Express, and React**, I bring **7+ years of high-volume Operations Management at Starbucks** — partnering with corporate IT on POS and system rollouts while leading a 15+ person, \$38K+/week operation.

Equally at home debugging a failing HMAC webhook payload with an engineer or running a technical discovery call with a non-technical stakeholder.

---

### Flagship Demo — Try It Live

**[SE Playground](https://integration-demo-dun.vercel.app/)** (`integration-demo`) · **[Source Code](https://github.com/halilaybarr/integration-demo)** · **[Interactive Resume](https://integration-demo-dun.vercel.app/resume)**

A live, interactive Solutions Engineering portfolio wired to real APIs and server-side verification — not a static mockup:

| Module | What you can test live |
| :--- | :--- |
| **Live API Explorer** | Real Spotify Web API search via an Express proxy (OAuth 2.0 Client Credentials), live HTTP diagnostics (latency, token cache `HIT`/`MISS`, rate-limit headers, `X-Request-Id`), raw JSON inspector, and one-click `cURL` & Postman v2.1 export. |
| **Webhook Signature & Replay Debugger** | Server-side `HMAC-SHA256` verification (`crypto.timingSafeEqual`) with ±5-minute replay protection and one-click presets for valid (`200`), tampered (`401`), and replay (`400`) deliveries. |
| **SE Scenario Simulator** | OpenAI GPT-4o-mini enterprise debugging roleplay where you diagnose a broken customer webhook using real telemetry clues. |
| **Integration Health Dashboard** | Chart.js webhook delivery timeline, uptime/error KPIs, live event log, and one-click `500` incident simulation. |

---

### Featured Projects

#### 1. News Explorer — Full-Stack News Aggregator & REST API
[![API CI](https://github.com/halilaybarr/news-explorer-api/actions/workflows/ci.yml/badge.svg)](https://github.com/halilaybarr/news-explorer-api/actions/workflows/ci.yml)
&nbsp; **[Live Demo →](https://visionary-semifreddo-188112.netlify.app/)** · **[Frontend Repo](https://github.com/halilaybarr/Final-Project)** · **[Backend API Repo](https://github.com/halilaybarr/news-explorer-api)**

- **Frontend (`React 18` · `Vite` · `Netlify Functions`):** Zero-dependency serverless `/api/news` proxy aggregating live global editorial feeds with 5-minute CDN edge caching, slide-over Quick-Read Drawer, system-aware Light/Dark mode, shareable `/?q=` search URLs, and date/publisher filtering.
- **Backend (`Node.js` · `Express 5` · `MongoDB`):** Production-hardened REST API with JWT + `bcryptjs` auth, Helmet security headers, tiered rate limiting, interactive **OpenAPI 3.0 / Swagger UI** (`/docs`), Docker Compose, Jest + Supertest integration tests, and GitHub Actions CI.

#### 2. Support Playbook — Technical Solutions Workbench
**[Source Code →](https://github.com/halilaybarr/Project)**

- **`React` · `Vite` · `Express`:** Internal SE triage dashboard uniting customer ticket intake, live platform status checks, knowledge-base search, and reusable response macros into one workspace to cut time-to-first-response.

#### 3. WTWR (What To Wear) — Full-Stack Weather Wardrobe App
**[Frontend Repo](https://github.com/halilaybarr/se_project_wtwr_halil)** · **[Backend API Repo](https://github.com/halilaybarr/se_project_express)**

- **`React` · `Node.js` · `Express` · `MongoDB`:** Weather-aware outfit recommendation app with third-party weather API integration, JWT authentication, protected CRUD wardrobe routes, and responsive UI.

---

### Technical Stack

| Area | Technologies & Practices |
| :--- | :--- |
| **APIs & Integrations** | REST APIs, JSON, Webhooks, OAuth 2.0, Postman (Collections & Testing), OpenAPI / Swagger, SDK Integration |
| **Identity & Security** | `HMAC-SHA256`, JWT, `bcryptjs`, RBAC, Helmet, Rate Limiting, Server-Side Secret Proxying |
| **Core Stack** | JavaScript (ES6+), Node.js, Express, React, Vite, HTML5, CSS3, SQL |
| **Data, Infra & Testing** | MongoDB, PostgreSQL, Docker Compose, Jest & Supertest, GitHub Actions CI, AWS (EC2/S3/IAM), Vercel, Netlify |
| **Customer & Ops** | Technical Discovery, Root Cause Analysis, HTTP/Log Telemetry Triage, Enterprise Rollouts, Technical Documentation |

---

### Operations & Customer Track Record

- **Enterprise IT & Rollout Partner (Starbucks, 2019–Present):** Promoted through 4 roles to Customer Solutions & Operations Manager; partnered with corporate IT to test, deploy, and train teams on new POS and operational systems across a 15+ person, \$38K+/wk store.
- **Measurable Execution:** Cut onboarding time **30%** via structured training docs, lowered wait times from **~10 min → 4 min**, reduced turnover **25%**, and lifted customer connection scores **+20 points** (Partner of the Quarter).
- **Consultative Engineering (Freelance, 2023–Present):** Built and supported React/Node applications for small-business clients, wrote client onboarding guides, and scoped solutions honestly — recommending simpler no-code builds when custom code wasn't the right fit.
- **Credentials:** TripleTen Software Engineering Certificate (2024) · B.A., Cukurova University · AWS Solutions Architect Associate *(in progress)* · Bilingual (English / Turkish).

---

<div align="center">
  <strong>Seattle, WA</strong> · Open to Remote, Hybrid, or Relocation · Solutions Engineer / Forward Deployed Engineer / Full-Stack<br />
  <a href="mailto:halilaybar0@gmail.com">halilaybar0@gmail.com</a> · <a href="https://www.linkedin.com/in/halil-aybar">LinkedIn</a> · <a href="https://integration-demo-dun.vercel.app/">SE Playground</a> · <a href="https://integration-demo-dun.vercel.app/resume">Resume</a>
</div>