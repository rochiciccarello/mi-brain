# Gobernanza de IA — Knowledge base

## Contexto
Proyecto de 6 meses de IThreex para implementar gobernanza de IA en un cliente: políticas de uso, Gateway LLM, Claude Code gobernado, agentes ABLE, control de MCP, Skills/RAG, budget de tokens, infraestructura y soporte técnico. Romi participa como Referente de Gobierno IA / Delivery Manager por parte de IThreex. Es un proyecto distinto (con outcome y deadline propios) del área general `ithreex`, que cubre el resto del trabajo de delivery/tooling interno.

**Referentes del cliente**: Rolando Genga (líder del proyecto), Sebastián Irazusta (sponsor), Ariel Keychian (desarrollo).

**Kickoff**: 2026-07-21. **Cierre semestral**: enero 2027.

## Alcance
104 tareas totales, distribuidas en 11 bloques:
- **Pre-kickoff** (9 tareas): congelar alcance, referentes, IdP/SSO, proveedores LLM, logs, piloto Claude Code, SLA, aprobadores.
- **V1** Definición y revisión de Políticas de Uso de IA (10 tareas) — owner Líder de Gobierno IA.
- **V2** Implementación del Gateway LLM (10 tareas) — Arquitecto/DevOps.
- **V3** Claude Code gobernado para IT (10 tareas) — Especialista Claude Code/DevSecOps.
- **V4** Agentes ABLE por área (10 tareas) — Especialista ABLE/AI Engineer.
- **V5** Control de MCP (10 tareas) — Especialista Integraciones/ABLE.
- **V6** Skills y RAG: registro y versionado (10 tareas) — Data/RAG Engineer.
- **V7** Budget de tokens y reporting (10 tareas) — FinOps/Gobierno IA.
- **V8** Infraestructura cloud u on-premise (10 tareas) — Arquitecto/DevOps/Seguridad.
- **V9** Soporte técnico y consultas (10 tareas) — Service Lead/Mesa de Ayuda.
- **Cierre semestral** (5 tareas): consolidar arquitectura, consolidar política, informe ejecutivo, recertificación, roadmap del siguiente semestre.

Fuente original: `recursos/Checklist.xlsx`. Detalle completo del roadmap: `recursos/roadmap-gobernanza-ia.md`. Visual de kickoff: `recursos/roadmap-timeline.html` (también publicado como Artifact).

## Decisiones tomadas
- **2026-08-02**: el roadmap se ordena por dependencias reales entre vectores (columna "Entrada/dependencia" del checklist), no por el número de vector — el número es un orden de documento (columna "Fuente", páginas de la propuesta), no de ejecución. Seguir el orden 1→9 literal generaría dos bloqueos: V2 (Gateway) necesita la decisión de infraestructura de V8, y V4 (Agentes ABLE) necesita los registros de V5 (MCP) y V6 (Skills/RAG) ya resueltos.
- **2026-08-02**: se creó el proyecto `gobernanza-ia` separado del área `ithreex` porque tiene outcome concreto y deadline (6 meses), a diferencia del resto del trabajo de IThreex que es continuo.

## Roadmap resumido (mes a mes)
| Mes | Vectores activos |
|---|---|
| 0 (Jul) | Pre-kickoff |
| 1 (Ago) | V1 completo, V8.1–8.3, V9.1–9.5 |
| 2 (Sep) | V8.4–8.10, V9.6/9.7/9.9/9.10, V2 completo, V5.1–5.4, V6.1–6.4 |
| 3 (Oct) | V9.8, V5.5–5.10, V6.5–6.10, V3 completo |
| 4 (Nov) | V4.1–4.4, V7.1–7.3 |
| 5 (Dic) | V4.5–4.10, V7.4–7.10 |
| 6 (Ene) | Cierre semestral (CS.01–CS.05) |

**Camino crítico**: V1 → V2 → V3, y V1 → (V5 + V6) → V4 → V7 → CS. Un atraso en V1 (Políticas) corre todo el proyecto en cascada.

## Aprendizajes / insights
- El checklist de un proyecto de gobernanza no viene pre-ordenado para ejecución — conviene siempre cruzar la columna de dependencias antes de armar un roadmap, aunque el documento tenga una numeración aparentemente secuencial.
- Varias tareas del checklist son recurrentes, no eventos únicos: 9.9/9.10 (KB y reporte de soporte) desde Sep, 7.10 (reporte de budget) desde Dic, 9.8 (gestión de releases de ABLE/MCP/Skills) desde Oct — todas corren mes a mes hasta el cierre, no se "completan" una sola vez.
