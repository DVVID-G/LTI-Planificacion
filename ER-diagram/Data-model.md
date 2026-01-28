### 1. USER

| Nombre del Atributo | Tipo de Dato     | Descripción / Propósito                                      | Restricciones                     |
|---------------------|------------------|--------------------------------------------------------------|-----------------------------------|
| user_id             | UUID             | Identificador único del usuario                             | PK, Not Null, Unique              |
| email               | VARCHAR(255)     | Correo electrónico de login                                  | Not Null, Unique                  |
| password_hash       | VARCHAR(255)     | Hash de la contraseña (o referencia a IdP externo)           | Not Null                          |
| first_name          | VARCHAR(100)     | Nombre                                                       | Not Null                          |
| last_name           | VARCHAR(100)     | Apellido                                                     | Not Null                          |
| locale              | VARCHAR(10)      | Idioma preferido (ej. `es_CO`, `en_US`)                      | Default 'en_US'                   |
| time_zone           | VARCHAR(50)      | Zona horaria (ej. `America/Bogota`)                          | Not Null                          |
| is_active           | BOOLEAN          | Indicador de cuenta activa                                   | Not Null, Default TRUE            |
| created_at          | TIMESTAMP        | Fecha/hora de creación                                       | Not Null, Default now()           |
| updated_at          | TIMESTAMP        | Última actualización                                         | Not Null, Default now()           |
| metadata            | JSONB            | Metadatos flexibles (preferencias UI, flags, etc.)          |                                   |

---

### 2. ROLE

| Nombre del Atributo | Tipo de Dato     | Descripción / Propósito                        | Restricciones          |
|---------------------|------------------|------------------------------------------------|------------------------|
| role_id             | UUID             | Identificador único del rol                    | PK, Not Null, Unique   |
| name                | VARCHAR(50)      | Nombre del rol (ej. `recruiter`, `manager`)    | Not Null, Unique       |
| description         | VARCHAR(255)     | Descripción legible del rol                    |                        |

---

### 3. USER_ROLE

| Nombre del Atributo    | Tipo de Dato | Descripción / Propósito                             | Restricciones                         |
|------------------------|-------------|-----------------------------------------------------|---------------------------------------|
| user_role_id           | UUID        | Identificador de la asignación                      | PK, Not Null, Unique                  |
| user_id                | UUID        | Referencia a `user.user_id`                         | FK -> user.user_id, Not Null          |
| role_id                | UUID        | Referencia a `role.role_id`                         | FK -> role.role_id, Not Null          |
| created_at             | TIMESTAMP   | Fecha/hora de asignación                            | Not Null, Default now()               |
| UNIQUE(user_id,role_id)| -           | Evita asignar el mismo rol dos veces al mismo user | Unique(user_id, role_id)              |

---

### 4. CANDIDATE

| Nombre del Atributo     | Tipo de Dato     | Descripción / Propósito                                     | Restricciones                     |
|-------------------------|------------------|-------------------------------------------------------------|-----------------------------------|
| candidate_id            | UUID             | Identificador único del candidato                           | PK, Not Null, Unique              |
| first_name              | VARCHAR(100)     | Nombre                                                      | Not Null                          |
| last_name               | VARCHAR(100)     | Apellido                                                    | Not Null                          |
| email                   | VARCHAR(255)     | Email de contacto                                           | Not Null                          |
| phone_number            | VARCHAR(50)      | Teléfono (opcional)                                         |                                   |
| location                | VARCHAR(255)     | Ubicación (ciudad/país)                                     |                                   |
| linkedin_url            | VARCHAR(255)     | URL de LinkedIn                                             |                                   |
| portfolio_url           | VARCHAR(255)     | URL de portafolio / GitHub                                  |                                   |
| current_company         | VARCHAR(255)     | Empresa actual                                              |                                   |
| current_title           | VARCHAR(255)     | Cargo actual                                                |                                   |
| years_of_experience     | NUMERIC(4,1)     | Años de experiencia estimados                               |                                   |
| resume_original_file_id | UUID             | Referencia a storage de archivo CV original                 | FK opcional a tabla de archivos   |
| resume_parsed_data      | JSONB            | Datos parseados del CV (skills, educación, experiencia)     |                                   |
| tags                    | JSONB            | Tags libres asignados (ej. `["fullstack", "remote"]`)       |                                   |
| gdpr_consent            | BOOLEAN          | Consentimiento para almacenar datos                         | Default TRUE                      |
| created_at              | TIMESTAMP        | Fecha de creación del candidato                             | Not Null, Default now()           |
| updated_at              | TIMESTAMP        | Última actualización                                        | Not Null, Default now()           |

---

### 5. JOB_OPENING

| Nombre del Atributo      | Tipo de Dato     | Descripción / Propósito                                        | Restricciones                     |
|--------------------------|------------------|----------------------------------------------------------------|-----------------------------------|
| job_opening_id           | UUID             | Identificador único de la vacante                              | PK, Not Null, Unique              |
| title                    | VARCHAR(255)     | Título del puesto                                              | Not Null                          |
| department               | VARCHAR(255)     | Departamento (Engineering, Sales, etc.)                        |                                   |
| location_type            | VARCHAR(50)      | Tipo (onsite, remote, hybrid)                                  |                                   |
| location                 | VARCHAR(255)     | Ubicación base                                                 |                                   |
| employment_type          | VARCHAR(50)      | Full-time, Part-time, Contractor, etc.                         |                                   |
| seniority_level          | VARCHAR(50)      | Junior, Mid, Senior, Lead, etc.                                |                                   |
| description_rich_text    | TEXT             | Descripción completa (JD)                                      |                                   |
| required_skills          | JSONB            | Lista estructurada de skills y pesos (ej. `[{skill, weight}]`) |                                   |
| min_salary               | NUMERIC(12,2)    | Rango salarial mínimo                                          |                                   |
| max_salary               | NUMERIC(12,2)    | Rango salarial máximo                                          |                                   |
| currency                 | VARCHAR(10)      | Moneda (USD, COP, EUR, etc.)                                  |                                   |
| hiring_manager_id        | UUID             | User responsable principal                                     | FK -> user.user_id                |
| recruiter_owner_id       | UUID             | Recruiter asignado                                             | FK -> user.user_id                |
| status                   | VARCHAR(50)      | draft, open, on_hold, closed, cancelled                        | Not Null                          |
| opened_at                | TIMESTAMP        | Fecha apertura                                                 |                                   |
| closed_at                | TIMESTAMP        | Fecha cierre                                                   |                                   |
| created_at               | TIMESTAMP        | Registro creado                                                | Not Null, Default now()           |
| updated_at               | TIMESTAMP        | Registro actualizado                                           | Not Null, Default now()           |
| metadata                 | JSONB            | Campos específicos (fuentes, códigos internos, etc.)           |                                   |

---

### 6. APPLICATION

| Nombre del Atributo              | Tipo de Dato  | Descripción / Propósito                                         | Restricciones                           |
|----------------------------------|---------------|------------------------------------------------------------------|-----------------------------------------|
| application_id                   | UUID          | Identificador único de la solicitud                              | PK, Not Null, Unique                    |
| candidate_id                     | UUID          | Candidato que aplica                                             | FK -> candidate.candidate_id, Not Null  |
| job_opening_id                  | UUID          | Vacante a la que aplica                                         | FK -> job_opening.job_opening_id        |
| source                           | VARCHAR(100)  | Origen (LinkedIn, Referral, CareerPage, Agency, etc.)           |                                         |
| source_details                   | VARCHAR(255)  | Detalle (nombre de agencia, URL, campaña)                       |                                         |
| current_stage                    | VARCHAR(100)  | Etapa del proceso (Applied, Screening, Interview, Offer, Hired) | Not Null                                |
| status                           | VARCHAR(100)  | Estado (active, withdrawn, rejected, hired)                     | Not Null                                |
| ai_matching_score                | NUMERIC(5,2)  | Score global IA para este application (0–100)                   |                                         |
| ai_score_explanation             | JSONB         | Explicación IA (top skills, gaps, señales clave)                |                                         |
| internal_candidate_flag          | BOOLEAN       | Indica si es talento interno                                    | Default FALSE                           |
| created_at                       | TIMESTAMP     | Fecha/hora de creación                                          | Not Null, Default now()                 |
| updated_at                       | TIMESTAMP     | Última actualización                                            | Not Null, Default now()                 |
| archived                         | BOOLEAN       | Marcador para archivado lógico                                  | Default FALSE                           |
| metadata                         | JSONB         | Metadatos extra (campaña, tags de tracking)                     |                                         |
| UNIQUE(candidate_id,job_opening_id) | -          | Evita duplicar aplicación de mismo candidato a misma vacante    | Unique(candidate_id, job_opening_id)    |

---

### 7. APPLICATION_COMMENT

| Nombre del Atributo    | Tipo de Dato  | Descripción / Propósito                                            | Restricciones                           |
|------------------------|---------------|--------------------------------------------------------------------|-----------------------------------------|
| application_comment_id | UUID          | Identificador único del comentario                                 | PK, Not Null, Unique                    |
| application_id         | UUID          | Solicitud sobre la que se comenta                                  | FK -> application.application_id        |
| author_user_id         | UUID          | Usuario que crea el comentario                                     | FK -> user.user_id                      |
| parent_comment_id      | UUID          | Para hilos (respuestas a comentario)                               | FK -> application_comment.application_comment_id, Nullable |
| comment_type           | VARCHAR(50)   | Tipo (general_note, interview_feedback, system_note)               |                                         |
| content_text           | TEXT          | Texto del comentario                                               | Not Null                                |
| visibility             | VARCHAR(50)   | internal_only, manager_only, all_team                              | Not Null, Default 'internal_only'       |
| created_at             | TIMESTAMP     | Fecha de creación                                                  | Not Null, Default now()                 |
| updated_at             | TIMESTAMP     | Última actualización                                               | Not Null, Default now()                 |
| reactions              | JSONB         | Reacciones (ej. likes, emojis, etc.)                               |                                         |
| mentions               | JSONB         | Usuarios mencionados (@user_id list)                               |                                         |

---

### 8. AI_ANALYSIS_LOG

| Nombre del Atributo    | Tipo de Dato | Descripción / Propósito                                             | Restricciones                          |
|------------------------|--------------|---------------------------------------------------------------------|----------------------------------------|
| ai_analysis_log_id     | UUID         | Identificador único del análisis IA                                 | PK, Not Null, Unique                   |
| candidate_id           | UUID         | Candidato analizado (opcional si se analiza sólo texto)             | FK -> candidate.candidate_id, Nullable |
| application_id         | UUID         | Application analizada (ej. análisis específico por vacante)         | FK -> application.application_id, Nullable |
| analysis_type          | VARCHAR(50)  | Tipo de análisis (resume_parsing, matching, sentiment, jd_gen, etc.)| Not Null                               |
| input_reference        | JSONB        | Referencia al input (archivo, texto, versión de JD, etc.)           |                                         |
| output_data            | JSONB        | Resultado IA: keywords, entities, sentiment, scores, etc.           |                                         |
| model_version          | VARCHAR(100) | Modelo utilizado (ej. `gpt-4-resume-v2`)                            |                                         |
| confidence_score       | NUMERIC(5,2) | Confianza del análisis (0–1 o 0–100, según convención)              |                                         |
| executed_by_service    | VARCHAR(100) | Origen (ej. `internal_ai_service`, `openai`, `vendor_X`)            |                                         |
| raw_response           | JSONB        | Respuesta cruda del proveedor (para debug/auditoría)                |                                         |
| created_at             | TIMESTAMP    | Fecha de ejecución del análisis                                     | Not Null, Default now()                |

---

### 9. WORKFLOW_RULE

| Nombre del Atributo   | Tipo de Dato | Descripción / Propósito                                                      | Restricciones                     |
|-----------------------|--------------|------------------------------------------------------------------------------|-----------------------------------|
| workflow_rule_id      | UUID         | Identificador único de la regla                                              | PK, Not Null, Unique              |
| name                  | VARCHAR(255) | Nombre de la regla (ej. “Notify HM on top candidate”)                        | Not Null                          |
| description           | TEXT         | Descripción legible                                                          |                                   |
| scope_type            | VARCHAR(50)  | Nivel de alcance (global, tenant, job_opening, pipeline_stage)              | Not Null                          |
| job_opening_id        | UUID         | Opcional: vinculada a una vacante específica                                 | FK -> job_opening.job_opening_id, Nullable |
| is_active             | BOOLEAN      | Si la regla está activa                                                      | Not Null, Default TRUE            |
| trigger_event         | VARCHAR(100) | Evento disparador (application_created, stage_changed, ai_score_updated, etc.)| Not Null                         |
| trigger_conditions    | JSONB        | Condiciones (ej. `{"stage": "Screening", "ai_score_gt": 80}`)                |                                   |
| action_type           | VARCHAR(100) | Tipo de acción (send_notification, change_stage, add_tag, create_task)       | Not Null                          |
| action_payload        | JSONB        | Payload específico de la acción (destinatarios, mensaje, nuevo_stage, etc.)  |                                   |
| priority              | INTEGER      | Prioridad para resolver conflictos entre reglas                              | Default 0                         |
| created_by_user_id    | UUID         | Usuario que creó la regla                                                    | FK -> user.user_id, Nullable      |
| created_at            | TIMESTAMP    | Fecha de creación                                                            | Not Null, Default now()           |
| updated_at            | TIMESTAMP    | Última actualización                                                         | Not Null, Default now()           |

---

### 10. INTERVIEW

| Nombre del Atributo   | Tipo de Dato | Descripción / Propósito                                    | Restricciones                    |
|-----------------------|--------------|------------------------------------------------------------|----------------------------------|
| interview_id          | UUID         | Identificador de la entrevista                             | PK, Not Null, Unique             |
| application_id        | UUID         | Application asociada                                       | FK -> application.application_id |
| interview_type        | VARCHAR(100) | Ej. `screening_call`, `technical_panel`, `culture_fit`     | Not Null                         |
| scheduled_start_at    | TIMESTAMP    | Fecha/hora de inicio programada (UTC)                      | Not Null                         |
| scheduled_end_at      | TIMESTAMP    | Fecha/hora de fin programada (UTC)                         | Not Null                         |
| time_zone             | VARCHAR(50)  | Zona horaria del entrevistador principal                   | Not Null                         |
| status                | VARCHAR(50)  | scheduled, rescheduled, cancelled, completed               | Not Null                         |
| location_type         | VARCHAR(50)  | online, onsite, hybrid                                     | Not Null                         |
| video_conference_url  | VARCHAR(500) | Link de videollamada si aplica                             |                                   |
| calendar_event_id     | VARCHAR(255) | ID del evento en el proveedor de calendario                |                                   |
| created_at            | TIMESTAMP    | Fecha creación                                             | Not Null, Default now()          |
| updated_at            | TIMESTAMP    | Última actualización                                       | Not Null, Default now()          |
| metadata              | JSONB        | Información extra (notas, links a evaluaciones, etc.)      |                                   |

---

### 11. INTERVIEW_PARTICIPANT

| Nombre del Atributo      | Tipo de Dato | Descripción / Propósito                         | Restricciones                          |
|--------------------------|--------------|-------------------------------------------------|----------------------------------------|
| interview_participant_id | UUID         | Identificador único                             | PK, Not Null, Unique                   |
| interview_id             | UUID         | Referencia a entrevista                         | FK -> interview.interview_id, Not Null |
| user_id                  | UUID         | Usuario participante (reclutador/manager)       | FK -> user.user_id, Not Null           |
| role_in_interview        | VARCHAR(50)  | interviewer, observer, organizer                | Not Null                               |
| created_at               | TIMESTAMP    | Fecha de creación                               | Not Null, Default now()                |
