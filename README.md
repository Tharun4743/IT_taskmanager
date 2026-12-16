<div align="center">

<img src="public/logo.png" alt="VSBEC IT Task Manager Logo" width="110" style="border-radius: 16px;" />

# 📋 IT Task Manager

### *Core Departmental Academic Task Orchestration Engine, Multi-Language Coding Sandbox & Placement Analytics Platform*

[![Live Demo](https://img.shields.io/badge/Live_Demo-Render-10B981?style=for-the-badge&logo=render&logoColor=white)](https://it-taskmanager-6rgp.onrender.com/)
[![Vercel Portal](https://img.shields.io/badge/Vercel_Portal-Live-4F46E5?style=for-the-badge&logo=vercel&logoColor=white)](https://taskmanagervsbec.vercel.app/)
[![React](https://img.shields.io/badge/React-19.0-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Express](https://img.shields.io/badge/Express-4.21-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-51_Tables-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](db.ts)
[![License](https://img.shields.io/badge/License-Proprietary-EF4444?style=for-the-badge)](LICENSE.md)

[Live Demo](https://it-taskmanager-6rgp.onrender.com/) • [Vercel Portal](https://taskmanagervsbec.vercel.app/) • [Telegram Bot](https://t.me/IT_TaskManager_Alerts_bot) • [IEEE Report](REPORT.pdf) • [License](LICENSE.md)

</div>

---

## 📸 Visual Preview

> **Live Platform**: Explore the interactive academic governance dashboard, Monaco-powered coding sandbox, and placement readiness analytics at [it-taskmanager-6rgp.onrender.com](https://it-taskmanager-6rgp.onrender.com/).

---

## 🔍 Existing Solutions & Critical Gaps

| Evaluation Dimension | Spreadsheets / Google Classroom | Standalone Coding Judges | **IT Task Manager** |
| :--- | :--- | :--- | :--- |
| **Departmental Hierarchy & RBAC** | ❌ Flat teacher/student roles | ❌ No HOD / advisor / industry tiers | ✅ **`SUPREME_ADMIN`, `HOD`, `CLASS_ADVISOR`, `STUDENT` (+ coordinator flag) & `INDUSTRY` portals** |
| **Embedded Coding Sandbox** | ❌ External file attachments only | ⚠️ Disconnected from class rosters | ✅ **Monaco Editor (`@monaco-editor/react`) + `codingSandboxService.ts` (`c`, `cpp`, `java`, `python`)** |
| **Institutional Schema & Reports** | ❌ Manual copy-paste spreadsheets | ⚠️ Per-contest exports only | ✅ **51-table PostgreSQL (`db.ts`) + `hrReportService.ts` ExcelJS/XLSX workbooks & JSON DB snapshots** |
| **Multi-Channel Alerting** | ⚠️ Basic email only | ❌ None | ✅ **VAPID Web Push, Telegram Bot (`@IT_TaskManager_Alerts_bot`), 3-Node Brevo Pool & Sentry** |

- **Zero Hierarchical Target Inheritance**: Generic LMS tools cannot resolve student-specific vs. section-wide vs. year-wide vs. department-wide LeetCode targets automatically.
- **No Closed-Loop Placement Readiness Pipeline**: Standard assignment portals separate academic tasks from proctored skill assessments, company job postings, and HR Excel exports.

---

## 💡 Proposed Solution

**IT Task Manager** (Department of Information Technology, **V.S.B. Engineering College**) unifies academic task orchestration, automated coding telemetry, proctored multi-language assessments, and placement readiness into a single full-stack platform:

- **51-Table Relational PostgreSQL Core (`db.ts`)**: Automatically upgrades `pooler.supabase.com:5432` strings to port `6543` transaction pooling and spans tasks, teams, student profiles/portfolios, LeetCode daily progress, GitHub commits, skill assessments, coding sandboxes, placement readiness, industry postings, notifications, push subscriptions, and backups.
- **Built-In Multi-Language Coding Sandbox (`codingSandboxService.ts`)**: Evaluates **C, C++, Java, and Python** submissions against hidden and public test cases (`ACCEPTED`, `WRONG_ANSWER`, `COMPILATION_ERROR`, `RUNTIME_ERROR`, `TIME_LIMIT_EXCEEDED`, `MEMORY_LIMIT_EXCEEDED`) alongside anti-cheat proctoring telemetry.
- **Resilient Multi-Channel Notification & Reporting Engine**: Pairs **Telegram Bot** (`telegramService.ts`), **3-node Brevo email pool + Nodemailer failover** (`emailService.ts`), **VAPID Web Push** (`pushNotificationService.ts`), **ExcelJS HR/academic workbooks** (`hrReportService.ts`), **Cloudinary media storage**, and **Sentry** (`sentryService.ts`).

---

## ⚙️ Technical Approach & System Architecture

```mermaid
flowchart TD
    subgraph Client["React 19 + Vite 6 + Monaco IDE (src/App.tsx)"]
        Views["Academic, Industry & Placement Views"]
        SandboxUI["Monaco Coding Assessment UI & Proctoring Telemetry"]
        SW["PWA Service Worker & VAPID Web Push (public/sw.js)"]
    end

    subgraph Backend["Express 4 Server (server.ts) + Vercel Adapter (api/index.ts)"]
        Auth["JWT + bcryptjs + zod + Rate Limiter + Compression"]
        Sandbox["codingSandboxService.ts (c, cpp, java, python)"]
        Services["Core Services (dbBackup, email, hrReport, push, sentry, studentDirectory, telegram)"]
    end

    subgraph DataAndExt["Persistence & External Integrations"]
        PG["Supabase PostgreSQL (db.ts - 51 Tables)"]
        ExtAPIs["LeetCode GraphQL, GitHub REST, Telegram Bot API, Brevo Pool, Cloudinary CDN, Sentry"]
    end

    Views --> Auth --> PG
    SandboxUI --> Sandbox --> PG
    Services --> PG
    Services --> ExtAPIs
    Services --> SW
```

---

## ✨ Key Features

- **Hierarchical Role-Based Access Control**: Supports `SUPREME_ADMIN`, `HOD`, `CLASS_ADVISOR`, `STUDENT` (with coordinator flag), and `INDUSTRY` portals with JWT authentication, `bcryptjs` hashing, `zod` validation, and `express-rate-limit`.
- **4-Language Proctored Coding Sandbox**: Integrated `@monaco-editor/react` IDE backed by `codingSandboxService.ts` supporting C, C++, Java, and Python execution with verdict classification and proctoring event logging.
- **Automated LeetCode & GitHub Telemetry**: Syncs student daily LeetCode progress and GitHub commit activity against department, year, section, and individual targets.
- **Placement Readiness & Industry Portal**: Includes `SkillAssessmentView`, `PlacementReadinessView`, `IndustryPortalView`, `StudentOpportunitiesView`, `SkillGapAnalyzerView`, and `InstitutionalSkillHeatmapView`.
- **Multi-Channel Alerting & Automated Reporting**: Dispatches real-time alerts via Telegram Bot (`@IT_TaskManager_Alerts_bot`), VAPID Web Push, and Brevo/Nodemailer email failover, plus exports structured ExcelJS/XLSX/jsPDF HR reports (`hrReportService.ts`).

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite 6, TypeScript, Tailwind CSS v4, `@monaco-editor/react`, `motion`, `lucide-react` |
| **Backend** | Node.js, Express 4 (`server.ts`), `tsx`, `zod`, `jsonwebtoken`, `bcryptjs`, `compression`, `express-rate-limit` |
| **Database & Storage** | PostgreSQL (`pg`, 51 tables in `db.ts`), Cloudinary (`cloudinary`, `multer-storage-cloudinary`) |
| **Reporting & Docs** | `exceljs`, `xlsx`, `jspdf`, `jszip` |
| **Messaging & Monitoring** | `web-push` (VAPID), `nodemailer` / Brevo, Telegram Bot API, `@sentry/node` |

---

## 📈 Impact

- Eliminates manual spreadsheet tracking across an entire academic department by unifying task management, coding assessments, and placement readiness in one 51-table relational system.
- Automates daily coding progress verification (LeetCode & GitHub) and multi-channel deadline reminders, reducing faculty administrative overhead while improving student submission consistency.

---

## 👤 Author & Links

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

## 📄 License

This project is licensed under the terms specified in [LICENSE.md](LICENSE.md).

<!--
SEO & Recruiter Metadata:
Project: IT Task Manager (VSBEC Department of Information Technology)
Author: Tharunkumar K (Full-Stack Systems Engineer & AI/ML Developer)
Stack: React 19, Vite 6, TypeScript, Tailwind CSS v4, Express 4, PostgreSQL (51 tables), Monaco Editor, Cloudinary, Brevo, Telegram Bot, VAPID Web Push, Sentry
Keywords: Academic Task Orchestration, Coding Sandbox, LeetCode Sync, GitHub Telemetry, Placement Readiness, RBAC, Full-Stack TypeScript, V.S.B. Engineering College
-->