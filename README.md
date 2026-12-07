<div align="center">

<img src="public/logo.png" alt="VSBEC IT Task Manager Logo" width="110" style="border-radius: 16px;" />

# 🎓 IT Task Manager — Institutional Academic Governance, Coding Sandbox & Analytics Platform

### *51-Table PostgreSQL Monolith with 219 API Routes, 4-Language Coding Sandbox, LeetCode/GitHub Sync, Telegram Briefs & Web Push*

[![Live Portal](https://img.shields.io/badge/Live_Portal-IT_Task_Manager-4F46E5?style=for-the-badge&logo=vercel&logoColor=white)](https://it-taskmanager.vercel.app/)
[![Render Mirror](https://img.shields.io/badge/Render_Service-Live_Web_Service-46E3B7?style=for-the-badge&logo=render&logoColor=black)](https://it-taskmanager.onrender.com)
[![GitHub](https://img.shields.io/badge/GitHub-Tharun4743%2FIT__taskmanager-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Tharun4743/IT_taskmanager)
[![React](https://img.shields.io/badge/React-19.0-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Express](https://img.shields.io/badge/Express-4.21-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-51_Tables-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](db.ts)
[![Telegram Bot](https://img.shields.io/badge/Telegram_Bot-@IT__TaskManager__Alerts__bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/IT_TaskManager_Alerts_bot)
[![License](https://img.shields.io/badge/License-Proprietary-EF4444?style=for-the-badge)](LICENSE.md)

[Primary App](https://it-taskmanager.vercel.app/) • [Render Service](https://it-taskmanager.onrender.com) • [Telegram Bot](https://t.me/IT_TaskManager_Alerts_bot) • [IEEE Report](REPORT.pdf) • [Engineering Q&A](DOUBTS_ANSWERS.md) • [License](LICENSE.md)

</div>

---

## 1. 📌 Problem Statement & Context

Academic departments coordinating large undergraduate cohorts across daily coding targets, hands-on programming tests, and industry readiness evaluations face persistent operational bottlenecks:

1. **Fragmented Task & Placement Tracking**: Managing individual, section-wide, year-wide, and department-wide deliverables alongside internship postings and skill-gap diagnostics across spreadsheets leads to inconsistent oversight.
2. **Unverified Student Coding Telemetry**: Auditing daily LeetCode progress, GitHub commit velocity, and proctored coding test submissions manually consumes hours of faculty bandwidth.
3. **Missed Deadlines & Unreliable Notification Delivery**: Single-channel emails miss urgent reminders, whereas manual chat broadcasts lack per-student scorecards and role-scoped escalations.

---

## 2. 🔍 Existing Solutions & Critical Gaps

| Evaluation Dimension | Spreadsheets / Google Classroom | Standalone Coding Judges | **IT Task Manager** |
| :--- | :--- | :--- | :--- |
| **Departmental Hierarchy & RBAC** | ❌ Flat teacher/student roles | ❌ No HOD / advisor / industry tiers | ✅ **`SUPREME_ADMIN`, `HOD`, `CLASS_ADVISOR`, `STUDENT` (+ coordinator flag) & `INDUSTRY` portals** |
| **Embedded Coding Sandbox** | ❌ External file attachments only | ⚠️ Disconnected from class rosters | ✅ **Monaco Editor (`@monaco-editor/react`) + `codingSandboxService.ts` (`c`, `cpp`, `java`, `python`)** |
| **Institutional Schema & Reports** | ❌ Manual copy-paste spreadsheets | ⚠️ Per-contest exports only | ✅ **51-table PostgreSQL (`db.ts`) + `hrReportService.ts` ExcelJS/XLSX workbooks & JSON DB snapshots** |
| **Multi-Channel Alerting** | ⚠️ Basic email only | ❌ None | ✅ **VAPID Web Push, Telegram Bot (`@IT_TaskManager_Alerts_bot`), 3-Node Brevo Pool & Sentry** |

### ⚠️ Critical Limitations of Existing Alternatives:

- **Zero Hierarchical Target Inheritance**: Generic LMS tools cannot resolve student-specific vs. section-wide vs. year-wide vs. department-wide LeetCode targets automatically.
- **No Closed-Loop Placement Readiness Pipeline**: Standard assignment portals separate academic tasks from proctored skill assessments, company job postings, and HR Excel exports.

---

## 3. 💡 Proposed Solution & Architectural Innovation

**IT Task Manager** (Department of Information Technology, **V.S.B. Engineering College**) runs a full-stack **Express 4 TypeScript backend (`server.ts`, `219` route registrations, `12,955` lines)** paired with a **React 19 + Vite 6 (`vite-config` code-split chunks) + Tailwind CSS v4** frontend:

- **51-Table Relational PostgreSQL Core (`db.ts`)**: Automatically upgrades `pooler.supabase.com:5432` strings to port `6543` transaction pooling and spans tasks, teams, student profiles/portfolios, LeetCode daily progress, GitHub commits, skill assessments, coding sandboxes, placement readiness, industry postings, notifications, push subscriptions, and backups.
- **Built-In Multi-Language Coding Sandbox (`codingSandboxService.ts`)**: Evaluates **C, C++, Java, and Python** submissions against hidden and public test cases (`ACCEPTED`, `WRONG_ANSWER`, `COMPILATION_ERROR`, `RUNTIME_ERROR`, `TIME_LIMIT_EXCEEDED`, `MEMORY_LIMIT_EXCEEDED`) alongside anti-cheat proctoring events (`coding_proctoring_events`).
- **Role-Scoped Feature Modules (`src/`)**: Includes `SkillAssessmentView`, `PlacementReadinessView`, `LiveTeachingHubView`, `IndustryPortalView`, `StudentOpportunitiesView`, `SkillGapAnalyzerView`, `StudentCodingAssessmentView`, `HRCodingAssessmentsManager`, and `InstitutionalSkillHeatmapView`.
- **Resilient Notification & Reporting Engine**: Pairs **Telegram Bot [`@IT_TaskManager_Alerts_bot`](https://t.me/IT_TaskManager_Alerts_bot)** (`telegramService.ts`), **3-node Brevo HTTPS email load balancer + Resend/Nodemailer failover (`emailService.ts`)**, **VAPID Web Push (`pushNotificationService.ts`)**, **ExcelJS HR/academic workbooks (`hrReportService.ts`)**, **Cloudinary media storage**, and **Sentry (`sentryService.ts`)**.

---

## 4. ⚙️ Technical Approach & System Architecture

### 📐 High-Level Architectural Flowchart:

```mermaid
graph TD
    subgraph Client ["React 19 + Vite 6 + Monaco IDE (`src/App.tsx` · 20 Modules)"]
        Views["Academic, Industry & Placement Views"]
        SandboxUI["Monaco Coding Assessment UI & Proctoring Telemetry"]
        SW["PWA Service Worker & VAPID Web Push (`public/sw.js`)"]
    end

    subgraph Backend ["Express 4 Server (`server.ts` · 219 Routes) + Vercel Adapter (`api/index.ts`)"]
        Auth["JWT + `bcryptjs` + `zod` + Rate Limiter + Compression"]
        Sandbox["`codingSandboxService.ts` (`c`, `cpp`, `java`, `python`)"]
        Services["Core Services (`dbBackup`, `email`, `hrReport`, `push`, `sentry`, `studentDirectory`, `telegram`)"]
    end

    subgraph DataAndExt ["Persistence & External Integrations"]
        PG[("Supabase PostgreSQL (`db.ts` — 51 Tables · Port 6543 Pooler)")]
        ExtAPIs["LeetCode GraphQL, GitHub REST, Telegram Bot API, Brevo Pool, Cloudinary CDN, Sentry"]
    end

    Views --> Auth --> PG
    SandboxUI --> Sandbox --> PG
    Services --> PG
    Services --> ExtAPIs
    Services --> SW
```

| Layer | Verified Stack & Implementation Details |
| :--- | :--- |
| **Frontend Stack** | React `^19.0.0`, Vite `^6.2.0` (manual vendor chunks for `lucide-react`, `motion`, `exceljs`/`xlsx`/`jszip`, `jspdf`/`html2canvas`), Tailwind CSS `^4.1.14`, `@monaco-editor/react ^4.7.0` |
| **Backend API** | Express `^4.21.2`, TypeScript `~5.8.2`, `tsx ^4.21.0`, **219 route registrations** in [`server.ts`](server.ts), `compression`, `cors`, `express-rate-limit ^8.3.0`, `zod ^4.3.6` |
| **Database & Storage** | PostgreSQL (`pg ^8.22.0`, **51 tables** in [`db.ts`](db.ts)), `multer ^2.1.0` + `cloudinary ^1.41.3`, `exceljs ^4.4.0`, `xlsx ^0.18.5`, `jszip ^3.10.1`, `jspdf ^4.2.1` |
| **Communications & Ops** | `@sentry/node ^10.69.0`, `web-push ^3.6.7`, `nodemailer ^9.0.5`, 3-node Brevo pool ([`.env.example`](.env.example)), [`telegramService.ts`](telegramService.ts), [`hrReportService.ts`](hrReportService.ts) |
| **Deployment & Docs** | [`vercel.json`](vercel.json) (`bom1` region, `/api/cron/morning-summary` cron `30 2 * * *`), [`REPORT.pdf`](REPORT.pdf), [`DOUBTS_ANSWERS.md`](DOUBTS_ANSWERS.md) |

### 🔄 End-to-End Operational Lifecycle Workflow:

```mermaid
flowchart LR
    Boot["1. Server Boot (`server.ts` + 51 PG Tables)"] --> Sync["2. LeetCode / GitHub Sync & Snapshots"]
    Sync --> Assess["3. Academic Tasks & Sandboxed Coding Tests"]
    Assess --> Notify["4. Telegram Briefs, Brevo OTP, Web Push & HR Reports"]
```

### ⚡ Local Setup & Development:

```bash
# 1. Install Dependencies
npm install

# 2. Configure Environment (.env.example -> .env)
# Set DATABASE_URL, JWT_SECRET, CRON_SECRET, Cloudinary, Brevo pool keys, Telegram, VAPID keys

# 3. Start Server or Build Production Bundle
npm run dev     # Starts tsx watch server.ts
npm run build   # Builds code-split Vite dist/ bundle
npm start       # Runs production server via tsx server.ts
```

---

## 5. 📈 Quantifiable Impact & Measurable Benefits

- **51 Relational Tables Across Full Student Lifecycle**: Unifies academic task workflows, coding sandboxes, skill assessments, resumes/portfolios, industry job postings, and database snapshots in [`db.ts`](db.ts).
- **219 Express API Endpoints**: Powers role-segregated dashboards for `SUPREME_ADMIN`, `HOD`, `CLASS_ADVISOR`, `STUDENT`, and `INDUSTRY` users.
- **High-Availability Email & Alert Routing**: Combines multi-account Brevo API load balancing, Telegram Bot channel digests (`@IT_TaskManager_Alerts_bot`), and lock-screen VAPID Web Push alerts.
- **Automated Institutional Reporting**: Generates ExcelJS HR/recruitment reports and PDF student/proof certificates directly from PostgreSQL records.

---

## 6. 🚀 Feasibility, Operational Viability & Scalability

- **Transaction Pooler Auto-Upgrade**: `db.ts` automatically rewrites `pooler.supabase.com:5432` to port `6543` transaction pooling to handle parallel serverless and dashboard workloads safely.
- **Dual Vercel & Render Compatibility**: Ships [`vercel.json`](vercel.json) (`bom1`, `api/index.ts`, daily morning cron) alongside full persistent Express execution (`npm start`).
- **Proactive Error & Schema Guardrails**: Validates inputs via `zod`, enforces JWT + rate limits, snapshots DB state (`dbBackupService.ts`), and captures diagnostics in Sentry.

---

## 7. 👨‍💻 Engineering Author

<table border="0" itemscope itemtype="https://schema.org/Person">
  <tr>
    <td width="130" align="center" valign="middle">
      <img src="https://github.com/Tharun4743.png" width="105" style="border-radius: 6px;" alt="Tharunkumar K — Full Stack Developer & AI Systems Engineer at V.S.B. Engineering College" title="Tharunkumar K — V.S.B. Engineering College (VSBEC)" itemprop="image" />
    </td>
    <td>
      <h3 itemprop="name">Tharunkumar K</h3>
      <p>
        <b itemprop="jobTitle">Full-Stack Systems Engineer &amp; AI/ML Developer</b> | <b>V.S.B. Engineering College (VSBEC)</b><br/>
        🎓 <b>B.Tech in Information Technology</b> — <b>V.S.B. Engineering College, Karur</b> (Batch 2024–2028)<br/>
        💼 <b>Full-Stack Engineering Intern</b> — <b>Neura Global</b> (Certificate ID: <code>NG/SIP/2026/015</code>) · <b>Software Intern</b> — <b>Infosys Springboard</b><br/>
        🏆 <b>1st Place Winner</b> — <b>Code Thugs 2K26</b> | 🥉 <b>3rd Prize</b> — <b>Neural Minds AI/ML Hackathon</b><br/>
        🇮🇳 <b>National Finalist</b> — <b>Odoo × NMIT 2026 &amp; India Innovates 2026</b> | 🚀 <b>SIH 2025 &amp; 2026 Top 50 Nominee</b>
      </p>
      <p>
        🚀 <b>Flagship Engineering Systems:</b><br/>
        • ⚡ <b>GOAT Code Editor (GOAT-CE)</b> — Real-Time Collaborative Web IDE, WebRTC Voice Mesh &amp; AI &nbsp;<a href="https://github.com/Tharun4743/GOAT-CE"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://goatcode-editor.onrender.com"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🏛️ <b>VSBEC IT Vault (TaskManager)</b> — Institutional Task Governance, Coding Sandbox &amp; LeetCode/GitHub Sync &nbsp;<a href="https://github.com/Tharun4743/taskmanager"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://taskmanagervsbec.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🔍 <b>FINDORA AI</b> — 6-Signal Campus Lost &amp; Found Intelligence Network &amp; Telegram Bot &nbsp;<a href="https://github.com/Tharun4743/findora-ai"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://findoravsbec.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🧠 <b>TK-Vault (AURA)</b> — Sovereign Document Intelligence &amp; Air-Gapped Local RAG Engine &nbsp;<a href="https://github.com/Tharun4743/TK-Vault"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a><br/>
        • 🛡️ <b>SecureMailScope</b> — AI-Assisted Cryptographic Email Security Posture Engine &amp; MV3 Extension &nbsp;<a href="https://github.com/Tharun4743/SecureMailScope"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>
      </p>
      <p>
        <a href="https://tharunkumark4743.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-0284c7?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>&nbsp;
        <a href="https://github.com/Tharun4743"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>&nbsp;
        <a href="https://www.linkedin.com/in/tharunkumark4743"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>&nbsp;
        <a href="https://leetcode.com/u/Tharunkumar__K/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode" /></a>&nbsp;
        <a href="mailto:tharunkumark42007@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
      </p>
    </td>
  </tr>
</table>

---

## 8. 🔒 License

Governed by the [Proprietary License](LICENSE.md) (*Copyright © 2024–2026 Tharunkumar K & Department of Information Technology, V.S.B. Engineering College, Karur — All Rights Reserved*). Unauthorized cloning, distribution, or commercial hosting is strictly prohibited.

<!-- =========================================================================
   SEO & RECRUITER METADATA
   Project: IT Task Manager (VSBEC Institutional Academic Governance Portal)
   Canonical URL: https://github.com/Tharun4743/IT_taskmanager
   Author: Tharunkumar K (Tharun4743)
========================================================================= -->
