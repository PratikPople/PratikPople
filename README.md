<!-- =========================================================================
     Pratik Pople — Software Engineering Portfolio (PratikPople/PratikPople)
     Configuration Notes:
       - Update YOUR_LINKEDIN_HANDLE below once your LinkedIn URL is ready.
       - Contribution snake SVGs in ./output/ are auto-generated daily by
         .github/workflows/snake.yml using GITHUB_TOKEN.
     ========================================================================= -->

<div align="center">
  <a href="https://pratikpople.github.io/portfolio/">
    <img src="./assets/header.svg" alt="Pratik Pople — Computer Engineering Student, Full-Stack Developer, Android Developer, and AI/Cloud Enthusiast" width="100%" />
  </a>

  <br /><br />

  <a href="https://pratikpople.github.io/portfolio/RESUME_pratik_pople.pdf">
    <img src="https://img.shields.io/badge/Resume-View_PDF-161B22?style=for-the-badge&logo=readthedocs&logoColor=2DD4BF" alt="View Pratik Pople Resume PDF" />
  </a>
  <a href="https://pratikpople.github.io/portfolio/">
    <img src="https://img.shields.io/badge/Portfolio-pratikpople.github.io-161B22?style=for-the-badge&logo=githubpages&logoColor=58A6FF" alt="Open Live Developer Portfolio" />
  </a>
  <a href="mailto:mainlypratik@gmail.com">
    <img src="https://img.shields.io/badge/Email-mainlypratik%40gmail.com-161B22?style=for-the-badge&logo=gmail&logoColor=EA4335" alt="Email Pratik Pople" />
  </a>
  <a href="https://github.com/PratikPople?tab=repositories">
    <img src="https://img.shields.io/badge/GitHub-Repositories-161B22?style=for-the-badge&logo=github&logoColor=F0F6FC" alt="Browse GitHub Repositories" />
  </a>
  <!-- Replace YOUR_LINKEDIN_HANDLE with your LinkedIn username and uncomment to activate:
  <a href="https://www.linkedin.com/in/YOUR_LINKEDIN_HANDLE">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-161B22?style=for-the-badge&logo=linkedin&logoColor=0A66C2" alt="Connect on LinkedIn" />
  </a>
  -->
</div>

---

# Pratik Pople — Full-Stack, Android & Cloud Systems Developer
**Computer Engineering Student · MERN Stack · Kotlin / KMP Android · REST APIs · Zero-Trust Security Rules · CI/CD**

I architect and ship end-to-end software systems across **multi-app Android ecosystems, full-stack MERN applications, REST APIs, and cloud automation workflows** from **Pune, Maharashtra, India**. Rather than stopping at surface-level UI clones, I focus on the complete engineering lifecycle: **domain modeling → database & access-control rules → resilient state & network handling → automated verification → deployment**.

---

## Executive Engineering Snapshot

| Dimension | Verified Implementation & Ownership |
| :--- | :--- |
| **Role & Focus** | Computer Engineering Student · Full-Stack Web (MERN) · Native Android (Kotlin / Jetpack Compose) · Backend APIs |
| **Architecture Style** | Shared Kotlin Multiplatform (`commonMain`) domain modules · Decoupled Express MVC (12 controllers / 13 Mongoose schemas) · Serverless rewrites |
| **Security & Correctness** | 560-line zero-trust Cloud Firestore RBAC rules · HMAC-SHA256 gateway patterns · Per-UID rate limiting · JWT + `bcryptjs` + `express-validator` |
| **Resilience & UX** | Deterministic `OrderStateMachine` · `BigDecimal` pricing math · Shimmer skeletons · `ConnectivityManager` offline state recovery · Retry sync queues |
| **Build, CI & Release** | Gradle R8/ProGuard shrinking · v1–v4 `apksigner` verification · Firebase App Distribution · GitHub Actions CI · Vercel & GitHub Pages |
| **Availability** | Open to **Software Engineering, Full-Stack, Android, Backend/API, and Applied Cloud/AI** roles & internships |

---

## Systems Engineering & Architecture Depth

Instead of treating backend, mobile, and deployment as isolated layers, my projects pair **strict invariants** with **practical failure-mode handling**:

| Engineering Pillar | Patterns & Mechanisms Implemented | Real Codebase Proof |
| :--- | :--- | :--- |
| **State & Financial Correctness** | Deterministic finite-state order transitions, `BigDecimal` cart/tax precision, coupon bounds, UTR anti-replay locking, and 10% platform commission ledgers | `OrderStateMachine`, `CartCalculator`, UTR checks (`Messora`); wallet & invoice engine (`QuickFix`) |
| **Zero-Trust Security & Privacy** | Role-based access control via JWT/custom claims, CEL security rules validating every line-item price/quantity, `sessionStorage` token isolation, HMAC-SHA256 webhooks, per-UID rate limits (`3 / 5 min`), DPDP-aligned account erasure | `backend/firestore.rules` (560 lines), `backend/functions/index.js` (`deleteUserAccount`), `auth.middleware.js` |
| **Offline & Network Resilience** | Exponential/retry sync queues, `ConnectivityManager` real-time offline banners, shimmer skeleton placeholders during async loads, and fallback states | `LowNetworkSyncManager`, skeleton UIs (`Messora`); `ProtectedRoute` + Axios interceptors (`QuickFix`) |
| **API, Realtime & Messaging** | 12 REST route modules with centralized async error wrappers, Firestore snapshot streams, customer–provider live chat, keyword query assistant (`QuickBot`), `AlarmManager` alerts, Marathi TTS announcements, and QR verification | `server/src/routes/*` (`QuickFix`); `MarathiAnnouncementGenerator`, `ZXing` (`Messora`) |
| **Release & Infrastructure Rigor** | R8 code/resource shrinking, ProGuard rules, v1–v4 release APK signing (`apksigner`), Firebase App Distribution OTA, AWS IAM least-privilege policies, EC2 provisioning scripts, Ansible playbooks, GitHub Actions CI validation | `student-android/build.gradle.kts`, `.github/workflows/*`, `clc-practical-guide` |

---

## Technical Capabilities & Stack

| Category | Capabilities & Verified Stack |
| :--- | :--- |
| **Programming Languages** | <img src="https://skillicons.dev/icons?i=kotlin,java,js,python,c,cpp,bash&theme=dark" height="26" alt="Kotlin, Java, JavaScript, Python, C, C++, Bash" /><br />`Kotlin` · `Java` · `JavaScript (ES6+)` · `Python` · `C` · `C++` · `SQL` · `Bash / Shell` |
| **Frontend & UI Systems** | <img src="https://skillicons.dev/icons?i=react,tailwind,html,css,sass,vite&theme=dark" height="26" alt="React, Tailwind CSS, HTML5, CSS3, SCSS, Vite" /><br />`React 19` · `React Router v7` · `Tailwind CSS` · `Headless UI` · `HTML5` · `CSS3 / SCSS` · `Vite` · `Recharts` · `Leaflet.js` · `jsPDF` |
| **Mobile & Multiplatform** | <img src="https://skillicons.dev/icons?i=androidstudio,kotlin,java,gradle&theme=dark" height="26" alt="Android Studio, Kotlin, Java, Gradle" /><br />`Android SDK` · `Jetpack Compose (Material 3)` · `Navigation Compose` · `ViewModel` · `Kotlin Multiplatform (commonMain)` · `Coroutines & Flow` · `Kotlinx Serialization` · `ZXing QR` · `Android TTS` · `AlarmManager` |
| **Backend & API Engineering** | <img src="https://skillicons.dev/icons?i=nodejs,express&theme=dark" height="26" alt="Node.js, Express.js" /><br />`Node.js` · `Express.js` · `REST API Architecture` · `Firebase Cloud Functions` · `Axios` · `Multer` · `Morgan` · `Webhook Handlers` · `Localhost Admin HTTP Servers` |
| **Databases & Data Modeling** | <img src="https://skillicons.dev/icons?i=mongodb,firebase,mysql&theme=dark" height="26" alt="MongoDB, Firebase, SQL" /><br />`MongoDB` · `Mongoose ODM (Relational Schemas)` · `Cloud Firestore` · `SQL` · `Firebase Auth` |
| **Security, Auth & Compliance** | `JWT (JSON Web Tokens)` · `bcryptjs` · `express-validator` · `Google Play Services Auth` · `Firestore Security Rules (RBAC)` · `HMAC-SHA256` · `Per-UID Rate Limiting` · `R8 / ProGuard` · `DPDP Act Data Erasure` |
| **Cloud, DevOps & CI/CD** | <img src="https://skillicons.dev/icons?i=aws,githubactions,ansible,vercel,linux,docker&theme=dark" height="26" alt="AWS, GitHub Actions, Ansible, Vercel, Linux, Docker" /><br />`AWS (S3, IAM, EC2)` · `GitHub Actions CI/CD` · `Ansible Playbooks` · `Vercel Serverless` · `GitHub Pages` · `Amazon Linux 2023` · `OpenStack Swift` · `VMware` · `Docker (Exploring)` |
| **Testing, Release & Tooling** | <img src="https://skillicons.dev/icons?i=git,github,vscode,postman,npm&theme=dark" height="26" alt="Git, GitHub, VS Code, Postman, npm" /><br />`JUnit 5` · `Kotlin Test` · `kotlinx-coroutines-test` · `oxlint` · `API Integration Scripts` · `apksigner` · `Firebase App Distribution` · `Postman` · `Google Search Console & JSON-LD SEO` |
| **AI / ML Exploration** | <img src="https://skillicons.dev/icons?i=python,vscode,postman&theme=dark" height="26" alt="Python, VS Code, Postman" /><br />`Python Workflows` · `Rule/Keyword Service Assistants (QuickBot)` · `LLM / AI API Integration (Exploring)` · `Machine Learning Fundamentals` |

---

## Featured Engineering Case Studies

### 1. Messora — Smart Campus Canteen Ordering & Management Platform
> **Multi-app Kotlin/Android, Kotlin Multiplatform domain core, Firebase zero-trust backend, and localhost Node.js admin platform built to replace manual campus canteen queues and unverified payment screenshots.**

- **Status & Visibility:** Active Development · Core source monorepo (`messora-app`) is currently **Private**; signed release Android APKs and release notes are published publicly at **[`PratikPople/messora-download`](https://github.com/PratikPople/messora-download)** (verified tag: `v2.6.1`).
- **Role:** Sole System Architect, Android Developer, Backend Security Rules Author, and Admin Console Developer.
- **Problem:** High-volume campus canteens face counter bottlenecks, verbal/paper order errors, UPI screenshot replay attempts, and weak indoor mobile connectivity.
- **Solution:** Built a multi-module Gradle monorepo sharing domain logic (`shared-core`, `shared-data`, `shared-domain`) across three dedicated Android applications (**Student**, **Partner**, **Admin**) synced via **Cloud Firestore**, backed by a **Node.js PC Admin Console** (`localhost:4000`) and compliance/account web endpoints.

```mermaid
flowchart LR
    S["Student App<br/>(Compose · Material 3)"] --> AUTH["Firebase Auth<br/>(Google Sign-In)"]
    P["Partner App<br/>(Queue Ops · Marathi TTS)"] --> AUTH
    A["Admin Mobile &<br/>PC Console (Node.js)"] --> AUTH
    AUTH --> RULES["Firestore Security Rules<br/>(560-line RBAC & Price Guards)"]
    RULES --> FS[("Cloud Firestore<br/>Real-Time Store")]
    FS <--> CF["Cloud Functions<br/>(HMAC · Rate-Limit · Erasure)"]
    SH["Shared KMP Modules<br/>(OrderStateMachine · CartCalculator · LowNetworkSync)"] -.-> S
    SH -.-> P
    SH -.-> A
```

- **Key Architecture & Engineering Decisions:**
  - **Shared Domain Invariants:** Extracted `OrderStateMachine`, `BigDecimal`-backed `CartCalculator`, and `LowNetworkSyncManager` into `commonMain` Kotlin modules with `JUnit 5` + `kotlinx-coroutines-test` unit verification—preventing price or state-transition drift between Student checkout and Partner fulfillment apps.
  - **Defense-in-Depth Rules & Privacy:** Authored 560 lines of Firestore CEL rules (`canManageCanteen`, `userNotBanned`, item price/quantity checks), Direct UPI checkout with UTR anti-replay locking, closed-loop wallet/voucher flows, and DPDP Act 2023 web + in-app data deletion (`deleteUserAccount`).
  - **Operational & Network UX:** Added animated shimmer skeleton loading states, live `ConnectivityManager` offline recovery prompts, Partner **Marathi TTS** announcements, `ZXing` QR verification, Student `AlarmManager` 5-minute pickup reminders, R8/ProGuard shrinking, and v1–v4 release APK signing.
  - **Planned / Optional Cloud Functions:** Server-side payment reconciliation handlers (`createOrderIntent`, `paymentWebhook`, `verifyUpiPayment`) with per-UID rate limiting implemented cleanly for optional Firebase Blaze deployment.
- **Stack:** `Kotlin`, `Jetpack Compose`, `Kotlin Multiplatform`, `Coroutines`, `Kotlinx Serialization`, `Gradle`, `Firebase Auth`, `Cloud Firestore`, `Cloud Functions`, `Node.js`, `ZXing`, `Android TTS`, `R8 / ProGuard`.

---

### 2. QuickFix — On-Demand Home Services & Auto Repair Platform
> **Three-portal full-stack MERN marketplace engineered with OTP-gated job execution, 30-day warranty workflows, 2-way live chat, financial analytics, and PDF tax invoice generation.**

- **Links:** **[Live App (`quickfix-nine.vercel.app`)](https://quickfix-nine.vercel.app)** · **[GitHub Repository (`PratikPople/quickfix`)](https://github.com/PratikPople/quickfix)** · **[UI Exploration Prototype (`portfolio-v2`)](https://github.com/PratikPople/portfolio-v2)** ([Live Prototype](https://portfolio-v2-nine-swart.vercel.app))
- **Status:** Implemented & Live on Vercel (`142` tracked repository files, seeded multi-role platform).
- **Role:** Full-Stack MERN Developer.
- **Problem:** Local repair bookings lack verifiable technician arrival checks, isolated multi-role dashboards, post-service warranty accountability, and automated payout/invoice reporting.
- **Solution:** Built a decoupled **MongoDB, Express.js, React 19, and Node.js** application separating **Customer**, **Service Provider**, and **Super Admin** workflows across 12 Express route/controller modules and 13 Mongoose schemas, deployed cleanly via **Vercel Serverless Functions** (`api/index.js`).

```mermaid
flowchart LR
    UI["React 19 + Tailwind SPA<br/>(User · Provider · Super Admin)"] --> AX["Axios + sessionStorage JWT<br/>(Multi-Window Role Isolation)"]
    AX --> API["Express REST API<br/>(12 Route Modules · Vercel Serverless)"]
    API --> MW["JWT Auth Middleware &<br/>express-validator Guards"]
    MW --> DB[("MongoDB +<br/>13 Mongoose Models")]
```

- **Key Architecture & Engineering Decisions:**
  - **Multi-Window Auth Isolation:** Chose per-window `sessionStorage` JWT token storage rather than global `localStorage` so evaluators can run Customer, Provider, and Super Admin portals concurrently side by side without session collision.
  - **OTP-Gated Workflow & Finance:** Bookings issue a secret 4-digit Start OTP required by the technician to unlock job completion, paired with a 30-day free warranty re-visit flow, 30-min Emergency SOS slot scheduling, 10% platform commission ledgers, **Recharts** dual-axis analytics, and **jsPDF** tax invoices.
  - **Interactive Discovery & Testing:** Integrated `QuickBot` keyword service assistant, real-time Customer–Provider chat (`LiveChatModal`), Multer uploads, `oxlint` frontend checks, and automated API integration verification scripts (`test-otp-warranty.js`, `test-chat.js`). Grew out of the early **Leaflet.js** map prototype in [`PratikPople/portfolio-v2`](https://github.com/PratikPople/portfolio-v2).
- **Stack:** `MongoDB`, `Mongoose`, `Express.js`, `React 19`, `React Router v7`, `Node.js`, `Tailwind CSS`, `Headless UI`, `JWT`, `bcryptjs`, `express-validator`, `Axios`, `Recharts`, `jsPDF`, `Vite`, `Vercel`.

---

### 3. CLC Practical Guide — Cloud & Infrastructure Automation Reference
> **Zero-dependency interactive web reference for provisioning and automating core AWS infrastructure, IAM least-privilege policies, EC2 web servers, and Ansible playbooks.**

- **Links:** **[GitHub Repository (`PratikPople/clc-practical-guide`)](https://github.com/PratikPople/clc-practical-guide)**
- **Status:** Complete · Open Source Static Reference.
- **Role:** Sole Developer.
- **Problem:** Lab provisioning requires fast, error-free access to exact IAM policy JSONs, S3 static website bucket policies, EC2 bootstrap shell scripts, and Ansible configuration playbooks.
- **Solution:** Built a single-page HTML5/CSS3/Vanilla JS interactive navigator with instant 1-click copy blocks covering AWS (`S3`, `IAM`, `EC2` on Amazon Linux 2023), **Ansible** playbooks, **OpenStack Swift**, **VMware**, GFS concepts, and **Arduino** IoT workflows.
- **Stack:** `HTML5`, `CSS3`, `JavaScript`, `AWS (S3, IAM, EC2)`, `Ansible`, `Amazon Linux 2023`, `Linux`.

---

### 4. Developer Portfolio, Resume & GitHub Automation Hub
> **Automated GitHub profile portfolio, CI quality gates, and SEO-structured GitHub Pages site serving an always-current vector PDF resume.**

- **Links:** **[Live Site (`pratikpople.github.io/portfolio`)](https://pratikpople.github.io/portfolio/)** · **[Resume PDF](https://pratikpople.github.io/portfolio/RESUME_pratik_pople.pdf)** · **[Portfolio Repo (`PratikPople/portfolio`)](https://github.com/PratikPople/portfolio)** · **[Profile Repo (`PratikPople/PratikPople`)](https://github.com/PratikPople/PratikPople)**
- **Implementation:** Configured GitHub Actions CI ([`snake.yml`](./.github/workflows/snake.yml) + [`validate.yml`](./.github/workflows/validate.yml) validating SVG XML, workflow YAML, and relative Markdown links), `robots.txt`, XML `sitemap.xml`, Open Graph tags, `rel="me"`, and Schema.org `Person` JSON-LD metadata.

---

## Repository Index

| Repository | Visibility | Domain & Primary Stack | Live / Release Link |
| :--- | :--- | :--- | :--- |
| **`messora-app`** / [`messora-download`](https://github.com/PratikPople/messora-download) | Private core · Public releases | Kotlin · Jetpack Compose · KMP · Firebase · Node.js | [Release `v2.6.1`](https://github.com/PratikPople/messora-download) |
| [`quickfix`](https://github.com/PratikPople/quickfix) | Public | MongoDB · Express.js · React 19 · Node.js · Vercel | [quickfix-nine.vercel.app](https://quickfix-nine.vercel.app) |
| [`portfolio-v2`](https://github.com/PratikPople/portfolio-v2) | Public | Vite · JavaScript · Leaflet.js · UI Prototype | [portfolio-v2-nine-swart.vercel.app](https://portfolio-v2-nine-swart.vercel.app) |
| [`clc-practical-guide`](https://github.com/PratikPople/clc-practical-guide) | Public | AWS (`S3`, `IAM`, `EC2`) · Ansible · Linux · Web | [View Source](https://github.com/PratikPople/clc-practical-guide) |
| [`portfolio`](https://github.com/PratikPople/portfolio) | Public | HTML5 · SCSS · JS · JSON-LD SEO · GitHub Pages | [pratikpople.github.io/portfolio](https://pratikpople.github.io/portfolio/) |

---

## Engineering Practices, Exploration & Philosophy

### Core Engineering Practices
- **Domain Separation & Modularity:** Keep business state machines, pricing math, and validation decoupled from presentation components so client apps share one source of truth.
- **Security-First Defaults:** Treat client payloads as untrusted—enforce server-side validation, Firestore CEL rules, environment-backed secrets, rate limits, and privacy-compliant data erasure.
- **Resilience Under Imperfect Networks:** Account explicitly for slow links, offline transitions, duplicate payment retries, and clean loading skeletons.
- **Automated Verification:** Back critical state logic and assets with unit tests (`JUnit 5`, Kotlin Test), API integration checks, and GitHub Actions CI gates.

### Currently Exploring
- **Infrastructure & Containers:** **Docker** containerization, multi-service orchestration concepts, and deeper **AWS** architecture patterns.
- **Backend Scalability:** Database indexing strategies, caching patterns, distributed system design, and automated **GitHub Actions** release workflows.
- **Applied AI Engineering:** **Python** pipelines and structured **LLM / AI API integrations**.

### Engineering Principles
- Build complete systems that solve operational problems rather than isolated tutorial demos.
- Understand data flow, security boundaries, and failure states—not just framework syntax.
- Write clean, readable modules and automate recurring verification or asset updates.

---

## GitHub Activity & Contribution Analytics

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./output/github-contribution-grid-snake.svg" />
    <img alt="Animated GitHub contribution snake across Pratik Pople's contribution graph" src="./output/github-contribution-grid-snake-dark.svg" width="100%" />
  </picture>

  <br /><br />

  <img
    src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=PratikPople&theme=github_dark"
    alt="Pratik Pople GitHub contribution summary and activity chart"
    width="100%"
  />

  <br /><br />

  <a href="https://github.com/PratikPople">
    <img
      src="https://streak-stats.demolab.com/?user=PratikPople&hide_border=true&background=0D1117&ring=58A6FF&fire=2DD4BF&currStreakNum=F0F6FC&sideNums=F0F6FC&currStreakLabel=58A6FF&sideLabels=8B949E&dates=8B949E"
      alt="Pratik Pople GitHub contribution streak"
      height="168"
    />
  </a>
  <a href="https://github.com/PratikPople?tab=repositories">
    <img
      src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=PratikPople&theme=github_dark"
      alt="Pratik Pople top languages by public repository"
      height="168"
    />
  </a>

  <br />
  <sub>
    Note: Public language and activity cards reflect public repositories only; private repositories such as the core <code>messora-app</code> Kotlin/Android/Firebase monorepo are excluded from public telemetry unless private activity sharing is enabled.
  </sub>
</div>

---

## Connect & Resume

<div align="center">

Open to collaborating on **full-stack web platforms, Android engineering, API/backend systems, and cloud or AI-focused opportunities**.

<br />

<a href="mailto:mainlypratik@gmail.com">
  <img src="https://img.shields.io/badge/Email-mainlypratik%40gmail.com-0D1117?style=for-the-badge&logo=gmail&logoColor=EA4335" alt="Send email to mainlypratik@gmail.com" />
</a>
<a href="https://pratikpople.github.io/portfolio/RESUME_pratik_pople.pdf">
  <img src="https://img.shields.io/badge/Resume-Download_PDF-0D1117?style=for-the-badge&logo=readthedocs&logoColor=2DD4BF" alt="Open Resume PDF" />
</a>
<a href="https://pratikpople.github.io/portfolio/">
  <img src="https://img.shields.io/badge/Portfolio-Live_Site-0D1117?style=for-the-badge&logo=githubpages&logoColor=58A6FF" alt="Visit Portfolio Site" />
</a>
<a href="https://github.com/PratikPople">
  <img src="https://img.shields.io/badge/GitHub-PratikPople-0D1117?style=for-the-badge&logo=github&logoColor=F0F6FC" alt="Visit GitHub Profile" />
</a>
<!-- Replace YOUR_LINKEDIN_HANDLE with your LinkedIn username and uncomment to activate:
<a href="https://www.linkedin.com/in/YOUR_LINKEDIN_HANDLE">
  <img src="https://img.shields.io/badge/LinkedIn-Pratik_Pople-0D1117?style=for-the-badge&logo=linkedin&logoColor=0A66C2" alt="Connect on LinkedIn" />
</a>
-->

<br /><br />

<img src="https://komarev.com/ghpvc/?username=PratikPople&color=1F6FEB&style=flat-square&label=PROFILE+VIEWS" alt="Profile view counter" />

<br />
<sub>Built and maintained by Pratik Pople · Pune, Maharashtra, India</sub>

</div>
