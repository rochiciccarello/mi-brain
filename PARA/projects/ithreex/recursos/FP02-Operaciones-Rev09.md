# FP02 — Proceso Operativo (síntesis Rev09)

> Síntesis estructurada del documento controlado `FP02 Operaciones Rev09.docx` (391 líneas), cargado en el Project "IThreex" de Claude.ai. Código FP02, emisión 17/07/2026, Rev.09, realizado por Delivery Manager/Operaciones, aprobado por Dirección (pendiente al momento de esta síntesis). **La fuente autoritativa es el documento controlado en Drive/GitLab — esto es un resumen de contexto, no reemplaza el original.** La Rev10 (en redacción) simplifica varios puntos de esta versión; ver `knowledge.md` > Estado actual.

## Objetivo y alcance
Definir un proceso operativo simple, trazable y controlado para proyectos y evolutivos basados en IA, donde agentes especializados aceleren discovery, diseño, especificación, desarrollo y pruebas, mientras la responsabilidad, las decisiones críticas y la aceptación permanecen bajo control humano (HITL). Aplica desde la recepción de la propuesta comercial aceptada, requerimiento o cambio aprobado, hasta el despliegue a producción, estabilización, cierre y transferencia de conocimiento. Comprende productos, servicios, agentes, automatizaciones y componentes de IA desarrollados para clientes o uso interno.

## Roles y responsabilidades
| Rol / Agente | Responsabilidad |
|---|---|
| Dirección | Aprueba riesgos altos, cambios de alto impacto y el Go/No-Go cuando corresponda. |
| Cliente / Sponsor | Define necesidad, valor y restricciones; valida y acepta entregables. |
| Delivery Manager / PO (DM/PO) | Orquesta agentes y personas; responsable end-to-end de alcance, planificación, riesgos, costos y cierre. |
| Líder Técnico / Ref. Gobierno IA | Valida arquitectura, seguridad y factibilidad. Habilita agentes. |
| Scrum Master | Facilita la cadencia Scrum, tablero, impedimentos y evidencias. Puede ser ejercido por el mismo DM. |
| QA | Validación independiente obligatoria antes de pasar a producción. |
| Agentes de IA (Discovery, UX/UI, Arquitectura, Especificación, Desarrollo, QA, DevOps) | Producen, prueban y proponen entregables. No aprueban ni aceptan riesgo. |

**Reglas mínimas de control:** QA es una validación independiente obligatoria antes de producción. El Go/No-Go de producción siempre requiere Cliente y/o Delivery Manager como instancia independiente. Esto preserva la objetividad exigida por ISO 9001 y la supervisión humana independiente de ISO/IEC 42001.

## Flujo general del proceso
3 etapas de trabajo + 2 validaciones humanas obligatorias (HITL). Ninguna etapa puede saltear su validación.

| Etapa | Qué hacen los agentes | Validación humana (HITL) | Entregable |
|---|---|---|---|
| 0 · Admisión | Etapa manual, sin agentes | DM verifica completitud de la propuesta en 48h hábiles; si falta documentación, no se inicia el proyecto | Propuesta + planilla de estimación en Drive (carpeta Comercial) |
| 1 · Discovery, UX/UI y Arquitectura | Agentes PM, UX/UI y Arquitecto generan el paquete de solución | HITL-1 | Paquete de solución validado |
| 2 · Especificación y construcción | Agente de Especificación genera la spec; Agentes de Desarrollo construyen | — | Código + spec |
| 3 · Verificación y aceptación | Agente QA ejecuta pruebas automáticas; Agente Auditor ISO emite pre-informe | HITL final | Entregable aceptado |

## Etapa 0 · Admisión y preparación
Etapa manual, sin agentes. Objetivo: verificar que existe alcance mínimo documentado y dejar el proyecto listo para arrancar.
- Comercial envía la propuesta aceptada a proyectos@ithreexglobal.com adjuntando: propuesta aprobada, requerimiento o cambio.
- El Delivery Manager verifica completitud de la recepción dentro de las 48 horas hábiles.
- El Agente PM gestiona la matriz de riesgos siguiendo la metodología del apartado 16.
- El DM inicializa el "cerebro del proyecto" con la documentación de entrada autorizada.
- El DM define responsables HITL, valida criterios de éxito, indicadores y canal de decisiones.
- El DM realiza el pre-kickoff interno dentro de las 72 horas hábiles, y el kickoff con el cliente, informando el uso de agentes de IA cuando el contrato lo requiera.

**Salida de la Etapa 0:** matriz de riesgos, riesgo clasificado, equipo y agentes habilitados, estructura del proyecto creada en Odoo. Sin esto no se habilita el paso a Etapa 1.

## Etapa 1 · Discovery, UX/UI y Arquitectura (HITL-1)
Los Agentes de PM, UX/UI y Arquitecto generan el draft de la solución. Nadie construye nada todavía: esta etapa termina siempre en una decisión humana (HITL-1). (Detalle de salida mínima por agente — PM produce problema, usuarios, alcance — truncado en la extracción; ver documento original para el detalle completo por agente.)

## Etapa 2 · Especificación y construcción — tablero Odoo
**Estados del tablero:**
| Estado | Descripción |
|---|---|
| Backlog | Tareas pendientes de planificar, completar o priorizar |
| To Do | Tarea con spec aprobada, comprometida para el sprint |
| Doing | En ejecución por agentes de Desarrollo, con supervisión humana |
| Code Review | Código en revisión técnica y validación CI/CD |
| Bloqueado | Detenida por dependencia interna, externa, técnica, del cliente o por HITL pendiente |
| QA / Testing | En ejecución de pruebas automáticas y humanas |
| Done | Evidencia de testing, HITL-2 aprobado y alineación con la spec |

**Estructura mínima de la tarjeta Odoo:**
| Campo | Descripción / Regla |
|---|---|
| Título | CN-ML-N°ID Odoo + descripción funcional clara |
| Tipo | Feature, Bug, Incidente, Mejora, Documentación, Arquitectura, QA u otro tipo definido |
| Story Points | 3, 8 o 13 puntos, vinculados a la estimación de la propuesta |
| Responsables | Supervisor humano/HITL (Dev, QA, DM/PO según corresponda) |
| Link a especificación | (campo adicional, detalle truncado) |

## Ceremonias
| Ceremonia | Descripción | Evidencia |
|---|---|---|
| Planning | Se comprometen historias que ejecutarán colaboradores o agentes; se revisan riesgos asociados | Odoo actualizado, sprint definido, matriz de riesgos revisada |
| Daily | Se revisa el estado de corridas de agentes, bloqueos y validaciones HITL pendientes | Registro de bloqueos y acciones en Odoo |
| Review / Demo | Se presenta al cliente/DM el entregable validado en Etapa 3 | Grabación, minuta, aceptación o ajustes registrados |
| Retrospectiva | Aprendizajes accionables al cerebro colectivo o del proyecto | Tablero de feedback, acciones de mejora |
| Seguimiento semanal | Tiempos, costos, consumo de modelos, riesgos, rentabilidad y desvíos | Dashboard o minuta de seguimiento |

## Registro de trabajo y control de horas
Todos los colaboradores registran sus horas en Clockify, fuente única de información de horas del proceso. Para tareas vinculadas a Odoo se utiliza la nomenclatura definida.

## Encuestas de satisfacción
Al finalizar cada proyecto se envía una encuesta de satisfacción por mail. Si el proyecto dura 1 año o más, se envía cada 6 meses. Se considera respuesta satisfactoria si, tras tres envíos sin respuesta del cliente, no hay objeción.

## Gestión documental y registros
Toda la documentación mandatoria queda en Drive/GitLab con nombre, versión, fecha y responsable. Los anexos dejaron de estar embebidos en el proceso y pasaron a ser documentos controlados independientes:
- **Anexo A** — Paquete Etapa 1: resumen ejecutivo, alcance, riesgos de IA, nivel de autonomía y acta HITL-1. Se genera al cierre de Etapa 1, a cargo de Agentes PM/UX/Arquitectura + Líder Técnico.
- **Anexo B** — Documento de Arquitectura (detalle truncado en la extracción).

## Indicadores (seguidos en revisiones con Dirección)
| Indicador | Meta | Frecuencia | Responsable |
|---|---|---|---|
| Cumplimiento HITL (validaciones con aprobación completa y trazable) | 100% | Por sprint | DM + Líder Técnico |
| % Cumplimiento de Sprint | ≥ 90% | Por sprint | DM / SM |
| Retrabajo (funcionalidades con retrabajo) | < 30% | Por sprint | DM / SM |
| Margen de rentabilidad | ≥ 35% | Semanal / mensual | DM + Dirección |
| Carga de horas en Clockify | ≥ 95% | Semanal | DM / Líder |
| Riesgos actualizados (matriz vigente) | 100% de proyectos activos | Semanal | DM |
| Tiempo estimado vs. tiempo real (horas) | = 100% ± % de incertidumbre definido | — | — |

Los desvíos relevantes generan acciones correctivas, preventivas o de mejora (R01 PG04). Métricas secundarias (consumo de modelos, latencia, deriva, etc.) se siguen en el dashboard operativo sin necesidad de listarse todas en el proceso.

## Gestión de incidentes
Se usa HubSpot. El cliente envía un correo a operaciones@ithreexglobal.com y se crea automáticamente el ticket; el resolutor responde según los SLA definidos. Si el incidente corresponde a mejora/bug/configuración de un cliente sin proyecto abierto, se carga en Odoo para dejar evidencia. Cada colaborador que interviene carga horas en Clockify y se solicita confirmación de conformidad del cliente cuando corresponda.

**Nota sobre Post Mortem:** se retira la exigencia de documento Post Mortem para incidentes Critical/High hasta contar con capacidad real de cumplirla de forma sostenida. Cuando el equipo esté en condiciones, se reincorpora como mejora del proceso (registrar en R01 PG04 cuando corresponda analizar causa raíz de un incidente grave, aun sin el formato formal).

## Metodología de gestión de riesgos
La gestión de riesgos es un proceso continuo (detalle completo de la metodología truncado en la extracción — ver documento original, apartado 16).

## Normas ISO referenciadas
- ISO/IEC 27001:2022
- ISO 9001:2015 y Enmienda 1:2024
- (ISO/IEC 42001 referenciada en el marco de HITL y supervisión humana)

## Tabla de registros consolidados (muestra parcial)
| Identificación | Confecciona/Recolecta | Soporte | Disposición |
|---|---|---|---|
| Documento de Arquitectura Rev00 | Agente Arquitecto | digital | Permanente |
| Documento de Gestión de Configuración Rev00 | Agente DevOps | digital | Permanente |
| Template de Integración de Sistemas Rev00 | Agente Arquitecto | digital | Permanente |
| Plan de prueba Rev02 | Agente QAIThreex | digital | Permanente |
| Template Post Mortem Rev00 | Roles que atendieron el incidente | digital | Permanente |
| Template Gestión de Riesgo Proyecto Rev00 | Gerente/Líder de Proyecto | digital (Sheets) | Permanente |
| Horas de colaboradores | Cada colaborador | digital (Clockify) | Permanente |
| Código fuente | — | digital (GitLab) | Permanente |

## Comunicaciones internas/externas del área (muestra parcial)
| Tema | Se genera en | Responsable comunicación | A quién | Cómo | Cuándo |
|---|---|---|---|---|---|
| Inicio nuevo proyecto | Comercial | Comercial | Operaciones | Mail | Una vez aceptada la propuesta |
| Presentación del equipo al cliente | Operaciones | SM | Cliente | Reunión Kickoff | Una vez asignado el equipo |
| Fin de Proyecto | Operaciones | Gerente | Cliente | (detalle truncado) | — |

---
*Nota de extracción: este resumen se generó leyendo el visor de archivos del Project de Claude.ai. Algunas tablas y párrafos (marcados como "detalle truncado") no pudieron extraerse completos por límites técnicos de la herramienta de lectura; para el detalle exacto, consultar el .docx original en el Project o su fuente controlada en Drive/GitLab.*
