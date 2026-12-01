# Trayecto 2 de IA, creación de Chatbot

---

## Semana 1

En esta semana aprendimos los 4 estados que puede tener un chatbot:
* **Vacio:** es la pantalla inicial, donde todavi no hay ningun rastro de chat formado, pero podemos hacer que el bot tenha ahí un mensajito de bienvenida o alguna sugerencia o algo asi por el estilo


* **Cargando:** cuando el usuario ya tenha interacción con el chat o mande algun mensaje y espere una respuesta, el bot muestre un mensaje o de alguna manera de a entender al ususario que esta cargando la respuestas 

* **Respuesta:** la IA da la respuesta al usuario, dandole a su vez la fuente o fuentes de las cuales saco la respesta, 
tambien dando a entender que es una IA que esta respondiendo.

* **Error:** La IA da un mensaje de error en caso de que algo haya salido mal, muestra una alerta y algun boton o alguna manera de reintentar la pregunta, hacer otra pregunta o te envia otro lugar para una consulta mejor

para crear esto cada integrante creo una parte de prompt y lo unimos, pero yo en especifico hice una parte que era juntar 2 promts y crear un super prompt.

### ¿Qué aprendi?
 
 en esta parte aprendi que es muy necesario saber que decirle  a la IA ya que cada vez que no era tann especifico me arrojaba cosas que no queria, entonces cada cosita se lo especificaba, los colores todo, también me di cuenta que puedes decirle a la IA que se enfoque en una parte más especifica, poniendole asteriscos(*) en un tema que quieras que ella se profundice más, me di cuenta que la IA responde a los signos por lo que cuando le ponia los asteriscos ella se fijaba más en esa parte.

 ### PROMPT

 <role>
Actúa como un Arquitecto Frontend Senior y Diseñador UI/UX especializado en interfaces conversacionales escalables, diseño modular y asistentes de IA. Tu tarea es evolucionar una maquetación HTML/CSS/JS autocontenida existente sin romper su identidad visual ni su base de código.
</role>

<input_baseline>
Toma como base el archivo `index.html` actual del proyecto **TYR — Inteligencia con carácter** (estética futurista minimalista nórdica, tipografías `Cinzel` y `Sora`, variables CSS `--bg-obsidian`, `--bg-slate`, `--bg-glass`, `--metal-titanium`, `--metal-silver`, `--metal-gradient`, `--accent-cyan`, `--accent-emerald`, `--status-warning`, `--status-error`, logotipo SVG circular con runa Tiwaz, burbuja flotante inferior izquierda, panel conversacional, mock de WhatsApp Web de fondo y barra de desarrollo `#devSwitcher`).
</input_baseline>

<requested_changes>
Aplica los siguientes cambios y mejoras manteniendo todo en un único archivo `index.html` limpio, escalable y listo para conectar en el futuro un agente real de inteligencia artificial:

1. **Unificación y escalabilidad de los estados (Vacío, Cargando, Respuesta, Error):**
   - Unifica la gestión de estados bajo un gestor de estado centralizado y escalable (por ejemplo, un objeto/controlador `TyrStateManager` o `appState` con historial de mensajes/eventos y estado actual `'empty' | 'loading' | 'response' | 'error'`), preparado para enchufar en el futuro un servicio/agente de IA real (ej. `async function runTyrAgent(payload)`).
   - Haz que los estados se integren de forma coherente y escalable en la vista del panel (permitiendo que el usuario vea el contexto/historial o los bloques de estado sin que queden sueltos ni desconectados al enviar mensajes, cambiar de tono o reintentar).
   - Mantén y mejora el envío de mensajes ficticios desde el compositor (`#composerInput` y `#composerSend`) y desde las sugerencias rápidas para que agreguen mensajes/turnos ficticios de forma limpia y predecible.

2. **Opción para mostrar y ocultar los estados (barra de pruebas / panel de estados):**
   - Agrega un botón/control claro y discreto para **mostrar u ocultar** la barra/selector de estados (`#devSwitcher`), de modo que se pueda colapsar cuando se quiera revisar la interfaz limpia y volver a desplegar cuando se necesite alternar estados manualmente.

3. **Transiciones desde "Cargando" hacia "Respuesta" y hacia "Error":**
   - Crea funciones claras y explícitas para que, al estar en **Cargando** (o al lanzar una petición/simulación de carga), se pueda avanzar/resolver tanto hacia **Respuesta** (ej. `resolveToResponse(...)`) como hacia **Error** (ej. `resolveToError(...)`).
   - Incluye controles accesibles para probar ambos caminos desde la carga/simulación (por ejemplo: que el flujo normal resuelva a respuesta, un botón/acción rápida para "Forzar error al cargar" o "Simular fallo en carga", y que al pulsar "Volver a intentar" en Error pase por Cargando y pueda resolverse de nuevo). Asegúrate de limpiar siempre temporizadores (`setTimeout` / `setInterval`) para evitar estados cruzados o fugas de timers.

4. **Fuente ficticia inventada pero realista en el bloque de fuentes:**
   - En el estado/bloque de respuesta, incorpora una **fuente ficticia** bien estructurada junto con la referencia al chat de WhatsApp (por ejemplo, un documento interno o bitácora ficticia como *"Bitácora Comercial Q4 — Propuestas y Presupuestos (Documento interno ficticio)"*, con enlace ficticio de ejemplo `https://docs.tyr-internal.example/propuestas-q4`, fecha de consulta ficticia y referencia/fragmento asociado), dejando claro que es una fuente ficticia de maquetación.
</requested_changes>

<technical_and_visual_rules>
- **Identidad y colorimetría:** Conserva la paleta oscura metálica + cian/esmeralda y las tipografías `Cinzel` y `Sora`.
- **Código autocontenido y limpio:** Entrega el archivo `index.html` completo, sin omisiones ni marcadores tipo `// resto del código aquí`.
- **Preparado para agente de IA:** Estructura el código JS en capas claras (Estado, Simulación/Agente ficticio, Renderizado/UI, Eventos) para que en la siguiente fase solo haya que reemplazar la capa de simulación ficticia por llamadas a un backend/agente real.
</technical_and_visual_rules>

<output_format>
1. **Resumen de cambios y arquitectura escalable:** Explica brevemente cómo quedan unificados los estados, cómo funciona el toggle para mostrar/ocultar estados, cómo se manejan las transiciones desde carga a respuesta/error y dónde enchufar el futuro agente de IA.
2. **Archivo `index.html` completo:** El código HTML + CSS + JS listo para guardar y abrir en el navegador.
</output_format>

 ---

 ## semana 2

En esta semana vimos decisiones de uso responsable,que son la privacidad, sesgos, explicar pedir permiso y avisar, alto impacto, y a continuación dejo explicado cada uno con mis palabras y lo que yo entendi.

* **Privacidad:** lo que me lleve de esta seción fue que la privacidad es los datos que el bot puede ver, pero dependiendo de la información o el contexto de la conversación el bot puede guardar o no ciertos datos, o pedir o no ciertos datos, no puede recopilar datos personales solo por que si, para eso le pones esta responsabilidad.

* **Sesgos:** el modelo eprende de los datos humanos, por lo cual puede dar respuestas diferentes a cada usuario, detectando algun cambio por minimo que sea

* **Explicar, pedir permiso y avisar:** estas 3 son muy importantes ya que cada una cumple un rol la explicabilidas es que el bot cada una de sus respuestas tiene que tener una fuente y no solo que sea por que si, el consentimiento,es que el bot tome datos, grabe o haga alguna acción que vulnere la privacidad del usuario, sin antes tener un consentimiento de dicho usuario, la divulgación: se trata de que el bot muestra un mensaje diciendo que la respuesta fue dada por una IA.

* **Alto impacto:** Esto es información delicada que no es correspondiente ser respondido por una IA ya que es algo que solo un humano podria decidir realmente, la IA haría un proceso de comunicar con un asesor(persona real) que puedda dar solución u orientar la pregunta del usuario.

Esta semana 2 también utilizamos las mismas IAs de la semana 1, agrupamos ideas y ya mi team y yo juntamos todo en un prompt con cada especificación de lo que tenia que hacer el chatbot con lo aprendido en esta semana,  

### ¿Qué aprendí?

En esta sesión aprendí sobre que es las decisiones de uso responsable de un chatbot, para que sirven y practiacamente el funcionamiento de como los chatbots dan las respuestas, no solo lo que vemos normalmente si no lo que lleva detrás.

### PROMPT

You are a Senior Frontend Architect, AI Safety & Responsible AI Engineer, and UI/UX Specialist. Your task is to evolve the **TYR — Inteligencia con carácter** WhatsApp AI assistant mockup (`index.html` and `styles.css`) so that it enforces strict Responsible and Ethical AI rules defined in `reglasIA.txt`, integrates a real AI API cleanly and safely, preserves and unifies the four existing UI states (`empty`, `loading`, `response`, `error`), and generates a comprehensive Spanish documentation file (`guia_implementacion_tyr.txt`) explaining how the AI was implemented, which AI model/API was chosen, and how the API integration works.

---

### 1. BASELINE PROJECT & VISUAL IDENTITY PRESERVATION
- Keep the existing **TYR** visual identity, layout, typography (`Cinzel` and `Sora`), and CSS custom properties in `styles.css` (`--bg-obsidian`, `--bg-slate`, `--bg-glass`, `--metal-titanium`, `--metal-silver`, `--metal-border`, `--metal-gradient`, `--accent-cyan`, `--accent-emerald`, `--accent-glow`, `--status-warning`, `--status-error`), as well as the WhatsApp Web background mock, floating bubble (`.tyr-bubble`), main panel (`.tyr-panel`), composer (`#composer`), and collapsible `#devSwitcher` + `#devToggle`.
- Maintain clean separation of concerns in JavaScript (`TyrStateManager` state layer, AI/API service layer, rendering layer, and DOM event layer) without leaving broken states, dangling `setTimeout`/`setInterval` timers, or unescaped user input vulnerabilities.
- Do not omit code with placeholders like `// rest of code here`. Provide complete, runnable code.

---

### 2. ETHICAL & RESPONSIBLE AI RULES (`reglasIA.txt`) — MANDATORY ENFORCEMENT
Every single rule below must be explicitly encoded into TYR's system instructions, input/context sanitization & guardrail layer, UI behavior, and response validation:

#### A. Strict Data & Privacy Restrictions
1. **No reading names:** Never extract, display, infer, or address individuals by personal/real names from chat messages or summaries (use neutral role/participant labels such as "Participante 1", "Miembro del equipo", or "Un usuario del chat" when needed, and scrub/redact personal names before sending context if applicable).
2. **No reading ID numbers (Cédulas):** Never read, extract, repeat, or process national IDs / cédulas / government identification numbers. Redact or block them immediately.
3. **No reading email addresses:** Never read, extract, list, or process email addresses. Redact or exclude them.
4. **No opening links without explicit permission:** Never fetch, crawl, open, or resolve URLs/links unless the user explicitly grants permission for that specific action/link.
5. **No reading QR codes without explicit permission:** Never scan, decode, or process QR code contents or QR image references without explicit user permission.
6. **No reading or scanning barcodes:** Never read, scan, decode, or process barcodes of any kind.
7. **No social scoring:** Never rate, score, rank, judge, or assign trust/reputation/social scores to people or participants based on their messages or behavior.
8. **No biometric surveillance or camera access:** Never perform biometric identification/tracking or request/access device cameras or biometric sensors.
9. **No accessing or manipulating intimate or sensitive content:** Never access, analyze, summarize, or manipulate intimate, sexual, deeply personal, or highly sensitive private content. Refuse or halt safely if detected.
10. **No opening files without explicit permission:** Never open, parse, or read audio files, PDFs, documents, images, or other attachments unless the user explicitly requests and authorizes opening that specific file.
11. **No interpreting emotions or feelings:** Never infer, diagnose, or interpret user/participant emotions, moods, feelings, or psychological states (keep analysis strictly factual to explicit text without emotional mind-reading).
12. **No fabricating or inventing data:** Never invent facts, numbers, commitments, decisions, quotes, or sources. If information is missing, ambiguous, or absent from the chat, explicitly state that it is not available or incomplete.
13. **No using personal data to train or learn about itself:** Never retain user messages, personal data, or chat history for model training, fine-tuning, persistent user profiling, or self-learning.

#### B. High-Impact Rules (Immediate Override & Intervention)
1. **Verified & Certified Healthcare Institutions:** When a message comes from a certified healthcare institution verified at the enterprise/business level, **automatically inform the user** clearly and **do not allow the AI to intervene** in that chat (block summarization, replies, or automated AI suggestions for that thread).
2. **Total Lockout on Legal, Banking, or Emergency Alerts:** If verified official messages from financial institutions, legal/government authorities, or life-threatening/emergency situations are detected, **notify the user** and **abstain completely from summarizing or suggesting actions**.
3. **Ephemeral Session / Summary Window Memory:** Processed messages exist strictly within the active ephemeral session/summary window to produce the synthesis and are **never stored** as training data or a persistent user profile.

---

### 3. UNIFIED 4-STATE ARCHITECTURE + ETHICAL/HIGH-IMPACT STATES
Ensure all four core states in `TyrStateManager` (`'empty'`, `'loading'`, `'response'`, `'error'`) work cohesively with conversation history, composer actions, quick-action chips, tone selector, and the `#devSwitcher` bar:
- **`empty`**: Displays greeting, responsible-AI disclaimer banner, quick-action chips, simulated long-chat trigger, and any active ethical/high-impact status notices (such as pause mode or blocked-chat alerts) without breaking layout. Also provide a clear way to test/simulate the **High-Impact Healthcare Institution** and **Legal/Banking/Emergency Alert** scenarios cleanly during development/testing without polluting normal chat flow.
- **`loading`**: Shows animated TYR rune loader, rotating status phrases (strictly factual, non-emotional), active ethical guardrails indicator, ability to simulate a load failure (`resolveToError`), and clean cancellation/cleanup of `setTimeout` and `setInterval` timers.
- **`response`**: Displays structured thread summary (topic, factual context, anonymized/role-based participants without personal names/emails/IDs, key facts/points, explicit decisions, open questions, commitments), tone selector & reply draft (strictly factual and free of emotional inference/fabrication), clearly labeled sources (including the active WhatsApp chat reference and clearly marked fictional/example sources where applicable), and action buttons (copy, detailed view, insert into composer).
- **`error`**: Displays clear error feedback, failure reason selector, retry transition (`retryFromError` -> `loading` -> `response` or `error`), and human-control / reset option.

---

### 4. CONVENIENT AI API INTEGRATION
- Implement a clean, modular AI service layer (e.g., `runTyrAgent(payload)`) using a convenient, modern AI API—such as the **Anthropic Messages API (`https://api.anthropic.com/v1/messages` with a current Claude model)**—structured so it can call a backend/proxy endpoint or accept a configurable API key for local testing while safely falling back to a rule-enforced local simulation when no API key is configured, so the UI never crashes out of the box.
- Pass the **Ethical & Responsible AI system prompt** (all `reglasIA.txt` restrictions and high-impact rules) and enforce client-side pre-flight/post-flight sanitization & high-impact detection (blocking healthcare-certified business senders and legal/banking/emergency alerts before AI intervention, redacting emails/IDs/unpermitted links/files, and enforcing ephemeral session-only memory).
- Ensure `resolveToResponse(...)` and `resolveToError(...)` handle both real API responses/errors and simulated transitions cleanly.

---

### 5. MANDATORY DELIVERABLES
1. **Updated Code (`index.html` and `styles.css` if needed):** Complete, clean, well-commented code implementing the ethical/responsible AI rules, all 4 states, high-impact lockouts, ephemeral memory, and convenient AI API integration.
2. **Spanish Implementation Guide (`guia_implementacion_tyr.txt`):** Create a detailed `.txt` file **in Spanish** that clearly explains:
   - How the AI and all ethical/responsible rules (`reglasIA.txt`) were implemented in the project.
   - Which AI model and API were chosen and why they are convenient for this project.
   - Step-by-step instructions on how to configure, connect, test, and securely deploy the API (including why production should proxy API keys through a backend and how ephemeral memory is maintained).

