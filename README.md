# TFI — Informe de Preparación de Reunión (Diplomatura Procesos FCE-UBA)

**Autora:** Laura Moreno
**Diplomatura en Diseño de Procesos de Negocios con Plataformas Visuales de Automatización e IA Agéntica · FCE-UBA · Cohorte 2026**

## Qué proceso transforma

Automatiza la **preparación del informe que un vendedor necesita antes de reunirse con un cliente**. Hoy ese informe se arma a mano, a último momento, revisando tratativas dispersas (a veces copiando/pegando información sensible en chats de IA sueltos que no quedan registrados). El flujo reemplaza esa tarea por un proceso sistemático, disparado por calendario, que resume el historial de tratativas, audita si ese resumen tiene huecos de información, busca contenido de soporte en la base de conocimiento técnico cuando hace falta, y entrega un informe listo con trazabilidad de qué generó la IA y qué aprobó un humano.

El diagnóstico completo del proceso "antes" y "ahora", el caso de negocio simulado (Manresa Biotecnología) y el análisis crítico (dimensiones AIBPS) están desarrollados en el **informe en PDF** que acompaña este repositorio.

## Para qué sirve

- Elimina la revisión manual de tratativas 10 minutos antes de cada reunión.
- Evita que información sensible de clientes salga sin anonimizar hacia servicios de IA externos.
- Deja un registro trazable de qué contenido generó la IA y si fue validado por una persona.
- Sistematiza y mide las consultas repetidas a la base de conocimiento técnico, hoy resueltas de manera informal.

## Nivel de entrega

**Nivel 2 — maqueta/prototipo del diseño del flujo.** El workflow está construido con la lógica completa de nodos, condiciones, manejo de errores y prompts, pero las conexiones a Twenty CRM, Dify y Presidio se referencian vía variables de entorno (`$vars.*`) sin credenciales cargadas: son mocks pensados para mostrar cómo funcionaría el flujo, no una integración corriendo en producción contra esos servicios.

## Cómo se usa

1. Importar `TFI_-_Informe_de_Preparación_de_Reunión__Diplomatura_Procesos_FCE-UBA_.json` en una instancia de n8n (self-hosted o cloud).
2. Cargar las variables de entorno de la tabla de abajo en **Settings → Variables** (o en el `.env` si es self-hosted).
3. Configurar una credencial de Anthropic en los nodos **"4m - Anthropic Chat Model (Resumidor)"** y **"5m - Anthropic Chat Model (Auditor)"** (no vienen con credenciales cargadas).
4. Activar el workflow o dispararlo manualmente para probar contra datos de prueba en Twenty/Dify/Presidio.

### Variables de entorno requeridas

| Variable | Uso |
|---|---|
| `TWENTY_BASE_URL` | Endpoint GraphQL/REST del CRM Twenty (lectura de tratativas, escritura de bitácora e informe) |
| `PRESIDIO_WRAPPER_URL` | Servicio self-hosted de anonimización (Presidio) |
| `DIFY_BASE_URL` | Endpoint de Dify (base de conocimiento técnico) |
| `DIFY_DATASET_ID` | ID del dataset de Dify a consultar |
| `DIFY_RERANK_MODEL` | Modelo de reranking usado en la consulta `/retrieve` de Dify |
| `SYSTEM_PROMPT_RESUMIDOR` | Prompt de sistema del nodo Resumidor |
| `SLACK_WEBHOOK_ADMIN` | Notificaciones de error al administrador |
| `SLACK_WEBHOOK_CSO` | Notificación de gap de contenido en la base de conocimiento |
| `SLACK_WEBHOOK_VENDEDOR` | Notificación de informe disponible |

## Estructura del flujo

**1. Disparador (viernes 08:00)** → busca en Twenty todas las tratativas abiertas con contacto próximo en 7 días. Cada oportunidad se procesa como un item independiente (paralelizado nativamente por n8n, sin nodo Loop explícito).

**2. Anonimización** → Presidio (self-hosted) enmascara nombres, organizaciones y montos antes de que cualquier texto salga hacia la API de Anthropic. La tabla de mapeo de anonimización viaja con el item durante todo el flujo y nunca se persiste fuera de esa ejecución.

**3. Resumidor + Auditor (LangChain / Anthropic)** → dos LLM Chains independientes: el Resumidor sintetiza el historial de tratativas ya anonimizado; el Auditor evalúa si ese resumen tiene información suficiente para la reunión, usando un Structured Output Parser que fuerza una salida JSON con:
   - `analisis_critico`
   - `requiere_knowledge_db` (boolean)
   - `query_knowledge_db`
   - `alerta_contexto_no_validado` (boolean, marca si el resumen usado todavía no fue aprobado por un humano)
   - `alerta_contexto_no_validado_motivo`

**4. Rama condicional a Dify (si `requiere_knowledge_db = true`)** → se desanonimiza solo la query, se consulta el endpoint `/retrieve` de Dify (recuperación semántica + keyword, **sin generación**: devuelve los chunks tal cual están en la fuente, sin que un LLM los redacte de nuevo). Si no hay resultado relevante, se notifica el gap al CSO en paralelo, sin bloquear el flujo.

**5. Cierre** → un nodo de código (no un tercer LLM) arma el informe final agregando resumen + hallazgos de la KB; se desanonimiza únicamente en esta instancia de ejecución; se crea la entrada de bitácora en Twenty siempre con `validado=false` por defecto (aprobación humana asíncrona, no bloqueante); se guarda el informe en la tratativa y se notifica al vendedor.

**Manejo de errores:** cada nodo de integración externa tiene retry con backoff configurado (2–3 reintentos, 1.5–4s de espera) y `onError: continueErrorOutput`, con notificación a admin en caso de fallo persistente. Si falla la anonimización, el flujo se detiene y escala a revisión manual — nunca sale información sensible sin anonimizar. Un flujo de control de errores separado (otro canvas) monitorea la ejecución completa como red de seguridad adicional a estos controles nodo por nodo.

## Control humano (human-in-the-loop)

La aprobación del resumen generado por IA es **asíncrona desde el CRM**, no bloqueante: el reporte se genera y se envía igual, pero queda marcado como no validado (`validado=false`) hasta que un humano lo revise. Esto evita que una espera de aprobación en tiempo real frene la entrega del informe, a costa de que el vendedor sea responsable de no tratar como validado un resumen que todavía no lo está.

## Limitaciones conocidas / próximos pasos

- Prompts y selección de modelo son un primer borrador (maqueta mock); falta benchmarking de modelo según complejidad de tarea (Resumidor con modelo rápido, Auditor con modelo más "pensante").
- El mapeo del objeto de datos de destino del informe en Twenty puede refinarse.
- El trigger es por calendario fijo (viernes 8am); una versión a demanda por cambios de agenda requeriría resolver conflictos de disparo simultáneo o redundante.
- Observabilidad de métricas de negocio (tasa de aprobación humana, frecuencia de `alerta_contexto_no_validado`) no viene dada por la plataforma y debe diseñarse aparte.

## Contenido de este repositorio

- `TFI_-_Informe_de_Preparación_de_Reunión__Diplomatura_Procesos_FCE-UBA_.json` — workflow de n8n.
- Informe en PDF (entregado por correo junto con el link a este repositorio) — diagnóstico completo del proceso antes/ahora, metodología, análisis crítico AIBPS y conclusiones.
