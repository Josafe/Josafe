🌐 **English** · [Català](README.ca.md) · [Español](README.es.md)

# Hi, I'm Joan!

Full-stack developer and AI systems engineer from **Barcelona**, with professional experience since 2022 building web platforms and backend systems (Laravel, Vue, React, Go, AWS), and a specialisation in **AI & Big Data**. I'm especially interested in **AI applied to software development**: agents, local models, specification-driven development and, above all, **measuring** what really works.

> 🟢 **Open to work:** Full-Stack Developer roles · Barcelona (hybrid) or remote.

## 🎯 What I bring

- **End-to-end delivery:** I take products from requirements to production. AGC Padel Academy (booking and Stripe payments) is live with real users (~50 bookings per month).
- **Integrations and data:** I led the migration of an internal data application into a company ERP, and I have worked as a database administrator on multinational systems.
- **AI that is measured, not assumed:** a multi-agent, multi-provider development harness (local LLMs plus Claude) with 2,102 offline test cases in 40 suites, mutation proofs on its security rules and 95 written audit reports.

## 💼 Experience

| Period | Role | What I did |
|---|---|---|
| Dec 2024 – Oct 2026 | **Full-Stack Software Engineer**, NessunDorma Group | Web applications and REST APIs with PHP, Laravel, Vue.js, TypeScript and Go; led the migration of an internal data application to the company ERP; built an internal real-time presentation automation platform (sync, PDF export, QR) and Go logging/automation tools. |
| Oct 2025 – today | **Freelance**: AGC Padel Academy | Booking and payments platform in production for a sports academy in Switzerland (React, Supabase, Stripe), handling ~50 bookings per month. |
| Oct 2023 – Mar 2024 | **Database Administrator**, Rehau S.A. | Maintenance of multinational databases (Spain / Portugal), user permissions and ERP data. |
| Jan 2022 – Jun 2023 | **Cross-Platform Developer**, Dokuos | Interactive software for digital totems (Node.js, PHP, Flutter, Dart, MySQL), remote software maintenance and backend/database management. |
| Feb – Jul 2019 | **IT Technician**, InfoConnexions | Installation and maintenance of systems, applications and hardware. |

**Education:** Specialisation course in AI & Big Data (2024–2025) · Higher Vocational Degree in Multiplatform Application Development, DAM (2020–2022) · Intermediate Vocational Degree in Microcomputer Systems & Networks (2017–2019)

**Certifications:** AWS Academy (Cloud Foundations, Cloud Architecting, Data Engineering) · Hugging Face Agents Course

**Languages:** Catalan (native) · Spanish (native) · English (professional working proficiency)

---

## 🚀 In production: AGC Padel Academy

Full-stack **booking and payments platform** for [AGC Padel Academy](https://agcpadelacademy.com), a padel academy in Switzerland. Built **end to end as an MVP** (requirements, data model, frontend, backend, payments and deployment) and **running in production with real customers** (~50 bookings per month).

> 🔒 The source code is private (client work). I'm happy to walk through the architecture and code on request.

<img src="assets/en/agc-architecture.svg" alt="AGC Padel Academy architecture: React frontend, Supabase, Stripe and Edge Functions" width="100%">

**What it does**

- Public site: lessons, trips, tournaments, contact and legal terms, fully responsive
- Booking of lessons and activities, with user accounts (login and profile management)
- Online payments with **Stripe Checkout**, confirmed server-side through **webhooks**
- Booking rules in the data layer: cancellation windows, unpaid-booking cleanup and lesson credits
- Admin dashboard so trainers and staff manage sessions, availability and bookings
- Server logic in **Supabase Edge Functions** (TypeScript): bookings, webhooks, cleanup and contact form

**Stack:** React 18 · Vite · Tailwind CSS · Radix UI · React Router · Supabase (Auth, Postgres, Storage, Edge Functions) · Stripe

---

## 🧰 Technologies and what I've done with them

Summary drawn from the code of my repositories (public and private). Private projects are described by technology only.

| Area | Technologies | What I've applied them to |
|---|---|---|
| **🤖 AI agents & LLMs** | Ollama · Qwen 3.5/3.6 · Claude (API and CLI) · OpenAI-compatible APIs · LangChain · LangGraph · MCP · Hugging Face | Specification-driven multi-agent harness that escalates from local models to Claude, with token budgeting, a spend ledger, an audit record of the data sent to remote providers, telemetry and model benchmarks; a multi-agent chatbot (Flask + LangGraph + Vue) that analyses and installs GitHub repositories; local MCP server experiments. |
| **🧠 Deep learning & NLP** | PyTorch · torchvision · Transformers · Pinecone | Own neural-network implementation, image classification (melanoma dataset), tabular models, LSTM, Transformers and GPT-2, and a RAG pipeline with a vector database. |
| **📈 Classical ML & RL** | scikit-learn · pandas · NumPy · seaborn · Gymnasium · R | Classification on Iris, wine and heart-disease datasets, maze search (A*), statistics scripts in R, and a DQN agent (replay buffer, epsilon-greedy) on CartPole written module by module. |
| **👁️ Vision & audio** | OpenCV · Ultralytics YOLO · Supervision · wav2vec | Object detection and supervision on video, and speech/vowel audio exploration. |
| **🎨 Frontend** | React 18 · Vite · Tailwind CSS · Radix UI · Vue 3 · Nuxt 3 · Angular · TypeScript | Production booking site in React; SSR portfolio ([josafe.dev](https://www.josafe.dev)) with typed content and Catalan/Spanish/English i18n; Vue 3 + TypeScript apps; Angular with RxJS, routing and Karma/Jasmine tests. |
| **⚙️ Backend & APIs** | Laravel 10/12/13 · Filament · PHP 8.3 · Supabase Edge Functions · Flask · Go · Sanctum | Admin panel with role-based access through policies and enums, with PHPUnit tests; serverless functions for bookings and Stripe webhooks; REST APIs in Flask and Laravel; Go services in private projects. |
| **🗄️ Data & payments** | PostgreSQL · SQLite · SQL · JDBC · Stripe | Relational schemas and migrations, Stripe Checkout confirmed by webhooks, and database access from Java. |
| **📱 Mobile & desktop** | Flutter/Dart · Kotlin · Java (Swing/AWT, concurrency, JUnit) · React Native | Flutter admin dashboard (provider, charts, calendar) over a PHP backend; Android apps in Kotlin; Java desktop applications; React Native + TypeScript technical test. |
| **🚢 DevOps & tooling** | Git/GitHub · Docker Compose · certbot · cron · AWS (S3, CloudFront, Route 53) · PowerShell | Phase tags and worktrees; containerised deployment with HTTPS and scheduled jobs in private projects; static hosting on AWS; PowerShell 5.1 automation and a custom test runner. |
| **🧪 Engineering practices** | Spec-driven development · golden and mutation testing · telemetry · audits · least privilege · i18n | Specifications reviewed and approved before code, offline test suites with a repository tripwire, fail-closed spend limits, a secret scan before any model call, human approval for every change applied to a project, and written audit reports per phase. |

![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat&logo=powershell&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat&logo=stripe&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-4FC08D?style=flat&logo=vuedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

---

## 🔭 Featured project: [AI-Dev-Harness](https://github.com/Josafe/AI-Dev-Harness)

Multi-agent, multi-model environment for **specification-driven development (SDD)**. Local models (Qwen 3.5 / 3.6 with Ollama) do what they can; **Claude** orchestrates, reviews and takes over the steps that are too hard for them. Every change goes spec → review → revision → **human approval** → change proposal → **human-approved application** with verification, and nothing reaches a model, a file or a remote provider unless an explicit rule allows it.

<img src="assets/en/kpi.svg" alt="AI-Dev-Harness in numbers: 422 commits, 2,102 test cases, 40 suites, 95 audit reports" width="100%">

<details>
<summary><b>Phases, safety, tests, benchmarks and what comes next</b></summary>

### 🧱 Built phase by phase

Each phase has a specification, an approved revision, packages, a final QA and a git tag.

| Phase | What it added |
|---|---|
| 0–2 | Defect fixes; a single registry of models, profiles and limits; a shared engine with token budgeting, retries and telemetry; measured calibration of context budgets |
| 3 | A unified CLI (`harness.ps1`) with run manifests, exit codes and error categories |
| 4 | Claude Code integration: permission rules, a `PreToolUse` hook, a read-only reviewer subagent and a workflow skill |
| 5 | A developer agent that writes **change proposals**, never files |
| 6 | Controlled application: the owner approves each run, the proposal is verified before the first write, with backups, rollback and application records |
| 7 | **Providers and escalation:** Ollama, OpenAI-compatible APIs, the Anthropic API and the Claude CLI; chains from local to remote driven by triggers; a written **opt-in** before any data leaves the machine, a **fail-closed spend ledger** and an **audit record** of what was sent and to whom |
| 8 *(in progress)* | **Readiness for real web projects:** one shared file policy, web file types, more sensitive names, a **secret scan** of every context file before any model call, configurable limits and live provider checks |

### 🔐 Safety by design

- Models only receive and return text: no tools, no file access. Every model output is an untrusted draft.
- Sensitive files (`.env*`, keys and certificates, `wp-config.php`, Terraform state, database files...) never reach a model; context files are also scanned for API keys of cloud, payment, source-hosting and AI providers, and the run stops naming the file and line, never the secret.
- Remote calls are opt-in, limited per run and per day, and recorded.
- The Claude CLI provider runs isolated (no tools, hooks, memory or project instructions); on a timeout its whole process tree is killed.

### 🧪 Tests

- 40 suites in **Windows PowerShell 5.1**, each in its own process, run by `scripts/test-all.ps1`: **2,102 cases, 0 failed** in the run of 9 Dec 2026 (39 suites run offline; one needs a real model).
- The runner **fails any suite that modifies the repository** (tripwire) and distinguishes `PASS`, `PASS WITH SKIPS` and `FAIL`.
- Golden prompts, fake HTTP and process transports, fixtures, and **mutation proofs** of the key security rules.
- Live check of the Claude CLI provider: the reported cost matched the price table, a timeout left no orphan process, and a canary instruction file never reached the model.

<img src="assets/en/tests-per-suite.svg" alt="Test cases per suite, run of 9 December 2026" width="100%">


### 📊 Benchmarks and model validation

- `scripts/benchmark-models.ps1`: compares models over N repetitions and reports the **median** (tokens/s = `eval_count / eval_duration`).
- Real validation of `qwen3.5:9b` and `qwen3.6:35b`: the reviewer consistently rejects a bad spec (2 of 2 runs, ~52 s), and the sample limits are documented.
- **Context-budget calibration** with 16 real prompts: `charsPerToken` 3.5 → 4.0 and `reservedOutputTokens` 8192 → 6144, removing 7 of 10 false truncation warnings.

<img src="assets/en/chars-per-token.svg" alt="Measured characters per token across 16 real prompts" width="100%">

<img src="assets/en/generation-speed.svg" alt="Generation speed in tokens per second for qwen3.5:9b and qwen3.6:35b" width="100%">

> Small samples on a single machine: signals, not definitive benchmarks. Catalan context (3.93 chars/token) falls below the configured 4.0, and the report documents it.

### 🗓️ Development pace

<img src="assets/en/commits-timeline.svg" alt="Commits per day from 17 November to 9 December with the phase tags" width="100%">

### 🗺️ What comes next

1. Close phase 8: limits, flags for dependency changes, live checks of the HTTP providers, and the pilot protocol.
2. **January 2027:** a pilot on a real web project, with the evidence recorded.
3. Then projects for **small and medium businesses**: modernising billing, bookings and shipping with AI assistance that is measured and approved by a human.

### 📚 Engineering documentation

Each phase is documented with independent audit reports, labelling what is *FACT*, *DECISION*, *ASSUMPTION* or *NOT VERIFIED*:

- [Modernization roadmap](https://github.com/Josafe/AI-Dev-Harness/blob/master/docs/roadmap/modernization-roadmap.md)
- [Phase 8 specification: pilot readiness](https://github.com/Josafe/AI-Dev-Harness/blob/master/specs/harness-phase-8-pilot-readiness.md)
- [Phase 7 final QA: providers and escalation](https://github.com/Josafe/AI-Dev-Harness/blob/master/docs/audits/2026-12-09-phase7-final-qa.md)
- [Phase 2 calibration](https://github.com/Josafe/AI-Dev-Harness/blob/master/docs/audits/2026-11-25-phase2-calibration.md)
- [Model validation (round 2)](https://github.com/Josafe/AI-Dev-Harness/blob/master/docs/audits/2026-11-19-model-validation-2.md)

**Stack:** PowerShell 5.1 · Ollama · Qwen 3.5 / 3.6 · Claude (API and CLI) · OpenAI-compatible APIs · Git · Specification-Driven Development

</details>

---

## 🗂️ Other projects

| Project | Description | Stack |
|---|---|---|
| [SME-Management-Pilot](https://github.com/Josafe/SME-Management-Pilot) | Modular management application for small and medium-sized service companies | PHP |
| [Portfolio](https://github.com/Josafe/Portfolio) | Personal portfolio with the projects I've built | Vue |
| [TFM-Sistema-Chatbot-Multiagent](https://github.com/Josafe/TFM-Sistema-Chatbot-Multiagent) | Lightweight retrained chatbot with a multi-agent system that analyses, clones and installs dependencies of GitHub repositories | Python |
| [AI](https://github.com/Josafe/AI) | All my progress in AI: classical ML, deep learning, NLP, imaging | Jupyter · Python |
| [TFG-CFGS-DAM](https://github.com/Josafe/TFG-CFGS-DAM) | Remote control of kiosks registered in the database | Dart |

<img src="assets/en/languages.svg" alt="Repositories by main language" width="100%">

## 📫 Contact

📍 Barcelona, Catalonia · 🌐 [josafe.dev](https://www.josafe.dev) · 🔗 [LinkedIn](https://www.linkedin.com/in/joan-sabater-ferr%C3%A9-2b4169115/) · 💼 GitHub: [@Josafe](https://github.com/Josafe)
