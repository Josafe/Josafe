🌐 [English](README.md) · **Català** · [Español](README.es.md)

# Hola, sóc Joan!

Desenvolupador full-stack i enginyer de sistemes d'IA de **Barcelona**, amb experiència professional des del 2022 construint plataformes web i sistemes de backend (Laravel, Vue, React, Go, AWS) i una especialització en **IA i Big Data**. M'interessa especialment la **IA aplicada al desenvolupament de programari**: agents, models locals, desenvolupament dirigit per especificacions i, sobretot, **mesurar** què funciona de veritat.

> 🟢 **Obert a oportunitats:** rols de Full-Stack Developer · Barcelona (híbrid) o en remot.

## 🎯 Què puc aportar

- **Lliurament de punta a punta:** porto els productes dels requisits a producció. AGC Padel Academy (reserves i pagaments amb Stripe) és en directe amb usuaris reals (unes 50 reserves al mes).
- **Integracions i dades:** vaig liderar la migració d'una aplicació de dades interna a l'ERP d'una empresa, i he treballat com a administrador de bases de dades en sistemes multinacionals.
- **IA mesurada, no suposada:** un harness de desenvolupament multiagent i multiproveïdor (LLMs locals i Claude) amb 2.102 casos de test offline en 40 suites, proves de mutació de les regles de seguretat i 95 informes d'auditoria escrits.

## 💼 Experiència

| Període | Rol | Què he fet |
|---|---|---|
| Des 2024 – Oct 2026 | **Enginyer de programari Full-Stack**, NessunDorma Group | Aplicacions web i API REST amb PHP, Laravel, Vue.js, TypeScript i Go; vaig liderar la migració d'una aplicació de dades interna a l'ERP de l'empresa; plataforma interna d'automatització de presentacions en temps real (sincronització, PDF, QR) i eines de registre i automatització en Go. |
| Oct 2025 – avui | **Freelance**: AGC Padel Academy | Plataforma de reserves i pagaments en producció per a una acadèmia esportiva a Suïssa (React, Supabase, Stripe), amb unes 50 reserves al mes. |
| Oct 2023 – Mar 2024 | **Administrador de bases de dades**, Rehau S.A. | Manteniment de bases de dades multinacionals (Espanya / Portugal), permisos d'usuari i dades d'ERP. |
| Gen 2022 – Jun 2023 | **Desenvolupador multiplataforma**, Dokuos | Programari interactiu per a tòtems digitals (Node.js, PHP, Flutter, Dart, MySQL), manteniment remot de programari i gestió de backend i bases de dades. |
| Feb – Jul 2019 | **Tècnic informàtic**, InfoConnexions | Instal·lació i manteniment de sistemes, aplicacions i maquinari. |

**Educació:** Curs d'especialització en IA i Big Data (2024–2025) · CFGS en Desenvolupament d'Aplicacions Multiplataforma, DAM (2020–2022) · CFGM en Sistemes Microinformàtics i Xarxes (2017–2019)

**Certificats:** AWS Academy (Fonaments del núvol, Arquitectura del núvol, Enginyeria de dades) · Hugging Face, curs d'agents

**Idiomes:** català (nadiu) · castellà (nadiu) · anglès (nivell professional)

---

## 🚀 En producció: AGC Padel Academy

**Plataforma de reserves i pagaments** full-stack per a [AGC Padel Academy](https://agcpadelacademy.com), una acadèmia de pàdel a Suïssa. Construïda **de principi a final com a MVP** (requisits, model de dades, frontend, backend, pagaments i desplegament) i **en producció amb clients reals** (unes 50 reserves al mes).

> 🔒 El codi font és privat (feina per a un client). Estaré encantat d'explicar l'arquitectura i el codi si ho voleu.

<img src="assets/ca/agc-architecture.svg" alt="Arquitectura d'AGC Padel Academy: frontend React, Supabase, Stripe i Edge Functions" width="100%">

**Què fa**

- Web pública: classes, viatges, torneigs, contacte i condicions legals, totalment responsive
- Reserva de classes i activitats, amb comptes d'usuari (login i gestió del perfil)
- Pagaments en línia amb **Stripe Checkout**, confirmats al servidor mitjançant **webhooks**
- Regles de reserva a la capa de dades: terminis de cancel·lació, neteja de reserves sense pagar i crèdits de classes
- Panell d'administració perquè entrenadors i equip gestionin sessions, disponibilitat i reserves
- Lògica de servidor amb **Supabase Edge Functions** (TypeScript): reserves, webhooks, neteja i formulari de contacte

**Stack:** React 18 · Vite · Tailwind CSS · Radix UI · React Router · Supabase (Auth, Postgres, Storage, Edge Functions) · Stripe

---

## 🧰 Tecnologies i què n'he fet

Resum extret del codi dels meus repositoris (públics i privats). Els projectes privats es descriuen només per tecnologia.

| Àrea | Tecnologies | Per a què les he aplicat |
|---|---|---|
| **🤖 Agents d'IA i LLMs** | Ollama · Qwen 3.5/3.6 · Claude (API i CLI) · APIs compatibles amb OpenAI · LangChain · LangGraph · MCP · Hugging Face | Harness multiagent dirigit per especificacions que escala dels models locals a Claude, amb pressupost de tokens, registre de despesa, registre d'auditoria de les dades enviades a proveïdors remots, telemetria i benchmarks de models; un chatbot multiagent (Flask + LangGraph + Vue) que analitza i instal·la repositoris de GitHub; experiments amb un servidor MCP local. |
| **🧠 Deep learning i NLP** | PyTorch · torchvision · Transformers · Pinecone | Implementació pròpia de xarxes neuronals, classificació d'imatges (dataset de melanoma), models tabulars, LSTM, Transformers i GPT-2, i un pipeline RAG amb base de dades vectorial. |
| **📈 ML clàssic i RL** | scikit-learn · pandas · NumPy · seaborn · Gymnasium · R | Classificació sobre datasets d'Iris, vi i malaltia cardíaca, cerca en laberints (A*), scripts d'estadística en R i un agent DQN (replay buffer, epsilon-greedy) sobre CartPole escrit mòdul a mòdul. |
| **👁️ Visió i àudio** | OpenCV · Ultralytics YOLO · Supervision · wav2vec | Detecció d'objectes i supervisió sobre vídeo, i exploració d'àudio de veu i vocals. |
| **🎨 Frontend** | React 18 · Vite · Tailwind CSS · Radix UI · Vue 3 · Nuxt 3 · Angular · TypeScript | Web de reserves en producció amb React; portfolio SSR ([josafe.dev](https://www.josafe.dev)) amb contingut tipat i i18n català/castellà/anglès; apps Vue 3 + TypeScript; Angular amb RxJS, rutes i tests Karma/Jasmine. |
| **⚙️ Backend i APIs** | Laravel 10/12/13 · Filament · PHP 8.3 · Supabase Edge Functions · Flask · Go · Sanctum | Panell d'administració amb accés per rols mitjançant policies i enums, amb tests PHPUnit; funcions serverless per a reserves i webhooks de Stripe; APIs REST amb Flask i Laravel; serveis en Go en projectes privats. |
| **🗄️ Dades i pagaments** | PostgreSQL · SQLite · SQL · JDBC · Stripe | Esquemes relacionals i migracions, Stripe Checkout confirmat per webhooks i accés a bases de dades des de Java. |
| **📱 Mòbil i escriptori** | Flutter/Dart · Kotlin · Java (Swing/AWT, concurrència, JUnit) · React Native | Dashboard d'administració en Flutter (provider, gràfics, calendari) sobre un backend PHP; apps Android en Kotlin; aplicacions d'escriptori en Java; prova tècnica de React Native + TypeScript. |
| **🚢 DevOps i eines** | Git/GitHub · Docker Compose · certbot · cron · AWS (S3, CloudFront, Route 53) · PowerShell | Tags per fase i worktrees; desplegament amb contenidors, HTTPS i tasques programades en projectes privats; hosting estàtic a AWS; automatització en PowerShell 5.1 i un runner de tests propi. |
| **🧪 Pràctiques d'enginyeria** | Desenvolupament dirigit per especificacions · tests golden i de mutació · telemetria · auditories · mínim privilegi · i18n | Especificacions revisades i aprovades abans del codi, suites de test offline amb tripwire del repositori, límits de despesa que tanquen per defecte, escaneig de secrets abans de cap crida a un model, aprovació humana de cada canvi aplicat a un projecte i informes d'auditoria per fase. |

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

## 🔭 Projecte destacat: [AI-Dev-Harness](https://github.com/Josafe/AI-Dev-Harness)

Entorn multiagent i multimodel per al **desenvolupament dirigit per especificacions (SDD)**. Els models locals (Qwen 3.5 / 3.6 amb Ollama) fan el que poden; **Claude** orquestra, revisa i assumeix els passos massa difícils per a ells. Cada canvi segueix spec → revisió → revisió de la spec → **aprovació humana** → proposta de canvi → **aplicació aprovada per una persona** amb verificació, i res no arriba a un model, a un fitxer o a un proveïdor remot si una regla explícita no ho permet.

<img src="assets/ca/kpi.svg" alt="AI-Dev-Harness en xifres: 422 commits, 2.102 casos de test, 40 suites, 95 informes d'auditoria" width="100%">

<details>
<summary><b>Fases, seguretat, tests, benchmarks i propers passos</b></summary>

### 🧱 Construït fase a fase

Cada fase té una especificació, una revisió aprovada, paquets, una QA final i un tag de git.

| Fase | Què va afegir |
|---|---|
| 0–2 | Correcció de defectes; un registre únic de models, perfils i límits; un motor comú amb pressupost de tokens, reintents i telemetria; calibratge mesurat dels pressupostos de context |
| 3 | Una CLI unificada (`harness.ps1`) amb manifests d'execució, codis de sortida i categories d'error |
| 4 | Integració amb Claude Code: regles de permisos, un hook `PreToolUse`, un subagent revisor de només lectura i una skill de flux de treball |
| 5 | Un agent desenvolupador que escriu **propostes de canvi**, mai fitxers |
| 6 | Aplicació controlada: el propietari aprova cada execució, la proposta es verifica abans de la primera escriptura, amb còpies de seguretat, rollback i registres d'aplicació |
| 7 | **Proveïdors i escalat:** Ollama, APIs compatibles amb OpenAI, l'API d'Anthropic i la CLI de Claude; cadenes de local a remot segons disparadors; un **opt-in** escrit abans que cap dada surti de la màquina, un **registre de despesa que tanca per defecte** i un **registre d'auditoria** del que s'ha enviat i a qui |
| 8 *(en curs)* | **Preparació per a projectes web reals:** una política de fitxers única, tipus de fitxer web, més noms sensibles, un **escaneig de secrets** de cada fitxer de context abans de cap crida a un model, límits configurables i comprovacions en viu dels proveïdors |

### 🔐 Seguretat per disseny

- Els models només reben i retornen text: sense eines ni accés a fitxers. Tot el que produeix un model és un esborrany no fiable.
- Els fitxers sensibles (`.env*`, claus i certificats, `wp-config.php`, estat de Terraform, bases de dades...) no arriben mai a un model; a més, els fitxers de context s'escanegen buscant claus d'API de proveïdors de núvol, pagaments, allotjament de codi i IA, i l'execució s'atura indicant el fitxer i la línia, mai el secret.
- Les crides remotes són opt-in, limitades per execució i per dia, i queden registrades.
- El proveïdor de la CLI de Claude s'executa aïllat (sense eines, hooks, memòria ni instruccions del projecte); si passa el temps límit, es tanca tot el seu arbre de processos.

### 🧪 Tests

- 40 suites en **Windows PowerShell 5.1**, cadascuna en el seu propi procés, executades per `scripts/test-all.ps1`: **2.102 casos, 0 fallits** a l'execució del 9-12-2026 (39 suites offline; una necessita un model real).
- El runner **fa fallar qualsevol suite que modifiqui el repositori** (tripwire) i distingeix `PASS`, `PASS WITH SKIPS` i `FAIL`.
- Prompts golden, transports HTTP i de processos simulats, fixtures i **proves de mutació** de les regles de seguretat clau.
- Comprovació en viu del proveïdor de la CLI de Claude: el cost informat coincideix amb la taula de preus, un temps límit no deixa cap procés orfe i un fitxer d'instruccions "canari" no arriba mai al model.

<img src="assets/ca/tests-per-suite.svg" alt="Casos de test per suite, execució del 9 de desembre de 2026" width="100%">


### 📊 Benchmarks i validació de models

- `scripts/benchmark-models.ps1`: compara models amb N repeticions i en calcula la **mediana** (tokens/s = `eval_count / eval_duration`).
- Validació real de `qwen3.5:9b` i `qwen3.6:35b`: el revisor detecta una spec dolenta de manera consistent (2 de 2 execucions, ~52 s) i s'han documentat els límits de la mostra.
- **Calibratge del pressupost de context** amb 16 prompts reals: `charsPerToken` 3,5 → 4,0 i `reservedOutputTokens` 8192 → 6144, eliminant 7 de 10 falsos avisos de truncament.

<img src="assets/ca/chars-per-token.svg" alt="Caràcters per token mesurats en 16 prompts reals" width="100%">

<img src="assets/ca/generation-speed.svg" alt="Velocitat de generació en tokens per segon de qwen3.5:9b i qwen3.6:35b" width="100%">

> Mostres petites i una sola màquina: són senyals, no benchmarks definitius. El context en català (3,93 car./token) queda per sota del 4,0 configurat, i l'informe ho documenta.

### 🗓️ Ritme de desenvolupament

<img src="assets/ca/commits-timeline.svg" alt="Commits per dia del 17 de novembre al 9 de desembre amb els tags de fase" width="100%">

### 🗺️ Propers passos

1. Tancar la fase 8: límits, avisos de canvis de dependències, comprovacions en viu dels proveïdors HTTP i el protocol del pilot.
2. **Gener de 2027:** un pilot en un projecte web real, amb l'evidència registrada.
3. Després, projectes per a **petites i mitjanes empreses**: modernitzar facturació, reserves i enviaments amb assistència d'IA mesurada i aprovada per una persona.

### 📚 Documentació de l'enginyeria

Cada fase està documentada amb informes d'auditoria independents, que etiqueten què és *FET*, *DECISIÓ*, *SUPOSICIÓ* o *NO VERIFICAT*:

- [Full de ruta de modernització](https://github.com/Josafe/AI-Dev-Harness/blob/master/docs/roadmap/modernization-roadmap.md)
- [Especificació de la fase 8: preparació del pilot](https://github.com/Josafe/AI-Dev-Harness/blob/master/specs/harness-phase-8-pilot-readiness.md)
- [QA final de la fase 7: proveïdors i escalat](https://github.com/Josafe/AI-Dev-Harness/blob/master/docs/audits/2026-12-09-phase7-final-qa.md)
- [Calibratge de la fase 2](https://github.com/Josafe/AI-Dev-Harness/blob/master/docs/audits/2026-11-25-phase2-calibration.md)
- [Validació de models (ronda 2)](https://github.com/Josafe/AI-Dev-Harness/blob/master/docs/audits/2026-11-19-model-validation-2.md)

**Stack:** PowerShell 5.1 · Ollama · Qwen 3.5 / 3.6 · Claude (API i CLI) · APIs compatibles amb OpenAI · Git · Desenvolupament dirigit per especificacions

</details>

---

## 🗂️ Altres projectes

| Projecte | Descripció | Stack |
|---|---|---|
| [SME-Management-Pilot](https://github.com/Josafe/SME-Management-Pilot) | Aplicació modular de gestió per a pimes de serveis | PHP |
| [Portfolio](https://github.com/Josafe/Portfolio) | Portfolio personal amb els projectes desenvolupats | Vue |
| [TFM-Sistema-Chatbot-Multiagent](https://github.com/Josafe/TFM-Sistema-Chatbot-Multiagent) | Chatbot lleuger reentrenat amb sistema multiagent per analitzar, clonar i instal·lar dependències de repositoris de GitHub | Python |
| [AI](https://github.com/Josafe/AI) | Tot el meu progrés en IA: ML clàssic, deep learning, NLP, imatge | Jupyter · Python |
| [TFG-CFGS-DAM](https://github.com/Josafe/TFG-CFGS-DAM) | Control remot de tòtems registrats a la BD | Dart |

<img src="assets/ca/languages.svg" alt="Repos per llenguatge principal" width="100%">

## 📫 Contacte

📍 Barcelona, Catalunya · 🌐 [josafe.dev](https://www.josafe.dev) · 🔗 [LinkedIn](https://www.linkedin.com/in/joan-sabater-ferr%C3%A9-2b4169115/) · 💼 GitHub: [@Josafe](https://github.com/Josafe)
