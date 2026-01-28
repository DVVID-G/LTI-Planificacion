# DOCUMENTACIÓN DE DEFINICIÓN DEL PRODUCTO
## Sistema ATS de Nueva Generación: Collaboration-First, AI-Powered

---

## 1. DESCRIPCIÓN DEL SOFTWARE (ELEVATOR PITCH)

### Versión Ejecutiva

**TalentFlow** es una plataforma de Applicant Tracking System (ATS) de nueva generación diseñada específicamente para resolver la brecha crítica de colaboración entre equipos de HR y hiring managers. A diferencia de soluciones tradicionales (Greenhouse, Lever, Workday) que priorizan la gestión de candidatos, TalentFlow coloca a los **equipos de contratación en el centro**, ofreciendo un espacio de trabajo colaborativo en tiempo real donde recruiter, hiring manager y candidato interactúan de forma sincronizada.

El software combina tres pilares: (1) **Pipeline Intelligence** impulsada por IA (screening automático, matching de candidatos, predicción de retención), (2) **Collaboration Layer** con feedback estructurado asincrónico y alertas en tiempo real, y (3) **Automatización sin fricciones** de tareas repetitivas (scheduling de entrevistas, status updates personalizados, data sync). Está diseñado para equipos de 200-500 empleados que realizan 10-30 contrataciones anuales y buscan reducir Time-to-Hire en 30-40%, mejorar la experiencia del hiring manager, y eliminar 20+ horas de trabajo administrativo por semana.

---

## 2. FUNCIONES PRINCIPALES (CORE FEATURES)

### 2.1 EFICIENCIA HR

#### Pipeline Visual & Job Tracking
- **Descripción:** Dashboard centralizado que muestra estado real de cada posición (requisición, publicación, screening, entrevistas, oferta, inicio) con drilldown granular.
- **Funcionalidad:**
  - Tablero Kanban por etapa de hiring
  - Filtros avanzados: Urgencia, seniority, equipo, skill gaps
  - Predicción automática: "Esta posición tardará X días en cerrarse, skill availability es baja"
  - Histórico: Comparar time-to-hire actual vs promedio de empresa
- **Beneficio:** HR ve bottlenecks en TIEMPO REAL, puede asignar recursos dinámicamente

#### Resume Parsing & Candidate Profile Intelligence
- **Descripción:** Motor NLP advanced que extrae información de resumes con 92%+ accuracy, estructura datos automáticamente.
- **Funcionalidad:**
  - Parsing multi-idioma (soporte LatAm desde MVP)
  - Extracción de skills con nivel de proficiency inferido (Senior, Mid, Junior)
  - Timeline reconstruction: Experiencia laboral parsed, gaps detectados
  - Equivalency matcher: "Java + C++ skills == Good fit for Python role"
  - Red flags automáticas: Frequent job-hopping, unexplained gaps, credentials mismatch
- **Beneficio:** 75% ↓ en tiempo de screening manual, 0% de buenos candidatos perdidos por parsing

#### Search & Boolean Query Builder (Sourcing Assistant)
- **Descripción:** Herramienta de búsqueda inteligente para encontrar candidatos internos + externos (LinkedIn integration planned).
- **Funcionalidad:**
  - Query builder visual para usuarios no-técnicos
  - Saved searches + alerts automáticas cuando candidatos matchean criteria
  - Source tracking: De dónde vinieron (referral, LinkedIn, job board, internal)
  - Talent pool segmentation: "Top performers with mobility", "High-risk attrition"
- **Beneficio:** Internal mobility discovery (oportunidad Blue Ocean)

#### Smart Job Description Generator & Customization
- **Descripción:** IA genera JDs siguiendo best practices y sin sesgos de lenguaje.
- **Funcionalidad:**
  - Template library: Tech, Sales, Ops, Support (pre-trained)
  - Generative AI draft: Input role + level → draft JD in 2 min
  - Bias checker: Scan de lenguaje excesivamente gendered, age-coded, discriminatory
  - Internal vs External version: Auto-generate internal mobility JD
  - Skills mapper: Linked a internal skills taxonomy
- **Beneficio:** 50% ↓ JD creation time, compliance automática

---

### 2.2 COLABORACIÓN EN TIEMPO REAL

#### Hiring Manager Command Center
- **Descripción:** Dashboard personalizado para hiring managers (NON-recruiters) que muestra solo información accionable.
- **Funcionalidad:**
  - Candidate pipeline for MY positions (no noise)
  - Action items: Feedback pending, interviews to conduct, decisions needed
  - Candidate dossier: Summary, interview history, scoring, talking points
  - Progress tracker: "Top 3 candidates, why we like them, next steps"
  - Quick actions: Approve interview, give feedback (2-min form), extend offer
- **Beneficio:** Hiring managers ACTUALLY USE el sistema (vs evitar ATS = email hiring)

#### Integrated Feedback & Decision Workflow
- **Descripción:** Sistema estructurado pero asincrónico para capturar feedback de entrevistas sin fricción.
- **Funcionalidad:**
  - Post-interview feedback form: 2 min max, structured (strengths, gaps, recommendation)
  - Emotion detection (future): Analyze tone in feedback, flag overly subjective comments
  - Feedback aggregation: Todos los evaluadores score, resume consolidated view
  - Decision gates: "Proceeder si 2/3 evaluadores vote sí" (customizable)
  - Bias alerts: "This evaluator rates women 15% lower historically" (coaching)
  - Thread conversations: Managers can comment async without derailing workflow
- **Beneficio:** 60% ↓ feedback collection time, decisiones objectivas, no delays

#### @Mentions & Real-Time Notifications
- **Descripción:** Sistema de alertas contextual que reemplaza email chains por notificaciones in-app.
- **Funcionalidad:**
  - @hiring_manager_name "John, I need your feedback on Maria by EOD"
  - Real-time notifications: Ne alert per action (interview scheduled, feedback given, decision made)
  - Custom alert rules: "Alert me if candidate receives 2 rejections" (stay engaged)
  - Slack/Teams integration: Opcionalmente push key updates a chat platforms
  - Do Not Disturb mode: Managers pueden silence durante reuniones/vacaciones
- **Beneficio:** Feedback loops de 7 días → 1 día, candidatos no caen en limbo

#### Collaborative Interview Notes & Playback
- **Descripción:** Captura inteligente de notes de entrevistas, con transcripción futura (phase 2).
- **Funcionalidad:**
  - Shared note canvas: Interviewer + observer pueden anotar en paralelo
  - Interview rubric guide: Pre-populated competencies a evaluar (customizable)
  - AI-assisted summaries (future): Auto-generate 30-second summary de 60-min interview
  - Sentiment analysis (future): Flag if candidate tone shifted negative mid-interview
  - Recording + transcription (future, with consent): Replay key moments, ensure nothing lost
- **Beneficio:** Notas consistentes, nothing lost in email threads, faster decision-making

---

### 2.3 AUTOMATIZACIÓN

#### Smart Interview Scheduling (Calendar Magic)
- **Descripción:** IA orchestra scheduling de entrevistas sin back-and-forth de emails (acta #2 time sink).
- **Funcionalidad:**
  - Calendar sync: Lee disponibilidad de hiring managers + candidato automáticamente
  - Conflict resolution: Sugiere 3 slots optimal que funcionan para todos
  - Timezone intelligence: Detects y calcula zonas automáticamente (critical LatAm/global)
  - Buffer time: Respecta preferencias (ej. no back-to-back interviews)
  - Reminder system: Automated reminders 24h + 1h antes, con Zoom link
  - Rescheduling: Candidate cancela → system suggests alternatives, intent preservation
  - Analytics: Tracks qué times tienen highest show-up rates
- **Beneficio:** 38% de recruiter time salvado, 99% reduction en scheduling emails

#### Automated Status Updates & Candidate Communication
- **Descripción:** Comunicación personalizada automática sin perder el toque humano.
- **Funcionalidad:**
  - Template library: Pre-written status updates (professional, warm), customizable
  - Triggered automation: Interview scheduled → "Your interview is X with Y, tips inside"
  - Rejection emails: Warm, personal rejection (no "we decided to go another direction")
  - Offer automation: Conditional logic para timing (no premature, no delayed)
  - Two-way SMS: Candidatos pueden responder por SMS para confirmación
  - Feedback sharing (optional): Share interview feedback con candidate (coaching angle)
  - "Apply to similar roles": Si rechazo, system suggests relevant open positions
- **Beneficio:** Candidate experience ↑ 50%, no más "ghosting" por ATS, referral rate ↑ 30%

#### Interview Prep Content Delivery
- **Descripción:** Automated content delivery que prepara candidatos para éxito.
- **Funcionalidad:**
  - Role overview: Auto-populated del JD, key responsibilities
  - Meet the team: Thumbnails + short bios de interviewer(s)
  - Company culture content: Curated videos, values, "day in the life"
  - Interview format guide: "You'll have 3x 30-min technical screens + culture convo"
  - Pre-interview checklist: Tech setup (camera, mic), environment prep
  - Lightweight assessment (optional): Self-timed skill check, not scored, just practice
- **Beneficio:** Candidate confidence ↑, no-show rate ↓, hire quality ↑ (candidates self-select)

#### Requisition & Budget Management
- **Descripción:** Automatiza flujo de requisición linking hiring plan a budget, compliance.
- **Funcionalidad:**
  - Requisition request form: Manager solicita nueva posición, sistema tracks approvals
  - Budget impact: Auto-calculates salary range, benefits cost, approval hierarchy
  - Approved requisition → JD generation triggered, publishing automation initiated
  - Compliance checks: "This team is underrepresented in diversity targets" (flag for strategic hiring)
  - Headcount tracking: Real-time view of authorized vs filled vs in-process
- **Beneficio:** Finance + HR aligned, no rogue hiring, strategic workforce planning possible

---

### 2.4 ASISTENCIA DE IA

#### Candidate Scoring & Compatibility Engine
- **Descripción:** IA machine learning que predice job fit (technical + cultural), mejorando con datos históricos.
- **Funcionalidad:**
  - Initial screen score: Resume parsed against job requirements → 0-100 score
  - Weighted factors: Skills match (40%), experience level (30%), culture indicators (20%), other (10%)
  - Historical calibration: "In OUR company, candidates with X scores succeed 78% of the time"
  - Skill equivalency: "No Python, but Go + Rust = equivalent 85%" (domain-specific logic)
  - Red flags: Overqualified (attrition risk), massive salary expectations, red flags in feedback
  - Bias monitoring: Gender/demographic parity in scores reviewed monthly
- **Beneficio:** Reduce bad hires 30%, no bias-driven score spread, data-driven filtering

#### Interview Question Generator & Guidance
- **Descripción:** IA sugiere relevant interview questions basadas en rol, level, y company data.
- **Funcionalidad:**
  - Question bank: 500+ pre-written questions, organized by competency (leadership, technical, culture)
  - Prompt generation: Input "Senior Full-Stack" → system suggests 8 questions (behavioral + technical)
  - Customization: Manager puede tweakear, add company-specific scenarios
  - Diversity of question types: Avoid always asking same questions (reduces bias)
  - Rubric pre-population: Suggested scoring criteria para cada question
  - Recording: After interview, link question asked → feedback to it
- **Beneficio:** Consistent hiring standards, structured interviews reduce bias, faster prep

#### Skill Gap Analysis & Internal Mobility Matching
- **Descripción:** Análisis de skills que conecta hiring pipeline con talento interno, opportunity Blue Ocean.
- **Funcionalidad:**
  - Skills taxonomy: Internal mapping de all employee skills, proficiency levels, years experience
  - Job requirement matching: "This role needs 3 skills, internal talent has 2/3"
  - Gap analysis: "If we hire Maria internally, she needs 3 weeks upskilling in X"
  - Succession planning: "These 5 internal candidates can fill this role in 6 months"
  - Development path suggestion: "Maria, here's path to Principal Engineer" (retention tool)
  - Internal mobility prioritization: Post role internally FIRST, with visibility to upskilling options
  - Talent marketplace (future): "Browse opportunities matching your skill growth path"
- **Beneficio:** 3x ROI vs external hiring, retention ↑ 25%, cost-per-hire ↓ 60%

#### Predictive Hiring & Early Attrition Warning
- **Descripción:** Modelo predictivo que identifica risk of early departure, enabling proactive retention plans.
- **Funcionalidad:**
  - Historical success cohorts: "Hires similar a TOP PERFORMERS en first 6 months" (predictive)
  - Red flags in profile: "Candidate has rotated jobs every 18 months" (flight risk)
  - Onboarding tracking: First 30 days indicators (engagement, learning speed, culture fit)
  - Early warning: "New hire showing disengagement patterns" → trigger manager checkin
  - Retention plan automation: "High-risk hires get assigned mentor, 1-1s, quarterly check-ins"
  - Comparative analysis: "This hire profile similar to John (stayed 5 years) vs Sarah (left 6 months)"
- **Beneficio:** Reduce new-hire attrition 30-40%, save 6-figure costs per bad exit

#### Generative AI: Job Descriptions, Rejection Emails, Offer Letters
- **Descripción:** AI asistant que drafts key communication, reducing writing burden.
- **Funcionalidad:**
  - JD generation: Input role + level → draft, human review + customize
  - Rejection emails: Different templates para each stage (rejected at initial screen vs final round)
  - Offer letter drafting: Input salary, start date → professional offer letter
  - Feedback synthesis: AI reads all interview feedback → generates executive summary
  - Email tone analyzer: Check draft emails para tone (avoid too cold, overly casual)
- **Beneficio:** 50% ↓ administrative writing, consistency in communications, faster turnaround

#### Compensation Intelligence (Future Phase 2)
- **Descripción:** IA que contextualiza offer expectations, predicts acceptance likelihood.
- **Funcionalidad:**
  - Market data integration: Salary benchmarks por role/level/geography
  - Predictive acceptance: "At $85k, 72% candidates accept; at $75k, 40%" (internal data)
  - Competitor offer intelligence: "Similar candidates getting $90-100k elsewhere" (market signals)
  - Equity modeling: "This total comp package competitive for 90th percentile"
- **Beneficio:** Reduce counter-offer negotiation time, higher acceptance rates, fair compensation

---

## 3. VENTAJAS COMPETITIVAS

### Diferenciador #1: Hiring Manager-Centric Design (Vs Recruiter-Centric)

**Problem Solved:**
- Current ATS platforms (Greenhouse, Lever, Workday) priorizan recruiter experience
- Hiring managers, who ARE el bottleneck de feedback, encuentran ATSs cumbersome
- Resultado: Hiring managers evitan sistema, comunican vía email/Slack, creando silos

**TalentFlow Solution:**
- Manager dashboard diseñado específicamente para acción rápida, no data exploration
- Action-first UI: "Feedback pending" list, "Interviews I need to conduct", "Decisions waiting for me"
- 2-min feedback forms, no essays, pre-structured competencies
- Real-time alerts (no checking dashboard) via Slack/email para decisiones críticas
- Manager education: Coaching en feedback quality, bias detection, decision rigor

**Competitive Impact:**
- 30-50% ↓ feedback loops (7 days → 24-48 hours) vs Greenhouse
- Manager adoption 80%+ vs 40% industry average (per Phenom 2026 report)
- HR can actually forecast time-to-hire accurately (managers engaged)

---

### Diferenciador #2: Collaboration Layer (Real-Time Feedback + Async Alignment)

**Problem Solved:**
- 70% de hiring failures due to HR-Manager misalignment, delayed feedback
- Feedback lives in email threads, gets lost
- No structured way to resolve disagreements (e.g., one manager loves candidate, other rejects)

**TalentFlow Solution:**
- Integrated collaboration canvas por candidato: HR + Managers + Interviewers see same info
- Structured async feedback: Each evaluator inputs independently, consolidated view prevents groupthink
- Decision gates: "Proceeder si 2/3 managers agree" (clear rules, no politics)
- Bias alerts: "Evaluator X rates women 15% lower historically" (transparency enables coaching)
- Comment threads: Managers can discuss async without derailing workflow

**Competitive Impact:**
- First mainstream ATS con collaboration layer (Greenhouse, Lever, Workday = info silos)
- Time-to-decision ↓ 40% vs current manual processes
- Decisiones más justas + documentadas (compliance benefit)

---

### Diferenciador #3: SMB-First Product Design + Affordable Pricing

**Problem Solved:**
- 90% of SMBs underserved (Greenhouse, Lever too complex/expensive)
- Traditional ATS require months to set up, deep IT involvement
- SMBs want simplicity + rapid deployment, not enterprise features

**TalentFlow Solution:**
- Zero-config setup: Deploy in days, not months
- Pre-built workflows: Tech hiring, Sales hiring, Operations (no custom config needed)
- Generous free tier: 1 open role, 3 active candidates free (try-before-buy)
- Transparent pricing: $50-100 per employee/month (vs Greenhouse $100-200+ enterprise deals)
- Self-serve onboarding: Video walkthroughs, templates, best practices built-in
- Phased feature adoption: Start with basic, grow into advanced AI features as company scales

**Competitive Impact:**
- Capture 15-20% of $6.07B market (underserved SMB segment)
- 30% gross margins possible vs Greenhouse 60%+ (scale via volume, not premium pricing)
- Viral growth potential (SMBs talk to each other, high NPS expected)

---