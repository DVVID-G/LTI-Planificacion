# C4 - Vista de Componentes

Vista de componentes **internos del contenedor AI Worker Service** (diseño de sistema en `system-design/system-design.md`). No confundir con el **Workflow Engine / Automation Service** (sección 3.5 del system-design), que es un servicio de negocio separado que evalúa reglas (WorkflowRule) y cambia etapas de aplicaciones.

## 1. Explicación de Componentes

- **Queue Consumer / Listener:** Escucha eventos en la cola (ej. `cv.uploaded`, `application.created`) y los convierte en jobs internos listos para orquestar.

- **Orchestrator (Pipeline de IA):** Decide el flujo técnico de cada job dentro del AI Worker (parsear documento, generar embeddings, llamar al LLM, guardar resultados y emitir eventos de salida). No es el Workflow Engine de reglas de negocio del system-design.

- **Document Parser:** Extrae texto estructurado y metadatos desde archivos PDF/DOCX (y OCR si aplica) para alimentar a la IA.

- **Prompt Manager:** Construye prompts dinámicos combinando texto del CV, definición de la vacante, reglas de negocio y contexto histórico.

- **LLM Gateway / Client:** Abstrae la comunicación con APIs de modelos (OpenAI/Anthropic), gestionando autenticación, retries, timeouts y rate limiting.

- **Vector Handler:** Calcula embeddings del contenido y se comunica con la Vector DB para insertar, actualizar y consultar vectores de candidatos y jobs.

- **Data Repository:** Encapsula el acceso a la base de datos transaccional (PostgreSQL) para guardar logs de análisis, scores y estados de procesamiento.
