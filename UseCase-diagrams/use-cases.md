# Casos de Uso - TalentFlow ATS

---

## 1. Screening Inteligente de Candidatos (IA)

### Ficha Técnica

**Nombre del Caso de Uso:** CU-01 – Screening Inteligente de Candidatos con IA

**Actores:**

- Reclutador
- Sistema ATS (Frontend + Backend)
- Servicio de IA (Parsing + Scoring)
- Candidato (actor indirecto, ya aplicó)

**Precondiciones:**

- Existe una vacante creada y publicada en el ATS con descripción de rol, skills y pesos definidos.
- El conector de correo / portal de empleo / formulario ya envió el CV al ATS (archivo o perfil).
- El Servicio de IA de parsing y scoring está disponible y autenticado.
- La taxonomía de skills y el modelo de matching para ese rol están entrenados/configurados.

**Flujo Principal (Happy Path):**

1. El Reclutador accede al pipeline de una vacante en el Frontend del ATS.
2. El Sistema ATS detecta nuevos candidatos entrantes para esa vacante (vía webhook o cola interna).
3. El Frontend solicita al Backend la actualización del listado de candidatos.
4. El Backend identifica qué candidatos aún no han sido parseados ni scoreados por IA.
5. El Backend envía al Servicio de IA el CV (PDF/Doc) y los metadatos del job (skills, nivel, idioma).
6. El Servicio de IA realiza el parsing del CV (extrae experiencia, educación, skills, fechas, gaps).
7. El Servicio de IA calcula un score de compatibilidad (ej. 0–100) usando el modelo de matching para ese rol.
8. El Servicio de IA devuelve al Backend el perfil estructurado del candidato + score + explicaciones clave (top skills, gaps).
9. El Backend guarda el perfil estructurado, el score y el «rationale» en la base de datos del ATS.
10. El Backend asigna automáticamente al candidato a una banda (ej. Top Tier, Considerar, Rechazo probable) según umbrales configurados.
11. El Frontend actualiza la vista del pipeline: muestra el candidato con score, tags de skills clave y banda (Top/Medium/Low).
12. El Reclutador aplica filtros (p.ej. "Score ≥ 80" y "Experiencia en SaaS") y revisa sólo los mejores candidatos recomendados.
13. El Reclutador marca como "Preseleccionado" a 1–N candidatos de mayor score para el siguiente paso (entrevista o test técnico).

**Excepciones / Flujos Alternativos:**

- **E1 – CV ilegible / formato no soportado por IA:**
  - 5a. El Servicio de IA retorna error de parsing o baja confianza.
  - 5b. El Backend marca el CV como "Parsing fallido" y notifica al Frontend.
  - 5c. El Frontend muestra un banner al Reclutador indicando "No se pudo procesar automáticamente este CV. Revisar manualmente".
  - 5d. El Reclutador puede subir una versión corregida del CV o completar campos manualmente.

- **E2 – Timeout o fallo del Servicio de IA:**
  - 5a. El Backend registra el fallo y reintenta N veces según política de reintentos.
  - 5b. Si tras reintentos sigue fallando, el candidato queda en estado "Pendiente de análisis".
  - 5c. El Reclutador ve un indicador de "Análisis pendiente" y puede forzar un reintento manual.

- **E3 – Score bajo pero reclutador quiere revisar igual:**
  - 12a. El Reclutador desactiva filtro por score y revisa candidatos en banda baja.
  - 12b. Puede marcar manualmente a un candidato con score bajo como "Interesante" y subirlo a banda superior.

**Postcondiciones:**

- Todos los candidatos nuevos tienen:
  - Perfil estructurado (skills, experiencia, educación, gaps).
  - Score de compatibilidad con la vacante.
  - Clasificación en bandas (Top / Medium / Low).
- El pipeline muestra primero a los mejores candidatos para esa vacante.
- El ATS ha registrado logs de IA (inputs/outputs) para auditoría y mejora de modelos.

---

## 2. Evaluación Colaborativa en Tiempo Real (Reclutador + Hiring Manager)

### Ficha Técnica

**Nombre del Caso de Uso:** CU-02 – Evaluación Colaborativa en Tiempo Real

**Actores:**

- Reclutador
- Hiring Manager
- Sistema ATS (Frontend + Backend)
- Servicio de IA (Opcional: sugerencias y síntesis de feedback)
- Servicio de Notificaciones (Slack/Email)

**Precondiciones:**

- El candidato ya fue preseleccionado y tiene score IA calculado.
- El candidato tiene al menos una entrevista completada o feedback pendiente de evaluación.
- El Hiring Manager tiene acceso al "Hiring Manager Command Center".
- Las reglas de decisión (decision gates) están configuradas para la vacante (ej. "2 de 3 evaluadores deben marcar 'Sí'").

**Flujo Principal (Happy Path):**

1. El Reclutador abre el perfil de un candidato en el ATS y ve el score, notas y estado de proceso.
2. El Reclutador hace clic en "Solicitar feedback al Hiring Manager" desde la vista del candidato.
3. El Frontend envía al Backend la solicitud de colaboración para ese candidato.
4. El Backend registra la solicitud de feedback y crea una tarea pendiente para el Hiring Manager.
5. El Backend notifica al Servicio de Notificaciones para enviar un mensaje (Slack/email) al Hiring Manager con link directo al candidato.
6. El Hiring Manager recibe la notificación y abre el enlace, accediendo al perfil del candidato en el Frontend.
7. El Frontend muestra al Hiring Manager:
   - Score IA, skills clave y gaps.
   - Resumen de CV y nota del Reclutador.
   - Formulario estructurado de feedback (competencias, recomendación, comentarios).
8. El Hiring Manager rellena el formulario (marcando fortalezas, debilidades, recomendación "Sí/No/Tal vez").
9. El Frontend envía el feedback al Backend.
10. El Backend guarda el feedback, lo asocia al candidato y actualiza el estado del decision gate para esa vacante.
11. El Backend invoca al Servicio de IA para generar una síntesis breve del feedback combinado (si tiene feedback de varios evaluadores).
12. El Servicio de IA devuelve un "resumen ejecutivo" del feedback (ej. 3 bullets con pros/cons).
13. El Backend actualiza el perfil del candidato con el resumen generado.
14. El Frontend muestra al Reclutador:
    - Feedback detallado del Hiring Manager.
    - Resumen de IA (pros/cons).
    - Estado del decision gate (ej. "2/3 evaluadores recomiendan avanzar").
15. El Reclutador y el Hiring Manager usan un hilo de comentarios (@mentions) en el perfil del candidato para resolver dudas puntuales.
16. Una vez satisfechos, el Reclutador ejecuta la acción de decisión (ej. "Invitar a panel técnico" o "Rechazar con feedback").

**Excepciones / Flujos Alternativos:**

- **E1 – Hiring Manager no responde a la solicitud:**
  - 6a. El Backend programa recordatorios automáticos (ej. 24h y 72h).
  - 6b. El Servicio de Notificaciones envía recordatorios por Slack/email.
  - 6c. Si tras N recordatorios no hay respuesta, el Reclutador puede reasignar la evaluación a otro manager o tomar decisión provisional.

- **E2 – Conflicto en la evaluación (evaluadores en desacuerdo):**
  - 10a. El Backend detecta que las recomendaciones son contradictorias (ej. 1 "Sí", 1 "No").
  - 10b. El sistema marca el decision gate como "En conflicto".
  - 10c. El Reclutador convoca a una breve reunión o utiliza los comentarios en el perfil para resolver el conflicto.
  - 10d. Después de la discusión, se actualizan las recomendaciones en el sistema.

- **E3 – IA no puede generar resumen (pocos datos o error):**
  - 11a. El Backend recibe error o bajo nivel de confianza del Servicio de IA.
  - 11b. El sistema muestra solo feedback humano sin resumen IA, con nota "Resumen IA no disponible".

**Postcondiciones:**

- El candidato tiene feedback estructurado, trazable, con autor y fecha.
- El estado del decision gate se actualiza (ej. "Listo para avanzar", "Rechazado", "En conflicto").
- Reclutador y Hiring Manager comparten contexto completo en un solo lugar (no en cadenas de email).
- El log de evaluación sirve para auditoría y mejora de modelos IA (aprendizaje con feedback humano).

---

## 3. Agendamiento Automatizado de Entrevistas

### Ficha Técnica

**Nombre del Caso de Uso:** CU-03 – Agendamiento Automatizado de Entrevistas

**Actores:**

- Reclutador
- Candidato
- Entrevistador / Hiring Manager
- Sistema ATS (Frontend + Backend)
- Servicio de Calendar (Google / Outlook)
- Servicio de Notificaciones (Email/SMS/Slack)

**Precondiciones:**

- El candidato fue marcado como "Preseleccionado" para entrevista.
- El rol tiene configurado un tipo de entrevista (ej. "30 min Screen con Reclutador" o "Panel técnico 60 min con 2 entrevistadores").
- El ATS está integrado con los calendarios de los entrevistadores (OAuth y sync completado).
- Plantillas de invitación a entrevista están configuradas (texto base para email/SMS).

**Flujo Principal (Happy Path: 1 entrevista 1:1):**

1. El Reclutador selecciona un candidato preseleccionado y elige la acción "Programar entrevista".
2. El Frontend abre el modal de agendamiento (tipo de entrevista, duración, entrevistador/es).
3. El Reclutador confirma tipo de entrevista, rango de fechas preferido y entrevistador principal.
4. El Frontend envía al Backend la solicitud de agendamiento con detalles (candidato, tipo, duración, entrevistador, rango de fechas).
5. El Backend llama al Servicio de Calendar para obtener disponibilidad en tiempo real del entrevistador dentro del rango de fechas.
6. El Servicio de Calendar devuelve los slots libres (considerando eventos existentes, bloqueos y zonas horarias).
7. El Backend calcula automáticamente los slots sugeridos (ej. 3 opciones optimizadas) y los guarda como "slots candidatos".
8. El Backend genera un link único de scheduling para el candidato (página donde verá esos slots).
9. El Backend envía al Servicio de Notificaciones la instrucción de contactar al candidato (email/SMS) con el link de scheduling.
10. El Candidato recibe el email/SMS y hace clic en el link.
11. El Frontend de la página de scheduling muestra:
    - Slots disponibles convertidos a zona horaria del candidato.
    - Información básica de la entrevista (duración, formato, quién le entrevista).
12. El Candidato selecciona el slot que mejor le conviene y confirma.
13. El Frontend envía la selección de slot al Backend.
14. El Backend crea el evento de calendario en el Servicio de Calendar (entrevistador + candidato, link de videollamada si aplica).
15. El Servicio de Calendar responde con confirmación y detalles del evento.
16. El Backend actualiza el estado del candidato a "Entrevista programada" y registra fecha y hora.
17. El Backend instruye al Servicio de Notificaciones para enviar:
    - Confirmación al candidato (email/SMS con detalles, link de videollamada).
    - Invitación al entrevistador (evento en su calendario + recordatorios).
18. El Reclutador puede ver en el ATS que la entrevista está confirmada, con fecha, hora y status.

**Excepciones / Flujos Alternativos:**

- **E1 – Sin slots disponibles en el rango indicado:**
  - 6a. El Servicio de Calendar retorna una lista vacía.
  - 6b. El Backend marca el intento como "Sin disponibilidad".
  - 6c. El Frontend muestra al Reclutador un mensaje para ajustar rango de fechas o entrevistador.

- **E2 – Candidato no selecciona slot (no responde):**
  - 10a. Tras X días, el Backend detecta que no hubo selección.
  - 10b. El Servicio de Notificaciones envía recordatorios automáticos al candidato.
  - 10c. Si tras N recordatorios no hay respuesta, el estado pasa a "Scheduling pendiente" y se notifica al Reclutador.

- **E3 – Entrevistador cambia disponibilidad después de que el candidato seleccionó slot:**
  - 15a. El Servicio de Calendar devuelve conflicto al intentar crear evento.
  - 15b. El Backend marca el slot como inválido y genera nuevos slots sugeridos.
  - 15c. El candidato recibe un nuevo link y se le pide reprogramar (con mensaje explicativo).

- **E4 – Entrevista multipanel (2+ entrevistadores):**
  - 5a. El Backend consulta disponibilidad de todos los entrevistadores.
  - 5b. El algoritmo sólo sugiere slots donde todos coinciden.
  - 5c. El resto del flujo es análogo, pero el evento en calendario incluye a todo el panel.

**Postcondiciones:**

- Existe un evento de calendario confirmado para candidato y entrevistador(es).
- El estado del candidato se actualiza a "Entrevista programada".
- Se han enviado notificaciones y recordatorios configurados.
- El Reclutador tiene visibilidad centralizada de todas las entrevistas programadas en el ATS.
