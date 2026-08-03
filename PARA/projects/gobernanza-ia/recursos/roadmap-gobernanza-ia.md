# Roadmap — Proyecto de Gobernanza de IA (6 meses)

Fuente: `Checklist.xlsx` (104 tareas: Pre-kickoff + 9 vectores de 10 tareas c/u + Cierre semestral). Kickoff real ~2026-07-21 (varias tareas de Pre-kickoff ya completadas a esa fecha). Roadmap cubre Ago 2026 – Ene 2027.

## Vectores del checklist

| # | Vector | Owner IThreex |
|---|---|---|
| PK | Pre-kickoff | Service Lead / Arquitecto / Seguridad-IAM |
| V1 | Definición y revisión de Políticas de Uso de IA | Líder de Gobierno IA |
| V2 | Implementación del Gateway LLM | Arquitecto / DevOps |
| V3 | Claude Code gobernado para IT | Especialista Claude Code / DevSecOps |
| V4 | Agentes ABLE por área | Especialista ABLE / AI Engineer |
| V5 | Control de MCP | Especialista Integraciones / ABLE |
| V6 | Skills y RAG: registro y versionado | Data / RAG Engineer |
| V7 | Budget de tokens y reporting | FinOps / Gobierno IA |
| V8 | Infraestructura cloud u on-premise | Arquitecto / DevOps / Seguridad |
| V9 | Soporte técnico y consultas | Service Lead / Mesa de Ayuda |
| CS | Cierre semestral | Service Lead / Gobierno IA / Arquitecto |

## Roadmap mes a mes (por ID y nombre corto de tarea)

| Vector | Mes 0 (Jul) | Mes 1 (Ago) | Mes 2 (Sep) | Mes 3 (Oct) | Mes 4 (Nov) | Mes 5 (Dic) | Mes 6 (Ene) |
|---|---|---|---|---|---|---|---|
| **PK** | PK.01 Congelar alcance<br>PK.02 Designar referente<br>PK.03 Modelo de despliegue<br>PK.04 IdP/SSO<br>PK.05 Proveedores LLM<br>PK.06 Retención de logs<br>PK.07 Piloto Claude Code<br>PK.08 Canal y SLA<br>PK.09 Aprobadores | | | | | | |
| **V1** | | 1.1 Relevamiento<br>1.2 Clasificación de riesgo<br>1.3 Modelos aprobados<br>1.4 Datos y privacidad<br>1.5 Autonomía y HITL<br>1.6 Uso aceptable<br>1.7 Auditoría<br>1.8 Excepciones<br>1.9 Implementación técnica<br>1.10 Aprobación y capacitación | | | | | |
| **V8** | | 8.1 Decisión de despliegue<br>8.2 Arquitectura<br>8.3 Sizing | 8.4 IaC y ambientes<br>8.5 Seguridad<br>8.6 Red y egress<br>8.7 Observabilidad<br>8.8 Backup y DR<br>8.9 Pruebas<br>8.10 Handover | | | |
| **V9** | | 9.1 Canal<br>9.2 Severidades<br>9.3 SLA<br>9.4 Horas incluidas<br>9.5 Clasificación | 9.6 Terceros<br>9.7 Fuera de alcance<br>9.9 Conocimiento¹<br>9.10 Reporte² | 9.8 Releases³ | | |
| **V2** | | | 2.1 Arquitectura<br>2.2 Despliegue<br>2.3 Identidad<br>2.4 Modelos<br>2.5 Routing y fallback<br>2.6 Rate limits<br>2.7 Spend caps<br>2.8 Protección de datos<br>2.9 Observabilidad<br>2.10 Resiliencia | | | |
| **V5** | | | 5.1 Registro<br>5.2 Inventario de tools<br>5.3 Autorización<br>5.4 Credenciales | 5.5 Scopes<br>5.6 Validaciones<br>5.7 HITL<br>5.8 Idempotencia<br>5.9 Logging<br>5.10 Revocación | | |
| **V6** | | | 6.1 Registro de Skills<br>6.2 Inspección<br>6.3 Sandbox<br>6.4 Registro RAG | 6.5 Aislamiento<br>6.6 ACL en retrieval<br>6.7 Ciclo de vida<br>6.8 Prompt injection<br>6.9 Calidad<br>6.10 Versionado y rollback | | |
| **V3** | | | | 3.1 Alcance del piloto<br>3.2 Compatibilidad<br>3.3 Instalación administrada<br>3.4 Autenticación<br>3.5 Configuración versionada<br>3.6 Protección de repositorios<br>3.7 Comandos y acciones<br>3.8 MCP y herramientas<br>3.9 SDLC seguro<br>3.10 Pruebas de gobierno | | |
| **V4** | | | | | 4.1 Ficha del agente<br>4.2 Modelo y presupuesto<br>4.3 Prompt y guardrails<br>4.4 Acceso y canales | 4.5 Capacidades<br>4.6 Memoria<br>4.7 A2A<br>4.8 HITL<br>4.9 Evaluación<br>4.10 Release y operación | |
| **V7** | | | | | 7.1 Presupuesto<br>7.2 Separación de consumo<br>7.3 Etiquetado | 7.4 Alertas<br>7.5 Hard cap<br>7.6 Dashboard<br>7.7 Costo total<br>7.8 Conciliación<br>7.9 Eficiencia<br>7.10 Optimización² | |
| **CS** | | | | | | | CS.01 Consolidar arquitectura<br>CS.02 Consolidar política de IA<br>CS.03 Informe ejecutivo<br>CS.04 Recertificación<br>CS.05 Roadmap siguiente semestre |

¹ ² ³ Tareas recurrentes (no son un evento único, se repiten mes a mes una vez que arrancan):
- **9.9** (actualizar KB/runbooks al cerrar tickets): arranca Sep, corre todos los meses hasta el cierre.
- **9.10** (reporte mensual de soporte): arranca Sep, se repite cada mes hasta Ene.
- **7.10** (reporte mensual de budget): arranca Dic, se repite cada mes hasta Ene.
- **9.8** (gestionar releases de ABLE/MCP/Skills): arranca Oct cuando ya hay MCP y Skills para versionar, se activa cada vez que sale una versión nueva (incluida ABLE desde Dic).

## Por qué el orden no sigue el número de vector

El número de vector en el checklist original es un orden de documento (columna "Fuente": "Propuesta p. 17", "pp. 30-34"), no una secuencia de ejecución. Seguir el orden 1→9 literal generaría dos bloqueos reales, visibles en la columna "Entrada / dependencia" del Excel:

1. **V2 (Gateway) antes que V8 (Infraestructura)**: la tarea 2.2 depende de "Infraestructura y DNS" — no se puede desplegar el Gateway sin que la decisión de infraestructura (8.1) ya esté tomada.
2. **V4 (Agentes ABLE) antes que V5 (MCP) y V6 (Skills/RAG)**: la tarea 4.5 exige "vincular Skills, RAG, MCP y webhooks aprobados" — no puede resolverse si esos registros (V5, V6) todavía no existen.

Por eso el roadmap se ordenó según dependencias reales (columna "Entrada / dependencia"), no según el ID del vector. El ID se mantiene como identificador trazable contra el Excel original.

## Camino crítico

`V1 → V2 → V3` y `V1 → (V5 + V6) → V4 → V7 → CS`

Si **V1** (Políticas) se atrasa, todo el proyecto se corre en cascada — es el vector a proteger primero.

## Riesgo activo al armar este roadmap (2026-08-02)

6 de las 9 tareas de Pre-kickoff seguían sin completar (PK.04, PK.07, PK.08 no iniciadas) y la fecha plan de varias (2026-07-30) ya había vencido. Si no cierran en la primera semana de agosto, el Mes 1 completo (V1 + V8 + V9) se corre.
