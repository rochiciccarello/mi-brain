# Key Metric Tree — Marketplace de ebooks (LatAm, hispanohablante)

> Armado con el skill `/product-metric-coach`. Contexto: perfil de cliente, mapa de valor,
> matriz de impacto/complejidad y brief de prototipo Fase 1 (asistente de lectura IA) en
> este mismo proyecto. El producto todavía está en Fase 1 (prototipo, sin lanzar) — este
> árbol es el marco a instrumentar cuando salga a producción, no datos que ya existan.

## Definiciones base

**Usuario activo**: no "abrió la app", sino tuvo una **sesión de lectura activa** (abrió
un ebook y avanzó páginas/tiempo de lectura real). El uso del asistente IA (resumir,
buscar citas) es un driver de engagement, no el evento que define "activo" — el valor
central del producto sigue siendo leer, no usar la IA.

**Ciclo natural → ventana**: **semanal (WAU)**. No es diario forzado (nadie lee todos
los días necesariamente) ni mensual (eso sería típico de un pago de factura). Los dos
jobs dominantes del perfil — "aprovechar tiempos muertos de trabajo" y "desconectarse
antes de dormir" — describen un hábito recurrente varias veces por semana.

## Árbol

```
Usuario activo: sesión de lectura con avance real (no solo apertura de app)
Ciclo natural: semanal → ventana: WAU

🌟 NORTH STAR (output): % de suscriptores con ≥1 sesión de lectura activa en la semana
├── REACH
│   └── L1: Suscriptores totales activos (base pagante)
│       ├── L2: Nuevos registros (mes)
│       ├── L2: Suscriptores totales acumulados (90 días)
│       └── L2: Instalaciones de la app (mes)
├── ACTIVATION
│   └── L1: % de nuevos suscriptores activados en 7 días
│       ├── L2: % que completan onboarding + eligen primer libro
│       ├── L2: % que leen ≥5 min en su primera semana
│       └── L2: Tiempo hasta la primera sesión de lectura (TTV)
├── ENGAGEMENT
│   └── L1: Minutos de lectura activa por usuario activo / semana
│       ├── L2: Sesiones de lectura por usuario / semana
│       ├── L2: % de sesiones con uso del asistente IA (resumen o citas)
│       └── L2: Progreso promedio de lectura (% avance de libro) / semana
├── RETENTION
│   └── L1: Retención de lectura semana a semana (cohortes)
│       ├── L2: % activos que vuelven activos la semana siguiente (W1→W2)
│       ├── L2: % activos que siguen activos 4 semanas después (W1→W4)
│       └── L2: % de usuarios "dormidos" reactivados en la semana
└── BUSINESS-SPECIFIC
    └── L1: Salud de la suscripción (monetización)
        ├── L2: % de renovación del plan (ciclo de facturación mensual)
        ├── L2: Churn rate de suscripción (mensual)
        └── L2: NPS / tasa de referidos (conecta con "ser referente de lecturas")
```

## Tabla de métricas

| Métrica | Nivel | Categoría | Definición | Fórmula | Ventana |
|---|---|---|---|---|---|
| % suscriptores con sesión de lectura activa | NSM | Output | Valor central entregado: leer de verdad, no solo pagar | (suscriptores con sesión activa en la semana) / (suscriptores totales) × 100 | Semanal |
| Suscriptores totales activos | L1 | Reach | Base pagante vigente | conteo de suscripciones vigentes | 90 días* |
| Nuevos registros | L2 | Reach | Cuentas nuevas creadas | conteo | Mensual* |
| Suscriptores acumulados | L2 | Reach | Total histórico de suscripciones activas | conteo | 90 días* |
| Instalaciones de la app | L2 | Reach | Descargas de la app | conteo | Mensual* |
| % nuevos activados en 7 días | L1 | Activation | Nuevos que llegan a leer, no solo registrarse | (nuevos con 1ª sesión de lectura en 7 días) / (nuevos del período) × 100 | Semanal |
| % completan onboarding + eligen libro | L2 | Activation | Primer paso hacia el valor | (completan ambos) / (nuevos) × 100 | Semanal |
| % leen ≥5 min en 1ª semana | L2 | Activation | Umbral mínimo de "probaron el producto" | (leen ≥5min) / (nuevos) × 100 | Semanal |
| Tiempo hasta 1ª sesión (TTV) | L2 | Activation | Fricción de arranque | mediana (hora 1ª sesión − hora registro) | Semanal |
| Minutos de lectura activa / usuario / semana | L1 | Engagement | Profundidad real de uso | suma minutos leídos / usuarios activos | Semanal |
| Sesiones de lectura / usuario / semana | L2 | Engagement | Frecuencia de retorno | conteo sesiones / usuarios activos | Semanal |
| % sesiones con uso del asistente IA | L2 | Engagement | Adopción de la feature de Fase 1 | sesiones con evento resumen/cita / sesiones totales × 100 | Semanal |
| Progreso promedio de lectura | L2 | Engagement | Avance real dentro del libro | % promedio de avance / usuario activo | Semanal |
| Retención semana a semana | L1 | Retention | Poder de permanencia del hábito | % activos en semana N que vuelven en N+1 | Semanal |
| % retención W1→W2 | L2 | Retention | Retención inmediata | igual a la de arriba, cohorte semana 1 | Semanal |
| % retención W1→W4 | L2 | Retention | Retención de mediano plazo | % activos en semana 1 que siguen activos en semana 4 | Semanal (cohorte) |
| % reactivados (win-back) | L2 | Retention | Recuperar usuarios dormidos | reactivados en la semana / usuarios dormidos elegibles × 100 | Semanal |
| Salud de la suscripción | L1 | Business-specific | Sostenibilidad del modelo de pago | — | Mensual** |
| % renovación de plan | L2 | Business-specific | Continuidad de pago | renovados / suscripciones a facturar × 100 | Mensual** |
| Churn rate | L2 | Business-specific | Pérdida de suscriptores | cancelados / suscriptores al inicio del mes × 100 | Mensual** |
| NPS / tasa de referidos | L2 | Business-specific | Beneficio social validado ("ser referente") | encuesta NPS + % que usan el link de regalo/referido | Mensual |

\* Reach es la única categoría con excepción de ventana según el método.
\*\* Segunda excepción (agregada, no del método base): la facturación de la suscripción
es inherentemente mensual (ciclo de cobro), no semanal como el resto del árbol.

## 3 métricas a vigilar cada semana
1. North Star: % de suscriptores con sesión de lectura activa.
2. Minutos de lectura por usuario activo (engagement/profundidad).
3. % de sesiones con uso del asistente IA — valida directamente la apuesta de la Fase 1
   antes de pasar a los big bets (pricing regional y traducción/simultaneidad editorial).
