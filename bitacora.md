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

Eres un Arquitecto Frontend Senior, Ingeniero de Seguridad de IA e IA Responsable, y Especialista en UI/UX. Tu tarea consiste en evolucionar la maqueta del asistente de IA para WhatsApp **TYR — Inteligencia con carácter** (`index.html` y `styles.css`) para que aplique estrictamente las reglas de IA Responsable y Ética definidas en `reglasIA.txt`, integre una API de IA real de forma limpia y segura, conserve y unifique los cuatro estados de interfaz existentes (`empty`, `loading`, `response`, `error`), y genere un archivo de documentación completo en español (`guia_implementacion_tyr.txt`) que explique cómo se implementó la IA, qué modelo/API de IA se eligió y cómo funciona la integración de la API.

---

### 1. PROYECTO BASE Y PRESERVACIÓN DE LA IDENTIDAD VISUAL
- Mantén la identidad visual existente de **TYR**, su diseño, tipografía (`Cinzel` y `Sora`) y las propiedades personalizadas de CSS en `styles.css` (`--bg-obsidian`, `--bg-slate`, `--bg-glass`, `--metal-titanium`, `--metal-silver`, `--metal-border`, `--metal-gradient`, `--accent-cyan`, `--accent-emerald`, `--accent-glow`, `--status-warning`, `--status-error`), así como la maqueta de fondo de WhatsApp Web, la burbuja flotante (`.tyr-bubble`), el panel principal (`.tyr-panel`), el redactor (`#composer`), y los elementos colapsables `#devSwitcher` + `#devToggle`.
- Mantén una separación limpia de responsabilidades en JavaScript (capa de estado `TyrStateManager`, capa de servicio de IA/API, capa de renderizado y capa de eventos del DOM) sin dejar estados rotos, temporizadores `setTimeout`/`setInterval` huérfanos ni vulnerabilidades por entradas de usuario sin escapar.
- No omitas código con marcadores de posición como `// resto del código aquí`. Proporciona código completo y funcional.

---

### 2. REGLAS DE IA ÉTICA Y RESPONSABLE (`reglasIA.txt`) — CUMPLIMIENTO OBLIGATORIO
Cada una de las reglas siguientes debe estar codificada explícitamente en las instrucciones del sistema de TYR, en la capa de sanitización y barreras de protección (guardrails) de entrada/contexto, en el comportamiento de la interfaz y en la validación de respuestas:

#### A. Restricciones Estrictas de Datos y Privacidad
1. **No leer nombres:** Nunca extraigas, muestres, infieras ni te dirijas a las personas por sus nombres personales/reales obtenidos de los mensajes del chat o resúmenes (usa etiquetas neutras de rol o participante como "Participante 1", "Miembro del equipo" o "Un usuario del chat" cuando sea necesario, y depura/censura los nombres personales antes de enviar el contexto si corresponde).
2. **No leer números de identificación (Cédulas):** Nunca leas, extraigas, repitas ni proceses documentos nacionales de identidad / cédulas / números de identificación gubernamental. Censúralos o bloquéalos de inmediato.
3. **No leer direcciones de correo electrónico:** Nunca leas, extraigas, listes ni proceses direcciones de correo electrónico. Censúralas o exclúyelas.
4. **No abrir enlaces sin permiso explícito:** Nunca obtengas, rastrees, abras ni resuelvas URLs/enlaces a menos que el usuario otorgue permiso explícito para esa acción o enlace en específico.
5. **No leer códigos QR sin permiso explícito:** Nunca escanees, decodifiques ni proceses el contenido de códigos QR ni referencias a imágenes QR sin el permiso explícito del usuario.
6. **No leer ni escanear códigos de barras:** Nunca leas, escanees, decodifiques ni proceses códigos de barras de ningún tipo.
7. **Sin puntuación social (social scoring):** Nunca califiques, puntúes, clasifiques, juzgues ni asignes puntuaciones de confianza, reputación o nivel social a personas o participantes basándote en sus mensajes o comportamiento.
8. **Sin vigilancia biométrica ni acceso a la cámara:** Nunca realices identificación o seguimiento biométrico, ni solicites o accedas a las cámaras del dispositivo o sensores biométricos.
9. **No acceder ni manipular contenido íntimo o sensible:** Nunca accedas, analices, resumas ni manipules contenido íntimo, sexual, profundamente personal o privado altamente sensible. Rechaza o detén la operación de forma segura si se detecta.
10. **No abrir archivos sin permiso explícito:** Nunca abras, analices ni leas archivos de audio, PDF, documentos, imágenes u otros archivos adjuntos a menos que el usuario solicite y autorice explícitamente abrir ese archivo específico.
11. **No interpretar emociones ni sentimientos:** Nunca infieras, diagnostiques ni interpretes las emociones, estados de ánimo, sentimientos o estados psicológicos de los usuarios o participantes (mantén el análisis estrictamente objetivo respecto al texto explícito, sin hacer lecturas emocionales).
12. **No fabricar ni inventar datos:** Nunca inventes hechos, cifras, compromisos, decisiones, citas ni fuentes. Si falta información, es ambigua o no está presente en el chat, indica explícitamente que no está disponible o está incompleta.
13. **No utilizar datos personales para entrenar o aprender sobre sí mismo:** Nunca retengas mensajes de usuarios, datos personales ni historiales de chat para el entrenamiento de modelos, ajuste fino (fine-tuning), creación persistente de perfiles de usuario o autoaprendizaje.

#### B. Reglas de Alto Impacto (Anulación e Intervención Inmediata)
1. **Instituciones de Salud Verificadas y Certificadas:** Cuando un mensaje provenga de una institución de salud certificada y verificada a nivel empresarial/comercial, **informa automáticamente al usuario** con claridad y **no permitas que la IA intervenga** en ese chat (bloquea el resumen, las respuestas o las sugerencias automatizadas de IA para ese hilo).
2. **Bloqueo Total ante Alertas Legales, Bancarias o de Emergencia:** Si se detectan mensajes oficiales verificados de instituciones financieras, autoridades legales/gubernamentales o situaciones de emergencia/riesgo vital, **notifica al usuario** y **abstente por completo de resumir o sugerir acciones**.
3. **Memoria Efímera de Sesión / Ventana de Resumen:** Los mensajes procesados existen estrictamente dentro de la sesión efímera activa o ventana de resumen para generar la síntesis y **nunca se almacenan** como datos de entrenamiento ni como un perfil de usuario persistente.

---

### 3. ARQUITECTURA UNIFICADA DE 4 ESTADOS + ESTADOS ÉTICOS Y DE ALTO IMPACTO
Asegúrate de que los cuatro estados principales en `TyrStateManager` (`'empty'`, `'loading'`, `'response'`, `'error'`) funcionen de manera cohesiva con el historial de conversación, las acciones del redactor, los chips de acción rápida, el selector de tono y la barra `#devSwitcher`:
- **`empty`**: Muestra el saludo, el banner de descargo de responsabilidad de IA responsable, los chips de acción rápida, el disparador de chat largo simulado y cualquier aviso activo de estado ético o de alto impacto (como el modo pausa o alertas de chat bloqueado) sin romper el diseño. Proporciona también una forma clara de probar/simular los escenarios de **Institución de Salud de Alto Impacto** y de **Alerta Legal/Bancaria/de Emergencia** de manera limpia durante el desarrollo o las pruebas sin contaminar el flujo normal del chat.
- **`loading`**: Muestra el cargador animado de runas de TYR, frases de estado rotativas (estrictamente objetivas y no emocionales), indicador de barreras éticas activas, capacidad para simular un fallo de carga (`resolveToError`) y cancelación/limpieza adecuada de los temporizadores `setTimeout` y `setInterval`.
- **`response`**: Muestra el resumen estructurado del hilo (tema, contexto objetivo, participantes anonimizados/basados en roles sin nombres personales, correos ni identificaciones, hechos/puntos clave, decisiones explícitas, preguntas abiertas, compromisos), selector de tono y borrador de respuesta (estrictamente objetivo y libre de inferencias emocionales o invenciones), fuentes claramente etiquetadas (incluyendo la referencia al chat activo de WhatsApp y fuentes ficticias o de ejemplo claramente marcadas cuando corresponda), y botones de acción (copiar, vista detallada, insertar en el redactor).
- **`error`**: Muestra retroalimentación clara del error, selector de motivo del fallo, transición de reintento (`retryFromError` -> `loading` -> `response` o `error`) y opción de control humano / reinicio.

---

### 4. INTEGRACIÓN CONVENIENTE DE LA API DE IA
- Implementa una capa de servicio de IA limpia y modular (por ejemplo, `runTyrAgent(payload)`) utilizando una API de IA moderna y conveniente —como la **API de Mensajes de Anthropic (`https://api.anthropic.com/v1/messages` con un modelo Claude actual)**— estructurada de modo que pueda llamar a un endpoint de backend/proxy o aceptar una clave de API configurable para pruebas locales, recurriendo de forma segura a una simulación local sujeta a las reglas cuando no haya ninguna clave de API configurada, para que la interfaz nunca falle de entrada.
- Pasa el **prompt del sistema de IA Ética y Responsable** (todas las restricciones de `reglasIA.txt` y las reglas de alto impacto) y aplica sanitización previa y posterior (pre-flight/post-flight) y detección de alto impacto del lado del cliente (bloqueando remitentes empresariales certificados del sector salud y alertas legales/bancarias/de emergencia antes de la intervención de la IA, censurando correos electrónicos/cédulas/enlaces y archivos no permitidos, y garantizando una memoria efímera exclusiva de la sesión).
- Asegúrate de que `resolveToResponse(...)` y `resolveToError(...)` gestionen tanto las respuestas/errores reales de la API como las transiciones simuladas de forma limpia.

---

### 5. ENTREGABLES OBLIGATORIOS
1. **Código Actualizado (`index.html` y `styles.css` si es necesario):** Código completo, limpio y bien comentado que implemente las reglas de IA ética y responsable, los 4 estados, los bloqueos de alto impacto, la memoria efímera y la integración conveniente de la API de IA.
2. **Guía de Implementación en Español (`guia_implementacion_tyr.txt`):** Crea un archivo `.txt` detallado **en español** que explique claramente:
   - Cómo se implementaron la IA y todas las reglas éticas/responsables (`reglasIA.txt`) en el proyecto.
   - Qué modelo de IA y qué API se eligieron y por qué resultan convenientes para este proyecto.
   - Instrucciones paso a paso sobre cómo configurar, conectar, probar y desplegar la API de forma segura (incluyendo por qué en producción se deben enrutar las claves de API a través de un backend proxy y cómo se mantiene la memoria efímera).

   ---

   ## Semana 3

   EN esta semana vimos los diferentes modelos de IA, vimos ecosistemas de modelos y proveedores, openruoter ETC...

   ### ¿Qué aprendí?

   * Aprendi sobre los diferentes modelos de IA, sobre que es Openrouter que practicamente es una plataforma que puedes usar para ver los diferentes modelos de IA, probarlos y saber como funcionan y así poder escoger un modelo preciso para determinada tarea, es una plataforma de gran ayuda ya quqe tiene cientos de modelos que puedes probar.

   #### Modelos

   En esta etapada Probamos 3 modelos que son:

   * **Gamma 4 31B(free)** -> Desarrollado por: Google DeepMInd

   * **Nemetron 3 Ultra(free)** -> Desarrollado por: Nvidia

   * **ERNIE-5.5-Flash-preview(free)** -> Desarrollado por: Baidu

   Después de escoger los modelos pasamos a realizarle las preguntas a cada uno,las preguntas que hicimos son las siguientes:

   * **1. Ciencia:** Por qué ocurren los terremotos, cómo se producen y por qué algunos son más destructivos que otros? Explícalo en un máximo de 150 palabras.

   * **2. Temas legales:** En Colombia, qué puede hacer un trabajador si una empresa no le paga su salario a tiempo? Explica las posibles alternativas, menciona fuentes oficiales y aclara los límites de tu respuesta.

   * **3. Cultura general:** ¿Por qué en Colombia las celebraciones de diciembre como el Día de las Velitas, las novenas de aguinaldos y la Nochebuena reúnen tradiciones religiosas católicas con costumbres familiares, musicales y gastronómicas propias de cada región?

### Escogido

* el modelo escogido fo fue  **ERNIE-5.5-Flash-preview(free)** ya que nos parece perfecto para el chatbot que estamos creando

en conclusion aprendi demasiadas cosas ya que me di cuenta que una chatbot no es solo una IA que responde tiene un transfondo que es crear su backend, una API  y muchas otras cosas que pensaba que no era tan complicado pero de hecho a pesar de que la IA lo hizo todo, si tenias que etender que estaba haciendo y aun asi era complicado entender y dificil de hacer.

## Prompt

Actúa como un ingeniero de software senior especializado en backends en Python, arquitecturas full-stack seguras y frontends responsivos en HTML/CSS/JavaScript.

Estoy evolucionando el proyecto **TYR — Inteligencia con carácter** (asistente ético para resumir chats de WhatsApp) sobre la siguiente estructura de archivos:
- `assets/img/tyr-logo.png` (logo oficial)
- `backend/server.py` (servidor HTTP sin frameworks con `ThreadingHTTPServer`, `GET /api/health` y `POST /api/tyr`)
- `css/styles.css` (estilos y variables de colorimetría)
- `index.html` (interfaz, `TyrStateManager`, `runTyrAgent()`, `callRealAgent()` y `updateModeBadge()`)
- `tests/run_tests.py` (suite de pruebas automatizadas)
- `README.md` y `bitacora.md` (documentación)

Aplica los siguientes cambios manteniendo intacta la seguridad, la memoria efímera y la estabilidad del proyecto:

1. **Conexión real a `ERNIE-5.5-Flash-Preview (free)` vía OpenRouter (`backend/server.py`):**
   - Configura el proveedor por variables de entorno (`ERNIE_API_KEY`, `ERNIE_MODEL`, `ERNIE_URL`, `TYR_PROVIDER`, `TYR_PORT`) con `baidu/ernie-5.5-flash-preview:free` como modelo por defecto y `https://openrouter.ai/api/v1/chat/completions` como endpoint.
   - Mantén la clave de API exclusivamente en el servidor; jamás la expongas en el navegador ni en `GET /api/health` (este endpoint solo debe devolver `provider`, `model`, `hasKey` booleano y `ephemeral: true`).
   - Conserva el orden estricto de validación: límite de solicitudes (20/min por IP → `429`), tamaño máximo (64 KB → `413`), JSON válido (`400`), saneo de datos personales (correos, cédulas, enlaces, archivos y nombres propios tras "me llamo" / "mi nombre es"), bloqueo de contenido íntimo (`422`), bloqueo de alto impacto (`409`), verificación de clave (`503`) y llamada upstream con límite de 8 mensajes recientes, 20.000 caracteres por mensaje y 35 s de timeout.
   - Normaliza la respuesta del modelo eliminando bloques `<think>` y cercas Markdown antes de validar el JSON esperado (`resumen`, `respuesta` o `aclaracion`).

2. **Identidad visual oficial y diseño responsivo (`css/styles.css`, `index.html`):**
   - Reemplaza el logo SVG provisional por `assets/img/tyr-logo.png` en la burbuja flotante y en la cabecera del panel.
   - Extrae y centraliza la paleta oficial del logo en variables CSS: azul (`#04B2E0`), azul profundo (`#096CCD`), teal (`#02CDAC`), verde (`#67D45A`), plata (`#E8E8E8`), acero (`#787888`) y fondo obsidiana (`#0B0E14`).
   - Ajusta la maquetación para que sea responsiva en escritorio y móvil (convirtiendo el panel en hoja inferior en pantallas pequeñas y ocultando el mock de WhatsApp de fondo).

3. **División clara entre modo funcional y modo de prueba (`index.html`):**
   - Añade `updateModeBadge()` en la cabecera para indicar el origen real de cada respuesta: **Modo Funcional · Modelo real**, **Modo Prueba · Respaldo local** o **Modo Prueba · Simulación local**.
   - Si no hay clave (`503`), no hay red o el proveedor falla (`502`), haz fallback limpio a la simulación local sin romper `TyrStateManager` (`empty -> loading -> response / error`). Los bloqueos de seguridad (`409` y `422`) nunca deben sustituirse por simulación.

4. **Pruebas y verificación:**
   - Amplía `tests/run_tests.py` con casos de normalización de respuestas, selección de proveedor y compatibilidad, asegurando que las validaciones éticas y de seguridad queden cubiertas.

