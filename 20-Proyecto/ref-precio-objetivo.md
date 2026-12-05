---
tipo: ref
modulo: precio-objetivo
version: 1.0
fecha: 2026-11-28
status: activo
---

# Precio objetivo

> De dónde sale la columna **Objetivo** del panel en Stock, ETF y Crypto, con las mediciones y los casos que
> decidieron cada regla. Movido el 2026-11-28 desde `AppOO/CLAUDE.md`, donde quedan solo las reglas vigentes.

## Stock y ETF — fuente única (2026-11-06)

El número que el panel muestra en la columna **Objetivo** y las columnas `Tgt Mean / Tgt High / Tgt Low`
del Screener salen **de la misma tabla**: `market`. Antes eran dos descargas independientes del mismo
dato de Yahoo — el Screener persistía en `market`, el panel llamaba `ts_yfinance_symbol` y aplicaba su
propia cascada en memoria. Medido sobre las 41 posiciones activas: 31 idénticos, 6 con diferencia bajo
el 1% (momentos de descarga distintos, no fórmulas distintas) y 4 que solo tenía el panel.

`MarketScreen.load_target_prices(account)` (`Mysql_Market.py`) devuelve `{symbol: {objetivo, origen}}`
con la cascada `targetMeanPrice → targetHighPrice → targetLowPrice → fiftyTwoWeekHigh`.
`api_vehiculo_iteractive` la carga **una vez por ciclo**, antes del lazo de posiciones.

**No hizo falta columna nueva.** `market` ya tiene `fiftyTwoWeekHigh`, así que la cascada completa
resuelve dentro de la tabla y el origen es derivable: si el valor salió de `targetMean/High/Low` es
`analistas`; si cayó al máximo de 52 semanas es `52w`. Medido: 345 de 1320 símbolos del universo y
3 de la cartera (CTRM, NNDM, PHYS) muestran un 52w, que es historia, no proyección.

**ETF: siempre el máximo de 52 semanas, y siempre de Yahoo.** No es una excepción cosmética —
`audit_portfolio` **borra los ETF de `market`** por diseño (la posición vive en `inversion`/`booktrading`),
así que para un ETF no hay fila que leer. Por eso la regla vive en el panel, el único punto donde el
`quoteType` está en memoria. Caso testigo: TLT, cuya ausencia de `market` parecía un hueco de datos.

**El criterio es `quoteType in _ETF_TYPES` más la lista `_ETF_SYMBOLS`, nunca el nombre**
(cerrado 2026-11-07). Las dos listas viven en `Class_Screener.py` y las comparten el panel, el
Screener y `audit_portfolio` — un solo lugar donde decidir si algo es fondo.

`_ETF_NAME_KEYWORDS` **se eliminó**: incluía `"trust"` y `"fund"`, que sobre `market` marcan **125
filas** — entre ellas los REITs **DLR** (Digital Realty Trust) y **MPT** (Medical Properties Trust),
con cobertura real de analistas, y 7 bancos operativos (NTRS, TRMK, TRST, WASH, WTFC, CTBI, HTB). El
desvío de objetivo sería material: MPT 3,67 → 6,47 y DLR 224,22 → 208,14. El criterio estaba vivo
desde el 2026-05-30 (`1e88496`) y `audit_portfolio` **borraba las tres filas de `market`** en cada
corrida mensual, con su `cusip` y su `fh_count`; el panel las reinsertaba en el ciclo siguiente como
`categoriaActivo='N'` y el pipeline del Screener volvía a poblarlas. Un lazo que churneaba el dato
sin que nada lo reportara.

`_ETF_SYMBOLS = {"PHYS"}` es el override por símbolo para lo que Yahoo tipa mal: reporta PHYS
(Sprott Physical Gold Trust) como `EQUITY`, así que ni `_ETF_TYPES` lo atrapaba ni la cascada lo
sacaba del Screener — figuraba con `fh_count` 764 y entraba al Consenso como si fuera una acción.
El override cierra los tres caminos a la vez: `audit_portfolio` lo borra de `market`,
`dividends_en_market_stock` ya no lo reinserta, y el panel le da el 52w directo.

**Cuarto camino, cerrado el 2026-11-19: el sector.** `update_inversion_stock` tomaba el `sector` de Yahoo
como fuente de verdad en cada ciclo, y Yahoo le pone a PHYS **"Financial Services"**: en *Diversificación
vs Performance Sector* el oro físico figuraba entre PFLT y PSEC. Hoy, si es fondo (el mismo criterio
`_ETF_TYPES` + `_ETF_SYMBOLS`), manda el `inversion.sector` de BD — como ya pasaba con TLT
(`Treasury +20years`), al que Yahoo no le da sector. La estrategia nunca se desvió: PHYS sigue en
`P01 = Oro` y la vista por tipo de activo lo cuenta como Oro.

Ese `'Oro'` igual no llegaba al gráfico: no estaba entre los sectores de `sectores()` (`Class_DataFrame.py`), así
que PHYS caía en un sector sin nombre que el gráfico descartaba, aunque sumaba al total. Desde el 2026-12-05 el
gráfico de sector decide el oro por la estrategia, como Tipo Activo: la fila `Oro` junta todo lo que está en `P01`
(PHYS y la minera BTG, que Yahoo pone en Basic Materials) y su rendimiento es el de GLD. La regla es
`sector_de_posicion()` (`Class_DataFrame.py`), que usa también el popup "Diversificación vs Performance
Sector": los dos agrupan igual y con los nombres de FINVIZ (`Financial`, no `Financial Services`).

`inversion.objetivo` queda como **espejo histórico, no como fuente** — lo escribe el panel con el valor
ya resuelto.

## Crypto — el objetivo era el 52w del día del alta, congelado

Lo de arriba es Stock. En Crypto el objetivo vive en `otros_activos.objetivo` y **la fuente nunca
estuvo mal: estaba congelada.** `insert_otros_activos` lo escribe con el `fiftyTwoWeekHigh` de Yahoo
dentro de la rama `if not found` — o sea **una sola vez, en el alta del par** — y ningún camino lo
vuelve a tocar: el único `UPDATE` de la columna en `Mysql_Inversion.py` es ese insert, y las cuatro
llamadas a `update_otros_activos` nunca pasan `objetivo`.

Medido el 2026-11-06 sobre los 12 pares activos: todos traían el máximo vigente el día del alta.
Los dados de alta en 2021 llevaban el pico de ese ciclo —**ADA 3,00 contra un precio de 0,186; DOT
53,00 contra 0,917**— que ningún escenario alcanza, así que el `gypp` del panel (`position *
objetivo - costobase`) era una proyección muerta. Lo que cierra el diagnóstico es el caso inverso:
**FIL (3,88334) e ICP (9,74224) en B0000002 coinciden al decimal con el Yahoo de hoy** — son altas
recientes.

**`fecupdate` no fecha el objetivo.** La mueve el costo: `recalculate_cost_chain` la sella con la
fecha de la última fila de la cadena. ADA tiene `fecupdate` 2026-06-05 con un objetivo de 2021.

**La fuente son las klines de Binance, no Yahoo.** No es preferencia: `POL-USD` y `MATIC-USD`
devuelven `None` en Yahoo (`quoteType` NONE) y el ticker real es **`POL28321-USD`**, que no se
deriva del par. Binance lo resuelve nativo — `POLUSDT` tiene su propia historia post-rename, así que
tampoco arrastra el objetivo de MATIC. Y son las klines **que el panel ya descarga**:
`ServiciosCrypto.sync_objetivo_cartera()` llama `get_yfinance(ticket, vehiculo="Crypto")` sin
`desde`/`hasta`, exactamente como `ts_yfinance_symbol`, así que comparte la entrada de `CacheHut` y
la corrida **no agrega descargas**. Pasar un `desde` propio perdería la caché.

**Se persiste, no se calcula en el panel.** `DashMain.py:250` es el websocket de Crypto: relee
`otros_activos` en cada tick. Un valor que viviera solo en memoria quedaría pisado por el viejo en
el mensaje siguiente y el objetivo oscilaría. Lo refresca `Agente_ObjetivoCrypto` (24h).

**Recorre las dos cuentas de Binance.** `_pares_por_cuenta()` arma el universo de cada una:
B0000001 (Crypto) con sus pares activos de `inversion` y B0000002 (BotCrypto), que no escribe en
`inversion`, con todas sus filas de `otros_activos`, las mismas que carga el bot. En B0000001 no se
usa `otros_activos` entero: guarda pares de 2024 que ya no se operan y varios deslistados. Un par de
las dos cuentas lee las klines de la caché la segunda vez. Hasta el 2026-12-01 refrescaba solo la
cuenta de la sesión y B0000002 seguía con el objetivo del alta de cada par.

**Punto de atención — la ventana se vacía en noviembre.** Los 12 máximos caen entre el 2025-11-06 y
el 2025-11-12: el pico del ciclo está justo en el borde de la ventana. Medido cuánto baja el
objetivo **solo por el paso del tiempo**, sin que el mercado se mueva: a 30 días FIL −57%, ICP −51%,
DOT −32%; a 90 días FIL −67%, ICP −58%, ADA −48%, DOT −50%. Esto invierte la pregunta de la ventana:
**una ventana más corta no endurece el objetivo, lo ablanda** — en tendencia bajista el 52w rodante
persigue al precio hacia abajo. Se eligen 52 semanas igual, por el mismo criterio que el ETF, y se
deja anotado el escalón para que los objetivos más bajos de diciembre no se lean como un defecto.
