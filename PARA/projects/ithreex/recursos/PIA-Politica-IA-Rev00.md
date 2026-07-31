# PIA-01 — Política de Inteligencia Artificial (síntesis Rev00)

> Síntesis estructurada del documento controlado `PIA_Politica_IA_Rev00.docx` (102 líneas), cargado en el Project "IThreex" de Claude.ai. Código PIA, Rev.00, realizado por Referente de Gobierno IA, clasificación Uso Interno, aprobado por Dirección. **La fuente autoritativa es el documento controlado en Drive/GitLab — esto es un resumen de contexto, no reemplaza el original.** La Rev03 vigente (ver `knowledge.md` > Estado actual) amplía esta base a 19 secciones / 8 páginas.

## 1. Propósito y alcance
Establecer las directrices operativas, técnicas y éticas para el desarrollo, integración, despliegue y uso interno/externo de soluciones de IA en IThreexGlobal. Cumplimiento obligatorio para todo el personal (empleados, contratistas, desarrolladores, consultores) que use herramientas de IA de terceros o participe en la creación de agentes, plataformas (ej. ABLE) y servicios de AIaaS.

## 2. Principios de gobernanza y ética de IA (ISO/IEC 42001)
Como empresa de desarrollo Cloud Native, MLOps y agentes inteligentes, IThreex asume:
- **Supervisión Humana (HITL):** ningún sistema de IA autónomo toma decisiones críticas que impacten contractual, legal o laboralmente a personas sin revisión e intervención humana calificada.
- **Transparencia y Divulgación:** todo producto/servicio de IThreex que interactúe con usuarios finales debe identificarse explícitamente como entidad de IA o notificar cuando el contenido fue generado sintéticamente.
- **Confiabilidad y Mitigación de Alucinaciones:** se aplican protocolos de verificación factual contra alucinaciones de modelos antes de pasar artefactos (código, informes, respuestas de agentes) a producción o clientes.
- **Equidad y No Discriminación:** los datasets de entrenamiento/fine-tuning o de asignación de contexto para agentes no deben inducir sesgos injustos por raza, género, religión, nacionalidad u origen socioeconómico.
- **Gestión del Ciclo de Vida del Modelo (MLOps):** se monitorea activamente el rendimiento de modelos en producción para prevenir degradación de precisión (*model drift*) o comportamientos no deseados.

## 3. Seguridad de la información y protección de datos (ISO/IEC 27001)

### 3.1 Clasificación de datos y prompts
Todo dato procesado con IA debe clasificarse antes de decidir qué herramienta puede usarse.

| Nivel | Descripción | Regla de uso |
|---|---|---|
| (nivel inferior — detalle truncado) | Información corporativa general | — |
| Confidencial | Datos de clientes, contratos, información comercial o de RRHH sensible | Solo Gateway LLM con virtual key del proyecto; MCP y skills deben estar clasificados como aptos para este nivel en su ficha de alta |
| Crítico / PII | Datos personales, información regulada o cuya exposición genera impacto legal o reputacional grave. Credenciales y secretos se tratan aparte y no pueden ingresarse en prompts | Solo herramientas expresamente habilitadas para este nivel, con aprobación del Comité de Gobierno de IA y controles adicionales (anonimización, minimización, revisión humana obligatoria) |

Ante la duda sobre el nivel de un dato, se clasifica en el nivel superior hasta confirmar lo contrario. Credenciales, claves privadas, tokens y secretos no pueden incorporarse a prompts, memorias, archivos de contexto, skills, código visible o logs — solo se consumen técnicamente desde un gestor de secretos autorizado.

### Código asistido por IA y propiedad intelectual
- Los asistentes de código (ej. Claude Code) solo pueden usarse mediante licencias corporativas configuradas para no telemedir ni almacenar fragmentos de código fuente privado.
- Antes de integrar código o librerías sugeridas por herramientas de IA, el desarrollador debe validar que la salida no infrinja licencias de código abierto de terceros (GPL, AGPL) ni derechos de autor.

## 4. Estándares para desarrollo de agentes e integraciones (AIaaS & ABLE)
Para proyectos donde IThreex construye o despliega agentes para clientes externos:
- **Aislamiento de entornos (Tenant Isolation):** los datos, contextos y memoria adaptativa de un cliente jamás deben cruzarse con los de otro cliente dentro de los agentes o LLM Gateways.
- **Gestión de credenciales y MCPs:** prohibido hardcodear API keys, tokens o secretos dentro de system prompts o entrenamiento de agentes.
- (Regla adicional sobre datos de clientes que requiere consentimiento expreso por escrito — detalle truncado en la extracción.)

## 5. Matriz de uso permitido
Decisión sobre datos de clientes / código propietario:
- ¿Pasa por API Enterprise / LLM Gateway seguro con política "No-Data-Retention"? → **SÍ**: permitido (bajo auditoría MLOps). → **NO**: prohibido.
- ¿Pasa por ChatGPT Web / Claude Web / herramientas públicas sin contrato B2B? → **Prohibido** en todos los casos.

## 6. Roles y responsabilidades
- **Oficial de Seguridad / Lead de Infraestructura:** audita el tráfico de APIs, evalúa contratos de privacidad con proveedores de IA y mantiene el listado de herramientas de IA autorizadas.
- **Equipo de MLOps & AI Engineering:** implementa guardrails, pruebas de alucinaciones/seguridad en prompts (prompt injection, etc.) — resto del detalle truncado en la extracción.

---
*Nota de extracción: este resumen se generó leyendo el visor de archivos del Project de Claude.ai. Algunos fragmentos (marcados "detalle truncado") no pudieron extraerse completos por límites técnicos de la herramienta de lectura; para el texto exacto, consultar el .docx original en el Project o su fuente controlada en Drive/GitLab. La política vigente es la Rev03 (19 secciones), más extensa que esta base Rev00.*
