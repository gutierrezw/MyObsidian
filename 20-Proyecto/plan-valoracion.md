# Plan — Valoración de acciones: voto Val corregido, radar de 5 ejes e historia

**Estado:** diagnóstico cerrado y medido contra BD el 2026-11-21. La tabla `valoracion_historia` **ya existe**
(la creó el usuario el 2026-11-21: 37 columnas, 0 filas). **Etapa 1 hecha el 2026-11-21 y rehecha el 2026-11-22**,
comiteada el 2026-11-23 (`4bd8d34`): `valoracion_radar.py` y su diagnóstico, sin tocar la app. La segunda pasada
corrige unidades y monedas de Yahoo (§ 0.5), cambia la regla de la trampa (§ 2) y separa el P/E forward del
trailing. Lo que midió está en § 9.1. **Etapa 3 hecha el 2026-11-23, antes que la 2** (§ 9): un solo armado de la
serie y de la categoría para los cuatro lugares. Lo que midió está en § 9.2. **Etapa 2 hecha el 2026-11-23**
(`sync_valoracion_semanal` y `Agente_ValoracionSemanal`): `ALTER` de § 5 aplicado y primera foto tomada, 1.354
filas. Lo que midió está en § 9.3, con un defecto que la foto destapó: Yahoo devuelve el trailing en 0 para
empresas que pagan, y con ese 0 se decidía "no paga". **Cerrado el 2026-11-23** (`fff34bb`): si paga lo decide el
historial (§ 9.3), y desde el 2026-11-29 también en el panel de dividendos de `DashMain.py`. **Etapa 2b hecha el 2026-11-23** (§ 5b): `set_reingreso`, el
menú del Screener, la Señal de las ex-cartera y el filtro de `select_candidatos_ia`. Lo que midió está en § 9.4.
**Decisiones 3, 4, 6 y 7 cerradas el 2026-11-25.** El FCF y la deuda de un emisor extranjero se convierten a la
moneda de cotización en vez de apagarse (Decisión 7, § 9.5). La 4 se descartó después de medirla, y la 6 se deja
como está. Queda abierta la 5. **Decisión 5 cerrada el 2026-11-28** (§ 9.9): `Asset Management` sale de la
exención de la trampa. PSEC queda trampa y su Señal baja de CONSENSO a TENDENCIA.
**Etapa 4 hecha el 2026-11-27** (§ 9.6): el `Val` de la Señal es el voto de `valoracion()` y la letra de
`categoriaActivo` ya no vota. Cambian 5 tags de 61.
**Etapa 5a hecha el 2026-11-27** (§ 7b, § 9.7): el radar del símbolo entra en "Análisis {symbol}", junto a
Rentabilidad, y Rentabilidad queda con un solo dibujante. **Etapa 5b hecha el 2026-11-27** (§ 7, § 9.8): la
ventana Radar del Screener. 13 de las 39 posiciones muestran el aviso "No comprar más". Queda la etapa 6, la
validación.
**El eje Valor pasó a la SEC el 2026-12-29** (paso 6 de [[idea-valoracion-sec]]): fuera del dividendo, `valoracion`
compara el múltiplo de hoy con la mediana de sus propios 5 anuales de `valoracion_sec`, no con los pares. § 2
queda como historia de los métodos 2 a 4.
**El eje Futuro pasó a la SEC el 2026-12-30:** el crecimiento anual por acción en esos mismos 5 anuales, con
Theil-Sen, en percentil contra su sector. § 3 queda como historia de `revenueGrowth`.
**El eje Pasado pasó a la SEC el mismo día:** la mediana de la rentabilidad de esos 5 anuales (ROIC y ROE, o ROE y
ROA donde la deuda es el negocio), en percentil contra su sector. § 3 queda como historia de los ratios de Yahoo.
**El eje Salud pasó a la SEC el 2026-12-31:** deuda neta / flujo y cobertura de intereses del último período, o
patrimonio / activos en las financieras, en percentil contra su sector; quien quema caja va en una escala fija que
nunca llega a 0,30. § 3 queda como historia de la deuda y el FCF de Yahoo sobre `marketCap`.
**Qué se decide:** cuatro cosas. (1) Cómo vota `Val` en la Señal para que las cuentas estén bien y sirva para
cualquier tipo de empresa. (2) Un radar de 5 ejes (Valor, Futuro, Pasado, Salud, Dividendo) para leer la
cartera sin tablas de números. (3) Una foto semanal que guarde la evolución y permita medir si los ejes
predicen algo. (4) Una marca para las ex-cartera que **no queremos de vuelta** (§ 5b).
**Fuera de alcance:** cripto (tiene su propia ventana de Señal), FCI y BotCrypto.

Relacionado: [[spec-consenso]] · [[ref-consenso]] · [[ref-modelos-ia]] · [[plan-market-crypto]]

---

## 0. Diagnóstico — lo que hay hoy

### 0.1 El voto `Val` es una copia de `categoriaActivo`

`voto_valuacion(categoriaActivo)` (`AppValuations/consenso_score.py:160`) devuelve `I → +1`, `S → −1`,
`N → 0` y cualquier otro valor → `None`. Lo llama `votos_consenso(row, ctx)` (`Class_Screener.py:3222`), que
es **la única fuente de votos**. La consumen el Desglose del Screener (`:1697`, `:2023`),
`refresh_consenso_tags` (`:3254`) y `Class_AsesorIA` (`:382`). **Ventaja:** cambiar `Val` es un cambio en un
solo lugar y las tres pantallas quedan coherentes.

La fórmula de `categoriaActivo` es esta:

1. Yield anual = suma de `dividendo / cierre` de cada pago, agrupada por año.
2. El último año se reemplaza por el forward: `trailingAnnualDividendRate / precio`.
3. Se calcula la media de **todos** los años, el actual incluido.
4. Forward > media → `I` (barata). Forward < media → `S` (cara). `trailing_annual == 0` → `N`.

**Cerrado el 2026-11-27 (etapa 4, § 9.6):** `voto_valuacion(fila, pares)` devuelve el voto de `valoracion()`. La
letra sigue existiendo y la siguen leyendo GainsCapture y los filtros por categoría, pero ya no vota.

### 0.1b "Barata o cara" se decide en cinco lugares, y no todos con el mismo criterio

| # | Dónde | Qué hace | Criterio |
|---|---|---|---|
| 1 | `sync_dividend_status_screener` (`Class_Screener.py:3332`) | Arma la serie anual y escribe `categoriaActivo` de los que están fuera de cartera | forward contra media |
| 2 | `rendimiento_dividends` (`Class_customer.py:2930`) | Arma la serie anual y escribe `categoriaActivo` de la cartera (vía `DashMain.py:1970`) y del popup | forward contra media |
| 3 | `_fetch` del gráfico del Screener (`Class_Screener.py:~1250`) | Vuelve a armar la serie anual, solo para dibujarla | — |
| 4 | `chart_rendimiento_dividendos` (`Class_DataFrame.py:2293`) | Dibuja "Infravalorado el activo" y "Sobrevalorado el activo" | **media ± 1 desvío estándar** |
| 5 | `dividends_rendimiento.py` | Tercera copia de la decisión. **Nadie lo importa**: código muerto desde el 2026-08-03 | forward contra media |

`voto_valuacion` (`consenso_score.py:160`) no calcula nada: traduce la letra. El DDM de `AppValuations` tampoco
cuenta, porque no está conectado a la app.

**Lo grave es el #4.** El gráfico pone las líneas de infravalorado y sobrevalorado a un desvío estándar de la
media, mientras que la categoría y el voto usan la media sola. Un símbolo con su yield entre las dos líneas se
ve "neutral" en el gráfico y vota +1 o −1 en la Señal. **El gráfico y la Señal pueden contradecirse hoy.**

### 0.2 Defectos medidos (cuenta Stock)

| # | Defecto | Medida | Efecto |
|---|---|---|---|
| 1 | El **primer año es parcial**, pero entra en la media como si fuera completo | 892 de 1.133 trazas | Baja la media, así que favorece `I` |
| 2 | El **año en curso entra en la media** contra la que se compara | todas | Se compara en parte contra sí mismo |
| 3 | **Sin banda**: una diferencia mínima con la media ya vota | 23% está a ±10% de su media y vota ±1 | Ruido convertido en voto |
| 4 | Los **no pagadores votan 0** en vez de abstenerse | 221 símbolos (15 en cartera) | Un 0 cuenta como voto neutral **medido** y diluye el `pct` de `senal_consenso` |
| 5 | **Trampa de yield**: un yield alto porque el dividendo no se sostiene sigue leyéndose como "barata" | 72 `I` con payout > 100% fuera de Real Estate y Asset Management. En cartera: **VALE (5,27), TU (2,83), FMC (2,23)** | Se vota "barata" algo cuyo dividendo está en riesgo |
| 6 | **No se adapta al tipo de empresa**: el yield es el único criterio | 221 no pagadores sin método | Una empresa que no paga dividendo nunca se valora |

Reparto actual: `I` 506 (15 en cartera) · `S` 627 (9) · `N` 221 (15).

**PFLT (2,37) y PSEC (8,67) no son trampa.** Son BDC: Yahoo las clasifica en `Asset Management`, donde
**97 de 207** filas tienen payout > 100%. El payout de Yahoo se calcula sobre el beneficio contable, que en una
BDC incluye las pérdidas no realizadas de la cartera. Su base correcta sería el NII, y ese dato no lo tenemos.
En `Asset Management` y Real Estate el payout **no sirve como test**.

**Matizado el 2026-11-22 — PSEC sí es trampa, y la exención la tapa.** La regla nueva (§ 2) deja exentas
`Asset Management`, Real Estate y `Oil & Gas Midstream`, y PSEC cae adentro. Sacar `Asset Management` de la
exención la destapa, pero expone también a **~93 fondos cerrados** que Yahoo clasifica en la misma industria, que
no se separan sin mirar el nombre y que ensucian las medianas de `Financial Services`. Queda como decisión abierta
5. HASI también es `Asset Management` para Yahoo, así que tampoco entra a la prueba.

**Cerrado el 2026-11-28 (Decisión 5, § 9.9):** `Asset Management` salió de la exención. PSEC queda trampa
(cobertura 1,09). HASI ahora se mide y no es trampa (0,51).

### 0.3 Lo que no conviene usar

- **Precio objetivo de analistas:** queda más de +10% por encima del precio en ~78% de los `S` **y** de los
  `I`, así que no distingue barata de cara. Además ya es el voto `Ana`: meterlo en `Val` lo contaría dos veces.
- **`AppValuations` (DDM, `valuation_arelle_engine`, `valuation_alerts`):** no está conectado a la app, solo lo
  usan los `AppTest/test_*.py`. Depende de descargar el XBRL de EDGAR ticker por ticker. Ver § 9.

### 0.4 Datos que ya están en `market` (filas con dato, de 1.354 acciones)

| Uso | Columnas (cobertura) |
|---|---|
| Valor | `trailingPE` 1070 · `forwardPE` 1019 · `priceToBook` 1265 · `dividendYield` 1199 · `fiveYearAvgDividendYield` 1244 |
| Futuro | `forwardEps` 1012 · `trailingEps` 1275 · `revenueGrowth` 1228 · `earningsGrowth` 915 |
| Pasado | `returnOnEquity` 1218 · `returnOnAssets` 1256 · `operatingMargins` 1259 · `grossMargins` 1049 |
| Salud | `totalDebt` 1142 · `freeCashflow` 928 · `marketCap` 1240 |
| Dividendo | `payoutRatio` 1198 · `trazaDividends` |

**No están:** `bookValue`, `enterpriseToEbitda`, `debtToEquity`, `priceToSalesTrailing12Months`. El plan no
los necesita, así que no hay descarga nueva.

### 0.5 Unidades y monedas de Yahoo (medido 2026-11-22)

Un campo de Yahoo no siempre está en la moneda ni en la unidad del precio. Medido sobre `market`:

| Campo | En qué viene |
|---|---|
| `lastPrice`, `marketCap`, `dividendRate` | Moneda de cotización (`currency`). `dividendRate` es la tasa vigente por ADR |
| `trailingAnnualDividendRate` | **Moneda del balance** (`financialCurrency`) en emisores extranjeros, y **por acción ordinaria** en algunos ADR (BP, DEO, HSBC, BHP). Medido el 2026-11-23: el cociente contra `dividendRate` reproduce el tipo de cambio (CAD 1,43 contra 1,43; CNY 6,90 contra 6,66; GBP 0,76 contra 0,76) |
| `freeCashflow`, `totalDebt` | Moneda del balance |
| `sharesOutstanding` | Inconsistente en 165 filas: no sirve para pasar de total a por acción. Se usa `marketCap` |
| `dividendYield` | ~100 veces corrido en EA, LXP, NATH, NFBK, TWO y WBS |
| `forwardEps` contra `trailingEps` | **No siempre en la misma unidad.** 44 filas tienen el cociente fuera de [0,2 ; 5]. 9 de ellas usan `pe_forward`, 8 con moneda de balance extranjera: CIG 0,10 · CRESY 0,12 · CX 5,59 · **ENIC 539,17** · FEDU 0,16 · GHG 49,0 · SAMG 6,71 · TAK 7,57 · VALE 11,31 |

Consecuencias en el diseño:

- **El dividendo de 12 meses sale del historial de precios**, no del trailing (§ 2.1).
- **El yield actual del radar es `dividendRate / lastPrice`**, las dos en la moneda de cotización.
- **Deuda y FCF se llevan a la moneda de cotización antes de compararse contra `marketCap`**, con el último
  cierre de `{moneda}USD=X` (Decisión 7, cerrada el 2026-11-25). Si la tasa no baja, el componente no entra: un
  tipo de cambio faltante nunca se trata como 1. Si falta alguna de las dos monedas, se tratan como iguales.
  Hasta el 2026-11-25 el componente se apagaba siempre que las monedas no coincidían.
- **`categoriaActivo` ya carga el sesgo hoy (medido 2026-11-23).** Sus dos escritores
  (`sync_dividend_status_screener` y `rendimiento_dividends`) ponen `trailingAnnualDividendRate / precio` en la
  última fila de la serie. De los 53 emisores con balance en otra moneda que pagan, **45** tienen el trailing
  fuera de [0,8 ; 1,25] veces el `dividendRate`: 30 están en `I` y 15 en `S`. En cartera ABEV, CIG, PBR, VALE,
  ENB, TU, BABA y RELX; en ex-cartera BTI. CIG figura con un yield de 70% (8,5% real) y BABA con 8,9% (1,3%
  real): el `+1` del `Val` viejo de CIG sale de ahí. Lo cierra la etapa 3, que arma la serie con
  `serie_rendimiento_anual` en la moneda de cotización. La regla general vive en `AppOO/CLAUDE.md` § "Moneda
  de los datos de Yahoo"; dónde la tocaba la app, en § 0.6.
- **El forward EPS se usa igual, con un riesgo anotado.** ENIC (539×) es un error de unidad seguro y le da un
  `+1` falso. CIG (forward 0,03 contra trailing 0,31; `forwardPE` 58,67 contra `trailingPE` 5,68) y CRESY
  (0,186 contra 1,55) votan `−1` y marcan trampa por un único número de analista. VALE (1,809 contra 0,16) es
  plausible: el trailing está deprimido. **Decisión 4, cerrada el 2026-11-25: se deja así.** Medido, el rango
  [0,2 ; 5] atrapa sobre todo trailings distorsionados por partidas únicas, no forwards mal cargados.

### 0.6 La regla de moneda en el resto de la app (medido 2026-11-23)

> Movido el 2026-11-29 desde `AppOO/CLAUDE.md` § "Moneda de los datos de Yahoo", donde quedan la regla y la tabla de
> campos. Se dejaron afuera dos tramos que ya estaban enteros acá: el detalle del sesgo de `categoriaActivo` (§ 0.5) y
> los 62 símbolos medidos al cerrar la etapa 3 (§ 9.2).

**Medido el 2026-11-23** sobre la cuenta de Stock, sin `X` ni `C`:

- 1.200 filas son USD/USD.
- **70 tienen el balance en otra moneda, repartidas en 15 monedas.**
- 84 no traen `financialCurrency`.
- En cartera hay 12 con balance en 5 monedas:
  - CAD: ENB, SNDL, TU
  - BRL: ABEV, CIG, PBR, TIMB, VALE
  - EUR: NOMD, UL
  - CNY: BABA
  - GBP: RELX
- El cociente `trailingAnnualDividendRate / dividendRate` **reproduce el tipo de cambio**: CAD 1,43 contra un 1/fx de
  1,43; GBP 0,76 contra 0,76. Esa diferencia no es ruido: es la moneda.

Inventario de los lugares que la rompen o la rozan:

| Lugar | Qué hace | Estado |
|---|---|---|
| `sync_dividend_status_screener` (`Class_Screener.py:3372`) y `rendimiento_dividends` (`Class_customer.py:3083`) | Ponían `trailingAnnualDividendRate / precio` como último año de la serie. Con esa serie escriben `categoriaActivo`: el primero en ex-cartera, el segundo en cartera | **Cerrado 2026-11-23.** Los dos llaman a `valoracion_historial`. El sesgo que cargaban está en § 0.5 |
| Gráfico de dividendos del Screener (`Class_Screener.py:1263`) y del popup de cartera | Calculaba el mismo cociente, pero solo para mostrar | **Cerrado 2026-11-23.** Dibuja la serie y la banda de `valoracion_historial` |
| `valoracion_radar` (prueba del FCF en la trampa, eje Salud) | Hasta el 2026-11-25 tenía la guarda `_misma_moneda`, que con monedas distintas apagaba el componente. Hoy `_en_cotizacion` convierte `freeCashflow` y `totalDebt` con `fx_balance`, que `sync_valoracion_semanal` baja con `tipos_de_cambio` (`Class_Screener.py`). Sin tasa, el componente no entra; nunca se usa 1 | **Cerrado 2026-11-25** (Decisión 7 del plan). El respaldo del trailing para `dividendRate` sigue exigiendo misma moneda, porque es un dato por acción. **Desde el 2026-12-31 el eje Salud sale de la SEC** (§ 3), con cocientes dentro de los mismos estados: `_en_cotizacion` convierte solo `freeCashflow`, para la prueba del FCF |
| Columnas `Free CF` / `Total Debt` / `Ann Div $` del Screener | Muestran el dato en la moneda del balance, junto a `Fin Cur` | Correcto: no divide |
| `forwardPE` / `priceToBook` de Yahoo | Heredan la unidad del EPS o del valor libro | **Cerrado 2026-11-25: se deja así** (Decisión 4 del plan). ENIC es el único error de unidad medido. Las otras 41 filas fuera de rango tienen un trailing deprimido o inflado, y la guarda que se probó creaba 6 trampas falsas |
| `detalle_dividendos`, `detalle_sector` y `detalle_activo` (`DashMain.py`) | Calculan con `dividendRate`; el trailing solo actuaba como filtro | Correcto. **Desde el 2026-11-29 el filtro es `paga_dividendo`** (§ 9.3) |

**Cerrado el 2026-11-23, adelantando la etapa 3.** `serie_rendimiento_anual` se había comiteado en la etapa 1 sin
llamadores, así que era una cuarta copia de la serie: las dos de arriba, el gráfico y `dividends_rendimiento.py`.
Hoy hay un solo armado, `valoracion_historial(info, datos)` (`AppValuations/valoracion_radar.py`), y lo usan los
cuatro lugares: la categoría de cartera, la de ex-cartera, el gráfico del Screener y el del popup de cartera.
`dividends_rendimiento.py` se borró porque nadie lo importaba.

- **El año en curso** es el dividendo de 12 meses del historial sobre el último cierre, en la moneda de cotización.
- **La media** es la de los años completos. Antes entraba el año en curso, que es justo el valor que se compara.
- **La categoría** es la de `valoracion()["categoria"]`. Si la traza tiene menos de 3 años completos o el dividendo
  no es coherente, devuelve `None` y se conserva la categoría vigente.
- **El gráfico** dibuja la media y la banda de ±10% del voto. Antes dibujaba la media ± un desvío de la serie, una
  banda que nada usaba. El resultado medido está en § 9.2.
  Desde el 2026-12-08 el título lleva el literal de esa misma valoración, con el desvío en %: `▲` infravalorado,
  `▼` sobrevalorado, `=` dentro de la banda y `⚠` dividendo no cubierto (trampa). Sin método de dividendo queda
  vacío, salvo la `⚠`. Va sin palabras porque en el popup chico (430 px) no entran. Lo arma `literal_dividendo`,
  que usa también la columna Val Div de la ventana Candidatos YouTube (`youtube_candidatos.val_desvio` y
  `val_trampa`, en `ref-bd-columnas.md`).
  Desde el mismo día la columna Val Div está también en el Screener (después de `Div %`) y en la ventana Señal
  Stock (después de `Div`). Las dos la calculan al abrir con `val_div_tag(row)` (`Class_Screener.py`): solo el
  método de dividendo, sin pares, con la traza de `market` y el precio de la fila; no se guarda. El Screener lee
  `market` sin `fx_balance`, así que en un emisor extranjero la prueba del flujo de caja no entra y la `⚠` sale solo
  de la ganancia esperada; la Señal usa el `fx_balance` de la última foto. Medido el 2026-12-08: 1077 filas del
  Screener en 0,05 s.

---

## 1. Decisiones ya cerradas

- **`categoriaActivo` mantiene su significado** (`I`/`S`/`N`/`X`/`C`) y sus consumidores. GainsCapture lee solo
  `'N'` (`Class_DashBot.py:1101`), y `'N'` sale de `trailing_annual == 0`, no de la comparación contra la media.
  Corregir esa comparación no mueve el universo de GainsCapture.
- **`Val` deja de leer `categoriaActivo`** y pasa a leer la función de valoración de § 2. Para una empresa que
  paga dividendo los dos salen de la misma comparación ya corregida. La diferencia es que `Val` tiene banda y
  puede quedar en 0 o abstenerse; `categoriaActivo` sigue siendo binaria `I`/`S`.
- **El precio objetivo no entra a `Val`** (ya es `Ana`).
- **Solo Stock.**
- **El radar es diseño propio.** La idea de mirar cinco dimensiones en una figura es común. El nombre
  "Snowflake" y su estética son de Simply Wall St y no se copian.
- **No se calcula un "precio justo" en dólares.** El radar es **relativo** (contra la propia historia y contra
  pares del sector). Un DCF con 1.354 supuestos de crecimiento da una precisión falsa.

---

## 2. El voto `Val` corregido — un método por tipo de empresa

Una sola función, `valoracion(row, pares)`, devuelve entre otras cosas `metodo` y `desvio` (el dict completo en
§ 2.1). `desvio` es la fracción de "más barata" (+) o "más cara" (−) contra su referencia. Se aplica el primer
método que corresponde:

| Orden | Cuándo aplica | `val_metodo` | Referencia | `desvio` |
|---|---|---|---|---|
| 1 | Paga dividendo, tiene **≥ 3 años completos** de traza y el dividendo de 12 meses es coherente | `dividendo` | Media del yield de los **años completos**, sin el primero parcial ni el año en curso | `(yield_12m − media) / media` |
| 2 | No aplica 1 y es banco o aseguradora (`Financial Services`, industria `Banks*` / `Insurance*`) | `pb_industria` | Mediana de `priceToBook` de su **industria** | `(mediana − P/B) / mediana` |
| 3 | No aplica 1 ni 2 y `forwardPE > 0` | `pe_forward` | Mediana de `forwardPE` de su **sector** | `(mediana − P/E) / mediana` |
| 4 | No aplica 1 ni 2, no hay `forwardPE` y `trailingPE > 0` | `pe_trailing` | Mediana de `trailingPE` de su **sector** | `(mediana − P/E) / mediana` |
| — | Nada de lo anterior, o `forwardPE ≤ 0` (pérdida esperada) | `NULL` | — | `NULL` → **se abstiene** |

**Reemplazado el 2026-12-29 — los métodos 2 a 4 salen de la SEC y se comparan contra su propia historia.** El
método 1 no cambia. Después vienen `pb` (bancos y aseguradoras), `ev_ebitda` (EBITDA del último período > 0) y
`ev_ventas`, cada uno contra la mediana de sus últimos 5 anuales de `valoracion_sec`, con la misma banda de ±10%.
Se suma un freno: si el negocio se deterioró contra esa historia, una común no puede votar +1. `pérdida esperada`
dejó de existir. Diseño, medición y motivo en `10-Memoria/idea-valoracion-sec.md` § "Paso 6, eje Valor".

**Reemplazado el 2026-11-22 — `pe_sector` se partió en dos.** Comparaba el `trailingPE` contra la mediana del
sector y no miraba el forward. Ahora cada base se compara **contra la mediana de su misma base**, nunca mezcladas:
en una empresa que crece el P/E forward es menor que el trailing, así que medirlo contra una mediana trailing lo
haría ver barato siempre. El forward va primero porque es lo que el mercado está pagando hoy.

**Un `forwardPE ≤ 0` se abstiene y no cae al trailing.** Los analistas esperan pérdida: un P/E trailing bajo sobre
la ganancia del año pasado no dice que esté barata. Queda el motivo `pérdida esperada` (§ 2.1).

**El dividendo incoherente salta el método 1.** Si el dividendo de 12 meses no se parece ni a `dividendRate` ni
al del año anterior de la traza (cociente fuera de [0,5 ; 2] contra los dos), el método se salta, queda el
motivo `dividendo incoherente` y `categoria` queda `None`, o sea que el llamador conserva la vigente. Hace falta
porque las trazas que ya están en BD guardan en la última fila el trailing de Yahoo, que puede venir en la moneda
del balance o por acción ordinaria (§ 0.5). CIG, PBR y VALE votaban `+1` por eso.

**Voto:** `desvio > +0,10 → +1`, `desvio < −0,10 → −1`, en el medio `0`, y `NULL → None`. `senal_votos` ya
descarta los `None`, así que una empresa sin método no diluye la Señal.

**Reglas que cierran los defectos de § 0.2:**

- **Pares mínimos:** una mediana se calcula con **≥ 10 valores válidos**. Si la industria no los tiene, se usa
  el sector. Si el sector tampoco, el método no aplica y se pasa al siguiente.
- **Trampa de yield:** si el dividendo vigente no lo cubre ni la ganancia esperada ni el flujo de caja, el voto
  **no puede ser +1** (queda en 0). El dato se sigue mostrando, lo único que cambia es que no vota "barata". Se
  mide así:
  - `div` = `dividendRate`. Si falta, `trailingAnnualDividendRate`, pero solo si la moneda del balance es la de
    cotización.
  - Prueba 1, ganancia esperada: `div / forwardEps`.
  - Prueba 2, flujo de caja: `div / precio × marketCap / freeCashflow` (el yield contra el FCF yield). El FCF
    está en la moneda del balance y se convierte a la de cotización (§ 0.5). Sin tipo de cambio, la prueba no
    entra.
  - Un denominador ≤ 0 cuenta como infinito: no cubre nada.
  - `cobertura` = la **menor** de las pruebas que hay. Alcanza con que una cubra el dividendo.
    `trampa = cobertura > 1`.
  - Exentos: Real Estate y `Oil & Gas Midstream`. Pagan del FFO o del flujo distribuible, no del EPS.

    **Revertido el 2026-11-28 para `Asset Management`** (Decisión 5, § 9.9). Estaba exenta porque las BDC pagan
    del NII. Pero la exención tapaba a PSEC, que sí es trampa. Entre las BDC y las gestoras que quedan en esa
    industria hay pocas trampas: 4 de 35.

  **Reemplazada el 2026-11-22 — antes era `payoutRatio > 1` fuera de Real Estate y Asset Management.** El payout de
  Yahoo divide por el EPS contable del último año. Una partida no recurrente lo dispara sin que el dividendo esté
  en riesgo: FMC, VALE, PFE y ACI tienen payout > 1 y los cubre la ganancia esperada o el FCF. Esos casos quedan con
  el motivo `payout cubierto`, que se ve pero no limita el voto. ENB pasó a exenta por `Midstream`.
- **No pagador:** pasa al método 2 o 3. Ya no vota 0 por no pagar.
- **Los múltiplos negativos no se comparan:** un P/E negativo no es "barato".

### 2.1 Un solo método decide "barata o cara"

`valoracion(row, pares=None)` (`AppValuations/valoracion_radar.py`) es **el único lugar del código** que decide
si algo está barato o caro. Devuelve todo en un dict, y cada consumidor toma lo suyo. **Desde el 2026-12-29 la
firma es `valoracion(row)`**, el dict suma `freno` y `motivos` suma los de la SEC (`sin SEC`, `historia corta`,
`EV negativo`, `freno: …`):

| Clave | Qué es | Quién la usa |
|---|---|---|
| `metodo`, `desvio` | El método de § 2 y el desvío contra su referencia | El eje Valor del radar y la foto semanal |
| `voto` | +1 / 0 / −1 / `None` | `voto_valuacion` → la Señal |
| `categoria` | `I` / `S` / `N` (el signo del método `dividendo`, sin banda) | `categoriaActivo` en los caminos #1 y #2 |
| `media`, `banda_alta`, `banda_baja` | La referencia del yield y la banda de ±10% | El gráfico #4, que **deja de calcular su propia banda** de ±1σ y dibuja la del voto |
| `trampa`, `cobertura` | Si el dividendo vigente no está cubierto, y la parte del dividendo que se lleva la mejor prueba (§ 2) | El eje Dividendo y la sugerencia de § 5b |
| `motivos` | Lista de por qué se abstuvo o quedó limitada: `dividendo incoherente`, `pérdida esperada`, `trampa`, `payout cubierto` | La ventana del radar y la foto semanal |

**La serie anual también se arma en un solo lugar:** `serie_rendimiento_anual(m_datos, precio)`, en el mismo
módulo. Reemplaza a los tres armados de hoy (#1, #2, #3) y **ya sale sin el primer año parcial**, porque es el
único punto que todavía ve los datos mensuales. Esa serie es la que se guarda en `trazaDividends`, así que **la
Señal no necesita descargar nada**: `valoracion` la relee de `market.trazaDividends`, que ya escriben los caminos
#1 y #2.

**Corregido el 2026-11-22 — la firma perdió `trailing`.** La última fila (el año en curso) llevaba
`trailingAnnualDividendRate / precio`, y ese trailing puede venir en otra moneda o por acción ordinaria (§ 0.5).
Ahora sale todo del historial:

- **Dividendo de 12 meses** = suma de los pagos de los **350 días** anteriores al último pago. Se ancla al último
  pago, y no a hoy, para no contar 13 pagos mensuales ni 5 trimestrales.
- **Dividendo vigente:** si el último pago tiene más de **400 días**, el dividendo de 12 meses es 0.
- **La fila del año en curso se agrega siempre**, aunque el año todavía no haya pagado. Antes, en ese caso, la
  última fila era el año anterior y quedaba fuera de la media.

**Lo que no cambia:**

- La descarga sigue en cada llamador, con la misma caché (`get_yfinance` → `CacheHut`).
- Siguen valiendo las reglas ya escritas: una descarga vacía no degrada la categoría, la fecha se sella
  siempre, y los ETF son `X`.
- `dividends_rendimiento.py` se borra: es la copia muerta (#5).

**Implementado el 2026-11-23 con un paso más: `valoracion_historial(info, datos)`.** Llamar por separado a
`serie_rendimiento_anual` y a `valoracion` en cada lugar dejaba repetido el armado (el precio, la serie, el `dict`
de entrada). `valoracion_historial` hace las dos cosas y devuelve `(serie, valoracion)`. Los cuatro lugares la
llaman: `sync_dividend_status_screener` (#1), `rendimiento_dividends` (#2), el `_fetch` del Screener (#3) y el
gráfico (#4), que recibe el resultado en `asset["valoracion"]`.

- **El precio es el último cierre del historial**, no el `lastPrice` de la fila: la serie y el año en curso salen
  de la misma descarga. Es el último cierre **con precio**: Yahoo puede mandar la fila del día con el cierre vacío.
  Hasta el 2026-12-23 se tomaba la última fila tal cual, y con ella el año en curso quedaba sin rendimiento y la
  valoración sin método: el gráfico de UL salió sin el año en curso, sin la banda y sin el literal.
- **`categoria` `None` conserva la vigente**, igual que una descarga vacía. Pasa con traza corta (menos de 3 años
  completos) o dividendo incoherente. Solo un símbolo sin categoría toma la de default.
- **`trailingAnnualDividendRate` solo decide si paga.** Con 0, la ex-cartera escribe `N` y la cartera devuelve `X`,
  como antes.

---

## 3. Los 5 ejes del radar

Cada eje va de 0 a 1. La forma del radar es la empresa; el color de relleno es su Señal, que además va escrita
debajo, con su suma (§ 7).

| Eje | Qué responde | Insumos | Cálculo |
|---|---|---|---|
| **Valor** | ¿Está barata contra su referencia? | el `desvio` de § 2 | `clip(0,5 + desvio, 0, 1)`. La banda de ±10% del voto cae en 0,4–0,6, así que **radar y Señal no pueden contradecirse** |
| **Futuro** | ¿Viene creciendo más que sus pares? | Desde el 2026-12-30, ventas, EBITDA o patrimonio por acción en los últimos 5 anuales de `valoracion_sec`, según el grupo (antes `revenueGrowth`) | promedio de percentiles en su sector del crecimiento anual de cada medida |
| **Pasado** | ¿Fue rentable? | Desde el 2026-12-30, la mediana de los últimos 5 anuales de `valoracion_sec` de ROIC y ROE, o de ROE y ROA en bancos, BDC, REIT hipotecarios y aseguradoras (antes `returnOnEquity`, `returnOnAssets`, `operatingMargins`) | promedio de percentiles en su sector |
| **Salud** | ¿Aguanta un mal año? | Desde el 2026-12-31, el último período de `valoracion_sec` (los 12 meses del último 10-Q o el último anual): deuda neta / flujo (invertido: menos es mejor) y cobertura de intereses; patrimonio / activos en bancos, BDC, REIT hipotecarios, aseguradoras y las financieras sin EBIT; años de caja en las que queman (antes `totalDebt / marketCap` invertido y `freeCashflow / marketCap`, con deuda y FCF en la moneda de cotización, § 0.5) | promedio de percentiles en su sector; quien quema caja, `0,30 × años / (años + 1)` |
| **Dividendo** | ¿Paga, y lo puede sostener? | `dividendRate / lastPrice`, la `cobertura` de § 2, años pagando (`trazaDividends`) | ⅓ nivel (percentil del yield entre los pagadores) + ⅓ sostenibilidad (cobertura ≤ 0,6 → 1; entre 0,6 y 1 baja lineal; > 1 → 0; sin cobertura, o exenta por sector, no entra) + ⅓ continuidad (años completos pagando / 5, con techo en 1). **No paga → 0**: es un dato, no un hueco |

**Corregido el 2026-11-22 — tres insumos cambiaron por las unidades de Yahoo (§ 0.5):**

- **Futuro perdió `forwardEps / trailingEps − 1`.** En 44 filas el cociente cae fuera de [0,2 ; 5], y ENIC da
  539: un error de unidades, no un crecimiento. Con `revenueGrowth` solo, el eje queda en 1.226 filas del
  universo, contra 1.228 que tienen el dato.
- **El yield del eje Dividendo es `dividendRate / lastPrice`**, los dos en la moneda de cotización. El
  `dividendYield` de Yahoo viene 100 veces corrido en 6 filas.
- **La sostenibilidad usa la cobertura de § 2, no el payout**, por el mismo motivo que la trampa.
- **Salud no se calcula con monedas distintas.** `totalDebt` y `freeCashflow` vienen en la moneda del balance y
  `marketCap` en la de cotización. **Reemplazado el 2026-12-31:** el eje de la SEC divide dentro de los mismos
  estados, así que no depende de la moneda ni del precio.

**Reglas comunes:**

- **Percentil dentro del sector.** En `Financial Services` se usa la **industria**, porque un banco y una BDC no
  se comparan entre sí: la deuda de un banco son los depósitos. Vale la misma regla de ≥ 10 pares que en § 2.
- **Componente sin dato → no entra.** El eje se calcula con lo que hay. Sin ningún componente el eje queda
  `NULL` y en el radar se dibuja punteado, nunca como 0.
- **Valor y Dividendo no son percentiles.** Valor sale de la misma función que el voto. Dividendo combina
  nivel, sostenibilidad y continuidad, porque "no paga" tiene que dar 0 y no "el peor de su sector".
- **Futuro usa lo que hay.** `revenueGrowth` de Yahoo es interanual del último trimestre, o sea pasado reciente.
  Es la mejor aproximación disponible sin agregar descargas, y se anota como limitación. El `forwardEps` sí mira
  hacia adelante, pero hasta resolver la Decisión abierta 4 no es confiable como insumo.
- **Reemplazado el 2026-12-30 — Futuro mide 5 años por acción desde la SEC** (paso 6 de [[idea-valoracion-sec]]).
  Theil-Sen sobre el logaritmo del valor por acción de los últimos 5 anuales, con al menos 4 años con dato y el
  último incluido. Bancos, BDC y REIT hipotecarios usan solo el patrimonio; las aseguradoras, ventas y patrimonio;
  el resto, ventas y EBITDA. Si la moneda de los estados pierde más del 20% por año contra el dólar, se mide en
  dólares (hoy, el peso argentino). Contra `revenueGrowth`, Spearman 0,10: miden otra cosa. `radar_version` 3.
  Diseño, medición y límites en `10-Memoria/idea-valoracion-sec.md` § "Paso 6, eje Futuro".
- **Reemplazado el 2026-12-30 — Pasado mide la mediana de 5 años desde la SEC** (paso 6 de [[idea-valoracion-sec]]).
  La mediana de los últimos 5 anuales, con al menos 3 con dato; no se exige el último, porque la mediana ya es de 5
  años. Bancos, BDC, REIT hipotecarios y aseguradoras usan ROE y ROA; el resto, ROIC y ROE. Un patrimonio ≤ 0 no
  da ROE, y el eje queda con el ROIC. El margen operativo sale del eje: el margen EBITDA se muestra en la ficha y no
  vota. Tiene eje 1.387 de 1.440, y contra el de Yahoo da Spearman 0,63. `radar_version` 4. Diseño, medición y
  límites en `10-Memoria/idea-valoracion-sec.md` § "Paso 6, eje Pasado".
- **Reemplazado el 2026-12-31 — Salud mide desde la SEC** (paso 6 de [[idea-valoracion-sec]]). Usa la fila de
  referencia (los 12 meses del último 10-Q, o el último anual) y el último anual para lo que le falte.
  - **El flujo es el mayor entre el EBITDA y el flujo operativo**, en toda fila: un deterioro no es caja (T 2022 pasa
    de 9,70 a 3,64 veces). La cobertura es el EBIT más lo que el piso le sumó al EBITDA; en Real Estate y midstream,
    el flujo sobre los intereses, con pares propios.
  - **Bancos, BDC, REIT hipotecarios y aseguradoras** miden patrimonio / activos. Las demás financieras sin EBIT, o con
    el EBIT aproximado, también, con pares propios.
  - **Quien quema caja** (flujo ≤ 0) va en escala fija, `0,30 × años de caja / (años + 1)`: queda siempre bajo el
    umbral del aviso "No comprar más", que sigue en 0,30.
  - Tiene eje 1.391 de los 1.419 símbolos con filas de la SEC, y contra el de Yahoo da Spearman 0,20: Yahoo medía la
    deuda contra el valor de mercado.
    Bajo 0,30 quedan 390 del universo y 17 de 36 en cartera. `radar_version` 5. Diseño, medición y límites en
    `10-Memoria/idea-valoracion-sec.md` § "Paso 6, eje Salud".

---

## 4. Lo que se toma de Jim Simons

Las fórmulas de Renaissance no son públicas. Lo que sí se conoce es el método, y se aplican cuatro principios:

1. **Ranking antes que valor absoluto.** Un P/E de 15 no dice nada; estar en el percentil 20 de su sector sí.
   Por eso los ejes son percentiles contra pares.
2. **Muchas señales débiles, ninguna decide sola.** Ya es el diseño de la Señal (7 votos con mínimo de 3). El
   radar suma 5 dimensiones con el mismo criterio: **ningún eje dispara nada por sí solo**.
3. **Medir antes de creer.** La foto semanal guarda **los ejes de todo el universo**, no solo de la cartera:
   medir solo lo que ya se compró es sesgo de supervivencia. Los ejes salen de columnas que ya están en
   `market`, y lo único que se baja son los tipos de cambio del balance, en una sola descarga por foto. El
   universo cuesta segundos. La **Señal**, en cambio, se guarda solo para
   cartera y ex-cartera (§ 5). A los 3 y 6 meses se mide qué ejes predicen el retorno posterior,
   y el que no predice se quita (§ 7).
4. **Reglas escritas, no intuición del día.** Hay dos candidatas, y se activan solo si la validación las
   respalda:
   - *No comprar con Salud < 0,3.*
   - *Revisar la venta si 3 ejes caen dos fotos seguidas.*

   Mientras tanto se muestran como avisos en la ventana, nunca como órdenes.

**Lo que no se toma:** alta frecuencia, apalancamiento fuerte y arbitraje estadístico de corto plazo. Ninguno
es compatible con una cartera de largo plazo ni con IB operando desde local.

---

## 5. La tabla `valoracion_historia` (ya creada)

La estructura vigente se ve con `SHOW CREATE TABLE valoracion_historia`. Tiene una fila por
`(account, symbol, fecha)` (clave `uq_valoracion_historia`) más el índice `idx_valoracion_fecha`. En cada fila
van:

- los **5 ejes**;
- el voto: `val_metodo`, `val_desvio`, `val_voto`;
- la Señal del día: `consenso_tag`, `consenso_suma`;
- los **insumos crudos** (P/E, P/B, EPS, yield, payout, ROE, ROA, márgenes, deuda, FCF, marketCap, target,
  `inst_score`, `fh_count`) y el `precio`;
- desde el 2026-11-28, el resto de los valores del 13F: `inst_ownership_pct`, `fh_buy_ratio`, `fh_sell_ratio`,
  `fh_total_value`, `new_entrants` y `full_exits`. Son la historia que `market` pisa en cada corrida, y la usa el
  plan de la regla del 13F (`10-Memoria/state-13f.md`);
- desde el mismo día, lo que permite seguir la evolución de la empresa: calls y puts del 13F y su variación,
  propiedad (insiders, mayor tenedor, acciones emitidas), analistas (recomendación, media, cantidad, target alto y
  bajo), márgenes bruto y EBITDA, y `categoriaActivo`. La lista está en `_COLS_HISTORIA_EMPRESA`
  (`Mysql_Market.py`). **Se guarda solo lo que no se puede volver a bajar**: precio, volumen y dividendos se
  reconstruyen desde Yahoo.

**Por qué los insumos crudos:** si mañana cambia una fórmula, la historia se recalcula sin volver a descargar
nada. Y el `precio` es la base para medir el retorno posterior.

**Volumen:** ~1.354 filas por semana, ~70.000 por año. No hace falta ninguna precaución.

**Punto de atención (2026-11-22) — con la etapa 1 rehecha, los insumos crudos ya no alcanzan.** La valoración
nueva lee campos que la tabla no guarda, así que hoy la foto **no** se podría recalcular. Hay que agregarlos en
la etapa 2, antes de la primera foto:

| Columna | Por qué hace falta |
|---|---|
| `dividendRate` | La trampa, el yield del eje Dividendo y el control de coherencia |
| `trailingAnnualDividendRate` | Reemplazo de `dividendRate` cuando falta, y la regla "no paga → 0" del eje |
| `currency`, `financialCurrency` | Con monedas distintas, la prueba del FCF y el eje Salud convierten con el tipo de cambio (§ 0.5). Además marcan las fotos que cargan el sesgo de moneda de § 9 |
| `fx_balance` | El tipo de cambio `financialCurrency → currency` con que la foto convirtió el FCF y la deuda. Sin él una foto vieja no se recalcula igual, porque la tasa se mueve. **NULL = misma moneda o sin tasa** (creada 2026-11-25) |
| `val_motivos` | Por qué se abstuvo o quedó limitada (§ 2.1) |
| `val_cobertura` | La cobertura del dividendo (§ 2) |
| `val_media` (a decidir) | La referencia del voto. Con ella se recalcula el voto con otra banda sin rehacer nada |

- Los tipos se copian de `SHOW CREATE TABLE market`, nunca se infieren.
- El comentario de `val_metodo` dice `'dividendo / pe_sector / pb_industria'` y tiene que pasar a
  `'dividendo / pb_industria / pe_forward / pe_trailing'`.
- **Limitación:** el método `dividendo` necesita la traza, y la foto no la guarda. Ese voto solo se puede
  recalcular con otra banda (por eso `val_media`), no con otra fórmula de la media.

**Resuelto en la etapa 2 (2026-11-23).** Entran las siete columnas, con el tipo literal de `SHOW CREATE TABLE market`
(verificado el mismo día):

```sql
ALTER TABLE valoracion_historia
  ADD COLUMN dividendRate float DEFAULT NULL,
  ADD COLUMN trailingAnnualDividendRate float DEFAULT NULL,
  ADD COLUMN currency char(6) DEFAULT NULL,
  ADD COLUMN financialCurrency char(6) DEFAULT NULL,
  ADD COLUMN val_motivos varchar(120) DEFAULT NULL,
  ADD COLUMN val_cobertura float DEFAULT NULL,
  ADD COLUMN val_media float DEFAULT NULL,
  MODIFY COLUMN val_metodo varchar(12) DEFAULT NULL COMMENT 'dividendo / pb_industria / pe_forward / pe_trailing';
```

- **`trailingAnnualDividendRate` va con `DEFAULT NULL`, no con el `'0'` de `market`.** En la foto un 0 tiene que
  significar "no paga": "sin dato" queda en NULL.
- **`val_cobertura` infinita se guarda NULL.** Es el caso en que ni la ganancia ni el flujo cubren el dividendo; la
  trampa queda escrita en `val_motivos`. NULL también cuando no se mide (sector exento o sin dividendo).
- `val_motivos` son los motivos de `valoracion()` separados por coma; NULL si no hay ninguno. El más largo medido
  tiene 47 caracteres.
- **El orden importa.** Sin el `ALTER` el insert falla por columnas desconocidas, y `wait_rate` sella `last_run`
  igual: el agente no vuelve a intentar hasta dentro de 7 días.

### Decisión cerrada (2026-11-21) — la Señal solo para cartera y ex-cartera

Se descartó calcular la Señal de todo el universo: es costoso y no tiene consumidor. **Una empresa nueva
entra a cartera siempre por criterio humano**, así que la Señal de las 1.298 filas que nunca estuvieron en
cartera no alimenta ninguna decisión automática. Lo único que un camino autónomo puede recomprar es una
**ex-cartera** (`encartera = 'N'`).

Medido hoy en la cuenta Stock:

| `encartera` | Filas | Con `consenso_suma` | `consenso_suma >= 4` |
|---|---|---|---|
| `Y` | 39 | 39 | 8 |
| `N` | 23 | 6 (viejas, sin refrescar) | 0 |
| `NULL` | 1.298 | 0 | — |

Hay 139 símbolos con historia en `booktrading`: 39 en cartera, 22 ex-cartera con fila en `market` y **78 sin
fila en `market`** (deslistados, renombrados o ETF que `audit_portfolio` borra). Esos 78 no pueden volver
solos: los candidatos salen de `market`. Si una fila reaparece por el pipeline del Screener, nace con
`encartera` NULL, o sea como empresa nueva. `GOLD` figura con `encartera = 'N'` sin ninguna operación en el
libro, así que no es una ex-cartera real.

Por eso:

- `refresh_consenso_tags` pasa a recorrer **`encartera IN ('Y','N')`** (62 filas en vez de 39). El contexto de
  percentiles (`contexto_consenso`) sigue armado contra la cartera, igual que hoy.
- La foto **copia** `market.consenso_tag` / `consenso_suma` y no calcula nada. Queda NULL en el resto del
  universo. Hace falta corregir el comentario de la columna. El tipo es el literal de `SHOW CREATE TABLE`,
  verificado el 2026-11-21:

```sql
ALTER TABLE valoracion_historia
  MODIFY COLUMN consenso_tag varchar(15) DEFAULT NULL
  COMMENT 'Copia de market.consenso_tag del dia. Existe para encartera Y y N; NULL en el resto del universo, que no tiene Senal calculada';
```

### 5b. La marca "no la queremos de vuelta"

**Qué hay hoy:** nada. No existe columna ni filtro que impida recomprar una ex-cartera. Y el único camino que
propone compras solo, `select_candidatos_ia` (`Mysql_IaTrace.py:115`, contexto de `Agente_ClaudeIA` en
`Class_DashBot.py:774`), filtra `encartera IS NULL OR encartera != 'Y'`: **incluye el universo entero**, lo
que contradice la regla del criterio humano. Hoy devuelve 0 filas solo porque el universo no tiene
`consenso_suma`, no porque lo filtre. Oportunidades BUY no compra: manda el TOP 5 a Telegram y decide una
persona.

**Diseño — aprobado por el usuario el 2026-11-21:** tres columnas en `market`. Son por `account`, como toda
la tabla (`uq_market_account_symbol`):

| Columna | Qué significa |
|---|---|
| `reingreso` | `'N'` = no la queremos de vuelta. **NULL = puede volver** (default) |
| `reingreso_motivo` | Por qué, en una línea. Se escribe junto con la marca |
| `reingreso_update` | Cuándo se decidió. Sirve para revisar vetos viejos |

```sql
ALTER TABLE market
  ADD COLUMN reingreso char(1) DEFAULT NULL
    COMMENT 'N = ex-cartera que no queremos de vuelta: ningun camino autonomo la recompra. NULL = puede volver. La pone siempre una persona; el sistema solo sugiere',
  ADD COLUMN reingreso_motivo varchar(120) DEFAULT NULL
    COMMENT 'Motivo de la marca reingreso, escrito por quien la puso',
  ADD COLUMN reingreso_update datetime DEFAULT NULL
    COMMENT 'Cuando se puso o se quito la marca reingreso';
```

Las columnas se agregan **al final** (hoy la última es `consenso_suma`, posición 86). Los dos lectores con
`SELECT *` (`select()` y `select_all()`) devuelven los nombres de columna y sus consumidores leen por nombre,
así que agregarlas al final no corre ninguna posición. (`select_all()` se borró el 2026-12-07 con la unificación del
β, `ddeb5a9`: su único llamador era `Agente_StockBeta`.)

**Primera marca, decidida por el usuario el 2026-11-21: HASI.** Es una de las tres sugeridas (payout 1,56 en
Financial Services, fuera de REIT). PFE y ACI quedan sin marca.

**Aplicado en BD el 2026-11-22:** las tres columnas quedaron en las posiciones 87 a 89. El comentario de
`valoracion_historia.consenso_tag` de § 5 también quedó aplicado.

**Revertido el 2026-11-22 — HASI no se marca.** El usuario quiere que HASI pueda volver a la cartera si cumple
las demás condiciones; la marca se había aplicado por una lectura equivocada de esa decisión y se quita (las tres
`reingreso` y `reingreso_motivo` a NULL, `reingreso_update` sellado con la fecha en que se quitó). **Hoy no hay ninguna ex-cartera marcada:**
las columnas quedan listas para la etapa 2b, sin primera marca.

**Reglas:**

- **La pone una persona, siempre.** El sistema solo **sugiere**, con criterios de la valoración:
  - trampa de yield (cobertura > 1, § 2; hasta el 2026-11-22 era payout > 1);
  - Señal `SALIDA` o `ALERTA`;
  - Salud < 0,3, pero solo si la validación de § 8 respalda el eje.
- **Dónde se marca:** un menú de clic derecho en la grilla del Screener (hoy no tiene ninguno): "No
  recomprar…", que pide el motivo, y "Permitir recompra". La escritura vive en
  `MarketScreen.set_reingreso(account, symbol, motivo)`, lista para exponerla en server-api (API-first).
  **Cambiado en la implementación (2026-11-23):** no es un menú de clic derecho nuevo. Las dos opciones van al
  pie del menú que ya abre el **clic izquierdo sobre la columna Symbol** (`bind_tv_web_menu`, el de TradingView
  y Análisis), con un parámetro `extras`. "No recomprar…" solo aparece en una ex-cartera sin marca, y "Permitir
  recompra" solo en una marcada. `set_reingreso` marca solo filas con `encartera = 'N'`, así que la regla no
  depende de la UI.
  **Agregado el 2026-12-07:** la columna Cart muestra `✗` en vez de `N` en una ex-cartera marcada
  (`_CART_NO_REINGRESO`, `Class_Screener.py`). Hasta entonces la marca no se veía en la grilla.
- **Quién la respeta:** `select_candidatos_ia` pasa a `encartera = 'N' AND reingreso IS NULL`. Solo
  ex-cartera y sin veto. Oportunidades BUY (`oportunidades_buy`) y el ranking de Rebalanceo no necesitan el
  filtro: recorren solo las posiciones vivas, así que nunca proponen una ex-cartera (verificado el 2026-12-07).
  **Agregado el 2026-12-07 — Re-entry Scanner (BACKLOG 56):** `Agente_ReentryScanner` avisa por Telegram, una
  vez por día, una ex-cartera que vuelve a ser oportunidad, con el mismo filtro y `reentrada=True`: Señal
  `consenso_suma >= 3`, ganancia realizada en el libro, precio bajo el costo medio de compra y sector no
  saturado en la cartera (`RebalanceEngine.sector_saturado`, `design-rebalanceo.md` § 5.2). Es un aviso, no una
  compra: decide una persona. Mientras califique se recuerda cada 7 días, y corta comprándola o marcándola `✗`.
- **Recomprar a mano borra la marca.** Si una persona vuelve a comprar, ya decidió de nuevo. El `UPDATE` de
  `dividends_en_market_stock` que sube `encartera` a `'Y'` también pone `reingreso` en NULL. Sin eso, un veto
  de 2022 volvería a aplicarse en silencio a la próxima venta. **Confirmado por el usuario el 2026-11-21:**
  después de esa venta vuelve a ser una ex-cartera común, y entra solo si cumple el resto del filtro (Señal
  `consenso_suma >= gate_consenso_min`, que por defecto es 4, y no ser ETF).

**Las 22 ex-cartera de hoy**, para la primera marca. Las tres con trampa de yield serían las sugerencias:

| Símbolo | Última operación | Sugerencia |
|---|---|---|
| BTI | 2026-11-16 | |
| PFE | 2026-10-21 | trampa de yield (payout 2,46) |
| BP | 2026-09-28 | |
| CVS | 2026-06-24 | |
| ABX | 2026-05-29 | |
| HASI | 2026-05-27 | trampa de yield (payout 1,56, Financial Services) |
| O | 2026-03-31 | |
| B | 2025-12-19 | |
| INTC | 2025-09-08 | |
| CNH | 2025-07-02 | |
| ACI | 2025-06-04 | trampa de yield (payout 3,65) |
| SO | 2025-04-04 | |
| OHI | 2023-10-03 | |
| PAAS | 2023-08-18 | |
| GILD | 2023-04-26 | |
| CAG | 2022-04-20 | |
| BVN | 2022-03-03 | |
| F | 2021-11-22 | |
| CRESY | 2021-02-08 | |
| STAG | 2021-01-20 | |
| PG | 2020-10-19 | |
| C | 2020-09-01 | |

O, OHI y STAG también tienen payout > 1, pero son REIT: ahí es normal y no se sugieren.

**Superada el 2026-11-22 — con la regla nueva de § 2 la columna "Sugerencia" cambia entera.** La tabla de
arriba queda como estaba, porque fue la base de la decisión sobre HASI. Con la cobertura:

- **La única trampa en ex-cartera es CRESY** (cobertura 4,03). Y descansa en un solo número: su `forwardEps`
  es 0,12 veces el trailing, así que depende de la Decisión abierta 4.
- **PFE y ACI dejan de ser trampa:** su dividendo lo cubre la ganancia esperada o el FCF. Quedan con el motivo
  `payout cubierto`, que se ve pero no se sugiere.
- **HASI queda exenta** por ser `Asset Management`. No es que esté cubierta: no se mide (ver el matiz de
  PSEC en § 0.2).

  **Matizado el 2026-11-28:** sin la exención, HASI se mide. Tiene cobertura 0,51, así que no es trampa
  (§ 9.9).

---

## 6. Arquitectura

```
Agente_ValoracionSemanal  (Class_AgentManager — solo coordina y loguea)
  └── sync_valoracion_semanal(account)        Class_Screener.py, función de módulo
        ├── MarketScreen.load_universo_valoracion(account)   lee market (Stock)
        ├── contexto_consenso / votos_consenso               la Señal (ya existe)
        ├── valoracion_radar.pares_por_grupo / valoracion / ejes_radar   funciones puras, sin BD
        └── MarketScreen.insert_valoracion_historia(filas)   upsert
```

| Pieza | Dónde | Qué hace |
|---|---|---|
| `valoracion_radar.py` (nuevo) | `AppValuations/` | Funciones puras: `valoracion` (**el único que decide barata/cara**, § 2.1), `serie_rendimiento_anual`, `ejes_radar`, `pares_por_grupo` (las listas ordenadas por sector e industria: de ahí salen las medianas de § 2 y los percentiles de los ejes). Constantes `BANDA_VAL = 0.10` y `MIN_PARES = 10`; las del dividendo (`COHERENCIA_DIVIDENDO`, `VENTANA_DIVIDENDO_DIAS`, `DIVIDENDO_VIGENTE_DIAS`) y las exenciones de la trampa (`SECTORES_SIN_PAYOUT`, `INDUSTRIAS_SIN_PAYOUT`). Sin BD, se prueban con un DataFrame |
| `voto_valuacion` | `consenso_score.py` | `voto_valuacion(fila, pares)` devuelve `valoracion(fila, pares)["voto"]` en vez de traducir `categoriaActivo`. `fila` es la del universo de valoración, no la de la cartera: sin fila (ETF, par cripto) se abstiene. Sin `pares` desde el 2026-12-29 |
| Los tres armados de la serie y el gráfico | `Class_Screener.py:3332` y `:~1250`, `Class_customer.py:2930`, `Class_DataFrame.py:2293` | Llaman a `serie_rendimiento_anual` y a `valoracion`. El gráfico dibuja la banda que recibe |
| `contexto_consenso` | `Class_Screener.py:3205` | Suma `valoracion` (el universo, por símbolo) y `pares` (`pares_por_grupo`, de donde salen las medianas por sector e industria). Se arman **una vez por pasada**, como ya pasa con los percentiles de Net y Flujo. La firma no cambió. Medido: 0,15 s. Desde el 2026-12-29 ya no arma `pares`: el voto compara contra la historia propia que trae `load_universo_valoracion` |
| `load_universo_valoracion`, `insert_valoracion_historia`, `load_radar` | `MarketScreen` (`Mysql_Market.py`) | Lectura del universo, con el `fx_balance` de la **última foto** (`LEFT JOIN valoracion_historia`): el voto corre cada 5 min y no baja tipos de cambio. `sync_valoracion_semanal` lo pisa con la tasa del día. Upsert con `executemany … ON DUPLICATE KEY UPDATE`; lectura de la última foto y de la historia para la ventana |
| `sync_valoracion_semanal` | `Class_Screener.py` | Orquesta, igual que `sync_dividend_status_screener` |
| `refresh_consenso_tags` + `load_cartera_inst` | `Class_Screener.py:3258`, `Mysql_Market.py:302` | `load_cartera_inst` suma un parámetro opcional `encartera="Y"`, así que sus otros 4 llamadores no cambian. `refresh_consenso_tags` lo llama dos veces: la cartera arma el contexto de percentiles y la ex-cartera (`encartera="N"`) se suma después. **Cambiado en la implementación:** el plan decía una tupla `("Y", "N")` en una sola llamada, pero entonces el contexto se armaría también con la ex-cartera |
| `select_candidatos_ia` | `Mysql_IaTrace.py:115` | `encartera = 'N' AND reingreso IS NULL` (§ 5b) |
| `set_reingreso` | `MarketScreen` (`Mysql_Market.py`) | Pone o quita la marca con motivo y fecha. Acepta un símbolo o una lista. La llaman el menú del Screener y `dividends_en_market_stock` (`DashMain.py`), que borra la marca de lo que está en cartera en cada ciclo |
| `Agente_ValoracionSemanal` | `Class_AgentManager.py` + `register_threads()` | `@wait_rate(604800, persist=True, desc="Foto semanal de valoración (7d)", nivel=2)`, con log en uno de los 7 `Agente.*`, que ya van a `agentes.log` |

**Lo que informa el agente:** `len(filas)` enviadas, no el `rowcount`, porque en un upsert el `rowcount` cuenta
2 por cada update (ver CLAUDE.md § "Patrón para agregar un nuevo agente"). Un retorno 0 con filas no vacías es
un **error de BD**.

**API-first:** la lectura (`load_radar`) queda lista para exponerla después como tool de server-api
(`get_valoracion`). No entra en este plan.

---

## 7. La ventana del radar

- **Botón "Radar"** en el Screener, junto a "Señal Cripto" (`Class_Screener.py:830`). Muestra la cartera de
  Stock (`encartera = 'Y'`).
- **Una grilla de radares chicos**, uno por posición. La forma son los 5 ejes y el relleno tiene el color del
  tag de la Señal (la misma paleta del Screener). Se ordenan por Señal y, dentro de cada Señal, por área.
  Matplotlib polar con `FigureCanvasTkAgg`, que ya se usa en `Class_Analisis.py`.
- **Sin números en la grilla.** El valor de cada eje aparece solo en el tooltip.
- **Clic en un radar → detalle:**
  - el radar grande, con la mediana de su sector superpuesta en punteado;
  - la evolución de los 5 ejes en las últimas 12 fotos, junto al precio;
  - una línea de "qué cambió": los ejes que se movieron más de 0,15 desde la foto anterior.
- **Avisos** de las reglas de § 4 como insignias. Son solo avisos, no generan órdenes.
- Hasta que haya dos fotos, el detalle muestra el radar sin historia.

**Cómo quedó (2026-11-27).** Todo lee de `valoracion_historia`: la ventana no calcula ningún eje al abrirse.

- **Botón "Radar"** junto a "Señal Cripto" (`Class_Screener.py:881`). Abre `_show_radar_cartera`
  (`Class_Screener.py:2619`). Es una ventana única: un segundo clic la trae al frente.
- **Datos.** `load_radar(account, fotos=12)` trae las últimas 12 fotos de la cartera. `load_radar(account,
  universo=True)` trae la última foto de todo el universo, y con ella `pares_por_grupo` arma los pares de la
  mediana. Sin foto, la ventana avisa que la escribe `Agente_ValoracionSemanal` y no se abre.
- **La grilla.** Son 10 radares por fila, sin nombres de ejes ni números. El título es el símbolo, con el color
  de la Señal y un ⚠ si tiene aviso. El orden lo da `orden_senal` (UNANIME primero, S/D al final) y, dentro de
  cada Señal, `area_radar`, el área del polígono de 0 a 1. Al pie va el conteo por Señal y cuántos tienen aviso.
- **El tooltip** muestra los 5 ejes con dos decimales, el área, la fecha de la foto y los avisos. Un eje sin dato
  dice "s/d".
- **El detalle** se abre con un clic en el radar (`_radar_detalle`, `Class_Screener.py:2752`). Tiene:
  - el radar grande, con la mediana de los pares en punteado blanco (`mediana_ejes`). Un rótulo dice contra qué
    grupo se compara: el sector, o la industria en `Financial Services`;
  - con 2 fotos o más, los 5 ejes y el precio de cada foto, en un gráfico a la derecha;
  - "qué cambió" (`cambios_radar`): los ejes que se movieron más de 0,15 desde la foto anterior;
  - los avisos (`avisos_radar`), en naranja y con la leyenda "no generan órdenes".
- **Las reglas, en `valoracion_radar.py`:** `UMBRAL_CAMBIO_EJE = 0.15`, `SALUD_MIN_COMPRA = 0.3` y
  `EJES_CAIDA_VENTA = 3`. La ventana solo las dibuja.
- **La paleta y el orden de la Señal** viven en `Class_DataFrame.py` (`color_senal`, `orden_senal`), junto a
  `draw_radar`. La grilla, el detalle y "Análisis {symbol}" usan el mismo dibujante.

**Agregado el 2026-11-28 (pedido del usuario): la Señal va escrita debajo de cada radar.** El color sólo no
alcanzaba para leerla, y la suma no aparecía en ningún lado. El rótulo es el mismo del popup del Screener:
"↗ TENDENCIA (+2)", el tag solo si no hay suma, o "— S/D". Va en el color de la Señal.

- Lo escribe `draw_radar` con `rotulo_senal(tag, suma)` (`Class_DataFrame.py`), así que aparece solo en los
  tres lugares: la grilla, el detalle y "Análisis {symbol}". Ningún llamador cambió, salvo el detalle, que ahora
  pasa `fontsize=9` en vez de agrandar los nombres de los ejes por su cuenta.
- **La posición va en puntos, no en fracción del eje.** En el radar chico de "Análisis {symbol}" los nombres de
  Salud y Pasado llegan al borde inferior, y un rótulo puesto a una fracción fija del eje los pisaba. Debajo de
  los nombres se corre 1,6 veces la letra; en la grilla, que no tiene nombres, 4 puntos.
- Una fila con los cinco ejes vacíos igual muestra su Señal. Sin fila ("sin foto") no hay rótulo.
- En "Análisis {symbol}" la figura usa `layout="tight"`, así que el rótulo achica un poco el radar.

**Agregado el 2026-11-28 (pedido del usuario): los contadores del pie filtran, y la grilla tiene scroll.** Es el
mismo esquema de la ventana Señal:

- Un clic en un contador deja solo los radares de esa Señal. "⚠ con aviso" deja solo los que tienen aviso.
  Otro clic en el mismo contador, o en "Todas", vuelve a mostrar todos. El contador activo se resalta y el
  encabezado dice "20 de 39 símbolos".
- **Antes no había scroll.** La figura se estiraba al alto de la ventana, con un tope de 900 px, así que con más
  de 5 filas (50 posiciones) los radares se achicaban para entrar. Hoy cada fila mide 140 px y la grilla va dentro
  de un lienzo con barra de scroll y rueda del mouse. El ancho sigue al de la ventana.
- Filtrar vuelve a dibujar solo los radares visibles, con el mismo orden.
- **Los conteos no coinciden con los de la ventana Señal, y es correcto.** La grilla cuenta la Señal de la foto y
  la ventana Señal la de hoy. El 2026-11-28, con la foto del 23/11: TENDENCIA 20 en la grilla y 13 en la ventana
  Señal.
- Probado con la ventana suelta, sin la app: con los 39 de la cartera, TENDENCIA deja 20 y "con aviso" deja 13.
  Con la ventana achicada a 420 px, el scroll llega a la última fila.

**Punto de atención: la regla de venta puede dispararse por ruido.** "Revisar la venta" cuenta cualquier baja,
sin umbral, como dice la regla de § 4. Un eje que es un percentil se mueve unas centésimas de una semana a otra
aunque la empresa no cambie, así que tres ejes que bajan un poco dos fotos seguidas alcanzan para el aviso. No se
le puso umbral, porque eso es decidir la regla antes de validarla (etapa 6). Necesita tres fotos, así que no
puede aparecer antes del 2026-12-07.

### 7b. El radar del símbolo, junto al gráfico de Rentabilidad (pedido del usuario, 2026-11-21)

La ventana **"Análisis {symbol}"** (`window_analisis`, `Class_customer.py:5158`) tiene tres figuras en fila:

| Figura | Qué muestra |
|---|---|
| `fg1` | Rentabilidad por períodos (`graph_returns_periodos`) |
| `fg2` | Rendimiento del dividendo |
| `fg3` | Performance del símbolo |

Cada figura mide 5,78 × 2,0 pulgadas a 110 dpi, así que entre las tres ya ocupan el ancho de la pantalla. Una
cuarta figura no entra.

**El radar entra dentro de `fg1`.** La figura se parte en dos ejes: a la izquierda las barras de rentabilidad
(~60%) y a la derecha el radar polar (~40%). No se agrega ningún frame y la ventana no cambia de tamaño.

- El radar sigue la misma regla que la grilla: **sin números**. La forma son los 5 ejes y el relleno tiene el
  color del tag de la Señal. Desde el 2026-11-28 la Señal también va escrita debajo, con su suma (§ 7).
- Lee la última foto de `valoracion_historia` con `load_radar`, sin calcular nada al abrir la ventana. Si el
  símbolo no tiene foto, el lado derecho queda vacío con la leyenda "sin foto".
- **Un solo dibujante:** `draw_radar(ax, ejes, color)` en `Class_DataFrame.py`. Lo usan esta ventana, la
  grilla de § 7 y el detalle de un radar.
- **Punto de atención — Rentabilidad tiene dos dibujantes.** `graph_returns_periodos` (`Class_customer.py:6708`)
  y `draw_rentabilidad` (`Class_DataFrame.py:3054`, que usa el popup del Screener) dibujan el mismo gráfico.
  Partir la figura obliga a tocar uno, así que se usa `draw_rentabilidad` en los dos lugares y se borra el
  gemelo, que es la regla de reutilizar antes que duplicar. Antes de borrarlo se compara que dibujen lo mismo.

**Corregido el 2026-11-27, al hacerlo: los dos dibujantes no dibujaban igual.** Calculaban las mismas barras y
los mismos números, pero el gemelo fijaba el ancho del eje en el mínimo y el máximo × 1,25. Con todas las barras
negativas el límite derecho quedaba por debajo de cero, y con todas positivas el izquierdo por encima: en 11 de
las 39 posiciones de cartera había barras cortadas o el cero quedaba fuera. En XIFR la barra de 1 semana (−10,8%)
no se veía. `draw_rentabilidad` deja que matplotlib calcule el ancho, así que no tenía ese defecto. Se quedó
`draw_rentabilidad` y se borró `graph_returns_periodos`. La medición está en § 9.7.

Cómo quedó:

- **`draw_rentabilidad(..., ax=None)`** (`Class_DataFrame.py:3058`). Sin `ax` limpia la figura y dibuja en ella
  entera, como antes. Con `ax` dibuja en ese eje y no llama a `cv.draw()`: lo hace quien arma la figura. Las
  barras viven en `_barras_rentabilidad`.
- **`window_analisis`** (`Class_customer.py:5148`) parte `fg1` con un `gridspec` de 3 a 2: Rentabilidad a la
  izquierda y el radar polar a la derecha, con el título "Valoración dd/mm" de la foto.
- **`load_radar(account, symbol=None, fotos=1)`** (`MarketScreen`, `Mysql_Market.py:1405`). Lee las últimas
  `fotos` fechas de `valoracion_historia`: sin `symbol` trae la cartera (`encartera = 'Y'`) y con `symbol` solo
  ese. Lo usará también la ventana de § 7.
- **`draw_radar(ax, ejes, color)`** y **`color_senal(tag)`** (`Class_DataFrame.py:3170`). Un eje sin dato se
  dibuja punteado y con la etiqueta en gris, nunca como 0. La paleta de la Señal vive acá y no en
  `Class_Screener`, porque `Class_customer` no puede importar el Screener sin armar un ciclo.

**Lo que cambia también en el Screener y en el panel.** `draw_rentabilidad` lo usan el popup del Screener
(`Class_Screener.py:1340`) y el del panel (`DashMain.py:4072`), y se corrigieron dos defectos que se veían en
la imagen:

- La etiqueta de una barra negativa chica iba a la izquierda del cero y pisaba el nombre del período. Hoy va a
  la derecha.
- Las etiquetas que van afuera de la barra salían del borde del eje. Hoy el eje deja un 12% de margen a la
  derecha.

**Agregado el 2026-11-28 (pedido del usuario): en las ventanas de Diversificación el radar reemplaza al panel de
datos.** Las cuatro ventanas (dividendos, sector, tipo de activo y región: `detalle_graph` en `DashMain.py`)
tenían a la izquierda del gráfico un panel de texto con precio, Growth 5y, APR, Div Yield, Div Rate, P/E, Beta,
Inst Score y Señal.

- **En una acción** el panel muestra el radar de la última foto con la Señal debajo. Es el mismo dibujante y la
  misma foto que "Análisis {symbol}", con el título "{symbol} / Valoración dd/mm". Sin foto queda "sin foto",
  como TLT, que es ETF.
- **FCI y Crypto conservan sus métricas** (Volatilidad, Sharpe, Max Drawdown, Profit Factor, Inst Score y Señal),
  porque no tienen foto en `valoracion_historia`.
- **La Señal debajo del radar es la de la foto, no la de hoy**, igual que en "Análisis" y en la grilla. El panel
  viejo leía la Señal vigente de `market`, así que pueden no coincidir: T figura "→ NEUTRO (-1)" en la foto del
  23/11 y "→ NEUTRO (+1)" en `market` el 28/11.
- El panel mide 155 px de ancho. La figura es de 1,38 × 2,2 pulgadas a 110 dpi (151 px), con margen 0,3.

---

## 8. Validación — a los 3 y a los 6 meses

Usa solo `valoracion_historia`, porque el `precio` de las fotos siguientes da el retorno.

- **Retorno posterior a 13 y a 26 semanas**, contado **contra la mediana de su sector** en el mismo período.
  Así se le quita el viento del sector y queda lo que aporta el eje.
- **Por eje:** se reparte el universo de cada foto en quintiles y se mide la diferencia de retorno entre el
  quintil alto y el bajo, más la correlación de rangos (Spearman).
- **Criterio:**
  - Un eje **se queda** si el quintil alto le gana al bajo en la mayoría de las fotos, con signo estable.
  - Si no, el eje se marca "no predice" en la ventana. Si a los 6 meses sigue igual, se quita.
- **Lo mismo para el voto `Val`**, el nuevo contra el viejo. El viejo se puede recalcular desde los insumos
  crudos de cada foto.
- **Primera lectura a las 13 semanas, decisión a las 26.** Se mide sobre la ventana vigente, no sobre años de
  historia (ver `feedback_medir_ventana_vigente`).
- **Punto de atención — supervivencia.** Un símbolo que sale de `market` (deslistado) deja de tener precio en
  las fotos siguientes. Se cuenta como pérdida en la validación, no se descarta: descartarlo infla el
  resultado.

---

## 9. Plan de ejecución — un cambio a la vez

Cada etapa es un commit con su doc, y entre etapas el usuario revisa.

| Etapa | Qué | Toca la app | Antes de comitear se mide |
|---|---|---|---|
| **1** ✅ | `valoracion_radar.py` (funciones puras) + `AppTest/diag_valoracion_radar.py` | No | Sobre el universo y sobre la cartera: método asignado a cada símbolo, `Val` viejo contra nuevo, **cuántos tags de la Señal cambian** (cartera y ex-cartera) y la distribución de cada eje |
| **2** ✅ | Foto semanal: métodos de `MarketScreen`, `sync_valoracion_semanal`, el agente y `export_hijo.bat` | Sí, solo escribe la tabla nueva | Primera foto: filas, ejes `NULL` por sector, y que la Señal guardada coincida con `market.consenso_tag` en cartera y ex-cartera |
| **2b** ✅ | Marca de no reingreso (§ 5b): el `ALTER` de `market`, `set_reingreso`, el menú del Screener, la Señal de las ex-cartera en `refresh_consenso_tags`, el filtro de `select_candidatos_ia` y el borrado al recomprar | Sí | Que `refresh_consenso_tags` escriba 62 filas. Que `select_candidatos_ia` no devuelva ninguna fila con `encartera` NULL ni con veto |
| **3** ✅ | Un solo método (§ 2.1): los cinco lugares de § 0.1b pasan a `serie_rendimiento_anual` + `valoracion`, el gráfico dibuja la banda del voto y se borra `dividends_rendimiento.py` | Sí | Cuántos símbolos pasan de `I` a `S` y de `S` a `I`, en cartera y fuera. Que `N` no cambie. Que el gráfico de un símbolo y su voto digan lo mismo |
| **4** ✅ | `Val` nuevo dentro de la Señal (`voto_valuacion` + `contexto_consenso`) | Sí | Los tags que cambian, comparados con lo que anticipó la etapa 1 |
| **5** ✅ | Ventana del radar (§ 7) y el radar dentro de "Análisis {symbol}", junto a Rentabilidad (§ 7b). **5a ✅** (§ 7b), **5b ✅** (§ 7) | Sí, solo UI | Que Rentabilidad dibuje igual que antes de partir la figura. Que la grilla respete el orden y el color de la Señal, y que el detalle funcione con y sin historia |
| **6** | Validación a las 13 y 26 semanas, y decisión sobre las reglas | No | § 8 |

**La foto va antes de corregir el voto a propósito.** El reloj de la validación arranca con la primera foto,
y cada semana de atraso es una semana menos de muestra. Los insumos crudos permiten recalcular la historia con
la fórmula definitiva, así que no hace falta esperar a tenerla cerrada.

**Lo que no espera a la validación son los defectos 1 a 4 de § 0.2.** Son errores de cuenta, no hipótesis,
así que se corrigen en las etapas 3 y 4. Lo que se valida es si los ejes y las reglas **predicen**.

**Cambiado el 2026-11-22 — la etapa 3 va antes que la 2b.** El control de coherencia de § 2 atrapa los
dividendos 100 veces corridos o en otra moneda muy distinta, pero no los de CAD (~1,4×) ni EUR (~0,86×), que
caen dentro de [0,5 ; 2]. Hay **31 filas** con método `dividendo` y balance en otra moneda (CAD 18, EUR 6, BRL 2,
MXN 2, GBP 2, CNY 1); en cartera ABEV, ENB, RELX, TIMB y UL, en ex-cartera BTI. El sesgo vive en la última fila
de las trazas guardadas y solo se va cuando la etapa 3 las reescribe con `serie_rendimiento_anual`. La 2b es la
primera etapa donde la valoración sugiere algo (la marca de § 5b), así que tiene que leer trazas limpias.

La foto (etapa 2) no espera: las fotos anteriores a la etapa 3 cargan el sesgo, y se reconocen por
`financialCurrency != currency` si la etapa 2 agrega esas columnas (§ 5).

**Cambiado el 2026-11-23 — la etapa 3 va también antes que la 2.** La etapa 1 se comiteó con
`serie_rendimiento_anual` sin llamadores: era una cuarta copia de la serie, junto a las tres que debía reemplazar.
La regla del proyecto es no duplicar funciones ni datos, así que la etapa 1 no estaba cerrada hasta que esa
función reemplazara a las otras. Efecto sobre la foto: ya no hay fotos con el sesgo de moneda, porque la primera
se toma con las trazas nuevas.

**Matizado el 2026-11-23 — las trazas nuevas no están escritas todavía.** La etapa 3 cambió quién arma la traza,
pero no reescribió las que ya están en `market`: medido ese día, **las 1.296 trazas son anteriores a la etapa 3**.
Cada camino las reescribe en su corrida siguiente. La cartera lo hace en cada ciclo del panel. La ex-cartera rota
150 símbolos cada 3 días, unos 27 días para el universo completo. La foto lee la traza de `market` (1.085 filas
votan con el método `dividendo`), así que antes de la primera conviene una pasada completa de la ex-cartera:
`sync_dividend_status_screener(account, limit=2000)`, unas 1.300 descargas de Yahoo.

**La pasada se corrió el 2026-11-23, antes de la primera foto:** 1.315 símbolos, 0 errores, 44,9 minutos. Los
deslistados y los que Yahoo contesta con 404 conservan su traza vieja.

### 9.1 Lo que midió la etapa 1 (cuenta Stock)

`AppTest/diag_valoracion_radar.py`, solo lectura. 1.354 acciones: 39 en cartera (Y), 23 ex-cartera (N).

#### Medición del 2026-11-22 (vigente)

Con el dividendo de 12 meses del historial, la trampa por cobertura y el P/E forward separado del trailing.

| | dividendo | pb_industria | pe_forward | pe_trailing | sin método |
|---|---|---|---|---|---|
| Universo | 1.082 | 27 | 96 | 32 | 117 |
| Cartera Y | 18 | 0 | 11 | 1 | 9 |
| Ex-cartera N | 19 | 1 | 3 | 0 | 0 |

**`Val` viejo (filas) contra nuevo (columnas), universo:**

| viejo \ nuevo | +1 | 0 | −1 | — |
|---|---|---|---|---|
| +1 | 327 | 161 | 18 | 2 |
| 0 | 53 | 21 | 37 | 106 |
| −1 | 21 | 89 | 510 | 9 |

- **Control:** el tag recalculado coincide con `market.consenso_tag` en **39 de 39**.
- **Tags que cambian: 6 de 39 en Y, 3 de 23 en N.**

| Grupo | Símbolo | Tag | `Val` | Método | Desvío |
|---|---|---|---|---|---|
| Y | CCI | TENDENCIA → NEUTRO | +1 → 0 | dividendo | −0,01 |
| Y | CIG | TENDENCIA → NEUTRO | +1 → −1 | pe_forward | −2,23 |
| Y | CTRM | CONSENSO → UNÁNIME | 0 → +1 | pe_trailing | 0,97 |
| Y | FIRY | TENDENCIA → CONSENSO | 0 → — | — | — |
| Y | PBR | TENDENCIA → CONSENSO | −1 → +1 | pe_forward | 0,62 |
| Y | SNDL | NEUTRO → ALERTA | 0 → −1 | pe_forward | −1,68 |
| N | BP | TENDENCIA → CONSENSO | −1 → +1 | pe_forward | 0,32 |
| N | CRESY | CONSENSO → TENDENCIA | 0 → −1 | pe_forward | −1,50 |
| N | O | TENDENCIA → NEUTRO | +1 → 0 | dividendo | −0,08 |

- **Trampas:** 38 en el universo, 20 de ellas votarían `+1` y quedan en 0. En cartera **CIG** (cobertura 5,00) y
  **TU** (1,04); en ex-cartera **CRESY** (4,03). FMC y VALE, que eran trampa con el payout, quedan como
  `payout cubierto`.

| Motivo | Universo | Y | N |
|---|---|---|---|
| `dividendo incoherente` | 61 | 4 (CIG, PBR, TU, VALE) | 1 (BP) |
| `pérdida esperada` | 30 | 8 (BBAI, CFRXQ, CHPT, LUNR, PLUG, SMR, WKHS, XIFR) | 0 |
| `trampa` | 38 | 2 | 1 |
| `payout cubierto` | 84 | 2 (FMC, VALE) | 2 (ACI, PFE) |

- **Pagan y quedan sin categoría nueva** (conservan la vigente): 74 en el universo, 6 en Y, 2 en N. Son los
  `dividendo incoherente` más los que tienen menos de 3 años de traza.
- **Testigos:** BVN, PAAS, ALLE, JCI, FLO y EMBC no quedan marcados como incoherentes. HASI, PFLT, PSEC y ENB
  quedan con cobertura `None` (exentos).
- **Ejes, universo (n · p25 / p50 / p75):** valor 1.237 · 0,24 / 0,43 / 0,75; futuro 1.226 · 0,24 / 0,50 /
  0,75; pasado 1.282 · 0,33 / 0,51 / 0,69; salud 1.088 · 0,37 / 0,51 / 0,62; dividendo 1.294 · 0,65 / 0,76 /
  0,86. En cartera, ejes con dato: valor 30, futuro 38, pasado 39, salud 27, dividendo 39.
- **PBR y BP pasan de `−1` a `+1`** porque su dividendo es incoherente (§ 0.5: BP lo informa por acción
  ordinaria), así que saltan el método 1 y los valúa el P/E forward. Su `forwardEps` está dentro de rango.
- **Punto de atención — CIG y CRESY pasan a `−1` sobre un solo número de los analistas:** su `forwardEps` es
  0,10 y 0,12 veces el trailing. Decisión abierta 4.
- **118 trazas no tienen fila del año en curso** (eran 123): el mismo punto de atención de abajo, que se corrige
  en la etapa 3.

#### Medición del 2026-11-21 — superada

**Superada el 2026-11-22.** Se midió con el `trailingAnnualDividendRate` en la última fila de la traza, la trampa
por `payoutRatio` y un solo `pe_sector` trailing. Los tres resultaron mal por las unidades de Yahoo (§ 0.5): CIG,
PBR y VALE votaban `+1` por un dividendo en otra moneda, y FMC, VALE, PFE y ACI eran trampa sin serlo. Se deja
para comparar.

| | dividendo | pb_industria | pe_sector | sin método |
|---|---|---|---|---|
| Universo | 1.141 | 16 | 68 | 129 |
| Cartera Y | 22 | 0 | 4 | 13 |
| Ex-cartera N | 20 | 1 | 1 | 1 |

- **Control:** el tag recalculado con los votos de hoy coincide con `market.consenso_tag` en **39 de 39**. El
  diagnóstico reproduce la Señal real, así que los cambios de abajo son del `Val` nuevo y de nada más.
- **Tags que cambian: 5 de 39 en Y, 2 de 23 en N.** **4 de los 7 no vienen de la valuación nueva, vienen de la
  abstención:** LUNR, SNDL, UUUU e INTC votaban `Val 0` por no pagar y ahora no votan, y eso solo mueve el tag
  (LUNR CONSENSO → UNÁNIME, SNDL y UUUU NEUTRO → ALERTA, INTC NEUTRO → TENDENCIA). Es lo que pide § 2 —un
  no pagador no diluye la Señal—, pero el efecto se ve más que el del voto mismo. Los otros tres: CTRM y XIFR
  pasan a `+1` por `pe_sector`; O pierde su `+1` por la banda (desvío −0,08).
- **Trampa de yield:** en cartera ENB, FMC, TU y VALE; FMC, TU y VALE votarían `+1` y quedan en 0. En
  ex-cartera ACI y PFE.
- **Categoría (anticipa la etapa 3):** en cartera, 3 pasan de `I` a `S` y 1 de `S` a `I`; `N` no cambia. **En el
  universo el criterio "que `N` no cambie" no se cumple: 31 filas con `N` vigente pagan dividendo y 15 con `I`/`S`
  vigente tienen `trailingAnnualDividendRate = 0`.** Se explica antes de la etapa 3, no se asume.
- **Punto de atención — el eje Valor satura.** `clip(0,5 + desvío)` llega a 1,00 con desvío ≥ 0,5: **10 de los
  26** de cartera con método están en el techo (VALE con desvío 3,27 se ve igual que NOMD con 0,50). Se revisa en
  la etapa 5, con el radar dibujado.
- **Punto de atención — 123 trazas no tienen fila del año en curso.** En ellas `valoracion` toma la última fila
  como año en curso y deja el último año completo fuera de la media. Se corrige solo cuando la etapa 3 reescriba
  las trazas con `serie_rendimiento_anual`, que agrega esa fila aunque el año no haya pagado.

Detalles de diseño que fijó la implementación:

- **El empate de la categoría va a `S`** (`yfwd > media → I`, si no `S`).
- **El primer año parcial se decide por cantidad de pagos**, no por monto: se descarta si tiene menos pagos que la
  mediana de los años completos que le siguen, y solo con más de 3 años completos. Las trazas que ya están en BD
  no traen la cantidad de pagos, así que el diagnóstico las recorta con una regla aproximada (primer año con
  menos del 60% de la mediana de dividendos).

### 9.2 Lo que midió la etapa 3 (2026-11-23, cuenta Stock)

Script de solo lectura sobre los 62 símbolos con `encartera` Y o N, sin `X` ni `C`. Compara la categoría vigente
en BD, el algoritmo viejo y `valoracion_historial`.

| Vigente → nueva | Filas |
|---|---|
| `I` → `I` | 11 |
| `S` → `S` | 21 |
| `I` → `S` | 6 |
| `S` → `I` | 3 |
| Conserva la vigente (`categoria` `None`) | 4 (3 `I`, 1 `N`) |
| `trailingAnnualDividendRate = 0` → `N` | 17 |

- **De `I` a `S`:** BABA, CCI, CIG, O, SWK y VALE. **De `S` a `I`:** B, GOLD y RELX. Seis están en cartera (BABA,
  CCI, CIG, RELX, SWK y VALE), así que cambia su `Val`.
- **CIG** rinde 7,6% contra una media de 17%. El 70% de antes era el trailing en BRL.
- **Conservan la vigente:** ABEV y TIMB por dividendo incoherente; NOMD y ABX por traza corta.
- **`N` no cambia** en cartera, y ningún símbolo con trailing 0 lleva `I` o `S`.
- **ENB** queda `S`, igual que en BD, pero el algoritmo viejo hoy le daría `I` por el trailing en CAD.
- **El gráfico:** O dibuja la banda (media 6,06%, año en curso 5,6%); NOMD se dibuja sin banda y sin error.

**El universo no se midió acá:** son ~1.354 descargas. Queda el comando para correrlo aparte.

**Punto de atención — hasta la etapa 4 el gráfico y el voto todavía pueden no coincidir.** El gráfico dibuja la
banda de ±10% del voto nuevo, pero `voto_valuacion` sigue traduciendo la letra, y la letra es el signo sin banda.
Un símbolo dentro de la banda se ve neutral en el gráfico y vota ±1. Caso testigo: O (desvío −0,08) se ve neutral
y vota −1 por su `S`. Lo cierra la etapa 4.

**Cerrado el 2026-11-27 (§ 9.6):** el voto sale de la misma `valoracion()` que dibuja el gráfico. O tiene hoy un
desvío de −0,11, fuera de la banda: el gráfico la muestra cara y vota −1.

**Las trazas guardadas se reescriben solas:** la cartera en cada ciclo del panel, la ex-cartera por la rotación
de `categoria_update` (~27 días). Los puntos de atención de § 9.1 sobre las trazas sin fila del año en curso se
cierran a medida que cada símbolo pasa por su camino.

### 9.3 Lo que midió la etapa 2 (primera foto, 2026-11-23, cuenta Stock)

`sync_valoracion_semanal` devolvió `{'enviadas': 1354, 'errors': 0, 'total': 1354, 'error_bd': False}`: 39 filas en
cartera (Y), 23 ex-cartera (N) y el resto universo.

**La Señal guardada coincide con `market` en las 62 filas** (Y 39 de 39, N 23 de 23), y ninguna fila del universo
trae Señal.

**Ejes `NULL` por sector:**

| Sector | Filas | Valor | Futuro | Pasado | Salud | Dividendo |
|---|---|---|---|---|---|---|
| Financial Services | 471 | 2 | 34 | 0 | 96 | 0 |
| Real Estate | 160 | 14 | 18 | 0 | 27 | 0 |
| Industrials | 130 | 8 | 1 | 0 | 7 | 0 |
| Consumer Cyclical | 121 | 5 | 0 | 0 | 4 | 0 |
| sin sector | 72 | 72 | 72 | 72 | 72 | 2 |
| Basic Materials | 70 | 1 | 0 | 0 | 4 | 0 |
| Energy | 69 | 2 | 1 | 0 | 21 | 0 |
| Technology | 67 | 1 | 0 | 0 | 2 | 0 |
| Consumer Defensive | 58 | 1 | 0 | 0 | 12 | 0 |
| Utilities | 57 | 1 | 0 | 0 | 5 | 0 |
| Healthcare | 47 | 2 | 1 | 0 | 3 | 0 |
| Communication Services | 32 | 1 | 1 | 0 | 12 | 0 |

**Método y voto, contra la simulación previa a la pasada** (mismo código, trazas viejas):

| | Antes de la pasada | Primera foto |
|---|---|---|
| Método `dividendo` | 1.085 | 1.135 |
| `pe_forward` | 92 | 62 |
| `pe_trailing` | — | 31 |
| `pb_industria` | 27 | 16 |
| Se abstiene | 117 | 110 |
| Votos +1 / 0 / −1 | 495 / 293 / 449 | 401 / 278 / 565 |
| `eje_dividendo` `NULL` | 64 | 2 |

Con el método `dividendo` votan 341 +1, 263 en 0 y 531 −1.

**Las 72 filas sin sector son todas del universo y explican 72 de las 110 abstenciones.** Ninguna está en cartera ni
en ex-cartera. 40 no tienen precio ni país en `market`, porque Yahoo no les da perfil: acciones preferidas (ADAMG,
BPOPM, FITBO, RWTN…), fondos cerrados (GJO, NQP, NXJ…), un warrant (SQFTW) y deslistados por adquisición (AL, SEE,
TGNA, CSGS, CVGW, BBU, FDP, EXPI…). Las otras 32 tienen precio pero no sector. La foto las guarda sin inventar
nada, pero un deslistado con precio congelado es ruido para la validación de 13 y 26 semanas: BACKLOG 109.

**Cerrado en código el 2026-11-23 con `Agente_CleanupMarket`** (7 días, ventana 0–6). El agente aplica a `market`
la regla del universo: acciones comunes con dividendo maduro, más lo que está en cartera aunque no pague. La
regla está en `CLAUDE.md` § "Universo de `market`". Las 72 filas sin sector salen por deslistadas o por no tener
sector. El conteo exacto se sabrá con la primera corrida.

**Primera corrida efectiva: 2026-12-01 a las 07:29**, forzada. Las del 2026-11-23 y del 2026-12-01 a las 00:04 no
evaluaron nada, porque Yahoo rechazaba el crumb. Evaluó 1.360 símbolos y borró 296: 57 deslistados y 239 fuera del
universo (162 fondos cerrados, 43 no maduros, 32 sin sector, 2 OTC). `market` quedó con 1.064 filas. La lista de los
57 está en el Historial del BACKLOG (v6.9, #109).

**Punto de atención para la supervivencia de § 8.** Desde ahora un símbolo sale de `market` por dos caminos que
la validación no puede tratar igual:

- **Deslistado.** Cuenta como pérdida, como dice § 8.
- **Fuera del universo** (no maduro, fondo cerrado, OTC, sin sector, ETF). La acción sigue cotizando, así que no
  es una pérdida: se mide con el precio de Yahoo o se saca de la muestra.

El motivo de la segunda salida queda en `tmp/market_excluidos.json`, y un deslistado no figura ahí. Ese archivo
vive en `tmp/`, no en la BD: si la validación lo necesita, conviene copiar el motivo a `valoracion_historia`
antes de la lectura de las 13 semanas.

**Resuelto el 2026-12-12 (BACKLOG 119):** las dos salidas quedan en la tabla `market_salidas`, con la cuenta, el
símbolo, el día, el motivo (`deslistado` o el de la regla del universo) y el último precio antes del borrado. La
validación lee el motivo de ahí; ya no hace falta copiarlo a `valoracion_historia`. Las salidas anteriores a esa
fecha no están: las de la corrida del 2026-12-01 siguen en el Historial del BACKLOG (v6.9, #109).

**Cómo se limpiaron las fotos el 2026-12-01.** Se borraron de las fotos del 2026-11-23 y del 2026-11-30 las 592
filas cuyo símbolo ya no está en `market`, salvo BKH y BIPC en la del 11-23: cotizaban el día de la foto y se
deslistaron después, así que son la pérdida que § 8 manda contar. La regla para las fotos que vengan: **la fila de
un símbolo que cotizaba el día de la foto se conserva aunque después se deslista**; la de un símbolo que ya no
cotizaba ese día es precio congelado y se borra. Quedan 1.060 y 1.058 filas. Para contar la pérdida, la validación
necesita saber cuál salió por deslistado, y hoy eso no queda registrado en ningún lado (BACKLOG 119).
**Corregido el 2026-12-12:** desde ese día queda en `market_salidas`.

**Punto de atención para la etapa 4: el voto se corrió hacia −1** (449 → 565). Hay dos causas posibles, sin
medir por separado. Una: la traza nueva toma el año en curso como el dividendo de 12 meses sobre el último cierre
y lo compara solo con años completos. Otra: los precios subieron. No es un defecto, pero es lo que la etapa 4 va a
meter en la Señal: los tags que cambien hay que leerlos contra esta foto, no contra la simulación de la etapa 1.

#### Defecto que destapó la foto: Yahoo devuelve el trailing en 0 para empresas que pagan

**Revierte lo anotado en § 9.2** (la fila "`trailingAnnualDividendRate = 0` → `N`") y la regla de `CLAUDE.md`
*"`trailing_annual == 0` sí escribe `'N'`: es un hallazgo"*. **El 0 de Yahoo no es un hallazgo.**

Verificado contra Yahoo el 2026-11-23:

- BDX devuelve `trailingAnnualDividendRate` **0.0**, con `dividendRate` 4,24 y rendimiento 1,99%. ERIC devuelve
  0.0, con `dividendRate` 0,32.
- El 0 viene escrito, no falta la clave.
- ASH contestaba 1,67 en la verificación, después de que la pasada de esa mañana le escribiera 0, así que el 0
  es intermitente.

Dónde pega:

- **El eje Dividendo.** `_eje_dividendo` da 0 ("no paga") cuando el trailing es 0. En la foto hay **194 filas en
  0**:
  - 70 son de las que no tienen sector, y ahí el 0 es falta de dato.
  - De las otras 124, 56 tienen `dividendRate > 0` y 78 una traza con el año en curso positivo.

  La semántica de la columna (0 = no paga, `NULL` = sin dato) sigue siendo la correcta. Lo que falla es el dato
  con que se decide.
- **El método.** `valoracion()` exige trailing > 0 para votar por dividendo. BDX cae a P/E aunque paga, y eso
  explica parte de los 62 `pe_forward`.
- **La categoría.** `sync_dividend_status_screener` escribe `'N'` con trailing 0. Hoy hay **56 ex-cartera que
  pagan clasificadas `'N'`**: 55 del universo y 1 con `encartera` N. Ninguna está en cartera.

**Arreglo propuesto, que no entra en esta etapa:** decidir si paga con el dividendo de 12 meses del historial, que
`valoracion_historial` ya calcula en la moneda de cotización, y usar `dividendRate` como contraste. El trailing
deja de decidir, igual que ya dejó de entrar a los cocientes por la regla de moneda. Hay que cambiarlo en:

- `valoracion()` y `_eje_dividendo` (`valoracion_radar.py`);
- `sync_dividend_status_screener`;
- `rendimiento_dividends`;
- los usos de `DashMain.py`.

Recomendado como paso siguiente, antes de la 2b y la 4, porque las dos leen la categoría.

**La 2b se hizo antes, y lo que hereda es un solo símbolo:** CRESY (ver § 9.4). La etapa 4 sigue necesitando el
arreglo primero.

**Cerrado el 2026-11-23 (`fff34bb`), antes de la etapa 4.** `_paga_dividendo(traza, dividendRate)`
(`valoracion_radar.py`) es el único criterio de "paga". Lo usan `valoracion()`, para la categoría, y
`_eje_dividendo`:

| Historial | `dividendRate` | Resultado |
|---|---|---|
| Sigue pagando: 12 meses, este año o el anterior | cualquiera | paga |
| Sin pagos recientes | vacío o 0 | `N` y eje 0 |
| Sin pagos recientes | > 0 | no decide: se conserva la categoría vigente y el eje queda `NULL` |
| Sin traza | — | no decide |

El trailing ya no decide en ningún camino. `sync_dividend_status_screener` y `rendimiento_dividends` perdieron la
rama del trailing en 0. El método ya no lo exigía desde la etapa 3: vota por dividendo con el dividendo de 12 meses
del historial. Para que el criterio funcionara cambiaron tres cosas más:

- `serie_rendimiento_anual` rellena con 0 los años sin pago del final de la traza.
- La traza vacía se guarda cuando decide `N`, así la foto semanal lee el eje 0 sin descargar.
- El lazo de cartera de `DashMain` exige `quoteType` en vez de `dividendYield`.

El detalle está en `CLAUDE.md` § "Columnas con semántica propia", fila `categoriaActivo`.

- **El efecto aparece en la corrida siguiente de cada camino:** la cartera en el ciclo del panel, la ex-cartera y el
  universo con la rotación de `categoria_update` (unos 27 días). Hasta entonces, 63 filas del universo sin traza y
  con trailing 0 pasan del eje 0 a `NULL`.
- **Medido en seco el mismo día**, después del commit, por pedido del usuario. Se corrió
  `sync_dividend_status_screener` con la escritura interceptada sobre las `N`, la cartera y las filas con eje 0 de la
  foto:
  - **60 `N` pasan a `I` o `S`** porque pagan. Entre ellas CRESY (`I`), BDX, ERIC y ASH.
  - **61 se deciden `N`** porque no pagan.
  - En cartera no cambia ninguna `I`/`S`, y las 15 `N` de cartera quedan decididas `N`.
  - Eje Dividendo de las 194 filas en 0 de la foto: 126 pasan a tener nota, 60 siguen en 0 y 8 pasan a `NULL`.
  - **78 no deciden y conservan la `N`.** Unos 40 son deslistados o no tienen perfil en Yahoo, y otros son
    preferentes sin sector (ADAM\*, RWT\*, SOHO\*, MITN, MITP): los saca `CleanupMarket`. También hay pagadores que
    suspendieron o espaciaron el pago, como JACK, BLMN, CNMD y SKM: pagaron en 2025 y nada en los últimos 12 meses,
    así que "siguen pagando" pero no tienen rendimiento que comparar. Conservar la `N` es lo correcto para ellos.
  - **BKH y WBS pagan y quedan en `N` por el dato de Yahoo:** la traza de BKH trae solo 2026 y la descarga de WBS
    termina el 2026-08-19. BACKLOG 111, cerrado el 2026-11-29: el corte es de Yahoo, que ya no los cotiza, y se
    verifica en el control de `CleanupMarket` (BACKLOG 109). **Verificado el 2026-12-01:** los dos salieron como
    deslistados.
  - **Límite de la fuente, no del código:** el historial de yfinance de HMC, MUFG, TAK, KT y CEPU no trae los pagos
    de 2026. `dividendo_maduro` lo cubre mirando el año anterior, pero el rendimiento del año en curso de esos
    símbolos sale 0 en `valoracion_historial`.
  - Las 12 con `dividendRate` vacío que pasan a `I`/`S` son preferentes, fondos y productos estructurados que
    `CleanupMarket` saca del universo.
- **Montos de `DashMain.py`, cerrado el 2026-11-29.** El panel de dividendos (`detalle_dividendos`,
  `detalle_sector` y `detalle_activo`) usaba el trailing como filtro: con trailing 0 la posición no sumaba
  dividendos. Hoy decide `paga_dividendo(traza, tasa)` (`valoracion_radar.py`), que es `_paga_dividendo` sobre
  `market.trazaDividends`; sin dato, o si el historial y `dividendRate` se contradicen, decide `dividendRate > 0`.
  - **Preventivo:** de las 39 posiciones de cartera ninguna tenía trailing 0 con `dividendRate > 0`, y con la
    regla nueva siguen pagando las mismas 24.
  - **Límite:** una suspensión del pago se ve tarde. `_sigue_pagando` mira también el año anterior, y la traza de
    `market` puede estar vieja (`sync_dividend_status_screener` no la reescribe si Yahoo no trae dividendos). El
    monto sigue siendo `dividendRate`.

### 9.4 Lo que midió la etapa 2b (2026-11-23, cuenta Stock)

Corrida en seco, sin escribir: la Señal se recalculó con `votos_consenso` y el contexto de la cartera.

- **`refresh_consenso_tags` recorre 62 filas:** 39 en cartera y 23 ex-cartera.
- **Señal de las 23 ex-cartera:** 15 `NEUTRO`, 7 `TENDENCIA` y 1 `CONSENSO` (GOLD, suma 4).
- **`select_candidatos_ia` con el gate por defecto (4) devuelve 0 filas.** Con 3 y con 2, también 0. Con 1
  devuelve PFE, HASI y BTI: todas `encartera = 'N'` y sin marca. Ninguna fila del universo.
- **Marcas puestas: 0.**

**Antes de la 2b, 6 de las 23 ex-cartera tenían Señal en BD, y era vieja.** ABX, CVS y HASI tenían `NEUTRO`
sin glifo; PFE, BP y BTI tenían `→ NEUTRO`. Son los residuos de `spec-consenso.md` § "41 tags persistidos": nadie
los reescribía porque el refresco solo recorría la cartera. Desde la 2b se reescriben en cada pasada.

**GOLD no es una ex-cartera: es un ticker reciclado.** La fila `GOLD` de `market` es *Gold.com, Inc.* (cusip
38149E101) y no tiene ninguna fila en `booktrading`. La Barrick que tuvo la cuenta figura como `B`, con 32
operaciones entre 2020-07-23 y 2025-12-19. De las 23 ex-cartera, GOLD es la única sin historia en el libro. Con
la 2b toma `▲ CONSENSO` con suma 4 y entraría como candidato con el gate por defecto. Arreglo de dato (lo corre
el usuario antes de reiniciar la app):

```sql
UPDATE market SET encartera = NULL WHERE account = (SELECT idcuenta FROM sesion WHERE vehiculo = 'Stock') AND symbol = 'GOLD';
```

El arreglo es estable: `baja()` solo baja `encartera` cuando una fila de `inversion` pasa de activa a inactiva,
y GOLD no tiene fila activa. La causa de fondo es que un cambio de ticker no limpia la fila vieja de `market`:
BACKLOG 113, **cerrado el 2026-11-29**. `dividends_en_market_stock` baja a NULL, en cada ciclo de Stock, toda
ex-cartera sin operaciones en `booktrading` (`baja_excartera_sin_operaciones`) y deja una alerta por símbolo. Ese
día no había ningún caso: las 22 ex-cartera tienen operaciones.

**CRESY vota con una categoría equivocada.** Es la ex-cartera que nombra § 9.3: Yahoo le devuelve el trailing en
0 con `dividendRate` 0,75, así que tiene categoría `N`. Su Señal en seco es `TENDENCIA` 2. Se corrige con el
arreglo del trailing, no en la 2b. **El arreglo se comiteó el 2026-11-23** (`fff34bb`, § 9.3). Desde ahí el
trailing ya no la lleva a `N`. Si su historial trae pagos recientes, recibe `I` o `S` en la próxima pasada de la
rotación. Si no los trae, conserva la `N` vigente, porque su `dividendRate` es mayor que 0. Lo confirma la medición
en seco.

### 9.5 Lo que midieron las Decisiones 4 y 7 (2026-11-25, cuenta Stock)

Las dos se midieron sobre las 1.354 filas de la foto, con `valoracion()` y `ejes_radar()` antes y después del
cambio, sin escribir en la BD.

**Decisión 7 — convertir el FCF y la deuda.** `tipos_de_cambio` (`Class_Screener.py`) baja en una sola llamada el
último cierre de `{moneda}USD=X` para los pares que pide `monedas_de_balance`. **Bajaron las 15 tasas** que necesita
el universo.

- **12 posiciones de cartera reciben eje Salud**, que antes quedaba NULL: ABEV, BABA, CIG, ENB, NOMD, PBR, RELX,
  SNDL, TIMB, TU, UL y VALE.
- **Cambia un voto de cartera: TU, de 0 a +1.** Antes era trampa porque la única prueba era la ganancia esperada
  (dividendo 0,53 contra `forwardEps` 0,51, cobertura 1,04). Ahora entra el flujo de caja: 2.027 M CAD × 0,7003 =
  1.419 M USD, un FCF yield de 8,3% contra un dividendo de 4,9%. Cobertura 0,59.
- Fuera de cartera, **TAK** (1,17 → 0,46) y **TLK** (1,09 → 0,68) dejan de ser trampa. **LND** pasa a serlo: no
  tiene `forwardEps` y su FCF es negativo.
- **El eje Salud se mueve unas centésimas en 920 filas en moneda local.** Es un percentil contra los pares, y
  ahora las 70 extranjeras entran en la comparación. Ejemplo: T 0,432 → 0,385, RIO 0,331 → 0,312.
- **CIG sigue siendo trampa:** `forwardEps` 0,03 y FCF negativo (−2.713 M BRL), así que fallan las dos pruebas.

**La tasa se guarda en la foto desde el 2026-11-25,** en `valoracion_historia.fx_balance` (§ 5). Sin ella una foto
vieja no se podría recalcular igual, porque el tipo de cambio se mueve. Las fotos anteriores a esa fecha no la
traen, pero tampoco la usaron: con monedas distintas apagaban el componente.

**Decisión 4 — caer al trailing cuando el forward está fuera de [0,2 ; 5]. Se implementó, se midió y se
revirtió.** Las filas fuera de rango son 42, y en la gran mayoría el número malo es el trailing, no el forward.
El trailing es contable (GAAP) y carga partidas únicas:

- **Deprimido por un cargo:** MRK 0,99 contra un forward de 8,97, APD, GPN, GPC, SJM, TFX, SWKS, SCL, NFBK y
  VALE (0,16 contra 1,81).
- **Inflado por la venta de un activo:** CPT, LTC, ATNI, JOE y PEO.

Con (a), **aparecían 6 trampas falsas**: APD, GGAL, NFBK, SCL, TAC y VALE, que está en cartera. También aparecían
`+1` dudosos en CRESY y FEDU. El único error de unidad seguro es **ENIC**: forward 221,06 con un precio de 3,94, o
sea un P/E de 0,02. No está en cartera. Una variante mínima (ignorar el forward solo si el P/E forward es < 1)
atraparía solo a ENIC sin mover ningún voto. No se aplica.

### 9.6 Lo que midió la etapa 4 (2026-11-27, cuenta Stock)

Se midió con el código real (`contexto_consenso` + `votos_consenso`), sin escribir en la BD, sobre 39 posiciones
de cartera y 22 de ex-cartera.

**Cambian 5 tags de 61:** 4 en cartera y 1 en ex-cartera. Los otros 56 coinciden con el `market.consenso_tag`
guardado.

| Grupo | Símbolo | Tag | `Val` | Método | Desvío |
|---|---|---|---|---|---|
| Y | LUNR | CONSENSO → UNÁNIME | 0 → se abstiene | sin método (`pérdida esperada`) | — |
| Y | TLRY | TENDENCIA → CONSENSO | 0 → +1 | pe_forward | +0,15 |
| Y | CRNT | NEUTRO → TENDENCIA | 0 → +1 | pe_forward | +0,11 |
| Y | CTRM | CONSENSO → UNÁNIME | 0 → +1 | pe_trailing | +0,97 |
| N | CRESY | TENDENCIA → NEUTRO | 0 → −1 | pe_forward | −1,52 |

Los cinco tienen `categoriaActivo = 'N'`, y la `N` votaba 0 sin medir el precio. Hoy los mide un método, o se
abstienen.

**Contra lo que anticipó la etapa 1 (§ 9.1), solo repiten CTRM y CRESY.** Los otros siete ya no cambian por esto:

- **CCI, CIG y O** pasaron de `I` a `S` en la etapa 3, así que la letra ya votaba lo mismo que hoy, o un voto
  que no mueve el tag. CCI vota 0 (desvío −0,02) en lugar de −1, y sigue en NEUTRO.
- **PBR y BP** ya no tienen el dividendo incoherente: los valúa el método del dividendo y votan −1, igual que su
  `S`.
- **SNDL** pasa de 0 a −1 y **FIRY** de 0 a abstenerse, pero los otros votos cambiaron desde el 11-22 y el tag
  queda igual.

**RIO también figura distinto del guardado, pero no por la etapa 4:** con el `Val` viejo daría el mismo
CONSENSO. Se movió otro voto después de la última pasada de `Agente_ConsensoCache`.

**RELX cambia de voto pero no de tag:** pasa de −1 a 0 (método del dividendo, desvío −0,004) y sigue en
TENDENCIA.

**Punto de atención: LUNR sube a UNÁNIME porque `Val` se abstiene.** No paga dividendo y los analistas esperan
pérdida, así que ningún método aplica. Antes la `N` le ponía un 0, que impedía la unanimidad. Es lo que fija el
§ 2: sin método, el voto no existe. Un 0 inventado sería peor.

**Punto de atención: TU vota 0 hasta la foto del lunes 2026-11-30.** El voto toma el tipo de cambio de la última
foto, y la del 11-23 se tomó antes de que existiera `fx_balance`. Sin tasa, el FCF en CAD no entra, la única
prueba de la trampa es la ganancia esperada y TU queda como trampa. Con la tasa de la foto siguiente vota +1
(§ 9.5). Su tag no cambia en ninguno de los dos casos.

### 9.7 Lo que midió la etapa 5a (2026-11-27, cuenta Stock)

Se dibujó Rentabilidad con los dos dibujantes sobre las 39 posiciones de cartera, al tamaño real de `fg1`
(5,78 × 2,0 pulgadas a 110 dpi). El viejo es `graph_returns_periodos` tomado de `HEAD` y dibujando en la figura
entera; el nuevo es `draw_rentabilidad` en el eje del 60%.

- **Mismas barras y mismas etiquetas en los 39.** El cálculo no cambió.
- **El viejo tenía 14 con problemas.** En 11 había barras cortadas o el cero fuera del eje: BBAI, CTRM, FIRY,
  FMC, PLUG, TLRY, UL, UUUU, VALE y XIFR. Los otros tenían etiquetas fuera del borde.
- **El nuevo, 0.** La primera versión tenía 7 con etiquetas fuera del borde; se corrigió con el margen del 12%.

Lo que cambia a la vista en "Análisis {symbol}":

| Antes | Ahora |
|---|---|
| Rentabilidad ocupa toda la figura | Ocupa el 60%; el radar, el 40% |
| Etiquetas con letra 7 | Letra 5, para que entren en el ancho menor |
| Barras cortadas en 11 posiciones | Ninguna |
| Sin historia, el eje vacío | "Sin datos históricos disponibles" |

**`load_radar` y `draw_radar`, probados con la foto del 11-23:** 39 filas de cartera, y con `fotos=12` también
39, porque hay una sola foto. `draw_radar` se probó con un eje sin dato (punteado), sin fila ("sin foto") y con
los cinco ejes vacíos ("sin dato").

### 9.8 Lo que midió la etapa 5b (2026-11-27, cuenta Stock)

Se abrió la ventana real con la foto del 2026-11-23, se guardaron la grilla y los detalles como imagen y se
simuló el mouse sobre la grilla. Todo de solo lectura.

**La grilla: 39 radares, en el orden y con el color de la Señal.**

| Señal | Posiciones |
|---|---|
| CONSENSO | 6 |
| TENDENCIA | 20 |
| NEUTRO | 10 |
| ALERTA | 2 |
| SALIDA | 1 |

- La primera fila es PSEC, NOMD, CTRM, TLRY, LUNR, CHPT, PBR, PFLT, ABEV y VST. La última termina en CFRXQ.
- El color del título coincide con la Señal en los 39.
- El área mayor es la de MPT (0,580). WKHS y CFRXQ dan 0, porque tienen menos de 3 ejes con dato.

**21 posiciones tienen algún eje sin dato**, y se dibujan punteadas:

- Salud (12): NOMD, PBR, ABEV, TIMB, BABA, VALE, RELX, CIG, ENB, UL, TU y SNDL. Son exactamente las 12
  posiciones con el balance en otra moneda. La foto se tomó el 2026-11-23 a las 09:22, antes de la Decisión 7
  (2026-11-25), que convierte el FCF y la deuda con `fx_balance`. Por eso `fx_balance` está NULL en las 1.354
  filas y la Salud de esas 12 quedó apagada. La foto del 2026-11-30 es la primera que puede traerles Salud.
- Valor (8): LUNR, CHPT, FIRY, SMR, WKHS, BBAI, PLUG y XIFR. No tienen método de valoración.
- CFRXQ no tiene Valor ni Futuro.

**13 posiciones tienen el aviso "No comprar más"** (Salud bajo 0,3): CTRM, TLRY, LUNR, CCI, FIRY, SMR, WKHS,
BBAI, NNDM, PLUG, UUUU, XIFR y CFRXQ. El aviso de venta no aparece en ninguna, porque hay una sola foto.

**El tooltip** de PSEC dice Valor 1,00, Futuro 0,40, Pasado 0,45, Salud 0,52, Dividendo 0,99 y área 0,47.
Aparece al pasar el mouse y se esconde al salir de la figura.

**El detalle, sin historia (la única foto real):**

- PSEC y PFLT se comparan contra la mediana de su industria, Asset Management, porque están en
  `Financial Services`. NOMD, contra la de su sector, Consumer Defensive.
- Los tres dicen "Sin historia: hace falta una segunda foto semanal".

**El detalle, con historia.** Como no hay segunda foto, se armaron tres fotos sobre PSEC (23/11, 30/11 y 07/12,
con los ejes bajando y el precio de 4,60 a 4,10). El detalle mostró:

- el radar y, a su derecha, los ejes y el precio de las tres fotos;
- "Qué cambió: Valor 0,90 → 0,50 · Salud 0,60 → 0,25";
- los dos avisos: "No comprar más: Salud 0,25" y "Revisar la venta: Valor, Futuro, Pasado, Salud, Dividendo caen
  dos fotos seguidas".

**Un borde de matplotlib, no del código.** En la prueba, un punto puesto exactamente en el centro de un radar
devolvía el radar vecino. El fondo de un eje polar es un círculo completo, y para un punto justo a la altura del
centro la prueba de "¿está adentro?" es ambigua. El mouse real se mueve en píxeles enteros y el caso es una fila
de 1 píxel, así que no se tocó el código. Con el punto corrido del centro, ningún radar se asignó mal.

**La Señal escrita debajo (2026-11-28).** Se volvieron a guardar la grilla, los detalles y cinco ventanas de
"Análisis {symbol}" (VST, NNDM, CIG, XIFR y WKHS):

- **Grilla:** los 39 radares con su rótulo, por ejemplo "▲ CONSENSO (+4)", "→ NEUTRO (+0)" y "▼ SALIDA (-3)".
  El color coincide con la Señal y el rótulo no pisa el título de la fila de abajo.
- **Detalle:** "▲ CONSENSO (+4)" debajo del radar grande de PSEC, con historia y sin ella.
- **Análisis:** la primera versión ponía el rótulo a una fracción fija del eje y quedaba encima de "Salud" y
  "Pasado". Corrida a puntos, queda debajo de los nombres en los cinco.

**El radar en las ventanas de Diversificación (2026-11-28).** Se guardó la figura del panel de T, PSEC y TLT con
la misma medida que usa la ventana:

- T: "→ NEUTRO (-1)"; PSEC: "▲ CONSENSO (+4)". Los nombres de los ejes, el título y la Señal entran en los
  151 px sin cortarse.
- TLT: "sin foto".
- La primera prueba, con el margen por defecto y el título en una línea, dejaba el radar de unos 60 px. Con
  margen 0,3, el título en dos líneas y 2,2 pulgadas de alto, queda de unos 90 px.
- No se abrió la ventana en la app: se probó la figura sola y el ancho del lienzo en Tk.

### 9.9 Lo que midió la Decisión 5 (2026-11-28, cuenta Stock)

Se quitó `Asset Management` de `INDUSTRIAS_SIN_PAYOUT` (`valoracion_radar.py`) y se comparó la exención contra
la regla sin exención, con la función real. Todo de solo lectura.

**En `market`: 207 filas en `Asset Management`, y 171 son fondos cerrados.** `cleanup_market` tendría que
haberlas borrado y no lo hizo (BACKLOG 109). Sin la exención aparecen 100 trampas, y 96 son de esos fondos. Quedan
36 BDC y gestoras, y 4 de ellas son trampa:

> **Actualizado el 2026-12-01:** la corrida de `CleanupMarket` de ese día sacó los fondos cerrados, y en `Asset
> Management` quedan 46 filas. Las cifras de esta sección son del 2026-11-28 y no se recalcularon.

| Símbolo | Cobertura | Voto `Val` |
|---|---|---|
| TPVG | 1,59 | 0 → 0 |
| GSBD | 1,13 | −1 → −1 |
| **PSEC** (cartera) | 1,09 | **+1 → 0** |
| GBDC | 1,04 | −1 → −1 |

**En cartera y ex-cartera (61 filas) cambia un solo tag:** PSEC pasa de `▲ CONSENSO (+4/6)` a
`↗ TENDENCIA (+3/6)`, porque paga 109% de lo que gana. Los fondos cerrados no entran en esta cuenta: la Señal
solo se calcula para cartera y ex-cartera.

**El eje Dividendo del radar también cambia.** Usa la cobertura para medir si el dividendo se sostiene, y con la
exención no la tenía:

| Símbolo | Cobertura | Trampa | Eje Dividendo | Voto `Val` |
|---|---|---|---|---|
| PSEC (cartera) | 1,09 | sí | 0,99 → 0,66 | +1 → 0 |
| PFLT (cartera) | 0,95 | no | 0,94 → 0,66 | 0 → 0 |
| HASI (ex-cartera) | 0,51 | no | 0,54 → 0,69 | −1 → −1 |

El eje Salud no cambia.

**Cuándo se ve:**

- La Señal, en la próxima pasada de `refresh_consenso_tags`.
- El radar y `val_cobertura`, en la próxima foto semanal.
- La foto del 23-11 queda como está.

---

## 10. Lo que NO se hace

- **No se conecta `AppValuations` (DDM, `valuation_arelle_engine`, `valuation_alerts`).** Exige descargar el
  XBRL de EDGAR por ticker (1.354 descargas), un DDM es muy sensible al crecimiento supuesto, y no cubre bancos
  ni empresas sin dividendo. Queda donde está. Si la validación muestra un hueco que solo el XBRL cubre, se
  reabre con ese motivo.
- **No hay precio justo en dólares ni DCF** (§ 1).
- **El precio objetivo no entra a `Val`** (§ 0.3).
- **`categoriaActivo` no cambia de significado**, ni sus filtros (`'N'` de GainsCapture, `get_etfs_pendientes`,
  las listas negras de `select_screener_ex_cartera` y compañía).
- **Las reglas del radar no generan órdenes**: son avisos, y solo si la validación las respalda.
- **La Señal no se calcula para el universo** (§ 5). Y **la marca de no reingreso nunca la pone el sistema**:
  solo la sugiere (§ 5b).
- **Ni cripto ni FCI.**

---

## 11. Docs y release — checklist por commit

| Cuándo | Qué actualizar |
|---|---|
| Etapas 3 y 4 ✅ | `20-Proyecto/ref-consenso.md` y `spec-consenso.md`: cómo vota `Val` ahora, la banda, la abstención y la trampa de yield |
| Etapa 3 ✅ | CLAUDE.md, tabla "Columnas con semántica propia", fila `categoriaActivo`: la comparación usa solo años completos |
| Etapa 2 ✅ | `AppTest/export_hijo.bat`: agregar `valoracion_historia` a la lista `--no-data` del `mysqldump` (línea 37). CLAUDE.md, sección de agentes, si el agente trae algo nuevo |
| Etapa 2 ✅ | CLAUDE.md, "Columnas con semántica propia": `valoracion_historia.consenso_tag` (copia de `market`, NULL fuera de Y/N) y `eje_dividendo = 0` (no paga, no es hueco) |
| Etapa 2b ✅ | CLAUDE.md, "Columnas con semántica propia": `market.reingreso*`, y matizar `market.consenso_suma`: NULL también en el universo, que no tiene Señal calculada. `ref-consenso.md`: quiénes reciben Señal y qué filtra `select_candidatos_ia` |
| Al cerrar cada etapa | Este plan: **Estado** y la etapa marcada como hecha |

---

## Decisiones abiertas

1. ~~Señal de todo el universo en la foto~~. **Cerrada el 2026-11-21:** solo cartera y ex-cartera (§ 5).
   Queda pendiente el `ALTER` del comentario. **El `ALTER` se aplicó el 2026-11-22.**
1b. ~~Marca de no reingreso~~. **Cerrada el 2026-11-21:** las tres columnas aprobadas, HASI marcada, y
   recomprar a mano borra la marca (§ 5b). **Matizada el 2026-11-22:** la marca de HASI se revirtió; las
   columnas quedan en BD sin ninguna ex-cartera marcada.
2. ~~**Financieras que pagan dividendo:** el método 1 (dividendo) va antes que el 2 (P/B de la industria).
   Recomendado: sí, porque es el menor cambio respecto de la Señal de hoy. El P/B queda para los bancos que no
   pagan o tienen menos de 3 años de traza.~~ **Cerrada el 2026-11-23:** confirmada por el usuario. Ya estaba
   implementada así desde la etapa 1: `valoracion()` prueba el dividendo antes que `pb_industria`.
3. ~~**Orden de las etapas:** la foto (etapa 2) antes de corregir el voto (etapas 3 y 4). Recomendado: sí (§ 9).
   **Matizada el 2026-11-22:** la etapa 3 pasa antes que la 2b por el sesgo de moneda (§ 9).~~ **Cerrada el
   2026-11-25:** el orden ejecutado fue 1 → 3 → 2 → 2b, por los motivos de § 9. Siguen la 4, la 5 y la 6.
4. ~~**`forwardEps` sospechoso.**~~ **Cerrada el 2026-11-25: se deja así, opción (c).** Revierte la recomendación
   (a): se implementó, se midió y se deshizo. El rango atrapa trailings distorsionados por partidas únicas, no
   forwards mal cargados, y (a) creaba 6 trampas falsas, entre ellas VALE (§ 9.5). El texto original queda abajo.
   **`forwardEps` sospechoso.** En 9 de los 96 valuados por `pe_forward`, el forward está fuera de [0,2 ; 5]
   veces el trailing: CIG 0,10, CRESY 0,12, CX 5,59, ENIC 539, FEDU 0,16, GHG 49, SAMG 6,71, TAK 7,57, VALE
   11,31. ENIC es un error de unidades y recibe un `+1` falso; CIG y CRESY votan `−1` y son trampa por ese
   solo número; VALE es plausible (el trailing está deprimido). Opciones: (a) con el cociente fuera de rango,
   caer a `pe_trailing`; (b) abstenerse con un motivo nuevo; (c) dejarlo así y anotarlo. Recomendado: (a), porque
   no pierde el voto y el trailing sale de la contabilidad publicada.
   **Matizada el 2026-11-23 — (a) solo con `trailingEps > 0`.** Con el trailing en pérdida no hay a qué caer:
   TU (forward 0,51, trailing −0,96) pasaría de cobertura 1,04 a infinito y quedaría trampa sin remedio, cuando
   su FCF cubre el dividendo (Decisión 7). Con el trailing negativo se queda el forward. Y (a) vale también para
   la prueba 1 de la trampa: un forward que no sirve para valuar tampoco sirve para medir cobertura. Con eso CIG
   pasa a cobertura 0,48 por el trailing y deja de ser trampa.
5. ~~**El hueco de las BDC y fondos cerrados.**~~ **Cerrada el 2026-11-28: se quita la exención de
   `Asset Management`, por decisión del usuario** (§ 9.9). No esperó a la limpieza: la Señal solo se calcula para
   cartera y ex-cartera, y ahí el resultado es el mismo con fondos cerrados o sin ellos. El texto original queda
   abajo.
   **El hueco de las BDC y fondos cerrados.** La exención de `Asset Management` tapa a PSEC, que sí es trampa
   (§ 0.2). Quitarla expone a ~93 fondos cerrados que no se separan de las BDC sin usar el nombre, y el nombre
   no es criterio. Queda abierta hasta encontrar un campo de Yahoo que las distinga.
   **Matizada el 2026-11-25 — el criterio ya existe, y sale de EDGAR, no de Yahoo.** `cleanup_market` saca de
   `market` a quien presenta N-CSR, que son los fondos cerrados. Las BDC presentan 10-K y se quedan (CLAUDE.md
   § "Universo de `market`"). Cuando se confirme que la limpieza corrió (línea `CleanupMarket:` en `agentes.log`),
   se mide qué queda en `Asset Management` y se decide si la exención sigue haciendo falta.
6. ~~**El yield del método 1 (opcional).** El yield actual del voto sale del dividendo de 12 meses del historial.
   `dividendRate / lastPrice` mira hacia adelante y no tiene el problema de moneda, pero no coincide con la
   serie histórica que se usa de referencia. Se decide con la etapa 3, viendo los dos.~~ **Cerrada el
   2026-11-25: se deja así, por decisión del usuario.** El yield del voto sigue saliendo del dividendo de 12 meses
   del historial, la misma serie que la referencia.
7. ~~**Convertir el FCF y la deuda a la moneda de cotización (2026-11-23).**~~ **Cerrada el 2026-11-25:
   implementada** (`_en_cotizacion` en `valoracion_radar.py`, `tipos_de_cambio` en `Class_Screener.py`). Lo que
   midió está en § 9.5. CIG sigue siendo trampa porque la 4 se descartó. El texto original queda abajo.
   **Convertir el FCF y la deuda a la moneda de cotización (2026-11-23).** Hoy la prueba del FCF y el eje Salud
   se apagan cuando `financialCurrency != currency`: **70 filas del universo en 15 monedas, 12 en cartera**
   (CAD: ENB, SNDL, TU · BRL: ABEV, CIG, PBR, TIMB, VALE · EUR: NOMD, UL · CNY: BABA · GBP: RELX). En esas la
   trampa la decide solo el forward EPS. Convertir el total con `{moneda}USD=X` —el ticker que ya usa
   `Class_customer.py:2888`— cuesta una consulta por moneda y corrida. Recomendado: sí, en la etapa 3.
   - **TU** queda cubierta: FCF 2.027 M CAD ≈ 1.416 M USD contra un dividendo de ~843 M USD, cobertura 0,60.
   - **CIG** no cambia: su FCF es negativo (−2.713 M BRL), así que esa prueba falla con o sin tipo de cambio.
     Con la Decisión 4 (a) la cubre el trailing (0,48). **Punto de atención:** el flujo negativo queda sin
     señal propia — con `cobertura = min(pruebas)` alcanza con que la ganancia cubra.
   - Los campos **por acción** no se convierten así: además de la moneda cargan la relación ADR/acción, que
     Yahoo no informa. Para eso se usa el total contra `marketCap`.
   - Las **84 filas sin `financialCurrency`** siguen tratándose como misma moneda; ninguna está en cartera.
