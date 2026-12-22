# Agente_GainsCapture — Diseño

**Estado:** Implementado — este documento fue reescrito 2026-08-21 para reflejar el código
real (`Class_DashBot.py:_gains_capture_run`), que divergió del diseño original en el
mecanismo de venta y en el schema de decisión de Claude. Ver [[resultado-revision-opus-preservation-gainscapture]]
H1/H9/H10 para el detalle de la revisión que detectó las divergencias.
**Fecha diseño original:** 2026-06-03 — **Fecha ajuste a código real:** 2026-08-22
(orden ROI DESC de los lotes, umbrales lote-vs-clase, tope contra posición, semáforo único)
**Prioridad:** Alta (ítem 53 backlog) — bloqueado en AUTONOMO hasta resolver H5 (gate cruzado con Preservation)

**Ver también:**
- [[design-preservation.md]] — agente complementario (defensivo, protege ganancias)
- [[design-autonomo]] — con qué mandato vende este módulo dentro del modo autónomo
- [[analysis-agent-history-table.md]] — tabla unificada para aprender de ambos agentes

---

## Motivación y espíritu

Stocks volátiles como SKLZ, PLUG, CRNT, CHPT pueden hacer movimientos de +50% a +150%
en semanas para luego corregir fuertemente. Un trailing stop solo no alcanza para capturar
esas ganancias — hay que vender parcialmente en el camino antes de la corrección.

**SKLZ:** llegó a $20 (+79% ROI) y volvió a $9. Con el agente: hubiera vendido 25% a $16.77
(nivel 50%) y 50% más a $22.36 (nivel 100%). Ganancia asegurada en vez de ver la caída completa.

**Espíritu especulativo** — a diferencia de `Agente_ManagerPreservation` (defensivo, stocks
estables de dividendo), este agente opera sobre activos de crecimiento/volátiles aprovechando
su movimiento, no protegiéndose de él.

---

## Distinción de responsabilidades

| | `Agente_ManagerPreservation` | `Agente_GainsCapture` |
|---|---|---|
| Espíritu | **Defensivo** — proteger lo ganado | **Especulativo** — capturar upside |
| Activos | `I` (Infravalorado: dividendo, fundamentals sólidos) | `N` (Sin dividendos: growth/volátil) |
| Acción | Coloca STOP trailing | Vende parcialmente por escenario (25%/33%/100% de los LOTES en ganancia) |
| Trigger | ROI >= 10% | `min_roi` filtra **lotes** (calidad individual), `min_ganancia` filtra la **clase** (fricción de la orden) — ver "Umbrales" abajo |
| Claude decide | Dónde poner el stop | Si hay más recorrido o vender ahora |
| Nivel jerárquico | N3 — Decisiones | N3 — Decisiones |

**Nota sobre `categoriaActivo` en `market.table`:**
- `I` = **Infravalorado** — precio bajo vs dividendo/earnings → Preservation protege ganancias
- `S` = **Sobrevalorado** — precio alto vs fundamentals → Preservation también protege (ya está en cartera)
- `N` = **Sin dividendos** — growth/especulativo → GainsCapture vende parcialmente en escalones

**Aclaración:** `S` es "evitar entrada" (no comprar nuevas posiciones), pero si ya está en cartera en ganancia, Preservation aplica igual. La valuación no cambia que necesites proteger lo ganado.

**Falla resuelta 2026-08-25 — categorías degradadas.** Se observó a BTG (paga dividendo, `S`)
entrando al universo de GainsCapture. El gate `categ != "N"` estaba bien: el problema era el dato.
Los dos caminos que escriben `categoriaActivo` — `dividends_en_market_stock()` (en cartera) y
`sync_dividend_status_screener()` (ex-cartera) — la reescribían en cada corrida y la bajaban a `'N'`
cuando la descarga de dividendos de Yahoo venía vacía. Una descarga vacía ya no degrada la categoría:
solo se escribe si hay dato real, y `'N'` solo se asigna a símbolos que aún no tienen ninguna.
`trailingAnnualDividendRate == 0` sí escribe `'N'` — eso es un hallazgo, no un fallo de descarga.
Detalle en `ref-bd-columnas.md` § `market.categoriaActivo`. **Revertido el 2026-11-23:** el trailing en 0 ya no escribe `'N'`; si paga lo decide el historial (`_paga_dividendo`).

---

## Config en `sesion.parameters` — CÓDIGO REAL

Sección propia `"gains_capture"`, independiente de `"preservation"`, dentro de los
`parameters` de la sesión Stock en MySQL (no en un JSON de `tmp/`):

```json
{
  "gains_capture": {
    "min_roi": 0.20,
    "min_ganancia": 200.0
  }
}
```

- Si la clave `gains_capture` no está presente en `parameters` → agente deshabilitado sin error (SKIP, `_gains_capture_run` corta antes de evaluar símbolos).
- `min_roi`/`min_ganancia` se leen vía `DataHub.gains_config("Stock", "gains_capture")`, con fallback a los globales `MaxRoi`/`MinProfit` de `sesion.userapi` si el bloque existe pero no trae la clave. El bloque en sí sigue siendo obligatorio para que el agente corra.
- `rsi_violento` (opcional, 2026-11-14): RSI diario mínimo para consultar a Claude. Si no está, vale `GC_RSI_VIOLENTO` de `Class_DashBot.py` — **70 en Stock y en Crypto**. `0` lo apaga. Se lee directo del bloque, no por `gains_config()`, que comparten Oportunidades y `Agente_RoiVentas`. Ver "El movimiento violento es regla fija" abajo.
- **Ya no hay `modo` propio** (2026-08-22): GainsCapture usa `DataHub.modo_operacion`, el semáforo único del sistema — ver "Modos de operación" abajo. Un `"modo"` dejado en el JSON es ignorado.
- No hay `niveles` array ni `revisiones_dia`: el intervalo del agente es fijo, `@wait_rate(1800)` (cada 30 min), no configurable desde BD.
- **Cambio en BD toma efecto sin reiniciar** (2026-08-22): `load_vehiculo_params()` cachea `sesion.parameters` por vehículo con TTL de 60s. Antes quedaba cacheado hasta reiniciar el proceso.

### Umbrales — qué mide cada uno

`min_roi` y `min_ganancia` **no se aplican al mismo objeto** (corregido 2026-08-22, antes
ambos se evaluaban sobre el mejor lote suelto):

| Umbral | Se aplica a | Por qué |
|---|---|---|
| `min_roi` | **cada LOTE** | El ROI es una propiedad intrínseca de madurez del lote. Un lote con 30% de ROI es buen candidato tenga 5 o 500 acciones |
| `min_ganancia` | **la CLASE** (25%/33%/100%) | La clase es la orden que se ejecuta y la que paga comisión/impuesto/spread. Una ganancia de $27 no cubre la fricción aunque el símbolo entero acumule $200 |

**Bloque hermano `gains_oportunidades`** — mismo formato, distinto propósito: barrido
rutinario sobre toda la cartera (`csv_OptionSales_write`, `readCSV_sell`, `get_top_sell`),
con umbrales más bajos (`{"min_roi": 0.09, "min_ganancia": 90}` en Stock y Crypto).
`gains_capture` es el evento explosivo y puntual; `gains_oportunidades` es la rutina. Ambos
se leen con el mismo `DataHub.gains_config(vehiculo, bloque)`.

**Calibrado 2026-09-09 — `min_ganancia` de Stock baja de 200 a 150.** El hallazgo previo
queda confirmado: con `min_ganancia = 200` medido sobre la CLASE, GainsCapture en la
práctica solo podía proponer ventas "100%" — el techo histórico de una clase 25% en Stock
es $181 y el de una 33% es $147. El valor 200 se calibró cuando el piso medía el símbolo
entero y nunca se reajustó tras el cambio de objeto del 2026-08-22.

Medido antes de tocarlo (`oportunidadesbuysell`, 148 filas SELL de Stock, 58 de ellas en
2026 — la ventana vigente; el histórico completo solo como contraste):

| Qué se midió | Resultado |
|---|---|
| Candidatos vivos de Stock (`categoriaActivo='N'`) | 14 |
| Mueren en `min_roi=20%` (ningún lote maduro) | ~11 |
| Mueren en `min_ganancia` (ningún escenario paga la fricción) | ~3 |
| Ganancia por símbolo, 58 oportunidades de 2026 | p50 $91 · p75 $122 · p90 $177 · máx $275 |
| De esas 58, cuántas superan el piso vendiendo el símbolo entero | 200 → 6 (10%) · 150 → 9 (16%) |
| Cuántas lo superan con una clase 33% | 200 → 0 · 150 → 0 · haría falta bajar de ~80 |

Lo que 150 abre y lo que no: **abre el escenario "100%"** para unos pocos símbolos más —los
3 candidatos vivos que hoy sobreviven al ROI, y +3 oportunidades sobre 58 en la muestra de
2026— y **no abre la clase 33%**, que sigue por debajo del piso. Para que 33% sea proponible
el piso tendría que quedar bastante por debajo de 147, que es el máximo jamás observado y no
un valor típico. Eso queda pendiente y se decide con una venta real, no con otra pasada sobre
el histórico.

**El gate que hoy manda no es este.** De los 14 candidatos, 11 mueren en `min_roi` antes de
que `min_ganancia` llegue a evaluarse: bajar el piso de ganancia solo mueve la aguja para los
3 que ya pasaron el ROI. Si tras esta calibración GainsCapture sigue sin proponer, el
parámetro a revisar es `min_roi`, no `min_ganancia`. Los tres contadores de la línea CIERRE
existen justamente para poder responder esto sin instrumentar nada más.

Riesgo acotado: `modo_operacion = SUPERVISADO` — GainsCapture propone y espera autorización,
no ejecuta solo. El cambio toma efecto en ≤60s (TTL de `load_vehiculo_params`) y se confirma
en el log con `config cargada | min_roi=20% | min_gan=150.0 | modo=SUPERVISADO`. **Crypto
queda en 300, sin tocar.**

**Diseño original (obsoleto, no implementado así):** un array `niveles` de escalones ROI
(`{"roi": 0.50, "vender_pct": 0.25}`, ...) donde cada nivel se ejecutaba una sola vez y
`vender_pct` se aplicaba en cascada sobre la posición restante de IB. Este mecanismo
**no existe en el código** — fue reemplazado por el reparto por lotes descrito abajo.

---

## Mecanismo real de venta — reparto por LOTES, no por % de posición

`DataHub.maximiza_sell_lotes(list_gain, position, costobase)` reparte por **conteo de
lotes en ganancia**, no por cantidad de acciones ni por % de la posición corriente. Para
cada uno de tres escalones (25%, 33%≈1/3, 100%), un lote se incluye en el total del
escenario solo si `(lotes_incluidos + 1) / total_lotes_en_ganancia <= umbral`:

- **"25%"** solo es matemáticamente alcanzable con **≥4 lotes** en ganancia (1/4 ≤ 0.25).
- **"33%"** solo es alcanzable con **≥3 lotes** (1/3 ≤ 0.336).
- **"100%"** vende todos los lotes en ganancia — el símbolo puede tener 1 solo lote y ya
  cumple "100%".

**Confirmado con el usuario (2026-08-21) que esto es diseño intencional**, no un bug: el
espíritu siempre fue "vender 25%/33%/100% de los LOTES que tienen ganancia" para poder
operar también con lotes completos, no fraccionar acciones dentro de un lote. La
consecuencia — que "25%"/"33%" den 0 acciones con pocos lotes — es matemática, no un
error de cálculo (era el hallazgo H1 de la revisión Opus, reencuadrado tras esta
aclaración).

**Fix aplicado 2026-08-21** (`escenarios_disponibles` en `_gains_capture_run`): antes de
pedirle a Claude que elija escenario, el código calcula cuáles son alcanzables según
`len(list_gain)` del símbolo y solo esos se ofrecen — Claude ya no puede elegir "25%" en
un símbolo con 2 lotes y terminar en una venta de 0 acciones cancelada.

**Ejemplo real (cartera 2026-08-21, vía `AppTest/replay_maximiza_sell_lotes.py`):**
símbolos con 1-2 lotes en ganancia (BABA, UL, ...) solo reciben `["100%"]`; símbolos con
3 lotes (ABEV, RELX, PHYS) reciben `["33%", "100%"]`; símbolos con ≥4 lotes (DLR, PBR, ...)
reciben los tres escenarios.

**Orden de los lotes — ROI DESC (fix 2026-08-22).** `DataHub.lotesGain()` entregaba la
lista en orden cronológico: el contador `Nro.Lote` se reseteaba en cada vuelta, valía
siempre 1, y el `sorted()` posterior era un no-op. Consecuencia: las clases 25%/33% tomaban
los lotes **más antiguos**, no los de mejor rendimiento — lo contrario al objetivo de la
plataforma y a cómo está configurada la venta de lotes en IB. Ahora ordena por `roi` DESC y
`Nro.Lote` es un ranking 1..n. Mismo orden en `lotesGainLost()`, así la ventana fiscal
(Análisis) acumula en la misma secuencia con que se arman las clases; su columna `Clase`
marca hasta qué lote llega cada una, reusando `maximiza_sell_lotes()`.

**Tope contra la posición real (fix 2026-08-22).** Los lotes salen de `booktrading` y pueden
descuadrar contra el broker (splits, dividendos en acciones, ventas parciales). Dos guardas:
`lotesGain()` ahora descuenta lo ya vendido (`cantidad - sell`, antes usaba `cantidad` cruda
y lotes 100% vendidos se contaban enteros — CRNT, MPT, CNH, INTC), y `_gains_capture_run`
recorta `vender_qty` a `position` con la ganancia prorrateada; si tras el recorte cae bajo
`min_ganancia`, cancela y deja `CANCELLED` en `symbol_decision_history`. Esto **no** sustituye
el techo cruzado con Preservation (H5) — acota contra la posición, no contra lo ya
comprometido por el otro agente.

**Parametrizado por vehículo (2026-08-23).** `_gains_capture_run(vehiculo="Stock")` y
`Agente_GainsCapture` iterando `("Stock", "Crypto")` con chequeo de `DataHub.manager_sesion` por
vehículo. La `categoriaActivo` que abre el gate se resuelve una vez antes del loop en
`_gains_capture_categorias()`: Stock desde `market` (`load_symbols`), el resto desde
`inversion.categoriaActivo`, que ya viene en `positions` sin query extra. El loop además filtra
`get_info_symbols_gain()` por `vehiculo`, así los símbolos de otros vehículos no entran.

Un vehículo sin rama en `build_trama_sell()` —ver
`DataHub.gains_capture_vehiculos_trama`, hoy `("Stock", "Crypto")`— deja el candidato en el log como
`candidato en observacion` y corta **antes** de la evaluación Claude y antes de la propuesta por
Telegram. La trama se arma antes del gate de modo justamente para eso: proponer un `/ok_SYMBOL` que
después no puede ejecutarse sería peor que no proponer.

**Trama Crypto (2026-08-23).** LIMIT SELL GTC contra Binance, con `price` y `quantity` pasados por
`quantiza_precio`/`quantiza_qty`; sin `conid`, igual que la rama Crypto de
Preservation. **Desde el 2026-11-14 la trama Crypto sí lleva `intent`** y `place_OrderCrypto` lo
graba en `order_trader.intent` con los mismos literales que Stock (`MANUAL` desde la pantalla,
`GAINS`, `PRESERV`): hasta ese día toda orden de Crypto quedaba con el origen en NULL —272 filas—
y una venta aprobada por botón era indistinguible de una manual. En el mismo cambio el nombre se
unificó en **`GAINS`**: el envío grababa `GAINS` y los dos lectores que marcan `FILLED` en
`symbol_decision_history` buscaban `GAINS_CAPTURE`, así que no habrían reconocido la fila. No había
filas que migrar (ninguna orden de GainsCapture llegó a grabarse). `GAINS_CAPTURE` queda solo como
`recomendado` en `_TRAMA_SELL`, que entra al hash y no se toca. Desde el 2026-09-22 es literalmente la misma rama, ver [[design-preservation]] §
"Una sola trama de venta para los dos agentes". Los textos de precio usan
`DataHub.format_precio()`, que saca los
decimales del mismo `tickSize` — antes iban con `:.2f` y un par barato se leía `$0.00` en la
propuesta de Telegram.

**Saldo en spot y rescate de Earn (2026-08-23).** La cantidad a vender sale de los lotes de
`booktrading` y el tope duro sale de `position`: los dos miden posición contable, ninguno mide el
saldo *free* de spot. Si la cripto está en Earn Flexible (`LDADA`, `LDBTC`…) la orden se rechaza por
saldo aunque la posición exista.

La UI ya resolvía esto en `valida_wallet_spot()` (`pre_orden`, antes de ceder el control), pero es
una función anidada en la ventana Tk y atada a `messagebox` — inalcanzable desde un agente. El mismo
circuito ahora vive en el riel de órdenes, en la rama SELL de `place_OrderCrypto()`, simétrica a la
rama BUY que ya chequeaba USDT. Lo heredan GainsCapture, Preservation Crypto y Telegram de una vez:

1. `crypto_spot_asegura(symbol, qty)` — mide spot, y si falta redime de Earn Flexible el faltante
   (`productId` = `{ASSET}001`, p.ej. `ADA001`) y vuelve a medir.
2. Si aun así falta, la orden **se recorta** a lo disponible (cuantizado por `stepSize`) con aviso
   por Telegram. Si no queda nada, no se manda. La UI, en cambio, avisa con un popup y manda la
   orden igual — está bien ahí porque hay alguien leyendo el cartel.

`crypto_earn_rescate()` pasó a devolver `True`/`False` y a loguear en vez de abrir un `messagebox`:
ahora corre en hilo de agente, donde una ventana modal no corresponde. La UI no pierde el aviso,
porque `valida_wallet_spot()` muestra el suyo al volver a medir.

**Precisión del amount (2026-08-23).** El faltante sale de una resta de floats (`qty - libre`) y
arrastra la basura binaria: `0.0016194699999999998`. Binance acepta 8 decimales y devuelve
`-1102 "Mandatory parameter 'amount' ... malformed"`, con lo cual el rescate falla, el spot sigue
sin saldo y `place_OrderCrypto` termina en `No Submit`. Se redondea dentro de
`crypto_earn_rescate()` — único punto por donde pasan todos los rescates — con `math.ceil` a 8
decimales y se manda como string `f"{amount:.8f}"`. Hacia arriba a propósito: rescatar un satoshi
de menos deja la orden sin entrar.

**Rechazo del broker sin excepción (2026-08-23).** `place_OrderCrypto` devuelve `{}, {}, {}` ante un
rechazo, que vuelve como `{"values": {}, "status": "No Submit"}` — sin excepción. El código marcaba
igual `estado="escalon_pendiente"`, que **no expira** (a diferencia de `pendiente_autorizacion`, que
se vence solo), así que el símbolo quedaba parkeado para siempre esperando un fill
inexistente. Ahora, si no hay `order_id`, se loguea, se avisa por Telegram y se deja el estado
intacto para reintentar. En el handler `/ok_SYMBOL` la propuesta sigue pendiente y se puede
reintentar. Aplica a los dos vehículos.

**Granularidad de qty y precio por vehículo (2026-08-23).** `vender_qty`, `_pos` y `lmt_price`
dejaron de usar `int()` y `round(…, 2)` en duro: pasan por `DataHub.quantiza_qty()` y
`DataHub.quantiza_precio()`, que truncan a `stepSize`/`tickSize` en Crypto y reproducen exactamente
la cuenta anterior en el resto. La granularidad sale de un único local `gc_vehiculo`, hoy fijo en
`"Stock"` — la Etapa 3 del [[plan-crypto-gainscapture]] lo convierte en parámetro del método. Sin
ese cambio la aritmética de este agente es la misma de siempre.

**Visible en el panel de TradingView (2026-08-22).** `_abrir_tradingview()` arma el bloque
"Venta por clase" llamando a `maximiza_sell_lotes()` con lo que ya está cacheado en
`self.info[symbol]["sell"]` (`list_gain`, `position`, `costobase`) — sin query extra a
`booktrading`, y con el `list_gain` ya capeado por `disponible`. Muestra por clase: lotes,
cantidad, profit, ROI y la posición resultante (`pos avgCost` / `pos position`), que hasta
ahora se calculaba y no se veía en ninguna pantalla. Es una **foto** del momento en que se
abrió la ventana: el panel refresca `last` cada poll pero las clases no se recalculan.

`Agente_ManagerPreservation` sigue corriendo en paralelo sobre el mismo símbolo si tiene
ganancia >= 10%, pero como `categoriaActivo='N'`, su STOP es más amplio (ATR × 2.5). Los
dos agentes conviven — **sin gate cruzado** (ver H5 en [[resultado-revision-opus-preservation-gainscapture]],
sigue bloqueado).

---

## Validación técnica por Claude antes de cada nivel

Antes de colocar la orden LMT, Claude evalúa si hay momentum restante o si el activo
está sobrecomprado. Puede **postergar** la ejecución al próximo ciclo si las condiciones
son favorables para continuar subiendo.

### El movimiento violento es regla fija, no criterio de Claude (2026-11-14)

**Cambio de enfoque:** hasta hoy la "violencia" del movimiento la juzgaba Claude solo, a partir
del RSI y las EMAs del prompt. Hoy hay un piso fijo **antes** de consultarlo: si el RSI diario
(`datos_tecnicos["diaria"]["rsi"]`, el que la app ya calcula) está bajo `rsi_violento`, no se le
pregunta y el símbolo se cuenta en el `CIERRE` como `sin movimiento violento`. Sobre el piso,
Claude sigue decidiendo vender/esperar y la clase — **conserva el veto**.

Motivo: el mandato del módulo es el pico, y `min_roi` mide ganancia acumulada desde la compra,
no un pico. Y Claude se contradecía con el mismo dato: FIRY el 23-09 con RSI 79 recibió
**29 "esperar" y 2 "vender"**; el 30-10, 02-11 y 03-11 dijo "vender" con RSI 60, 61 y 56.

Medido con `AppTest/diag_gc_violento.py` sobre los **18 símbolos `'N'` de Stock** con historia
de cartera, cierres diarios del 2026-01-01 al 2026-11-13 (3.735 días-símbolo). Retorno a 20
ruedas desde el **primer día** de cada tramo que cumple la regla:

| Regla | Tramos | Símbolos | Mediana a 20 r | % abajo | Peor cierre en 20 r (mediana) |
|---|---|---|---|---|---|
| un día cualquiera | — | 18 | −3,7% | 59% | −10,4% |
| RSI ≥ 65 | 80 | 16 | −9,2% | 70% | −13,0% |
| **RSI ≥ 70** | **49** | **14** | **−14,2%** | **72%** | **−17,2%** |
| RSI ≥ 75 | 18 | 8 | −10,7% | 71% | −13,8% |
| RSI ≥ 80 | 3 | 2 | +4,2% | 33% | −0,2% |
| precio ≥ EMA20 + 2 ATR | 83 | 17 | −6,6% | 71% | −11,6% |
| subió ≥ 3 ATR en 5 ruedas | 43 | 15 | −4,8% | 65% | −10,4% |

El estiramiento sobre la EMA20 no agrega nada al RSI: 48 de los 49 tramos de RSI ≥ 70 también
cumplen los 2 ATR. Subir el piso a 75 u 80 no mejora y deja la regla sin muestra.

**Crypto lleva el mismo 70**, medido aparte (`AppTest/diag_gc_violento_crypto.py`): los **25 pares
`'N'` de `inversion`**, klines diarias de Binance, misma ventana (7.007 días-par), retorno a 20 días:

| Regla | Tramos | Pares | Mediana a 20 d | % abajo | Peor cierre en 20 d (mediana) |
|---|---|---|---|---|---|
| un día cualquiera | — | 24 | −2,7% | 61% | −8,0% |
| RSI ≥ 65 | 142 | 24 | −3,3% | 64% | −10,1% |
| **RSI ≥ 70** | **70** | **21** | **−8,3%** | **67%** | **−14,6%** |
| RSI ≥ 75 | 34 | 18 | −9,7% | 62% | −15,7% |
| RSI ≥ 80 | 23 | 15 | −5,1% | 65% | −8,2% |
| precio ≥ EMA20 + 2 ATR | 100 | 24 | −8,4% | 67% | −13,5% |

La ventaja es **menor que en Stock y no es pareja entre pares**: tras un RSI ≥ 70 los grandes no
caen (BTC +3,3%, SOL +3,4%, BNB +0,1%) y VET, VTHO y DOT suben; la caída está en los chicos
(ICP −16,9%, CGPT −15,8%, PENGU −20,1%). Un solo corte para todos es una simplificación declarada.

**Puntos de atención:**

- **Un solo año y bajista para este universo** — el día cualquiera ya pierde 3,7% a 20 ruedas.
  La regla separa (−14,2% contra −3,7%), pero no está probada en un año alcista.
- **La ventaja está en el primer día del tramo.** Contando todos los días con RSI ≥ 70 la
  mediana baja a −8,7%. El agente no distingue primer día de tercero.
- **La medición usa el cierre del día; el agente lee el RSI durante la rueda.**
- **En Crypto hoy no cambia nada en la práctica:** el vehículo viene descartando todo por
  `min_roi` (30%) antes de llegar a Claude. El piso queda puesto para cuando haya candidatos.
- **Sin RSI no se consulta** (fail-closed), igual que bajo el piso.
- La guarda va **después** del bloque de pendientes: una propuesta viva no se retira porque el
  RSI afloje; vence por su TTL.
- **Abierto:** si sobre el piso Claude debe seguir pudiendo decir "esperar". La tabla de señales
  de abajo es la del diseño original y describe ese criterio de Claude, no la regla.

**Señales evaluadas (DataHub tiempo real):**

| Señal | "Esperar más" | "Ejecutar ahora" |
|---|---|---|
| RSI diario | < 65 (momentum intacto) | > 75 (sobrecomprado) |
| RSI semanal | < 65 | > 72 |
| Precio vs EMA50 diaria | Acelerando por encima | Tocando o debajo |
| Precio vs EMA200 diaria | Lejos por encima | Cerca o debajo |

**Respuesta Claude (JSON) — CÓDIGO REAL** (`_gains_capture_claude_eval`):
```json
{"accion": "vender", "escenario": "33%", "razon": "RSI_d=78 sobrecomprado, señal de toma de ganancias"}
```

- `escenario` está restringido en el prompt/enum a los valores de `escenarios_disponibles`
  (solo los alcanzables por conteo de lotes, ver arriba) — no siempre las 3 opciones.
- `accion: "esperar"` → símbolo omitido en este ciclo. **Reversión 2026-11-14:** antes se
  re-evaluaba en el próximo turno "sin guardar estado especial"; hoy el "esperar" se memoriza
  en `gains_capture_state[symbol]["espera"] = {ts, roi, clases}` y a Claude se le vuelve a
  preguntar solo cuando cambia lo que tiene para decidir: otras clases disponibles, el ROI de
  referencia se movió `GC_ESPERA_ROI` (1 punto) o pasaron `GC_ESPERA_TTL` (4 h). Un turno sin
  evaluación (sin clave o fallo de la API) **no** se memoriza. Un "vender" borra la marca.
- **No se consulta a Claude fuera de la sesión regular** (`DataHub.mercado_abierto(vehiculo,
  con_horario=True)`, 09:30–16:00 NY). Crypto es 24x7 y no lo afecta. La guarda va **después**
  del bloque de pendientes: una propuesta viva se sigue refrescando y venciendo con el mercado
  cerrado. Motivo medido sobre `agentes_venta.log` (07-09 al 14-11): **425 "esperar" de FIRY,
  320 con el mercado cerrado**; de los 105 restantes el ROI se mueve 0,5 puntos de mediana entre
  turnos (p90 2,1), y con 1 punto / 4 h quedan **42 consultas**. Punto de atención: el umbral
  está calibrado solo con FIRY — Crypto no tiene muestra — y `mercado_abierto` no conoce feriados.
  Efecto en `symbol_decision_history`: `veces` de la fila `CLAUDE` pasa a contar consultas
  reales, no turnos del agente.
- **Claude falla o no responde → el código NO ejecuta con fallback a reglas.** Es
  fail-closed: `if not claude_result or claude_result.get("accion") != "vender": continue`
  (SKIP, se loguea el motivo). Esto es lo opuesto al diseño original ("ejecuta igual
  usando solo la regla de nivel ROI") — más conservador, decisión de facto no revisada
  explícitamente con el usuario, dejar constancia por si se quiere cambiar.
- El campo `"urgencia"` del diseño original no se usa en el schema real (queda en el
  ejemplo del audit log más abajo por herencia del diseño, pero `_gains_capture_claude_eval`
  no lo pide ni lo recibe). **2026-08-23:** se sacó de la traza `CLAUDE` de
  `symbol_decision_history`, donde siempre escribía `urgencia=None`.
- La traza `CLAUDE` lleva la decisión en la columna `mensaje`, no en `json_contexto`: el panel
  Symbol Events muestra `Última, Veces, agente, tag, mensaje`, así que un mensaje que no se
  explique solo es una fila inútil. Formato:
  `vender | clase 25% | ROI 28.3% | RSI_d 80.4 — <razón de Claude, 160 chars>`.
  El `json_contexto` sigue guardando lo mismo con más precisión (`roi` 4 decimales,
  `razon` 300 chars) para consulta por SQL.

---

## La traza cuenta repeticiones en vez de repetirse (2026-08-31)

En `SUPERVISADO` el agente propone por Telegram y espera autorización, así que **vuelve a
recomendar lo mismo en cada turno**. Con una fila por turno la tabla medía la frecuencia del
agente, no lo que pasó: de las 64 filas acumuladas, 16 eran "vender clase 100%" sobre ADAUSDT
del mismo día, entre las 11:54 y las 20:27.

`insert_symbol_decision_history(..., dedup_key=...)` colapsa la repetición: `veces` cuenta,
`primera_vez` abre la corrida y `timestamp` se corre hasta el último turno. Consolidando lo ya
cargado, **64 filas quedaron en 9**.

**El `mensaje` no puede ser la clave** — trae el ROI del momento y la prosa de Claude, que
cambian siempre. La arma el que llama con la parte estable de la decisión: `accion|escenario`
para GainsCapture (`vender|100%`), `stop|urgencia` para Preservation. Sirve además de control:
BTCUSDT no quedó en una fila sino en cuatro, porque Claude fue cambiando de escenario
(25% → 33% → 25% → 100%). Eso es señal, no ruido.

Los tags de acción real (`ENVIADA`, `MODIFICADA`, `FILLED`, `CANCELLED`, `EXIT`) **no pasan
`dedup_key`**: cada orden es un hecho único y agruparlas lo perdería.

### Qué cierra una corrida

Solo colapsa repeticiones **consecutivas**, contra la última fila de ese `(symbol, agente)`.
Así `veces=16` significa "16 veces seguidas lo mismo", no "16 veces en la historia", y la línea
de tiempo del panel se sigue leyendo en orden.

**Una orden nueva en `order_trader` también cierra la corrida, la haya emitido el agente o no.**
El corte no puede depender de que el agente escriba su propio `ENVIADA`: BTG se vendió a mano el
25/08 (`intent='MANUAL'`) mientras GainsCapture recomendaba vender, y sin ese chequeo la fecha
"hasta" se seguiría estirando por encima de una decisión ya tomada — el panel mostraría como
pendiente algo que el usuario ya resolvió. `order_trader` es donde queda la acción venga del
agente, de la autorización por Telegram o del broker, así que el corte se mide ahí.

Por eso la llamada pasa `account`: filtra por `idx_account_symbol` y respeta la regla
account-first.

### Lo que esto dejó ver

La consolidación es también un instrumento de medición. Sobre los datos de agosto:

| | |
|---|---|
| Filas con tag distinto de `CLAUDE` | **0** — la tabla registra la opinión, nunca el resultado |
| Filas con `order_trader_id` | **0 de 64** — no hay forma de unir una recomendación con su orden |
| `order_trader.json_audit_log` poblados | **0 de 50** órdenes de agosto |

ADAUSDT es el caso testigo: 16 propuestas de vender el 100% con remanente a 0,4869, ninguna
ejecutada, y la posición hoy en **−542 USD**. El contador no arregla eso, pero lo hace visible
en una fila en vez de repartirlo en dieciséis.

Las dos filas nulas de la tabla son la misma cosa vista por sus dos puntas: **no hay puente entre
una recomendación y la orden que produjo**. Se ve qué propuso Claude y se ve qué se ejecutó, pero
nada dice que lo segundo salga de lo primero — y sin eso no se puede medir la tasa de acierto de los
módulos de venta, que es el dato con el que se calibra el modo autónomo (BACKLOG #85, que desde el
2026-12-22 absorbió el #83). Queda anotado
el 2026-08-31 para pensarlo, no resuelto: → **BACKLOG #85**. El contador reduce el ruido de la tabla,
no toca el puente.

**Nota de consolidación retroactiva:** el backfill se corrió antes de agregar el corte por
orden, así que ADAUSDT (16 ×) y SOLUSDT (15 ×) quedaron agrupados por encima de un BUY del
23/08. Con la regla vigente serían dos filas cada uno. Las filas originales ya no existen; es
histórico y no se recupera.

### El desenlace de la propuesta (2026-11-14)

Las dos filas nulas de arriba seguían nulas en noviembre: la tabla tenía solo `CLAUDE`. Aprobar,
diferir o dejar vencer una propuesta **solo escribía una línea en el log**, que se borra cada dos
días, así que no se podía contar cuántas propuestas se aprobaron ni cuáles se dejaron pasar.

`_gains_capture_registrar_respuesta()` escribe una fila por desenlace, **sin `dedup_key`** — cada
uno es un hecho único y además cierra la corrida de la recomendación: el `CLAUDE` siguiente abre
fila nueva.

| Qué pasó | `tag` | `json_contexto.respuesta` |
|---|---|---|
| Ejecutar, el broker aceptó | `ENVIADA` | `aprobada` — con `order_trader_id` real |
| Ejecutar, el broker no devolvió `order_id` | `CANCELLED` | `aprobada_rechazada_broker` |
| Ejecutar, frenada por el gate H5 | `CANCELLED` | `aprobada_bloqueada` |
| Diferir | `CANCELLED` | `diferida` |
| Venció por TTL, o la clase dejó de calificar | `CANCELLED` | `vencida` |

No se agregó ningún valor al enum: `CANCELLED` ya existía y la respuesta se distingue por
`json_contexto.respuesta`, que es lo que hay que agrupar para medir.

`order_trader_id` sale de `get_order_trader_id(account, clientOrderId)`, que devuelve el `MIN(id)`
— la fila que escribe el envío es la primera. Es el primer camino que llena la columna.

**Punto de atención — `symbol` es `varchar(10)`.** `AIGENSYNUSDT` tiene 12 caracteres: cualquier
fila de ese par, incluida la `CLAUDE`, no entra en la columna (sin verificar si MySQL la rechaza
o la trunca). No se tocó.

---

## Tipo de orden — LIMIT fijo

`precio_lmt = last × 0.995` (0.5% bajo precio actual).  
Ejecuta rápido en mercado activo sin regalar precio. No se usan órdenes MKT.

---

## Gate cruzado con Preservation (2026-08-29)

Preservation coloca un STOP y GainsCapture una LMT SELL. Cada uno decide con su propio JSON de
estado y ninguno ve las órdenes del otro, así que entre los dos podían comprometer hasta el **133%**
de las acciones en ganancia de un mismo símbolo. Era H5 en
[[resultado-revision-opus-preservation-gainscapture]], el último bloqueante de este agente.

### La regla

Antes de mandar una orden, los dos agentes exigen:

```
qty_propuesta + qty_comprometida <= position
```

`qty_comprometida` la calcula `DataHub.qty_comprometida_sell(account, vehiculo, symbol, ...)`
(`Class_customer.py`): suma la `quantity` de las órdenes **SELL vivas** de ese símbolo.

**La misma regla para las ventas sin agente (2026-12-05, `50007a2`).** `place_OrderStock` la aplica a la
venta manual, a la aprobada por Telegram y a la de la IA, que no tenían gate. A PRESERV y GAINS les exige solo
`qty <= position`, porque ya pasaron el suyo. Detalle en [[ref-oportunidades]] § "Ninguna SELL de Stock sale
sin posición que la cubra".

### Por qué `order_trader` y no el broker

Es la única vista que ya unifica IB y Binance, y **conserva las GTC de días anteriores** — la API de
IB devuelve solo actividad del día, así que un STOP colocado el martes sería invisible el jueves.
Es la misma fuente que alimenta la ventana "Lista de Órdenes".

Esa decisión pone una condición encima: si el gate lee `order_trader`, la tabla tiene que ser el
censo **completo** de lo comprometido. Una orden viva que no esté ahí es invisible.

**El riesgo asumido:** el gate vale lo que valga `order_trader.status`. Un FILLED que no se
sincronizó cuenta como vivo y el gate bloquea de más. Es el fallo conservador y se prefiere sobre
comprometer de más; queda atado al pendiente de `Agente_SyncOrders` → FILLED.

**Un hueco que sí había que cerrar (2026-08-29).** Preservation manda el STOP a IB **antes** de
escribir la fila, y cuando el `order_id` no volvía no escribía nada: el STOP quedaba vivo en el
broker e invisible para el gate, posiblemente por días. Un fantasma. Se resolvió con la columna
`order_trader.sync_broker`: la fila se escribe igual, marcada `SIN_CONFIRMAR`, y cuenta como
comprometida hasta que el broker la confirme o la descarte. El detalle vive en
[[design-preservation]] § "Gate cruzado con GainsCapture" — el fantasma lo genera Preservation.

### Por qué NO se usó OCA

Se evaluó y se descartó por dos razones independientes:

1. **Timing.** OCA enlaza órdenes *ya enviadas*; el sobrecompromiso ocurre *antes* de cualquier
   fill. Además OCA cancela la hermana **entera**, así que un fill parcial de GainsCapture mataría
   un STOP que protege otros lotes. `ocaType 2/3` (reducir en vez de cancelar) lo resolvería, pero
   la CP Web API de IB solo expone `isSingleGroup`, sin control fino.
2. **Binance no tiene OCA.** El camino nacería asimétrico y rompería el principio broker-agnóstico.

### Las dos puertas de GainsCapture

El agente emite por dos lados y el gate está en los dos:

| Puerta | Comportamiento | Por qué |
|---|---|---|
| El loop (propuesta) | **Recorta** a lo disponible y prorratea la ganancia; si queda bajo `min_ganancia` no propone y registra CANCELLED en el historial | Está armando la propuesta y puede ajustarla |
| `_gains_capture_aprobar()` (botón "Ejecutar" de Telegram) | **Rechaza** y explica por qué | La cantidad ya está fijada y aprobada; recortarla en silencio sería mandar algo distinto de lo aprobado |

La segunda es la crítica: entre la propuesta y el click pueden pasar horas, y Preservation pudo
colocar su STOP en el medio. El chequeo del loop describe el estado de entonces, no el de ahora. Por
eso la propuesta persiste `position` en el dict pendiente — la revalidación necesita contra qué
comparar.

### La venta no toca el STOP de Preservation (2026-11-14)

Los dos conviven: el STOP protege una parte y GainsCapture vende otra. Dos defectos del registro de
la venta rompían eso, en la puerta automática y en la de aprobación:

| Defecto | Qué pasaba | Hoy |
|---|---|---|
| `insert_preservation_order` marcaba `Cancelled` los STOP activos del símbolo | Solo en `order_trader` — al broker no se le cancelaba nada. El STOP seguía vivo y **el gate dejaba de verlo** | GainsCapture lo llama con `cancelar_previas=False`: solo guarda `json_detalle` |
| Segundo `insert_order_trader` tras el envío | `place_OrderStock` / `place_OrderCrypto` ya escriben la fila con `id_order`, `status` e `intent`. La segunda quedaba sin `id_order` ni `status`: muerta, ni el sync la actualiza | Se eliminó: una fila por orden |

Era latente: al corregirlo no había ninguna fila `intent='GAINS'` en `order_trader` — nunca se envió
una venta de GainsCapture. Sin probar en vivo.

**Preservation tenía el mismo doble insert — cerrado el mismo día** (`Class_AgentManager.py`, las
filas 724 y 728 de julio sin `id_order`). Se eliminó el insert de la rama con `order_id`; la rama
`SIN_CONFIRMAR` conserva el suyo, porque ahí `place_Order*` no llegó a escribir fila.

`preservation_send_order` pasó a llamarse **`send_order_sell`**: la usan los dos módulos y envía la
trama de `build_trama_sell`.

**Los STOP de Crypto quedan fuera de la limpieza de `order_trader`.** `place_OrderCrypto` guarda el
tipo de Binance (`STOP_LOSS_LIMIT`) y la limpieza solo protegía `orderType LIKE 'STP%'`. La fila
duplicada, que sí decía `STP LMT`, era lo único que sobrevivía a los 7 días; sin ella el STOP vivo
desaparecía de la tabla y del gate. Hoy `cleanup_order_trader_eod` y `get_stale_pending_orders`
excluyen también `STOP%`.

**`place_OrderCrypto` no le pasaba `stopPrice` a `get_new_order` — corregido el mismo día.** La
trama lo traía y el método lo aceptaba, pero la llamada lo omitía: un `STOP_LOSS_LIMIT` sin disparo
lo rechaza Binance, así que Preservation de Crypto en `modo=real` no habría podido poner su stop.
El disparo es `stop_final` y el límite `stop_final * (1 - stop_limit_pct)`, con `stop_limit_pct` de
`parameters.preservation` (default 0,01). Sin probar en vivo.

### Preservation excluye su propio STOP

`excluir_order_id` deja fuera la orden propia: Preservation **modifica** su STOP vigente en vez de
agregar uno nuevo, así que contarlo sería bloquearse a sí mismo y no volver a subir el stop nunca.
Se compara contra `id_order` y `clientOrderId` porque el id guardado en el estado puede venir de
cualquiera de los dos.

### Crypto

El gate aplica a Crypto desde el día uno, aunque Preservation/Crypto siga fuera del loop por H6.
Verificado contra la BD real: `inversion.ticket` y `order_trader.symbol` usan el mismo formato
(`BNBUSDT`), la cuenta es `B0000001` en ambas, y Binance normaliza `NEW` y `PARTIALLY_FILLED` a
`Submitted`, que el filtro de órdenes vivas ya contempla.

**Un detalle que solo aparece en Crypto:** el remanente disponible se cuantiza antes de usarlo.
`position` viene cuantizada pero `qty_comprometida` sale cruda de `order_trader`, así que la resta
cae fuera del `stepSize` (`0.281 - 0.105 = 0.17600000000000005`) y Binance rechaza esa cantidad. En
Stock no se nota porque `quantiza_qty` hace `int()`.

**Commits:** `f623ebf`, `d88a5d7`, `6252784`, `03916e7`, `9ad0ccd`.

---

## Modos de operación — CÓDIGO REAL

**Vocabulario real** (distinto al del diseño original `automatico`/`autorizado`):
`AUTONOMO` / `SUPERVISADO` / `OBSERVACION`. La lógica es **fail-closed**: solo
`gc_modo == "AUTONOMO"` ejecuta en vivo; cualquier otro valor, incluido uno no
reconocido, pide confirmación por Telegram (fix 2026-08-21, antes era fail-open por un
`in ("OBSERVACION","SUPERVISADO")` que dejaba pasar valores no listados).

**Semáforo único (2026-08-22).** El interruptor propio `DataHub.gains_capture_modo` y su
botón `📈 GC:{modo}` — agregados el 2026-08-21 como respuesta a H9 — **fueron eliminados**.
GainsCapture vuelve a usar `DataHub.modo_operacion` (`Class_DashBot.py:897`), el mismo
semáforo que `Agente_ClaudeIA`, con un solo botón en `DashMain.py`
(`_toggle_modo_operacion`). El motivo del cambio no es el de H9: GainsCapture **siempre
notifica por Telegram**, nunca ejecuta solo sin dejar rastro, así que silenciarlo con un
switch propio solo servía para perder oportunidades. Un `"modo"` que haya quedado en el
bloque `gains_capture` de BD es ignorado.

**Implementación real:**
- `DataHub.modo_operacion` (class var), leída de `sesion.parameters["agente_ia"]["modo"]`,
  default `"OBSERVACION"` (`Class_DashBot.py:154`, `DashMain.py:2261`).
- El botón la actualiza en caliente. `min_roi`/`min_ganancia` también toman efecto en
  caliente desde 2026-08-22 (TTL 60s de `load_vehiculo_params`).
- `tmp/gains_capture_config.json` no existe ni se usa.

**Modo `AUTONOMO`** (sin presencia del usuario, actualmente deshabilitado en UI):
1. Claude valida técnicos → decide `accion: "vender"`
2. LMT enviada a IB directamente
3. Alert Telegram informativo posterior (`DataHub.add_alert(..., telegram=True)`)

**Modo `SUPERVISADO`/`OBSERVACION`/cualquier otro** (pide confirmación):
1. Claude valida técnicos → prepara la propuesta
2. Telegram envía propuesta:
   ```
   📈 GainsCapture — PBR
   ROI lote: 33.0% | Ganancia: $120
   Escenario: 33% | Vender 12 acc LMT $19.50
   RSI d/w: 💚 78.0 / 71.2
   RSI_d=78 sobrecomprado — señal de toma de ganancias
   [ ✅ Ejecutar ]  [ ⏸ Diferir ]
   ```
   Botones inline, homologados con la propuesta del Agente IA (2026-08-23). Antes eran los
   comandos de texto `/ok_PBR | /no_PBR`, que **siguen funcionando**: sirven para mensajes
   viejos y como salida si el callback falla.
   `callback_data` = `gc_ok|SYMBOL|pendiente_id` / `gc_no|SYMBOL|pendiente_id`.

   **Por qué el `pendiente_id`:** por símbolo hay una sola propuesta viva a la vez (mientras el
   estado sea `pendiente_autorizacion` el agente saltea ese símbolo), pero el chat de Telegram
   acumula las viejas. Un mensaje de las 10:24 con clase 25% y otro de las 11:24 con clase 100%
   muestran botones idénticos: tocar el viejo ejecutaba **la propuesta vigente**, o sea otra clase
   y otro precio que los que el usuario está leyendo. El id (epoch del momento de la propuesta) se
   guarda en el estado y viaja en el `callback_data`; si no coincide, se rechaza con
   *"esa propuesta ya venció"*. Los comandos de texto no lo mandan y siguen actuando sobre la
   vigente.

   **El envío va por `DataHub.add_alert(msg, telegram=True, markup=...)`, no por
   `exec_modulo_async(send_Telegram(...))`.** `_gains_capture_run()` es sincrónico pero corre
   *dentro* de la corrutina `Agente_GainsCapture`, así que `exec_modulo_async` toma la rama
   `loop.is_running()` → `create_task()`, que vuelve enseguida y queda pendiente; cuando el agente
   termina, `run_until_complete` corta el loop y **la tarea se descarta sin ejecutarse**. Las
   propuestas del 2026-08-23 10:54 quedaron logueadas como "enviada" sin que saliera ningún
   mensaje. `_propuesta_supervisado` (Agente IA) sí puede usar `exec_modulo_async` porque
   `Agente_ClaudeIA` se invoca de forma sincrónica, fuera del loop. `add_alert` además deja
   registro en la tabla de incidencias; el `markup` viaja solo en memoria, así que una alerta
   recuperada por `load_pending_alerts()` tras una caída se reenvía como texto plano.
3. `gains_capture_state[symbol]` → `estado: "pendiente_autorizacion"`, guarda la propuesta completa (`escenario`, `qty`, `lmt_price`, `conid`, `account`, `det`) en `pendiente`.
4. Botón **Ejecutar** o `/ok_<SYMBOL>` → `_gains_capture_aprobar(symbol)` → coloca la orden → flujo normal de fill
5. Botón **Diferir** o `/no_<SYMBOL>` → `_gains_capture_rechazar(symbol)` → `estado` vuelve a `"normal"`, `pendiente: None` — no hay omisión de 6h como decía el diseño original, se re-evalúa en el próximo ciclo (30 min) sin restricción especial
6. **Sin respuesta en 4 horas → propuesta cancelada** (`elapsed > GC_PENDIENTE_TTL`). Hasta el
   2026-09-22 eran 30 minutos (`1800`, y así coincidía con el diseño original), pero ese valor era
   idéntico al intervalo del agente y hacía que la propuesta se recreara entera en cada vuelta —
   ver *"La propuesta se refresca, no se recrea"* más abajo
   y **el mensaje se borra del chat**: sus botones ya no ejecutan nada (el `pendiente_id` dejó de
   coincidir), así que dejarlo ahí solo confunde. Dos caminos, los dos por `hash_id = gc_{symbol}`:
   - Si viene una propuesta nueva del mismo símbolo, la reemplaza — es el mismo mecanismo
     `_save_message(hash_id)` → `_delete_message_hash()` que usan las oportunidades cuando mejoran.
   - Si expira y no viene otra (el símbolo dejó de calificar), `DataHub.del_alert(hash_id)` encola
     el borrado y `_flush_telegram_deletes()` lo drena en el mismo ciclo del loop de agentes.

   **Los dos caminos se pisaban.** La expiración y la propuesta nueva ocurren en la misma corrida
   del agente, así que la cola quedaba con el borrado de `gc_SYMBOL` *y* la alerta con ese mismo
   hash: el flush mandaba el mensaje y el flush de borrados se lo llevaba puesto un instante
   después — cero mensajes en el chat, aunque el log dijera "propuesta enviada". Corregido en
   `add_alert()`: encolar una alerta con `hash_id` **cancela** cualquier borrado pendiente de ese
   hash, porque el mensaje nuevo ya reemplaza al viejo.

   **El caso "expira y no viene otra" no corría (corregido 2026-08-26).** El chequeo de
   vencimiento vivía *dentro* del loop de candidatos, después de cinco `continue`: categoría
   `!= 'N'`, sin lotes, ningún lote supera `min_roi`, ningún escenario supera `min_ganancia`,
   vehículo sin trama. O sea que una propuesta **solo expiraba mientras su símbolo seguía siendo
   candidato hoy** — y dejar de calificar es justamente la condición que describe ese bullet.
   Al dejar de serlo, la propuesta se congelaba en `pendiente_autorizacion` con los botones vivos
   en el chat, sin expiración ni `del_alert`, indefinidamente. Cinco casos reales encontrados el
   26/08: BTG (2 días, `qty=167` contra una posición de 63) al restaurársele la categoría a `'S'`,
   y BTCUSDT/SOLUSDT/ADAUSDT/BNBUSDT (3 días) al pasarse el spike de RSI 80-85 que las originó.

   Ahora el barrido es `_gains_capture_expirar_pendientes()` y corre **antes** del loop, sobre
   `gains_capture_state` completo: no filtra por vehículo (el vencimiento es temporal, no depende
   de quién lo detecte) y trata un pendiente sin `pendiente_ts` como vencido — no hay forma de
   validarlo y sus botones son exactamente el caso huérfano. El TTL pasó a la constante de módulo
   `GC_PENDIENTE_TTL`. Como `read_json_tmp` carga el estado al arranque, cualquier pendiente
   heredado de una corrida anterior se vence en la primera pasada.

   Adentro del loop quedaba solo un `continue` —lo que sigue pendiente ahí está vigente—, y eso
   dejó de valer el 2026-09-22: hoy ese bloque refresca la propuesta en vez de saltearla (ver
   abajo). El barrido por reloj no cambió.

   **La propuesta se refresca, no se recrea (2026-09-22).** `GC_PENDIENTE_TTL` valía `1800`,
   exactamente el `@wait_rate(1800)` del agente, así que toda propuesta sin atender vencía justo en
   la vuelta siguiente: `_gains_capture_expirar_pendientes()` corre al inicio de
   `_gains_capture_run()` y llegaba siempre con `elapsed` apenas por encima del TTL. El símbolo
   volvía a `normal`, se re-evaluaba entero y se proponía de nuevo. Medido sobre FIRY el 2026-09-22:
   **18 filas en `incidencias` entre las 12:32 y las 21:04**, una cada 30 minutos, con el ROI clavado
   en **39,6% ($220) diez vueltas seguidas** (14:02 → 18:34).

   El chat nunca acumuló esos 18 mensajes —`hash_id = gc_{symbol}` reescribe el anterior— pero cada
   vuelta **pagaba una evaluación de Claude**, dejaba su fila pendiente en `incidencias` y estrenaba
   `pendiente_id`, que mata el botón del mensaje que el usuario tiene abierto.

   Hoy el bloque `pendiente_autorizacion` del loop refresca en el lugar en vez de saltear:

   | Situación | Qué hace |
   |---|---|
   | La clase propuesta sigue entre los escenarios | Recalcula `qty`, ganancia y `lmt_price` con el `last` de ahora y reescribe el mensaje **con el mismo `pendiente_id`** |
   | El texto renderizado no cambió | No reescribe nada — mover el mensaje al pie del chat sin decir nada distinto es ruido |
   | La clase ya no califica | Vence, `del_alert()`, y cae al flujo normal: cambió la decisión, no el precio, así que se re-evalúa con Claude |
   | La clase califica pero ya no hay cantidad vendible | Igual que la anterior: la posición quedó comprometida, o la ganancia no llega al mínimo tras el recorte. Es un cambio de decisión, se re-evalúa |

   **Se refresca el escenario entero, no solo el precio.** La primera versión del refresco congelaba
   la `qty` —era la cantidad que el usuario tenía a la vista, y `_gains_capture_aprobar()` revalida el
   gate cruzado contra ella antes de mandar nada— pero **eso es una red de seguridad, no una razón
   para mostrar un número viejo**. La cantidad del escenario no es fija: `escenarios` se reconstruye
   cada vuelta con `maximiza_sell_lotes(list_gain=lotes_validos, …)`, y `lotes_validos` son los que
   cumplen `roi_lote >= min_roi` **contra el `last` de ahora**. Si el precio sube, entran lotes que
   antes no calificaban y `cantidad sell` crece. Congelarla dejaba acciones vendibles afuera y, peor,
   el botón mandaba la cantidad vieja aunque el mensaje dijera otra cosa.

   Por eso el refresco reescribe en el pendiente `qty`, `position`, `lmt_price` y el `det.orden` del
   audit trail: lo que se muestra y lo que ejecuta el botón tienen que ser el mismo número.

   **El cálculo salió a `_gains_capture_qty()`.** Son cinco cortes encadenados —cuantizar, tope duro
   contra la posición del broker, gate cruzado H5 (`qty_comprometida_sell`), recorte a lo disponible
   con la ganancia prorrateada, y `min_ganancia` sobre esa ganancia recortada— y ahora corren dos
   veces por ciclo, al proponer y al refrescar. Duplicados divergen en el primer cambio que toque uno
   solo, y divergir acá significa proponer una cantidad que el gate ya no autoriza. El helper devuelve
   `motivo` (`qty_cero` / `sin_disponible` / `ganancia_insuficiente`) y cada llamador decide: la
   propuesta loguea y registra `CANCELLED` en `symbol_decision_history`, el refresco vence la propuesta.

   Un detalle que se conservó tal cual: con `position == 0` el tope duro **no** corta y manda la
   cantidad del escenario completa. Es el comportamiento previo — sin posición del broker contra qué
   topear, no hay con qué recortar. **Desde el 2026-12-05 (`50007a2`) esa orden no sale en Stock:**
   `place_OrderStock` bloquea toda SELL mayor que la posición de `inversion` ([[ref-oportunidades]]
   § "Ninguna SELL de Stock sale sin posición que la cubra"). El helper no cambió.

   **El refresco no toca `pendiente_ts`.** El TTL mide cuánto lleva el usuario sin decidir, no cuánto
   hace del último refresco; reiniciarlo volvería inmortal a la propuesta. `GC_PENDIENTE_TTL` pasó a
   `14400` (4 h) y cambió de significado: ya no es *cada cuánto se reemite* sino *cuánto vale una
   propuesta desatendida antes de re-evaluarla desde cero*.

   **El texto del mensaje salió a `_gains_capture_msg()` y los botones a `_gains_capture_markup()`.**
   La propuesta y su refresco tienen que decir lo mismo y apuntar al mismo `pendiente_id`; con dos
   construcciones en paralelo divergen en el primer cambio que toque una sola.

   **`add_alert(registrar=False)` (2026-09-22).** El refresco es el mismo hecho con otros números, así
   que no corresponde fila nueva en `incidencias`. `dedup_key` no servía acá: agrupa bien en la tabla
   pero **corta el envío** cuando `veces > 1`, que es justamente lo que hay que actualizar. El
   parámetro nuevo separa las dos cosas — sale por Telegram, no registra.

**RSI en la propuesta (2026-08-23).** La línea `RSI d/w` usa la misma escala de color que los
mensajes de oportunidades (`💚 ≥70 · 🟢 ≥60 · 🟡 ≥50 · 🟠 ≥40 · 🔴 <40`), vía `_rsi_texto()`. En una
venta el RSI alto juega a favor, así que el verde acompaña la decisión. Si no hay dato técnico la
línea no aparece — nada de `N/A` en el cuerpo del mensaje.

---

## Flujo de estados por símbolo

Los 4 estados coinciden exactamente con el diseño original; el timeout ya no (30 min ahí, 4 h
desde el 2026-09-22 — ver arriba). La
condición de entrada al flujo es distinta (ver mecanismo real arriba):

```
[normal]
  ↓  algún lote con roi_lote >= min_roi   (min_roi filtra LOTES)
  ↓  AND escenario elegido por Claude (dentro de escenarios_disponibles) da vender_qty > 0
  ↓  AND vender_qty acotado a position, con ganancia prorrateada >= min_ganancia
  ↓      (min_ganancia filtra la CLASE — si no llega, CANCELLED en symbol_decision_history)
  ↓  AND Claude dice accion="vender"
Colocar LMT SELL parcial  →  [escalon_pendiente]
  (guarda escalon_order_id en gains_capture_state)

Agente_SyncOrders detecta LMT filled
  → actualizar gains_capture_state: niveles_ejecutados + [nivel]
  → [esperando_reset]

Próximo ciclo Agente_GainsCapture
  → leer qty actual desde IB (posición ya reducida)
  → estado → [normal]
  → evalúa si hay próximo nivel alcanzado
```

| Estado | Qué hace el agente |
|---|---|
| `normal` | Chequea niveles ROI no ejecutados |
| `escalon_pendiente` | No toca nada — espera que SyncOrders detecte el fill |
| `esperando_reset` | Lee posición fresca de IB, vuelve a normal |
| `pendiente_autorizacion` | Refresca el precio de la propuesta en cada vuelta; espera /ok o /no (timeout 4h → cancela) |

---

## Persistencia

### Estado temporal: `gains_capture_state.json`
Archivo propio, independiente de `preservation_state.json`:

```json
{
  "SKLZ": {
    "escalon_order_id": null,
    "estado": "normal",
    "niveles_ejecutados": [0.50],
    "pendiente_autorizacion": null,
    "last_check": "2026-06-03T10:30:00"
  }
}
```

### Audit trail permanente: `order_trader.json_audit_log`

**Cada orden SELL de GainsCapture registra su histórico completo:**

```json
{
  "events": [
    {
      "ts": "2026-08-03T10:30:15.963",
      "tag": "CLAUDE",
      "msg": "RSI_d=78 sobrecomprado, nivel 50% alcanzado",
      "data": {
        "nivel_roi": 0.50,
        "rsi_d": 78.2,
        "rsi_w": 71.1,
        "ema200_rel": "sobre",
        "macd_estado": "alcista",
        "ejecutar": true,
        "urgencia": "alta"
      }
    },
    {
      "ts": "2026-08-03T10:30:16.400",
      "tag": "ENVIADA",
      "msg": "LMT SELL 34 acc @ $16.69 | nivel 50%",
      "data": {
        "qty": 34,
        "lmt_price": 16.69,
        "modo": "automatico",
        "order_id": 123456789
      }
    },
    {
      "ts": "2026-08-03T10:35:00.000",
      "tag": "FILLED",
      "msg": "Venta completada @ $16.67",
      "data": {
        "precio_fill": 16.67,
        "ganancia_realizada": 175.45
      }
    }
  ]
}
```

**Campos guardados en order_trader (GainsCapture):**
- `account`, `symbol`, `conid`
- `clientOrderId` = order_id de IB
- `orderType` = "LMT"
- `side` = "SELL"
- `quantity` = qty_vender
- `price` = lmt_price
- `tif` = "DAY"
- `stampPlace`, `stampSubmit` = datetime.now()
- `json_detalle` = contexto técnico (roi, rsi, ema, nivel_roi, etc)
- `json_audit_log` = eventos históricos [[analysis-agent-history-table.md]]

### El puente a la orden — `symbol_decision_history.order_trader_id` (2026-12-22)

**Los dos caminos que emiten escriben el `id` de la orden** junto a la decisión, con
`get_order_trader_id(account, order_id)`: el `ENVIADA` del modo AUTONOMO (`_gains_capture_run`) y la
aprobación por Telegram (`_gains_capture_registrar_respuesta`), que ya lo hacía desde `7129494`
(2026-11-14). El mecanismo y por qué el `order_id` del agente sirve de clave están en
[[design-preservation]] § "El puente a la orden".

**Los otros tres registros quedan NULL, y eso es información:**

| Tag | Por qué NULL |
|---|---|
| `CLAUDE` | Se escribe antes de emitir. Fuera de AUTONOMO la propuesta espera autorización y puede vencer sin orden |
| `CANCELLED` (`vender_qty=0`) | La regla fija anuló la venta: no hubo orden |
| `CANCELLED` (recorte) | Tras recortar a lo disponible la ganancia quedó bajo `min_ganancia`: no hubo orden |

**El `FILLED` ya no queda NULL:** lo escribe el sincronizador de órdenes, con el id de la fila que
actualizó — ver [[design-preservation]] § "El puente a la orden", que lo documenta para los dos
módulos.

**Sin backfill:** al 2026-12-22 las 24 filas de GainsCapture son todas `tag='CLAUDE'` y ninguna orden
de `order_trader` lleva su intent, así que la columna empieza a poblarse con su primera venta.

---

## `json_detalle` en `order_trader` — para aprendizaje futuro

Cada orden guarda el contexto técnico + decisión Claude:

```json
{
  "tipo": "gains_capture",
  "nivel_roi": 0.50,
  "modo": "autorizado",
  "tecnico": {
    "rsi_d": 78.2,
    "rsi_w": 71.1,
    "ema200_rel": "sobre",
    "macd_estado": "alcista"
  },
  "claude": {
    "ejecutar": true,
    "razon": "RSI diario sobrecomprado, señal de toma de ganancias oportuna",
    "urgencia": "alta"
  },
  "orden": {
    "qty": 34,
    "lmt_price": 19.50
  }
}
```

**Valor futuro del dataset:**
- Cruzar contexto técnico vs. precio posterior a la venta → ¿fue oportuno vender?
- Detectar qué condiciones RSI/EMA predicen mejor el peak local
- Calibrar `vender_pct` por nivel según efectividad histórica
- Mejorar el prompt de Claude con casos reales de acierto/error

---

## Plan de implementación

**Estado 2026-08-21: implementado, con el mecanismo de venta y el schema de Claude
distintos a lo planeado abajo — ver secciones "CÓDIGO REAL" arriba.** Se deja el plan
original como referencia histórica de los pasos ejecutados, no como pendiente.

### Paso 1 — BD
- `order_trader.json_detalle` ya existe (creado en Fase 1 de preservation)
- Sin cambios de schema adicionales

### Paso 2 — `Class_customer.py` — DataHub
- Agregar `DataHub.gains_capture_modo: str = "automatico"` (class var)
- Agregar `DataHub.gains_capture_build_trama_sell(vehiculo, account, symbol, conid, last, qty)` → trama LMT SELL
- En inicio leer `gains_capture_config.json` para restaurar el modo guardado

### Paso 3 — `Class_DashBot.py` — nuevo agente
- Agregar `_gains_capture_claude_eval(symbol, nivel_roi, ctx)` → `{"ejecutar": bool, "razon": str, "urgencia": str}`
  - Recibe RSI_d, RSI_w, EMA50/200 desde DataHub.info tiempo real
  - Claude decide si hay momentum restante o sobrecompra
- Agregar `Agente_GainsCapture(self)` con `@wait_rate(intervalo, persist=True)`:
  - Lee posiciones `categoriaActivo='N'` con ROI > primer nivel config
  - Por cada nivel no ejecutado con ROI alcanzado: llama `_gains_capture_claude_eval`
  - Si ejecutar + modo automático: coloca LMT, guarda escalon_order_id, estado → escalon_pendiente
  - Si ejecutar + modo autorizado: envía Telegram propuesta, estado → pendiente_autorizacion
  - Maneja estado `esperando_reset`: lee qty fresca de IB, vuelve a normal
- Registrar en `AgentManager.register_threads()`

### Paso 4 — `Agente_SyncOrders`
- Detectar fill de órdenes con `intent='GAINS'` (el literal vigente desde el 2026-11-14)
- Al fill: actualizar `gains_capture_state` → `esperando_reset`

### Paso 5 — `Class_SystemStatus.py` — botón en panel Agentes
- En `btn_frame` de `agentes_system()`, agregar botón toggle
- Verde: `"⚡ GainsCapture: Auto"` | Naranja: `"🔐 GainsCapture: Autorizar"`
- Click → toggle `DataHub.gains_capture_modo` + `write_json_tmp("gains_capture_config.json", {"modo": ...})`

### Paso 6 — Telegram handler
- Botones inline **Ejecutar** / **Diferir** (`gc_ok|` / `gc_no|` en `handle_callback`)
- La lógica vive en `_gains_capture_aprobar()` / `_gains_capture_rechazar()`, no en el handler:
  entra por dos puertas (botón y comando) y no puede estar duplicada
- Comandos `/ok_<SYMBOL>` y `/no_<SYMBOL>` para modo autorizado
- `/ok_SKLZ` → coloca la orden pendiente → flujo normal de fill
- `/no_SKLZ` → nivel omitido 6h, re-evalúa en próximo ciclo
- Sin respuesta 30min → propuesta cancelada (no ejecuta)

### Paso 7 — `Class_debugging.py`
- Registrar logger `"GainsCapture"` con `setLevel(WARNING)`
- Ruteado a `agentes_venta.log`, el mismo archivo que Preservation — se leen en una sola línea de
  tiempo porque se cruzan por el gate H5

#### Apertura de corrida (2026-09-02)

`_gains_capture_run()` abre cada corrida con dos líneas a WARNING, simétricas a las de Preservation:

```
GainsCapture(Stock): REVISIÓN | min_roi=20% | min_gan=200 | modo=SUPERVISADO
GainsCapture(Stock): 40 posiciones | 12 en ganancia | 3 con categoriaActivo='N' |
                     account=<cuenta_ib>
```

`account` sale del `useraccount` de las posiciones — la cuenta con la que efectivamente se
consultan los lotes, no la de la sesión del agente. Ver § "La cuenta que se logueaba era la de
Stock".

**Por qué.** El agente era mudo. Todos sus caminos de descarte son `continue` sin log —
`categ != "N"` sale a `.debug`, y `not list_gain` / `not lotes_validos` no dicen nada — así que en
`agentes_venta.log` no escribía una sola línea. Medido el 2026-09-01: **0 de 54 líneas** en dos días
de corridas cada 1800s. Con eso **no se distingue "corrió y no había candidatos" de "no corrió"**,
que es exactamente el silencio que el docstring del propio agente critica de H6.

`Agente_GainsCapture` también pasó a usar el logger `"GainsCapture"` en vez de `self.logger`: el
SKIP por sesión inactiva y el `except` iban al log común, fuera del archivo del módulo.

#### La apertura se emitía en cada corrida — corregido el 2026-09-04

La apertura resolvió el silencio pero lo cambió por ruido: el agente corre cada 1800s sobre dos
vehículos, así que las tres líneas por corrida (REVISIÓN + posiciones + CIERRE) daban **~288
líneas/día** y las tres eran idénticas entre corridas. Medido sobre `agentes_venta.log` el
2026-09-04: **455 de 711 líneas** en los dos días posteriores al deploy, de las cuales ~30 eran
señal. El CIERRE es la única con contenido —responde qué descarte manda la calibración— y también
repetía la misma respuesta ~48 veces por día.

No se revierte la apertura: sigue haciendo falta distinguir "corrió y no había candidatos" de "no
corrió". Lo que cambia es **cuándo habla**.

**1. La config se loguea al cargarla, no en cada corrida** — el mismo patrón que Preservation ya
usaba con su línea `config cargada`. `self._gc_config_log[vehiculo]` guarda la tupla
`(min_roi, min_ganancia, modo)`; solo se emite cuando cambia:

```
GainsCapture(Stock): config cargada | min_roi=20% | min_gan=200 | modo=SUPERVISADO
```

**2. El par posiciones + CIERRE se emite solo cuando cambia el desglose.**
`self._gc_run_log[vehiculo]` guarda `(posiciones, en_ganancia, candidatos, _desc)` de la última
corrida **logueada** y un contador de corridas mudas. Cuando algo se mueve, la línea sale con
`repetidas=N` — cuántas corridas idénticas hubo antes:

```
GainsCapture(Stock): CIERRE | sin lotes en ganancia=0 | ningun lote llega a min_roi=12 |
                     ningun escenario llega a min_ganancia=1 | repetidas=47
```

Es el mismo criterio que `symbol_decision_history.veces`: colapsar repeticiones consecutivas y
guardar el conteo, en vez de escribir N veces el mismo hecho. El estado vive en memoria del proceso
— tras un reinicio la primera corrida vuelve a emitir todo, que es lo correcto: un reinicio es
información.

Efecto medido en el formato: de ~288 líneas/día por los dos vehículos a ~2 por reinicio más una por
cambio real.

#### El silencio no se distinguía de un agente caído — latido (2026-09-07)

El dedup de arriba se queda sin piso cuando el desglose se estabiliza: la corrida repetida no
escribe nada, ni la línea ni el contador, así que *"sin cambios"* y *"el agente dejó de correr"* se
leen igual en el archivo. Pasado `_LATIDO_SEG` (4h, constante de clase de `ClassAgenteIA`) la
corrida repetida se emite igual, con `repetidas=N` como único contenido nuevo.

En GainsCapture el silencio nunca llegó a ser total —el desglose oscila entre `min_roi=6/
min_ganancia=5`, `7/4` y `5/6`, los mismos 11 símbolos saltando de categoría de descarte por
movimiento de precio, y esas escrituras no dicen nada— pero el mecanismo es el mismo y el caso duro
se vio en Preservation, que estuvo 18h mudo el 2026-09-06 (ver `design-preservation.md` § "El dedup
se quedó sin latido").

Se mide por tiempo desde la última escritura, no por conteo de corridas mudas, para que un cambio de
intervalo no obligue a recalibrar un tope. `_gc_run_log` pasa de `(snapshot, veces)` a `(snapshot,
veces, ultima_escritura)`.

**El SKIP de sesión no activa entra al mismo latido.** `Agente_GainsCapture: sesion Stock no activa
→ SKIP (timer consumido)` se escribía cada 30 min las 24h y era **el 54% del archivo** (50 de 92
líneas en la ventana medida) — el turno se consume igual de noche, cuando la sesión Stock no está
activa. Lo que importa es que ocurre, no cuántas veces: ahora se emite una vez y se resume cada 4h
con `repetidas=N`, de 48 líneas/día a 6 por vehículo.

#### La cuenta que se logueaba era la de Stock (2026-09-06)

La línea de posiciones reportaba `account=<cuenta_ib> | cuentas=B0000001` corriendo sobre Crypto.
`self.account` sale de `self.sesion["idcuenta"]` con `self.vehiculo = "Stock"` fijado en el
`__init__` de `Class_DashBot`: es una constante de la sesión Stock, no la cuenta del vehículo que
corre. Ahora sale del `useraccount` de las posiciones.

**Las dos cuentas se mostraron juntas mientras hubo descuadre que hacer visible.** `account=`
(sesión) y `cuentas=` (posiciones) se pusieron una al lado de la otra el 2026-09-04; corregido el
error son el mismo dato, así que quedó una sola línea con `account=` = el `useraccount` de las
posiciones, que es el que se usa para consultar los lotes.

**El contraste no se perdió: pasó de línea informativa a control.** La cuenta de la sesión del
vehículo se sigue leyendo y se compara contra las de las posiciones; si no está entre ellas se
loguea a ERROR y ahí sí aparecen las dos. Un descuadre no levanta excepción —deja toda consulta
por cuenta vacía— y el síntoma visible sería "sin lotes en ganancia", que se lee como una posición
que no califica. Leer el contraste en cada corrida dependía de que alguien lo mirara; el ERROR no.

**En GainsCapture el error era solo del log.** El trabajo real nunca usó `self.account`: la cuenta de
cada símbolo sale de `conid_map`, que se arma con el `useraccount` de la propia posición. En
Preservation el mismo `self.account` sí entraba al cálculo y dejaba a Crypto sin emitir ni un STOP —
ver `design-preservation.md` § "La cuenta del agente era siempre la de Stock".

---

## Pendientes / preguntas abiertas

- [x] ¿`Agente_GainsCapture` corre en el mismo hilo que `Agente_ManagerPreservation` o en uno separado? → Separado: `Agente_GainsCapture` vive en `Class_DashBot.py` (trading/mercado), `Agente_ManagerPreservation` en `Class_AgentManager.py` (infraestructura), cada uno con su propio `@wait_rate`.
- [x] Si ambos agentes operan sobre el mismo símbolo simultáneamente (Preservation pone STOP, GainsCapture pone LMT SELL): ¿hay riesgo de conflicto? → **Resuelto 2026-08-29** con el gate cruzado — ver § "Gate cruzado con Preservation". Los dos agentes consultan las SELL vivas en `order_trader` antes de emitir. Era H5.
- [x] Definir intervalo del agente → `@wait_rate(1800)` fijo (30 min), no `revisiones_dia` configurable como decía el diseño original. El TTL de la propuesta **no** lo sigue: valía lo mismo, y por eso se recreaba en cada vuelta (2026-09-22).
- [~] Techo de reglas fijas sobre `vender_qty` en Python post-Claude (equivalente al piso que ya tiene Preservation) — **parcial 2026-08-22**: existe el tope `vender_qty <= position` con ganancia prorrateada y el piso `min_ganancia` sobre la clase. El cruce con Preservation (H5) se cerró el 2026-08-29. Falta solo el techo relativo (ej: "nunca más del X% de la posición en un ciclo").
- [ ] Calibrar `gains_capture.min_ganancia` — con 200 sobre la clase el agente solo puede proponer "100%" (ver "Umbrales" arriba).
- [ ] El fallback fail-closed cuando Claude falla (esta sesión lo documentó como divergencia del diseño original, que era fail-open) — decidir explícitamente con el usuario si se mantiene o se revierte al comportamiento documentado originalmente.
