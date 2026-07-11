# TFI — Informe de Preparación de Reunión (Diplomatura Procesos FCE-UBA)

Automatización en n8n que reemplaza la preparación manual de reuniones comerciales por un flujo semanal que centraliza, resume y audita las tratativas de cada oportunidad, con anonimización obligatoria de datos sensibles antes de cualquier llamada a un LLM en la nube.

> Flujo mock: las URLs, credenciales y el CRM (Twenty) están simulados. El objetivo es mostrar el diseño de nodos, variables y controles, no una integración productiva real.

## Qué resuelve

Antes: cada vendedor arma el contexto de la reunión a mano, minutos antes, copiando y pegando tratativas dispersas; el CSO recibe consultas técnicas repetidas por no tener una base de conocimiento sistematizada.

Ahora: todos los viernes a las 8 am el flujo junta las tratativas de cada oportunidad, genera un resumen y un análisis crítico con IA, consulta la base de conocimiento técnico solo si hace falta, arma el informe y lo deja disponible para aprobación humana antes de reutilizarlo en la siguiente corrida.

## Disparador

- **Schedule Trigger**, todos los viernes 08:00 — recorre las oportunidades con `fecha_proximo_contacto` en los próximos días.
- **Webhook de aprobación (HITL)** — canal separado, no bloqueante: el vendedor aprueba o corrige el resumen generado por IA desde el CRM, en su propio tiempo.

## Recorrido del flujo

| Bloque | Nodos | Qué hace |
|---|---|---|
| Lectura | `1`, `2`, `2b`, `2err` | Trae tratativas abiertas desde Twenty (GraphQL) y las aplana a items procesables. Si Twenty no responde tras los reintentos, se notifica una sola vez al admin y se corta la corrida. |
| Anonimización | `3`, `3err`, `3b` | Enmascara datos sensibles (Presidio autoalojado) antes de que cualquier texto salga hacia un LLM externo. Si falla, ese ítem se aísla a revisión manual — nunca llega sin anonimizar al Resumidor. |
| Resumen y auditoría IA | `4`, `4m`, `4err`, `5`, `5m`, `5p`, `5b`, `5err` | Dos *Basic LLM Chain* sobre modelos de Anthropic: el Resumidor narra la oportunidad, el Auditor evalúa riesgos y decide si hace falta reforzar con la base de conocimiento (salida estructurada y validada por esquema). **Nuevo:** si cualquiera de los dos LLM falla tras los reintentos configurados, ese ítem se corta y se notifica al admin (antes no existía esta rama). |
| Base de conocimiento | `6`, `6a`, `6b`, `6c`, `6c-CSO` | Solo si el Auditor marcó `requiere_knowledge_db=true`. Consulta Dify en modo recuperación aumentada sin generación (RA, no RAG) para no introducir una segunda fuente de alucinación. Si no hay resultado relevante, se avisa al CSO (brecha de contenido). |
| Cierre | `7`, `8`, `9`, `10`, `10err`, `10b`, `11` | Reconverge las ramas, arma el informe con un nodo de código determinístico (no un tercer LLM, por economía de tokens y privacidad), desanonimiza al final, y lo persiste en el CRM. Notifica al vendedor que el informe está listo. |
| Aprobación (HITL) | `T2.1`, `T2.2`, `T2.3`, `T2err` | El vendedor aprueba o corrige el resumen vía webhook; se marca `validado=true` en la bitácora. |

## Control de errores

Cada punto de fallo posible tiene una rama dedicada, con aislamiento por ítem (un fallo no detiene el resto del batch):

- Falla total de lectura (Twenty no responde) → aviso único, se corta la corrida.
- Falla de anonimización → cola de revisión manual, nunca se expone dato sin anonimizar.
- **Falla del LLM Resumidor o Auditor → aviso al admin, se corta ese ítem** *(agregado en esta versión — antes el flujo tenía reintento configurado pero ninguna notificación conectada a la salida de error)*.
- Falla al persistir la bitácora → se notifica al admin con el informe adjunto, para no perder el trabajo ya generado.

## Variables/trazabilidad

- `autorTipo` (`agente_ia` / humano) y `validado` (true/false) en cada entrada de bitácora: permite auditar en cualquier momento qué generó la IA y qué aprobó un humano.
- `alerta_contexto_no_validado`: si el resumen usado como base todavía no fue aprobado por un humano, el Auditor lo marca explícitamente para evitar propagar resúmenes no revisados.

## Variables de entorno esperadas

`TWENTY_BASE_URL`, `PRESIDIO_WRAPPER_URL`, `DIFY_BASE_URL`, `DIFY_DATASET_ID`, `DIFY_RERANK_MODEL`, `SYSTEM_PROMPT_RESUMIDOR`, `SLACK_WEBHOOK_ADMIN`, `SLACK_WEBHOOK_CSO`, `SLACK_WEBHOOK_VENDEDOR`.

## Cómo importar

1. Abrir n8n (autoalojado o cloud) → **Import from File** → seleccionar `flujo_con_fallback_llm.json`.
2. Configurar las variables de entorno de la tabla anterior en **Settings → Variables**.
3. Reemplazar las credenciales mock (Twenty, Anthropic, Presidio, Dify) por las reales de tu infraestructura.

## Estado

Nivel 2 (maqueta/prototipo): el flujo está completamente diseñado y documentado nodo por nodo; no corre contra servicios reales. Ver el informe en PDF para el diagnóstico del proceso, las decisiones de arquitectura y el análisis crítico.
