# 🍽️ Chatbot de Catering con IA — Sabores & Eventos

Asistente virtual en Telegram para una empresa de catering que automatiza la atención al cliente: responde consultas sobre paquetes y precios, agenda reuniones, procesa fotos de referencia y notas de voz, todo con guardrails de seguridad.

**Impacto:** reemplaza ~3-4 horas diarias de trabajo manual de la coordinadora respondiendo consultas repetitivas.

---

## 🎬 Demo

Conversación real con el bot en Telegram: consulta de precios, agendamiento con confirmación por email, análisis de una foto de referencia, respuesta a nota de voz y bloqueo de un intento de prompt injection.

<img src="./assets/demo.gif" width="320" alt="Demo del chatbot en Telegram (vista previa 2x)" />

> ▶️ Vista previa acelerada (2x). Video completo: [assets/demo.mp4](./assets/demo.mp4)

---

## 🏗️ Arquitectura

```
Telegram Trigger
      │
   [Switch] ── clasifica el mensaje
   │    │    │
 imagen voz texto
   │    │    │
   │    │  [Preparar Contexto] ── inyecta fecha/hora real
   │    │    │
   │    │  [AI Agent] ─── Gemini 2.5 Flash
   │    │    │            + memoria (Supabase/Postgres)
   │    │    │            + 6 herramientas
   │    │  [Responder Telegram]
   │    │
   │  [Get Voz → Transcribir Gemini → AI Agent → Confirmar]
   │
 [Get Imagen → Analizar (Gemini Vision) → Registrar Sheets → Confirmar]
```

**Herramientas del agente:** Think · Google Sheets · HTTP Request (web) · Google Calendar (consultar + agendar) · Gmail.

---

## ✨ Características

- **Base de conocimiento** vía tool calling (Google Sheets + sitio web), sin vector store innecesario
- **Memoria persistente** por usuario (chat_id como session key, Postgres/Supabase)
- **Agendamiento real** en Google Calendar con confirmación por email
- **Visión**: analiza fotos de referencia y extrae estilo/colores/tipo/complejidad como JSON estructurado
- **Audio**: transcribe notas de voz y las procesa como texto
- **Guardrails**: bloquea prompt injection, redirige off-topic, protege info confidencial

---

## 🧩 Decisiones técnicas destacadas

**Manejo de fechas en LLMs.** El system message de n8n no evalúa expresiones y los LLMs inventan fechas de su entrenamiento. Solución: un nodo *Set* calcula la fecha real (`$now`, zona Chile) y la inyecta en el prompt del usuario, donde sí se evalúa. Resultado: el agente calcula correctamente "el próximo lunes".

**Salida estructurada sin Output Parser.** El nodo de análisis de imagen de Gemini no admite Output Parser. Se instruye a Gemini a devolver JSON puro y se extrae con `JSON.parse()`, garantizando datos estructurados para registrar en Sheets.

**Tool calling vs RAG.** Con datos pequeños y estructurados (precios, menús), el tool calling da más precisión que un vector store y permite actualizaciones en vivo desde una hoja de cálculo.

---

## 🚀 Cómo ejecutarlo

1. Importar `workflow.json` en n8n (v2.13+).
2. Reconectar credenciales: Telegram (BotFather), Gemini (Google AI Studio), Postgres (Supabase Session Pooler + SSL), Google OAuth (Sheets/Calendar/Gmail con scopes habilitados).
3. Configurar el Google Sheet con pestañas: `Paquetes`, `Menus`, `Servicios`, `Referencias Imagenes` (ver `/data`).
4. Modelo en los 3 nodos Gemini: `gemini-2.5-flash`.
5. Publicar el workflow.

Detalles completos en [`docs/`](./docs).

---

## 📁 Contenido

- `workflow.json` — workflow n8n completo (sin credenciales)
- `docs/` — documento de diseño de prompts y guardrails — `Chatbot_Sabores_y_Eventos.pdf`
- `data/` — CSVs de ejemplo para la base de conocimiento
- `assets/` — capturas y demo

---

## 🧰 Stack

`n8n` · `Gemini 2.5 Flash` · `Supabase (PostgreSQL)` · `Telegram Bot API` · `Google Workspace APIs`
