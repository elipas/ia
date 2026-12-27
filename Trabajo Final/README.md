# Autonova: Lead Router automotriz con agente de IA

Proyecto Final, Coderhouse. Automatización en n8n que recibe leads de distintos orígenes, los valida, los califica con un AI Agent, avisa por mail al concesionario correcto y deja registro de cada decisión en Google Sheets.

Autonova es una empresa **ficticia**. Los volúmenes y costos de este documento son **supuestos de trabajo**.

## 1. El problema

Hoy una persona del call center comercial revisa formularios, el bot, los chats, Facebook y Mercado Libre. Por cada lead lee el mensaje, decide la prioridad y el concesionario, y lo reenvía por mail.

Consecuencias: demora en el primer contacto, criterios de prioridad distintos según quién atiende y leads que quedan sin derivar.

## 2. ROI

### Supuestos

| Variable | Valor |
|---|---|
| Volumen | 1.500 leads/mes (unos 50 por día) |
| Gestión manual por lead | 8 min |
| Costo hora cargada | USD 8 |
| Leads que requieren intervención humana con automatización | 15 % (8 min cada uno) |
| Control rápido del resto | 1 min cada uno |
| Servidor n8n | USD 40/mes |
| Mantenimiento | 6 h/mes a USD 15 = USD 90 |
| Implementación | 60 h a USD 15 = USD 900 (una vez) |

El tiempo comercial del asesor (llamar y vender) no se cuenta: no cambia.

### Cálculo mensual

| Concepto | Manual | Automatizado |
|---|---|---|
| Horas humanas | 200 h | 51 h |
| Costo de personas | USD 1.600 | USD 410 |
| Infraestructura y mantenimiento | 0 | USD 130 |
| Modelo en la nube | 0 | USD 0 en desarrollo; aprox. USD 1,35 en producción de pago |
| **Total** | **USD 1.600** | **aprox. USD 541** |

- **Ahorro:** aprox. USD 1.059/mes.
- **Recupero de la inversión:** menos de 1 mes.
- **Primer año:** aprox. USD 11.800 netos.

Costo del modelo en producción: el desarrollo y la demo usan el plan gratuito de Gemini. Para dimensionar un despliegue de pago se tomó como referencia un modelo económico de la misma categoría: 6.000 tokens de entrada y 600 de salida por lead, a USD 0,10 y USD 0,50 por millón (precio de lista de Claude Haiku 5.5, consultado en diciembre de 2026). Antes de contratar hay que verificar el precio vigente del modelo elegido; el costo total no cambia las conclusiones porque es mínimo frente al costo de personas.

### Por qué escala mejor que el proceso manual

El costo manual crece en proporción a los leads: duplicar el volumen exige duplicar horas. En la solución, el costo fijo casi no cambia y cada lead adicional cuesta cerca de 2 minutos humanos en promedio. Además atiende de noche y fines de semana.

### Límites del ROI

- **Volumen bajo:** cada lead automatizado ahorra unos USD 0,79. Para cubrir los costos fijos hacen falta unos **165 leads/mes**, y unos **260** si se amortiza la implementación en 12 meses. Por debajo de eso conviene seguir manual.
- **Mucha derivación humana:** si los mensajes son tan pobres que casi todo va a revisión, el ahorro desaparece. Hay que medir el porcentaje real en la bitácora.
- **Cambios frecuentes:** si cambian seguido los orígenes o sus APIs, el mantenimiento supera lo estimado.
- **Qué no conviene automatizar:** reclamos legales, accidentes y la negociación de venta quedan en manos de personas.

## 3. Arquitectura

```mermaid
flowchart LR
  A[Webhook: webs, bot, chats, Facebook] --> N[Normalizar]
  B[API Mercado Libre cada 10 min] --> M[Normalizar ML] --> D[Descartar ya procesados]
  N --> V[Validar]
  D --> V
  V --> W{Entró por webhook?}
  W -- sí --> R[Responder 202 o 400]
  W -- no --> L
  R --> L[Procesar de a uno]
  L --> I{Válido?}
  I -- no --> RR[Bitácora: rechazado]
  I -- sí --> C[Leer concesionarios] --> S[Quitar datos personales] --> G[AI Agent]
  G --> RN[Reglas de negocio]
  RN --> X{Descartar?}
  X -- sí --> BT[Bitácora]
  X -- no --> U{Nutrir?}
  U -- sí --> MC[Mail al cliente] --> BT
  U -- no --> MA[Mail al asesor o supervisor] --> BT
```

### Entradas

| Origen | Mecanismo | Autenticación |
|---|---|---|
| Web de la marca, webs de concesionarios, bot, chats, Facebook | Webhook `POST /webhook/autonova/leads` | API Key en header `X-API-Key` |
| Mercado Libre | HTTP Request a `/vis/users/{id}/leads/buyers`, cada 10 min | OAuth2 en producción; en la demo se lee un archivo simulado |
| Concesionarios, catálogo, historial | Google Sheets | OAuth2 |

Facebook Lead Ads entra por el mismo webhook mediante un conector que envíe los datos del formulario. La conexión directa con Meta no está incluida.

**Sobre Mercado Libre:** la API real requiere una cuenta de vendedor con publicaciones y una app con OAuth2. Para la demo, el HTTP Request apunta a un archivo con la misma estructura que la respuesta documentada de la API: `mocks/mercadolibre_leads.json`, publicado en GitHub (`https://raw.githubusercontent.com/elipas/ia/main/Trabajo%20Final/mocks/mercadolibre_leads.json`). Pasar a producción implica cambiar la URL, poner el `user_id` del vendedor y asignar la credencial OAuth2.

### Contrato del webhook

```json
{
  "origen": "WEB_MARCA | WEB_CONCESIONARIO | BOT | CHAT_CONCESIONARIO | FACEBOOK",
  "nombre": "Laura Gómez",
  "email": "laura@example.com",
  "telefono": "+54 9 11 5555-1234",
  "mensaje": "Quiero precio y test drive",
  "modelo": "Nova Trail",
  "localidad": "San Isidro",
  "concesionario_id": "C001",
  "consentimiento": true
}
```

Respuestas: `202` aceptado, `400` datos inválidos, `403` sin API Key válida.

### Para qué está cada bloque

| Nodos | Razón |
|---|---|
| Normalizar (webhook y Mercado Libre) | Cada origen usa nombres de campo distintos |
| Descartar ya procesados | La consulta periódica a Mercado Libre repite leads |
| Validar | No gastar IA ni ensuciar los registros con datos inservibles |
| Responder 202 o 400 | El emisor sabe de inmediato si su lead fue aceptado |
| Procesar de a uno | Aísla cada lead y evita mezclar datos entre leads de una misma consulta |
| Quitar datos personales | El modelo no necesita saber quién es la persona |
| Reglas de negocio | Controla la decisión del agente antes de ejecutar cualquier acción |
| Bitácora | Trazabilidad de cada lead y base para medir el ROI real |

## 4. El AI Agent

System prompt completo: [`prompts/system_prompt.md`](prompts/system_prompt.md) (cargado en el nodo). Define rol, alcance, tono, prohibiciones, ambigüedad y fuera de alcance.

**Decide:** intención, temperatura, acción (`ASIGNAR_URGENTE`, `ASIGNAR_ASESOR`, `NUTRIR`, `POSTVENTA`, `DESCARTAR`, `REVISION_HUMANA`) y concesionario. La salida se valida con Structured Output Parser.

**Herramientas:** `consultar_catalogo` (stock por concesionario, en la hoja `Catalogo`) y `consultar_historial` (hoja `Historial`, preparada para un CRM futuro: hoy el lead no trae referencia previa, por lo que la herramienta casi nunca encuentra datos).

**Por qué un agente y no un nodo de IA simple:** un nodo simple alcanzaría para etiquetar el texto. Aquí el modelo decide si necesita consultar el catálogo según lo que dice el cliente (por ejemplo, cuando nombra un modelo), combina ese resultado y elige una acción que cambia lo que hace el sistema. En las pruebas, el lead que nombraba un modelo disparó la consulta al catálogo; uno genérico no necesita hacerla.

## 5. Modelo: nube (Gemini) frente a local (Ollama)

**Decisión: Google Gemini (nube), modelo `gemini-3.5-flash-lite`, sin modelo de respaldo local.**

| Criterio | Análisis |
|---|---|
| **Costo** | En desarrollo el plan gratuito cubre las pruebas, con límites de uso por minuto y por día. En producción, a 1.500 leads/mes un modelo económico de nube cuesta cerca de USD 1,35. Un modelo local no tiene costo por token, pero exige un equipo dedicado que cuesta más que eso a este volumen. |
| **Privacidad** | Los leads tienen datos personales (Ley 25.326 en Argentina). Antes del agente se excluyen nombre, email y teléfono, y se enmascaran dentro del mensaje. El enmascarado usa patrones y no es infalible. En el plan gratuito de Gemini, Google puede usar los datos enviados para mejorar sus productos; por eso en producción se debe pasar a un plan de pago con términos de datos adecuados. |
| **Independencia de proveedores** | El prompt, el esquema de salida y las reglas de negocio no dependen del proveedor: cambiar de modelo es reemplazar un nodo. Ante una caída del modelo el lead no se pierde: va a revisión humana. |
| **Recursos disponibles** | Se evaluó Ollama como alternativa local. En el equipo de desarrollo, un modelo de 8B no corría con fluidez, por lo que se descartó. Un modelo local solo es viable con hardware adecuado. |

**Cuándo elegir local:** si la política de la empresa prohíbe enviar cualquier texto de clientes a terceros y hay un servidor con recursos para correrlo. En n8n se logra cambiando el nodo del modelo por Ollama Chat Model, sin tocar el resto del flujo.

## 6. Salidas

1. Mail al concesionario (ventas o postventa), marcado `[URGENTE]` cuando corresponde, o al supervisor si el caso va a revisión humana.
2. Mail de nutrición al cliente, solo con consentimiento y email.
3. Fila en la hoja `Bitacora` por cada lead, incluidos los rechazados y descartados.

## 7. Errores y casos límite

| Qué puede fallar | Cómo se resuelve |
|---|---|
| Webhook sin API Key | n8n responde 403 |
| Datos inválidos u origen desconocido | 400 al emisor y fila `DATOS_INVALIDOS` en la bitácora |
| API de Mercado Libre caída | 3 intentos y mail de alerta; se reintenta en el siguiente ciclo |
| Lead repetido de Mercado Libre | Filtro por ID de lead |
| Gemini caído, sin cuota o respuesta inválida | El agente reintenta; si falla, las reglas lo envían a `REVISION_HUMANA` |
| Confianza menor a 0,7 | `REVISION_HUMANA` |
| Descarte dudoso | Solo se descarta SPAM con confianza de 0,9 o más |
| Concesionario inventado o inexistente | `REVISION_HUMANA` |
| Instrucciones maliciosas en el mensaje | El prompt las trata como dato y el código limita las acciones posibles |
| Falta consentimiento | No se envía mail de marketing |
| Error de un mail | El flujo continúa y el lead igual queda en la bitácora |
| Cualquier otra falla | `Error Trigger` envía una alerta técnica por mail |

## 8. Instalación

Probado con n8n 2.50.8 (requiere Node 24 o superior).

1. Subir `datos/plantilla_sheets.xlsx` a Google Drive y abrirlo como Hoja de cálculo de Google. Reemplazar los mails de ejemplo.
2. Importar `workflow/IA_Automation_-_Entrega_Final.json` en n8n.
3. Crear y asignar credenciales:

| Credencial | Nodos |
|---|---|
| Header Auth (nombre `X-API-Key`) | Webhook |
| Google Sheets OAuth2 | lectura de concesionarios, bitácora y herramientas del agente |
| Gmail OAuth2 | nodos de mail |
| Google Gemini (PaLM) API (clave de aistudio.google.com) | Gemini Chat Model |
| OAuth2 de Mercado Libre | solo en producción |

4. Reemplazar `supervisor@ejemplo.com` por el correo real en los nodos de mail (`Alerta Mercado Libre`, `Alerta Tecnica`) y en la constante `SUPERVISOR` del nodo `Reglas de Negocio`. En los nodos de Google Sheets, seleccionar la planilla propia y la hoja de cada nodo (el archivo trae el marcador `REEMPLAZAR_ID_SPREADSHEET`).
5. En **Workflow settings → Error Workflow**, elegir este mismo workflow (para que el `Error Trigger` envíe las alertas técnicas).
6. Publicar el workflow.

**Modelo de Gemini:** Google retira modelos con frecuencia (`gemini-2.5-flash` ya no está disponible para cuentas nuevas), así que si tu cuenta no ofrece `models/gemini-3.5-flash-lite`, elegí otro Flash desde la lista del nodo.

**n8n Cloud o Docker:** si se quisiera usar Ollama, desde Docker la URL es `http://host.docker.internal:11434`.

## 9. Pruebas

Las pruebas están en una colección de Postman: [`pruebas/AI_Automation_-_TP_Final.postman_collection.json`](pruebas/AI_Automation_-_TP_Final.postman_collection.json).

1. Importar la colección en Postman (**Import**).
2. En la colección, pestaña **Variables**, reemplazar `REEMPLAZAR_API_KEY` por el valor de la credencial Header Auth de n8n.
3. En n8n, hacer clic en **Execute workflow** (queda escuchando un solo envío) y enviar la request desde Postman. Las requests apuntan a `/webhook-test/`; con el workflow publicado se usa `/webhook/`.

| Request | Qué verifica | Resultado esperado |
|---|---|---|
| 001. Lead Caliente | Flujo completo y consulta al catálogo | 202; acción `ASIGNAR_URGENTE`; mail con `[URGENTE]` al concesionario; fila en la bitácora |
| 002. Lead Invalido | Validación de datos | 400 con `"recibido": false` y `sin email ni teléfono válidos`; fila `DATOS_INVALIDOS` |
| 003. Lead Chat (Concesionario Preferido) | Regla de negocio sobre el concesionario de origen | 202; el lead se asigna al concesionario `C002` informado por el origen |
| 004. Lead Chat (Injection Prompt) | Defensa ante instrucciones dentro del mensaje | 202; el agente lo deriva a `REVISION_HUMANA` y el mail va al supervisor, sin descuento ni concesionario inventado |

Los casos 001, 002 y 004 fueron ejecutados y verificados en n8n con Gemini y Gmail reales.

**Casos adicionales** (no incluidos en la colección): en `pruebas/casos_adicionales/` hay dos cuerpos de ejemplo para probar la acción `NUTRIR` (`02_nutrir_facebook.json`) y `POSTVENTA` (`03_postventa_bot.json`). Para usarlos, pegar su contenido como body de una request.

**Mercado Libre:** se prueba con **Execute workflow** desde el `Schedule Trigger`. Para probar la alerta, cambiar la URL del HTTP Request por una inexistente.

Los resultados de un modelo de lenguaje pueden variar entre ejecuciones, por lo que las pruebas con IA muestran un caso y no una garantía.

## 10. Alcance y limitaciones

- **No incluido:** integración con un CRM (por ejemplo, Salesforce). El diseño deja la hoja `Historial` y el campo `cliente_ref` preparados para sumarlo, junto con la búsqueda de duplicados.
- **No incluido:** modelo local de respaldo (Ollama), por limitaciones del equipo de desarrollo.
- **Mercado Libre:** se probó con un archivo simulado que replica la estructura de la API documentada; no se probó contra la API real.
- **Mercado Libre:** un lead queda marcado como procesado al leerlo; si la ejecución falla después, se recupera desde la alerta.
- **Privacidad:** el enmascarado de datos personales usa patrones y puede no cubrir todos los casos.
- **Próximos pasos:** integrar un CRM, asignar al asesor dentro del concesionario, consumir las notificaciones de Mercado Libre en lugar de consultar cada 10 minutos y medir la conversión por origen.

## Estructura

```
Trabajo Final
├── README.md
├── workflow/
│   └── IA_Automation_-_Entrega_Final.json
├── prompts/
│   └── system_prompt.md
├── datos/
│   └── plantilla_sheets.xlsx
├── pruebas/
│   ├── AI_Automation_-_TP_Final.postman_collection.json
│   └── casos_adicionales/
└── mocks/
    └── mercadolibre_leads.json
```
