# Ecosistema de Automatización IA — Atención de Leads y Clientes
### Aprende Astrología · Proyecto Final (Arquitecto de Flujos IA)

Automatización de extremo a extremo de la atención de leads y clientes de Aprende Astrología, para las dos ramas del negocio: **Venta** (Informes = Low Ticket → Social Seller; Formación = High Ticket → Setter) y **Post-Venta** (Soporte). Cada lead se registra, la IA lo clasifica y redacta una respuesta con el tono de marca (RAG), un humano la aprueba (HITL) y recién ahí se contacta al cliente.

## Stack (4 tecnologías obligatorias)
- **Orquestador:** n8n
- **Base de datos (memoria):** Airtable — tablas `Leads`, `Equipo`, `Log de Errores`
- **Procesamiento IA:** Claude (Anthropic) con prompts estructurados + RAG de directrices de marca
- **Salida multicanal:** WhatsApp API (Template, +E.164) · Gmail (Thread ID) · Slack (HITL)

## Cómo funciona (resumen)
1. **Trigger** (Webhook del formulario / WhatsApp; en el JSON: Schedule + Airtable Search).
2. **Airtable** crea el Lead con `Estado = Pendiente`.
3. **Claude (RAG)** clasifica `Segmento` + `Prioridad IA` y redacta la `Respuesta IA`.
4. **Router** deriva: High → Setter · Low → Social Seller · Post-Venta → Soporte.
5. Airtable: `Estado = En revisión` + `Responsable` + borrador.
6. **HITL:** aviso a Slack `#aprobaciones` y espera de aprobación.
7. **Filtro** `Aprobado = true`.
8. **Salida** al cliente (WhatsApp/Gmail) → `Estado = Contactado`.
- **Error handler:** dato faltante o falla de API → registra en `Log de Errores` + avisa en Slack (Resume, sin cortar el flujo).

## Contenido del repo (los 5 entregables)
| # | Criterio | Archivo / enlace |
|---|---|---|
| 1 | Mapa de arquitectura | `entrega-final-ecosistema-ia.pdf` (§2) · `arquitectura_ecosistema.png` |
| 2 | Estructuras de datos | `entrega-final-ecosistema-ia.pdf` (§3) — tablas vinculadas + JSON de transferencia |
| 3 | Matriz de costos | `entrega-final-ecosistema-ia.pdf` (§4) — modelo por tarea + ahorro |
| 4 | Seguridad y resiliencia | `entrega-final-ecosistema-ia.pdf` (§5) — minimización + error handlers + HITL |
| 5 | Dashboard de control | Shared View pública de Airtable → https://airtable.com/app0GL8dXcB8YHcEx/shrsAunmdRBaNugkI |

**Respaldo técnico:**
- `flujo-n8n-leads-hitl.json` — workflow de n8n (importable; reconectar credenciales).
- **Base de datos (modo lectura):** https://airtable.com/app0GL8dXcB8YHcEx/shrsAunmdRBaNugkI (Shared View, solo lectura)
- **Screenshots:** carpeta `/evidencias` (trigger, ejecución, HITL en Slack, resultado).

## Importar el flujo en n8n
1. n8n → *Workflows → Import from File* → `flujo-n8n-leads-hitl.json`.
2. Crear/seleccionar las **Credentials**: Airtable (PAT), Anthropic (API key), Slack (OAuth).
3. Revisar los IDs de base/tabla (ya apuntan a la base real) y el canal de Slack.
4. **Workflow B (publicación)** — aparte: Schedule → Airtable Search `AND({Aprobado}=1,{Estado}="Aprobado por Humano")` → WhatsApp/Gmail → update `Estado="Contactado"`.

## Check de seguridad
- Filtro anti-bucle en el trigger (solo `Estado="Pendiente"`).
- Comparaciones con tipos correctos (checkbox `= true`, no texto).
- Prompt de IA **dinámico** (usa variables del lead), sin datos hardcodeados.
- Credenciales solo en las Connections de n8n (nunca en el JSON).

---
*Base construida en Airtable (`app0GL8dXcB8YHcEx`) con leads reales de muestra en cada estado del flujo.*
