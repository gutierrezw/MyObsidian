# Agente IA Autónomo — Diseño del Sistema

> Objetivo: Claude opera alineado a la misión de inversión del usuario.
> Automatizar "Seguimiento y Operaciones" — ítem explícito del Plan de Inversión (Gestión).

---

## Visión

Esto no es un bot de trading. Es un sistema de gestión de inversiones con IA incorporada.

Lo que se fue construyendo tiene una coherencia real:

- Los **datos** ya existen (posiciones, mercado, rebalanceo, riesgo)
- Las **señales** ya votan (consenso, 13F, sentimiento, técnicos)
- El **agente** ya decide y registra
- El **chat** ya conversa con contexto y memoria
- El **teletipo** ya muestra el acontecer autónomo

Lo que le falta para ser un sistema completo de gestión es que el **objetivo sea editable** desde la UI. Porque hoy Claude recibe la misión como texto fijo, pero la misión en realidad evoluciona: antes era acumular capital, ahora el 3% puede escalar, mañana puede cambiar el año o la meta.

Cuando eso esté, tenés un sistema donde:

1. Definís tu plan con sus riesgos y objetivos → desde la UI
2. El agente opera alineado a ese plan → sin intervención
3. El chat te explica por qué tomó cada decisión → con memoria
4. El teletipo muestra el acontecer en tiempo real → en la misma ventana

---

## Vista General — Las 6 Capas

> **Capa 6 — Meta-Monitoreo:** el agente también observa cómo funciona el propio sistema
> y genera un backlog interno de mejoras. Separado del backlog de co-work con el usuario.

```
╔══════════════════════════════════════════════════════════════════════╗
║  MISIÓN  (Gestión)                                                   ║
║  Meta: 1.2M USD en 2030 · Ingresos pasivos 3% anual · Apalancado    ║
╚══════════════════════╦═══════════════════════════════════════════════╝
                       ║ define objetivos y límites
                       ▼
╔══════════════════════════════════════════════════════════════════════╗
║  CAPA 1 — CONFIGURACIÓN  ✅ IMPLEMENTADO                             ║
║                                                                      ║
║  sesion.monto_por_trade = 170   → monto BASE; real = max(170, price) ║
║  sesion.gainInversion = 100     → si gain_usd ≥ 100 → eval captura  ║
║  sesion.llave_privada (JSON)    → agente_ia + preservation           ║
║                                                                      ║
║  Bloque agente_ia en llave_privada (vehiculo=Stock):                 ║
║    activo: false → true para activar                                 ║
║    monto_por_trade: 170 (ajustado al precio si precio > 170)         ║
║    gate_consenso_min: 4                                              ║
║    gate_inst_score_min: 0.5                                          ║
║    leverage_max: 1.8 · risk_real_max: 2.0 · deuda_max_pct: 35       ║
╚══════════════════════╦═══════════════════════════════════════════════╝
                       ║ parametriza
                       ▼
╔══════════════════════════════════════════════════════════════════════╗
║  CAPA 2 — DATOS  ✅ IMPLEMENTADO (2026-06-15)                        ║
║                                                                      ║
║  ┌─────────────────┐  ┌──────────────────┐  ┌────────────────────┐  ║
║  │  PORTFOLIO       │  │  MERCADO          │  │  RIESGO / DEUDA    │  ║
║  │                 │  │                  │  │                    │  ║
║  │ posiciones      │  │ lastPrice        │  │ deuda_total_usd    │  ║
║  │ avgcost         │  │ consenso_tag     │  │ margen_libre_ib    │  ║
║  │ ROI actual      │  │ consenso_suma    │  │ leverage_actual    │  ║
║  │ gain_usd        │  │ inst_score       │  │ risk_real (Lev×β)  │  ║
║  │ dividendos      │  │ sentiment_score  │  │ ltv_binance        │  ║
║  │ encartera Y/N   │  │ dividendYield    │  │ mrg_risk_pct       │  ║
║  │ categoriaActivo │  │ monto_sugerido*  │  │                    │  ║
║  └─────────────────┘  └──────────────────┘  └────────────────────┘  ║
║                                                                      ║
║  ┌──────────────────────────────────────────────────────────────────┐ ║
║  │  REBALANCEO — 4 DIMENSIONES (DataHub.manager_buysell)            │ ║
║  │                                                                  │ ║
║  │  sector   → peso%, objetivo=1/N, gap_pct, gap_valor             │ ║
║  │  region   → peso%, objetivo=1/N, gap_pct, gap_valor             │ ║
║  │  activos  → tipos (Exchange/Oro/Stock/Crypto/Bonos/Cash)        │ ║
║  │  dividends→ ingreso total portafolio (anual)                    │ ║
║  │                                                                  │ ║
║  │  ▼ subponderado · ▲ sobreponderado · ✓ equilibrado (gap<3%)     │ ║
║  └──────────────────────────────────────────────────────────────────┘ ║
║                                                                      ║
║  ┌──────────────────────────────────────────────────────────────────┐ ║
║  │  RANKING REBALANCEO — Top 5 (DataHub.rebalanceo["Stock"])        │ ║
║  │                                                                  │ ║
║  │  Generado por RebalanceEngine.rank() — símbolos priorizados      │ ║
║  │  por score estructural: gaps normalizados × dimensión faltante   │ ║
║  │  Incluye: symbol · score · dimension · monto_sugerido            │ ║
║  └──────────────────────────────────────────────────────────────────┘ ║
║                                                                      ║
║  ┌──────────────────────────────────────────────────────────────────┐ ║
║  │  OPORTUNIDADES BUY (DataHub.info[sym]["buy" | "dividends"])      │ ║
║  │                                                                  │ ║
║  │  Calculadas por oportunidades_buy() sobre posiciones activas:    │ ║
║  │  · tipo: "buy" (sin dividendo) o "dividends" (con yield>0)      │ ║
║  │  · ganancia_inversión: ROI proyectado si se compra ahora        │ ║
║  │  · cantidad_buy: acciones a adquirir con monto_base             │ ║
║  │  · avgCost_post: nuevo costo promedio tras la compra            │ ║
║  │  · dividendYield: tasa anual proyectada post compra             │ ║
║  │  Ordenadas por gain_inversion ascendente (más atractivas primero)│ ║
║  └──────────────────────────────────────────────────────────────────┘ ║
║                                                                      ║
║  ┌──────────────────────────────────────────────────────────────────┐ ║
║  │  OPORTUNIDADES SELL (DataHub.info[sym]["sell"])                  │ ║
║  │                                                                  │ ║
║  │  Calculadas por oportunidades_sell() — lotes ganadores:          │ ║
║  │  · profit: ganancia total USD captuable                         │ ║
║  │  · roi: % de ganancia sobre costo acumulado de lotes            │ ║
║  │  · cantidad_sell: acciones con ganancia disponibles             │ ║
║  │  · lotes: número de compras individuales en ganancia            │ ║
║  │  Ordenadas por profit descendente (más ganancia primero)         │ ║
║  └──────────────────────────────────────────────────────────────────┘ ║
║                                                                      ║
║  ┌──────────────────────────────────────────────────────────────────┐ ║
║  │  CANDIDATOS EXTERNOS (IaTrace.select_candidatos_ia)              │ ║
║  │                                                                  │ ║
║  │  Ex-cartera (encartera = 'N') sin marca de no reingreso,        │ ║
║  │  con consenso ≥ gate_min (el universo nunca entra):             │ ║
║  │  · consenso_suma · inst_score · dividendYield                   │ ║
║  │  · monto_sugerido = max(monto_base, lastPrice)                  │ ║
║  └──────────────────────────────────────────────────────────────────┘ ║
║                                                                      ║
║  * Claude cruza las 3 fuentes BUY (oport_buy + candidatos externos  ║
║    + ranking rebalanceo) y prioriza lo que aparece en más de una.   ║
║                                                                      ║
║  Fuentes: IBroks_Client · MarketScreen · Agente_LtvControl           ║
║           Agente_ConsensoCache · Agente_13FScores · RebalanceEngine  ║
║           oportunidades_buy() · oportunidades_sell() en TickerInfo  ║
╚══════════════════════╦═══════════════════════════════════════════════╝
                       ║ alimenta
                       ▼
╔══════════════════════════════════════════════════════════════════════╗
║  CAPA 3 — SEÑALES  ✅ EXISTE                                         ║
║                                                                      ║
║  Voto Net    · ¿flujo institucional neto positivo?                   ║
║  Voto Opt    · ¿opciones Call dominan?                               ║
║  Voto Flujo  · ¿entradas > salidas institucionales?                  ║
║  Voto Ana    · ¿análisis técnico alinea?                             ║
║  Voto Val    · ¿precio está por debajo del valor justo?              ║
║  Voto Cob    · ¿cobertura de analistas es positiva?                  ║
║  Voto Sent   · ¿sentimiento de noticias acompaña? (🧪 en prueba)    ║
║                                                                      ║
║  Resultado → consenso_tag: UNANIME · CONSENSO · TENDENCIA           ║
║                             NEUTRAL · ALERTA · SALIDA                ║
╚══════════════════════╦═══════════════════════════════════════════════╝
                       ║ informa
                       ▼
╔══════════════════════════════════════════════════════════════════════╗
║  CAPA 4 — DECISIÓN  ✅ IMPLEMENTADO — Agente_ClaudeIA                ║
║                                                                      ║
║  @wait_rate(86400, persist=True) — corre 1 vez por día               ║
║  Modelo: claude-haiku-4-5-20251001                                   ║
║                                                                      ║
║  Contexto que recibe Claude:                                         ║
║  ┌─────────────────────────────────────────────────────────────┐     ║
║  │  Portfolio: symbol · ROI% · mkt$ · gain_usd · [GAINS?]     │     ║
║  │  Posiciones con ganancia ≥ min_ganancia (gains_candidate)   │     ║
║  │  Rebalanceo: sector/región/tipos con peso% y ▼▲✓            │     ║
║  │  Dividendos: ingreso total portafolio                       │     ║
║  │  Candidatos: consenso_suma · inst_score · yield             │     ║
║  │              monto_sugerido = max(monto_base, lastPrice)    │     ║
║  │  Límites: monto_base · leverage_max · inst_score_min        │     ║
║  └─────────────────────────────────────────────────────────────┘     ║
║                                                                      ║
║  Instrucciones al modelo:                                            ║
║  · BUY → priorizar candidatos alineados con dimensiones ▼            ║
║  · BUY → usar monto_sugerido del candidato elegido                   ║
║  · [GAINS?] → evaluar si el contexto justifica captura (SELL) u HOLD ║
║                                                                      ║
║  Decisiones posibles:                                                ║
║  → BUY    símbolo + monto + justificación                            ║
║  → HOLD   motivo registrado                                          ║
║  → SELL   símbolo (gains capture o salida)                           ║
║  → ALERTA condición de riesgo detectada                              ║
╚══════════════════════╦═══════════════════════════════════════════════╝
                       ║ registra / ejecuta
                       ▼
╔══════════════════════════════════════════════════════════════════════╗
║  CAPA 5 — TRAZABILIDAD + UI  ✅ IMPLEMENTADO (Fase 1)                ║
║                                                                      ║
║  ┌──────────────────────┐  ┌───────────────────────────────────────┐ ║
║  │  Panel IA Trace       │  │  Asistente de Inversión (chat)        │ ║
║  │                      │  │                                       │ ║
║  │  Tab System → IA Trace│  │  Ventana flotante — Claude API        │ ║
║  │  Auto-refresh 60s    │  │  Memoria persistente entre sesiones   │ ║
║  │  Timer próximo ciclo │  │  Multi-turno (historial completo)     │ ║
║  │  Colores por decisión│  │  Contexto: portfolio actual           │ ║
║  │  BUY=verde SELL=rojo │  │  Guardado en chatbot_history.json     │ ║
║  └──────────────────────┘  └───────────────────────────────────────┘ ║
╚══════════════════════════════════════════════════════════════════════╝
```

---

## Capa 6 — Meta-Monitoreo  (backlog propio del agente)

El agente no solo opera — también observa cómo funciona el sistema y registra
oportunidades de mejora en su **propio backlog**, separado del backlog de co-work.

```
╔══════════════════════════════════════════════════════════════════════╗
║  CAPA 6 — META-MONITOREO  [pendiente Fase 3+]                        ║
║                                                                      ║
║  El agente observa:                                                  ║
║                                                                      ║
║  ┌──────────────────────────────────────────────────────────────┐    ║
║  │  Agentes del sistema                                         │    ║
║  │  · ¿Algún agente falló repetidamente?                        │    ║
║  │  · ¿Hay datos que siempre llegan vacíos?                     │    ║
║  └──────────────────────────────────────────────────────────────┘    ║
║  ┌──────────────────────────────────────────────────────────────┐    ║
║  │  Decisiones propias                                          │    ║
║  │  · ¿Qué gates rechazaron oportunidades que resultaron buenas?│    ║
║  │  · ¿El prompt produce decisiones consistentes?               │    ║
║  └──────────────────────────────────────────────────────────────┘    ║
║                                                                      ║
║  → Registra en tabla `ia_mejoras` (backlog propio del agente)        ║
║  → Se mostrará en Panel IA Trace (sub-tab "Mejoras")                 ║
║  → NO se mezcla con el BACKLOG.md de co-work                         ║
╚══════════════════════════════════════════════════════════════════════╝
```

---

## Prompt real enviado a Claude (Fase 1)

```
Sos el agente de inversión autónomo. Misión: acumular capital hacia 1.2M USD en 2030
generando ingresos pasivos ≥3%/año. Foco en dividendos, uso moderado de apalancamiento IB.
En crisis → Hold o sumar posiciones, nunca vender por pánico.

Fecha: YYYY-MM-DD HH:MM

Portfolio actual (Stock):
  BP:   ROI=+12.3% | mkt=$830  | gain=$91
  PBR:  ROI=+18.1% | mkt=$5200 | gain=$390 [GAINS?]
  ABBV: ROI=+22.4% | mkt=$9800 | gain=$210 [GAINS?]

Posiciones con ganancia ≥$100: PBR, ABBV

Candidatos de entrada (consenso ≥ 4):
  MO  (Altria Group Inc      ): consenso_suma=6 inst_score=0.72 yield=8.2% monto_sugerido=$170
  T   (AT&T Inc              ): consenso_suma=5 inst_score=0.61 yield=6.1% monto_sugerido=$170
  VZ  (Verizon Comm          ): consenso_suma=5 inst_score=0.58 yield=6.8% monto_sugerido=$170
  NVDA(NVIDIA Corporation    ): consenso_suma=4 inst_score=0.81 yield=0.1% monto_sugerido=$135

Límites: monto_base=$170 (ajusta al precio del activo) | leverage_max=1.8x | inst_score_min=0.5

Para BUY: usá el monto_sugerido del candidato elegido.
Para [GAINS?]: evaluá si el contexto justifica captura parcial (SELL) u HOLD.

Producí UNA decisión con formato JSON exacto:
{"decision": "BUY|SELL|HOLD|ALERTA", "simbolo": "TICKER_O_VACIO", "monto": 0, "motivo": "max 150 chars"}
```

**Nota NVDA:** precio $135 > monto_base $170 → monto_sugerido=$135 (1 acción). Así ningún activo queda
excluido por precio — siempre se puede comprar al menos 1 acción.

---

## Flujo de una Decisión BUY

```
Agente_ClaudeIA corre (@wait_rate 86400 — 1 vez/día)
        │
        ├─ 0. Calendario: DataHub.mercado_abierto("Stock") — sábado/domingo SKIP
        │        Stock y FCI/BBVA.ARS operan solo días hábiles. La guarda va antes
        │        de la llamada a la API: sin mercado no hay propuesta que ejecutar
        │        y el request se ahorra. Misma regla que opportunity_handler_message_*
        │        (agregada 2026-08-23 tras una propuesta SELL FBA HORIZONTE un sábado)
        │
        ├─ 1. Lee parámetros del vehículo (sesion.llave_privada)
        │        monto_por_trade=170, gate_consenso_min=4, leverage_max=1.8
        │
        ├─ 2. Lee portfolio de DataHub (posiciones + gain_usd por posición)
        │        Marca [GAINS?] donde gain_usd ≥ min_ganancia (100)
        │
        ├─ 3. Obtiene candidatos de mercado (consenso_suma ≥ 4, no en cartera)
        │        Calcula monto_sugerido = max(monto_por_trade, lastPrice)
        │
        ├─ 4. Llama Claude API (Haiku) con contexto completo
        │        → Claude decide: BUY candidato | SELL gains | HOLD | ALERTA
        │
        ├─ 5. Registra en ia_trace
        │        timestamp · símbolo · decisión · monto · motivo · PENDIENTE
        │
        └─ 6. [Fase 2] Envía propuesta Telegram con botones ✅/❌
```

---

## Asistente de Inversión (Chat)

Ventana flotante siempre disponible. La columna izquierda es el teletipo de decisiones autónomas
(`ia_trace`); la derecha tiene **dos vistas**, una por ícono de la barra (2026-11-19):

| Ícono | Vista | Qué muestra | Área |
|---|---|---|---|
| 333 (noticias) | **Sugerencias** | Tarjetas de oportunidad BUY/SELL, mensajes entrantes de Telegram, detalle de una decisión del teletipo (doble clic) | `area_mensaje` |
| 334 (IA) | **Consulta IA** | Preguntas sobre la cartera y respuestas de Claude, con el input | `area_chat` |

Antes las dos cosas compartían un área: el historial del chat se repintaba entre las oportunidades
y `_reemplazar_ultimo()` borraba "las últimas 3 líneas", así que una tarjeta llegada durante la
consulta podía quedar pisada por la respuesta. Ahora cada área marca dónde empieza su último
mensaje (mark `ultimo`) y el reemplazo borra desde ahí. El ícono 334 no tenía `command` y el 333
llamaba a un método inexistente (`enviar_mensaje`).

| Característica | Detalle |
|---|---|
| Backend | Claude Opus 5.5 (`claude-opus-5-5`) por SDK `anthropic`, streaming, `effort: medium`, sin thinking · clave de la sesión `ClaudeAPIC` |
| Memoria | Persiste entre sesiones → `tmp/chatbot_history.json`, se repinta en `area_chat` |
| Multi-turno | A Claude van los últimos 20 mensajes. Si la consulta falla, la pregunta sale del historial: dos `user` seguidos los rechaza la API |
| Contexto | **Foto de la cartera** en el system prompt, congelada 30 min para que la caché del prompt sirva: un bloque por vehículo con totales, reparto por tipo de activo y una línea por posición con su Consenso; Fear & Greed de CNN y su componente de volatilidad (`kpi_snapshot.fear`/`fear_ts`/`vix` — ese `vix` **no es el VIX**); deuda real (margen IB contra el techo de 7.000, préstamo Binance). El polvo < 1 USD queda fuera |
| Herramientas | 4, de solo lectura: `posicion_detalle` (lotes y últimas órdenes), `consenso_simbolo` (votos), `traza_decisiones` (historial de decisiones de la app), `oportunidades_vigentes` (CSV de sugerencias BUY/SELL). Hasta 8 vueltas por pregunta |
| Reglas | Asesor de consulta, no ejecuta órdenes. Antes de sugerir comprar, vender o promediar mira los lotes y lo que sugirió la app. No mezcla vehículos. Conoce el techo de margen y el LTV ~28% |
| Costo | ~4 a 10 centavos USD por pregunta; se registra con `track_claude_usage("ClaudeAPIC")` |
| Privacidad | **Cada pregunta manda montos y posiciones de la cartera a Anthropic.** Excepción aprobada por el usuario el 2026-11-19 a la regla "datos financieros propios nunca en terceros" |
| Archivo | `Class_AsesorIA.py` → `AsesorCartera.consultar()`; `Class_DashBot.py` → `Chatbot._enviar()`; vistas en `_mostrar_vista()` / `_crear_area()` |

---

## Panel IA Trace

Sub-tab en `System` → `IA Trace`.

| Feature | Detalle |
|---|---|
| Auto-refresh | Cada 60 segundos automático |
| Timer agente | Muestra "Agente_ClaudeIA: próximo en Xh YYm" |
| Columnas | ID · Fecha · Vehículo · Símbolo · Decisión · Monto · Motivo · Estado |
| Colores | BUY=verde · SELL=rojo · HOLD=gris · ALERTA=naranja |
| Fuente | `IaTraceScreen.select_trace(limit=100)` |
| Archivo | `Class_SystemStatus.py` → `ia_trace_system()` |

---

## Estructura del prompt actual (verificado en código, 2026-08-20)

`_armar_contexto_ia()` arma el dict `ctx` y `_claude_ia_eval()` lo convierte en texto
(`Class_DashBot.py:734-883`). Orden real del prompt enviado a Claude:

| # | Bloque | Fuente del dato | Función texto |
|---|---|---|---|
| 1 | Misión (meta_capital/meta_año/ingreso_pasivo_pct/mision) | `ia_config.get("plan", {})` — `agente_ia.plan` | inline (L856-859) |
| 2 | Fecha | `ctx["fecha"]` | inline |
| 3 | Portfolio actual (Stock) | `DataHub.manager_positions["Stock"]` | `_portfolio_txt()` |
| 4 | Posiciones candidatas a captura de ganancia | `gains_capture.min_ganancia` + portfolio | inline (`gains_txt`) |
| 5 | Rebalanceo — diversificación (sector/región/activos) | `DataHub.manager_buysell` | `_rebalanceo_txt()` |
| 6 | Ranking rebalanceo (top 5) | `DataHub.rebalanceo["Stock"]["ranking"]` | `_ranking_txt()` |
| 7 | Oportunidades BUY del sistema | `DataHub.info[symbol]` | `_oport_buy_txt()` |
| 8 | Oportunidades SELL del sistema, en USD y sobre el piso `gains_oportunidades` del vehículo (desde 2026-12-23) | `DataHub.get_info_symbols_gain()` + `DataHub.supera_piso_venta()` | `_oport_sell_txt()` |
| 9 | Candidatos externos: ex-cartera sin marca de no reingreso, consenso ≥ gate (desde 2026-11-23, `plan-valoracion.md` § 5b) | `IaTrace.select_candidatos_ia()` | `_candidatos_txt()` |
| 10 | Contexto FCI (cartera BBVA/Santander) | `DiariaCNV()` | `_fci_contexto_txt()` |
| 11 | Rotación FCI sugerida (RV→RF misma entidad) | `DiariaCNV()` | `_fci_rotacion_txt()` |
| 12 | Límites (monto_base, leverage_max, inst_score_min) | `ctx["pinvertir"]` + `ia_config` | inline |
| 13 | Instrucciones de cruce BUY/SELL/rotación FCI | texto fijo | inline |
| 14 | Formato de salida JSON exigido | texto fijo | inline |

**Lo que NO entra en el prompt hoy:** las tablas `plan`/`variablesplan` (objetivo narrativo
`plan.proyecto`, riesgos, esfuerzo, económico, personal, `salida_emergencia`) — `_armar_contexto_ia()`
nunca llama `select_plan()`/`select_variablesplan()`. Ver [[debate-2026-08-19-integracion-tabs-datahub]]
para la propuesta concreta de sumar un bloque 4bis "Riesgos identificados por el usuario" +
"Criterios de salida de emergencia" entre los bloques 4 y 5.

**Salida esperada de Claude:** JSON estricto `{"decision": "BUY|SELL|HOLD|ALERTA", "simbolo": "...",
"monto": 0, "motivo": "..."}`, enviado vía `call_claude(prompt, api_key, "ClaudeAPIP", self.logger,
max_tokens=500, timeout=20)` de `Modulos_Utilitarios.py`. Hasta `4f04dd1` (2026-12-02) era el método
`_call_claude` de `ClassAgenteIA`, copia del de `AgentManager`.

### Ejemplo (datos ilustrativos, no un trace real)

Salida de `_claude_ia_eval()` con valores de ejemplo, para ver el texto final tal como lo recibe
Claude (formato exacto, no resumido):

```
Sos el agente de inversión autónomo. Misión: acumular capital hacia 1.2M USD en 2030 generando
ingresos pasivos ≥3%/año. Foco en dividendos, uso moderado de apalancamiento IB. En crisis → Hold
o sumar posiciones, nunca vender por pánico.

Fecha: 2026-08-20

Portfolio actual (Stock):
  AAPL: ROI=+12.4% | mkt=$4200 | gain=$463 | consenso=5
  KO: ROI=+8.1% | mkt=$2100 | gain=$156 [GAINS?] | consenso=4
  O: ROI=-3.2% | mkt=$1800 | gain=-$59 | consenso=3

Posiciones con ganancia ≥$100 (candidatas a captura): KO

Rebalanceo — diversificación actual (▼=subponderado, ▲=sobreponderado, ✓=equilibrado):
  Sectores (total $8100): Tech=52%▲ | Consumer=26%✓ | REIT=22%▼
  Regiones (total $8100): US=100%▲
  Dividendos: ingreso total portafolio $312/año

Ranking rebalanceo (top 5 por motor estructural):
  O: score=0.81 dim=sector monto=$400
  VZ: score=0.74 dim=region monto=$350

Oportunidades BUY detectadas por el sistema:
  VZ: tipo=dividendo qty=20 yield=6.8% gain_inv=+0.021 avgcost_post=$39.10

Oportunidades SELL detectadas por el sistema:
  (ninguna)

Candidatos externos (consenso ≥ 4):
  JNJ (Johnson & Johnson): consenso_suma=5 inst_score=0.71 yield=3.1% monto_sugerido=$180

Cartera FCI (ARS=X 30d: -4.20% | señal: RF | total $950):
  [RV] FBA | 30d: -6.10% | alpha vs USD: -1.90% ✗
  RF deprimido BBVA: FBA Renta Fija (30d: -1.20%)

Rotación FCI sugerida (si SELL sobre RV, rotar al RF más deprimido de la misma entidad):
  BBVA → FBA Renta Fija (rend30d: -1.20% | rend90d: -0.40%)

Límites: monto_base=$170 (se ajusta al precio del activo) | leverage_max=1.8x | inst_score_min=0.5

Para BUY: cruzar oportunidades BUY del sistema con candidatos externos y ranking rebalanceo.
Priorizar los que aparecen en más de una fuente y alineen con dimensiones subponderadas (▼).
Para posiciones [GAINS?] o SELL del sistema: evaluá si el contexto justifica captura (SELL) u HOLD.
Si el SELL es sobre un FCI de Renta Variable, en el motivo indicar hacia qué fondo de Renta Fija rotar.

Producí UNA decisión con formato JSON exacto:
{"decision": "BUY|SELL|HOLD|ALERTA", "simbolo": "TICKER_O_VACIO", "monto": 0, "motivo": "explicación
en 2-3 oraciones completas: qué acción, por qué ahora, qué se espera lograr. Sin abreviaturas."}
```

Con este ejemplo, la decisión esperable sería `BUY VZ` (aparece en oportunidades BUY, ranking
rebalanceo y calza con el sector subponderado REIT/dividendos) — ilustra por qué el cruce de
fuentes (bloque 13) importa más que cualquier bloque individual.

---

## Propuesta — nuevo bloque de prompt (Capa 4, no implementado)

Objetivo: que la IA decida en función del plan completo del usuario (riesgos y criterios de salida
que hoy solo viven en Obsidian/UI, nunca leídos por el agente), no solo de las 4 métricas numéricas
de `agente_ia.plan`. Cambio acotado a `_armar_contexto_ia()` + `_claude_ia_eval()`.

**1. `_armar_contexto_ia()` — agregar al `ctx`:**
```python
variables = self.Mysql.select_variablesplan(idcuenta) or []
ctx["riesgos"] = [v for v in variables if v.get("tipo") == "riesgos"]
ctx["salida_emergencia"] = [v for v in variables if v.get("tipo") == "salida_emergencia"]
```
Nota: `select_variablesplan(idcuenta)` no filtra por `tipo` en la firma — trae todas las filas de
la cuenta, el filtro se hace en Python como arriba. Campos usables por fila: `ditem`, `observaciones`.

**2. `_claude_ia_eval()` — nueva función texto (mismo patrón que `_portfolio_txt()`):**
```python
def _riesgos_txt():
    rows = ctx.get("riesgos", [])
    if not rows:
        return "  (sin riesgos registrados)"
    return "\n".join(f"  - {r['ditem']}" + (f": {r['observaciones']}" if r.get("observaciones") else "")
                      for r in rows)

def _salida_emergencia_txt():
    rows = ctx.get("salida_emergencia", [])
    if not rows:
        return "  (sin criterios de salida definidos)"
    return "\n".join(f"  - {r['ditem']}" + (f": {r['observaciones']}" if r.get("observaciones") else "")
                      for r in rows)
```

**3. Nuevo bloque en el prompt** — insertar entre el bloque 4 (gains) y el bloque 5 (rebalanceo)
de la tabla de arriba:
```python
f"Riesgos identificados por el usuario (considerar antes de sumar exposición):\n{_riesgos_txt()}\n\n"
f"Criterios de salida de emergencia (si se cumplen, priorizar SELL/ALERTA sobre HOLD):\n"
f"{_salida_emergencia_txt()}\n\n"
```

**Efecto esperado:** el prompt pasa de 14 a 16 bloques. La instrucción de cruce (bloque 13) también
debería actualizarse para mencionar explícitamente los riesgos/salida como criterio de corte, no solo
de contexto informativo — sin eso, Claude puede leer el bloque y no priorizarlo en la decisión final.

**Estado:** propuesto y documentado, no implementado. Pendiente de que el usuario confirme el
alcance antes de tocar `Class_DashBot.py`. Ver [[debate-2026-08-19-integracion-tabs-datahub]] (Historial
2026-08-20) para el contexto de la decisión.

---

## Plan de trabajo — integración riesgos/salida_emergencia (revisado tras crítica externa, 2026-08-20)

Por pedido explícito del usuario ([[feedback_validar_integracion_por_capa]]) esta propuesta se validó
contra las 6 capas, y por pedido adicional del usuario se sometió a **revisión crítica independiente**
(Opus, sesión nueva sin el historial de quien diseñó el plan — prompt en
[[prompt-revision-opus-riesgos-salida-emergencia]]). Esa revisión encontró errores de hecho en la
primera versión de este plan, verificados uno por uno contra el código. Lo que sigue es la versión
corregida — la tabla original (7 celdas "decisión cerrada") quedó **invalidada en 2 de sus 6 filas**.

### Hallazgo 1 — el agente NO corre en 3 vehículos, corre solo en Stock

`Agente_ClaudeIA` (`Class_DashBot.py:543`) hace `_load_params("Stock")` hardcodeado (línea 545), inserta
el trace con `vehiculo="Stock"` fijo (línea 570), el prompt dice literal `"Portfolio actual (Stock)"`
(línea 861), y `self.vehiculo = "Stock"` está fijado en `__init__` (línea 93). No existe instancia
Crypto ni BotCrypto de este agente — es **una sola llamada Haiku por día** (`claude-haiku-4-5`,
`max_tokens=500`, línea 882), no 3.

**Impacto:** el plan original decía "probar primero en Crypto B0000001" y "confirmar que los 3
vehículos leen la misma fila" — describía un sistema que no existe. Ese error nació exactamente del
problema que la validación por capas buscaba prevenir: se razonó sobre un modelo mental del sistema,
no sobre el código. Queda como caso de estudio para [[feedback_validar_integracion_por_capa]] — validar
capa por capa no sustituye verificar en código cómo corre hoy el componente que se está modificando.

### Hallazgo 2 — Capa 1 estaba justificada exactamente al revés

El plan original decía que `variablesplan` "vive scoped por `idcuenta`, compartida automáticamente
entre Stock/Crypto/BotCrypto". **Scope por `idcuenta` es aislar, no compartir** — y los `idcuenta` son
distintos por vehículo (`Class_DashBot.py:100-102`: `self.account` de Stock vs. `self.account_crypto`
de Crypto, valores distintos). Hoy "funciona" por coincidencia de hardcode: el escritor
(`Class_gestion.py:759`, `:1819`, `:1930`) y el lector (`Class_DashBot.py:93`) apuntan ambos a
`"Stock"` — no por diseño. El día que se instancie el agente para Crypto, `select_variablesplan(B0000001)`
devolvería `[]` sin error ni log: bloque vacío silencioso, la misma clase de bug que motivó pedir la
validación por capas.

### Hallazgo 3 — `variablesplan.ditem`/`observaciones` truncan a 50 caracteres

`update_variablesplan_item()` y `insert_variablesplan_item()` (`Mysql_Inversion.py:217-250`) truncan
`ditem[:50]` y `observaciones[:50]`. `salida_emergencia` se inserta sin `observaciones`
(`Class_gestion.py:1996`) → 50 chars totales por criterio. `_edit_riesgos()` limita a `MAX_FILAS = 10`
(`Class_gestion.py:968`). Techo real: ~10 líneas × 50 chars ≈ 250 tokens — el costo/latencia del prompt
(pregunta original a Opus) es ruido, la pregunta real es otra: **50 caracteres no alcanzan para un
criterio de corte de decisión**, solo para un título ("caída fuerte del dólar"). Pedirle a Claude que
lo trate como criterio (bloque 13) empuja al modelo a completar el significado que falta y citarlo
como fundamento. **Acción previa a tocar el prompt:** verificar el ancho real de la columna en MySQL;
si es `VARCHAR(50)` hay que migrar antes de escribir el nuevo texto, y **Capa 1 sí cambia** (contra lo
que decía la tabla original).

### Fase — Capa 2 (Datos): confirmado sin cambios, con matiz de ubicación

`Agente_ClaudeIA` corre cada 24h, no justifica pasar por `DataHub`. **Matiz que agrega la revisión:**
el agente ya hace un SKIP temprano sin gastar la llamada API cuando no hay portfolio/oportunidades
(`Class_DashBot.py:559-566`) — pero ese chequeo ocurre **después** de `_armar_contexto_ia()` (línea 558).
Si `select_variablesplan()` se llama dentro de `_armar_contexto_ia()`, se ejecuta también en corridas
que abortan. Ubicar la lectura de riesgos después del gate de SKIP, no dentro de `_armar_contexto_ia()`.

### Fase — Capa 3 (Señales): decisión confirmada, argumento corregido

Confirmado que riesgos/`salida_emergencia` no deben alimentar el Consenso Score, pero el argumento
correcto es de **granularidad**, no de "cualitativo vs. determinístico": el Consenso Score es por
símbolo, los riesgos son por cuenta/plan — aplicarlos al score desplazaría la escala igual para todos
los símbolos, sin discriminar nada.

**Corolario que el repaso original no vio:** `salida_emergencia` no es una señal, es un **gate de
portfolio**. Su lugar natural es junto a `gate_consenso_min` / `gate_inst_score_min` / `leverage_max`
(`Class_DashBot.py:871-873`) como precondición evaluada en código antes de gastar la llamada API — no
solo como prosa en el prompt. El gancho ya existe sin migración: `insert_variablesplan_item()` escribe
`valor=0, unidad=''` hardcodeados (`Mysql_Inversion.py:240`) y nadie los usa hoy — ahí va el umbral
evaluable. Meterlo solo como texto es la decisión difícil de revertir después: en Fase 3 (ejecución
automática) ese mismo texto sería lo único entre un criterio de pánico del usuario y una orden real, y
un prompt no es un gate. **Decidir esto ahora, no en Fase 3.**

### Fase — Capa 4 (Decisión): más trabajo del que sugería "sumar 2 bloques"

Cambios en `Class_DashBot.py`:
1. En `_armar_contexto_ia()` (o después del gate de SKIP, ver Capa 2): `ctx["riesgos"]` /
   `ctx["salida_emergencia"]` filtrados por `tipo` en Python.
2. `_riesgos_txt()` / `_salida_emergencia_txt()`.
3. Si `variablesplan` está vacía para la cuenta: **omitir el bloque, no mandar un texto default**
   ("sin riesgos declarados" es falso — informa que el usuario evaluó y no tiene riesgos, cuando
   simplemente nunca cargó nada). Esto obliga a armar las instrucciones del bloque 13 de forma
   condicional (si no hay riesgos, no referenciarlos) — y el prompt hoy es un f-string monolítico de
   ~25 líneas (`Class_DashBot.py:856-881`); hay que partirlo para poder condicionar bloques. Más
   trabajo del que sugería el plan original.
4. Bloque 13 actualizado para tratar riesgos/salida como criterio de corte — solo cuando el bloque 3
   efectivamente esté presente.

### Fase — Capa 5 (Trazabilidad): `gates_ok` no se "extiende", se estrena — y la traza propuesta es falsa

`insert_trace()` hoy pasa `gates_ok={}` **literal** (`Class_DashBot.py:575`) — no hay nada que
extender, se está estrenando (sigue siendo cierto que no requiere migración). Pero calcular
`riesgos_considerados`/`salida_emergencia_activa` **en Python** (a partir de lo que se envió al
prompt) registra "le mandé el texto", no "el modelo lo usó" — es trazabilidad de input disfrazada de
trazabilidad de decisión. En una auditoría futura (Capa 6) ese campo daría `true` en el 100% de los
casos sin explicar nada. **Arreglo:** agregar el campo al contrato JSON de salida que Claude debe
devolver (`Class_DashBot.py:878-880`, ej. `"riesgos_aplicados": ["..."]`) y persistir eso en
`gates_ok` — el que declara haber usado el criterio es el modelo, no el código que armó el prompt.

### Fase — Capa 6 (Meta-monitoreo): sin cambios, con advertencia

`ia_mejoras` sigue sin construir. Advertencia agregada: si se implementa la traza "falsa" de Capa 5
(calculada en Python), cuando Capa 6 exista va a auditar un historial contaminado — filas con
`riesgos_considerados: true` que no significan nada. Motivo adicional para resolver Capa 5 bien desde
el principio.

### Problema de medición (no identificado en el repaso original)

El prompt produce UNA decisión por día. Si el objetivo es que los riesgos "corten decisiones", con una
decisión diaria el efecto observable es casi nulo — semanas para ver un caso donde el criterio cambió
algo, indistinguible del ruido. Validar leyendo los `motivo` de `ia_trace` es confirmación por
narrativa: el modelo va a mencionar los riesgos porque se los pedimos, no porque lo hayan movido. Sin
resolver — queda como pregunta abierta antes de medir "si sirvió".

### Fase 2 "Voz" — hallazgo colateral, no de esta propuesta

`_propuesta_supervisado()` (`Class_DashBot.py:589`) manda Telegram con botones ✅ Ejecutar / ⏸ Diferir
y el callback `ia_ejecutar|{trace_id}` existe — pero no se verificó qué hace ese handler. Si "Ejecutar"
no ejecuta nada todavía, Fase 2 está completa como interfaz pero el botón le miente al usuario. Pendiente
de revisar, es un problema aparte de esta propuesta puntual.

### Orden de ejecución — corregido

**Pausa corta, no descarte.** El cambio de prompt en sí es sano; 3 cosas antes de escribir código:
1. Corregir el modelo mental del rollout — el agente es Stock-only, no hay "3 vehículos" que probar
   ni propagar. Sin esto, cualquier paso de "probar en Crypto primero" da un falso verde (lectura
   vacía silenciosa, ver Hallazgo 2).
2. Verificar el ancho real de `variablesplan.ditem` en MySQL y subir el truncado de 50 si aplica
   (`Mysql_Inversion.py:217`, `:234`) — si hay migración, Capa 1 cambia.
3. Definir el gate ejecutable de `salida_emergencia` sobre `valor`/`unidad` (aunque en Fase 1 solo se
   lea y no corte todavía) — no dejarlo solo como texto de prompt.

Con eso resuelto, el cambio de prompt + `gates_ok` (con el campo `riesgos_aplicados` declarado por el
modelo, no calculado en Python) es bajo riesgo. **No implementar Capa 4 + Capa 5 en el mismo commit
tal como estaba planeado** sin el arreglo de Capa 5 — de lo contrario `ia_trace` queda con una traza
que no es auditable desde el día uno.

**Confirmado sin cambios por la revisión:** no meter riesgos en el Consenso Score (Capa 3), y no
cachear en `DataHub` para un agente de 24h (Capa 2) — ambas correctas en la versión original.

**Estado:** plan corregido, no implementado. Ver prompt completo y respuesta íntegra de la revisión en
[[prompt-revision-opus-riesgos-salida-emergencia]].

---

## Estado de implementación

| Componente | Estado | Archivo |
|---|---|---|
| DataHub — portfolio, riesgo, deuda | ✅ Existe | Class_customer.py |
| Consenso Score (7 votos) | ✅ Existe | Class_Screener.py |
| inst_score v2 | ✅ Existe | pipeline 13F |
| Sentiment Score | 🧪 En prueba | Agente_Sentimiento |
| Telegram propuesta + botones | ✅ Existe (parcial) | Class_DashBot.py |
| IB place_order | ✅ Existe | IBroks_Client |
| Binance create_order | ✅ Existe | Class_vehiculo.py |
| Claude API key configurada | ✅ Existe | sesion ClaudeAPIP / ClaudeAPIC |
| Agente_LtvControl (crypto) | ✅ Existe | Class_AgentManager.py |
| Preservation (stops automáticos) | ✅ Existe | Class_DashBot.py |
| `agente_ia` en llave_privada | ✅ Configurado | sesion vehiculo=Stock |
| `Agente_ClaudeIA` @24h | ✅ Implementado | Class_DashBot.py |
| `_armar_contexto_ia()` (gain_usd, monto_sugerido) | ✅ Implementado | Class_DashBot.py |
| `_claude_ia_eval()` (prompt diferenciado BUY/GAINS) | ✅ Implementado | Class_DashBot.py |
| `ia_trace` tabla BD | ✅ Creada | MySQL bdinv |
| `IaTraceScreen` (insert/select/trace) | ✅ Implementado | Mysql_IaTrace.py |
| Panel IA Trace (auto-refresh + timer) | ✅ Implementado | Class_SystemStatus.py |
| Chat Asistente con memoria persistente | ✅ Implementado | Class_DashBot.py → Chatbot |
| Script forzar ejecución manual | ✅ Creado | AppTest/run_agente_claudeia.py |
| `ia_mejoras` tabla BD | 🗑️ Borrada el 2026-12-08, vacía y sin uso: `insert_mejora()` y `select_mejoras()` se borraron el mismo día porque nadie los llamaba. Capa 6 crea la tabla y los métodos cuando se construya (estructura en § Tablas BD) | MySQL bdinv |
| Sub-tab "Mejoras" en IA Trace | ❌ Pendiente Fase 3 | Class_SystemStatus.py |
| Telegram propuesta BUY/SELL del agente | ❌ Pendiente Fase 2 | Class_DashBot.py |
| Ejecución automática de órdenes | ❌ Pendiente Fase 3 | Class_DashBot.py |

---

## Configuración por Vehículo (sesion.parameters JSON)

> Corrección 2026-08-19: la columna real es `sesion.parameters` (no `llave_privada`, nombre
> desactualizado en versiones previas de este doc). `BDsystem.get_sesion_by_vehiculo()` /
> `update_sesion_parameters()` (Modulos_Mysql.py) son el único punto de lectura/escritura.

### Stock
```json
{
  "preservation": {
    "atr_mult": 2.0,
    "roi_minimo": 0.1,
    "correccion_pct": 0.08
  },
  "gains_capture": {
    "min_roi": 0.20,
    "min_ganancia": 100.0
  },
  "agente_ia": {
    "activo": false,
    "modo": "autorizado",
    "monto_por_trade": 170,
    "deuda_max_pct": 35,
    "leverage_max": 1.8,
    "risk_real_max": 2.0,
    "gate_consenso_min": 4,
    "gate_inst_score_min": 0.5,
    "plan": {
      "meta_capital": "20.0M USD",
      "meta_año": "2035",
      "ingreso_pasivo_pct": "≥4%",
      "perdida_max_pct": "20%",
      "mision": "En crisis → Hold o sumar posiciones, nunca vender por pánico."
    }
  }
}
```

`agente_ia.plan` (Misión IA) y las 3 `Restricciones de cartera` (`leverage_max`, `deuda_max_pct`,
`risk_real_max`) se editan desde
**Gestión → Editar Plan** (`Class_gestion.py::edit_plan()`) — es el único punto de escritura de
este blob desde la UI. `_load_ia_plan()` es el único punto de lectura para poblar ese formulario.

**Retiradas el 2026-12-07: `concentracion_sector_max` (30) y `concentracion_region_max` (40).** Se
editaban y se replicaban, pero ningún camino de compra las leía. La concentración por tipo de activo,
por sector y por región ya la mide el motor como equiponderación dinámica: el objetivo es 1/n de lo que
la cartera tiene (hoy 5 tipos, 20%) y se recalcula solo si cambia n. El agente IA lo recibe como gap en
el contexto de rebalanceo. Un techo fijo escrito a mano habría sido una segunda copia que se desfasa, y
como freno duro al 20% habría parado toda compra de acciones (Stock pesa ~60%).

**Un único plan por cuenta (2026-08-19):** `plan` y `restricciones` son compartidos por los 3
vehículos de trading — no tiene sentido que Stock y Crypto persigan metas distintas. Al guardar,
`edit_plan()` escribe en Stock (fuente canónica leída por `_load_ia_plan()`) y
`_sync_plan_restricciones()` replica `agente_ia.plan` + las 3 restricciones a Crypto y BotCrypto,
dejando intacto el resto de cada `agente_ia` (`activo`, `modo`, `monto_por_trade`, `gate_*`, que sí
son propios de cada vehículo — ritmo y gates de entrada pueden diferir aunque la meta sea la misma).

**Activar agente:**
```sql
UPDATE sesion
SET parameters = JSON_SET(parameters, '$.agente_ia.activo', true)
WHERE vehiculo = 'Stock';
```

---

## Plan de Inversión — tablas `plan` y `variablesplan`

Persistencia relacional (MySQL, fuera del blob JSON de `sesion.parameters`) para el resto del
panel Gestión → Plan. Editable desde `Class_gestion.py`: `edit_plan()` (objetivo/visión) y
`_edit_riesgos()` (riesgos y variables cualitativas).

### `plan`
Una fila por `idcuenta` × `vision`. `vision` toma valores como `deseada` (capital objetivo,
estilo de vida, contribución) y las demás visiones narrativas mostradas en "Objetivo del Plan"
(columna `proyecto`, texto libre con soporte de placeholder `{ingreso_pasivo}` resuelto en runtime
por `_resolver_objetivo_texto()` contra `agente_ia.plan.ingreso_pasivo_pct`).

| Acceso | Método (Mysql_Inversion.py) |
|---|---|
| Leer | `select_plan(idcuenta)` |
| Actualizar texto narrativo | `update_plan_proyecto(id, proyecto)` |
| Actualizar visión "deseada" (capital/estilo de vida/contribución) | `update_plan_inversion(idcuenta, vision, values)` — dispara recálculo de `trazaplan` (tasa adaptativa, ver [[sesion-2026-08-15-trazaplan-horizonte-fix]] en memoria) |

### `variablesplan`
Filas cualitativas por `idcuenta` × `tipo`, editadas en el panel "Riesgos" (`_edit_riesgos()`):

| `tipo` | Sección UI | Campos usados |
|---|---|---|
| `riesgos` | Riesgos / Solución Potencial | `ditem` (riesgo), `observaciones` (mitigación) |
| `esfuerzo` | Tiempo / Energía | `ditem` |
| `economico` | Económicos (costo del plan: recorte de gastos, % ingresos invertido) | `ditem` |
| `personal` | Personales (qué se sacrifica: viajes, salidas) | `ditem` |
| `salida_emergencia` | Criterios de salida de emergencia | `ditem` (usado en `edit_plan()`, no en `_edit_riesgos()`) |

| Acceso | Método |
|---|---|
| Leer todo el vehículo | `select_variablesplan(idcuenta)` |
| Insertar item | `insert_variablesplan_item(idcuenta, tipo, ditem, observaciones)` |
| Editar item | `update_variablesplan_item(id, ditem, observaciones)` |
| Borrar item | `delete_variablesplan_item(id)` |

**Hoy son puramente informativas** — ningún agente las lee. Ver idea de integración con modo
autónomo más abajo.

---

## Observación en vivo — DataHub como nodo de integración (2026-08-19)

Screenshot del panel `DataHub - Símbolos` (System → DataHub) mostrando un símbolo (BNBUSDT) con
`activos`, `datos_tecnicos`, `costobase`, `_vehiculo`, `account` cargados en vivo — el usuario
señaló que este es el punto donde confluyen las pestañas `BuySell`, `Rebalanceo`, `Sell IA`,
`Buy IA`, `Symbol Events` y `Alertas`: todas leen del mismo `DataHub.info[symbol]`.

**Aclaración (2026-08-20):** verificado en código que "Sell IA"/"Buy IA" en la UI son
`ModeloOportunidadesSell`/`ModeloOportunidadesBuy` (`Class_IA_modelos.py`, RandomForest) — un
pipeline de ML clásico, distinto del `Agente_ClaudeIA` de Capa 4. Ambos modelos ML están bien
diferenciados entre sí; la ambigüedad real es de nombre de pestaña vs. sistema: no deben confundirse
con `Agente_ClaudeIA` al hablar de autonomía. Ver [[debate-2026-08-19-integracion-tabs-datahub]].

Primera vez que se confirma en vivo (no solo en el diagrama de capas de este doc) que el dato fluye
Capa 2 (Datos) → Capa 3 (Señales) → Capa 4 (Decisión BUY/SELL IA) → Capa 5 (Symbol Events/Alertas
como trazabilidad) sobre el mismo objeto, para el mismo símbolo, en tiempo real.

**Abre pregunta para próxima sesión** (usuario: "lanzando ideas para discusión") — ver
[[debate-2026-08-19-integracion-tabs-datahub]] en `30-Gestion/debates/`: si Symbol
Events/Alertas es el lugar natural para enganchar el gate de `salida_emergencia` (idea de la
sección siguiente) y qué tan lejos está hoy `Agente_ClaudeIA` de ejecución automática (Fase 3) vs.
solo mostrar candidatos para revisión humana.

**Primer caso concreto ya resuelto (2026-08-19, mismo día):** al revisar el panel superior de KPIs
(`Total dGyP`, `Leverage (D/K %)`, `Deuda Total`, `UnP&L vs Capital`, `Beta Portafolio`,
`Dividendos YTD` en `DashMain.py`), el usuario notó que esos topes de barra podían estar en duro
sin relación con el plan. Confirmado: `Total dGyP`/`Total Inversión` ya leían su tope de
`trazaplan` (correcto), pero `Leverage (D/K %)` (tope `30.0` fijo) y `Deuda Total` (tope =
`total_debitmax` del broker, no la restricción del usuario) ignoraban `agente_ia.deuda_max_pct` ya
definido en Restricciones de cartera. Se conectaron ambas barras a `deuda_max_pct` vía
`DashMain._get_deuda_max_pct()` (lee `sesion.parameters` de Stock, default 35).
`leverage_max` (múltiplo, ej. "1.8x", logueado en `Class_DashBot.py`) y `risk_real_max` (sin
consumidor en todo el código hoy) quedaron sin conectar — unidades ambiguas/incompatibles con las
barras existentes, no se fuerza una conversión sin confirmar el significado real. `UnP&L vs
Capital` se dejó en su ±20% fijo actual por la misma razón.

**Conectados el 2026-12-07:** `leverage_max` y `risk_real_max` sí tenían consumidor, pero en duro: el
simulador de apalancamiento del tab Análisis (`AnalisisStock`, `Class_Analisis.py`) usaba 1.8 en
`_LEVERAGE_PARAMS` y 2.0 como límite del riesgo real y en el leverage dinámico `2 / β`. Son las mismas
unidades que el plan (múltiplo de NetLiq y Lev × β), así que no hubo conversión. Hoy los lee
`_limites_apalancamiento()` de la sesión Stock, y 1.8 / 2.0 quedan solo como default si el plan no los
tiene. El naranja del riesgo real arranca al 75% del límite (1.5 con el 2.0 actual). Las barras del panel KPI
siguen con `deuda_max_pct`; ninguno de los dos bloquea compras: el simulador los muestra como semáforo y el
agente IA recibe `leverage_max` como texto en el contexto.

---

## Idea — uso de `variablesplan` en modo autónomo (sin fecha, sesión 2026-08-19)

Hoy `riesgos` / `esfuerzo` / `economico` / `personal` / `salida_emergencia` son texto libre que el
usuario llena para sí mismo — ningún agente los consulta. Encajan naturalmente en **Fase 4 —
"Autonomía supervisada"** (arriba) como la capa de **límites declarados por el usuario** que el
agente debe respetar antes de operar sin supervisión:

- **`salida_emergencia`** es el candidato más directo: son criterios explícitos ("qué me haría
  vender todo") que hoy solo existen como texto para humanos. Podrían mapearse a un chequeo del
  agente antes de cada ciclo — si alguna condición matchea (ej. vía un segundo prompt a Claude que
  evalúe "¿aplica alguno de estos criterios al estado actual del portfolio/mercado?"), fuerza
  `HOLD`/`ALERTA` y bloquea nuevas compras hasta revisión humana. Es el mismo espíritu que el gate
  BEAR de BotCrypto o el invariante de Preservation ("stop final ≥ stop calculado") — una regla
  dura que ni el agente puede saltarse.
- **`riesgos` + `observaciones` (Solución Potencial)** podrían alimentar el contexto del prompt
  diario de `Agente_ClaudeIA` como recordatorio de qué escenarios ya fueron pensados y cuál es la
  respuesta planeada — reduce que el agente improvise una reacción distinta a la que el usuario ya
  decidió en frío.
- **`economico`/`personal`** son más restricciones de *capital disponible* que de *decisión de
  mercado* — encajan mejor como input al "Budget diario de capital" de Fase 3 que como gate de
  decisión (ej. "reducir 50% gastos mensuales" ⇒ ajusta `monto_por_trade` o el ritmo de aportes,
  no la elección de símbolo).
- **`esfuerzo`** (tiempo/energía dedicado) es la variable que más directamente justifica la
  automatización en sí — no es un gate, es el motivo del proyecto: cuanto más automatizado el
  seguimiento, menos horas/semana reclama.

No es una tarea para implementar ahora — es la pieza que le falta a Fase 4 para que "Autonomía
supervisada" tenga límites declarados por el usuario y no solo gates técnicos (leverage, inst_score).
Retomar cuando se aborde Fase 3/4 del roadmap de este documento.

---

## Tablas BD

### `ia_trace`
```sql
CREATE TABLE ia_trace (
    id          INT AUTO_INCREMENT PRIMARY KEY,
    timestamp   DATETIME         DEFAULT CURRENT_TIMESTAMP,
    vehiculo    VARCHAR(20)      NOT NULL,
    simbolo     VARCHAR(20),
    decision    ENUM('BUY','SELL','HOLD','ALERTA') NOT NULL,
    monto       DECIMAL(12,2)    DEFAULT 0,
    motivo      TEXT,
    gates_ok    JSON,
    estado      ENUM('PENDIENTE','APROBADO','IGNORADO','EJECUTADO','FALLIDO') DEFAULT 'PENDIENTE',
    telegram_id VARCHAR(50)
);
```

### `ia_mejoras`

No existe en la BD: se borró el 2026-12-08 con 0 filas. Es la estructura que tenía, para cuando Capa 6 la
cree; ya no está en `AppTest/run_create_ia_tables.py` ni en `.sql`.

```sql
CREATE TABLE ia_mejoras (
    id          INT AUTO_INCREMENT PRIMARY KEY,
    timestamp   DATETIME         DEFAULT CURRENT_TIMESTAMP,
    categoria   ENUM('agente','datos','proceso','decision','ui') NOT NULL,
    titulo      VARCHAR(200)     NOT NULL,
    descripcion TEXT,
    impacto     ENUM('alto','medio','bajo') DEFAULT 'medio',
    estado      ENUM('pendiente','en_revision','adoptado','descartado') DEFAULT 'pendiente',
    origen      VARCHAR(100)
);
```

---

## Fases de Implementación

```
FASE 1 — "Ojos"  ✅ COMPLETA (2026-06-15)
  ├── Agente_ClaudeIA @24h — observa y registra
  ├── Contexto: portfolio (gain_usd, [GAINS?]) + candidatos (monto_sugerido)
  ├── Panel IA Trace — auto-refresh 60s + timer próximo ciclo
  ├── Chat Asistente — memoria persistente entre sesiones
  └── Script: AppTest/run_agente_claudeia.py — forzar primera ejecución

FASE 2 — "Voz"  ❌ pendiente
  ├── Telegram: propuesta BUY/SELL con botones ✅/❌
  ├── handle_callback: APROBADO → insert order_trader + ia_trace=APROBADO
  └── handle_callback: IGNORADO → ia_trace=IGNORADO

FASE 3 — "Manos"  ❌ pendiente
  ├── Gate extra: consenso=UNANIME + inst_score > 0.7
  ├── modo=automatico → ejecuta directo + notifica
  ├── Budget diario de capital
  └── Sub-tab "Mejoras IA" en panel

FASE 4 — "Autonomía supervisada"  ❌ sin fecha
  ├── Horario operativo L-V 10:00-15:00
  ├── Reporte diario Telegram al cierre
  └── Re-entry Scanner integrado (Backlog #56)
```

---

## Plan de trabajo — Fase 2 (próxima)

| Paso | Qué hacer | Archivo | Riesgo |
|---|---|---|---|
| 1 | `_enviar_propuesta_telegram()` — mensaje con monto + motivo + botones | Class_DashBot.py | Medio |
| 2 | `handle_callback("ia_aprobar_XXX")` — busca en ia_trace, llama place_order | Class_DashBot.py | Alto |
| 3 | `handle_callback("ia_ignorar_XXX")` — marca IGNORADO en ia_trace | Class_DashBot.py | Bajo |
| 4 | Actualiza ia_trace estado → APROBADO / EJECUTADO / FALLIDO | Class_DashBot.py | Bajo |
| 5 | Panel IA Trace muestra estado actualizado tras aprobación | Class_SystemStatus.py | Bajo |

**Prerequisito Fase 2:** validar 5-10 días de decisiones en ia_trace.
¿Las decisiones de Claude tienen sentido con la misión?
