---
tipo: ref
modulo: bd-columnas
version: 1.1
fecha: 2026-11-29
status: activo
---

# Columnas de la BD con semántica propia

> Por qué cada columna significa lo que significa: el caso que lo destapó, lo que se midió y las reversiones.
> Movido el 2026-11-28 desde `AppOO/CLAUDE.md` § "Columnas con semántica propia". La tabla de una línea por
> columna llegó el 2026-11-29; allá queda una viñeta por columna con su regla.

## Tabla de una línea por columna

> Movida el 2026-11-29 desde `AppOO/CLAUDE.md`, tal cual estaba: con las fechas de creación y las mediciones.

| Tabla | Columna | Qué significa |
|-------|---------|---------------|
| market | `timestamp` | Última modificación de la fila **por cualquier motivo** (precio incluido). No sirve para saber cuándo se recalculó algo puntual |
| market | `inst_update` | Última corrida de `sync_13f_scores` que escribió la fila. **Columna muerta hasta el 2026-11-07** — existía en la BD y ningún código la tocaba. Solo se sella cuando hay dato real; los `skipped` quedan en NULL |
| market | `inst_ownership_pct` | % del float en manos institucionales, **de Yahoo** (`heldPercentInstitutions`). Dueño único: `sync_institutional`. Puede pasar de 1 por desfase float/holdings — la UI lo acota a 100% |
| market | `inst_score` | Score institucional compuesto. Dueño único: `sync_13f_scores`. **Va de −0,2 a 1 desde el 2026-12-23** (BACKLOG #99): el ownership entra como percentil dentro de su grupo de `sec_form` y el conteo como `log(fh_count)` sobre el log del mayor de la corrida. ~~No tiene techo~~: hasta ese día el término del log solo llegaba a 1,75. Un símbolo sin 13F (sin cusip) no lo escribe la corrida y conserva el score anterior; ese día se pasaron a NULL los 30 de la escala vieja (respaldo `market_inst_score_bk_20261223`) |
| market | `sec_form` | Formulario anual del emisor en la SEC: `10-K`, `20-F` o `40-F` (creada 2026-12-23). Lo escribe `sync_edgar_funds` con el último anual de los 4 trimestres del índice de EDGAR que ya baja para el padrón 13F. Separa los grupos del percentil de ownership, porque el ownership de un ADR es bajo por estructura. **NULL es sin dato** (un cik nuevo sin anual todavía, como XOM) y se mide en el grupo `10-K`; un formulario que no aparece en la corrida no pisa el guardado |
| market | `categoriaActivo` | Mezcla dos cosas en una columna: **cómo se valúa** (`I`/`S`/`N`, por dividendos) y **qué es el activo** (`X` ETF/fondo, `C` par cripto). `char(4) NOT NULL` — **NULL es imposible**, y el `insert` escribe `'N'` cuando el llamador la omite (`C` creada 2026-11-08). `I`/`S` sale de `valoracion_historial`: el rendimiento de 12 meses contra la media de los años completos (desde 2026-11-23) |
| market | `categoria_update` | Última vez que se recalculó `categoriaActivo` (creada 2026-08-25) |
| market_salidas | `motivo` / `lastPrice` | Por qué salió la fila de `market` y su último precio antes del borrado. `motivo` es `deslistado` o uno de la regla del universo (`preferente`, `otc`, `etf`, `sin_sector`, `no_maduro`, `fondo_cerrado`). La escribe `MarketScreen.delete(..., motivo=...)` en la misma transacción que el borrado: **si no puede registrar la salida, no borra**. `lastPrice` NULL = la fila no tenía precio. Las salidas anteriores a la creación no están (creada 2026-12-12, BACKLOG 119) |
| fund_filings | `processed` | `0` en cola, `1` cargado en `fund_holdings`, **`2` no cargable — no reintentar**: el XML no está en disco o el fondo no está registrado. Sin el 2 el filing se recorre en cada corrida sin avanzar nunca, porque `sync_fund_filings` solo reintenta la accession más reciente de cada fondo. Medido 2026-11-06: **4.152 filings atascados** así (creada la semántica 2026-11-07) |
| fund_holdings | `shares` / `value` | Una fila por fondo, cusip, `option_type` y filing, con **la suma de los renglones** del XML: un fondo reparte la tenencia en varias `infoTable` (un renglón por gestor o por discreción de voto). Hasta el 2026-12-22 `parse_13f_xml` guardaba solo el último renglón: BlackRock declaraba 24,8 M de acciones de CIG en 7 renglones y se guardaban 201. Las filas ya cargadas se corrigen con `AppTest/run_resuma_13f_holdings.py`; un XML que no está en disco deja la fila como estaba |
| fund_holdings | `value` | Valor de la posición en **USD**. La SEC lo pide en dólares desde los filings del **2023-01-03** y en miles antes; `parse_13f_xml` recibe `filing_date` y multiplica por 1.000 solo los anteriores. Hasta el 2026-11-29 multiplicaba todo, y el precio implícito `value / shares` de un filing de 2026 daba unas 1.000 veces la cotización (JNJ 254.346 contra 275). Ese día se dividieron por 1.000 las **2.367.773 filas** desde el 2023-01-03, y `market.fh_total_value`, que es su suma (1.187 filas) |
| order_trader | `sync_broker` | Si podemos creerle a la fila — **independiente de `status`** (creada 2026-08-29) |
| symbol_decision_history | `veces` / `primera_vez` | Repeticiones consecutivas colapsadas en la fila y arranque de esa corrida — `timestamp` es la última (creadas 2026-08-31) |
| diaria_performance | `Dividends` | Dividendo devengado en **fecha ex**, no cobrado. No cuadra contra el extracto IB del mismo mes |
| trazaplan | `costobase` | **Columna muerta** — se inserta en 0 y nada la actualiza. El costo base real es `tinversion` |
| symbol_decision_history | `dedup_key` | Parte estable de la decisión. **NULL = evento único, nunca se agrupa** (creada 2026-08-31) |
| incidencias | `dedup_key` / `veces` / `primera_vez` | Mismo mecanismo que `symbol_decision_history`, aplicado a las alertas. **`leida` es el borde del grupo** (creadas 2026-09-06) |
| incidencias | `notificado` | Último envío real a Telegram — el reloj de `renotify`, **independiente de la agrupación**: la fila sigue siendo una. **NULL = silencio infinito → notifica** (creada 2026-11-04) |
| fallos | `huella` / `firma` / `mensaje` / `ocurrencias` | Un tipo de fallo (ERROR o CRITICAL) de los logs de AppOO, una fila sin importar el día. `firma` es el mensaje con dígitos en `#` y hexadecimales largos en `<hex>`, **lo único que sale por el MCP**; `huella` es el sha1 de `modulo\|nivel\|firma` y es la clave única. `mensaje` es el último ejemplo crudo, que **puede traer la cuenta de IB y no sale de la BD**. `ocurrencias` son las veces desde `primera_vez`: cada corrida suma solo lo posterior a `ultima_vez` (DDL entregado 2026-12-27) |
| fin_categories | `expense_class` | Clase del gasto: `fixed` + `variable` = costo de vida base del número de libertad financiera, `extraordinary` se promedia aparte. **NULL si la categoría no es gasto** (creada 2026-09-13) |
| fin_transactions | `billing_date` | Cierre del resumen que cobra la fila. Los KPIs agrupan por `COALESCE(billing_date, date)`, nunca por `date` sola. **NULL = la fecha del movimiento ya es la del cobro** (creada 2026-09-16) |
| fin_accounts | `tracked_since` | Desde cuándo la cuenta cuenta en el histórico de Finanzas: antes de esa fecha un mes vacío no es hueco de carga. **Default 2026-01-01 = piso del módulo**, no la apertura de la cuenta (creada 2026-09-16) |
| inversion | `conid` | Listado de IB (bolsa) donde **la cuenta** operó el ticker; se conserva tras la baja. **No es "el" conid del ticker**: el mismo ticker cotiza en varias bolsas (ENB en NYSE y TSE) |
| inversion | `deuda` | Deuda de **Binance para esa posición** (`debit USDT`). Stock y FCI escriben 0, así que `SUM(deuda)` **no es la deuda de la cartera** |
| ib_flex_trades | `exec_id` | execID de TWS — el **único** identificador que cruza contra `booktrading.idtrans`, y solo desde **2024-04-02** (creada 2026-09-21) |
| booktrading | `basico` | Costo medio de la posición **después** de ese hecho, calculado **solo con datos del libro**: el divisor es su propio `stock` y el total del que se descuenta es `basico * stock` de la fila anterior. El costo del broker no entra (corregido 2026-10-29). Solo lo consume Crypto manual; Stock lee el costo de IB |
| booktrading | `sell` | Cuánto del lote ya se consumió. **`cantidad - sell` es lo vivo solo si `activa = 'Y'`** — toda query que lea la columna filtra por `activa` (corregido 2026-10-30) |
| market | `consenso_suma` | Suma de los votos activos del Consenso. **NULL = no se emitió Señal** (menos de `MIN_VOTOS_SENAL = 3` votos con dato, tag `— S/D`). Un 0 ahí entraría al modelo Buy vía `load_consenso_features` como una Señal neutral **medida** (semántica 2026-11-07). **También es NULL en todo el universo** (`encartera` NULL): `refresh_consenso_tags` solo calcula la Señal de la cartera y la ex-cartera (Y y N desde 2026-11-23) |
| market | `encartera` | Si **esa cuenta** tiene posición viva del símbolo. La sube a `'Y'` `dividends_en_market_stock`; la baja a `'N'` `update_inversion`. **NULL = símbolo del universo que nunca estuvo en cartera** — 1.298 de 1.359 filas (semántica 2026-11-08). **Una `'N'` sin operaciones en `booktrading` vuelve a NULL** en cada ciclo de Stock (`baja_excartera_sin_operaciones`, con alerta `datos`): cuando un ticker cambia, `rename_symbol` lleva las operaciones al nuevo y el viejo puede tomarlo otra empresa, que heredaba la marca, la Señal y la candidatura de `select_candidatos_ia` (caso GOLD, 2026-11-29; 0 de 22 ex-cartera ese día) |
| market | `reingreso` | **`'N'` = ex-cartera que no queremos de vuelta**: `select_candidatos_ia` no la propone. **NULL = puede volver.** La pone siempre una persona, desde el menú de la columna Symbol del Screener (`set_reingreso`), y solo sobre `encartera = 'N'`. Recomprar la borra: `dividends_en_market_stock` la limpia en cada ciclo para lo que está en cartera. En la columna Cart del Screener se ve `✗` en vez de `N` (desde 2026-12-07) (creada 2026-11-22, en uso desde 2026-11-23) |
| market | `reingreso_motivo` / `reingreso_update` | Por qué se puso la marca, escrito por quien la puso, y cuándo se puso **o se quitó**. Al quitarla el motivo vuelve a NULL y la fecha queda sellada (creadas 2026-11-22) |
| market | `sharesOutstanding` / `floatShares` | En Stock son acciones emitidas y float; en cripto (`categoriaActivo='C'`) son el `totalSupply` y el `circulatingSupply` del par. Se **reutiliza** la columna en vez de crear una de supply: es el mismo concepto de unidades existentes (semántica 2026-11-08) |
| market | `volume` / `averageVolume` | `bigint`, no `float`: son conteos como el supply y `float` es exacto solo hasta 2^24 — **28 filas de `volume` y 25 de `averageVolume` lo pasaban** (peor caso INTC 173.770.300 → ...304). **En cripto el volumen de Yahoo viene en USD, no en unidades** (semántica 2026-11-08) |
| market | `lastPrice` | En Stock sale de `currentPrice` de Yahoo; en cripto de `regularMarketPrice`, porque **`currentPrice` no existe en el `info` de un par** y leerlo habría escrito 0 (semántica 2026-11-08) |
| valoracion_historia | `consenso_tag` / `consenso_suma` | **Copia** de `market` el día de la foto, no un cálculo. Existe para `encartera` Y y N; **NULL en el resto del universo**, que no tiene Señal calculada (semántica 2026-11-23) |
| valoracion_historia | `eje_dividendo` | **0 = no paga**, es una nota medida. **NULL = sin dato**. No se promedian como lo mismo (semántica 2026-11-23). En la primera foto el 0 lo decidía el trailing de Yahoo, que viene en 0 para empresas que pagan: 194 filas en 0, y al menos 126 eran falta de dato o pagaban. **Desde el 2026-11-23 lo decide el historial** (`_paga_dividendo`, ver `categoriaActivo`) |
| valoracion_historia | `val_cobertura` | Cobertura del dividendo por ganancia o flujo. **NULL si es infinita** (nada lo cubre: la trampa queda en `val_motivos`) **o si no se mide** (sector exento, sin dividendo) (semántica 2026-11-23) |
| valoracion_historia | `trailingAnnualDividendRate` | `DEFAULT NULL`, **no el `'0'` de `market`**: en la foto un 0 significa "no paga" y "sin dato" queda NULL (semántica 2026-11-23) |
| valoracion_historia | `fx_balance` | Tipo de cambio `financialCurrency → currency` de la foto. Convierte `freeCashflow` para la cobertura del dividendo y, desde el 2026-12-29, los múltiplos de la SEC al precio de hoy del eje Valor (`_multiplos_hoy`); `totalDebt`, hasta el 2026-12-31, cuando Salud pasó a la SEC. Lo baja `tipos_de_cambio` una vez por corrida. **NULL = misma moneda o sin tasa**: en los dos casos el componente no se convirtió (creada 2026-11-25) |
| valoracion_historia | `inst_ownership_pct` / `fh_buy_ratio` / `fh_sell_ratio` / `fh_total_value` / `new_entrants` / `full_exits` | **Copia** de `market` el día de la foto, como `inst_score` y `fh_count`. Es la única historia de los valores del 13F: `market` los pisa en cada corrida. Cada foto lleva **la regla del 13F vigente ese día**, así que un cambio de regla deja una fecha de corte. **Corte del 2026-12-22:** las fotos anteriores cuentan la última fila de cada fondo sin límite de antigüedad, con las salidas por ventana de calendario y las acciones de un solo renglón del XML. `fh_total_value` está en USD en todas las fotos: la del 2026-11-23 lo trae NULL y la primera con dato es la del 2026-11-30, posterior al arreglo de `fund_holdings.value` (creadas 2026-11-28) |
| valoracion_historia | `fh_call_shares` / `fh_put_shares` / `delta_call_shares` / `delta_put_shares` / `insider_ownership_pct` / `inst_top_holder` / `inst_top_holder_shares` / `sharesOutstanding` / `analyst_rec` / `analyst_mean` / `analyst_count` / `targetHighPrice` / `targetLowPrice` / `grossMargins` / `ebitdaMargins` / `categoriaActivo` | **Copia** de `market` el día de la foto, igual que las de arriba: opciones del 13F, propiedad, analistas, márgenes y categoría. La lista vive en `_COLS_HISTORIA_EMPRESA` (`Mysql_Market.py`), compartida por la lectura y el insert. **Criterio: se guarda lo que no se puede volver a bajar**; precio, volumen y dividendos se reconstruyen desde Yahoo y no entran. Las cantidades de acciones van en `bigint`, como `volume` en `market` (creadas 2026-11-28) |
| valoracion_historia | `radar_version` | Con qué fuente se calcularon los ejes de la foto: **1 = los 5 ejes con Yahoo, y cada eje migrado a la SEC suma uno**: 2 = Valor (2026-12-29), 3 = Futuro (2026-12-30), 4 = Pasado (2026-12-30), 5 = Salud (2026-12-31). `tinyint NOT NULL DEFAULT 1`; la escribe `sync_valoracion_semanal` con `RADAR_VERSION` (`valoracion_radar.py`), así que las fotos anteriores al 2026-12-29 son 1. Sin ella la serie de cada eje cambia de definición el día de la migración y nada lo marca (creada 2026-12-13). **Corregido el 2026-12-31:** hasta ese día esta fila decía "1 = Yahoo, 2 = estados de la SEC" y que el insert no la nombraba, que dejó de ser cierto con el eje Valor |
| valoracion_sec | toda la tabla | **Una fila de la SEC por símbolo y período** (`uq_valoracion_sec(symbol, fin)`), en la moneda de los estados (`moneda`). Con `form` 10-K, 20-F o 40-F es el anual; con 10-Q, los 12 meses que cierran en ese 10-Q (anual + acumulado del año − acumulado del año anterior, con el balance del 10-Q), nunca el trimestre suelto. Desde 2026-12-16: cada corrida calcula solo el último 10-Q y la fila anterior queda, así que corriendo una vez entre dos 10-Q cada uno deja la suya; la serie empieza con el último 10-Q de cada símbolo (22 filas, una por símbolo); quien presenta 20-F o 40-F tiene solo anuales, y el `fin` de 12 meses nunca choca con un anual porque el cuarto trimestre no va en 10-Q. Precio, `mcap` y múltiplos al cierre del período (`fin`), con `fx_fin`, como los publica TradingView; `presentado` es desde cuándo la foto semanal puede usar el período. Una reexpresión pisa la fila. Hoy la escribe solo `AppTest/poc_valoracion_sec.py --guardar` con la cartera de Stock: la primera carga, del 2026-12-13, fue de 348 anuales de 38 símbolos. El paso 4 del 2026-12-13 cambió `fx_presentado` por `fx_fin` y `cobertura_fcf` (fcf / dividendos) por `payout_fcf` (dividendos / fcf), con la tabla vacía (creada 2026-12-13). Desde el 2026-12-25 **no entra el anual de una SPAC** (el fideicomiso es la mitad o más de los activos): es otra empresa, con los ingresos de la operadora como comparativo del 10-K siguiente. Las 7 filas que había (BBAI 2020, CHPT 2019–2020, LUNR 2021–2022, SMR 2020–2021) se borran a mano, con respaldo en `valoracion_sec_spac_bk_20261225` |
| valoracion_sec | `sic` / `nii` | `sic` **vacío es un dato**: sin código de actividad, y con `form` 10-K es una BDC. **NULL = no leído** de submissions. `nii` (resultado de inversión neto, después del impuesto especial si se declara) se llena **solo en una BDC**: MET y AFL usan la misma etiqueta para el resultado de inversiones de un asegurador (creadas 2026-12-13) |
| valoracion_sec | `faltan` / `banderas` | `faltan`: los campos base que la SEC no trajo para ese ejercicio. `banderas`: `hueco` (la inversión no es capex), `moneda:campo` (campo en otra moneda, descartado), `ebit_aprox` (el EBIT sale de `res_antes_imp + intereses`, así que el EBITDA no se compara uno a uno con la plataforma) e `intereses_pagados` (los intereses salen de lo pagado del flujo de caja, porque no declara el gasto) (`ebit_aprox` desde 2026-12-13, `intereses_pagados` desde 2026-12-31). **Desde 2026-12-31 `ebit_aprox` no se arma en SIC 60, 61 y 6211** (`SIC_SIN_EBIT_APROX`): en bancos, prestamistas y agentes de bolsa el gasto de intereses es el costo de la plata que prestan o con la que operan, y sumarlo arma un EBIT que no existe. Sacó 1.722 marcas (SIC 60: 1.574, 6211: 76, 61: 72); una BDC (sic vacío) y el resto del SIC 62 lo conservan, y 349 filas lo ganan con los intereses de las etiquetas nuevas. En la fila de 12 meses va también la bandera de cada alternativa que dio una de sus tres partes. De la deuda: `sin_deuda` (0 medido: ningún saldo con nombre de deuda, ni con dimensiones), `deuda_sin_leer` (NULL: hay un saldo que el mapeo no leyó; UUUU 2019 pasó de 0 a NULL, y desde 2026-12-15 lee 16,9 M con el total de su nota de deuda) y `deuda_suma` (sumada por instrumento, sin un total declarado; DLR 2016–2019 y PFLT quedan cortas porque parte de su deuda va solo con dimensiones) (desde 2026-12-14). De la auditoría (capa 1, desde 2026-12-14): `ruta:campo` (otra alternativa completa del campo, en la misma unidad, lee más de un 20% por encima de la elegida: al total le falta algo o la otra suma de más; desde 2026-12-31 no compara una alternativa de respaldo, `"respaldo": true` en las etiquetas, ni como elegida ni como otra: lo pagado de intereses y las otras formas de la caja miden algo parecido y no lo mismo, y comparadas marcaban 318 ejercicios de caja sin error en 83 símbolos, como la caja fiduciaria de AJG y AON) y `salto:campo` (en ingresos, dividendos, deuda, patrimonio o activos, el ejercicio se aleja más de 3 veces de sus dos vecinos, medido contra los activos). Desde 2026-12-15 también `nosuma:deuda`: las líneas con nombre de deuda del balance del anual (su linkbase de cálculo) pasan la deuda leída en más de un 20% y en más del 1% de los activos; ve la línea que ninguna alternativa lee (PLUG 2019–2021, TLRY 2021) y en su primera corrida marcó 5 errores reales (CIG 2022, CTRM 2019 y 2020, UUUU 2016, WKHS 2020), corregidos el mismo día en `propios` con la línea que la marca nombraba. Marcan qué mirar, no un error confirmado: la primera corrida marcó 25 ejercicios en 15 símbolos, con dos errores reales de deuda (AMT 2019, ENB 2023). Lo revisado y correcto va en `revisados` y no se vuelve a marcar; desde 2026-12-15 está, con las etiquetas de cada campo (`comunes`) y de cada empresa (`propios`), en `AppTest/etiquetas_valoracion_sec.json` |
| valoracion_sec | `payout` | **En caja:** dividendos pagados / resultado neto del ejercicio, porque es el que se arma desde la SEC. TradingView publica dos: el de 12 meses es en caja (ABEV 77,34%; con los trimestres de Yahoo da 77,8%) y el anual es dividendo por acción / BPA en USD, que necesita el dividendo por fecha ex. Cuando un pago se corre de año no coinciden: ABEV 2024 28% contra 60,20% y 2025 132% contra 112,94%, por el pago de diciembre de 2025. La validación compara contra el de 12 meses (decisión del 2026-12-14) |
| youtube_candidatos | `dividend_rate` | Dividendo anual por acción de Yahoo (`dividendRate`), en la moneda de cotización. **0 = no paga, medido**: Yahoo trae `quoteType` y omite `dividendRate`. **NULL = sin dato**: la descarga vino vacía. Lo llena `_backfill_incomplete` (`Agente_YouTubeBackfill`) sin pisar lo que ya está. El **Div %** de la ventana Candidatos YouTube no se guarda: es `100 * dividend_rate / last_price`, el mismo cálculo que el `dividendYield` de Yahoo, así que sigue al precio. Si el candidato ya está en `market`, Div $ y Div % salen de ahí (creada 2026-12-08) |
| youtube_candidatos | `val_desvio` / `val_trampa` / `val_update` | Valoración del candidato **solo por dividendo**: `valoracion_historial(info, datos)` sin pares, el mismo armado del gráfico de dividendos y del Status del Screener. `val_desvio` es el desvío del método de dividendo (NULL = no paga, traza de menos de 3 años o fondo); `val_trampa` 1 = dividendo no cubierto, 0 = cubierto, NULL = no medido. La columna **Val Div** de la ventana Candidatos YouTube muestra `literal_dividendo(val_desvio, val_trampa)`, el literal del título del gráfico. **A diferencia de los otros campos se pisa**: `load_youtube_candidatos_incomplete` vuelve a traer la fila cuando `val_update` tiene más de 7 días. `val_update` NULL = sin valorar: la descarga vino vacía y se reintenta. Una primera versión con pares (P/E y P/B) se creó y se borró el mismo día (creadas 2026-12-08) |

## `market.encartera` — los caminos de baja y el dust

**`encartera` no se bajaba en el cierre normal de una posición, y el criterio de baja era el valor,
no las unidades** (2026-11-08). `update_inversion` tiene **dos** caminos de baja y hacían cosas
distintas:

| Camino | Cuándo se dispara | Bajaba `market.encartera` |
|---|---|---|
| `baja()` | el broker **deja de reportar** el símbolo — el cierre normal | **no** |
| el umbral dentro de `update()` | el broker sigue reportándolo con valor chico | sí |

Al vender toda la posición IB y Binance dejan de reportar el símbolo, así que entra por `baja()`:
el camino que no tocaba `market`. `audit_portfolio` tampoco la baja —solo borra ETF y deslistados,
y actualiza nombre y cusip—, así que **ningún código cubría el cierre normal**. Las 14 filas de
Stock que hoy están correctas en `'N'` vienen del **saneamiento manual del 2026-08-08**, no del
código. Hoy `baja()` emite el `UPDATE` de `market`.

**Y el umbral era `mrkprice * position < 5.0`, que confunde tres cosas distintas.** Da de baja una
posición viva cuando el precio no llegó —`mrkprice` en 0 produce valor 0, que es `< 5`—, y una
compra de menos de 5 USD nace de baja en el ciclo siguiente, porque el `insert` del mismo método
escribe `iactiva='Y'` sin mirar el umbral. Hoy el criterio es `position == 0`.

Medido antes del cambio: **ninguna** posición viva estaba bajo 5 USD en los tres vehículos —la más
chica de toda la cartera es CGPTUSDT con 32,09 USD y la más chica de Stock 61,80—, así que el
cambio no mueve ningún estado hoy. Las 55 filas bajo el umbral ya estaban en `iactiva='N'` y 54
valen exactamente 0. El efecto es hacia adelante.

**El dust queda vivo a propósito.** Un residuo de 0,1 unidad valiendo centavos ahora se ve como
posición abierta en vez de desaparecer: la posición existe y es mejor que se vea.

**Y el dust vivo heredaba el precio de otra fila** (2026-11-19). `update_inversion_crypto` copiaba
`mrkprice`/`open`/`dgyp` de `self.positions` vía `buscar_ticker`, pero `self.positions` solo carga
posiciones con `costobase > 5` y `buscar_ticker` sin coincidencia devuelve la **última** fila del orden en
pantalla. Con BTC último por dGyP, 7 tokens de polvo quedaron a 63.781 USD: +90K de UnP&L ficticio en el
KPI *UnP&L vs Capital* y en *Diversificación vs Activos*. Hoy, sin coincidencia, el precio sale de
`ticker_24hr`; sin par USDT, queda el costo medio, como en el alta. `buscar_ticker` sigue devolviendo la
última fila cuando `found` es False: quien lo llame tiene que mirar `found`.


## `market.inst_ownership_pct` / `inst_score` — un escritor por columna

**`inst_ownership_pct` e `inst_score` tenían dos escritores cada una, y ganaba el que corría último**
(2026-11-07). `sync_institutional` (Yahoo, 24h) y `sync_13f_scores` (13F, 24h) escribían las dos columnas
con significados distintos: `inst_ownership_pct` era el `heldPercentInstitutions` de Yahoo (0–1) o el ratio
propio `fh_total_shares / floatShares` (sin techo), e `inst_score` era el porcentaje de Yahoo o la fórmula
de 4 términos. Medido antes del arreglo: 1.152 filas con el ratio 13F, 133 con el porcentaje de Yahoo.

**El ratio propio se eliminó porque el numerador está mal, no el divisor.** El 13F agregado duplica
acciones —co-filers y custodios reportan las mismas— y no se puede deduplicar desde los filings. Medido:
GS sumaba 566,6M de acciones entre 3.375 fondos contra ~295M existentes → ratio **1,92** contra el
**0,765** real de Yahoo; PEO daba **18,95** contra 0,386. No es antigüedad de los filings (3.314 de los
3.375 fondos de GS filearon en 2026, aportan 566,3M de los 566,6M) ni duplicados de carga (0 filas
duplicadas en `fund_holdings`). Con el `floatShares` correcto de Yahoo —298.213.315— el ratio queda en
1,90: igual de absurdo.

Hoy `sync_13f_scores` **lee** `inst_ownership_pct` de la fila para su término del 40% y no la escribe;
`sync_institutional` dejó de escribir `inst_score`. Efecto: el score baja en los 46 símbolos donde el
ratio pasaba de 100%. **El orden importa** — `sync_institutional` primero, `sync_13f_scores` después,
o el 40% calcula en cero.

**Y el orden no estaba garantizado por nada: hoy se verifica** (2026-11-10). Los dos son
`@wait_rate(86400)` independientes, pero **`Agente_13FScores` lleva `ventana=(0, 6)` y el de ownership
no**, así que la hora del ownership deriva cada día y tarde o temprano cae dentro de esa franja. Medido
el 2026-11-07: `inst_update` quedó en 09:30 y `market.timestamp` en 14:04 → **1.172 de 1.294 scores**
calculados contra el ownership del día anterior, sin que ninguna columna diga contra qué versión del
otro dato se calculó.

**La marca de “última corrida de ownership” ya existía: es el `last_run` que `wait_rate(persist=True)`
escribe en `tmp/agents_schedule.json`.** No hizo falta columna nueva. `sync_13f_scores` lee
`Agente_InstitucionalScore` de ese JSON y mide la antigüedad:

| Antigüedad del ownership | Qué hace |
|---|---|
| ≤ `_OWNERSHIP_FRESCO_H` (24 h) | calcula normal — el dato es de este ciclo |
| 24 h a `_OWNERSHIP_TOPE_H` (48 h) | **difiere: no escribe nada** y loguea a WARNING. El turno se pierde |
| > 48 h | **calcula igual** y loguea a ERROR, con la nota `OWNERSHIP VENCIDO` en el log del agente |

**El tope de 48 h no es prudencia genérica: sin él 37 símbolos quedan sin score para siempre.** De los
**1.185** con `fh_count > 0`, **37 tienen `inst_ownership_pct` NULL o 0** porque Yahoo no se lo
devuelve nunca — AL con 524 fondos, SEE 509, NSA 446, TGNA 388. Diferir sin techo los deja fuera de
forma permanente, que es peor que el desfase que la guarda arregla: hoy esos 37 sí tienen score, con
el término del 40% en cero (AL = 1,2836).

**El diferimiento cuesta 24 h, no menos** — la `ventana=(0, 6)` le da al score una sola oportunidad
por día. El costo es bajo igual: un `inst_score` NULL se lee como `0.0` (`Class_Screener.py:1965`,
`inst_score or 0.0`) y **no entra a los 7 votos del Consenso**; solo apaga el `Inst Señal` de la
ventana de cartera. Un día sin score no inyecta un voto falso.

**Si el JSON no se encuentra, no difiere.** `read_json_tmp` devuelve `{}` ante cualquier error, así
que `ts_own` queda en 0 y la guarda no se aplica — ante la duda se calcula, nunca se bloquea el
pipeline por no poder leer una marca. Verificado: con el cwd de la app el JSON trae las 41 claves y
`Agente_InstitucionalScore` = 2026-11-09 18:06 (18,7 h → calcula).

`floatShares` sigue descargándose para la Rotación del Screener, pero **ya no es divisor de nada**: está
poblado en solo 30 de 1.361 filas de `market` y 1.241 caen al `sharesOutstanding`.


## `market.categoriaActivo` y `categoria_update`

**`categoria_update` — por qué existe.** `Agente_DividendStatusScreener` ordenaba los ex-cartera por
`lastPrice DESC` con `LIMIT 150`, así que repetía siempre los mismos 150 símbolos más caros y dejaba
~1170 sin recalcular nunca. Caso testigo: `C` (Citigroup) quedó en `'I'` con la traza congelada en
2024 (precio 57.67) mientras cotizaba a 132.95, donde corresponde `'S'`. Ahora la selección ordena por
`categoria_update ASC` (NULL primero) y el agente corre cada 3 días → los ~1320 ex-cartera rotan
completos en ~27 días. La sellan los dos caminos que escriben categoría:
`sync_dividend_status_screener()` (ex-cartera) y `dividends_en_market_stock()` (en cartera).
El comentario de la columna en MySQL repite este motivo — `SHOW FULL COLUMNS FROM market`.

**Regla: una descarga vacía nunca degrada `categoriaActivo`.** Ambos caminos reescribían la categoría
en cada corrida y bajaban a `'N'` cuando Yahoo no devolvía dividendos, mandando activos `'I'`/`'S'` al
universo de GainsCapture (que solo debe tomar `'N'`). Hoy la categoría solo se escribe si hay dato
real; si no lo hay se conserva la vigente y solo se asigna `'N'` a símbolos que aún no tienen ninguna.
Que no pague sí escribe `'N'`: es un hallazgo, no un fallo de descarga. Hasta el 2026-11-23 lo decidía
`trailing_annual == 0`; ver la reversión abajo.
La fecha, en cambio, se sella **siempre** — un símbolo que falla debe irse al final de la cola o los
fallos repetidos bloquean la rotación.

Desde el 2026-11-23 la misma regla cubre una valoración que no decide. Si la traza es corta o el dividendo es
incoherente, `valoracion()` devuelve `categoria` `None`, y eso se trata igual que una descarga vacía: se conserva la
vigente.

**Revertido el 2026-11-23: el `trailing_annual == 0` de Yahoo no es un hallazgo.** Yahoo devuelve `0.0` escrito
para empresas que pagan: BDX, con `dividendRate` 4,24, y ERIC, con 0,32. ASH lo devuelve en 0 de forma
intermitente. Con esa regla había **56 ex-cartera que pagan clasificadas `'N'`**, ninguna en cartera. Detalle y
lugares en `Doc/plan-valoracion.md` § 9.3.

**Cerrado el mismo día: si paga lo decide el historial.** `_paga_dividendo(traza, dividendRate)`
(`AppValuations/valoracion_radar.py`) es el único criterio. Lo usan la categoría (`valoracion()`) y el eje Dividendo
de la foto semanal:

| Historial | `dividendRate` | Resultado |
|---|---|---|
| Sigue pagando: 12 meses, este año o el anterior (`_sigue_pagando`) | cualquiera | paga |
| Sin pagos recientes | vacío o 0 | `'N'` y eje 0 |
| Sin pagos recientes | > 0 | no decide: se conserva la vigente y el eje queda NULL |
| Sin traza | — | no decide |

El trailing ya no decide si paga en ningún camino. Se sigue guardando en su columna, y en la prueba de cobertura
entra como dividendo de respaldo cuando falta `dividendRate` y las monedas coinciden.

Para que el criterio funcionara hubo que cambiar tres cosas más:

- **La traza no tenía los años sin pago del final.** `serie_rendimiento_anual` agrupa por año los pagos que hay. Por
  eso quien dejó de pagar en 2023 tenía el año anterior con pago y "sigue pagando" daba True. Hoy los años hasta el
  anterior entran con 0. Los huecos del medio ya entraban en 0.
- **La traza vacía se guarda cuando decide `'N'`.** La foto semanal lee de `market` sin descargar: sin traza el eje
  quedaría NULL en vez de 0.
- **El lazo de cartera de `DashMain` exigía `dividendYield`.** Yahoo lo omite en quien no paga, así que esas
  posiciones nunca recibían categoría ni traza. Hoy exige `quoteType`. Medido antes del cambio: 15 posiciones de
  Stock sin traza y con trailing 0.

El efecto aparece en la corrida siguiente de cada camino: la cartera en el ciclo del panel, la ex-cartera con la
rotación de `categoria_update` (unos 27 días). Hasta que les llegue la rotación, las 63 filas del universo sin traza
y con trailing 0 pasan del eje 0 a NULL.


## `categoriaActivo = 'C'` — pares cripto

**`categoriaActivo = 'C'` — un par cripto necesita marca propia porque el default es la peor casilla**
(2026-11-08). La etapa 4 de [[plan-market-crypto]] le da fila en `market` a los 12 pares de cartera, y
la columna es `char(4) NOT NULL`: no hay "sin categoría". Lo que había que evitar es el default —
`MarketScreen.insert` escribe `'N'` cuando la categoría no viene en `upd` (`Mysql_Market.py:149`), y
`'N'` es justo la categoría que consume GainsCapture, así que el par nacía en la peor casilla posible.
`'C'` sigue el criterio **ya vigente** de `'X'` para ETF: la columna mezcla tipo de activo con
valuación desde antes, no es un criterio nuevo.

**Los filtros son listas negras, así que `'C'` no excluye nada por sí sola** — hay que agregarla query
por query. Tres la necesitaban y tres no:

| Query | Decisión |
|---|---|
| `select_screener_ex_cartera` | **se agregó** — alimenta `Agente_DividendStatusScreener`, que le calcularía una categoría de dividendos al par y **pisaría la `'C'`** |
| `load_symbols_needing_fundamentals` | **se agregó** — cripto no tiene `country`/`sector`/`industry` en Yahoo, así que se seleccionaría en cada corrida y nunca completaría |
| `select_top_marketcap` | **se agregó** — competiría con las acciones en el mismo ranking de marketCap. El método se borró el 2026-12-08: nadie lo llamaba |
| `load_cartera_inst` | se deja, y ahora **se pide la `'C'` a propósito**: es la fuente de la ventana Señal Cripto. Hasta el 2026-11-09 se documentó acá como `load_consenso_cartera`, **un método que no existe** |
| `select_candidatos_ia` | se deja — exige `consenso_suma >= n`, que en cripto es NULL |
| dict de rotación/ownership | se deja — inocuo |

**La Rotación de cripto no puede dividir por el supply: el volumen de Yahoo está en USD.** Es el mismo número
que `volume24Hr`, y `volume / marketCap` es exactamente el `volume24HrMarketCapPercent` del propio `info`
(verificado en BTC). Dividir USD por unidades daba BTC **831** → `⚡ EXTREMA` permanente. Por eso
`rotacion_tag()` tiene rama propia que divide por `marketCap`, **y los umbrales también son propios**: los 17
pares medibles del
2026-11-08 caen entre **0,0111 (BTC) y 0,2441 (FDUSD)**, o sea los 17 en `— BAJA` con el corte 0,3 de las
acciones. Los cortes `0,20 / 0,10 / 0,04` reparten 2/3/3/9.

Dos de los 19 pares **no tienen perfil en Yahoo**: `CHIPUSDT` (`quoteType` NONE, 0 de 10 campos) y
`AIGENSYNUSDT` (404, `Quote not found for symbol: AIGENSYN-USD`). El `.get()` sin default más el salto de
`None` los deja **NULL, no 0** — una descarga vacía no degrada el dato. **Punto de atención:**
`audit_portfolio` **borra de `market`** las filas cuyo `quoteType` es falsy o `"NONE"`; hoy corre con la
cuenta de Stock, así que los pares de `B0000001` quedan fuera de su alcance, pero la exposición es real si
alguna vez corre con una cuenta de cripto.

`_get_pendientes_query`, `_DIV_CATS` (`Class_Screener.py:1070`) y el gate del gráfico de dividendos
del popup (`Class_customer.py:5167`) **no se tocaron**: los tres matchean por lista blanca
(`'X'` o `I`/`S`/`N`), así que `'C'` queda afuera sola — y eso es lo correcto en los tres casos.


## `trazaplan.costobase`

**`trazaplan.costobase` no se usa — el costo base del paso es `tinversion`.** `insert_trazaplan()`
la escribe literalmente en `0` y ningún camino la actualiza después; los valores que traen las filas
viejas vienen de un camino que ya no existe (meta 5 y meta 6 comparten el mismo 43984.9). El dato vivo
lo escribe `update_plan()` en `tinversion`.

Importa porque dos consumidores la usaban como "¿esta fila tiene datos?": la tabla del plan
(`Class_gestion.py`) y `chart_trazaplan()`. Con eso el paso en `Ejecucion` —el año fiscal en curso—
se veía vacío y sin barra en el gráfico **los doce meses**, aunque `update_plan()` le estuviera
acumulando el extracto en cada cierre. Corregido 2026-09-02: ambos filtran por `tinversion`.

No se borró la columna: las filas `Cumplido` históricas la traen con dato y nadie verificó qué
significaba ese número. Se marca muerta y no se lee.


## `order_trader.sync_broker`

**`order_trader.sync_broker` — status dice qué contestó el broker, sync_broker si le llegamos a preguntar.**
Son dos preguntas distintas y estaban en una sola columna. `status` traduce al broker
(`Submitted`/`Filled`/`CANCELED`); `sync_broker` dice si la fila refleja algo confirmado.

| Valor | Qué pasó | Cómo lo trata el gate |
|---|---|---|
| `OK` | El broker devolvió `id_order` — la fila es fiable | Según `status`, como siempre |
| `SIN_CONFIRMAR` | La orden salió pero el broker no devolvió `id_order` | **Cuenta como comprometida**, sin mirar `status` |
| `HUERFANA` | Se buscó en el broker y no apareció tras el plazo de gracia | Deja de contar |

Existe por el gate cruzado H5. `qty_comprometida_sell()` suma las SELL vivas de `order_trader` antes
de que Preservation o GainsCapture emitan, así que la tabla tiene que ser el censo completo de lo
comprometido. No lo era: el camino `[STATE-PRESERVED]` de `_preservation_run_vehiculo()` manda el STOP
a IB **antes** de escribir la fila, y cuando el `order_id` no volvía no escribía nada. El STOP quedaba
vivo en el broker e invisible para el sistema — un fantasma que el gate no veía y contra el que
GainsCapture podía vender las mismas acciones.

No se resolvió con `status` para no mezclar dos semánticas: un `status` inventado ("PENDIENTE") mentiría
sobre lo que dijo el broker, que es justamente lo único que `status` debe decir.

`SIN_CONFIRMAR` cuenta como comprometida a propósito: ante la duda el gate bloquea de más, nunca de
menos — perder una venta es barato, comprometer acciones que no existen es lo que H5 existe para evitar.
`resolve_unconfirmed_orders()` (`Mysql_OrderTrader.py`, llamada desde `Agente_SyncOrders` cada 300s) la
resuelve contra el broker del vehículo. No puede cruzar por `clientOrderId` — ese es el dato que falta,
y por eso `sync_orders_from_ib()` nunca la encuentra —, así que cruza por símbolo y precio de disparo,
igual que el reintento `[RETRY-OK]`. Tras una hora sin aparecer la marca `HUERFANA`: el broker publica
la orden apenas la acepta, así que no estar significa que nunca entró **o** que ya se ejecutó. Los dos
casos no se distinguen sin consultar ejecuciones y para el gate dan lo mismo — en ninguno quedan
acciones comprometidas hacia adelante. Se loguea a ERROR porque el segundo caso sí importa para la
auditoría.

**Corregido el 2026-09-07 — antes solo servía a Stock.** Se documentaba que el método "resuelve contra
IB" y que el disparo se reconstruía desde `price` como `stop * 0.99`. Las dos cosas dejaron de valer:

- Consultaba `ib_client.get_preservation_stops()` en duro y se lo llamaba **solo desde la rama IB** de
  `Agente_SyncOrders`, con la `account` de Stock. Una fila de Crypto ni siquiera entraba en el
  `SELECT`: no se confirmaba, no llegaba a `HUERFANA`, y el símbolo quedaba comprometido de forma
  permanente para Preservation y para GainsCapture. Hoy `Class_ApiBinnace` implementa el mismo
  `get_preservation_stops()` que IB —{symbol, order_id, stop_price, status}— y el método recibe
  `client` y `vehiculo`, sin saber contra qué broker cruza.
- La reconstrucción `price / 0.99` daba por hecha una holgura fija. Con `stop_limit_pct` configurable
  por vehículo (`parameters.preservation`) el cálculo queda mal apenas se afina el parámetro, y mal
  hacia atrás para las filas ya escritas. El disparo sale ahora de `json_detalle.resultado.stop_final`,
  que es el valor exacto que se envió; las filas viejas sin ese dato caen al cálculo anterior. La
  tolerancia pasó a relativa (0,5%) — un margen fijo de centavos no significa lo mismo en una acción
  de 700 que en una cripto de 0,0004.

El comentario de la columna en MySQL repite este motivo — `SHOW FULL COLUMNS FROM order_trader`.


## `diaria_performance.Dividends`

**`diaria_performance.Dividends` es devengo en fecha ex, el extracto IB es caja.** Los dos números
son correctos y no cuadran entre sí: comparar el mes contra el mes da ~40% de desvío y parece un
agujero de datos. Medido sobre julio 2026 — ex-dividendos de julio **123,56**, pago IB de julio
**204,41**; ex-dividendos de **junio** **209,14** contra ese mismo pago: **2,3%**. El desfasaje es el
lag ex-date→payment, típicamente el mes siguiente.

La fecha ex es la que corresponde acá: yfinance la devuelve así y es donde cae el precio. Acreditar el
dividendo en fecha de pago dejaría la serie con un pozo sin contrapartida el día ex y un salto
injustificado semanas después — el retorno total del período quedaría igual, pero ninguno de los dos
días diría la verdad.

**No se reconcilia contra el extracto sin desplazar el mes.** Una purga y reconstrucción completa del
tramo (`AppTest/run_rebuild_diaria_cartera.py`, `accion="cartera"`) devolvió exactamente los mismos
123,56: no había nada roto que arreglar. El residuo de 4,73 sobre el mes desplazado queda sin
atribuir — candidatos: retención en origen de los ADR (TU, BABA, ABEV, PBR) o un ex-date de junio que
paga en agosto. Se cierra con el detalle por símbolo del extracto, no con más reconstrucciones.


## `symbol_decision_history.veces`

**`symbol_decision_history.veces` — la tabla contaba turnos del agente, no hechos.** En modo
`SUPERVISADO` GainsCapture propone y espera autorización, así que repite la misma recomendación
en cada turno: 16 de las 64 filas acumuladas eran "vender clase 100%" sobre ADAUSDT del mismo
día. Consolidando, quedaron **9 filas**.

`dedup_key` la arma el que llama con la parte estable de la decisión (`accion|escenario`,
`stop|urgencia`) porque el `mensaje` trae el ROI del momento y la prosa de Claude, que cambian
siempre. Los tags de acción real (`ENVIADA`, `FILLED`, `EXIT`, `CANCELLED`) no la pasan: cada
orden es un hecho único.

Una corrida se cierra cuando cambia la decisión **o cuando aparece una orden nueva en
`order_trader`, la haya emitido el agente o no** — BTG se vendió a mano el 25/08 mientras el
agente seguía recomendando vender, y sin ese corte la fecha "hasta" se estira por encima de una
decisión ya tomada. Los comentarios de las columnas en MySQL repiten este motivo.


## `incidencias` — agrupar y notificar

**`incidencias` — el panel de Alertas estaba inutilizado, no solo ruidoso.** Medido el 2026-09-06:
1870 filas, **1794 pendientes**, ~30 por día. `⚠️ IB Gateway caído — reconectando en 30s` sola era
**1238 (66%)**. Como `get_incidencias` lee `LIMIT 200`, **181 de las 200 filas visibles eran esa
línea**: se veían 5 hechos distintos y ~1594 incidencias pendientes no se renderizaban nunca.
Consolidando quedaron **72 pendientes** — 6 agrupadas y 66 hechos únicos que antes estaban tapados.

`dedup_key` la arma el emisor con la parte estable del hecho (`ib_gateway_down`, `ntp_drift`,
`fci_blocked`). El `msg` no sirve de clave: lleva el dato del momento —los ms de deriva NTP iban en
el texto y habrían generado 30+ grupos para un solo hecho—, así que el mensaje que se conserva es el
**último**, no el primero: qué banco está bloqueado hoy dice más que cuál lo estaba en julio.

**`leida = 0` es la condición de agrupamiento, y por eso `leida` es el borde del grupo.** Marcar la
fila leída cierra la corrida: la próxima aparición abre fila nueva y **vuelve a notificar por
Telegram**. Es lo que hace que "leída" signifique *ya me hice cargo* y no *no me lo muestres más*.
Mientras la fila sigue pendiente, la repetición suma en `veces` y **no se reenvía a Telegram** —
`add_alert()` corta antes de encolar; el estado ya está reportado. **Matizado el 2026-11-04:** eso
vale mientras el emisor no pase `renotify`, que sigue siendo el default; con `renotify` el aviso
vuelve a salir pasado el plazo y sin abrir fila nueva (ver abajo).

El único punto de entrada es `DataHub.add_alert()` → `BDsystem.insert_incidencia()`, que devuelve
`(id, veces, notificar)`. Un hecho único —una orden, un repago— va sin clave y nunca se agrupa.

**`add_alert(registrar=False)` manda el mensaje y no deja fila** (2026-09-22). Es para reescribir en
el chat un hecho **ya registrado** cuyo texto cambió — el refresco de una propuesta de GainsCapture,
que reemite el precio del momento. `dedup_key` no sirve para eso: agrupa bien en la tabla pero corta
el envío cuando `veces > 1`, que es justamente lo que hay que actualizar. Consecuencia a tener
presente al contar filas: un mensaje del chat puede no tener incidencia propia.

**`renotify` separa notificar de agrupar** (2026-11-04). El agrupamiento arregló el panel y dejó muda
la alerta: `ib_sso_expired` quedó pendiente desde el 2026-10-23 y acumuló **862 caídas con un solo
aviso**; `ib_gateway_down` 516 desde el 08-09; `fci_blocked` 1195 desde el 24-07. Reiniciar la app no
reabre el canal — el reenvío del arranque busca `enviado_tg=0` y esas filas ya estaban en 1 —, así
que el silencio sobrevivía a todo menos a marcarlas leídas a mano. Para un estado que va y vuelve
*"ya te avisé"* no es la pregunta; la pregunta es *"¿hace cuánto?"*.

Con `renotify=<segundos>` la repetición sigue siendo **una sola fila** y sigue sumando en `veces`,
pero vuelve a salir por Telegram si el último envío real fue hace más de ese plazo. El plazo se mide
contra `notificado`, que vive en la BD: a diferencia del throttle en memoria que tenía `DashMain.py`
—eliminado en el mismo commit— **sobrevive al reinicio**. `notificado IS NULL` cuenta como silencio
infinito y notifica: ante la duda se avisa de más, nunca de menos. Lo mide `TIMESTAMPDIFF` **dentro
de MySQL**, no restando `datetime.now()` — el servicio corría en UTC−4 (Venezuela) con Windows ya en
UTC−3, así que mezclar relojes regalaba 3600 s exactos y `renotify=3600` habría renotificado siempre.
El desfase se cerró el mismo día (`SET PERSIST time_zone='-03:00'`, desvío 3600,9 s → 0,4 s), pero la
regla queda: **el que sella la fecha y el que la mide tienen que ser el mismo reloj.**

**Y habilitó `dedup_key` donde antes no se podía poner.** La propuesta de GainsCapture se emitía sin
clave a propósito: agrupar cortaba el envío y el usuario tiene que poder autorizarla. Con `renotify`
esa objeción desaparece — FIRY había abierto **41 filas** entre el 22-09 y el 03-11 por re-evaluarse
~1 vez por día, todas el mismo hecho.


## `fallos` — una fila por tipo de fallo (2026-12-27)

**La firma es la `dedup_key` de un log**, que nadie arma a mano: el mismo fallo trae cada vez otra cuenta, otro
monto u otro puerto. En la prueba sobre los logs del deploy, 668 registros quedaron en 36 tipos, y las pérdidas de
sesión SSO de IB son uno solo.

**Un tipo es una fila, sin importar el día.** Lo decidió el usuario el 2026-12-27, antes de crear la tabla: un fallo
que se repite una semana queda con su primera vez, su última vez y las veces, no con siete filas. El primer DDL de
ese día era una fila por día y huella; no llegó a crearse. Lo que no se guarda es la tendencia por día.

**`mensaje` nunca sale de la BD.** Es el texto crudo y puede traer la cuenta de IB. `estadoFallos`
(`server-api/lib/procesos.js`) no lo selecciona, así que no llega ni al MCP ni al tablero: el repo de MyNode es
público y el tablero se lee desde Claude.

**`ultima_vez` es la marca hasta donde se contó, y por eso lleva milisegundos.** Cada corrida de
`Agente_FallosLog` relee todos los logs pero suma solo los registros posteriores a la `ultima_vez` guardada de su
tipo: volver a correr no duplica, y un log que rotó no baja lo contado. El upsert suma solo si lo enviado empieza
después de la `ultima_vez` guardada, y la mueve recién después. Lo que se pierde es lo escrito entre la última
lectura y el borrado del log común al arrancar la app; por eso el agente corre cada 6 h.

Diseño, alertas y lo que no se guarda (`WARNING`, `tipo`, `resuelto`): [[spec-autoremediation]].


## `inversion.divisa` / `factor_cambio`

**`inversion.divisa` / `inversion.factor_cambio` — son el recibo, no el pendiente.** La tabla
`inversion` guarda **siempre USD**, para todos los vehículos. Los KPI del panel (Total dGyP, Total
Inversión, UnP&L, Deuda) suman entre vehículos sin mirar la moneda, así que un vehículo que
escribiera en moneda nativa contaminaría el consolidado sin que nada lo detecte.

`divisa` y `factor_cambio` registran la conversión **ya aplicada** — sirven para reconstruir el valor
nativo cuando la UI lo necesita (la pestaña Ars multiplica por `factor_cambio` para mostrar pesos).
**No** son "lo que falta aplicar": multiplicar de nuevo al consumir duplica la conversión.

La conversión vive en `posicion_a_usd()` (`Modulos_Utilitarios.py`), que cada `struct_positions_*`
llama antes de devolver la posición. Antes cada vehículo dividía por su factor a mano — BBVA.ARS lo
hacía bien, pero nada obligaba a que un vehículo nuevo se acordara. `factor_cambio = 0` marca una
fila que quedó en moneda nativa por falta de tasa (queda loggeada, no pasa silenciosa).


## `inversion.dgyp` y el panel de Stock

**`inversion.dgyp` es siempre el total diario de la posición** (corregido 2026-08-26). Hasta ese
día BBVA.ARS escribía el delta **por unidad** — `struct_positions_fci()` hacía `mrkprice - open` sin
multiplicar por `position` — mientras Stock y Crypto escribían el total. Con eso `SUM(dgyp)` →
`total_ganancia_dia` de `get_totales_inversiones()` sumaba dólares con dólares-por-cuotaparte y no
significaba nada; el consumidor es `Class_Analisis.py:1411`. El panel KPI no se veía afectado porque
usa `DataHub.manager_GyP[vehiculo]["dGyP"]` y el camino ARS multiplicaba por `position` en
`change_a_ARS()` antes de publicarlo.

Hoy `struct_positions_fci()` devuelve `(mrkprice - open) * position` y `change_a_ARS()` acumula
`keys["dgyp"]` directo. Efecto visible: la cabecera de la pestaña Ars muestra el dGyP total en pesos,
no la suma de deltas por cuotaparte. Las filas viejas se corrigen solas — `update_FCI_en_positions()`
reconstruye la posición en cada ciclo.

**El `dgyp` del panel de Stock tenía tres escritores con tres fórmulas, y dos se pisaban cada 60 s**
(2026-11-10). El síntoma era que el número daba saltos grandes y casi nunca coincidía con la app móvil
de IB:

| Escritor | Fórmula (al diagnosticar) | Referencia |
|---|---|---|
| websocket `procesa_stock` (`DashMain.py:424`) | `change * stock` | **campo 82 de IB** = last − cierre anterior |
| `update_inversion_stock` (`DashMain.py:1561`) | `(mrkprice − open) * position` | **`open` del día, de Yahoo** |
| fallback sin auth (`DashMain.py:3014`) | `(last − xopen) * qty` | el `open` que dejó el último escritor |

**La cifra de la app móvil es el campo 82** — IB lo llama *Change* y es contra el **cierre anterior**.
El camino de portfolio usa el **`open` del día**, así que difiere en el **gap de apertura × cantidad**;
y ese `open` sale de `yf_activo.get("open", 0)` vía `CacheHut`, que puede traer el de un día previo.

Lo que destapó el caso fue `a08f2e2` — el arreglo de la cantidad congelada tras una compra. La línea
1561 ya existía, pero su `p` sólo iba a la BD; el commit agregó la llamada a
`update_symbol_en_positions`, que **escribe 13 campos, no sólo la cantidad**. Con eso cada ciclo de
`api_vehiculo_iteractive` pisaba el panel con la fórmula 2 y cada tick lo devolvía a la 1: el panel
alternaba entre dos números distintos. No rompió el dGyP — le conectó al panel una segunda fórmula que
ya estaba mal.

Hoy `update_symbol_en_positions(struct, solo_portfolio=False)` separa los dos dueños. Con
`solo_portfolio=True` —el único llamador que lo pasa es el camino de portfolio— los campos de precio
(`mrkprice`, `open`, `dgyp`) **quedan en manos del websocket** y no se pisan; `mktvalue`,
`unrealizedpnl` y `retorno` **sí se recalculan**, con el precio que ya tiene la fila, para que una
compra mueva el valor sin esperar un tick. El `mrkprice` del portfolio entra sólo como respaldo
(`position.get("mrkprice") or struct["mrkprice"]`), para la fila que todavía no recibió ningún tick.
Es la regla que ya estaba escrita en el comentario del propio websocket: *la cantidad y el costo son
datos de portfolio, no de precio*.

El KPI del panel se arregla con esto: `header_panel()` suma `position["dgyp"]` de `self.positions`
hacia `DataHub.manager_GyP[vehiculo]["dGyP"]`.

**Y el `inversion.dgyp` de la BD pasó a medirse contra el cierre anterior, el mismo día.** La fórmula 2
es la que persiste la columna, así que `SUM(dgyp)` → `total_ganancia_dia` de `get_totales_inversiones()`
**no era el P&L diario de IB**: le sobraba o le faltaba el gap de apertura. Medido sobre las 41
posiciones de Stock antes del cambio: el guardado era **−248,62**, que coincide **exacto** con el
recálculo contra el `open` —un solo escritor, coherente—, mientras contra `previousClose` daba
**−385,40**: **136,78 USD** de desvío. El caso más grande es VALE, **−3,71** contra **−35,64**.

El dato ya estaba en memoria: `yf_activo` trae `previousClose` y `get_dividends_yfinance` ya lo leía,
así que el cambio **no agrega descargas ni consultas**. La cascada es `previousClose → open` porque un
0 se lee como *no se movió hoy*, que es peor que la base menos exacta — medido: **3 posiciones**
(XIFR, MPT, BTG) tenían el `open` en 0 y por eso su `dgyp` guardado era **0,00 siempre**.
`p["open"]` conserva su significado; lo único que cambió es la base del `dgyp`.

**Reversión anotada — la reserva que frenaba el cambio era falsa.** Se dejó escrito que movía "un
número que se compara contra histórico". No hay tal histórico: `inversion` tiene **114 filas y 114
tickets distintos, 0 duplicados**, y el `timestamp` de todas estaba a minutos de la medición — es la
**fila viva** de cada posición, reescrita en cada ciclo. La serie diaria vive en `diaria_performance`.

**Punto de atención — el fallback sin auth sigue en la base vieja.** `DashMain.py:3028` lee
`position.get("open", 0)` de la fila en memoria y `inversion` no tiene columna de cierre anterior. Solo
corre cuando IB no está autenticado; no se tocó. Scripts de la medición:
`AppTest/diag_inversion_dgyp.py` y `AppTest/diag_dgyp_gap.py`.

**Matizado el 2026-11-20 — el respaldo lo decide el socket, no la sesión.** El precio de Stock tiene dos
caminos: con el socket de IB vivo lo pone cada mensaje (`procesa_stock`); sin él, `ib_offline_sync` baja
yfinance cada 5 min y `update_widget` lo aplica cada segundo. El que elegía entre los dos era
`IClient.authenticated`, que **solo `create_session()` pone en True y nada vuelve a False** (el tickle
corre sobre otra instancia de `IB()`). Arrancar sin IB funcionaba; **una caída de IB durante el día
dejaba el panel congelado** sin pasar nunca a yfinance. Hoy los dos puntos (`schedule_ib_offline_sync` y
`update_widget`) miran `DataHub.ws_stock_connected`, que baja al terminar `websocket_loop` — y el watchdog
lo termina tras 5 min sin `smd+` con el mercado abierto. El resultado del respaldo sale por
`IBroks_Client` con los símbolos sin precio: por `ClassMyOrders` (en ERROR) no llegaba a ningún log, y el
11-20 no se pudo saber si había corrido.

**Corregido el 2026-11-23 — `solo_portfolio` no cubrió el dividendo, que también tenía dos escritores con
unidades distintas.** La columna *Dividendos* del panel es el **total anual de la posición**: acciones ×
dividendo anual por acción. El websocket lo manda así (`amount_div * stock`), pero el camino de portfolio
pasaba `p["dividendo"]`, que es **por acción** (`dividendRate`). Desde `a08f2e2` cada ciclo de 60 s lo
escribía en el panel, y `de17c91` protegió `mrkprice`/`open`/`dgyp`, no el dividendo. Efecto: la columna
alternaba entre las dos unidades, y **sin socket quedaba fija en la de por acción** (CCI 4,25, DLR 4,88, MPT
0,36, BTG 0,08), que parecía un dividendo desaparecido. Desde el 11-20, con el respaldo de yfinance, eso es
todo el tiempo que IB está caído. Hoy el llamador pasa `pos["dividendo"] * pos["position"]`.

`p["dividendo"]` **sigue siendo por acción a propósito**: lo leen `amount_div` (que el websocket multiplica)
y `update_inversion`, que en Stock persiste `dividendo * position` (`Mysql_Inversion.py:557`). Pasarlo al total
en origen duplicaría la multiplicación en los dos.

**Corregido el 2026-11-24 — el dividendo de un ETF dependía de un precio de Yahoo que puede no venir.** En un ETF,
`get_dividends_yfinance` calcula `previousClose * dividendYield`. El `info` que `ts_yfinance_symbol` guarda en
caché toda la sesión puede venir sin campos de precio. En la corrida de las 00:37 del 2026-11-24, 10 de las 41
posiciones de Stock venían sin `open`, `previousClose` ni `exDividendDate`, pero con `quoteType`, `dividendYield`
y `dividendRate`: BABA, T, SNDL, SWK, CIG, TLT, BBAI, MPT, BTG y RIO. Las acciones no perdieron el dividendo,
porque lo toman de `dividendRate`. TLT sí, porque el ETF es el único caso que lo calcula con el precio. Su fila de
`inversion` quedó con `dividendo` en 0. Hoy, si falta `previousClose`, se usa el `mktPrice` de IB, que está
siempre y viene en la misma moneda.

- **El cálculo del ETF no cambió.** Es el mismo desde `DashMainV9_ia.py`: el trailing solo filtra a las acciones,
  nunca entró en el ETF.
- **El trailing tampoco sirve como respaldo para TLT.** Yahoo informa 2,152, mientras que el historial de 12 meses
  suma unos 3,9 y yield × precio da 3,877.
- **Sin IB el dividendo ya no depende de la BD.** En modo Offline el ciclo de portfolio no corre y el arranque
  carga `inversion.dividendo`, así que un 0 guardado quedaba en pantalla hasta que volviera IB. El cálculo pasó a
  `TickerInfo.dividendo_yfinance` (`Class_customer.py`), y lo usan los dos caminos: el ciclo de portfolio y
  `ib_offline_sync`, que cada 5 minutos ya bajaba el precio y el `info` de Yahoo. Sin IB usa el precio que acaba de
  bajar, y si el `info` no trae `quoteType` conserva el valor de la BD. El cálculo offline queda en memoria, igual
  que el precio; la BD la escribe el ciclo con IB.
- **La ventana *Diversificación vs Performance Sector* no se arregla con esto.** Lee de `market`, y
  `audit_portfolio` borra los ETF de esa tabla, así que TLT siempre salió en 0 ahí.

**Corregido el 2026-12-01 — el respaldo de yfinance abortaba antes de bajar nada.** Desde `8b0e446`
(2026-05-26), `ib_offline_sync` armaba el mapeo de símbolos de Yahoo (ABX → ABX.TO) con
`BDsystem().select_otros_activos`, un método de `PlanInversion` que `BDsystem` no tiene. El `AttributeError` salta
antes de `yf.download`, así que cada corrida terminaba sin precio, sin `info` y sin dividendo. El 2026-11-30, con el
socket de IB caído, hay 55 líneas `IBFallback yfinance: ... has no attribute 'select_otros_activos'` en el log común,
entre las 13:54 y las 18:39. Lo que los párrafos del 11-20 y del 11-24 describen como respaldo era el diseño: en la
práctica, sin IB el panel se quedaba con lo último que había escrito el socket o la BD. Hoy usa `PlanInversion` con
la cuenta de la pantalla (BACKLOG #97).


## `inversion.conid`

**`inversion.conid` es el mercado donde operó la cuenta, no una propiedad del ticker** (2026-09-16). La
compra de un símbolo fuera de cartera tomaba el primer resultado de la búsqueda de IB, que es difusa y no
trae `currency`: ENB salió en Toronto (TSE, en CAD) antes que en NYSE, y BIL devolvía BHP antes que el ETF.
El filtro anterior por `currency == "USD"` nunca coincidía por eso mismo. Hoy la compra lista los mercados
con el ticker exacto (`IB.get_listings()`, EE.UU. primero) y el usuario elige; el `conid` guardado para esa
cuenta va primero, marcado "— ya operado" (`_conid_guardado()` en `Class_customer.py`), aunque IB ya no lo
liste con ese ticker (MPW hoy es MPT). Por eso `select_inversion()` filtra por `account` cuando la recibe:
sin cuenta devolvía la fila de cualquier cuenta. La orden (`place_OrderStock`) usa el mismo `conid` guardado
antes de ir a buscar a IB.

**Matizado el 2026-10-14 — en FCI `conid` es el `codCAFCI`.** Las 16 filas `BBVA.ARS` lo traen poblado y 15
coinciden con `otros_activos.idcrypto`; no hay bolsa ni listado de por medio. Importa porque el padrón CNV
**renombra fondos manteniendo el código**: cafci 816 fue `FBA Renta Fija Plus - Clase A` hasta el 2026-06-08
y `FBA Renta Fija Pesos Plus I - Clase A` desde el 2026-06-09. El nombre es inestable por diseño del padrón,
el código es la identidad. `booktrading` no tiene columna equivalente — ahí el fondo se identifica por
`simbolo`, el nombre que manda el banco, así que un rename parte la cadena de costo en dos símbolos y nada
lo detecta. Detalle en `10-Memoria/state-bbva-ars.md`.


## `inversion.deuda`

**`inversion.deuda` es el `debit USDT` de esa posición en Binance — no la deuda de la cartera** (2026-09-21). La
escribe `update_inversion()` desde `keys["deuda"]`, y el único camino que le pone algo distinto de 0 es el de Crypto
(`on_message_binance_websocket()` y el ciclo de posiciones, ambos en `DashMain.py`). El de Stock
(`api_vehiculo_iteractive()`) escribe `0` y FCI también, así que **el margen de IB no figura en ninguna fila**.

Importa porque `SUM(deuda)` parece la deuda total y no lo es: el bloque PROGRESO de Finanzas restaba esos 411 USD
cuando la deuda real era 6.900 (IB 6.462 + Binance 410), inflando el capital propio en ~6.500. La deuda consolidada
se lee de `DataHub.manager_GyP[vehiculo]["Debit"]`, la fuente de la barra `Deuda Total`, que `kpi_snapshot` persiste
cada 30s en `stock_debit` y `crypto_debit` para que el valor sobreviva a que el broker esté fuera de línea.

> Movido el 2026-11-29 desde `AppOO/CLAUDE.md` § "Tipos de columna", donde queda la regla.

**Un `MODIFY COLUMN` copia el tipo de `SHOW CREATE TABLE`, nunca lo infiere.** MySQL no permite cambiar
solo el comentario de una columna: `MODIFY` obliga a repetir la definición entera, así que un tipo
adivinado **convierte los datos en silencio**. Caso real del 2026-09-21: para ponerle el `COMMENT` a
`inversion.deuda` se emitió `DECIMAL(18,8) NOT NULL` sobre una columna que era `float` nullable →
7 warnings 1265 (redondeo en la 8ª decimal de las 114 filas) y la columna con un tipo distinto al del
resto de la tabla. El valor no se dañó de forma material, pero el `ALTER` de reversión no estaba
planificado. La secuencia correcta es: `SHOW CREATE TABLE` primero, copiar la definición literal,
agregarle el `COMMENT`, y recién entonces ejecutar.


## `ib_flex_trades.exec_id`

**`ib_flex_trades.exec_id` — `transaction_id` y `exec_id` son dos numeraciones de IB para el mismo trade, y
solo una cruza.** `booktrading.idtrans` guarda el execID de TWS (`0000febb.5f50b86f.01.01`); el Flex además
trae su `TransactionID` (11 dígitos), que no deriva del otro. Medido 2026-09-21 sobre los 7 CSV: por
`transaction_id` cruzan **4 filas de 1813**, por `exec_id` **971**.

El corte es **2024-04-02 12:27**: antes de esa fecha la app inventaba un número de 9 dígitos, así que las
754 filas de 2020-2023 no tienen contra qué cruzar y dependen del match difuso. Abril 2024 es el único mes
mezclado.

**El cruce no filtra por símbolo ni divisa** (`exists_bt_trade_by_idtrans`): el execID ya identifica la
ejecución y agregarlos solo resta — cuenta+idtrans cruza 971, sumando símbolo 883, sumando divisa 877. Las 94
que se pierden son los renames (SKLZ, MPW, GOEV, NEP, SUP) y VRLA, que cotiza en EUR y el libro guarda en USD.

**Matizado el 2026-10-10 — el metodo acepta `symbol` opcional.** Binance numera el tradeId **por par**, no por
cuenta: sin el filtro el tradeId de un par puede chocar con el de otro y descartar un trade real. La medicion de
arriba sigue valiendo para IB, que lo llama sin `symbol` porque su execID es global.

La tabla entera se convirtió a `utf8mb4_0900_ai_ci` en el mismo trabajo: estaba en `utf8mb4_unicode_ci` y
**todo** JOIN contra booktrading moría con error 1267, no solo el de `exec_id`. Detalle en
`10-Memoria/ref-ib-reconcile.md`.


## `fin_categories` y `fin_transactions.billing_date`

**`fin_categories` — el grupo lo decide `category_type`, la clase `expense_class`.** `category_type`
(`expense` / `income` / `transfer` / `investment`) es lo que leen los KPIs de Finanzas (`_SQL_GRUPO`); las
transferencias no cuentan ni como ingreso ni como gasto. La columna `type` se borró el 2026-09-13: nada la
leía y la clave única `(name, type)` permitía dos categorías con el mismo nombre — hoy `uq_cat_name (name)`.
`parent_id` sigue existiendo pero está en NULL en todas: el mapa es plano a propósito.

`expense_class` existe para el número de libertad financiera: el costo de vida base es `fixed` + `variable`;
`extraordinary` (tecnología, viajes, mantenimiento, cancelación de préstamo) no es un gasto de todos los meses
y se promedia aparte. El mapa vigente y el motivo de cada fusión están en `20-Proyecto/spec-finanzas.md`
§ "Mapa de categorías". El comentario de la columna en MySQL repite la regla.

**`fin_transactions.billing_date` — la cuota se cobra en el resumen donde aparece, no en el mes de la compra.**
Sin esto un plan de 6 cuotas cae entero en un solo mes: el gasto de ese mes queda inflado y los siguientes vacíos.
**No se resuelve moviendo `date`**: `uq_tx` es `(account_id, date, amount, raw_description)`, así que reescribirla
puede colisionar con otra cuota del mismo plan, pierde la fecha real de la compra y una reimportación del resumen
vuelve a insertar con la fecha vieja. La sella `_set_billing_dates()` (`Class_Finance.py`) al cerrar el import.
Todo consumidor nuevo de `fin_transactions` que agrupe por período debe usar `FinanceScreen._SQL_FECHA`; la excepción
deliberada es `get_coverage()`, que mide cuándo se cargó movimiento real. Motivo completo y medición en
`20-Proyecto/spec-finanzas.md` § "Fase 1 — registro de lo hecho", paso 1.5.


## `booktrading.basico` y la deduplicación

**`booktrading.basico` — una venta cambia el costo medio, y hasta el 2026-10-10 lo copiaba.** La rama de
venta de `insert_booktrading` hacía `basico = costo_avg`, el promedio **previo** a la venta, mientras el
costo de los lotes consumidos (`importe`, de `maximiza_ganancias_corto_plazo`) solo alimentaba
`gprealizadas`. El error es acumulativo: la compra siguiente arranca de `basico * stock`. Detalle y medición en
`10-Memoria/ref-booktrading-dos-caminos.md`.

**Rectificado el 2026-10-29 — el divisor del broker se revirtió, y sí afectaba a Stock.** El arreglo del 10-10
dejó `(position * costo_avg - importe) / resto` y se documentó acá que el divisor era la posición del broker a
propósito y que no afectaba a Stock. Las dos cosas quedaron mal: `position * costo_avg` es literalmente
`costobase * factor_cambio`, el total de IB, mientras `importe` lo calcula el libro consumiendo **sus lotes más
baratos**, así que el resto no cerraba contra la suma de los lotes abiertos. Medido en FIRY (Stock): el `basico`
corría **37,57 USD por debajo** de sus propios 23 lotes y una venta de 45 unidades lo subió a 18,7038, por
encima del lote vivo más caro. Hoy es `(nw_producto - importe) / resto` con `resto = ustock + cantidad` — el
libro descuenta del libro. Lo que **sí** se conserva del 10-10 es descontar `importe` en vez de copiar el
promedio previo. El bloque `select_inversion` del método se eliminó: sin esa fórmula no tenía consumidor.

**La deduplicación de `insert_booktrading` pasó a `idtrans`** en el mismo trabajo. El hash no frena los
duplicados reales: FIRY entró dos veces con el execID `00010193.680a8fca.01.01` (97 contra 96 del broker) y las
dos filas traen el **mismo `hash_id`** `91ca7cc397feb1216ccf070a3028c8d4` — igual que ADAUSDT con el tradeId
`488521576` (ids 970 y 984). Con el hash repetido en BD, el camino que las insertó no lo validó o no pasó por
`insert_booktrading`; queda **sin determinar**. Y donde sí pasa, el hash es inestable: incluye `fechahora`, así
que el mismo trade reenviado con la hora corrida genera otro hash (174 de 188 trades de Binance el 10-10). El
guard se limita a `("Stock", "ETF", "Crypto")` y **va con `symbol`**: ARS y VES reúsan el número de 20 dígitos
del banco (15 y 1 grupos repetidos con fecha, cantidad y precio distintos) y Crypto trae `idtrans` correlativos
`1..21` de cargas manuales repetidos entre pares.

**Ampliado el 2026-12-06 — ARS y VES entran al guard (BACKLOG 103).** Lo que se repetía en ARS y VES no era un
número del banco: era el `advNo`, el número del anuncio P2P de Binance, que el mismo comerciante reúsa entre
compras distintas. Desde el 2026-12-06 `get_trader_insert_fiat` (`DashMain.py`) guarda el `orderNumber` de la
orden y el guard pasó a `("Stock", "ETF", "Crypto", "ARS", "VES")`. Sin eso entró la id 5346: la orden de la
5329 releída el 2026-11-02 con la hora corrida una hora, mismo `advNo` y otro hash. Las filas anteriores
conservan el `advNo`, así que un `idtrans` repetido en una fila vieja de ARS o VES no es un duplicado. Los dos
duplicados reales (ADA 984 y ARS 5346) se borran con `AppTest/run_fix_bt_duplicado.py`, que recalcula la cadena
entera.

Dos tramos mas del mismo hecho, cerrados el 2026-10-10:

- **`recalculate_cost_chain` sella `otros_activos.avgcost`.** El panel de Crypto lee el costo base de ahi, asi
  que reescribir solo el libro deja la cadena corregida y la pantalla con el valor viejo. Sella la fecha de la
  **ultima fila de la cadena**, no la del recalculo — la posicion que ese costo describe. Por eso el
  `update_otros_activos` del final de `insert_booktrading` ya no se repite cuando el camino retroactivo sello:
  la retrocederia a la del movimiento insertado, que es justamente una vieja.
- **`sync_trades` valida la existencia por `idtrans`, no por hash.** `get_hash_booktrading` incluye `fechahora`,
  que sale de `datetime.fromtimestamp()` — hora local del equipo —, asi que una fila escrita bajo otro huso
  genera otro hash para el mismo trade y la deduplicacion no la reconoce nunca. Medido: un `desde=2026-01-01`
  reinserto los 188 trades de 2026 de los 12 pares con la fechahora corrida una hora exacta; de esos 188,
  **174 ya existian por (cuenta, simbolo, idtrans) y 14 eran reales**. `DashMain.py:801` (websocket) sigue
  validando por hash — mismo riesgo, no tocado porque es el camino en vivo.


## Índices únicos de `market` y `funds` (2026-11-07)

> Movido el 2026-11-29 desde `AppOO/CLAUDE.md` § "Índices críticos", donde quedan la tabla de índices y las reglas
> de `MarketScreen`.

**`market` admitía dos filas del mismo símbolo, y la duplicada quedaba invisible** (2026-11-07).
Medido: FIRY era el único caso sobre 1.360 filas — ids 1466 y 1807, idénticas salvo `cusip`,
`sharesOutstanding`, `floatShares` y `lastDividendValue`, que solo traía la vieja.

**La columna `account` es original de la tabla; lo que faltaba era pasarla.** `insert()` arma la lista
de columnas desde `upd`, así que un llamador que no la incluya produce una fila con `account` NULL
aunque la columna exista desde el día uno. No es un agujero nuevo: en el snapshot más viejo del repo
(`a159346`, 2025-10-26) el insert de `dividends_en_market_stock` ya iba sin `account`. Una fila sin
cuenta es invisible para `load_symbols(account)` y `select(account=...)`, así que la fase 1 del
Screener la inserta de nuevo.

**Hay un segundo camino y no se puede decidir cuál disparó.** `select()` devuelve `[], []` cuando
falla, y `update_tabla_market` lee eso como "no existe" → inserta: un error transitorio de BD durante
el `select` genera la fila duplicada sin dejar rastro. El orden de los ids favorece este segundo
camino — la fila **vieja** (1466) es la que tiene `cusip` y `floatShares`, que los escriben caminos
filtrados por `account`; si la huérfana hubiera nacido primero, esos datos habrían caído en la nueva.

Nada lo impedía en ningún caso: el índice `(account, symbol)` existía pero **no era único**. Eso es
lo que cubre las dos vías.

Y quedaba invisible porque `update()` **sin `account` arma `WHERE symbol=%s`**, que pisa las dos
filas: por eso las dos traían el mismo `timestamp` al microsegundo y el mismo `inst_score`. El
duplicado no se notaba porque algo lo mantenía sincronizado.

Hoy `insert()` recibe `account` y `dividends_en_market_stock` lo pasa en el insert y en el update.
Se conserva la fila **con `cusip`** — sin cusip la posición 13F se descarta al cargar.

**El segundo camino quedó cerrado el 2026-11-07, y no con "update primero, insert si no actualizó":
`update()` tenía la misma confusión.** Devolvía `False` tanto si la fila no existía como si la BD
falló, así que mover la decisión sin separar los dos casos solo movía el defecto de método. Hoy
`update()` devuelve **`True` / `False` / `None` en error** y `update_tabla_market` corta en `None`
sin insertar nada.

La existencia la decide el **rowcount del UPDATE**, no un `SELECT` previo: `update()` siempre escribe
`timestamp` con `datetime.now()`, así que **rowcount ≥ 1 cuando la fila existe** → rowcount 0 solo
puede ser "no existe". El `select()` desapareció del camino, que ahora hace **una consulta menos por
símbolo**.

Devolver `None` es seguro porque de los 8 llamadores de `update()` **solo `Class_InstitucionalScore.py:141`
lee el retorno** (`if ok: updated += 1`), y `None` es falsy exactamente como el viejo `False`. El
contrato `[], []` de `select()` **se dejó intacto a propósito**: tiene 11 llamadores y hacerlo `raise`
o devolver `None, None` los rompe a todos. Lo que sí cambió es que los tres `except` de `MarketScreen`
pasaron de `print()` a `_logger.error`, así que un fallo de BD deja rastro en el log rotativo
(el logger `Mysql` está en ERROR, que es justo el nivel que llega).

**`funds` tenía 188.823 filas basura: el `INSERT IGNORE` no tenía nada que ignorar** (2026-11-07).
`bulk_insert_edgar_funds` reinserta el padrón EDGAR completo en cada corrida de `sync_edgar_funds`
—mensual— y la tabla no tenía clave única, así que acumuló **22 copias de cada uno de los 8.992
fondos**: 197.815 filas, un solo nombre por cik (reinserción pura, no renames).

No corrompía nada. `get_fund_id_by_cik` hace `SELECT id FROM funds WHERE cik = %s` + `fetchone()` sin
`ORDER BY`, y en la práctica devolvía siempre el `id` más bajo: los 7.887 `fund_id` que usa
`fund_holdings` eran **todos** el `MIN(id)` de su cik, así que el borrado quedó sin huérfanos.
Saneado a 8.992 filas y cerrado con `uq_funds_cik`, que es el arreglo de código — el `INSERT IGNORE`
ya estaba bien escrito, le faltaba contra qué colisionar.


## `sys_objeto`

**`sys_objeto` ids 8 y 9 eran el mismo blob de icono** (60.797 bytes, `usamodulo='globales.py'`).
Borrado el 9. Inocuo, se registra para no volver a investigarlo.
