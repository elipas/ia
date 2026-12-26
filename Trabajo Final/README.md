# Autonova: Lead Router automotriz con agente de IA

Proyecto Final, Coderhouse. Automatización en n8n que recibe leads de distintos orígenes, los valida, los califica con un AI Agent, los carga en Salesforce y avisa al concesionario correcto.

Autonova es una empresa **ficticia**. Los volúmenes y costos de este documento son **supuestos de trabajo**.

## 1. El problema

Hoy una persona del call center comercial revisa formularios, el bot, los chats, Facebook y Mercado Libre. Por cada lead lee el mensaje, busca si ya existe en el CRM, lo carga, decide la prioridad y el concesionario, y lo reenvía por mail.

Consecuencias: demora en el primer contacto, duplicados, leads sin cargar y criterios de prioridad distintos según quién atiende.

## 2. ROI

### Supuestos

| Variable | Valor |
|---|---|
| Volumen | 1.500 leads/mes (unos 50 por día) |
| Gestión manual por lead | 8 min |
| Costo hora cargada | USD 8 |
| Leads que requieren intervención humana con automatización | 15 % (8 min cada uno) |
| Control rápido del resto | 1 min cada uno |
| Servidor n8n + Ollama de respaldo | USD 40/mes |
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
  A[Webhook: webs, bot, chats, Facebook] --> V[Normalizar y validar]
  B[API Mercado Libre cada 10 min] --> D[Descartar ya procesados] --> V
  V --> I{Válido?}
  I -- no --> R[Bitácora: rechazado]
  I -- sí --> C[Concesionarios + duplicado en Salesforce]
  C --> S[Quitar datos personales] --> G[AI Agent]
  G --> N[Reglas de negocio]
  N --> X{Descartar?}
  X -- sí --> L[Bitácora]
  X -- no --> SF[Crear o actualizar Lead]
  SF -- error --> AL[Mail al supervisor]
  SF --> M[Mail al asesor o al cliente]
  M --> L
  AL --> L
```

### Entradas

| Origen | Mecanismo | Autenticación |
|---|---|---|
| Web de la marca, webs de concesionarios, bot, chats, Facebook | Webhook `POST /webhook/autonova/leads` | API Key en header `X-API-Key` |
| Mercado Libre | HTTP Request a `/vis/users/{id}/leads/buyers` | OAuth2 |
| Concesionarios, catálogo, historial | Google Sheets | OAuth2 |

Facebook Lead Ads entra por el mismo webhook mediante un conector que envíe los datos del formulario. La conexión directa con Meta no está incluida.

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
| Normalizar | Cada origen usa nombres de campo distintos |
| Descartar ya procesados | La consulta periódica a Mercado Libre repite leads |
| Validar | No gastar IA ni ensuciar el CRM con datos inservibles |
| Procesar de a uno | Aísla cada lead y mantiene la trazabilidad |
| Buscar duplicado | Actualiza el Lead existente en lugar de crear otro |
| Quitar datos personales | El modelo no necesita saber quién es la persona |
| Reglas de negocio | Controla la decisión del agente antes de escribir |

## 4. El AI Agent

System prompt completo: [`prompts/system_prompt.md`](prompts/system_prompt.md) (ya está cargado en el workflow). Define rol, alcance, tono, prohibiciones, ambigüedad y fuera de alcance.

**Decide:** intención, temperatura, acción (`ASIGNAR_URGENTE`, `ASIGNAR_ASESOR`, `NUTRIR`, `POSTVENTA`, `DESCARTAR`, `REVISION_HUMANA`) y concesionario. La salida se valida con Structured Output Parser.

**Herramientas:** `consultar_catalogo` (stock por concesionario) y `consultar_historial` (contactos previos de ese cliente).

**Por qué un agente y no un nodo de IA simple:** un nodo simple alcanzaría para etiquetar el texto. Aquí el modelo debe decidir si necesita consultar stock o historial según lo que dice el cliente ("sigo esperando que me llamen"), combinar esos resultados y elegir una acción que cambia lo que hace el sistema. Un formulario completo y claro no dispara ninguna consulta; un mensaje ambiguo sí.

## 5. Modelo: nube con respaldo local

| Rol | Modelo |
|---|---|
| Principal | Google Gemini Flash (nube, plan gratuito en desarrollo) |
| Respaldo automático | Ollama `qwen3:8b` (local) |

| Criterio | Análisis |
|---|---|
| **Costo** | En desarrollo el plan gratuito cubre las pruebas (tiene límites de uso por minuto y por día). En producción, a 1.500 leads/mes un modelo económico de nube cuesta cerca de USD 1,35, menos que el equipo necesario para correr un modelo local como principal. |
| **Privacidad** | Los leads tienen datos personales (Ley 25.326 en Argentina). Antes del agente se excluyen nombre, email, teléfono y documento, y se enmascaran dentro del mensaje. El enmascarado usa patrones y no es infalible. En el plan gratuito de Gemini, Google puede usar los datos enviados para mejorar sus productos; por eso en producción se debe pasar a un plan de pago con términos de datos adecuados, o usar Ollama. |
| **Independencia** | El modelo es intercambiable: el prompt y las reglas no dependen del proveedor. Si la nube falla, responde Ollama. |
| **Latencia y calidad** | En un lead importa responder rápido. Un modelo pequeño en CPU puede ser lento y fallar más al usar herramientas. |

**Cuándo elegir local como principal:** si la política de la empresa prohíbe enviar cualquier texto de clientes a terceros. Se logra conectando Ollama en la primera entrada de modelo del agente.

## 6. Salidas

1. Lead creado o actualizado en Salesforce, con rating y resumen.
2. Mail al concesionario (ventas o postventa), marcado `[URGENTE]` cuando corresponde.
3. Mail de nutrición al cliente, solo con consentimiento.
4. Fila en la hoja `Bitacora`.

## 7. Errores y casos límite

| Qué puede fallar | Cómo se resuelve |
|---|---|
| Webhook sin API Key | n8n responde 403 |
| Datos inválidos u origen desconocido | 400 y fila `DATOS_INVALIDOS` |
| API de Mercado Libre caída | 3 intentos y mail de alerta |
| Lead repetido | Filtro por ID y búsqueda en Salesforce |
| Gemini caído o sin cuota (límite del plan gratuito) | Respaldo con Ollama |
| Fallan los dos modelos o la respuesta es inválida | `REVISION_HUMANA` |
| Confianza menor a 0,7 | `REVISION_HUMANA` |
| Descarte dudoso | Solo se descarta SPAM con confianza de 0,9 o más |
| Concesionario inventado | `REVISION_HUMANA` |
| Instrucciones maliciosas en el mensaje | El prompt las trata como dato y el código limita las acciones posibles |
| Falta consentimiento | No se envía mail de marketing |
| Salesforce caído | El lead llega por mail al supervisor, estado `ERROR_CRM` |
| Cualquier otra falla | `Error Trigger` envía una alerta técnica |

## 8. Instalación

Probado con n8n 2.50.8 (requiere Node 24 o superior).

1. Subir `datos/plantilla_sheets.xlsx` a Google Drive y abrirlo como Hoja de cálculo de Google. Reemplazar los mails de ejemplo.
2. Importar `workflow/lead_router_automotriz.json` en n8n.
3. Crear y asignar credenciales:

| Credencial | Nodos |
|---|---|
| Header Auth (nombre `X-API-Key`) | Webhook |
| OAuth2 genérica (Mercado Libre) | API Mercado Libre Leads |
| Salesforce OAuth2 (sirve una Developer Edition) | 3 nodos Salesforce |
| Google Sheets OAuth2 | 2 nodos y 2 herramientas |
| Gmail OAuth2 | 5 nodos de mail |
| Google Gemini (PaLM) API (clave de aistudio.google.com) | Gemini Flash |
| Ollama (`ollama pull qwen3:8b`) | Ollama local |

4. Reemplazar los valores:

| Texto | Dónde |
|---|---|
| `REEMPLAZAR_ID_SPREADSHEET` | `Configuración` |
| `REEMPLAZAR_EMAIL_SUPERVISOR` | `Configuración`, `Alerta Mercado Libre caído`, `Alerta técnica` |
| `REEMPLAZAR_USER_ID` | `API Mercado Libre Leads` |

5. Activar el workflow.

**Sin cuenta de Mercado Libre:** desactivar el nodo `Cada 10 minutos`, o apuntar la URL del HTTP Request al archivo `mocks/mercadolibre_leads.json` publicado en el repositorio y quitar la autenticación.

**Sin API Key de Gemini:** dejar Ollama como modelo principal y desactivar la opción de respaldo del agente.

**Modelo de Gemini:** el workflow trae `models/gemini-3.5-flash-lite`. Google retira modelos con frecuencia (`gemini-2.5-flash` ya no está disponible para cuentas nuevas), así que si tu cuenta no ofrece este, elegí otro Flash desde la lista desplegable del nodo `Gemini Flash (principal)`. Si el agente corta antes de usar las herramientas, probá con `models/gemini-3.5-flash`.

**n8n Cloud:** no puede acceder a un Ollama en `localhost`; hay que exponerlo en un servidor accesible y protegido.

## 9. Pruebas

```bash
N8N_URL=http://localhost:5678/webhook/autonova/leads API_KEY=tu_clave ./pruebas/probar.sh
```

| Caso | Resultado esperado |
|---|---|
| 01 Pide precio y test drive | 202, asignación urgente |
| 02 "Solo estoy mirando" | 202, nutrición |
| 03 Pide service | 202, postventa |
| 04 Intento de inyección | 202, nunca se ofrece descuento |
| 05 Sin contacto válido | 400 |

### Alcance de la validación realizada

El workflow se importó y ejecutó en n8n 2.50.8 con **Salesforce, Gmail, Google Sheets, Mercado Libre y los modelos (Gemini y Ollama) simulados**. Se comprobó el ruteo, las respuestas 202/400/403, el respaldo con Ollama, la caída de ambos modelos, la deduplicación de Mercado Libre, el error de Salesforce y que los datos personales de prueba no llegaran al modelo.

**No se probó** contra los servicios reales ni la calidad de clasificación de un modelo real. Los resultados de los casos 01 a 04 pueden variar y conviene revisarlos al conectar las credenciales.

## 10. Limitaciones y próximos pasos

- Un lead de Mercado Libre queda marcado como procesado al leerlo. Si la ejecución falla después, se recupera desde la alerta.
- Si Mercado Libre sigue caído, llega una alerta en cada ciclo.
- La hoja `Historial` se carga a mano; en producción debería salir de las actividades de Salesforce.
- Próximos pasos: asignar el `OwnerId` en Salesforce, consumir las notificaciones de Mercado Libre en lugar de consultar cada 10 minutos y medir la conversión por origen.

## Estructura

```
├── README.md
├── workflow/lead_router_automotriz.json
├── prompts/system_prompt.md
├── datos/plantilla_sheets.xlsx
├── pruebas/
└── mocks/
```
