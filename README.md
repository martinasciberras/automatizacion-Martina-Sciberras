# automatizacion-Martina-Sciberras
# Stikerizalo — Sistema de Pedidos Automatizado
### Proyecto Final · Curso IA Automation · n8n + LLMs

## Descripción general

Stikerizalo es un workflow automatizado en n8n que gestiona el procesamiento de pedidos de una tienda de stickers personalizados. El sistema detecta nuevos pedidos en Google Sheets, los clasifica con IA, los analiza si están incompletos, genera mensajes de atención al cliente, y los registra en Trello — todo sin intervención manual.
 
LINK GOOGLE SHEETS: https://docs.google.com/spreadsheets/d/1oxMDaKXPLpLgRn0mHKCk7rVpSAJwZ8IumgYsmcwfD_o/edit?usp=sharing
---

## Arquitectura del workflow

```
Google Sheets (trigger)
    │
    ▼
Filtro: ¿Pedido confirmado? (listo = "si")
    │
    ▼
Generar/Validar ID Pedido (Code node)
    │
    ▼
Trello - Obtener Tarjetas Existentes
    │
    ▼
Verificar Duplicado (Code node)
    │
    ├── [Duplicado] → Telegram: Alerta Pedido Duplicado
    │
    └── [Nuevo] → LLM 1: Clasificador de Pedidos (Groq / llama-3.1-8b-instant)
                      │
                      ▼
              Clasificar Resultado LLM (Switch)
                      │
          ┌───────────┼───────────────────┐
          │           │                   │
        CLARO      CONFUSO           Inesperado
          │           │                   │
          ▼           ▼                   ▼
    ¿Mayorista   LLM 2: Analizador   Telegram: Error
    o minorista?  Pedidos Confusos    Respuesta LLM
          │    (Groq / llama-3.1)
    ┌─────┴─────┐      │
    │           │      ▼
Mayorista  Minorista  LLM 3: Gemini - Mensaje Sugerido
    │           │      │
    ▼           ▼      ▼
Preparar    Preparar  Telegram: Alerta Pedido Confuso
 Datos       Datos
    │           │
    ▼           ▼
Trello:    Trello:
Tarjeta    Tarjeta
Mayorista  Minorista
    │           │
    └─────┬─────┘
          ▼
  Telegram: Confirmar Pedido Creado
```

---

## Nodos y su función

| Nodo | Tipo | Función |
|---|---|---|
| Trigger - Nuevo Pedido Google Sheets | Google Sheets Trigger | Detecta filas nuevas o actualizadas en la hoja "PEDIDOS STIKERIZALO" |
| Filtro - ¿Pedido Confirmado? | Filter | Solo avanza si la columna `listo` contiene `si` |
| Generar/Validar ID Pedido | Code (JS) | Valida el pedido_id existente o genera uno nuevo con timestamp |
| Trello - Obtener Tarjetas Existentes | HTTP Request | Descarga todas las tarjetas del board para verificar duplicados |
| Verificar Duplicado | Code (JS) | Compara el pedido_id contra los nombres de tarjetas existentes |
| ¿Pedido Ya Existe? | If | Bifurca el flujo: duplicado vs. pedido nuevo |
| LLM 1 - Clasificador de Pedidos | HTTP Request → Groq API | Clasifica el pedido como CLARO o CONFUSO según la descripción |
| Clasificar Resultado LLM | Switch | Enruta según la respuesta del LLM 1 (CLARO / CONFUSO / inesperado) |
| LLM 2 - Analizador de Pedidos Confusos | HTTP Request → Groq API | Analiza qué información falta en pedidos confusos, devuelve JSON estructurado |
| LLM 3 - Géminis - Mensaje Sugerido Cliente | Google Gemini node | Genera un mensaje amigable para el cliente solicitando la información faltante |
| ¿Mayorista o minorista? | If | Separa pedidos según cantidad (> 49 = mayorista) |
| Preparar Datos Mayorista / Minorista | Edit Fields | Agrega el campo `tipo_pedido` al item |
| Trello - Crear Tarjeta Mayorista / Minorista | Trello | Crea la tarjeta con nombre, descripción y etiqueta de urgencia |
| Telegram - Alerta Pedido Duplicado | Telegram | Notifica al operador si el pedido ya existe |
| Telegram - Alerta Pedido Confuso | Telegram | Envía análisis de LLM 2 + mensaje sugerido de LLM 3 al operador |
| Telegram - Error Respuesta Inesperada LLM | Telegram | Notifica si el LLM devuelve una respuesta fuera de lo esperado |
| Telegram - Confirmar Pedido Creado | Telegram | Confirma que la tarjeta fue creada exitosamente en Trello |

---

## Requisitos previos

- n8n v1.0 o superior (self-hosted o cloud)
- Cuenta en [Groq](https://console.groq.com) con API key activa
- Cuenta en [Google AI Studio](https://aistudio.google.com) con acceso a Gemini API
- Bot de Telegram creado con [@BotFather](https://t.me/BotFather)
- Cuenta de Trello con API key y token
- Google Sheets con la estructura de columnas detallada abajo

---

## Estructura requerida de Google Sheets

La hoja debe llamarse **"PEDIDOS STIKERIZALO"** con las siguientes columnas en orden:

| Columna | Campo | Ejemplo |
|---|---|---|
| A | pedido_id | STK-001 |
| B | nombre | Sofía |
| C | apellido | Ahumada |
| D | email | sofia@gmail.com |
| E | telefono | 3875998664 |
| F | instagram | @sofiaah |
| G | producto | sticker_personalizado |
| H | cantidad | 50 |
| I | urgencia | normal / urgente |
| J | descripcion | Descripción detallada del pedido |
| K | listo | si / (vacío) |

> El workflow solo procesa filas donde la columna `listo` contiene exactamente `si` en minúscula.

---

## Instalación y configuración

### 1. Importar el workflow

1. Abrí n8n y andá a **Workflows → Import from file**
2. Seleccioná el archivo `workflow.json` incluido en este ZIP
3. Hacé click en **Import**

### 2. Configurar credenciales

Navegá a **Settings → Credentials** en n8n y creá las siguientes:

#### Groq API (para LLM 1 y LLM 2)
- Tipo: **Header Auth**
- Nombre: `Groq API`
- Header name: `Authorization`
- Header value: `Bearer TU_GROQ_API_KEY`

> Obtené tu API key en: https://console.groq.com/keys

#### Google Gemini (para LLM 3)
- Tipo: **Google Gemini (PaLM) Api**
- Nombre: `Google Gemini account`
- API Key: `TU_GEMINI_API_KEY`

> Obtené tu API key en: https://aistudio.google.com/app/apikey

#### Telegram Bot
- Tipo: **Telegram API**
- Nombre: `Telegram account`
- Access Token: `TU_TELEGRAM_BOT_TOKEN`

> Creá un bot con @BotFather en Telegram y copiá el token. Para obtener tu chat_id, enviá un mensaje al bot y consultá `https://api.telegram.org/botTU_TOKEN/getUpdates`

#### Trello
- Tipo: **Trello API**
- Nombre: `Trello account`
- API Key: `TU_TRELLO_API_KEY`
- API Token: `TU_TRELLO_TOKEN`

> Obtené las credenciales en: https://trello.com/app-key

#### Google Sheets
- Tipo: **Google Sheets Trigger account** (OAuth2)
- Seguí el flujo de autorización de Google en n8n

### 3. Configurar variables de entorno

En n8n andá a **Settings → Variables** y creá:

```
TELEGRAM_CHAT_ID = tu_chat_id_de_telegram
```

Luego en cada nodo Telegram, el campo "Chat ID" debe contener: `{{ $vars.TELEGRAM_CHAT_ID }}`

### 4. Configurar el board de Trello

En el nodo **Trello - Obtener Tarjetas Existentes**, reemplazá el ID del board en la URL:
```
https://api.trello.com/1/boards/TU_BOARD_ID/cards
```

Para obtener el ID del board: abrí el board en Trello, agregá `.json` al final de la URL y buscá el campo `"id"`.

En los nodos **Trello - Crear Tarjeta Mayorista/Minorista**, configurá:
- **Board**: tu board de Trello
- **List**: la lista donde se crearán las tarjetas
- **Labels**: recreá las etiquetas "urgente" y "normal" en tu board y actualizá los IDs en el campo `Identificadores de etiqueta`

### 5. Activar el workflow

1. Abrí el workflow importado
2. Hacé click en el toggle **Inactive → Active** (esquina superior derecha)
3. El trigger comenzará a hacer polling cada minuto

---

## Cómo probar el workflow

### Prueba 1 — Pedido CLARO (debe crear tarjeta en Trello)
Agregá esta fila en Google Sheets y esperá hasta 1 minuto:

| pedido_id | nombre | apellido | producto | cantidad | urgencia | descripción | listo |
|---|---|---|---|---|---|---|---|
| STK-TEST1 | Juan | Pérez | sticker_personalizado | 10 | normal | 10 stickers tamaño A6, diseño logo empresa fondo blanco, formato PNG | si |

**Resultado esperado:** Tarjeta creada en Trello + Telegram confirma creación.

### Prueba 2 — Pedido CONFUSO (debe activar rama de análisis)
Agregá esta fila:

| pedido_id | nombre | apellido | producto | cantidad | urgencia | descripcion | listo |
|---|---|---|---|---|---|---|---|
| STK-TEST2 | Ana | López | sticker_personalizado | 5 | urgente | stickers lindos | si |

**Resultado esperado:** Telegram recibe análisis de LLM 2 + mensaje sugerido de Gemini.

### Prueba 3 — Pedido DUPLICADO (debe alertar sin crear tarjeta)
Agregá nuevamente STK-TEST1 (mismo pedido_id que ya fue procesado):

| pedido_id | nombre | apellido | ... | listo |
|---|---|---|---|---|
| STK-TEST1 | Juan | Pérez | ... | si |

**Resultado esperado:** Telegram recibe alerta de pedido duplicado. No se crea tarjeta en Trello.

---

## Prompts utilizados

Ver archivo `prompts.txt` incluido en el ZIP.

---

## Limitaciones conocidas

- El board de Trello soporta hasta ~1000 tarjetas para la verificación de duplicados. Para volúmenes mayores se recomienda migrar a una base de datos.
- El LLM clasificador puede devolver respuestas inesperadas en descripciones muy cortas o ambiguas. El flujo maneja este caso enviando una alerta al operador.
- El mensaje sugerido por Gemini está pensado para que el operador lo copie y envíe manualmente por Instagram al cliente.
- La columna `listo` es sensible a mayúsculas: debe contener exactamente `si` en minúscula.

---

## Archivos incluidos en el ZIP

```
entrega-stikerizalo/
├── README.md              ← este archivo
├── workflow.json          ← workflow exportado desde n8n
├── prompts.txt            ← prompts completos de cada nodo LLM
└── evidencias/
    ├── captura_flujo_general.png
    ├── prueba_pedido_claro.png
    ├── prueba_pedido_confuso.png
    └── prueba_pedido_duplicado.png
```

---

*Proyecto Final · Curso IA Automation · Stikerizalo © 2025*
