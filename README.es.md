🌐 [English](README.md) · [Català](README.ca.md) · **Español**

# ¡Hola, soy Joan!

Desarrollador full-stack e ingeniero de sistemas de IA de **Barcelona**, con experiencia profesional desde 2022 construyendo plataformas web y sistemas backend (Laravel, Vue, React, Go, AWS) y una especialización en **IA y Big Data**. Me interesa especialmente la **IA aplicada al desarrollo de software**: agentes, modelos locales, desarrollo dirigido por especificaciones y, sobre todo, **medir** qué funciona de verdad.

> 🟢 **Abierto a oportunidades:** roles de Full-Stack Developer · Barcelona (híbrido) o en remoto.

## 🎯 Qué puedo aportar

- **Entrega de punta a punta:** llevo los productos de los requisitos a producción. AGC Padel Academy (reservas y pagos con Stripe) está en directo con usuarios reales (unas 50 reservas al mes).
- **Integraciones y datos:** lideré la migración de una aplicación de datos interna al ERP de una empresa, y he trabajado como administrador de bases de datos en sistemas multinacionales.
- **IA medida, no supuesta:** un harness de desarrollo multiagente y multiproveedor (LLMs locales y Claude) con 2.102 casos de test offline en 40 suites, pruebas de mutación de las reglas de seguridad y 95 informes de auditoría escritos.

## 💼 Experiencia

| Periodo | Rol | Qué hice |
|---|---|---|
| Dic 2024 – Oct 2026 | **Ingeniero de software Full-Stack**, NessunDorma Group | Aplicaciones web y API REST con PHP, Laravel, Vue.js, TypeScript y Go; lideré la migración de una aplicación de datos interna al ERP de la empresa; plataforma interna de automatización de presentaciones en tiempo real (sincronización, PDF, QR) y herramientas de registro y automatización en Go. |
| Oct 2025 – hoy | **Freelance**: AGC Padel Academy | Plataforma de reservas y pagos en producción para una academia deportiva en Suiza (React, Supabase, Stripe), con unas 50 reservas al mes. |
| Oct 2023 – Mar 2024 | **Administrador de bases de datos**, Rehau S.A. | Mantenimiento de bases de datos multinacionales (España / Portugal), permisos de usuario y datos del ERP. |
| Ene 2022 – Jun 2023 | **Desarrollador multiplataforma**, Dokuos | Software interactivo para tótems digitales (Node.js, PHP, Flutter, Dart, MySQL), mantenimiento remoto de software y gestión de backend y bases de datos. |
| Feb – Jul 2019 | **Técnico informático**, InfoConnexions | Instalación y mantenimiento de sistemas, aplicaciones y hardware. |

**Estudios:** Curso de especialización en IA y Big Data (2024–2025) · CFGS en Desarrollo de Aplicaciones Multiplataforma, DAM (2020–2022) · CFGM en Sistemas Microinformáticos y Redes (2017–2019)

**Certificaciones:** AWS Academy (Cloud Foundations, Cloud Architecting, Data Engineering) · Hugging Face, curso de agentes

**Idiomas:** catalán (nativo) · castellano (nativo) · inglés (nivel profesional)

---

## 🚀 En producción: AGC Padel Academy

**Plataforma de reservas y pagos** full-stack para [AGC Padel Academy](https://agcpadelacademy.com), una academia de pádel en Suiza. Construida **de principio a fin como MVP** (requisitos, modelo de datos, frontend, backend, pagos y despliegue) y **en producción con clientes reales** (unas 50 reservas al mes).

> 🔒 El código fuente es privado (trabajo para un cliente). Estaré encantado de explicar la arquitectura y el código si lo deseas.

<img src="assets/es/agc-architecture.svg" alt="Arquitectura de AGC Padel Academy: frontend React, Supabase, Stripe y Edge Functions" width="100%">

**Qué hace**

- Web pública: clases, viajes, torneos, contacto y condiciones legales, totalmente responsive
- Reserva de clases y actividades, con cuentas de usuario (login y gestión del perfil)
- Pagos online con **Stripe Checkout**, confirmados en el servidor mediante **webhooks**
- Reglas de reserva en la capa de datos: plazos de cancelación, limpieza de reservas sin pagar y créditos de clases
- Panel de administración para que entrenadores y equipo gestionen sesiones, disponibilidad y reservas
- Lógica de servidor con **Supabase Edge Functions** (TypeScript): reservas, webhooks, limpieza y formulario de contacto

**Stack:** React 18 · Vite · Tailwind CSS · Radix UI · React Router · Supabase (Auth, Postgres, Storage, Edge Functions) · Stripe

---

## 🧰 Tecnologías y qué he hecho con ellas

Resumen extraído del código de mis repositorios (públicos y privados). Los proyectos privados se describen solo por tecnología.

| Área | Tecnologías | Para qué las he aplicado |
|---|---|---|
| **🤖 Agentes de IA y LLMs** | Ollama · Qwen 3.5/3.6 · Claude (API y CLI) · APIs compatibles con OpenAI · LangChain · LangGraph · MCP · Hugging Face | Harness multiagente dirigido por especificaciones que escala de los modelos locales a Claude, con presupuesto de tokens, registro de gasto, registro de auditoría de los datos enviados a proveedores remotos, telemetría y benchmarks de modelos; un chatbot multiagente (Flask + LangGraph + Vue) que analiza e instala repositorios de GitHub; experimentos con un servidor MCP local. |
| **🧠 Deep learning y NLP** | PyTorch · torchvision · Transformers · Pinecone | Implementación propia de redes neuronales, clasificación de imágenes (dataset de melanoma), modelos tabulares, LSTM, Transformers y GPT-2, y un pipeline RAG con base de datos vectorial. |
| **📈 ML clásico y RL** | scikit-learn · pandas · NumPy · seaborn · Gymnasium · R | Clasificación sobre datasets de Iris, vino y enfermedad cardíaca, búsqueda en laberintos (A*), scripts de estadística en R y un agente DQN (replay buffer, epsilon-greedy) sobre CartPole escrito módulo a módulo. |
| **👁️ Visión y audio** | OpenCV · Ultralytics YOLO · Supervision · wav2vec | Detección de objetos y supervisión sobre vídeo, y exploración de audio de voz y vocales. |
| **🎨 Frontend** | React 18 · Vite · Tailwind CSS · Radix UI · Vue 3 · Nuxt 3 · Angular · TypeScript | Web de reservas en producción con React; portfolio SSR ([josafe.dev](https://www.josafe.dev)) con contenido tipado e i18n catalán/castellano/inglés; apps Vue 3 + TypeScript; Angular con RxJS, rutas y tests Karma/Jasmine. |
| **⚙️ Backend y APIs** | Laravel 10/12/13 · Filament · PHP 8.3 · Supabase Edge Functions · Flask · Go · Sanctum | Panel de administración con acceso por roles mediante policies y enums, con tests PHPUnit; funciones serverless para reservas y webhooks de Stripe; APIs REST con Flask y Laravel; servicios en Go en proyectos privados. |
| **🗄️ Datos y pagos** | PostgreSQL · SQLite · SQL · JDBC · Stripe | Esquemas relacionales y migraciones, Stripe Checkout confirmado por webhooks y acceso a bases de datos desde Java. |
| **📱 Móvil y escritorio** | Flutter/Dart · Kotlin · Java (Swing/AWT, concurrencia, JUnit) · React Native | Dashboard de administración en Flutter (provider, gráficos, calendario) sobre un backend PHP; apps Android en Kotlin; aplicaciones de escritorio en Java; prueba técnica de React Native + TypeScript. |
| **🚢 DevOps y herramientas** | Git/GitHub · Docker Compose · certbot · cron · AWS (S3, CloudFront, Route 53) · PowerShell | Tags por fase y worktrees; despliegue con contenedores, HTTPS y tareas programadas en proyectos privados; hosting estático en AWS; automatización en PowerShell 5.1 y un runner de tests propio. |
| **🧪 Prácticas de ingeniería** | Desarrollo dirigido por especificaciones · tests golden y de mutación · telemetría · auditorías · mínimo privilegio · i18n | Especificaciones revisadas y aprobadas antes del código, suites de test offline con tripwire del repositorio, límites de gasto que cierran por defecto, escaneo de secretos antes de cualquier llamada a un modelo, aprobación humana de cada cambio aplicado a un proyecto e informes de auditoría por fase. |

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

## 🔭 Proyecto destacado: [AI-Dev-Harness](https://github.com/Josafe/AI-Dev-Harness)

Entorno multiagente y multimodelo para el **desarrollo dirigido por especificaciones (SDD)**. Los modelos locales (Qwen 3.5 / 3.6 con Ollama) hacen lo que pueden; **Claude** orquesta, revisa y asume los pasos demasiado difíciles para ellos. Cada cambio sigue spec → revisión → revisión de la spec → **aprobación humana** → propuesta de cambio → **aplicación aprobada por una persona** con verificación, y nada llega a un modelo, a un fichero o a un proveedor remoto si una regla explícita no lo permite.

<img src="assets/es/kpi.svg" alt="AI-Dev-Harness en cifras: 422 commits, 2.102 casos de test, 40 suites, 95 informes de auditoría" width="100%">

<details>
<summary><b>Fases, seguridad, tests, benchmarks y próximos pasos</b></summary>

### 🧱 Construido fase a fase

Cada fase tiene una especificación, una revisión aprobada, paquetes, una QA final y un tag de git.

| Fase | Qué añadió |
|---|---|
| 0–2 | Corrección de defectos; un registro único de modelos, perfiles y límites; un motor común con presupuesto de tokens, reintentos y telemetría; calibración medida de los presupuestos de contexto |
| 3 | Una CLI unificada (`harness.ps1`) con manifiestos de ejecución, códigos de salida y categorías de error |
| 4 | Integración con Claude Code: reglas de permisos, un hook `PreToolUse`, un subagente revisor de solo lectura y una skill de flujo de trabajo |
| 5 | Un agente desarrollador que escribe **propuestas de cambio**, nunca ficheros |
| 6 | Aplicación controlada: el propietario aprueba cada ejecución, la propuesta se verifica antes de la primera escritura, con copias de seguridad, rollback y registros de aplicación |
| 7 | **Proveedores y escalado:** Ollama, APIs compatibles con OpenAI, la API de Anthropic y la CLI de Claude; cadenas de local a remoto según disparadores; un **opt-in** escrito antes de que ningún dato salga de la máquina, un **registro de gasto que cierra por defecto** y un **registro de auditoría** de lo enviado y a quién |
| 8 *(en curso)* | **Preparación para proyectos web reales:** una política de ficheros única, tipos de fichero web, más nombres sensibles, un **escaneo de secretos** de cada fichero de contexto antes de cualquier llamada a un modelo, límites configurables y comprobaciones en vivo de los proveedores |

### 🔐 Seguridad por diseño

- Los modelos solo reciben y devuelven texto: sin herramientas ni acceso a ficheros. Todo lo que produce un modelo es un borrador no fiable.
- Los ficheros sensibles (`.env*`, claves y certificados, `wp-config.php`, estado de Terraform, bases de datos...) nunca llegan a un modelo; además, los ficheros de contexto se escanean buscando claves de API de proveedores de nube, pagos, alojamiento de código e IA, y la ejecución se detiene indicando el fichero y la línea, nunca el secreto.
- Las llamadas remotas son opt-in, limitadas por ejecución y por día, y quedan registradas.
- El proveedor de la CLI de Claude se ejecuta aislado (sin herramientas, hooks, memoria ni instrucciones del proyecto); si se agota el tiempo, se cierra todo su árbol de procesos.

### 🧪 Tests

- 40 suites en **Windows PowerShell 5.1**, cada una en su propio proceso, ejecutadas por `scripts/test-all.ps1`: **2.102 casos, 0 fallidos** en la ejecución del 9-12-2026 (39 suites offline; una necesita un modelo real).
- El runner **hace fallar cualquier suite que modifique el repositorio** (tripwire) y distingue `PASS`, `PASS WITH SKIPS` y `FAIL`.
- Prompts golden, transportes HTTP y de procesos simulados, fixtures y **pruebas de mutación** de las reglas de seguridad clave.
- Comprobación en vivo del proveedor de la CLI de Claude: el coste informado coincide con la tabla de precios, un tiempo límite no deja ningún proceso huérfano y un fichero de instrucciones "canario" nunca llega al modelo.

<img src="assets/es/tests-per-suite.svg" alt="Casos de test por suite, ejecución del 9 de diciembre de 2026" width="100%">


### 📊 Benchmarks y validación de modelos

- `scripts/benchmark-models.ps1`: compara modelos con N repeticiones y calcula la **mediana** (tokens/s = `eval_count / eval_duration`).
- Validación real de `qwen3.5:9b` y `qwen3.6:35b`: el revisor detecta una spec mala de forma consistente (2 de 2 ejecuciones, ~52 s) y se han documentado los límites de la muestra.
- **Calibración del presupuesto de contexto** con 16 prompts reales: `charsPerToken` 3,5 → 4,0 y `reservedOutputTokens` 8192 → 6144, eliminando 7 de 10 falsos avisos de truncamiento.

<img src="assets/es/chars-per-token.svg" alt="Caracteres por token medidos en 16 prompts reales" width="100%">

<img src="assets/es/generation-speed.svg" alt="Velocidad de generación en tokens por segundo de qwen3.5:9b y qwen3.6:35b" width="100%">

> Muestras pequeñas y una sola máquina: son señales, no benchmarks definitivos. El contexto en catalán (3,93 car./token) queda por debajo del 4,0 configurado, y el informe lo documenta.

### 🗓️ Ritmo de desarrollo

<img src="assets/es/commits-timeline.svg" alt="Commits por día del 17 de noviembre al 9 de diciembre con los tags de fase" width="100%">

### 🗺️ Próximos pasos

1. Cerrar la fase 8: límites, avisos de cambios de dependencias, comprobaciones en vivo de los proveedores HTTP y el protocolo del piloto.
2. **Enero de 2027:** un piloto en un proyecto web real, con la evidencia registrada.
3. Después, proyectos para **pequeñas y medianas empresas**: modernizar facturación, reservas y envíos con asistencia de IA medida y aprobada por una persona.

### 📚 Documentación de la ingeniería

Cada fase está documentada con informes de auditoría independientes, que etiquetan qué es *HECHO*, *DECISIÓN*, *SUPOSICIÓN* o *NO VERIFICADO*:

- [Hoja de ruta de modernización](https://github.com/Josafe/AI-Dev-Harness/blob/master/docs/roadmap/modernization-roadmap.md)
- [Especificación de la fase 8: preparación del piloto](https://github.com/Josafe/AI-Dev-Harness/blob/master/specs/harness-phase-8-pilot-readiness.md)
- [QA final de la fase 7: proveedores y escalado](https://github.com/Josafe/AI-Dev-Harness/blob/master/docs/audits/2026-12-09-phase7-final-qa.md)
- [Calibración de la fase 2](https://github.com/Josafe/AI-Dev-Harness/blob/master/docs/audits/2026-11-25-phase2-calibration.md)
- [Validación de modelos (ronda 2)](https://github.com/Josafe/AI-Dev-Harness/blob/master/docs/audits/2026-11-19-model-validation-2.md)

**Stack:** PowerShell 5.1 · Ollama · Qwen 3.5 / 3.6 · Claude (API y CLI) · APIs compatibles con OpenAI · Git · Desarrollo dirigido por especificaciones

</details>

---

## 🗂️ Otros proyectos

| Proyecto | Descripción | Stack |
|---|---|---|
| [SME-Management-Pilot](https://github.com/Josafe/SME-Management-Pilot) | Aplicación modular de gestión para pymes de servicios | PHP |
| [Portfolio](https://github.com/Josafe/Portfolio) | Portfolio personal con los proyectos desarrollados | Vue |
| [TFM-Sistema-Chatbot-Multiagent](https://github.com/Josafe/TFM-Sistema-Chatbot-Multiagent) | Chatbot ligero reentrenado con sistema multiagente para analizar, clonar e instalar dependencias de repositorios de GitHub | Python |
| [AI](https://github.com/Josafe/AI) | Todo mi progreso en IA: ML clásico, deep learning, NLP, imagen | Jupyter · Python |
| [TFG-CFGS-DAM](https://github.com/Josafe/TFG-CFGS-DAM) | Control remoto de tótems registrados en la BD | Dart |

<img src="assets/es/languages.svg" alt="Repos por lenguaje principal" width="100%">

## 📫 Contacto

📍 Barcelona, Cataluña · 🌐 [josafe.dev](https://www.josafe.dev) · 🔗 [LinkedIn](https://www.linkedin.com/in/joan-sabater-ferr%C3%A9-2b4169115/) · 💼 GitHub: [@Josafe](https://github.com/Josafe)
