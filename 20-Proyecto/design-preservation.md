# Preservation Dinámico con Claude — Diseño

**Estado:** Diseño inicial — pendiente implementar  
**Fecha:** 2026-06-02  
**Prioridad:** Alta

**Ver también:**
- [[design-gains-capture.md]] — agente complementario (especulativo, captura upside)
- [[analysis-agent-history-table.md]] — tabla unificada para aprender de ambos agentes
- [[design-autonomo]] — con qué mandato vende este módulo dentro del modo autónomo

**Activos objetivo:** `categoriaActivo` IN ('I', 'S') en tabla `market`  
- `I` = **Infravalorado** — precio bajo vs dividendo/earnings (defensivo, compra activa)
- `S` = **Sobrevalorado** — precio alto vs fundamentals (ya en cartera, proteger ganancia)
- Complemento: `Agente_GainsCapture` opera sobre `N` (sin dividendos = volátiles especulativos)

---

## Problema actual

El agente `Agente_ManagerPreservation` usa reglas fijas:
- `roi_minimo = 10%` — umbral de activación
- `correccion_pct = 8%` — stop fijo bajo max_price
- `atr_mult = 2.0` — componente ATR

**Limitación:** No distingue contexto. CRNT con ROI 7%, señal VENDER y RSI bajando
es tratado igual que CRNT con ROI 7% en tendencia alcista → ambos son SKIP.
Un analista humano vería la primera combinación y activaría protección.

---

## Solución propuesta

Integrar Claude Haiku en `_preservation_run_vehiculo()` para razonar sobre cada
posición antes de decidir. Las reglas fijas siguen siendo el **piso y fallback**.

```
Reglas fijas (siempre corren)
  └── calculan stop_calculado base
Claude Haiku (corre sobre umbral ampliado 7%)
  └── decide activar/ajustar según contexto técnico/fundamental
  └── si falla → reglas fijas toman el control
```

---

## Datos a pasar a Claude por posición

### Del agente (ya disponibles)
| Campo | Fuente |
|---|---|
| symbol, qty, roi | `inversion` / IB |
| last, max_price, stop_actual | DataHub / preservation_state.json |
| atr | yfinance ATR(14) |
| base_limit | unrealizedpnl × proteccion_base |

### Desde `market` table (MarketScreen)
| Campo | Descripción |
|---|---|
| consenso_tag | UNANIME/CONSENSO/TENDENCIA/NEUTRO/ALERTA/SALIDA |
| consenso_suma | Suma de votos (+4 a -6) |
| inst_score | Score institucional v2 |
| inst_ownership_pct | % float en manos institucionales |
| fh_buy_ratio | % fondos 13F comprando |
| rotacion | Momentum institucional |
| analyst_rec | buy/hold/sell |
| analyst_mean | Score promedio analistas |

### Desde `market_sentiment` / `market_sentiment_analysis`
| Campo | Descripción |
|---|---|
| sentiment_score | +1/0/-1 puntual |
| patron | acumulacion/distribucion/neutro/inflexion |

### Desde `booktrading.indicadores` (ya grabado en cada transacción)
| Campo | Descripción |
|---|---|
| rsi_d | RSI diario |
| macd_d | MACD diario (estado) |
| EMA200 posición | sobre/bajo EMA200 |
| rango_52w_pct | posición dentro del rango anual |

---

## Rol de Claude — Opción B (acordada)

**Claude NO decide si activar** — eso lo hacen las reglas fijas (roi >= 10%, siempre).  
**Claude SOLO afina el stop** sobre posiciones que ya pasaron el umbral.

```
Reglas fijas (roi >= 10%)  →  activan preservation, calculan stop base
Claude Haiku               →  ajusta nivel del stop + agrega razon + urgencia
Si Claude falla (timeout)  →  stop base de reglas fijas se coloca igual
```

**Sin gray zone:** ninguna posición queda desprotegida por falla de Claude.

---

## Prompt a Claude (por posición)

```
Eres un agente de preservación de ganancias para un portfolio de inversión.
Las reglas fijas ya activaron la protección de esta posición (ROI >= 10%).
Tu tarea es ajustar el nivel del STOP para maximizar la protección según el contexto.

Posición: {symbol}
- ROI actual: {roi:.1%} | Precio: ${last:.2f} | Max histórico: ${max_price:.2f}
- Stop base (reglas): ${stop_calculado:.2f} | Stop anterior: ${stop_actual:.2f}
- ATR(14): ${atr:.2f}

Contexto fundamental:
- Consenso: {consenso_tag} ({consenso_suma:+d} votos)
- Inst Score: {inst_score} | 13F Buy ratio: {fh_buy_ratio:.1%}
- Analistas: {analyst_rec} (mean={analyst_mean:.1f})
- Sentimiento: {patron} (score={sentiment_score:+d})

Técnico diario:
- RSI: {rsi_d} | MACD: {macd_estado}
- EMA200: precio {ema200_rel}
- Rango 52W: {rango_52w_pct:.0%}

Podés subir el stop (más protección) o mantener el base.
NUNCA sugerir un stop inferior al base calculado por reglas.
Respondé SOLO con JSON válido:
{"stop_sugerido": float, "razon": "str max 120 chars", "urgencia": "alta"|"media"|"baja"}
```

---

## Lógica de activación — Opción B

```python
# Umbral único: reglas fijas siempre mandan
UMBRAL_REGLAS = 0.10   # 10% — sin cambio respecto al agente actual

if roi >= UMBRAL_REGLAS:
    # 1. Reglas fijas calculan el stop base (siempre)
    stop_calculado = max_price - max(correccion_pct * max_price, atr_mult * atr)
    
    # 2. Claude afina el nivel (opcional — si falla, stop base se usa igual)
    context = _build_preservation_context(symbol, ...)
    claude = _claude_preservation_eval(context)  # timeout 15s
    
    stop_claude = claude.get("stop_sugerido") if claude else None
    stop_final = max(stop_anterior, stop_calculado, stop_claude or 0)
    
    # 3. Colocar STOP siempre — Claude no puede bloquearlo
    # → colocar orden STOP con stop_final
```

**Invariante clave:** `stop_final >= stop_calculado` siempre.
Claude solo puede subir el stop, nunca bajarlo ni cancelarlo.

> **Anotado 2026-09-10:** en el código el invariante no vale cuando el techo `last − stop_max_atr_mult × ATR`
> queda debajo de `stop_calculado`: el clamp va después y manda. Es a propósito — si el precio ya cruzó la
> base, sin el techo el STOP quedaría encima del mercado. Ver § "El techo del stop deja de estar en 1 ATR".

---

## Persistencia de decisiones — `order_trader`

**Preservation registra STOP orders en order_trader** con dos niveles de información:

### 1. `json_detalle` — Contexto técnico/decisión (ya existe)

```json
{
  "tipo": "preservation_stop",
  "decision": {
    "roi": 0.07,
    "max_price": 3.01,
    "atr": 0.15,
    "stop_calculado_reglas": 2.73,
    "consenso_tag": "NEUTRO",
    "consenso_suma": 0,
    "inst_score": 45,
    "fh_buy_ratio": 0.32,
    "sentiment_patron": "distribucion",
    "rsi_d": 42,
    "macd_estado": "bajista",
    "ema200_rel": "bajo",
    "base_limit": 89.26
  },
  "claude": {
    "activar": true,
    "stop_sugerido": 2.78,
    "razon": "RSI bajando desde zona sobrecomprada...",
    "urgencia": "media"
  },
  "resultado": {
    "stop_final": 2.78,
    "qty_protegida": 25,
    "ganancia_protegida_usd": 89.26
  }
}
```

### 2. `json_audit_log` — Histórico de eventos ([[analysis-agent-history-table.md]])

```json
{
  "events": [
    {
      "ts": "2026-08-03T09:27:25.963",
      "tag": "CLAUDE",
      "msg": "stop_sugerido=43.86 urgencia=media",
      "data": {
        "stop_sugerido": 43.86,
        "urgencia": "media",
        "roi": 0.122,
        "rsi_d": 67,
        "macd_estado": "alcista"
      }
    },
    {
      "ts": "2026-08-03T09:27:25.389",
      "tag": "ATR-CAP",
      "msg": "stop 44.42 recortado a 42.86",
      "data": {
        "stop_before": 44.42,
        "stop_after": 42.86,
        "atr": 0.98
      }
    },
    {
      "ts": "2026-08-03T09:27:25.400",
      "tag": "ENVIADA",
      "msg": "STP LMT 4 acc @ 42.86",
      "data": {
        "order_id": 886042637,
        "stop_final": 42.86,
        "qty": 4
      }
    },
    {
      "ts": "2026-08-03T21:27:22.930",
      "tag": "CLAUDE",
      "msg": "RSI 67 indica sobrecalentamiento. Subir stop",
      "data": {
        "stop_sugerido": 43.26,
        "urgencia": "media"
      }
    },
    {
      "ts": "2026-08-03T21:27:31.301",
      "tag": "MODIFICADA",
      "msg": "Orden cancelada + nueva STP LMT @ 43.26",
      "data": {
        "order_id_old": 886042637,
        "order_id_new": 886042638,
        "stop_before": 42.86,
        "stop_new": 43.26
      }
    },
    {
      "ts": "2026-08-04T10:15:00.000",
      "tag": "FILLED",
      "msg": "STOP completado @ 43.20",
      "data": {
        "precio_fill": 43.20,
        "ganancia_realizada_restante": 22.96
      }
    }
  ]
}
```

### 3. El puente a la orden — `symbol_decision_history.order_trader_id` (2026-12-22)

Los tags de acción real escriben el `id` de la fila de `order_trader` que la decisión produjo:
`ENVIADA`/`MODIFICADA` y `EXIT` lo resuelven con
`RepositorioOportunidades.get_order_trader_id(account, order_id)`. Es lo que permite medir qué orden
salió de qué recomendación — hasta ese día la columna estaba NULL en las 89 filas de la tabla
(BACKLOG #85).

**Por qué alcanza con el `order_id` que el agente ya tiene:** `place_OrderStock` escribe la fila con
`clientOrderId = ClientOrderid` (el que confirma el broker) y `preservation_extract_order_id` devuelve
ese mismo valor desde la respuesta, así que el `order_id` del agente es la clave contra la que
`get_order_trader_id` busca (`MIN(id) WHERE clientOrderId = %s AND account = %s`). Es la misma clave
que ya usan `append_order_audit_log` y `update_order_trader_by_client_id`.

**`CLAUDE` queda NULL a propósito.** Se escribe antes de enviar, y la orden puede no existir nunca:
entre la consulta y el envío están el gate de `ganancia_protegida < gainInversion` y el de
`qty_comprometida_sell`. Ligarla al `order_id_prev` diría que la recomendación produjo una orden
anterior a ella. La cadena se sigue por símbolo: el `ENVIADA` de la misma corrida lleva el id.

**El camino `SIN_CONFIRMAR` tampoco se puentea.** Esa fila se inserta justamente sin `clientOrderId`
—es el dato que falta— y `insert_order_trader` no devuelve el id insertado; además ese camino no
escribe en `symbol_decision_history`, solo loguea ERROR. Lo resuelve `Agente_SyncOrders` cuando el
broker confirma.

**El `FILLED` lo escribe el sincronizador, no el agente, y vale para los dos módulos.**
`sync_orders_from_ib` y `sync_orders_from_binance` (`Mysql_OrderTrader.py`) registran el `FILLED` de
las órdenes con `intent` PRESERV o GAINS y toman el id de la fila que ya tenían a mano, sin consulta
extra: en IB, del mismo `SELECT` por `clientOrderId`, al que se le agregó `id` y un `ORDER BY id`
para que elija la misma fila que `get_order_trader_id`; en Binance, de la fila que ya trae
`select_pending_orders` con `SELECT *`. Es el eslabón que dice si la orden llegó a ejecutarse. Una
orden manual (sin `intent`) no se registra: la tabla es auditoría de agentes.

**Sin backfill:** al 2026-12-22 las 89 filas de la tabla son todas `tag='CLAUDE'` y la última orden
`PRESERV` es del 2026-07-31, así que la columna empieza a poblarse con la próxima orden.

### Granularidad de la trama por vehículo (fix 2026-08-23)

`preservation_build_trama` armaba la rama Crypto con `float(round(stop_price, 2))` en `price` y
`stopPrice`. En cualquier par con `tickSize` < 0.01 (VET, DOGE, ADA) eso manda a Binance un precio
distorsionado o directamente inválido: 0.0234 → 0.02. Ahora usa `DataHub.quantiza_precio()` y
`DataHub.quantiza_qty()`, que truncan a `tickSize`/`stepSize` leyendo
`DataHub.info[symbol]["lotSize"]`. `preservation_calc_qty()` llama al mismo `quantiza_qty` en vez
de repetir la fórmula inline. La rama Stock de ese método no cambió.

### Campos guardados en order_trader (Preservation)

| Campo | Valor | Propósito |
|-------|-------|----------|
| `account` | `<cuenta_ib>` | Cuenta destino |
| `vehiculo` | "Stock" o "Crypto" | Tipo vehículo |
| `symbol` | "BP" | Símbolo |
| `conid` | 5171 | Contract ID |
| `clientOrderId` | "886042637" | Order ID IB |
| `orderType` | "STP LMT" | Stop Limit |
| `side` | "SELL" | Siempre SELL (protección) |
| `price` | 42.83 | Límite ejecución (stop × 0.99) |
| `auxPrice` | 42.86 | Precio STOP actual |
| `quantity` | 4.0 | Cantidad protegida |
| `tif` | "GTC" | Good Till Cancelled |
| `intent` | "PRESERV" | Identificador agente |
| `status` | "ENVIADA" → "FILLED" | Ciclo vida |
| `stampPlace` | NOW() | Cuándo se colocó |
| `stampSubmit` | NOW() | Cuándo se confirmó |
| `json_detalle` | {decisión completa} | Contexto técnico + Claude |
| `json_audit_log` | {eventos} | Histórico CLAUDE → ENVIADA → MODIFICADA → FILLED |

### Ciclo de vida de la orden en `order_trader`

| Estado | Significado | Aprendizaje |
|---|---|---|
| NEW | STOP activo, posición protegida | — |
| FILLED | Stop tocado → ganancia limitada | Decisión correcta si alternativa era peor |
| CANCELLED (ajuste) | Precio subió → nueva orden con stop más alto | Stop conservador inicial |
| CANCELLED (cierre) | Posición cerrada por otra vía | Preservación exitosa o innecesaria |

### Valor futuro del dataset
- **Audit trail**: por qué se colocó cada stop
- **Training data**: cruzar decisión Claude + contexto vs outcome (FILLED/CANCELLED)
- **Análisis efectividad**: qué combinación roi+consenso+RSI tuvo mejor resultado
- **Calibración umbrales**: ajustar UMBRAL_CLAUDE según histórico de aciertos

---

## Configuración técnica

| Parámetro | Valor | Motivo |
|---|---|---|
| Modelo | `claude-haiku-4-5-20251001` | Costo mínimo ~$0.001/posición |
| Key BD | `ClaudeAPIP` (nueva) o `ClaudeAPIC` | Separar costos por módulo |
| Timeout | 15s | Si no responde → reglas fijas |
| Log | `preservation_diag.log` | Incluir razon Claude en cada línea |
| Frecuencia | Por posición, cada revisión (2x día) | Solo si roi >= UMBRAL_CLAUDE |

---

## Casos de uso identificados

| Caso real | Regla fija | Con Claude |
|---|---|---|
| CRNT ROI 7%, VENDER, RSI 42 bajando | SKIP | ✅ Activar stop ajustado |
| CVS ROI 22%, CONSENSO (+4) | ✅ Activa | Confirma, stop estándar |
| PLUG ROI 70%, NEUTRO | ✅ Activa | Mantiene o sube stop |
| Stock ROI 12%, distribución institucional | ✅ Activa stop std | Stop más ajustado, urgencia alta |
| Stock ROI 8%, acumulación, RSI subiendo | SKIP | ❌ No activar — tendencia alcista |

---

---

## Nota — Escalonamiento separado en agente propio

El escalonamiento de salida **no forma parte de este agente**.  
Su espíritu es especulativo (capturar máximo upside antes de caída), opuesto al espíritu
defensivo de Preservation. Se implementa como **`Agente_GainsCapture`** independiente.

Ver diseño completo en: `Doc/gains_capture_design.md`

---

## Distinción de responsabilidades

| | `Agente_ManagerPreservation` | `Agente_GainsCapture` |
|---|---|---|
| Espíritu | **Defensivo** — proteger lo ganado | **Especulativo** — capturar upside |
| Activos | `I` (dividendo, estables) | `N` (volátil, crecimiento) |
| Acción | Coloca STOP trailing | Vende parcialmente en niveles ROI |
| Trigger | ROI >= 10%, cualquier activo estable | ROI >= 50%, solo activos volátiles |
| Claude decide | Dónde poner el stop | Si hay más recorrido o vender ahora |
| Nivel jerárquico | N3 — Decisiones | N3 — Decisiones |

---

## Plan de implementación

### Fase 1 — Preservation Claude (trailing stop dinámico) — IMPLEMENTADO

#### Paso 1 — BD ✅
```sql
ALTER TABLE order_trader ADD COLUMN json_detalle TEXT NULL AFTER hash_id_oportunidad;
```

#### Paso 2 — `Modulos_Mysql.py` ✅
- `select_preservation_context(symbol, account)` — market + sentiment, sin oportunidadesbuysell

#### Paso 3 — `Class_AgentManager.py` ✅ *(reubicado desde `Class_DashBot.py`)*
- `_build_preservation_context()` — indicadores técnicos desde DataHub tiempo real
- `_claude_preservation_eval()` — llama Haiku, retorna stop_sugerido/razon/urgencia
- `_preservation_get_config()` — carga config una vez por vehículo + gate de intervalo (ver sección Debugging abajo)
- `_preservation_run_vehiculo()` — integra Claude con fallback a reglas

#### Paso 4 — `DashMain.py` ✅
- Columna 🤖 en Lista de Ordenes + popup doble-click con análisis Claude

#### Paso 5 — AppTest ✅
- `AppTest/run_preservation_eval.py` — evaluación standalone con _enrich_tecnicos

---

### Fase 2 — Agente_GainsCapture — PENDIENTE

Ver diseño completo en `Doc/gains_capture_design.md`.  
Este agente es independiente: espíritu especulativo, activos `N`, implementación separada.

---

## Debugging — dos gates de intervalo independientes (2026-08-17)

Investigando un supuesto "hang" de `Agente_ManagerPreservation` (BACKLOG #59) se confirmó
que el agente **nunca estuvo trabado** (thread vivo, verificado con `py-spy dump`). Había
dos problemas distintos, mezclados, que generaban la confusión:

### 1. Bug real — logger huérfano sin FileHandler (ya corregido)

`self._preservation_logger` apuntaba a `logging.getLogger("Agente.Preservation")`, un
nombre **nunca registrado** en `Class_debugging.py` (a diferencia de `Agente.Stock`,
`Agente.Crypto`, etc.), por lo tanto sin `RotatingFileHandler` — sus mensajes se perdían
silenciosamente. Afectaba 13 puntos del código: `"N posiciones cargadas"`, evaluación por
posición, colocación/ajuste de STOP y errores. Solo se veían `"config cargada"` y
`"REVISIÓN"` porque esas dos líneas usan `self._log_stock` (registrado, con handler).

**Fix:** [Class_AgentManager.py:54](../../../MyPython/AppOO/Class_AgentManager.py#L54) —
`self._preservation_logger = self._log_stock` (reutiliza el logger ya wireado en vez de
registrar uno nuevo).

#### Revertido el 2026-08-24 — el logger compartido volvió a silenciar todo

Reutilizar `Agente.Stock` resolvió el handler faltante pero dejó a Preservation atado al
nivel de un logger compartido con MarketScreener, DividendStatusScreener y PriceSync. Al
bajar el ruido de esos agentes poniendo `Agente.Stock` en **ERROR** desde el panel de
Debugging, Preservation quedó mudo por completo: todo lo que emite es `warning()`/`info()`.
Diagnóstico del 2026-08-24: el agente había corrido a las 13:49 (confirmado por
`agents_schedule.json` y `preservation_state.json`) sin dejar una sola línea en el log.

El detalle que lo volvió difícil de ver: existe un logger `Preservation` **sí registrado**
en [Class_debugging.py:423](../../../MyPython/AppOO/Class_debugging.py#L423) y visible en el
panel — pero ningún código de Preservation escribía por él, así que subirlo a DEBUG no hacía
nada.

**Fix definitivo (0b4ff40):** `self._preservation_logger = logging.getLogger("Preservation")`
y migración de los call-sites que seguían en `_log_stock` (incluidos "config cargada" y
"REVISIÓN", que estaban fuera de `_preservation_run_vehiculo()` y la migración anterior no
había tocado). Los handlers cuelgan del root y propagan, así que el logger escribe a archivo
sin `addHandler` propio. Preservation pasa a tener su propio interruptor en el panel —
patrón de loggers por dominio (`AppOO/CLAUDE.md` § Patrón para agregar un nuevo agente, paso 4).

### 2. Dos intervalos independientes que pueden confundir al debuggear

El decorador `@wait_rate(intervalo, ...)` sobre `Agente_ManagerPreservation` controla
**cada cuánto se llama** a la función — es lo que el botón "Forzar" bypassea. Pero
`_preservation_get_config()` (línea 900-901) calcula un **segundo intervalo,
independiente**, contra `preservation_state.json`:

```python
revisiones_dia = pconfig.get("revisiones_dia", 2)                    # ← vive en BD, no en archivo
ventana_desde, ventana_hasta = pconfig.get("ventana", (9, 16))       # ← idem, por vehículo
intervalo_min = ((ventana_hasta - ventana_desde) * 3600) / revisiones_dia
```

Si `elapsed < intervalo_min` (medido contra `_last_run_{vehiculo}` en
`preservation_state.json`), la función retorna `time_revision=False` **sin loguear nada**
— ni siquiera "REVISIÓN". "Forzar" en la UI solo bypassea el intervalo del decorador; no
bypassea este segundo gate. Para forzar una revisión completa en debugging hay que además
vaciar `preservation_state.json` (borrar las claves `_last_run_Stock`/`_last_run_Crypto`).

**`revisiones_dia` no es un archivo** — es una clave dentro de `sesion.parameters` (JSON)
en MySQL, bloque `"preservation"`, por vehículo. Se edita desde la pantalla de parámetros
de la app, no a mano.

### 3. Ventana horaria 9-16h — dónde vive y por qué ahí (2026-08-24)

Con la fórmula vieja (`86400 / revisiones_dia`) el reparto era sobre el día corrido y quedaba
anclado a la hora de arranque de la app: con `revisiones_dia=2` daban 12h exactas, o sea
**los mismos dos horarios siempre** (13:49 y 01:49 en la corrida observada) — uno de ellos de
madrugada, con mercado cerrado y precios stale. Ahora `intervalo_min` reparte sobre la franja
9-16h y `_preservation_get_config()` no ejecuta fuera de ella.

**Por qué la ventana NO va en el decorador**, aunque `wait_rate` tenga el parámetro `ventana=`
y el `CLAUDE.md` lo recomiende como regla general: `ventana=` se saltea cuando el agente está
`_overdue` (atraso > `intervalo × 1.5`). De noche el atraso siempre supera ese umbral para
cualquier intervalo razonable, así que el rescate terminaría ejecutando la revisión de
madrugada — justo lo que la ventana intenta evitar.

**A cambio, la guarda interna sí consume el turno del decorador.** Por eso el agente pasó de
`@wait_rate(43200)` a `@wait_rate(1800)`: con 12h, el turno que caía fuera de ventana se
quemaba y reiniciaba el reloj, dejando **1 revisión por día en vez de 2** — y con otro
anclaje de arranque (p. ej. 20:00/08:00) los dos turnos caían fuera y no corría nunca. Con
30 min el decorador solo ofrece turnos baratos (`read_json_tmp` y vuelve) y el espaciado real
lo decide `intervalo_min`.

| Capa | Rol |
|---|---|
| `@wait_rate(1800)` | ofrece turnos frecuentes, sin ventana |
| `_preservation_get_config()` | ventana por vehículo + espaciado por `revisiones_dia` |

**Pendiente de decisión:** la ventana está en hora local (UTC-3). En horario de verano ET
equivale a 8:00-15:00 ET — incluye una hora de pre-market y se pierde la última hora de rueda.
Si se busca rueda real conviene `(11, 17)` local. (Sigue abierto: es un tema de *qué franja*,
no de *dónde vive* — eso último se resolvió abajo.)

#### La ventana deja de estar en duro: `parameters.preservation.ventana` (2026-08-31)

**Revierte el "hardcodeada" del párrafo anterior, no la decisión de 2026-08-24.** El reparto
dentro de una franja sigue siendo el mecanismo; lo que cambia es que la franja ya no la fija el
código.

9-16 es horario NYSE/NASDAQ. Para Stock es correcto: fuera de esa franja el precio no se mueve
y revisar de madrugada solo mira datos stale. Para Crypto es directamente erróneo — opera 24x7,
así que la franja dejaba **17 horas de mercado abierto sin revisar**, justo la madrugada donde
pasan las caídas repentinas que este agente existe para atajar.

Se resolvió por configuración y no con un `if vehiculo == "Crypto"`, para que un vehículo nuevo
declare su franja en vez de esperar un cambio de código. El default sigue siendo `(9, 16)`: un
vehículo sin la clave `ventana` se comporta exactamente como antes.

| Vehículo | `ventana` | `revisiones_dia` | Espaciado real |
|---|---|---|---|
| Stock | `[9, 16]` | 2 | cada 3h30 — **sin cambio** |
| Crypto | `[0, 24]` | 12 | cada 2h, todo el día |

A Stock se le escribió `[9, 16]` explícito aunque coincide con el default: deja de depender de
un valor del código y queda ajustable desde la BD el día que haga falta.

`sesion.parameters` es un **blob**, no una columna JSON — `JSON_SET(parameters, …)` falla con
error 3144. El `UPDATE` va con `JSON_SET(CONVERT(parameters USING utf8mb4), '$.preservation.ventana', …)`
y toca **solo** el sub-objeto `preservation`: el mismo blob guarda credenciales y los bloques
`loan`/`ltv`/`gains_capture`.

`preservation_config` se cachea por vida del proceso — el cambio toma efecto **al reiniciar la
app**, no en caliente.

### Lección para próximas sesiones de debugging
Si el log de Preservation se corta después de "config cargada"/"REVISIÓN" sin avanzar,
antes de sospechar un hang: revisar `preservation_state.json` y `revisiones_dia` — es
frecuente confundir "no tocó" con "está trabado".

---

## Umbrales — por qué NO se pueden comparar con GainsCapture (2026-08-26)

**Decisión: los umbrales quedan como están.** Se evaluó subir `gainInversion` a $150 en ambos
vehículos para que quedara "justo debajo" de los $200/$300 de GainsCapture. Se descartó.

| | Preservation | GainsCapture |
|---|---|---|
| Stock | `roi_minimo` 10% · `gainInversion` **$70** | `min_roi` 20% · `min_ganancia` $200 |
| Crypto | `roi_minimo` 18% · `gainInversion` **$20** | `min_roi` 30% · `min_ganancia` $300 |

`roi_minimo` sale de `sesion.parameters.preservation` (JSON). `gainInversion` es una **columna de la
tabla `sesion`**, no una key del JSON — por eso `_preservation_run_vehiculo` la lee vía
`BDsystem.get_sesion_by_vehiculo()`. Los defaults del código (`100`/`20`) no se usan nunca.

### Los dos "$" no miden lo mismo y no pueden alinearse

`min_ganancia` (GainsCapture) es la ganancia de **la orden**: si vende, se realiza. `gainInversion`
(Preservation) es el `unrealizedpnl` de **la posición entera**, y el STOP toca solo el 33% de los
lotes en ganancia — y puede no ejecutarse nunca.

Descomposición sobre NOMD (46 un. en ganancia, `last` 12.41, 4 lotes entre 9.60 y 11.11):

| | | |
|---|---|---|
| GainsCapture clase 33% | 16 un × (12.41 − 9.60) | **$44.96** |
| 1) qty = 33% de **acciones**, no de lotes | 46 × 0.33 = 15 un | $42.15 · −$2.81 |
| 2) costo **mezclado** 10.19, no el mejor lote 9.60 | 15 × (12.41 − 10.19) | $33.36 · −$8.79 |
| 3) vende al **STOP** 11.42, no al mercado 12.41 | 15 × (11.42 − 10.19) | **$18.47** · −$14.89 |

El punto 3 es irreducible: un STOP vende `correccion_pct` por debajo del precio, siempre — es el
costo del seguro, no un parámetro mal puesto. Sobre el mismo símbolo y el mismo día Preservation
captura ~60% menos que GainsCapture. **Cualquier umbral que los ponga en la misma escala parte de
una equivalencia falsa.**

El punto 1 merece atención aparte: "33%" significa cosas distintas en cada módulo — 33% de **lotes**
en GainsCapture (elige el mejor grupo), 33% de **acciones** en Preservation (barre todos los
ganadores mezclados). Que en NOMD den 16 y 15 es casualidad del reparto.

### Los números empíricos que cerraron la discusión

Cartera Stock del 2026-08-26, 40 posiciones (29 con lotes en ganancia):

```
gate actual   roi_pos ≥10% y upnl ≥ $70   →  0 candidatos
gate actual   roi_pos ≥10% y upnl ≥ $150  →  0
sobre lotes   roi_lot ≥10% y gain ≥ $70   →  1   (NOMD)
sobre lotes   roi_lot ≥10% y gain ≥ $150  →  0
protegido real ≥ $30                      →  0   (máximo de la cartera: NOMD $18.19)
```

`upnl` máximo de toda la cartera: Stock **$81.11**, Crypto **$104.17**. **$150 está por encima de la
mejor posición de los dos vehículos** — no dispararía "poco", no podría disparar. Con $70 ya dispara
cero: `preservation_state.json` no tiene ni un símbolo desde que el agente corre (2026-08-03).

El candidato más cercano es BTG: ROI 22.7%, `unrealizedpnl` $67.27 — lo rechaza el gate por $2.73.

### Hallazgos que salieron de este análisis

1. **El gate mide la posición, el STOP actúa sobre los lotes.** `roi = unrealizedpnl / costobase`
   diluye con los lotes perdedores. Casos reales: TLRY (posición −69.1%) tiene lotes al **+16.4%**;
   CTRM (−38.2%) al **+13.4%**; NNDM (−26.2%) al **+11.2%**. Preservation no los ve nunca, y son
   justo donde la única ganancia que queda vale protegerse.

   **Decisión 2026-08-27: se deja así, a propósito.** No es lo mismo medir la ganancia de la
   posición entera que la de los lotes ganadores, y el gate de posición es el que expresa la
   filosofía del módulo: *¿esta posición vale la pena defenderla?* Un símbolo con la posición
   −69% no se defiende porque le quede un lote verde. Lo que sí se agregó es un segundo gate
   sobre lo que el STOP asegura de verdad (punto 3), para que el que sí pasa el primero no
   emita una orden que protege menos de lo que dice.

2. **`base_limit` era un parámetro muerto — CORREGIDO 2026-08-27.** `base_limit =
   unrealizedpnl * proteccion_base` (0.40) se pasaba a `DataHub.preservation_calc_qty()`, que lo
   ignoraba: la qty salía solo de `pct`. `proteccion_base` no afectaba la cantidad en nada; solo
   viajaba al contexto de Claude y al `json_audit_log`, donde se escribía como
   `"ganancia_protegida_usd"` — un campo que no era la ganancia protegida (en NOMD decía $32
   cuando lo real eran $18, y era positivo en posiciones donde lo real era negativo).

   Hoy `preservation_calc_qty()` ya no recibe `base_limit` y devuelve `(qty, costo_lotes)`. El
   audit escribe la `ganancia_protegida` real. `base_limit` sigue existiendo solo como dato de
   contexto para Claude.

### Cambios de cantidad y de gate (2026-08-27)

**La qty sale de las clases de venta, no de un porcentaje de acciones.** `preservation_calc_qty()`
llama a `maximiza_sell_lotes()` — las mismas clases que usa GainsCapture — sobre
`get_lotesGainLost(opcion="gain")`, que ya filtra ROI > 0 y ordena ROI DESC. Dos motivos:

- El cálculo por acciones promediaba todos los lotes ganadores y bajaba el costo base efectivo.
  En NOMD mezclaba el lote al 11.7% con el del 29.3% y la ganancia asegurada caía de $44 a $33
  antes siquiera del descuento del stop.
- El STOP vende lotes enteros, no fracciones de la posición. Una qty que no coincide con ninguna
  clase deja al agente pisando lotes que ninguna otra vista del sistema muestra.

**Ojo con el "33%":** acá y en GainsCapture significa 33% de los **LOTES** (por conteo, umbral
`0.336`), no de las acciones. Son números distintos salvo coincidencia.

**Piso de un lote entero.** La clase reparte por conteo: con 1-2 lotes en ganancia el `33%` no
alcanza ni un lote y la posición se quedaba sin proteger — incluido BTG, el mejor ROI de la
cartera (2 lotes al 22%). El piso es un lote entero, el de mejor ROI. Nunca una fracción.
Distribución medida en Stock: 11 posiciones sin lotes en ganancia, 13 con 1-2 lotes (la clase
quedaba vacía), 16 con ≥3.

**Gate nuevo sobre la ganancia protegida.** `qty * stop_final - costo_lotes >= gainInversion`.
Ni el gate de ROI ni el `unrealizedpnl` dicen cuánto queda asegurado si el stop se ejecuta —
el primero mide la posición diluida, el segundo supone vender al mercado. Este mide lo que
queda en el bolsillo al precio del stop.

Reusa `gainInversion` a propósito: es la misma pregunta en dólares, aplicada a las dos bases.
Consecuencia a tener presente al tocar la columna: **afloja los dos gates a la vez.**

**Efecto medido (Stock, con el piso aplicado):** desaparecen todos los negativos —
NOMD $18.05→$28.77, SWK −$9.68→$8.06, PFE −$26.28→$4.20, VALE −$9.67→$7.77, CTRM $5.79→$11.69.
Máximo de la cartera: NOMD $28.77, BTG $19.64. Con `gainInversion = 70` el gate nuevo rechaza
todo; el corte real está en $20-25.

**Decisión 2026-08-27: el parámetro se queda en 70.** Que hoy no dispare ninguna orden no es un
defecto a corregir bajando el umbral. El umbral no persigue a la cartera: la cartera lo alcanza a
medida que las posiciones maduran — varias ya están en tendencia alcista en temporalidad semanal y
anual. Bajarlo a $25 para "que funcione" pondría el módulo a proteger ganancias que no vale la pena
defender, y de paso aflojaría también el gate #2 sobre el `unrealizedpnl` de la posición.

**Que Preservation lleve semanas sin emitir una orden es el comportamiento esperado, no un bug.**
Antes de tocar el umbral en una sesión futura, releer este párrafo.

---

## Gate cruzado con GainsCapture (2026-08-29)

Antes de colocar un STOP, Preservation exige `qty + qty_comprometida <= position`, donde
`qty_comprometida` son las acciones del símbolo ya comprometidas en órdenes de venta vivas — las
ponga quien las ponga. Es un **séptimo gate**, después de los seis de § "Umbrales", y el único que
mira fuera de la posición.

Sin él, Preservation y GainsCapture podían comprometer entre los dos hasta el 133% de las acciones
en ganancia del mismo símbolo. Era H5 en
[[resultado-revision-opus-preservation-gainscapture]].

**El STOP propio no cuenta.** Preservation modifica la orden vigente en vez de agregar una nueva, así
que se excluye vía `excluir_order_id`; sin eso el agente se bloquearía a sí mismo cada ciclo y no
volvería a subir su propio stop nunca.

**Control de envío (2026-12-05, `50007a2`).** `place_OrderStock` vuelve a mirar toda SELL de Stock antes de
mandarla. A un STOP con intent `PRESERV` le exige solo `qty <= position` en `inversion`, sin sumar las ventas
vivas, por el mismo motivo de arriba. Si la BD no responde, el STOP sale igual con ERROR en el log: es el
único origen al que no se le bloquea la orden en ese caso. Detalle en [[ref-oportunidades]] § "Ninguna SELL de
Stock sale sin posición que la cubra".

El diseño completo — por qué la fuente es `order_trader` y no el broker, por qué se descartó OCA, y
cómo se comporta en Crypto — vive en [[design-gains-capture]] § "Gate cruzado con Preservation", que
es el agente con las dos puertas de emisión. Acá solo queda la parte que toca a Preservation.

### El STOP fantasma — `sync_broker` (2026-08-29)

Si el gate lee `order_trader`, la tabla tiene que ser el censo completo de lo comprometido. **No lo
era.** `_preservation_run_vehiculo()` manda el STOP a IB y después escribe la fila; cuando IB no
devolvía `order_id`, el camino `[RETRY-FAIL]` / `[STATE-PRESERVED]` no escribía nada a propósito — sin
`order_id` no había con qué identificar la orden.

El resultado era un STOP vivo en el broker e invisible para el sistema: el gate no lo veía y
GainsCapture podía vender las mismas acciones. Justo el escenario que H5 existe para evitar, entrando
por la puerta de atrás.

Ahora la fila **se escribe igual**, con `sync_broker = 'SIN_CONFIRMAR'` y sin `clientOrderId`, y se
loguea `[SIN-CONFIRMAR]` a ERROR. El gate la cuenta como comprometida sin mirar su `status` — ante la
duda bloquea de más, nunca de menos.

No se usó `status` para esto: `status` traduce lo que dijo el broker, y un valor inventado mentiría
sobre lo único que esa columna debe decir. Semánticas distintas, columnas distintas.

`resolve_unconfirmed_orders()` (`Mysql_OrderTrader.py`, la llama `Agente_SyncOrders` cada 300s) la
resuelve contra IB. No puede cruzar por `clientOrderId` — es el dato que falta, y por eso
`sync_orders_from_ib()` nunca la encuentra —, así que cruza por símbolo y precio de stop, igual que el
reintento `[RETRY-OK]`; `order_trader.price` guarda el límite (`stop * 0.99`) y el stop se reconstruye
antes de comparar. Tras una hora sin aparecer, la marca `HUERFANA` y deja de contar: IB publica la
orden en live orders apenas la acepta, así que no estar significa que nunca entró **o** que ya se
ejecutó. Los dos casos no se distinguen sin consultar ejecuciones y para el gate dan lo mismo — en
ninguno quedan acciones comprometidas hacia adelante. El log es ERROR porque el segundo caso sí
importa para la auditoría.

La semántica de la columna está en `CLAUDE.md` § "Columnas con semántica propia", el motivo en `ref-bd-columnas.md` § `order_trader.sync_broker`, y repetida en el
COMMENT de MySQL.

**Lo que esto no cubre:** un STOP colocado por fuera del sistema — a mano en TWS, por ejemplo — sigue
sin estar en `order_trader` y el gate no lo ve.

**Commits:** `f623ebf`, `d88a5d7`, `6252784`.

---

## Crypto entra al loop, los dos en DRY-RUN (2026-08-31)

`Agente_ManagerPreservation` vuelve a iterar `("Stock", "Crypto")`, revirtiendo la decisión H6 del
2026-08-21 que había sacado a Crypto. **La reversión no contradice aquel motivo, lo elimina:** lo que
se objetaba entonces era que `is_live` dependía de `vehiculo == "Stock"`, así que Crypto simulaba en
silencio sin que nadie lo supiera. Ahora `is_live` solo mira `_preservation_dry_run`, que vale
**True para los dos vehículos** — los dos simulan, y la simulación se ve en el log.

### Lo que había que arreglar antes de que Crypto pudiera correr

| # | Qué rompía | Fix |
|---|---|---|
| 1 | `schedule_order_remote` no tenía rama `action == "cancel"` para Crypto — estaba solo dentro de `if vehiculo == "Stock"`. Preservation cancela+recrea el STOP en cada suba y también al salir por ROI, así que el pedido caía en `put_completa_orden` como si fuera una orden nueva | Rama Crypto simétrica a la de Stock, vía `BClient.get_cancel_order()` |
| 2 | `get_cancel_order(symbol, orderId)` solo aceptaba el id numérico de Binance, pero `preservation_extract_order_id` devuelve el `clientOrderId` (string) | `orderId` y `origClientOrderId` opcionales; el llamador elige según `str(order_id).isdigit()` |
| 3 | `stop_max = round(last - atr, 2)` — 2 decimales en duro. VTHO cotiza 0.000414: el techo daba **0.00** y capaba el stop a cero | `DataHub.quantiza_precio(vehiculo, symbol, ...)` |
| 4 | `limit_price = round(stop_final * 0.99, 2)` en los dos `insert_order_trader` (camino confirmado y camino `SIN_CONFIRMAR`) | Igual que el anterior |
| 5 | El log del agente formateaba todo con `:.2f`. En DRY-RUN ese log **es** la única salida, y con sub-centavo se leía todo `0.00` | `DataHub.format_precio()`, que usa los decimales del `tickSize` |

Los fixes 3-5 son el mismo problema que ya se había corregido en `preservation_build_trama`
(ver § "Granularidad de la trama por vehículo"): la trama salía bien pero el techo del stop, la fila
de `order_trader` y el log seguían redondeando a 2 decimales.

### Archivo de log propio — `logs/agentes_venta.log` (2026-08-31)

Preservation **y GainsCapture** escriben ahí, no en el log común. Dos decisiones separadas:

**Por qué sale del log común.** `handled_CacheLogger_name()` alterna `log_even`/`log_old` por día
par/impar y **borra el del turno anterior**, así que el archivo común no conserva más de dos días —
inservible para ver cómo evoluciona un módulo que recién arranca en DRY-RUN. El archivo propio rota
por tamaño (5 MB × 10). `propagate = False` evita duplicar las líneas en el común.

**Por qué los dos agentes en el mismo archivo.** Se cruzan por el gate H5
(`qty_comprometida_sell`): Preservation no emite si GainsCapture tiene una LMT viva sobre el mismo
símbolo, y al revés. Separarlos obliga a leer dos líneas de tiempo en paralelo justo donde importa
que sea una sola. El formato incluye `%(name)s`, así que las líneas se distinguen.

Los dos loggers **comparten el objeto handler**, no uno cada uno: dos `RotatingFileHandler` sobre el
mismo path pelean la rotación y en Windows uno de los dos falla al renombrar.
`Debugging._logger_a_su_archivo(key, filename)` cachea el handler por archivo destino.

El nivel se sigue cambiando desde el panel Debugging: actúa sobre los mismos objetos
`logging.getLogger("Preservation")` / `("GainsCapture")`.

### La corrida muda no se escribe — dedup de Preservation (2026-09-06)

Medido sobre `agentes_venta.log` entre el 2026-09-04 08:15 y el 2026-09-06 05:45: **114 líneas de
`Preservation(Crypto)` en 23 corridas**, y las 23 decían exactamente lo mismo — 12 posiciones, un
solo símbolo por encima de `roi_minimo` (BNBUSDT) y el mismo SKIP. Con una revisión cada 2h el
archivo crece cinco líneas por corrida sin que nada haya cambiado, y el evento que sí importa queda
enterrado.

Preservation adopta el mecanismo que GainsCapture ya tenía (`_gc_run_log`, commit `d8f788c`), no uno
nuevo:

- Las líneas repetitivas se **difieren** en un buffer en vez de escribirse (`_diferir()`): "posiciones
  cargadas", `→ evaluando`, los cuatro SKIP por símbolo, el `SMA20 no disponible` y la línea de "sin
  cambio". Nada se pierde: se escriben todas juntas cuando la corrida resulta distinta.
- La huella de la corrida es `(_desc, [(symbol, tag)])` con **tags cortos** (`sin_lotes`,
  `protege_poco`, `comprometida`, `sin_atr`, `sin_precio`, `sin_cambio`), no el texto del mensaje: el
  texto lleva el ROI y el `last` del momento, que cambian siempre y anularían el dedup.
- Igual a la anterior → se cuenta en silencio. Distinta → se vuelca el buffer y el CIERRE agrega
  `repetidas=N`.
- Un **hecho real fuerza la escritura**: emitir o modificar un STOP, cancelar por EXIT, o cualquier
  excepción del loop llaman a `_flush()`, que vacía el buffer *antes* del evento para que quede con
  su contexto.
- `REVISIÓN` baja a `.debug()` — decía lo mismo que "config cargada" en cada corrida. La constancia de
  que el agente corrió la da el CIERRE.

`_pres_run_log` es memoria de proceso: cada arranque de la app vuelve a escribir la corrida completa.
Es deliberado — al reiniciar, la primera corrida es justamente la que hay que poder leer.

Efecto sobre la muestra medida: de 114 líneas a ~15 en los mismos tres días (tres arranques × cinco
líneas), sin perder ninguna corrida distinta.

### El dedup se quedó sin latido — corregido el 2026-09-07

No revierte el dedup de arriba: le pone un piso. Medido sobre `agentes_venta.log` entre el
2026-09-06 06:45 y el 2026-09-07 07:39 (25h): **`Preservation(Crypto)` escribe por última vez a las
13:46 y después calla 18 horas seguidas**, con el agente corriendo cada 2h todo ese tiempo.

No estaba caído: la corrida es siempre idéntica —12 posiciones, BNBUSDT único evaluado, `evaluados=1
| ROI<18%=11 | ganancia<20=0`— así que el dedup hacía `return` sin escribir nada. Ni la línea, ni el
contador.

**El problema no es el ruido, es que el log dejó de responder una pregunta.** Con silencio absoluto
*"sin cambios"* y *"el thread murió"* se ven igual, y la única forma de distinguirlos es leer el
código: la ausencia total de líneas fue exactamente lo que hizo falta descartar a mano al analizar
esa ventana.

Preservation es el caso duro de los dos. GainsCapture zafaba por accidente: su desglose oscila
—`min_roi=6/min_ganancia=5` ↔ `7/4` ↔ `5/6`, los mismos 11 símbolos saltando de categoría de
descarte por movimiento de precio— así que rompe el empate solo cada tanto. Los contadores de
Preservation no se mueven: un único evaluado que siempre protege de menos. Sin cambio en los
contadores, silencio indefinido.

**El fix es un latido, no una excepción al dedup.** Pasado `_LATIDO_SEG` (4h, constante de clase de
`AgentManager`) la corrida repetida se escribe igual, con `repetidas=N` como único contenido nuevo.
Con revisión cada 2h son ~6 líneas/día contra las ~60 de antes del dedup, y el archivo vuelve a
tener un latido leíble.

Se mide por **tiempo transcurrido desde la última escritura**, no por conteo de corridas mudas: el
intervalo sale de `revisiones_dia` en `parameters` y puede cambiar sin que nadie recuerde recalibrar
un tope de repeticiones. `_pres_run_log` pasa de `(snapshot, veces)` a `(snapshot, veces,
ultima_escritura)`.

### El stop de Crypto no protegía: límite pegado al disparador (2026-09-07)

Detectado al revisar qué faltaba para sacar a Preservation de DRY-RUN. `preservation_build_trama()`
armaba la trama Binance con **`price == stopPrice`**, los dos en el mismo valor.

Un `STOP_LOSS_LIMIT` lleva dos precios: `stopPrice` dispara, y `price` es el límite de la orden LIMIT
que se coloca al dispararse — vende a ese precio **o mejor, nunca peor**. Con los dos iguales, el
precio que activó el stop ya siguió bajando y no hay comprador al límite: la orden queda colgada sin
llenarse mientras la posición sigue perdiendo. **Cuanto más violenta la caída, menos protege** — al
revés de para qué existe el agente.

Segundo daño, menos visible: la orden queda viva en el libro (GTC) a un precio que el mercado dejó
atrás, y el gate H5 la cuenta como cantidad comprometida. Esas monedas quedan bloqueadas para
GainsCapture y para una venta manual hasta que alguien la cancele.

No se detectó antes porque en DRY-RUN nunca se envió ninguna.

**La holgura es `parameters.preservation.stop_limit_pct`, default 0.01.** Stock ya lo hacía bien pero
con el `0.99` en duro; ahora los dos vehículos usan el mismo parámetro, así se afina por volatilidad
sin tocar código y no quedan dos criterios para el mismo concepto. Con el default el comportamiento
de Stock no cambia.

**Crypto necesita además una guarda de tick.** `quantiza_precio()` trunca al `tickSize`, y en un
símbolo cuyo tick es grueso frente al precio, `stop * (1 - pct)` puede caer en el mismo tick que el
stop: el límite volvería a quedar pegado al disparador y nada lo avisaría. Si la holgura no separa al
menos un tick, se resta un tick explícito.

Efecto sobre el caso del log (BNBUSDT, `stop=722.38`): `stopPrice=722.38`, `price=715.15`. Dispara
igual y acepta llenarse hasta 715.15.

Poner `stop_limit_pct` en 0 deja el límite pegado en Stock y reduce la holgura de Crypto a un tick.
No se valida en código — es la misma perilla que `atr_mult` o `proteccion_base`.

### Una orden Binance sin confirmar bloqueaba el símbolo para siempre (2026-09-07)

Tercer freno del mismo repaso: qué falta para sacar a Preservation de DRY-RUN.

Cuando Preservation manda el STOP y el broker no devuelve `order_id`, la fila se escribe con
`sync_broker='SIN_CONFIRMAR'`. Es deliberado: la orden puede estar viva y no tenemos con qué
identificarla, así que el gate cruzado H5 la cuenta como comprometida sin mirar `status`
(`select_pending_orders`). Bloquear de más es barato; comprometer acciones que no existen es lo que
H5 existe para evitar.

Lo que faltaba era la salida. `resolve_unconfirmed_orders()` es quien desbloquea, y no llegaba a
Crypto por dos motivos independientes:

1. **No se la llamaba.** Cuelga de la rama IB de `Agente_SyncOrders`, con `self.account` — la de
   Stock. La rama Binance solo llamaba `sync_orders_from_binance()`. Como el `SELECT` filtra por
   `account`, una fila de Crypto ni siquiera se leía.
2. **Consultaba IB en duro** — `ib_client.get_preservation_stops()` — y reconstruía el disparo como
   `price / 0.99`.

El efecto no era un retraso: era permanente. Sin leer la fila tampoco se alcanzaba la rama que la
marca `HUERFANA` tras la hora de gracia, así que el símbolo quedaba comprometido para Preservation
**y** para GainsCapture hasta tocar la BD a mano. Nunca se vio porque con DRY-RUN no se envía ninguna
orden y no hay fila que confirmar.

**Cómo quedó.** `Class_ApiBinnace` implementa `get_preservation_stops()` con el mismo contrato que IB
—`{symbol, order_id, stop_price, status}`, filtrando `STOP_LOSS_LIMIT` / SELL / GTC / NEW—, así que el
método recibe `client` y `vehiculo` y no sabe contra qué broker cruza. `Agente_SyncOrders` lo llama en
las dos ramas, cada una con su `account`.

El disparo dejó de reconstruirse desde `price`: sale de `json_detalle.resultado.stop_final`, que es el
valor exacto que se envió. La división por 0.99 daba por fija una holgura que ahora se afina por
vehículo con `stop_limit_pct` — quedaba mal apenas se cambia el parámetro, y mal hacia atrás para las
filas ya escritas. Las filas viejas sin ese dato caen al cálculo anterior. La tolerancia pasó a
relativa (0,5%): un margen fijo de centavos no significa lo mismo en una acción de 700 que en una
cripto de 0,0004.

**El reintento `[RETRY-OK]` también dejó de ser solo de Stock.** Era `if not order_id and vehiculo ==
"Stock"` porque solo IB exponía el método; con el contrato uniforme corre para los dos. Es el freno más
barato de la cadena: si el `order_id` se recupera ahí, no se llega a escribir la fila `SIN_CONFIRMAR`.

**Y la fila dejó de mentir sobre el precio.** Los dos caminos de escritura recalculaban el límite como
`stop_final * 0.99` en vez de leerlo de la trama que efectivamente se envió — la que ya aplicó
`stop_limit_pct` y, en Crypto, la quantización a tickSize con su guarda. La fila decía un precio que el
broker nunca recibió, y era justamente el precio contra el que se intentaba cruzar. Ahora sale de
`trama["pedido"]`. `orderType` sigue siendo `"STP LMT"` para los dos vehículos a propósito: es el
nombre canónico de `order_trader` para un stop-limit y hay consumidores que filtran por él
(`Mysql_OrderTrader.py`, `DashMain.py`); además la columna es `char(10)` y `"STOP_LOSS_LIMIT"` no entra.

Medido al cerrar: no había ninguna fila `SIN_CONFIRMAR` viva —236 Crypto y 134 Stock, todas `OK`—, así
que no quedó nada que destrabar hacia atrás.

Con esto los tres frenos que la docstring del coordinador listaba para Crypto quedan cerrados: la
ventana sale de `parameters.preservation` (Crypto ya trae 0-24h), el límite se separa del disparador
por `stop_limit_pct`, y las órdenes sin confirmar se resuelven en los dos vehículos. Lo que sigue
abierto ya no es específico de Crypto — ver la lista de § "Lo que falta antes de sacar el DRY-RUN".

### La cuenta del agente era siempre la de Stock (2026-09-06)

Segunda causa del mismo síntoma que la doble conversión, un escalón más adelante: con el ATR ya
resuelto, Crypto seguía sin emitir un solo STOP porque **la cantidad volvía en 0**.

```
Preservation(Crypto): 12 posiciones cargadas | account=<cuenta_ib>   (posiciones en B0000001)
Preservation(Crypto/BNBUSDT): sin lotes en ganancia para la clase 33% | lotes de account=<cuenta_ib> → SKIP
```

`AgentManager` recibe la cuenta en el constructor y `Class_DashBot` se la pasa desde
`self.account`, que sale de `self.sesion["idcuenta"]` con `self.vehiculo = "Stock"` fijado en
`__init__`. Es decir: **una constante de la sesión Stock**, sin relación con el vehículo que corre.
`preservation_calc_qty(self.account, "Crypto", ...)` pedía los lotes de BNBUSDT bajo `<cuenta_ib>` y
recibía cero, así que todos los símbolos Crypto caían en `sin_lotes` sin error ni excepción.

El fix es la regla del proyecto aplicada al pie de la letra —*`account` como parámetro en toda
función que toque datos de cartera*—: la cuenta correcta ya estaba en el loop, es
`positio["useraccount"]`, la de la posición que se está evaluando. Las dos líneas de log pasaron a
ese mismo `account`.

El log llegó a mostrar las dos cuentas a la vez —`account=` de la sesión y `cuentas=` de las
posiciones— para hacer visible el descuadre. Corregido el error son el mismo dato, así que quedó
una sola: `account=`, con el `useraccount` de las posiciones, que es el que se usa para consultar
los lotes.

El contraste entre las dos no se perdió, cambió de forma: `sesion_data["idcuenta"]` se sigue
leyendo —ya estaba en memoria para `gainInversion`— y se compara contra las cuentas de las
posiciones. Si no está entre ellas se loguea a **ERROR** con las dos. Depender de que alguien
leyera las dos cuentas en cada corrida fue lo que dejó el descuadre vivo dos días.

**La línea de "posiciones cargadas" hizo su trabajo.** Se agregó el 2026-09-04 justamente para dejar
ver las dos cuentas juntas, y el descuadre se detectó leyéndola. Sin esa línea el síntoma visible
seguía siendo "sin lotes en ganancia", que se lee como una posición que no califica y no como una
consulta hecha contra la cuenta equivocada.

Stock nunca estuvo afectado: ahí `self.account` y `useraccount` coinciden, que es exactamente por
qué el error sobrevivió hasta que Crypto entró al loop.

### Preservation Crypto no podía evaluar ningún símbolo — doble conversión (2026-09-04)

Encontrado leyendo `agentes_venta.log`: BNBUSDT calificaba y moría en el mismo paso, 9 corridas
seguidas cada 2h entre el 2026-09-03 11:37 y el 2026-09-04 03:37.

```
Preservation(Crypto/BNBUSDT): ROI=18.4% ≥ 18% → evaluando
Preservation(Crypto/BNBUSDT): datos insuficientes (0 rows, CacheHut + yfinance) → SKIP
```

`get_yfinance(vehiculo="Crypto")` **espera el símbolo Binance** (`BNBUSDT`): convierte internamente
para `yf.Ticker` y pasa el `ticket` crudo a `get_klines_info()`, que consulta Binance.
`preservation_get_atr()` y `preservation_get_sma()` lo pre-convertían:

```python
ticket = convierte_ticket_crypto(symbol) if vehiculo == "Crypto" else symbol   # ← sobraba
result = get_yfinance(ticket=ticket, vehiculo=vehiculo, period="6mo", interval="1d")
```

Binance recibía `BNB-USD` y devolvía 0 filas. El fallo es silencioso porque
`convierte_ticket_crypto()` es idempotente sobre `BNB-USD` (ya no hay `USDT` que reemplazar), así
que la mitad yfinance seguía funcionando y nada levantaba excepción — solo el `return None,
"datos insuficientes"` del propio helper, que el loop trata como SKIP normal.

Afectaba a los **dos** helpers, que son los que calculan ATR y SMA20: sin ellos no hay stop, así que
**ningún símbolo Crypto podía llegar a evaluarse**. Corregido pasando `symbol` directo. No pasó
inadvertido antes porque Crypto entró al loop recién el 2026-08-31 y en DRY-RUN.

Stock nunca estuvo afectado: la rama `else` ya pasaba el símbolo sin tocar.

### La llamada a Claude se pagaba antes del gate que la descartaba (2026-09-09)

`_preservation_run_vehiculo()` consultaba a Claude **antes** de saber si la posición podía siquiera
pasar el gate de `ganancia_protegida`. El orden estaba invertido respecto de GainsCapture, que ya
resuelve los escenarios con `maximiza_sell_lotes()` y descarta por `min_ganancia` **antes** de
consultar — por eso GainsCapture dejó de gastar llamadas el 2026-08-25, cuando dejó de haber
candidatos, y Preservation siguió gastando.

| | llamada a Claude | gates deterministas |
|---|---|---|
| GainsCapture | `Class_DashBot.py:1141` | después de `maximiza_sell_lotes` y de `sin_escenario` |
| Preservation (antes) | `Class_AgentManager.py:1160` | **antes** de `preservation_calc_qty` y del gate |

**Eran descartes demostrables sin llamar.** Claude solo puede **subir** `stop_final`, y `stop_max =
last - atr` lo capa unas líneas más abajo (desde el 2026-09-10 el `1` es `stop_max_atr_mult`, § siguiente).
El máximo que la posición puede llegar a proteger es
entonces `qty * stop_max - costo_lotes`, y `qty`/`costo_lotes` salen de una consulta a BD, no de la
API. Si ese techo no llega a `gainInversion`, ninguna respuesta lo da vuelta.

Medido en `symbol_decision_history` (`agente='Preservation'`, `tag='CLAUDE'`): **64 evaluaciones
entre 2026-08-28 y 2026-09-09** — BNBUSDT 51, PBR 12, BTG 1 — y cero órdenes emitidas en ese tramo.
Las 64 murieron en el gate de más abajo. Con los precios del 2026-09-09, incluso suponiendo `atr = 0`
(el caso más favorable posible):

| | qty | costo lotes | techo máximo | `gainInversion` | |
|---|---|---|---|---|---|
| Crypto / BNBUSDT | 0,038 | $23,94 | **$4,82** | $20 | necesitaría BNB ~1156 (+53%) |
| Stock / PBR | 14 | $240,50 | **$53,08** | $70 | necesitaría PBR ~22,18 (+5,8%) |

**Lo caro no era el token.** La llamada es Haiku con ~700 tokens de prompt: centavos al mes. El costo
real es `_build_preservation_context()`, que arma consenso, `inst_score`, 13F, analistas, sentimiento,
RSI d/w, MACD, EMA200 y rangos 13/26w por símbolo — y para BNBUSDT ese contexto además llega casi
todo en `N/D`, porque `market` no tiene símbolos Crypto (ver bullet "Contexto Claude vacío" abajo).
Doce veces por día, para nada.

**El arreglo es un reordenamiento, no un cambio de criterio.** `stop_max` y `preservation_calc_qty()`
suben por encima del bloque de Claude y se agrega el gate del techo; el clamp `stop_final > stop_max`
se queda donde estaba, después de Claude, que es donde `stop_final` puede haber subido.

Es seguro por construcción: como `stop_final <= stop_max`, vale `ganancia_protegida <= techo_protegido`,
así que **el gate nuevo solo rechaza lo que el viejo ya iba a rechazar**. Ninguna orden cambia. De
paso el caso `qty <= 0` ("sin lotes en ganancia") tampoco gasta la llamada.

Descarte nuevo en el log, con su propio tag de huella (`techo_corto`, separado de `protege_poco`
para que el dedup distinga "no llegó" de "no podía llegar"):

```
Preservation(Crypto/BNBUSDT): techo 4.82 < gainInversion 20.00 | qty=0.038 @ stop_max=756.91
                              vs costo=23.94 → SKIP (sin consultar a Claude)
```

**Consecuencia de diseño, que es lo que más importa:** el costo del prompt deja de escalar con la
frecuencia de polling y pasa a escalar con las decisiones reales. Mientras no haya candidatos —el
estado esperado hoy, § "Decisión 2026-08-27"— enriquecer el contexto de Claude cuesta cero. Cuando
la cartera madure y entren varias posiciones por corrida, un prompt más gordo sí se paga; la
diferencia es que ahí se paga por decisiones que efectivamente se toman.

### El techo del stop deja de estar en 1 ATR: `parameters.preservation.stop_max_atr_mult` (2026-09-10)

BACKLOG #83, fusionado en el #85 el 2026-12-22. El techo `stop_max = last - atr` tenía el multiplicador
en `1` en duro, y ese `1` era el que
decidía el stop. Claude solo sube `stop_final` y el techo lo baja después, así que con Claude activo
manda el techo: las 5 decisiones registradas quedaron en `last − 1×ATR`, entre 16% y 19% por encima de
la base de reglas. `atr_mult` no llegó a determinar ninguna, y el prompt de Claude ni menciona el techo.

```python
stop_max = last - stop_max_atr_mult * atr      # antes: last - atr
```

**Default 1.0:** sin la clave, el vehículo se comporta exactamente como antes.

**1 ATR es una mecha de ~4 días.** Cuánto vive un stop puesto a M ATR del precio antes de que el precio
lo alcance, medido sobre 2.625 arranques en 5 años:

| M | vida en alza | vida en baja |
|---|---|---|
| 1× | 4 días | 4 días |
| 2× | 12 días | 9 días |
| 3× | 24 días | 14 días |

A 1× la vida **no depende del régimen**: dura lo mismo con el mercado subiendo que bajando, así que es el
único valor que no aprovecha una recuperación. En Crypto es peor — con `revisiones_dia 12` el trinquete
sube el stop seis veces más seguido que en Stock y a 1× eso le corta la vida a la mitad; desde 2× la
diferencia se diluye.

**Ampliar la ventana del ATR no era la palanca.** A 1×, W14, W20, W30 y W50 dan los mismos 3–4 días, y
la ventana larga reacciona a la mitad ante un shock. El salto del ATR cuando vence un día grande es real
(UL: −31,2% en un día), pero a través del trinquete casi no mueve el stop: pasar a Wilder lo corre
0,03–0,09 USD, con el mismo día de disparo en 6 de 7 símbolos. Cosmético.

**No se reutilizó `atr_mult`.** Miden cosas distintas: `atr_mult` es la distancia de la base desde SMA20;
`stop_max_atr_mult`, la del techo desde `last`. Y Crypto tiene `atr_mult 2.5`: reutilizarlo habría fijado
su techo sin que nadie lo decidiera.

> **Anotado 2026-09-12:** Crypto pasó a `atr_mult 2.0` por una decisión aparte (§ "El piso de Crypto baja
> de 2,5 a 2 ATR"). Las claves siguen separadas: que hoy coincidan en 2.0 no las une.

**Valor elegido: 2.0 para los dos vehículos.** Decisión del usuario, con dos premisas: nada en duro, y el
valor no se calibra con la cartera del día — el mercado de hoy no es el de mañana. La comparación BP/BNB
se usó para ver el costo, no para elegir: cada día de vida ganado se paga en ganancia asegurada, y de 2× a
2,5× Crypto lo paga más caro (BNB 0,46 USD/día de 1× a 2×, 0,69 de 2× a 2,5×; BP 0,27 y 0,21).

**Lo que se paga.** El gate `techo_corto` usa el mismo `stop_max`: con el techo más lejos del precio la
misma posición protege menos plata y se descarta más seguido sin consultar a Claude. Es el mismo
trade-off visto del otro lado.

#### Cuándo el techo queda debajo de la base de reglas

Con la cartera del 2026-09-09, a 2.0 ningún símbolo tenía el techo debajo de `stop_calculado` y a 2.5 sí
cuatro (BTG, RELX, SOLUSDT, ADAUSDT). Eso es la foto del día, no una propiedad del multiplicador: depende
de **dónde está el precio respecto de SMA20**. Con la base limitada por ATR:

```
techo < base   ⟺   last < SMA20 − (atr_mult − M) × ATR
```

(con la base limitada por `correccion_pct`: `last < SMA20 × (1 − correccion_pct) + M × ATR`)

| | M = 1.0 | M = 2.0 | M = 2.5 |
|---|---|---|---|
| Stock (`atr_mult 2.0`) | `last < SMA20 − 1 ATR` | `last < SMA20` | `last < SMA20 + 0,5 ATR` |
| Crypto (`atr_mult 2.5`) | `last < SMA20 − 1,5 ATR` | `last < SMA20 − 0,5 ATR` | `last < SMA20` |

Desde el 2026-09-12 Crypto tiene `atr_mult 2.0` y le vale la fila de Stock: con M = 2.0 el techo queda
debajo de la base siempre que `last < SMA20`.

Pasa con **cualquier** multiplicador —también con el `1` que había— y más seguido cuanto más se acerca M
a `atr_mult`. En Stock a 2.0 alcanza con que el precio esté debajo de su media de 20 días: el terreno de
las caídas que este agente ataja.

**No es un defecto a tapar.** Cuando el techo queda abajo hay dos casos:

1. **El precio ya cruzó la base** (`last < stop_calculado`). La base queda encima del mercado y un STOP
   de venta ahí dispara en el acto o lo rechaza el broker. El techo es lo único que mantiene la orden
   debajo del precio: ni el resto de `_preservation_run_vehiculo()` ni `build_trama_sell()`
   comparan el stop contra `last`.
2. **La base está debajo del precio pero a menos de M ATR.** El techo la baja para dejarle M ATR de aire.
   Es elección de diseño: sin eso el stop queda pegado al precio.

**Descartado:** la guarda `stop_max = max(stop_max, stop_calculado)`, que se había dejado como opción si
algún día se quería 2,5×. En el caso 1 mandaría el STOP encima del mercado. Por la misma razón se anota
el invariante de § "Lógica de activación".

**No hay cómo validarlo con `run_booktrading_roi.py`.** La regla es no mover un umbral de venta sin
correrlo sobre la ventana vigente, pero el script mide ventas realizadas y Preservation nunca vendió —
DRY-RUN en los dos vehículos. Se deja constancia en vez de dar la regla por cumplida.

**Quedan anotados, sin tocar:**
- El ATR es media simple de 14 (`calcular_atr()`, `Modulos_Utilitarios.py`), no Wilder: **no coincide con
  TradingView**. Lo usan también BotCrypto y `datos_tecnicos`.
- En Crypto, `get_yfinance()` no le pasa `interval` a `get_klines_info()`, y ésta no lee `period`: sin
  fechas pide siempre 1800 días en velas diarias. Preservation pide `6mo`/`1d` y el ATR sale igual, pero
  el parámetro no significa lo que dice.

**Escritura en BD — ejecutada 2026-09-10.** `sesion` tiene una fila por vehículo; como con `ventana`,
el `UPDATE` toca solo el sub-objeto `preservation`:

```sql
UPDATE sesion
SET parameters = JSON_SET(CONVERT(parameters USING utf8mb4), '$.preservation.stop_max_atr_mult', 2.0)
WHERE vehiculo IN ('Stock', 'Crypto');
```

Verificado después de correrlo: las dos filas quedaron con `stop_max_atr_mult` 2.0 (DOUBLE), el JSON
válido y las otras 8 claves de `preservation` sin cambios.

`preservation_config` se cachea por vida del proceso: toma efecto al reiniciar la app, borrando antes
`AppOO\__pycache__\Class_AgentManager.*.pyc`.

### El piso de Crypto baja de 2,5 a 2 ATR: `atr_mult` (2026-09-12)

Sale del § anterior. Al repasar la fórmula completa, los dos multiplicadores quedaron uno al lado del otro
y se vio que la decisión del 2026-09-10 —2 ATR para los dos vehículos— era solo sobre el techo: Crypto
seguía con el piso en 2,5. El usuario decidió alinearlos.

`atr_mult` gobierna el piso `SMA20 − max(correccion_pct × SMA20, atr_mult × ATR)`, que define el stop solo
cuando Claude no contesta o sugiere por debajo y no hay `stop_anterior` más alto. En el camino normal
mandan Claude o el techo, así que **el cambio mueve el fallback, no el stop de todos los días.**

Qué cambia en Crypto:

- El término ATR pasa a mandar recién con `ATR > 6%` de SMA20 — antes, 4,8% (`correccion_pct / atr_mult`).
  Debajo de ese umbral manda el 12% fijo y el piso queda idéntico.
- Por encima, el piso sube medio ATR. Con SMA20 100 y ATR 7: antes `100 − 17,5 = 82,5`, ahora
  `100 − 14 = 86`.
- La condición "techo debajo de la base" pasa a ser `last < SMA20`, la misma de Stock.

**Escritura en BD — ejecutada 2026-09-12.** Toca solo la fila de Crypto:

```sql
UPDATE sesion
SET parameters = JSON_SET(CONVERT(parameters USING utf8mb4), '$.preservation.atr_mult', 2.0)
WHERE vehiculo = 'Crypto';
```

Verificado después de correrlo: Crypto quedó con `atr_mult` 2.0 y las otras 8 claves de `preservation`
sin cambios; Stock sin tocar. Rige al reiniciar la app, por el mismo caché de `preservation_config`.

Vale la misma salvedad del § anterior: `run_booktrading_roi.py` no puede validarlo porque mide ventas
realizadas y Preservation nunca vendió.

### Una sola trama de venta para los dos agentes (2026-09-22)

`preservation_build_trama()` y `gains_capture_build_trama_sell()` se unificaron en
`DataHub.build_trama_sell(vehiculo, account, symbol, conid, qty, price, intent, stop_price=None)`.
Con `stop_price` arma stop-limit, sin el limit. Las dos hacian lo mismo —resolver el vehiculo, pedir
el `hash_id`, cuantizar y devolver el dict— y divergian solo en seis valores, que ahora salen de la
tabla `DataHub._TRAMA_SELL` indexada por `intent`:

| intent | recomendado | tipo | subtipo | tif |
|---|---|---|---|---|
| `PRESERV` | `PRESERVATION_STOP` | `STP` | `LMT` | `GTC` |
| `GAINS` | `GAINS_CAPTURE` | `LMT` | `SELL` | `DAY` |

**Esos tres primeros no son etiquetas: entran al md5 de `generar_hash_id()`**
(`f"{account}_{symbol}_{option}_{date}_{tipo}_{subtipo}_{recomendado}"`, `Mysql_Oportunidades.py:86`), que
es la identidad de la orden frente a `oportunidadesbuysell`. Cambiar uno rompe el cruce, y por eso
salen de una tabla y no de un calculo. El `tif` difiere a proposito: un stop tiene que sobrevivir el
dia, una toma de ganancia no.

**La clave de la tabla es además el valor de `order_trader.intent`, en los dos vehículos**
(2026-11-14). La rama Crypto no devolvía `intent` y `place_OrderCrypto` no lo grababa, así que el
origen de toda orden de Crypto quedaba en NULL. Hoy la trama lo lleva y se graba con los mismos
literales que Stock: `MANUAL` (pantalla), `PRESERV`, `GAINS`, `IA_BUY`/`IA_SELL`. No confundir con
`recomendado`: `GAINS_CAPTURE` vive solo ahí, y los lectores de `FILLED` que lo buscaban como
`intent` pasaron a `GAINS`.

**El precio entra crudo y se cuantiza una sola vez, adentro.** `quantiza_precio()` **no es
idempotente** — hace `round(precio - (precio % tick_size), decimals)`, asi que cuantizar dos veces
baja un tick. Medido sobre 8 casos representativos, 3 cambian en la segunda pasada: `0.4321` →
`0.432` → `0.4319`, `3.3` → `3.29` → `3.28`, `65432.1` → `65432.0` → `65431.9`. Por eso el llamador
de Preservation pasa `stop_final * (1 - stop_limit_pct)` sin tocar y el constructor resuelve tambien
el caso del tick grueso (§ "El stop de Crypto no protegia"), que es donde se conoce la grilla del
vehiculo.

**Verificado antes de reiniciar la app** con `AppTest/run_diff_trama_sell.py`, que reconstruye las dos
funciones viejas literal y las compara campo por campo contra la nueva sin mandar nada: 9 casos
—Stock y Crypto de los dos agentes, `stop_limit_pct` al 1% y al 0,5%, tick fino y tick grueso, dos
vehiculos sin rama y un `intent` inexistente— todos identicos, **incluido el `hash_id_Op`**.

Queda sin unificar el paso siguiente, juntar esto con `format_orden()` (la "clase unica"), y no es
cosmetico: la rama Crypto de `format_orden()` **no cuantiza** —Binance rechazaria por tick size— y
tiene un efecto lateral (`crypto_earn_rescate`), y su limite de STP LMT sale del widget Tkinter
`self.stp_buf` con un fallback fijo del 2%, asi que migrar Preservation ahi revertiria la correccion
del 2026-09-07 que hizo configurable `stop_limit_pct`.

### `outsideRTH` deja de depender de quien armo la trama (2026-09-22)

El flag de horario extendido existia solo en `format_orden()` (`Class_customer.py`), el camino de la
UI y de Oportunidades. Los dos agentes no lo mandaban, asi que sus ordenes quedaban con el default
que aplicara IB — la misma orden salia distinta segun que camino la construyo.

Operar fuera de rueda es politica del sistema, no de cada constructor, y **`place_OrderStock()` es el
unico punto del proyecto donde se llama `IClient.place_order()`**, asi que el default se inyecta ahi
con `keys.setdefault("outsideRTH", True)`, reusando el patron con el que ya se inyecta `orderRef`.
`setdefault` no pisa una trama que lo fije a proposito.

**Efecto pendiente de decision: el STOP de Preservation ahora hereda `True`.** Es un cambio de
comportamiento sobre ordenes reales, no una normalizacion. Un `STP LMT` habilitado fuera de rueda
puede dispararse contra un spike de pre-market con libro fino y ejecutar mal; deshabilitado, no cubre
una caida que arranque de madrugada. Si se decide volver al comportamiento anterior, la rama
`PRESERV` de `build_trama_sell()` fija `outsideRTH: False` explicito y el `setdefault` no lo toca.

### Lo que falta antes de sacar el DRY-RUN

- ~~**Ventana 9-16h**~~ — **RESUELTO 2026-08-31** (§ "La ventana deja de estar en duro"). La franja
  pasó a `parameters.preservation.ventana`; Crypto quedó en `[0, 24]` con 12 revisiones/día (cada 2h)
  y Stock sin cambio de comportamiento.
- ~~**La rama EXIT cancela en el broker aunque el vehículo esté en DRY-RUN**~~ — **RESUELTO 2026-11-14**
  (§ "El EXIT respeta el DRY-RUN y tiene histéresis"). Texto original: `_preservation_run_vehiculo()`
  llama a `DataHub.preservation_cancel_order()` en las líneas 1021-1050, y `is_live` recién se calcula
  en la 1171. Un DRY-RUN que por definición no debe tocar nada cancelaría una orden real. Hoy no
  dispara — la rama necesita un símbolo con `order_id` en `deploy/tmp/preservation_state.json` y ese
  archivo solo tiene los `_last_run_*` —, pero **se abre en la primera corrida que persista un STOP**,
  que es exactamente el momento en que se sale del DRY-RUN. Anotado el 2026-08-31 para resolverlo
  aparte: el arreglo es chico pero mueve el orden de un método bajo observación en producción, y no
  se quiso mezclar con el cambio de ventana. → BACKLOG #84.
- ~~**`resolve_unconfirmed_orders()` solo consulta IB**~~ — **RESUELTO 2026-09-07**
  (§ "Una orden Binance sin confirmar bloqueaba el símbolo para siempre"). Binance implementa el mismo
  `get_preservation_stops()` que IB, el método recibe `client` y `vehiculo`, y `Agente_SyncOrders` lo
  llama en las dos ramas. El disparo se cruza contra `json_detalle.resultado.stop_final`, no contra
  `price / 0.99`.
- ~~**`price == stopPrice`**~~ — **RESUELTO 2026-09-07** (§ "El stop de Crypto no protegía"). La holgura
  es `stop_limit_pct` de `parameters.preservation`, con guarda de un tick en Crypto. Stock quedó sobre
  el mismo parámetro con el default 0.01, sin cambio de comportamiento.
- **Colateral del préstamo** — Crypto tiene bloques `loan`/`ltv`. Un `STOP_LOSS_LIMIT` sobre saldo
  comprometido como colateral lo rechaza Binance. Sin verificar contra `crypto_wallet_free()`.
- **Contexto Claude vacío** — `select_preservation_context()` lee `market`, donde no hay símbolos
  Crypto (0 de 25). Consenso, `inst_score` y 13F llegan `N/D`: degrada bien, pero afina a ciegas.
- **`int(qty)` en la auditoría** (`qty_protegida`, `append_order_audit_log`) — 0.0104 BTC se
  registra como `0`. No afecta la orden, sí el histórico.

### El EXIT respeta el DRY-RUN y tiene histéresis (2026-11-14)

**Guarda de simulación (BACKLOG #84).** Con `_preservation_dry_run` en True la rama EXIT ya no llama
a `preservation_cancel_order()`: loguea `[DRY-RUN] [EXIT] … cancelaria la orden N` y sigue, **sin
tocar `preservation_state`**. Era lo que impedía decidir la salida del DRY-RUN.

**Histéresis.** Entrar exige `roi >= roi_minimo` y `unrealizedpnl >= gainInversion`; el EXIT usaba
esos mismos dos umbrales, así que una posición que oscila alrededor cancelaba y recreaba el STOP en
cada cruce — y lo cancelaba **justo cuando el precio cae hacia él**: el ROI de la posición entera
(diluido por los lotes en pérdida) puede cruzar `roi_minimo` antes de que el precio toque el stop.

Hoy un STOP vivo se cancela solo cuando el ROI cae bajo `roi_minimo × histeresis_salida` **o** la
ganancia bajo `gainInversion × histeresis_salida`. En la banda intermedia el STOP **queda como
está**: ni se cancela ni se sube (tag de descarte `banda`). `histeresis_salida` se lee de
`parameters.preservation`, default **0,5**; `1.0` devuelve el comportamiento anterior. Solo aplica
a símbolos con `order_id` en el estado — sin orden viva no hay nada que conservar.

**Punto de atención — el 0,5 no está calibrado.** Nunca hubo un STOP real cruzando el umbral contra
el que medirlo (DRY-RUN en los dos vehículos). Se revisa con las primeras órdenes reales.

### En DRY-RUN no se consulta a Claude (2026-11-14)

La consulta quedó detrás de `not self._preservation_dry_run`. Claude solo puede **subir** un stop,
y en DRY-RUN ese stop no se envía: la respuesta no cambia nada que salga del sistema. Además, sin
`order_id` persistido la condición `stop_final > stop_anterior or not order_id_prev` es siempre
verdadera, así que **cada corrida** de cada símbolo que pasaba los gates volvía a consultar.

Medido sobre `symbol_decision_history` desde el 2026-09-01: **259 consultas** (BTCUSDT 97,
SOLUSDT 93, BNBUSDT 51, PBR 12, CIG 3, SWK 3) y **ninguna orden**. Lo caro no es el token sino
`_build_preservation_context`.

**Costo declarado:** el stop que muestra la línea `[DRY-RUN]` es el de **reglas**, sin el ajuste de
Claude — la línea lo dice (`stop de reglas, sin Claude`). El DRY-RUN deja de mostrar lo que Claude
habría hecho; al pasar a real, el stop puede salir más alto que el simulado (nunca más bajo, y
siempre capado por `stop_max`). Tampoco se escriben filas `CLAUDE` de Preservation mientras dure.

### Un solo interruptor: `parameters.preservation.modo` (2026-11-14)

Había tres y uno solo mandaba:

| Interruptor | Valor | Qué hacía |
|---|---|---|
| `AgentManager._preservation_dry_run` | `True` | El único leído. Fijo en el código y común a los dos vehículos |
| `DashBot._preservation_dry_run` | `False` | Muerto: nadie lo leía, y decía lo contrario del anterior |
| `DataHub.preservation_live_enabled` | `True` | Nada lo cambiaba. Su comentario citaba `_preservation_live_symbols`, que nunca existió |

Hoy la simulación la decide **`modo` dentro de `parameters.preservation`, por vehículo**: solo el
valor `"real"` envía al broker; sin la clave o con cualquier otro valor se simula, así que un
error de tipeo no habilita órdenes. Las tres guardas (EXIT, consulta a Claude, envío del stop)
leen ese único valor. La línea `config cargada` del log termina en `modo=SIMULACION` o `modo=REAL`.
Las menciones a `_preservation_dry_run` de las secciones anteriores describen el código de su fecha.

**Hoy ninguna de las dos sesiones trae la clave → los dos vehículos siguen simulando**, igual que antes.

`preservation_live_enabled` se borró junto con sus dos guardas en `preservation_send_order` /
`preservation_cancel_order`: GainsCapture envía sus ventas por esas mismas funciones, así que
aprobar una propuesta suya dependía de un interruptor con nombre de Preservation.
(`preservation_send_order` se renombró a `send_order_sell` el 2026-11-14, por ese mismo motivo.)

**La lista blanca de símbolos se descartó** (decisión del usuario): sería una lista más para
mantener a mano en un módulo que ya maneja mucho. La salida de la simulación es por vehículo.

### Qué gatillaría hoy

Con `roi_minimo 0.18` y `gainInversion 20`, de las 12 posiciones Crypto vivas entra **una sola**:
BNBUSDT (+30,30 sobre 167,25 = **18,1%**). BTCUSDT (14,5%) y SOLUSDT (12,3%) quedan afuera por poco.
El bloque `preservation` de `sesion.parameters` para Crypto ya existía y está calibrado aparte del de
Stock: `atr_mult 2.5` (**2.0 desde el 2026-09-12**), `correccion_pct 0.12`, `proteccion_base 0.4`,
`revisiones_dia 12` (ver arriba).

**`categoriaActivo` no era bloqueador.** `_preservation_run_vehiculo()` nunca la consulta — el filtro
`IN ('I','S')` vive solo en este documento, nunca en el código. Ya estaba anotado en
[[plan-crypto-gainscapture]] § Etapa 0 y se confirma acá.

---

## Pendientes / preguntas abiertas

- [x] **`ClaudeAPIP`** — resuelto: key propia, `BDsystem.get_sesion_by_vehiculo("ClaudeAPIP")` (`Class_AgentManager.py:979`).
- [x] **Claude dice "no activar" con ROI > 10%** — resuelto por diseño: las reglas fijas son el piso.
      Claude solo puede **subir** el stop (`stop_final = max(stop_final, stop_claude)`), nunca cancelarlo.
- [ ] rsi_d/macd en tiempo real desde `booktrading.indicadores` — el campo se graba al momento de la
      transacción y puede estar desactualizado.
- [ ] ¿`Agente_SyncOrders` maneja órdenes STOP o solo BUY/SELL?
