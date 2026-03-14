# 🤖 Análisis Automatizado de Sentimiento de Tweets
## Proyecto Final — Automation IA · Coderhouse
### MafeTech — María Fernanda Moreno

---

## Descripción del proyecto

Sistema de automatización completo en n8n que monitorea una hoja de Google Sheets con tweets relacionados con un negocio. Cada vez que se agrega una nueva fila (un nuevo tweet), el workflow se activa automáticamente, clasifica el sentimiento con un primer LLM (Gemini), y según el resultado dirige el flujo hacia dos ramas diferenciadas. Un segundo LLM genera análisis detallados y respuestas sugeridas para el equipo de Community Management. Finalmente, se envía una notificación por Gmail y se registran los resultados en una hoja de log.

---

## Estructura del proyecto

```
/
├── workflow.json          ← Exportación del workflow n8n (sin credenciales)
├── prompts.txt            ← Prompts de todos los nodos LLM
├── README.md              ← Este archivo
├── documentacion.pdf      ← Documentación técnica completa con diagramas
└── /evidencias/
    ├── captura_workflow_completo.png
    ├── captura_tweet_negativo.png
    ├── captura_tweet_positivo.png
    ├── captura_tweet_neutral.png
    ├── email_negativo_recibido.png
    ├── email_positivo_recibido.png
    └── log_resultados_sheet.png
```

---

## Arquitectura del workflow

```
[Google Sheets Trigger] ← Evento: nueva fila en hoja "Tweets"
         ↓
[Normalizar Datos (Set)] ← Extrae: tweet_texto, tweet_id, timestamp
         ↓
[¿Tweet no vacío? (IF)] ← Validación de entrada
    ↓ TRUE
[LLM 1 — Clasificador (Gemini)] ← gemini-2.5-flash
    Salida: {"sentiment":"NEGATIVO","score":0.98}
         ↓
[Parsear Clasificación (Code)] ← try/catch + fallback por keywords
         ↓
[¿Es NEGATIVO? (IF)] ← Lee campo "sentiment"
     ↓ TRUE                        ↓ FALSE
[LLM 2A — Analizador NEG]    [LLM 2B — Analizador POS]
  gemini-2.5-flash               gemini-2.5-flash
  summary + reasons +            summary + highlights +
  urgency + draft_response       action + draft_response
         ↓                              ↓
[Parsear Análisis NEG]         [Parsear Análisis POS]
         ↓                              ↓
[Email Alerta NEGATIVO]        [Email Notif POSITIVO]
  🚨 Gmail HTML                  ✅ Gmail HTML
         ↓                              ↓
[Log Negativo en Sheets]       [Log Positivo en Sheets]
  Hoja: Log_Resultados           Hoja: Log_Resultados
```

---

## Requisitos previos

- n8n v1.x o superior (local Docker o cloud)
- Cuenta de Google con acceso a Google Sheets y Gmail
- API Key de Google Gemini (https://aistudio.google.com/apikey)

---

## Pasos para importar y ejecutar

### 1. Importar el workflow en n8n

1. Abrir n8n en el navegador (`http://localhost:5678` si es local)
2. Ir a **Workflows** → botón **⋯** → **Import from file**
3. Seleccionar `workflow.json`
4. El workflow se importa con todos los nodos y conexiones

### 2. Configurar credenciales

Las credenciales **nunca se incluyen** en el JSON. Configurarlas en n8n:

#### Google Sheets OAuth2
1. **Settings** → **Credentials** → **Add credential** → `Google Sheets OAuth2 API`
2. Seguir el flujo de autorización con tu cuenta Google
3. Asignar a los nodos: `Google Sheets Trigger`, `Log Negativo en Sheets`, `Log Positivo en Sheets`

#### Gmail OAuth2
1. **Add credential** → `Gmail OAuth2`
2. Autorizar con tu cuenta Google
3. Asignar a los nodos: `Email Alerta NEGATIVO`, `Email Notif POSITIVO`

#### API Key de Gemini
No requiere credencial en n8n. Se configura directamente en la URL de los 3 nodos HTTP Request (LLM 1, LLM 2A, LLM 2B).

En cada nodo, reemplazar `TU_GEMINI_API_KEY_AQUI` por tu API key real:
```
https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=TU_GEMINI_API_KEY_AQUI
```

### 3. Preparar Google Sheets

Crear una Google Spreadsheet con dos pestañas:

**Pestaña `Tweets`** — donde se cargan los tweets a analizar:
| A | B |
|---|---|
| `tweet_id` | `tweet_texto` |

**Pestaña `Log_Resultados`** — se llena automáticamente:
| A | B | C | D | E | F | G | H | I |
|---|---|---|---|---|---|---|---|---|
| `tweet_id` | `tweet_texto` | `sentiment` | `confidence_score` | `analysis_summary` | `rama` | `draft_response` | `procesado_en` | `email_enviado` |

### 4. Configurar el ID del Spreadsheet

En los nodos que usan Google Sheets, reemplazar `TU_GOOGLE_SHEET_ID_AQUI` con el ID real de tu spreadsheet. El ID está en la URL:
```
https://docs.google.com/spreadsheets/d/[ESTE_ES_EL_ID]/edit
```

### 5. Configurar el email de destino

En los nodos `Email Alerta NEGATIVO` y `Email Notif POSITIVO`, cambiar el campo **Para** por tu email real.

### 6. Activar el workflow

1. Verificar que todas las credenciales estén asignadas (sin íconos de error)
2. Hacer clic en el toggle **Inactive → Active**
3. El trigger comenzará a monitorear la hoja cada minuto

---

## Tweets de prueba

Para reproducir las 3 ejecuciones requeridas, agregar estos tweets en la pestaña **Tweets** de a uno por vez (esperar 1-2 minutos entre cada uno para respetar el rate limit de la API gratuita de Gemini):

```
# Tweet NEGATIVO
tweet_id: test_001
tweet_texto: Pedí hace 15 días y el producto llegó roto. El servicio al cliente no responde. Pésima experiencia, no lo recomiendo.

# Tweet POSITIVO
tweet_id: test_002
tweet_texto: Acabo de recibir mi pedido y estoy fascinada! La calidad supera todas mis expectativas. 100% recomendado!

# Tweet NEUTRAL
tweet_id: test_003
tweet_texto: El producto es bueno pero el precio me parece elevado comparado con la competencia.
```

---

## Descripción de nodos

| Nodo | Tipo | Función |
|------|------|---------|
| Google Sheets Trigger | googleSheetsTrigger | Detecta nuevas filas en hoja "Tweets" |
| Normalizar Datos | set | Estandariza campos: tweet_texto, tweet_id, procesado_en |
| Tweet no vacío? | if | Valida que el tweet no esté vacío |
| LLM 1 — Clasificador | httpRequest → Gemini | Clasifica sentimiento: POSITIVO/NEGATIVO/NEUTRAL con score |
| Parsear Clasificación | code | Parsea JSON de Gemini con try/catch y fallback por keywords |
| ¿Es NEGATIVO? | if | Condicional principal: deriva el flujo según sentiment |
| LLM 2A — Analizador NEGATIVO | httpRequest → Gemini | Genera summary, reasons, urgency y draft_response para CM |
| LLM 2B — Analizador POSITIVO | httpRequest → Gemini | Genera summary, highlights, action y draft_response |
| Parsear Análisis NEGATIVO | code | Parsea respuesta del LLM 2A con extracción de JSON por regex |
| Parsear Análisis POSITIVO | code | Parsea respuesta del LLM 2B con extracción de JSON por regex |
| Email Alerta NEGATIVO | gmail | Envía email HTML con alerta roja al equipo de CM |
| Email Notif POSITIVO | gmail | Envía email HTML con notificación verde al equipo de CM |
| Log Negativo en Sheets | googleSheets | Registra resultado en hoja Log_Resultados |
| Log Positivo en Sheets | googleSheets | Registra resultado en hoja Log_Resultados |

---

## Manejo de errores

El workflow implementa múltiples capas de robustez:

1. **Validación de entrada**: el nodo `Tweet no vacío?` evita procesar filas vacías
2. **Try/catch en parseo JSON**: los nodos Code tienen fallback si Gemini devuelve formato inesperado
3. **Extracción de JSON por regex**: `cleaned.match(/\{[\s\S]*\}/)` extrae el objeto JSON aunque haya texto antes o después
4. **Fallback de clasificación**: si el JSON no parsea, se buscan keywords (NEGATIVO/POSITIVO) en texto plano
5. **Fallback de valor**: valores inesperados del LLM son reemplazados por NEUTRAL

---

## Nota sobre rate limits

La API gratuita de Gemini tiene un límite de 20 requests por minuto con el modelo `gemini-2.5-flash`. Para evitar el error 429, se recomienda agregar los tweets de a uno por vez con al menos 1-2 minutos de separación entre cada uno.

---

## Seguridad

- ✅ No se incluyen credenciales en el workflow.json
- ✅ La API key de Gemini se configura directamente en cada nodo (no hardcodeada en el repositorio)
- ✅ Las credenciales OAuth2 se gestionan exclusivamente desde n8n Credentials
- ✅ El email de notificación se configura manualmente en cada nodo Gmail

---

## Autor

**María Fernanda Moreno**  
GitHub: github.com/MafeTech24
