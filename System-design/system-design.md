# Diseño del Sistema - TalentFlow ATS

---

## 1. Estrategia de Arquitectura

Se propone una arquitectura modular basada en servicios (microservicios ligeros), orquestados de forma event-driven, pero arrancando con un "monolito modular + servicios especializados" para equilibrar velocidad de desarrollo y escalabilidad.

**La idea es:**

- Un **Core API Service** relativamente monolítico (dominio ATS: usuarios, vacantes, aplicaciones, entrevistas, comentarios).
- **Servicios especializados** desacoplados por eventos para:
  - IA / Matching / Embeddings.
  - Notificaciones y Real-time (WebSockets).
  - Automatización / Workflow Engine.
- Un **Event Bus** central (Kafka/RabbitMQ/NATS) para disparar flujos asíncronos (parsing de CV, matching, triggers de reglas) sin bloquear al usuario.

**Ventajas:**

- **Velocidad inicial:** Un solo Core API simplifica el deployment y el modelado de dominio (ideal para equipo chico/mediano).
- **Escalabilidad selectiva:** Podemos escalar horizontalmente el Core API y, de forma independiente, los AI Workers o el Notification Service según la carga específica.
- **Event-Driven:** Todo lo costoso (IA, envíos masivos de notificaciones, workflows complejos) se ejecuta como jobs asíncronos disparados por eventos de dominio (`ApplicationCreated`, `ScoreUpdated`, `InterviewScheduled`, etc.).

---

## 2. Stack Tecnológico

### Frontend

- **Next.js (React) + TypeScript + TailwindCSS**
  - SSR/SSG para páginas públicas (career site) y buena DX.
  - React/TS para UI rica (pipeline, tableros) y colaboración en vivo.
  - TailwindCSS para velocidad de maquetación y consistencia visual.

### Backend (Core API + servicios internos)

- **Node.js (NestJS)**
  - Para un equipo full JS: NestJS (arquitectura modular, DI, validación, WebSockets opcional).
- **Estilo:** REST + Webhooks internos, con eventos en un Message Broker. Para IA se pueden exponer endpoints internos de orquestación.

### Base de Datos

- **SQL transaccional:**
  - PostgreSQL como DB principal para entidades core (User, Candidate, JobOpening, Application, Interview, WorkflowRule, etc.).
- **Vector / búsqueda semántica:**
  - Vector DB: Qdrant / Pinecone / Weaviate, para embeddings de candidatos y vacantes, con filtros por ubicación, seniority, etc.
  - Opcional / complementario: OpenSearch/Elasticsearch para full-text y filtros rápidos sobre descripciones, notas y actividad.

### Infraestructura de IA

- **Inference/Orchestration:**
  - OpenAI API / Anthropic / HuggingFace Inference para parsing semántico, resumen de feedback, generación de JD, etc.
  - LangChain / LlamaIndex o una capa propia minimalista para orquestar prompts, tool calls y retrieval sobre Vector DB.
- **Workers asíncronos:**
  - Celery + RabbitMQ (si Python) o BullMQ / NestJS Queues + Redis/RabbitMQ (si Node.js) para procesamiento en segundo plano de:
    - Parsing CV.
    - Cálculo de embeddings y matching.
    - Generación de resúmenes / explicaciones.
- **Scheduler / Orchestrator:**
  - Opcional: Airflow/Prefect para jobs batch (reentrenamiento, recalcular embeddings, limpieza).

### Real-Time / Colaboración

- WebSockets para comentarios, actualización de pipelines, estado de entrevistas, alertas de IA.
- Socket.io (sobre Node) o native WebSockets detrás de un gateway.
- Escalado horizontal con Redis Pub/Sub o NATS para broadcast entre instancias.

### Mensajería / Event Bus

- **RabbitMQ / NATS / Kafka**
  - Para colas de jobs de IA y workflows y como event bus de dominio (`application.created`, `ai.analysis.completed`, `workflow.rule.fired`).

### Storage de archivos

- **Object Storage tipo S3** (AWS S3 / GCS / MinIO)
  - Guarda CVs originales (PDF/Docx), adjuntos de candidatos y exportables.

---

## 3. Componentes Principales del Sistema

### 3.1. API Gateway / Load Balancer

**Responsabilidades:**

- Terminación TLS y balanceo de carga HTTP/WebSocket.
- Autenticación básica (JWT/OIDC) y enrutamiento hacia Core API y Notification Service.

**Tecnologías:**

- NGINX / AWS ALB / API Gateway.

### 3.2. Core Service (ATS Core API)

Responsable del dominio principal:

**Gestión de:**

- Usuarios, roles, permisos.
- Candidatos, vacantes, aplicaciones, entrevistas.
- Comentarios y feedback.

**Exposición de:**

- APIs REST/GraphQL para el frontend.
- Webhooks (por ejemplo para integraciones con job boards).

**Event-driven:**

- Publica eventos en el Event Bus cuando ocurren cambios relevantes:
  - `candidate.created`
  - `application.created`
  - `application.stage_changed`
  - `interview.scheduled`
  - `ai.score.updated` (cuando recibe actualización de AI Worker)
- Persistencia en PostgreSQL y en la Vector DB (cuando se crean/actualizan candidatos y jobs).

### 3.3. Notification Service (Real-Time + Async Alerts)

- Mantiene conexiones WebSocket con navegadores y envía:
  - Actualizaciones de pipeline en tiempo real.
  - Nuevos comentarios y @mentions.
  - Estado de tareas de IA ("CV analizado", "score actualizado").
- **Suscrito al Event Bus:**
  - Consume eventos tipo `comment.created`, `ai.analysis.completed`, `interview.scheduled` y los transforma en mensajes WebSocket / emails / Slack.
- Puede incluir:
  - Integración con Slack / MS Teams para notificaciones de hiring manager.

### 3.4. AI Worker Service

Microservicio aislado, sin acceso directo desde el frontend, sólo vía eventos y colas.

**Consume de la Message Queue / Event Bus:**

- `cv.uploaded`
- `application.created`
- `job_opening.updated`

**Realiza:**

- Parsing de CVs (llamadas a modelos de NLP).
- Generación de embeddings de candidatos y jobs, y escritura en Vector DB.
- Matching y cálculo de `ai_matching_score`.
- Generación de resúmenes de feedback o JD.

**Publica eventos de salida:**

- `ai.analysis.completed`
- `ai.matching.score_updated`

- Actualiza PostgreSQL (vía Core API o conexión directa controlada) y Vector DB.

### 3.5. Workflow Engine / Automation Service

Servicio que:

- Escucha eventos del Event Bus (`application.created`, `ai.score.updated`, etc.).
- Evalúa reglas configuradas en WorkflowRule (en PostgreSQL).
- **Ejecuta acciones:**
  - Cambiar etapa de una Application.
  - Crear tareas internas.
  - Disparar notificaciones.

Este servicio puede compartir código/base con el Core o ser un microservicio separado si la complejidad crece.

### 3.6. Storage

**Object Storage (S3):**

- Guardado de CVs originales y adjuntos con claves del tipo `tenant_id/candidates/{candidate_id}/cv_original.pdf`.
- Metadatos de archivos (IDs, URLs de acceso temporal) referenciados desde la DB (`candidate.resume_original_file_id`).
