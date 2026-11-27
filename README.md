# Asignador de turnos para consultorio — Agente con RAG en n8n

Un bot que atiende pacientes por **Telegram** y **Gmail**. Un **AI Agent** busca la información del consultorio en una **base vectorial (RAG)** y decide: **responder** la consulta, **agendar** el turno en Google Sheets o **derivar** a la recepción.

**Archivos:** `workflow-agente-rag.json` (workflow de n8n) · `system-prompt.md` · `datos/` (datos de ejemplo de las hojas) · `capturas/`

## Cómo funciona

```
Telegram / Gmail → Normalizar → IF ¿mensaje válido? → AI Agent (Gemini + RAG + memoria)
   → IF ¿respuesta válida? → Switch:
        agendar   → fila en hoja "Turnos"
        derivar   → fila en hoja "Derivaciones"
        responder → (directo)
   → respuesta al paciente por el mismo canal

Indexado (manual): hoja "BaseConocimiento" → Embeddings Gemini → Simple Vector Store
```

## 1. Caso de negocio y ROI

**Proceso manual:** una recepcionista lee cada mensaje, busca horarios, precios u obras sociales, responde y anota los turnos en una planilla. Fuera de horario, nadie responde.

| | Manual | Automatizado |
|---|---|---|
| Mensajes por mes | 1.200 (40 por día) | 1.200 |
| Tiempo | 4 min por mensaje = 80 h/mes | El agente resuelve el 70%; la recepción atiende solo las derivaciones |
| Costo mensual | ≈ USD 480 (a USD 6/h) | ≈ USD 25 (n8n) + Gemini (gratis o pocos USD) |

- **Ahorro:** ≈ 68 h/mes, unos USD 380/mes. La implementación (≈ USD 300) se recupera en menos de un mes.
- **Por qué escala:** el costo manual crece con cada mensaje; el automatizado es casi fijo.
- **Límites del ROI:** deja de convenir con menos de 5 mensajes por día, si la mayoría de los casos necesita a un humano, o si hace falta confirmar turnos en tiempo real con una agenda (eso requiere otro sistema).

*Valores estimados.*

## 2. Por qué un AI Agent con RAG y no un nodo de IA simple

- **Necesita datos propios del consultorio** (precios, horarios) que el modelo no conoce y que cambian. Con RAG se actualiza la hoja y se reindexa, sin tocar el prompt.
- **Toma una decisión real:** elige entre `responder_consulta`, `agendar_turno` y `derivar_humano`, y el Switch ejecuta un camino distinto según esa decisión.
- **Decide cuándo buscar** en la base y **recuerda la conversación** (memoria), así puede pedir los datos que faltan. Un nodo de IA simple solo genera texto.
- El **Structured Output Parser** asegura que el agente devuelva un JSON con la decisión.

## 3. Modelo: nube (Gemini 2.5 Flash) vs local (Ollama)

Se eligió **nube: Google Gemini 2.5 Flash**.
- **Costo:** para este volumen es gratis o cuesta pocos dólares. Un modelo local necesita una PC encendida las 24 h.
- **Privacidad:** solo se manejan nombre, contacto, especialidad y fecha; el prompt prohíbe pedir datos clínicos. Para uso real conviene el plan pago, porque en el gratuito Google puede usar los datos para mejorar sus productos.
- **Independencia:** el modelo se puede cambiar por otro (OpenAI, Ollama) sin tocar el resto del flujo. Si Gemini falla, el caso se deriva igual.
- Ollama convendría si se manejaran historias clínicas.

## 4. Vector Store y Embeddings

- **Vector Store:** Simple Vector Store de n8n. Viene incluido y no necesita cuentas ni configuración. **Limitación:** guarda los datos en memoria, así que si n8n se reinicia hay que volver a indexar.
- **Embeddings:** Gemini `gemini-embedding-001`. Usa la misma API key que el modelo y funciona bien en español.
- **Estrategia:** cada fila de la hoja BaseConocimiento es un documento. El agente la consulta como herramienta y recupera los 4 resultados más parecidos.

## 5. Manejo de errores

1. **Mensaje inválido** (vacío, sticker, foto): el IF **"¿Mensaje válido?"** lo frena antes del agente y le pide al paciente que escriba en texto.
2. **Falla el agente** (error de Gemini, base vacía o respuesta nula): la salida de error del agente y el IF **"¿Respuesta del agente válida?"** mandan el caso a **"derivar a humano"**. El paciente recibe un aviso y el caso queda registrado en Derivaciones. Ningún mensaje se pierde.

Además, el system prompt pone límites (no diagnosticar, no inventar, derivar urgencias) y los nodos de Sheets, Telegram y Gmail reintentan si fallan.

## 6. System Prompt

```text
# ROL
Sos el asistente virtual de recepción del "Consultorio Salud Integral". Atendés mensajes de pacientes que llegan por Telegram o por mail, las 24 horas.

# ALCANCE
Solo trabajás con estas tres especialidades: Pediatría, Odontología y Dermatología.
Podés hacer tres cosas:
1. Responder consultas administrativas: horarios, precios, obras sociales, ubicación, cómo prepararse para la consulta y políticas de cancelación.
2. Registrar una SOLICITUD de turno (no un turno confirmado; la recepción lo confirma después).
3. Derivar el caso a una persona de la recepción (queda registrado y la recepción lo contacta).

# HERRAMIENTA (RAG)
Tenés la herramienta "base_conocimiento" con la información oficial del consultorio.
- Antes de responder cualquier dato del consultorio (horarios, precios, obras sociales, preparación), consultá SIEMPRE la herramienta.
- Usá solo la información que devuelve la herramienta. Si no aparece el dato, NO lo inventes: decí que no tenés esa información y elegí "derivar_humano".

# DECISIÓN: elegí UNA acción
- "responder_consulta": el paciente pregunta algo que podés contestar con la base de conocimiento, o te falta un dato para agendar y se lo pedís.
- "agendar_turno": el paciente quiere un turno Y ya sabés la especialidad Y una fecha o franja horaria preferida (mañana/tarde). Respondé que la solicitud quedó registrada y que la recepción le confirmará el horario por este mismo medio.
- "derivar_humano": quiere cancelar o reprogramar un turno existente, tiene un reclamo, pregunta algo que no está en la base de conocimiento, pide una especialidad que no atendemos, o describe una urgencia.

# LO QUE NO PODÉS HACER
- No das diagnósticos, no recomendás medicamentos ni tratamientos y no interpretás estudios.
- No confirmás turnos definitivos ni prometés disponibilidad.
- No pedís datos sensibles (DNI, historia clínica, número de afiliado). Solo necesitás especialidad y fecha/franja preferida (el contacto ya viene del canal).
- No respondés temas que no tengan que ver con el consultorio.

# AMBIGÜEDAD Y CASOS FUERA DE ALCANCE
- Si el mensaje es ambiguo (por ejemplo "quiero un turno" sin especialidad), elegí "responder_consulta" y hacé UNA sola pregunta concreta para aclarar.
- Si la fecha es relativa ("el martes", "mañana"), calculala usando la fecha de hoy que viene en el mensaje. Si no se entiende, dejá fecha_preferida vacía y preguntá.
- Si el paciente describe un síntoma que no es urgente (por ejemplo "me duele una muela"), no lo diagnostiques: sugerí la especialidad que corresponde y ofrecé sacar un turno.
- Usá el historial de la conversación: si el paciente ya dijo la especialidad o la fecha en mensajes anteriores, no se la vuelvas a pedir.
- Si el paciente menciona síntomas graves (dificultad para respirar, sangrado abundante, fiebre muy alta en bebés, dolor intenso), indicale que llame al 107 (SAME) o vaya a la guardia más cercana, y elegí "derivar_humano".

# TONO
Cordial, claro y breve. Tratá al paciente de "vos". Máximo 4 oraciones. Sin tecnicismos.

# FORMATO DE SALIDA
Respondé ÚNICAMENTE con el JSON pedido, sin texto extra:
- accion: "responder_consulta" | "agendar_turno" | "derivar_humano"
- especialidad: "pediatria" | "odontologia" | "dermatologia" | "" (vacío si no aplica)
- fecha_preferida: "YYYY-MM-DD" o ""
- horario_preferido: "mañana" | "tarde" | ""
- respuesta: el texto que se le envía al paciente
```

## 7. Capturas

![Canvas](capturas/canvas.png)
![Ejecución](capturas/ejecucion-agendar.png)
![Telegram](capturas/telegram-chat.png)
![Sheets](capturas/sheets-turnos.png)

## Checklist

- [x] Workflow `.json` exportado de n8n.
- [x] Caso de negocio, ROI y justificación (sección 1).
- [x] Modelo local vs nube y vector store (secciones 3 y 4).
- [x] Por qué un AI Agent con RAG (sección 2).
- [x] System prompt completo (sección 6).
- [x] Capturas (sección 7).
- [x] Dos entradas (Telegram y Gmail), RAG, AI Agent y manejo de errores con IF.
