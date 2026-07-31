# IThreex — Knowledge base

## Contexto
Romi es Delivery Manager en **IThreex Global** (https://www.ithreexglobal.com/es), consultora tecnológica argentina que desarrolla asistentes de IA integrados a equipos de trabajo, con certificación ISO 9001. Su rol combina gobierno de operaciones, delivery de proyectos, Scrum Master y liderazgo de gobierno de IA (Referente de Gobierno IA). Trabaja en simultáneo en tres frentes: delivery con clientes, formalización de procesos internos, y desarrollo de tooling/automatización.

**Objetivos centrales:**
- Formalizar y mantener el proceso operativo de IThreex (FP02) y el marco de gobierno de IA (PIA-01), en cumplimiento con ISO 9001, ISO/IEC 27001 e ISO/IEC 42001.
- Construir capacidades de delivery AI-first mediante agentes autónomos embebidos en el ciclo de vida del proyecto.
- Automatizar carga operativa (reporting, tracking de tareas, alertas de rentabilidad, seguimiento de reuniones) para reducir trabajo manual.
- Desarrollar y mantener plataformas internas (dashboardoperaciones, módulo TalentX de time tracking) como alternativa a herramientas de terceros.

**Clientes/proyectos activos:** ZAP Arquitectos, DIF, GAD, Helacor, Grido, VMC Refrigeración.

**Personas clave:** Meli/Melisa (rol CS), Marco (Scrum Master / aprobador de equipo), Naira Garibay (RRHH/Admin), Mariano Bozzoletti, Daniel Martinez, Anabel Alarcón, Mario Reyna, Darío Yvanoff.

**Stack tecnológico:** Python + FastAPI + SQLAlchemy + PostgreSQL (backend), React + Vite + Tailwind CSS (frontend), Google Apps Script, Google Workspace, Odoo Standard, Clockify, GitLab, Apache Superset, Google Drive/Forms/Tasks/Calendar, Vikunja (gestión de proyectos), pgvector.

**Marco regulatorio:** Aplica Ley 25.326 (protección de datos, Argentina). No aplican EU AI Act ni GDPR (fuera de jurisdicción).

## Estado actual (documentos y desarrollos activos)
- **FP02 Rev10** (en curso de redacción, la Rev09 archivada es la última completa disponible — ver `recursos/`): proceso operativo rediseñado para modelo AI-first/vibe coding. Cambios clave vs. Rev09: admisión simplificada en Etapa 0 (Intake Form de 4 campos reemplaza revisión de 48hs), checkpoint HITL-0 reemplaza acta HITL-1 completa para riesgo bajo/medio, tarjetas de tareas Odoo reducidas a 4 campos y 4 estados (Backlog/Haciendo/Revisión/Done), Comité de IA degradado a opcional. Controles fijos que se mantienen: independencia de QA, code review humano obligatorio antes de merge, matriz de riesgo, tracking en Clockify, gate Go/No-Go.
- **PIA-01 Rev03** (la Rev00 archivada en `recursos/` es la base): política de gobierno de IA, 8 páginas, 19 secciones. Cubre Comité de Gobierno IA (mensual), clasificación de datos, allowlist de MCP/Skills, supervisión HITL, clasificación de riesgo en 4 niveles, gestión de incidentes. Referencia Ley 25.326.
- **FP-AGENTES-FP02 Rev00**: ficha completa de 9 agentes a lo largo del ciclo de vida de FP02 (Admisión, OPSthreex, UX/UI, Arquitectura, SPECthreex, Desarrollo, DevOps, QAIThreex, Auditor ISO), cada uno con prompt, herramientas, límites, owner HITL y test de verificación. Diseñado para handoff a un configurador no técnico.
- **FP-GOB-IA-AGENTES Rev00**: política de ciclo de vida de agentes (clasificación, intake, testing, aprobación, monitoreo, retiro).
- **Automatización activa**:
  - Google Apps Script: digest diario por email leyendo hojas FACTOPEX y UMBRALES de "Control de Rentabilidad y Eficiencia" (v3 actual: reporta proyectos agrupados por En Curso/Finalizados — Fecha fin, Desvío de plazo %, Rentabilidad %, Estado ≥35%, Impacto vs. rentabilidad actual). Instructivo IT-AUT-01 Rev00.
  - Google Apps Script: extractor de action items de minutas — lee notas de Gemini desde Drive, parsea "Próximos pasos", empuja tareas a Google Tasks ("Minutas - Acciones") con deduplicación y filtro de fecha.
  - Automatización de onboarding de proyectos en Google Workspace: script disparado por formulario que crea estructura de carpetas en Drive, eventos de Pre-kickoff/Kickoff, y 6 tipos de ceremonias recurrentes con links de Meet.
- **Plataformas en desarrollo**:
  - **TalentX** (DEI-MOD-TT-PTO): módulo de Time Tracking & PTO, 5 épicas (Registro de Horas, PTO, Carga de Proyecto, Carga de Clientes, Reportes). Stack FastAPI + PostgreSQL + React/Vite/Tailwind. Sistema de roles/permisos implementado. Auth actual es mock header (pendiente reemplazo por JWT antes de producción). Reemplaza a Clockify como tracking interno.
  - **dashboardoperaciones**: dashboard PostgreSQL + FastAPI + React (github.com/rochiciccarello/dashboardoperaciones). Tabs: Resumen Ejecutivo, Proyectos, Equipo, Rentabilidad, ISO. Es el destino final que va a reemplazar las planillas manuales de seguimiento (ver sección Fuentes de datos externas).
  - **Agente Customer Success** (FP-CS-AGENTE-HS Rev01): sistema predictivo de Health Score sobre 100% de cuentas activas, objetivo 10% upsell/cross-sell en cuentas en umbral de expansión, churn trimestral <7%. Cuentas piloto: ZAP, DIF, GAD, Helacor, Grido, VMC. Rol de Romi limitado a aprobar reglas de negocio y revisar drafts generados por IA — sin código/DB.
  - Reporte financiero semanal para el Consejo de Operaciones: pendiente.

## Aprendizajes / insights
- **Diseño de proceso**: requisitos de proceso que no se cumplen en la práctica generan no conformidades en auditoría — es mejor eliminar o simplificar que mantener obligaciones inalcanzables en papel. Los controles fijos (no negociables, auditables) deben separarse de la cadencia flexible (elegida por proyecto) — mezclarlos genera rigidez y riesgo de cumplimiento a la vez. El cumplimiento ISO no requiere burocracia excesiva; un mismo documento puede satisfacer varias normas si está bien estructurado.
- **Arquitectura documental**: mover anexos a documentos controlados independientes reduce mucho la extensión sin perder contenido auditable. La numeración automática de Word (numId) evita errores de renumeración manual. Los documentos deberían tener dos niveles de lectura cuando aplica: secciones de perfil de negocio y secciones técnicas para el configurador.
- **Automatización/scripting**: `Math.abs()` en cálculos de desvío trata el subconsumo igual que el sobreconsumo — el alerting direccional necesita lógica separada por dirección. Odoo Standard bloquea todo acceso a API externa (XML-RPC/JSON-RPC); las integraciones automatizadas requieren plan Odoo Custom o workarounds vía CSV. Google Apps Script tiene límite de 6 minutos de runtime; se necesitan cortes de seguridad y resumption por triggers en scripts largos. Las ediciones estructurales a documentos generados conviene hacerlas por reescritura completa del script, no por parches incrementales, cuando hay reordenamiento de secciones.
- **Seguimiento financiero/rentabilidad**: el umbral mínimo de rentabilidad de FP02 es ≥35% de margen. FORCAS (costo proyectado a la finalización) se rompe si se usan horas restantes negativas como input — el input correcto son las horas pendientes reales del backlog de Odoo. La pérdida por inflación y el costo de oportunidad miden el mismo pago demorado desde ángulos distintos — no deben sumarse (doble conteo). El margen real (sobre facturación) y el markup (sobre costo) deben mantenerse distintos — es un error común confundirlos en la planilla.
- **Arquitectura de agentes**: el discovery es una actividad pre-venta, no un paso post-contrato. Las fichas de agente deben ser lo bastante explícitas para que una persona no técnica pueda hacer el handoff a un configurador sin necesidad de interpretar. Ningún draft generado por un agente debe convertirse en registro oficial sin confirmación humana (requisito de trazabilidad para FP02 y auditoría ISO).

## Enfoque de trabajo de Romi en este contexto
- Estilo fuertemente iterativo y detallista: aprueba cambios de forma incremental, espera consistencia interna en todo el set de documentos con cada edición.
- Pragmática: cuestiona secciones demasiado formales o que crean obligaciones insostenibles.
- Prefiere entregables completos y ejecutables por sobre implementaciones parciales; pide refinamientos incrementales antes que reconstrucciones completas.
- Se comunica en español, de forma concisa y directa. Quiere entender el razonamiento detrás de cada cambio antes de aprobarlo.
- Prefiere revisar tablas y resúmenes estructurados antes de comprometerse a generar el documento formal.

## Convenciones de producción de documentos
- Todos los documentos formales siguen la plantilla corporativa de IThreex: tabla de encabezado navy (color 1F3864) con campos código/emisión/rev, filas alternadas gris (F2F2F2) en tablas, subtítulos NAVY2 (243F61), pie con patrón de red, logo de IThreex.
- Documentos generados como .docx vía librería Node.js `docx`, convertidos con LibreOffice, verificados con `pdftoppm` a 90 DPI antes de entregar. Archivos de salida a `/mnt/user-data/outputs/`; scripts fuente en `/home/claude/[proyecto]/`.
- Se incluyen siempre tablas de historial de versiones y change log.
- Terminología usada de forma consistente: FACTOPEX, UMBRALES, HITL-0/1/2, vibe coding, planificación agéntica, Etapas 0–3, PIA-01, FP02, OPSthreex, SPECthreex, QAIThreex, Agente Auditor ISO, Gateway LLM, virtual keys, spend caps, MCP, skills, ABLE agents, Claude Code, R01 PG04, cerebro de proyecto, BDD (Dado/Cuando/Entonces), story points (escala 3/8/13), desvío de plazo, rentabilidad, FORCAS, IVA Score, FP02 §17, FP-GOB-IA.
- Sistema de códigos de documento: FP-GOB-IA (proceso de gobierno), PIA-01 (política de IA), FP-GOB-IA-AGENTES (ciclo de vida de agentes), FP-AGENTES-FP02 (fichas de agentes), FP-CS-AGENTE-HS (agente CS), IT-AUT-01 (instructivo de automatización), DEI-MOD-TT-PTO (spec TalentX).

## Herramientas y recursos
| Categoría | Herramientas |
|---|---|
| Time & project tracking | Clockify (activo), Odoo Standard (solo tablero/trazabilidad por restricciones de API), Vikunja |
| Plataformas internas | dashboardoperaciones (FastAPI + PostgreSQL + React), TalentX (en desarrollo), Apache Superset |
| Fuentes de datos | Clockify API, export CSV de Odoo, HubSpot, Google Forms, PostgreSQL (dashboardoperaciones) |
| Automatización | Google Apps Script, Google Workspace (Drive, Calendar, Gmail, Forms, Tasks, Chat) |
| Infraestructura IA | Gateway LLM con virtual keys y spend caps, agentes ABLE, Claude Code, MCP/Skills con allowlist |
| Generación de documentos | Librería Node.js `docx`, LibreOffice (soffice.py), pdftoppm, python-docx |
| Infraestructura dev | GitLab (interno), GitHub (repo público dashboardoperaciones: rochiciccarello/dashboard_operaciones), Docker Compose, Nginx, FastAPI, React + Vite + Tailwind, PostgreSQL + pgvector |
| Presentaciones | pptxgenjs (Node.js), ffmpeg, PIL |

## Fuentes de datos externas
Estas planillas son de seguimiento operativo **vivo** — se actualizan constantemente y están destinadas a ser reemplazadas por agentes con dashboard (`dashboardoperaciones`). Al ser datos vivos, cualquier copia local queda desactualizada rápido — tratar como snapshot puntual, no como fuente de verdad:
- **`recursos/Control Rentabilidad y Eficiencia 2.xlsx`** — snapshot al 2026-07-31. Hojas FACTOPEX y UMBRALES; alimenta el digest diario de rentabilidad/desvíos. Fuente viva: Project de IThreex en Claude.ai.
- **Seguimiento Operaciones 1.xlsx** — no descargado, solo referenciado. Planilla de seguimiento operativo de proyectos. Vive en el Project de IThreex en Claude.ai.

## Archivos de referencia
- `recursos/FP02-Operaciones-Rev09.md` — síntesis estructurada completa del proceso operativo FP02 (última revisión completa disponible; Rev10 está en redacción).
- `recursos/PIA-Politica-IA-Rev00.md` — síntesis estructurada completa de la política de gobierno de IA (base de la Rev03 vigente).
- `recursos/Manual_de_Usuario_ABLE_estilo_PPT.docx` — manual de usuario de ABLE (plataforma de agentes de IThreex), formato manual con estilo de presentación.
- `recursos/Manual-ABLE-sintesis.md` — síntesis completa y estructurada del manual de ABLE (13 secciones: bienvenida, qué es y beneficios, conceptos esenciales, primeros pasos, cómo pedir bien, uso del chat, funciones principales, Scheduler, guía de configuración de agentes, buenas prácticas, troubleshooting, métricas de valor, cierre). Extraída directamente del .docx local, sin fragmentación.
- Fuente original de ambos: Project "IThreex" en Claude.ai (https://claude.ai/project/019e9295-ca7b-72c3-8fae-5f630cfe9157), archivos `FP02 Operaciones Rev09.docx` (391 líneas) y `PIA_Politica_IA_Rev00.docx` (102 líneas). Ante cualquier duda de vigencia, esa es la fuente autoritativa a consultar — la síntesis acá es de referencia de contexto, no reemplaza el documento controlado oficial.
