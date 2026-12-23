---
name: ref-oportunidades
description: Sistema BUY/SELL — reglas, señales, umbrales, score híbrido TOP10 y ciclo IA. Referencia principal.
metadata:
  tipo: ref
  modulo: oportunidades
  version: 2.8
  fecha: 2026-12-22
  status: activo
---

# Sistema de Oportunidades BUY / SELL

**Ver también:** [[design-autonomo]] — con qué mandato vende este módulo dentro del modo autónomo

> Documento unificado. Reemplaza: `ref-regla-buy`, `ref-modelo-buy`, `ref-modelo-sell`.
> Referencia técnica de clases: ver [[ref-modelos-ia]]
> Gate Telegram (qué tags permiten o bloquean el envío): ver [[ref-consenso]]

---

## 1. Flujo completo

```
CSV datosIA_buy          CSV datosIA_sell
       │                        │
  readCSV_buy()           readCSV_sell()
       │                        │
evaluar_oportunidades_buy  evaluar_oportunidades_sell
       │                        │
  ¿modelo cargado?         ¿modelo cargado?
   NO → origen="system"     NO → origen="system"
   SÍ → predice confianza   SÍ → predice confianza
         filtra por umbral         filtra por umbral
         origen="ia"               origen="ia"
       │                        │
oportunity_handler_buy   oportunity_handler_sell
       │                        │
  buy_enviados{}          sell_enviados{}
       │                        │
  get_top_buy(5)          get_top_sell(5)
       │                        │
       └────── TOP 10 Telegram ─┘
               5 BUY + 5 SELL
```

### Umbral SELL — se mide sobre la CLASE, no sobre el símbolo (2026-08-22)

Una fila SELL no es "el símbolo": `csv_OptionSales_write` escribe **una fila por clase**
(25% / 33% / 100% de los lotes en ganancia, ver `maximiza_sell_lotes()` en
[[design-gains-capture]]). El piso de ganancia se validaba sobre la suma de todos los lotes
del símbolo y después las clases salían sin volver a validarse: un símbolo con $200 generaba
clases de $27 y $46 que igual llegaban al Telegram.

| Umbral | Se aplica a | Dónde |
|---|---|---|
| `min_roi` | cada **lote** (calidad intrínseca) | `lotesGain()` / filtro previo |
| `min_ganancia` | cada **clase** (es la orden que paga comisión) | `csv_OptionSales_write`, `readCSV_sell`, `get_top_sell`; el símbolo en el contexto de `Agente_ClaudeIA` |

- Fuente única: `DataHub.gains_config(vehiculo, "gains_oportunidades")` — umbrales **por
  vehículo** desde `sesion.parameters`, con fallback a los globales `MinProfit`/`MaxRoi`.
  Hoy (2026-12-23): Stock `{"min_roi": 0.09, "min_ganancia": 90}`, Crypto `{"min_roi": 0.2,
  "min_ganancia": 150}`, BBVA.ARS y SANT.ARS `{"min_ganancia": 100}` (sin `min_roi`: usan el
  global); BotCrypto sin bloque (usa los globales, `MinProfit` 90). `parameters` es binaria: para
  leerla con funciones JSON va `CONVERT(parameters USING utf8mb4)`.
- **El piso se compara en un solo lugar:** `DataHub.supera_piso_venta(profit, item)` divide la
  ganancia por el `factor` y la compara con el `min_ganancia` del vehículo del ítem.
- Sobre el símbolo queda solo un pre-filtro barato: si el símbolo entero no llega al piso,
  ninguna de sus clases puede llegar.
- `readCSV_sell` dejó de hacer **fail-open** — devolvía el DataFrame completo sin filtrar
  cuando ninguna fila calificaba. Ahora devuelve vacío.
- ⚠️ `Agente_ManagerSell` llama `readCSV_sell(filtrar=False)` — bypass explícito, hoy inocuo
  porque el CSV ya viene filtrado en origen.
- **El `factor` de divisa se aplica antes de comparar contra el piso (2026-12-19).** `min_ganancia`
  está en dólares y el profit viene en la moneda del libro, así que en BBVA.ARS pasaba cualquier
  umbral. Medido el 2026-12-16: los tres fondos daban 24.594 / 7.780 / 4.099 ARS, que son **13,81 /
  4,67 y 2,46 USD** contra un piso de 90. `csv_OptionSales_write` divide por `item["factor"]` en el
  pre-filtro del símbolo y en el filtro por clase — el mismo criterio que ya usaba
  `oportunidad_gain_capital()`. En Stock y Crypto el factor es 1, así que no cambia nada.
- ⚠️ `readCSV_sell` y `get_top_sell` comparan el `Profit` del CSV contra el piso **sin convertir**.
  Hoy no afecta porque el origen ya filtró, pero el CSV no lleva columna de divisa: arreglarlos de
  verdad implica agregarla y tocar el contrato con el modelo y con `Class_AsesorIA`.
- **El contexto de `Agente_ClaudeIA` usa las mismas ventas y el mismo piso (2026-12-23).**
  `_armar_contexto_ia` leía `DataHub.info` directo: sin piso (solo `profit > 0`), sin convertir y
  sin deduplicar. Del 2026-12-16 al 2026-12-22 propuso cada día vender Superfondo Renta Variable
  (Santander) con montos de 325.594 a 610.339 **pesos**, con una ganancia de unos 40 USD. Ahora
  sale de `get_info_symbols_gain()`, filtra con `supera_piso_venta` y le pasa a Claude la ganancia
  y el importe en USD. En Stock deja de mostrar a la IA las ventas de menos de 90 USD.
- **En FCI la ganancia es la real en USD (2026-12-23).** Cada lote se compró en pesos a su cambio
  (`booktrading.factor_cambio`) y se vende al de hoy, que es la compra de USDT con pesos más reciente
  de la cuenta `ARS-0001` (`DataHub.tasa_usdt_ars()`, la misma fuente que `get_tasa_cambio_USDT()`).
  `get_lotesGainLost(..., tc=)` lleva el costo del lote a pesos de hoy (`costo × tc / factor_cambio`)
  y la venta lleva `factor = tc`, así que `profit / factor` es USD. Antes el costo quedaba en pesos
  de la compra y todo se dividía por el `factor_cambio` del último movimiento del fondo.
  - Medido con el cambio 1.756: Superfondo Renta Variable baja de 34,79 a 26,71 USD y Superfondo
    Acciones de 16,23 a 11,71. Seis lotes ganaban en pesos y pierden en USD. Ningún fondo llega al
    piso (100 desde el mismo día).
  - Lo que llega a la tarjeta, al CSV y al panel de lotes del gráfico (`get_lotes_fiscales`) en
    pesos (costo, importe) está en pesos de hoy, no en los de la compra.
  - Sin tasa (`tasa_usdt_ars()` devuelve 0) se vuelve al cálculo anterior.

### Gate de calendario — no se notifica un vehículo que hoy no opera (2026-08-22)

`schedule_oportunidades` corre **cada 15s por vehículo, sin gate de sesión**: regenera los CSV
con precios de BD/yfinance aunque IB esté caído (el fallback `schedule_ib_offline_sync` sigue
refrescando `last`). En **modo etiquetado** eso llega directo a Telegram: se saltan el control
de frecuencia (`Agente_message_Manager_Buy`) y el filtro del menú. Resultado: oportunidades
Stock un sábado, sobre precios congelados del viernes.

El gate quedó en `opportunity_handler_message_buy` / `opportunity_handler_message_sell`:

```python
if not DataHub.mercado_abierto(row.get("vehiculo", "Stock")):
    return
```

- **Por fila, no por agente** — los CSV mezclan vehículos (columna `vehiculo`). Un gate en
  `Agente_ManagerBuy` habría silenciado también Crypto, que sí opera sábado.
- **La oportunidad se inserta igual en BD**; lo único que se corta es la notificación
  (Telegram + chat interno). No se pierde dato para entrenamiento.
- Alcanza también al TOP10: al no marcarse en `buy_enviados`/`sell_enviados`, la fila no entra
  a `get_top_buy`/`get_top_sell`.
- Helper: `DataHub.mercado_abierto(vehiculo)` → ver [[ref-datahub]].
- ⚠️ El `hash_id` incluye `Fecha = datetime.now().date()`, así que cada día nuevo reenvía la
  misma lista. Con el gate el fin de semana queda callado, pero el reenvío diario en días
  hábiles sigue vigente. Pendiente.

---

## 2. Regla BUY vs DIVIDENDS

Un activo BUY se clasifica en una de dos categorías según dividendos:

| Condición | Categoría | Clave en `self.info` |
|-----------|-----------|----------------------|
| `dividendo == 0` | **buy** | `"buy"` |
| `dividendo > 0` | **dividends** | `"dividends"` |

Una sola categoría por activo, nunca ambas.

---

## 3. Señales por lado

| Señal | BUY | SELL |
|-------|-----|------|
| RSI | Bajo (<40) = sobreventa | Alto (>70) = sobrecompra |
| Tendencia EMA | 20 > 50 > 100 (alcista) | 20 < 50 < 100 (bajista) |
| Confianza IA | >= 0.65 → COMPRAR | >= 0.65 → VENDER |
| Features escalares | ganancia_precio, dividend_yield, score | roi, profit |
| Features técnicas | RSI, MACD, EMAs, Fibonacci, max/min 13/26/52 sem (timeframe _d) |

---

## 4. Umbrales

| Zona | Condición | Acción |
|------|-----------|--------|
| **COMPRAR / VENDER** | confianza >= 0.65 | Envía mensaje Telegram canal Buy/Sell |
| **Observar** | 0.35 <= confianza < 0.65 | Aparece en panel Monitor IA, no envía |
| **Ignorar** | confianza < 0.35 | Descartado |

Umbrales configurables en tabla BD `modelos_ia`.

---

## 5. Score Híbrido — Ranking TOP 10

Reemplaza el filtro binario para el ranking TOP10. Combina IA + señales técnicas.

### BUY
```
score = (confianza × 0.50) + (rsi_score × 0.30) + (tendencia_ema × 0.20)

rsi_score    = max(0, (60 - RSI) / 60)      # RSI 37 → 0.38 | RSI 60+ → 0
tendencia_ema = 1.0 si EMA20>EMA50>EMA100
              = 0.5 si EMA20>EMA50 (parcial)
              = 0.0 sin alineación
```

### SELL (simétrico)
```
score = (confianza × 0.50) + (rsi_score_sell × 0.30) + (tendencia_ema_sell × 0.20)

rsi_score_sell = max(0, (RSI - 60) / 40)    # RSI 75 → 0.375 | RSI <60 → 0
tendencia_ema_sell = 1.0 si EMA20<EMA50<EMA100
                   = 0.5 si EMA20<EMA50 (parcial)
                   = 0.0 sin alineación
```

**Umbral de entrada TOP10:** `score >= 0.25`
**Candidatos sin confianza** (origen system): solo entran si `score_rebalanceo >= MinScoreBuy AND ganancia_precio >= MinGananciaPrecio`.
**Filtro de Señal del menú:** desde el 2026-12-06 el ranking pasa por `_top_con_senal()` antes del corte de 5,
igual que los envíos de Buy y Sell. Hasta entonces el TOP10 lo salteaba. Detalle en `spec-consenso.md` § Implementación.

---

## 6. Ciclo de entrenamiento (aplica a BUY y SELL)

```
BD oportunidades (tipo='buy' / tipo='sell')
          │
          ▼
  Chatbot.obtener_dataframe_entrenamiento_IA(tipo)   ← obtener_por_tipo + aplana los técnicos
          │
          ▼
  enriquecer_con_features(df, features, columnas)   ← sentimiento (Sell) / consenso (Buy)
          │
          ▼
  entrenar_modelo()
    ├── StratifiedKFold 5 folds
    ├── RandomForestClassifier (n=100, depth=10)
    └── métricas: precision / recall / F1 / accuracy / ROC-AUC
          │
          ▼
  save_modelo() → modelo_buyv01.pkl / modelo_sellv01.pkl
          │
          ▼
  Próximo ciclo de evaluación usa el modelo guardado
```

**Disparador:** Botón "Entrenar" en tab Monitor IA (Class_SystemStatus).
**Etiquetado:** usuario aprueba/rechaza en Telegram → `Recomendado = 1/-1` → tabla `oportunidades`.

> **Corregido el 2026-12-02.** El diagrama decía `obtener_por_tipo() → convertir_dataset_entrenamiento() →
> aplanar_datos_tecnicos()`: es el camino de `run_entraminetoSell` / `run_entrenamientoBuy`, que nadie llama. El
> botón usa el de arriba. Detalle en [[ref-modelos-ia]].

**La confianza es la probabilidad de la clase del modelo** (`buy` o `sell`), no la columna 1 de
`predict_proba`. Hasta `0f1cb89` (2026-12-02) Buy tomaba la columna 1, que en su modelo es `wait`, así que
mostraba la probabilidad de esperar desde `176175f` (2026-01-20). En la `json_detalle.Confianza` de las filas
`buy` anteriores se lee 1 − Confianza. Caso y medición en [[ref-modelos-ia]] § "Clase base".

---

### El mismo `hash_id` podia entrar varias veces al dataset (2026-11-10)

`hash_id` **no es unico en la tabla** — `idx_hash_id` existe pero no es UNIQUE, asi que el
`INSERT IGNORE` no tenia contra que colisionar. El fallback de `actualizar_oportunidad*` filtra
`estado = 'pendiente'`, de modo que una fila ya `ejecutada` o `rechazada` queda **invisible**: el
llamador lee "no existe" e inserta otra fila pendiente con el mismo hash.

Medido sobre las 370 filas: **15 grupos duplicados** (13 buy, 2 sell). **Ninguna orden doble llego al
broker** — `marcar_oportunidad` hace `UPDATE ... WHERE hash_id = %s` **sin LIMIT**, asi que aprobar o
rechazar mueve el grupo entero; por eso 12 de los 15 traen estado y etiqueta identicos: es **una
decision aplicada a varias filas**, no varias decisiones. El dano real era el **dataset de
entrenamiento**: tras el filtro `recomendado in [1, -1]`, buy quedaba con **122 filas y 12
excedentes (9,8%)** — FIRY pesaba 4x y UUUU 3x. Sell estaba limpio (125 filas, 125 hashes).

Cerrado por los dos lados:

- **Lectura** — `obtener_por_tipo` agrupa por `(hash_id, recomendado)`, no por `hash_id` solo. Con
  `MAX(id)` sobre el hash solo ganaria la fila **mas nueva**, que en 3 grupos es la propuesta sin
  cerrar (`recomendado` 0) y no el hecho consumado: se perdian VGSH rechazada, NOMD y PBR ejecutadas.
  El filtro de `recomendado` lo aplica el consumidor, asi que el contrato no cambia —las pendientes
  se siguen devolviendo. Buy pasa de 122 a **110** decididas; sell queda en **125**.
- **Insert** — `ya_existe_hash()` corta `insertar_buy` / `insertar_sell` si el hash ya esta en
  **cualquier** estado. Devuelve `True` / `False` / `None` en error de BD, y con `None` **tampoco
  inserta**: ante la duda no se ensucia el dataset y la propuesta se re-evalua en el ciclo siguiente.

**El indice UNIQUE queda descartado:** abortaria con 1062 el `UPDATE ... SET hash_id` de
`actualizar_oportunidad*`, que reescribe el hash de las pendientes sin LIMIT — 3 grupos buy (AMT,
BTI, CIG) tienen hoy dos pendientes bajo un mismo hash.

**No bloquea la recurrencia legitima:** `fecha` entra en el hash, asi que otro dia da otro hash
(FIRY sell 17 dias / 18 hashes; KHC buy 10 / 10). Es el reenvio diario anotado en § 1, que sigue
vigente y es otro hecho.

> ⚠️ **Punto de atencion — reentrenar Buy va despues de esto, no antes.** El dataset buy cambio de
> 122 a 110 filas decididas, asi que las metricas del pkl vivo (`n_samples 111`) describen un
> dataset que ya no existe.

---

## 7. Archivos clave

| Archivo | Rol |
|---------|-----|
| `Class_DashBot.py` | Agentes ManagerBuy/Sell, handlers, TOP10, read CSV |
| `Class_IA_modelos.py` | Clases ModeloOportunidadesBuy/Sell, entrenamiento, predicción |
| `Class_customer.py` | `csv_OptionBuy_write()` — genera csv_datosIA_buy.csv |
| `Class_customer.py` | `csv_OptionSales_write()` — genera csv_datosIA_sell.csv |
| `csv_datosIA_buy.csv` | Input modelo BUY (datos de rebalanceo + técnicos) |
| `csv_datosIA_sell.csv` | Input modelo SELL |
| `modelo_buyv01.pkl` | Modelo entrenado BUY |
| `modelo_sellv01.pkl` | Modelo entrenado SELL |
| BD `oportunidades` | Historial etiquetado para entrenamiento |
| BD `modelos_ia` | Parámetros y umbrales configurables |

### `Objetivo` en la tarjeta de venta (2026-11-04)

La tarjeta BUY mostraba el precio objetivo y la SELL no, aunque las dos deciden contra el mismo
número: vender por debajo del objetivo es renunciar a lo que falta.

El dato **no se calcula** — es `inversion.objetivo`, el mismo que ya consume `oportunidades_buy()`.
Viaja por la cadena que ya existía: `position["objetivo"]` → `info[symbol]["sell"]` →
`get_info_symbols_gain()` → columna `Objetivo` del CSV → `message_format_sell()`.

Cobertura medida el 2026-11-04: Stock **40/40** y Crypto **12/12** con objetivo cargado; los **3** FCI
(SANT0001, BBVA0001) en 0, así que ahí la línea muestra `0.0000` — igual que la tarjeta BUY.

La columna es nueva en el CSV, así que se lee con `row.get("Objetivo", 0)`: un CSV de la corrida
anterior no la trae y la tarjeta no debe caerse por eso. No entra como feature del modelo —
`predecir_modelo` selecciona por `feature_names_in_`, cualquier columna extra queda fuera.

### Una posición vendida sale del sell (2026-12-02)

`ts_oportunidades_symbol` escribe `info[symbol]["sell"]` solo cuando hay lotes ganadores, y nada lo
borraba. Una posición vendida sale de `self.positions`, así que su foto de antes de la venta seguía en el
CSV de Sell, en el panel Sell IA y en Telegram. Caso RELX: vendida entera, se seguía ofreciendo vender 18.

Desde `a6d245d`, `TickerInfo.oportunidades_sell()` (`Class_customer.py`) barre al final de cada vuelta el
`"sell"` de las entradas de su vehículo que no recibieron lotes en esa vuelta:

- **Compara la entrada, no el nombre:** en Crypto dos claves comparten entrada (`ETH-USD`, `ETHUSDT`).
- **Solo toca entradas `dict`:** `info["TimeDataHub"]` es texto.
- **Solo las de su vehículo.**

Verificado con un DataHub falso; falta la prueba en la app con una venta total.

> ✅ **Riesgo cerrado el 2026-12-05 (`50007a2`) — Aprobar en Telegram no miraba la posición viva en Stock.**
> El camino es `put_order_stockTelegram` → `put_order` → `QremoteOrder` → `schedule_order_remote` →
> `put_completa_orden` → `place_OrderStock`, y ninguno comparaba la cantidad con lo que hay en cartera. Crypto
> sí lo hacía, con `crypto_spot_asegura`. El barrido cerraba la causa que llevó RELX a la tarjeta, no el envío
> de una tarjeta vieja. Lo cierra el guard de abajo.

### Ninguna SELL de Stock sale sin posición que la cubra (2026-12-05)

En una cuenta con margen, IB acepta una SELL sin acciones y abre un corto. Desde `50007a2`,
`place_OrderStock` llama `MyOrders._venta_sin_posicion()` (`Class_customer.py`) antes de enviar cualquier
SELL. La posición es la de `inversion`, la misma que leen Preservation y GainsCapture.

| Origen | Qué exige | Si la BD no responde |
|---|---|---|
| `PRESERV` | `qty <= posición` | Sale igual, con ERROR en el log: una protección no se queda sin salir por un error de lectura |
| `GAINS` | `qty <= posición` | Bloquea |
| `MANUAL` (UI), `IA_*` (Telegram), orden remota sin intent | `qty + qty_comprometida_sell <= posición` (H5) | Bloquea |

- **Posición 0 o sin fila en `inversion` bloquea**, también en GainsCapture, que con `position == 0` mandaba
  la cantidad del escenario.
- **PRESERV y GAINS no suman las ventas vivas acá:** ya pasaron su gate H5, y Preservation reemplaza su propio
  STOP, así que contarlo la bloquearía a sí misma.
- **Al bloquear:** ERROR `place_OrderStock: SELL bloqueada`, alerta por Telegram (`tipo="orden"`) con el
  motivo y, si son ventas vivas, qué orden cancelar antes (`qty_comprometida_sell(..., con_detalle=True)`).
  La orden no sale y `place_OrderStock` devuelve vacío, igual que cuando IB no responde.

Verificado con BD y órdenes falsas (11 casos); falta la prueba en la app.

### Una fila por activo, no por clave de `DataHub.info` (2026-12-19)

`ts_yfinance_symbol` guarda la **misma entrada** bajo el símbolo normalizado (`symbol.upper().strip()`) y
bajo el original, así que `get_info_symbols_gain()` recorría dos claves y escribía dos filas del mismo
activo. En Stock nunca se notó —el ticker ya viene en mayúscula— pero el nombre de un FCI es mixto:
`Superfondo Renta Variable` y `SUPERFONDO RENTA VARIABLE` salían con idéntico ROI, con dos `hash_id`
distintos en `oportunidadesbuysell` y dos avisos de Telegram. El CSV de entrenamiento llevaba la fila
gemela con los mismos indicadores y otro `Symbol`.

- **Compara la entrada, no el nombre** (`id(value)`), el mismo criterio que el barrido de
  `oportunidades_sell`.
- **La grafía que sale es la del libro**, `list_gain[0]["symbol"]`, que es lo que usó `get_lotesGainLost`
  e idéntico a `booktrading.simbolo` y a `inversion.ticket`. La clave normalizada queda de respaldo.

Medido el 2026-12-16: el CSV pasó de **5 filas a 3** (los dos fondos de Santander salían duplicados; FBA,
ya en mayúscula en el libro, no). Quedan en BD filas `pendiente` viejas con la grafía en mayúscula que
nadie va a cerrar: `SUPERFONDO ACCIONES`, `SUPER AHORRO $`, `SUPER AHORRO PLUS`, `SUPERGESTIÓN MIX VI`.

### Tabla de la tarjeta — una fila por decisión (2026-11-19)

`message_format_sell()` / `message_format_buy()` en `Class_DashBot.py`. Se quitó lo que no
cambiaba ninguna decisión:

| Lado | Antes | Ahora |
|---|---|---|
| SELL | `CostoAcum`, `Prec. posVenta`, `Pos. posVenta`, `CostoB posVenta` | `Queda: cant @ costo medio` |
| BUY | `Prec. preBuy`, `Prec. posBuy` | `Costo: antes → después` |
| Los dos | `Valoracion` (siempre vacía) | — |

Cantidades y precios pasan por `Chatbot._compacto()`: sin ceros sobrantes, y por debajo de 1 con hasta
8 decimales. Con `:.1f` una venta cripto de 0.001 salía `0.0/0.0`. Ninguna etiqueta se parsea en
otro lado (grep en `AppOO/` y `server-api/`), así que se pueden renombrar sin romper nada.

---

## 8. Camino único de predicción

El panel Sell IA y el agente daban **números distintos para la misma fila**. El agente llamaba a
`enriquecer_con_sentimiento`; el panel no, y `predecir_modelo` rellenaba en silencio las cuatro
columnas de sentimiento ausentes con `0.0`. Medido sobre el CSV vivo: PBR 33% daba **0.9449** en el
panel y **0.5705** en el agente. En BUY el desvío va al revés — el panel subreporta (PFLT 0.470 vs
0.694 real), así que con umbral 0.65 mostraba 3 COMPRAR donde el camino real da 5.

Hoy los dos consumen `ModeloOportunidades{Sell,Buy}.predecir_oportunidades(df, account, columnas_map)`,
que hace la secuencia completa: `hash_id → rename → aplanar → sentimiento → modelo → merge por hash_id`.
Cualquier atajo vuelve a separar los dos números.

El relleno silencioso de features ya no es silencioso: `predecir_modelo` loguea las columnas que
rellenó en el logger `ClassMoodeloIA` (WARNING).

**Efecto secundario aprovechado:** `predecir_oportunidades` devuelve **todas** las filas con su
confianza, no solo las aprobadas — de ahí sale la traza de la capa 3.

**Punto abierto:** `load_sentiment_features(account)` carga una sola cuenta. El CSV de venta trae tres
(`<cuenta_ib>`, `BBVA0001`, `SANT0001`), así que las filas de las otras dos siguen prediciendo con
sentimiento en `0.0`. Preexistente, no lo introdujo este cambio.

---

## 9. Trazabilidad — `json_detalle.capas`

Una oportunidad de venta atraviesa 7 filtros. Cuando no llega a Telegram, la pregunta siempre era
*cuál* la frenó, y no había forma de saberlo sin leer logs de tres módulos.

| # | Capa (clave en el JSON) | Filtro |
|---|---|---|
| 1 | `1_csv_OptionSales_write` | piso por vehículo — Stock: ROI ≥9%, ganancia ≥$90 |
| 2 | `2_Agente_ManagerSell` | lee el CSV sin filtrar (cada 15s) |
| 3 | `3_evaluar_oportunidades_sell_con_IA` | técnicos + sentimiento → modelo → confianza ≥ 0.65 |
| 4 | `4_oportunity_handler_sell` | inserta en `oportunidadesbuysell` — acá sí o sí queda registro |
| 5 | `5_gate_menu` | `MostrarOpcionMenu_enTelegram == "Sell"` |
| 6 | `6_Agente_message_Manager_sell` | mejora de ROI, tiempo mínimo, gate Consenso |
| 7 | `7_opportunity_handler_message_sell` | calendario del vehículo → Telegram |

Cada casillero es `{"ok": bool, "dato": "<motivo o valor medido>"}`. Cada capa se anota **donde
realmente decide** — no hay un lugar central que reconstruya el resultado.

```json
"capas": {
  "1_csv_OptionSales_write":             {"ok": true,  "dato": "roi 26.10% | ganancia 94.93"},
  "2_Agente_ManagerSell":                {"ok": true},
  "3_evaluar_oportunidades_sell_con_IA": {"ok": false, "dato": "confianza 0.57 vs umbral 0.65"}
}
```

**No toca `timestamp`.** `actualizar_capas()` usa `JSON_SET` sobre `$.capas` solamente, mientras que
`actualizar_oportunidad()` pisa `timestamp = NOW()` en sus dos ramas. Esa distinción es lo que permite
seguir usando el `timestamp` como señal de diagnóstico: fue una fila de venta congelada a las 18:14
mientras las compras marcaban 20:12 lo que probó que el pipeline de venta había dejado de producir.
Anotar una capa no es una corrida.

**Escribe solo cuando cambia el veredicto.** `Agente_ManagerSell` no tiene `@wait_rate`: corre dentro
del loop de `agentesIA()` con `time.sleep(15)`, todo el día → **5.760 ciclos/día**. Con 23 filas en el
CSV de venta, escribir en cada pasada serían **~132.000 UPDATE/día**.

La firma en memoria (`_capas_ultimo`) toma **solo los `ok`, nunca el `dato`**. Es la parte que importa:
el `dato` de la capa 1 es `roi 26.10% | ganancia 94.93` — valores vivos que se mueven con cada tick, así
que una firma sobre el JSON completo cambia casi siempre y el candado no frena nada. Con la firma sobre
el veredicto, el volumen queda acotado por los cambios de estado, no por los ciclos.

**Consecuencia a tener presente:** el `dato` guardado es el del momento en que el veredicto cambió por
última vez, no el actual. Es una foto del porqué, no un valor en vivo — para el valor vigente están
`roi` y `profit` del mismo `json_detalle`, que sí se refrescan en cada corrida.

**Límites conocidos:**

- **El orden real no es 6→7.** En el código el gate de calendario (capa 7) corre *antes* que
  `Agente_message_Manager_sell` (capa 6). La numeración se conserva porque es la que se usa para leer
  el flujo; en el JSON eso se ve como un `7:false` sin `6` cuando el mercado está cerrado.
- **Solo SELL.** BUY tiene otros nombres de capa.

**El descarte en capa 3 deja rastro aunque no haya oportunidad en BD** (2026-12-22). La fila nace en la
capa 4, así que un símbolo que nunca la alcanzó no tiene `json_detalle` que actualizar: antes el
descarte no existía en ninguna parte. Ahora `_persistir_capas` usa el retorno de `actualizar_capas` y,
cuando dice que **no había fila** (`False`; `None` es fallo de BD y ahí no se escribe nada), anota el
hecho en `symbol_decision_history` con `agente='Oportunidades'` y `tag='DESCARTADO'`:

| Campo | Qué lleva |
|---|---|
| `mensaje` | el `dato` de la capa 3 — `confianza 0.57 vs umbral 0.65` |
| `json_contexto` | `hash_id`, `roi`, `ganancia` y `confianza` del momento |
| `dedup_key` | `capa3\|confianza`, así que la repetición consecutiva suma en `veces` en vez de abrir fila |

No agrega escrituras por tick: el candado de firma de `_persistir_capas` decide antes, así que solo se
escribe cuando el veredicto cambia. Es el tercer `agente` de la tabla, junto a Preservation y
GainsCapture — el descarte del modelo es una decisión de un agente, igual que las otras dos.

**Sin filas hasta el 2026-12-23:** el enum `tag` no admitía `DESCARTADO` (el ALTER del 2026-12-22 agregó
`Oportunidades` solo a `agente`) y cada insert fallaba con el error 1265. Los descartes de esos dos días no
quedaron; el ALTER del `tag` se aplicó el 2026-12-23.

---

## Historial
| Versión | Fecha | Cambio |
|---------|-------|--------|
| 2.9 | 2026-12-23 | `supera_piso_venta` único; el contexto de `Agente_ClaudeIA` filtra con el piso del vehículo y recibe las ventas en USD. En FCI la ganancia es la real en USD: costo del lote a pesos de hoy con el cambio de la última compra de USDT |
| 2.8 | 2026-12-22 | El descarte en capa 3 deja rastro en `symbol_decision_history` cuando no hay oportunidad en BD |
| 2.7 | 2026-12-19 | Una fila por activo en el CSV de sell (deduplicación por `id()`, grafía del libro); el piso `min_ganancia` se compara con el profit convertido por `factor` |
| 2.6 | 2026-12-02 | Barrido del sell de posiciones vendidas (`a6d245d`, RELX); confianza Buy = P(buy) (`0f1cb89`); § 6 corregido al camino real del botón Entrenar |
| 2.5 | 2026-11-19 | Tabla de la tarjeta depurada: `Queda` (sell) y `Costo` (buy) reemplazan 6 filas; cantidades cripto sin truncar |
| 2.4 | 2026-11-04 | `Objetivo` en la tarjeta de venta — `inversion.objetivo` propagado por la cadena del sell |
| 2.3 | 2026-09-03 | Camino único de predicción (panel = agente) + traza de las 7 capas en `json_detalle.capas` |
| 2.2 | 2026-08-22 | Gate de calendario en los message handlers — no se notifica vehículo cerrado |
| 2.1 | 2026-08-22 | Umbral SELL por CLASE y por vehículo (`gains_oportunidades`), fail-open cerrado en `readCSV_sell` |
| 2.0 | 2026-06-29 | Unificación buy+sell, score híbrido TOP10, elimina duplicados |
| 1.0 | 2026-04 | Documentos separados ref-regla-buy, ref-modelo-buy, ref-modelo-sell |
