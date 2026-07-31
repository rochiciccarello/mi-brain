# ABLE — Manual de usuario (síntesis)

> Síntesis completa de `Manual_de_Usuario_ABLE_estilo_PPT.docx`, extraída directamente del documento local (no de vista web). ABLE es la plataforma de agentes de IA de IThreex mencionada en `knowledge.md` (tabla "Infraestructura IA").

## 01 · Bienvenida a ABLE
ABLE permite crear y utilizar agentes de inteligencia artificial capaces de responder, consultar información, conectarse con herramientas y ejecutar acciones sobre procesos de negocio.

**Propósito del manual:** ayudar a una persona que no conoce ABLE a entender qué puede hacer, qué beneficios obtiene y cómo comenzar a usar la plataforma de forma segura y efectiva.

**Beneficios clave:**
- ⚡ Menos tiempo operativo — reduce búsquedas manuales, tareas repetitivas y preparación de información.
- 🎯 Más foco en valor — libera a los equipos para decisiones, análisis y mejora del negocio.
- 🔎 Respuestas con contexto — consulta documentos y fuentes conectadas antes de responder.
- 🤖 Agentes especializados — cada agente puede tener rol, instrucciones, herramientas y fuentes propias.
- 🔗 Integraciones — con APIs, bases de datos, documentos, canales y automatizaciones.
- 📊 Trazabilidad — registra acciones, fuentes, recomendaciones y criterios utilizados.

## 02 · Qué es ABLE y qué beneficios aporta
ABLE no es solo un chat: es una plataforma para operar con agentes de IA que pueden asistir, recomendar y accionar según permisos y configuración. Permite:
- Responder consultas en lenguaje natural, sin comandos técnicos.
- Buscar información relevante en documentos, bases de conocimiento y fuentes conectadas.
- Generar resúmenes, informes, comunicaciones, minutas o análisis comparativos.
- Crear registros, tickets, reportes u otras acciones cuando el agente tiene herramientas habilitadas.
- Ejecutar tareas programadas mediante Scheduler (diaria, semanal, mensual o por intervalos).
- Trabajar junto con otros agentes especializados en arquitecturas multiagente.

**Diferencia clave:** un chatbot responde; un agente ABLE puede tener objetivo, contexto, fuentes, herramientas y capacidad de ejecutar acciones controladas.

## 03 · Conceptos esenciales
| Concepto | Qué significa para el usuario |
|---|---|
| Agente / Agéntico | Asistente de IA configurado para un propósito concreto: rol, instrucciones, fuentes y capacidades |
| Modelo de IA | El "cerebro" del agente; influye en precisión, velocidad, creatividad y costo |
| RAG / Base de conocimiento | Búsqueda en documentos propios antes de generar una respuesta |
| Tool | Acción específica que el agente puede ejecutar (ej. consultar stock, crear un ticket) |
| Skill | Habilidad reutilizable y versionable, asignable a varios agentes |
| MCP | Conexión estandarizada con bases de datos, APIs, archivos y sistemas externos |
| Scheduler | Programación automática de mensajes o tareas para un agente |
| A2A / Multiagente | Colaboración entre agentes especializados coordinados por un orquestador |

## 04 · Primeros pasos para usar ABLE
1. **Ingresá a la plataforma** — accedé con el usuario de tu organización, verificá el entorno correcto.
2. **Elegí el agente** — según tu necesidad: soporte, ventas, calidad, reportes, operaciones u otro.
3. **Explicá tu objetivo** — qué querés lograr, con qué contexto y en qué formato.
4. **Revisá la respuesta** — validá fuentes, supuestos, datos y acciones propuestas antes de decisiones críticas.

**Ejemplo de pedido efectivo:** "Necesito un resumen de los tickets abiertos de esta semana, separados por prioridad, con responsables y próximos pasos. Marcá riesgos y datos faltantes."

## 05 · Cómo formular una buena solicitud
La calidad de la respuesta depende mucho de la claridad del pedido:
- Indicá el objetivo (qué resultado necesitás).
- Agregá contexto (cliente, proyecto, período, fuente o proceso relacionado).
- Definí el formato (tabla, resumen ejecutivo, checklist, correo, reporte, paso a paso).
- Aclará restricciones ("usá solo documentos vigentes", "no inventes datos", "separá hechos de recomendaciones").
- Pedí trazabilidad cuando sea necesario (fuente utilizada, criterio aplicado, datos faltantes).

## 06 · Uso cotidiano del chat
El chat es la puerta de entrada para consultar, pedir análisis, generar documentos o solicitar acciones:
- 🔎 Consultar información — datos de documentos, procedimientos, proyectos o sistemas conectados.
- 🧾 Generar entregables — resúmenes, minutas, correos, reportes, documentación, comparativas.
- ⚙️ Pedir una acción — con permisos, dispara tools, skills o automatizaciones.
- ↩️ Iterar la respuesta — "hacelo más breve", "sumá responsables", "pasalo a tabla", "revisá con este criterio".

**Recomendación de seguridad:** cuando la respuesta impacte en una decisión crítica, verificá fuentes, vigencia y permisos. El agente asiste; la decisión final sigue siendo humana. *(Coherente con el principio HITL de FP02/PIA-01.)*

## 07 · Funciones principales de ABLE
- 📚 Documentos y RAG — responde usando PDF, Word, URLs, bases de datos u otras fuentes configuradas.
- ⚡ Skills — habilidades reutilizables para estandarizar tareas y acelerar casos frecuentes.
- ⏰ Scheduler — ejecución automática de tareas en días y horarios definidos.
- 🔗 MCP / Integraciones — conexión con sistemas de la organización vía APIs, bases y herramientas externas.
- 🤝 Multiagente A2A — agentes especialistas colaboran para resolver flujos complejos.
- 🌐 Canales — chat web, widget, WhatsApp u otros canales habilitados.

## 08 · Scheduler y tareas programadas
El Scheduler permite que ABLE envíe automáticamente un mensaje a un agente según una frecuencia definida:
- **Diario** — reportes operativos, alertas o resúmenes de avance.
- **Semanal** — informes ejecutivos, seguimiento de proyectos, estado de tickets.
- **Mensual** — cierres, métricas, auditorías, reportes de gestión.
- **Cada X tiempo** — monitoreos o controles recurrentes dentro de una ventana operativa.

**Ejemplo:** "Todos los lunes a las 9:00, generá un resumen de tareas vencidas y próximas a vencer, agrupadas por responsable, y enviá alertas sobre bloqueos."

## 09 · Guía para crear o configurar un agente
*(Sección para usuarios con permisos de configuración; nombres exactos pueden variar según versión/permisos.)*
1. **Definir propósito** — qué problema resuelve el agente y para quién.
2. **Definir rol e instrucciones** — cómo debe comportarse, tono, límites y criterios de respuesta.
3. **Seleccionar modelo** — balance entre precisión, velocidad, costo y contexto.
4. **Cargar fuentes** — documentos, URLs, bases o sistemas que el agente puede consultar.
5. **Asignar herramientas** — Tools, Skills, Webhooks o MCPs autorizados.
6. **Configurar canales** — chat web, widget, WhatsApp u otros canales disponibles.
7. **Probar con casos reales** — validar respuestas, fuentes, acciones y comportamiento ante datos faltantes.
8. **Publicar y monitorear** — medir uso, calidad, errores, ahorro de tiempo y satisfacción.

## 10 · Buenas prácticas de uso
- ✅ Ser específico — cuanto más claro el objetivo, mejor la respuesta.
- ✅ Pedir formato — tabla, lista, correo, resumen ejecutivo o checklist.
- ✅ Validar fuentes — especialmente con documentación interna.
- ✅ Separar hechos de opinión — pedir que se diferencie información encontrada, inferencias y recomendaciones.
- ⚠️ No compartir datos innecesarios — evitar cargar información sensible si no es necesaria.
- ⚠️ No asumir permisos — una acción solo se ejecuta si el agente está configurado para hacerlo.

## 11 · Problemas frecuentes y cómo resolverlos
| Situación | Qué hacer |
|---|---|
| El agente responde muy general | Agregá contexto, documento, cliente, período o el formato esperado |
| No encuentra información | Verificá si la fuente está cargada, vigente y accesible para ese agente |
| La respuesta parece incompleta | Pedí que liste supuestos, datos faltantes y qué fuente usó |
| No ejecuta una acción | Puede no tener Tool, Skill, permiso o integración habilitada |
| La respuesta no coincide con el proceso | Solicitá que use únicamente el procedimiento vigente y marque contradicciones |
| Demora en responder | Puede estar procesando documentos grandes, integraciones o herramientas externas |

## 12 · Métricas para evaluar valor
- ⏱️ Tiempo ahorrado — horas reducidas en búsqueda, armado de reportes o tareas repetitivas.
- ✅ Tasa de resolución — consultas o acciones resueltas sin escalamiento.
- 📚 Uso de fuentes — documentos más consultados, respuestas con respaldo, brechas de documentación.
- 📉 Errores evitados — disminución de olvidos, reprocesos o información dispersa.
- 📊 Adopción — usuarios activos, frecuencia de uso, áreas que más lo utilizan.
- 🔁 Mejora continua — ajustes aplicados a prompts, skills, fuentes e integraciones.

## 13 · Cierre
ABLE está pensado para aumentar la capacidad de trabajo de los equipos: ordenar información, acelerar tareas, mejorar la trazabilidad y habilitar nuevas formas de operar con IA.

**Idea central:** no se trata de reemplazar personas, sino de liberar tiempo operativo para que cada equipo se enfoque en las actividades que generan mayor valor — análisis, creatividad, decisiones y relación con clientes.

**Roadmap sugerido para adoptar ABLE:**
1. Elegir un caso de uso — identificar una tarea repetitiva, dispersa o crítica con impacto real.
2. Cargar fuentes confiables — documentos vigentes, sistemas correctos, reglas de negocio claras.
3. Probar con usuarios reales — validar respuestas, trazabilidad, utilidad y límites antes de escalar.
4. Medir y mejorar — registrar adopción, tiempo ahorrado y ajustes necesarios del agente.

**Resultado esperado:** un equipo que encuentra información más rápido, reduce tareas olvidadas, automatiza pasos repetitivos y toma decisiones con mayor contexto.
