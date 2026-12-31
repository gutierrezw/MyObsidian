---
tipo: ref
modulo: consenso
version: 1.0
fecha: 2026-07-01
status: activo
---

# Consenso Score

> Detalle técnico del pipeline: [[spec-consenso]] (archivo histórico, no borrar)
> Flujo de sentimiento: [[design-sentimiento]]
> Señal IA que pasa por el gate: [[ref-oportunidades]]

---

## 1. Para qué sirve

Cada activo recibe hasta 8 votos de fuentes independientes. El resultado es un **tag** (UNANIME → SALIDA) que resume si los fundamentos apoyan comprar, mantener o salir.

El tag también actúa de **filtro** antes de enviar alertas a Telegram — evita que el modelo IA se confirme a sí mismo.

---

## 2. De dónde vienen los datos

| Paso | Qué hace | Frecuencia |
|------|----------|------------|
| NASDAQ discovery | Detecta símbolos con dividendo declarado | Semanal |
| Yahoo Finance | Precio, fundamentals, recomendación analistas | Diario |
| EDGAR 13F | Posiciones de ~9K fondos institucionales | Diario |
| ConvergIA Sentimiento | Noticias por símbolo → patrón comportamiento | 1×/día |

Todo converge en la tabla `market` de la BD.

---

## 3. Los 8 votos

Cada voto emite **+1** favorable · **0** neutral · **−1** desfavorable · `—` abstiene (no cuenta en el total).

| # | Nombre | Qué mide | +1 si… | −1 si… | Abstiene si… |
|---|--------|----------|--------|--------|--------------|
| 1 | **Net** | Balance compras vs ventas en 13F | top 33% de cartera | bot 33% | sin datos 13F |
| 2 | **Opt** | Proporción CALL vs PUT en 13F | CALL > 60% del total | CALL < 40% | sin opciones |
| 3 | **Flujo** | Fondos que entraron vs salieron este trimestre | top 33% flujo neto | bot 33% | sin datos 13F |
| 4 | **Ana** | Recomendación de analistas Wall Street | buy / strong_buy | sell / strong_sell | sin analistas |
| 5 | **Mod** ⚠ | Señal del modelo IA propio | señal BUY | señal SELL | sin señal |
| 6 | **Val** | Barata o cara contra su referencia | desvío > +10% (barata) | desvío < −10% (cara) | sin método, ETF / fondo, par cripto |
| 7 | **Cob** | Cuántos fondos cubren el activo | ≥ 20 fondos | < 5 fondos | — |
| 8 | **Sent** | Patrón de noticias últimos 7 días | acumulacion / inflexion+ | distribucion | sin datos |

**`Val` — el voto de `valoracion()` (2026-11-27; desde la SEC el 2026-12-29).** `voto_valuacion(fila)`
(`consenso_score.py`) devuelve `valoracion(fila)["voto"]` (`AppValuations/valoracion_radar.py`). Cada símbolo se
compara contra su propia historia, y se usa el primer método que aplica:

1. `dividendo`: el yield de 12 meses contra su propia media.
2. `pb`: en bancos y aseguradoras, el P/B de hoy contra la mediana de sus últimos 5 anuales de `valoracion_sec`.
3. `ev_ebitda`: EV/EBITDA contra la misma mediana, si el EBITDA del último período es positivo.
4. `ev_ventas`: EV/ventas, si no lo es.

Un desvío positivo es barata. **+1 si pasa de +10%, −1 si pasa de −10%, 0 dentro de la banda.** Con trampa de
yield (el dividendo no se cubre ni con la ganancia esperada ni con el flujo de caja) el voto queda en 0 como
máximo. **Freno:** si contra su historia bajó el margen EBITDA, subió la deuda neta / EBITDA o bajó la conversión
de caja, una común no puede votar +1. En bancos, aseguradoras, Real Estate y midstream el freno se muestra en la
ventana Radar y no baja el voto. **Se abstiene** sin filas de la SEC, con menos de 3 anuales positivos, con EV
negativo y si el símbolo no está en el universo de valoración (ETF, fondo, par cripto). Los estados en otra moneda
se convierten con el tipo de cambio de la última foto semanal; sin tasa se abstiene. `contexto_consenso` arma el
universo, con las filas de la SEC, una vez por pasada. Detalle y medición en `plan-valoracion.md` § 2 y § 9.6 y en
`10-Memoria/idea-valoracion-sec.md` § "Paso 6, eje Valor".

**Reversión: hasta el 2026-12-28 los métodos 2 y 3 comparaban contra los pares** (`pb_industria`, el P/B contra la
mediana de su industria; `pe_forward` o `pe_trailing`, el P/E contra la mediana de su sector), con datos de Yahoo.
El P/E forward es una estimación que la SEC no tiene, y la mediana del sector no veía la deuda.

**Reversión: hasta el 2026-11-26 `Val` traducía la letra `categoriaActivo`** (`I` +1, `S` −1, `N` 0), sin banda.
El gráfico de dividendos dibujaba la banda de ±10% y el voto no la usaba, así que podían contradecirse. Además,
la `N` votaba 0 sin medir el precio. La letra se sigue escribiendo igual y la siguen leyendo GainsCapture y los
filtros por categoría, pero ya no vota:

- `I`/`S` la escribe `valoracion_historial`: el dividendo de 12 meses del historial sobre el último cierre,
  contra la media de los años completos. Si la traza es corta o el dividendo incoherente, se conserva la vigente.
- La `N` (no paga) la decide `_paga_dividendo` con el historial y `dividendRate`, no el trailing de Yahoo.

⚠ **Mod no cuenta en el gate Telegram** — si se incluyera, la señal IA se confirmaría sola empujando el tag hacia TENDENCIA con solo 1 voto extra.

---

## 4. Tags de resultado

```
pct = suma de votos activos / cantidad de votos activos
```

| Tag | Condición | Qué significa |
|-----|-----------|---------------|
| ★ **UNANIME** | todos +1 | Máxima convicción — acumular |
| ▲ **CONSENSO** | pct ≥ 0.60 | Comprar / aumentar posición |
| ↗ **TENDENCIA** | pct ≥ 0.20 | Mantener / pequeños aumentos |
| → **NEUTRO** | pct > −0.20 | Observar sin movimiento |
| ↘ **ALERTA** | pct > −0.60 | Reducir / revisar tesis |
| ▼ **SALIDA** | pct ≤ −0.60 | Salir o no entrar |

Ejemplo: `↗ TENDENCIA +4/6` → 4 votos positivos sobre 6 activos (2 abstuvieron).

---

## 5. Gate Telegram

Antes de enviar una alerta BUY o SELL a Telegram, el sistema verifica el tag del activo usando los **6 votos sin Mod**.

| Señal | Tags que permiten | Tags que bloquean |
|-------|-------------------|-------------------|
| **BUY** | UNANIME · CONSENSO · TENDENCIA | NEUTRO · ALERTA · SALIDA |
| **SELL** | ALERTA · SALIDA | UNANIME · CONSENSO · TENDENCIA · NEUTRO |

La señal que pasa (o no) por este filtro viene del modelo IA → ver [[ref-oportunidades]].

---

## 6. Voto Sent — cómo se calcula

Combina dos tablas: `market_sentiment` (lecturas 3×/día) y `market_sentiment_analysis` (patrón diario generado por Haiku).

| Situación | Fuente | Voto |
|-----------|--------|------|
| Patrón de hoy: `acumulacion` | market_sentiment_analysis | +1 |
| Patrón de hoy: `distribucion` | market_sentiment_analysis | −1 |
| Patrón de hoy: `neutro` | market_sentiment_analysis | 0 |
| Patrón de hoy: `inflexion` y última noticia positiva | ambas | +1 |
| Patrón de hoy: `inflexion` y última noticia negativa | ambas | 0 (abstención) |
| Sin análisis de hoy (agente no corrió) | market_sentiment directo | +1 / 0 / −1 |
| Sin ningún dato | — | abstiene |

Detalle completo del pipeline de sentimiento → [[design-sentimiento]]

---

## 7. Columnas del Screener

| Columna | Qué te dice |
|---------|-------------|
| **Last** | Precio actual |
| **Rotación** | Proxy de liquidez institucional: floatShares / volume |
| **Inst Score** | Score compuesto: 40% ownership + 20% cobertura + 20% dirección + 20% flujo neto |
| **Inst %** | Qué % del float libre tienen los fondos |
| **13F Inst** | Cuántos fondos declaran posición en este activo |
| **13F Buy%** | % de fondos que compraron o abrieron posición este trimestre |
| **13F Sell%** | % de fondos que redujeron o cerraron |
| **CALL / PUT** | Acciones en opciones CALL y PUT declaradas en 13F |
| **ΔCall / ΔPut** | Cambio trimestral — CALL creciente = acumulación silenciosa |
| **+Nuevos** | Fondos que entraron por primera vez este trimestre |
| **−Salidas** | Fondos que salieron completamente (no aparecen en Q actual) |
| **Flujo** | (Nuevos − Salidas) / total fondos, rango [−1, +1] |
| **Inst Señal** | Resumen: ACOMPAÑAR / MANTENER / REVISAR |
| **Analistas** | Recomendación Wall Street + media numérica |
| **IA Signal** | Señal del modelo propio: BUY / SELL / — (solo visual, no vota en gate) |
| **Sent** | Patrón de noticias: +1 / 0 / −1 |
| **Consenso** | Tag final con suma de votos activos |

---

## 7b. Cripto — el Consenso no aplica, y por eso la Señal son dos ventanas

Los 8 votos salen de 13F, analistas y dividendos. Para un par cripto **los 8 se abstienen**: `Net`, `Opt`,
`Flujo` y `Cob` dependen de los `fh_*` del 13F, `Ana` de `analyst_rec`, `Val` no encuentra el par en el
universo de valoración, que excluye `categoriaActivo` `X` y `C` (hasta el 2026-11-26 veía la `C` y devolvía
`None`; el resultado es el mismo), `Mod` lee los CSV del modelo de Stock y `Sent` el sentimiento de Stock. Con
`MIN_VOTOS_SENAL = 3` el resultado es `— S/D`, y en la BD los 19 pares tienen `consenso_suma` y
`consenso_tag` **NULL**. Mezclados en la ventana de Stock serían 19 filas en blanco ordenadas al final por
`_TAG_ORDER.get("— S/D", 99)`, con los contadores del pie sin moverse.

Por eso la ventana de Señal se partió en dos (2026-11-09):

| Ventana | Botón | Fuente | Orden |
|---|---|---|---|
| Señal Stock | `Señal` | `load_cartera_inst(cuenta_stock)` | tag del Consenso |
| Señal Cripto | `Señal Cripto` | `load_cartera_inst(cuentas, categoria="C")` | posición en el rango de 52 semanas |

La ventana de cripto **no inventa un score**. Ordena y colorea por la posición del precio dentro del rango de
52 semanas, que es la dimensión con la que ya se valúa el vehículo —el objetivo de la cartera es el máximo de
52 semanas—, y lo dice en el encabezado: *"el Consenso 13F/analistas no aplica a cripto"*.

~~Cuando existan votos nativos de cripto (Dominancia BTC, Market Cap Trend, Fear & Greed — `spec-convergia.md`
§5.3, BACKLOG 106) la columna Señal entra en esa ventana. Hoy no se dibuja una columna vacía.~~ → **Corregido el
2026-12-06:** la columna Señal entró con el voto de divergencia (§ "La Señal cripto compara cada par contra su
propia historia"), no con esos tres. Los tres quedaron descartados al cerrar el BACKLOG 106: son votos de mercado,
el Fear & Greed medido sobre 8 años no anticipa, y los otros dos no tienen historia suficiente para medirse.

> Las cuatro subsecciones que siguen se movieron el 2026-11-29 desde `AppOO/CLAUDE.md` § "Señal — dos ventanas",
> donde quedan solo las reglas vigentes.

### El Screener lee las dos cuentas (2026-11-09)

**El Screener estaba atado a una sola `account`, y eso explicaba los dos síntomas a la vez.** Se instanciaba
con la cuenta de Stock y las seis ramas de `MarketScreen.select()` filtraban `WHERE account = '%s'`, así que
las 19 filas de cripto —que viven con su propia cuenta— no entraban nunca en `self.market`: ni al arrancar ni
al marcar **En Cartera**.

Se veían igual por un detalle de precedencia: la rama de búsqueda es
`WHERE account = 'x' AND shortname LIKE 'y' OR symbol = 'z'`, y el `OR` sin paréntesis **anula el filtro de
cuenta**, así que buscar el par por símbolo lo traía. Con la caja vacía el filtro cae a la rama de `tipo` y
devolvía 0 pares. Ese defecto de precedencia **sigue ahí y se deja**: hoy ya no hace falta.

Hoy `select()` y `load_cartera_inst()` aceptan **una cuenta o una lista** (`account IN (...)`) y el Screener
recibe `accounts=[stock, crypto]`. **Ensanchar sólo la lectura es seguro porque el Screener no escribe en
`market`**: los 11 usos de `self.account` son lecturas. `self.account` sigue siendo la cuenta de la pantalla
—salud del pipeline, booktrading, sentimiento—, así que esos tres siguen contando sólo Stock. Medido: la lista
pasa de 1.359 a **1.378** filas y **En Cartera de 38 a 57** (38 Stock + 19 pares).

### La ventana Señal Cripto: bandas por rango de 52 semanas (2026-11-09)

`_show_cripto_cartera()` (botón **Señal Cripto**) muestra lo que cripto sí tiene medido, y ordena por
**posición dentro del rango de 52 semanas** — la dimensión con la que ya se valúa el vehículo, porque el
objetivo de la cartera **es** el máximo de 52 semanas. Las bandas son descriptivas, no un voto:
`◢ PISO ≤20% · ↘ BAJO ≤40% · → MEDIO ≤60% · ↗ ALTO ≤80% · ◤ TECHO >80%`.

Medido el 2026-11-09 sobre los 19 pares: **12 en PISO, 5 en BAJO, 2 en S/D** (CHIPUSDT y AIGENSYNUSDT, sin
perfil en Yahoo). Que casi todo caiga en una banda **no es un defecto de calibración** — es el mismo escalón
de la ventana ya anotado en `ref-precio-objetivo.md` § Crypto: el pico del ciclo está saliendo de las 52 semanas,
así que el libro entero cotiza cerca de su mínimo anual. Las bandas siguen discriminando entre sí (POL 17%
contra ZIL 1%).

**Punto de atención — en una stablecoin la banda es ruido.** USDC y FDUSD entran en `BAJO` con un rango anual
de ±0,5% (`Dist Máx` −0,3% y −0,8%): el número es correcto y la banda no significa nada. No se filtran: la
posición existe y debe verse.

`rotacion_tag()` pasó a ser **función de módulo** en `Class_Screener.py` y es el único dueño de los umbrales
de rotación: los consumen el Screener (que lee la fila como tupla con índice) y esta ventana (que la lee como
dict). Antes la lógica vivía dentro del `_rotacion` anidado de `insert_treeview`, inalcanzable desde fuera.

### `crypto_positioning` — la fecha es el día de Binance (UTC), y el taker llega un día atrás (2026-11-15)

**`fecha` estaba corrida un día.** `fetch_positioning` convertía el `timestamp` con la hora local: las
00:00 UTC son las 21:00 de la víspera, así que el día 14 de Binance se guardaba como 13. Era parejo en
las cuatro series —no las desalineaba entre sí— pero no coincidía con las klines del mismo día. Hoy
convierte en UTC; las 648 filas existentes se corrieron un día con un `UPDATE ... ORDER BY fecha DESC`
(el orden evita chocar con `uq_crypto_pos`).

**`taker_ratio` vacío en la fila más nueva no es un fallo.** `ls_cuentas`, `ls_top_pos` y
`open_interest` son una foto y Binance publica la del día en curso; el taker es volumen acumulado y
solo sale con el día cerrado. Se completa solo con el upsert del día siguiente. Quien lo consuma lee
el **último día cerrado**, no la última fila.

### La Señal cripto compara cada par contra su propia historia (2026-11-15)

**La divergencia cruda medía el tamaño del par, no su posicionamiento.** Con el umbral 0,50 sobre
`ls_top_pos − ls_cuentas`, medido sobre 30 días y 15 pares: correlación con `marketCap` **−0,64**,
negativa los 30 días. Las grandes casi nunca votaban positivo (BNB, XRP, SOL 0%) y las chicas casi nunca
negativo; lo movía `ls_cuentas` (+0,60 contra tamaño), no las cuentas grandes (−0,15), y el logaritmo
no lo corregía (−0,63). El voto era casi una constante por par.

Hoy `divergencia_cripto(symbol, serie)` (`consenso_score.py`) devuelve la divergencia del último día
**en desvíos contra la media de los días previos del mismo par**, y `senal_cripto` vota con
`UMBRAL_DIVERGENCIA_CRIPTO = 1,5`. Medido con la función real sobre 272 observaciones: la correlación
con `marketCap` baja a **+0,09** y vota el **29%** (antes 51%). Es el único dueño de la medida: la usan
`sync_positioning_cartera` (que persiste en `market`) y la ventana Señal Cripto.

- **`S/D` con menos de 14 días previos** (`MIN_DIAS_DIVERGENCIA_CRIPTO`): un par nuevo no vota hasta
  tener media propia.
- **La historia se lee de `crypto_positioning`, no de la descarga**, con ventana de 90 días
  (`DIAS_HISTORIA_DIVERGENCIA_CRIPTO`). La tabla suma un día por día, así que la media se afirma sola
  hasta ese tope y después rueda. Si el insert del día falla, la Señal **no se sella**.
- **Las stablecoins no emiten Señal** (`STABLECOINS_CRIPTO`): quedan `S/D` y `consenso_tag` NULL.
  USDCUSDT figuraba como `↗ TENDENCIA`. La fila sigue viéndose en la ventana.

**Puntos de atención.** La muestra es corta: 16 días medibles; alcanza para ver que el sesgo de tamaño
desaparece, **no** para saber si la Señal predice. Y sale cargada a la baja (22% negativos, 7%
positivos): cuando el libro entero se mueve junto, la historia propia lo lee como par por par.
`UNANIME`/`CONSENSO`/`SALIDA` siguen sin emitirse: un solo eje.

### La ventana Señal Stock: contadores y filtro (2026-11-28)

**Los contadores del pie daban todos 0, y la ventana tampoco ordenaba ni coloreaba por Señal.** Las tres cosas
tenían la misma causa. `senal_consenso` devuelve la etiqueta lista para mostrar ("↗ TENDENCIA"), y la ventana la
buscaba con la clave pelada ("TENDENCIA") en tres lugares: el orden (`_TAG_ORDER`), los contadores y el color de
las filas (`tag_configure`). Ninguno encontraba nada, así que los contadores quedaban en 0, todas las filas caían al
final del orden (quedaba el de la consulta) y ninguna tomaba color.

Venía probablemente de `213463b` (2026-06-30, el Consenso a fuente única): antes la ventana asignaba la clave a
mano, y desde ese commit toma la etiqueta de `senal_consenso`. Hoy cada fila guarda `clave_senal(tag)`
(`Class_DataFrame.py`), la misma normalización que ya usaban `color_senal` y `orden_senal` para el Radar.

Medido el 2026-11-28 sobre las 39 posiciones: UNÁNIME 2, CONSENSO 6, TENDENCIA 13, NEUTRO 15, ALERTA 2 y SALIDA 1.

**Los contadores filtran.** Un clic en un contador deja solo las filas de esa Señal, y el encabezado dice
"X de 39 activos". Otro clic en el mismo contador, o en "Todas", vuelve a mostrarlas todas. El contador activo
queda resaltado. Las filas `— S/D` solo se ven con "Todas", porque no tienen contador.

### El botón Radar (2026-11-27)

Junto a "Señal Cripto" está el botón **Radar** (`_show_radar_cartera`, `Class_Screener.py:2619`). Muestra la
cartera de Stock como una grilla de radares de 5 ejes (Valor, Futuro, Pasado, Salud, Dividendo), leídos de la
foto semanal `valoracion_historia`.

- **El relleno tiene el color de la Señal** y la grilla se ordena por Señal, con la misma paleta y el mismo
  orden de esta ventana. Los dos viven en `Class_DataFrame.py` (`color_senal`, `orden_senal`).
- **Debajo de cada radar va escrita la Señal con su suma** ("↗ TENDENCIA (+2)", o "— S/D"), con el mismo
  formato del popup del Screener (`rotulo_senal`, `Class_DataFrame.py`). Desde el 2026-11-28 aparece en la
  grilla, en el detalle y en el radar de "Análisis {symbol}", porque los tres usan `draw_radar`.
- **La Señal no se recalcula:** es la copia de `market.consenso_tag` que guardó la foto. Si la Señal cambió
  después de la foto, el Radar muestra la de la foto hasta la próxima.
- Los avisos del radar ("No comprar más" y "Revisar la venta") **no son votos de la Señal** ni generan órdenes.
- **Desde el 2026-11-28 los contadores del pie filtran, igual que en esta ventana:** un clic deja solo esa Señal,
  y "⚠ con aviso" deja solo los que tienen aviso. Otro clic, o "Todas", muestra todo. La grilla tiene scroll:
  con más posiciones los radares no se achican. Los conteos son los de la foto, así que pueden no coincidir con
  los de esta ventana.
- **Desde el 2026-12-29 el detalle de un símbolo muestra la ficha de Valor** (`_radar_ficha`, debajo del radar):
  P/E, P/B, P/FCF, EV/EBITDA y rendimiento, cada uno con el valor de hoy, la mediana de 5 años y el desvío (+ es
  barata), más con qué método votó Valor y qué freno saltó. A diferencia del radar, se calcula al abrir desde
  `valoracion_sec` y el precio de `market` (`ficha_valor`), no desde la foto. La ficha no vota.
- **Desde el 2026-12-30 la ficha suma Futuro** (`ficha_futuro`): el crecimiento anual por acción de cada medida
  de su grupo (ventas, EBITDA o patrimonio) en los últimos 5 anuales, su percentil de hoy contra el sector y si se
  midió en dólares. El percentil es contra el universo de hoy, así que puede no coincidir con el eje de la foto. El
  universo se lee una vez por ventana, al primer clic (0,9 s).
- **El mismo día suma Pasado** (`ficha_pasado`): de cada medida de su grupo (ROIC y ROE, o ROE y ROA en bancos,
  BDC, REIT hipotecarios y aseguradoras), la rentabilidad del último período, la mediana de 5 anuales y el
  percentil de hoy de esa mediana. En el resto suma el margen EBITDA, que se muestra con "no vota". La ventana pasó
  de 840 a 920 de alto.
- **Desde el 2026-12-31 suma Salud** (`ficha_salud`), debajo de Pasado: de cada medida de su tipo (deuda neta /
  flujo y cobertura de intereses, o patrimonio / activos en las financieras), el valor, de qué período sale (los 12
  meses del 10-Q o el anual) y el percentil de hoy. La deuda muestra el percentil tal cual, y al eje entra
  1 − percentil. Quien quema caja muestra los años de caja, sin percentil. Una línea dice cuándo el flujo es el
  operativo, y el eje bajo 0,30 va en naranja con "no comprar más". La ventana pasó de 920 a 990 de alto.

Detalle y medición: `plan-valoracion.md` § 7 y § 9.8.

### La pantalla Historia de un símbolo (2026-11-28)

Se abre con la opción **Historia** del menú de la columna Symbol, en el Screener, en la ventana Señal y en la de
candidatos de YouTube (`_show_historia`, `Class_Screener.py`). **Solo lee: no cambia ningún cálculo.** Es el paso 1
del plan de la regla del 13F (`10-Memoria/state-13f.md`).

- **13F por trimestre**, de `fund_holdings` (`load_historia_13f` + `historia_13f` en `edgar_13f.py`). El trimestre
  es el de presentación del 13F; dentro de él vale la última fila de cada fondo. Columnas: fondos, acciones y su
  cambio, y cuántos fondos entran, suben, mantienen, bajan o salen.
- **Los fondos sin 13F cargado no cuentan.** Si al fondo le falta el 13F de uno de los dos trimestres, no se sabe si
  entró o salió: va a "Sin 13F ant" o "Sin 13F". La presencia se mide en `fund_holdings` (cualquier símbolo), no en
  `fund_filings`.
- **Buy% y Sell% corr, la misma regla de `market`:** (Entran + Suben) y (Bajan + Salen) sobre la suma de las cinco
  categorías. Hasta el 2026-12-24 la tabla traía también "hoy", la operación guardada ((NEW + BUY) / fondos y
  SELL / fondos). Se quitó junto con la lectura de `operation`: desde el 2026-12-22 `market` usa la corregida y la
  columna ya no comparaba contra nada vigente.
- **El gráfico, a la derecha de las dos primeras tablas,** pone Buy% y Sell% corr (eje izquierdo, 0 a 100%) contra
  la cantidad de fondos en barras (eje derecho), en los últimos 8 trimestres. Sirve para ver de un vistazo si el
  símbolo gana o pierde interés institucional. Una línea punteada marca el trimestre elegido en la tabla.
- **Elegir un trimestre lista los fondos que se movieron**, con las acciones de antes y de ahora. Los que mantienen
  no se listan.
- **Empresa por foto semanal**, de `valoracion_historia` (`load_radar` con `columnas`). Las columnas nuevas del 13F
  y de la empresa se llenan desde la foto del 2026-11-30.
- El encabezado muestra los valores de hoy en `market`. Desde el 2026-12-22 salen de la regla corregida, con el
  período del plazo de presentación (`_ventanas_13f`) en vez del trimestre calendario. Hasta ese día salían de la
  última fila de cada fondo, de cualquier trimestre.

Medido en PSEC:

| Dato | Valor |
|---|---|
| 13F Inst en `market` | 313 |
| Fondos en 2026-T4 | 211 |
| Fondos en 2026-T2 | 105, con 115 "Sin 13F": el hueco de carga de ese trimestre |
| Buy% de 2026-T1 | 65,5% con la regla de hoy (la anterior al 2026-12-22) y 32,8% con la corregida |

### Quién recibe Señal y quién puede ser candidato (2026-11-23)

| Grupo | `encartera` | Señal persistida | Candidato de compra para el agente IA |
|---|---|---|---|
| Cartera | `Y` | Sí, y arma los percentiles del contexto | No: ya está |
| Ex-cartera | `N` | Sí, contra el contexto de la cartera | Sí, si `consenso_suma >= gate_consenso_min` (4) y no tiene la marca `reingreso = 'N'` |
| Universo | NULL | No | No: una empresa nueva entra a cartera solo por criterio humano |

`select_candidatos_ia` filtra `encartera = 'N' AND reingreso IS NULL`. La marca la pone una persona desde el
menú de la columna Symbol del Screener, se ve como `✗` en la columna Cart y recomprar la borra. Diseño y medición en `plan-valoracion.md` § 5b y
§ 9.4.

**Re-entry Scanner (2026-12-07):** con el mismo filtro, `Agente_ReentryScanner` avisa por Telegram la ex-cartera
con Señal `consenso_suma >= 3` (no el 4 del agente IA) que salió con ganancia, cotiza bajo su costo medio de compra
y no es de un sector saturado. Respeta el filtro de Señal de Telegram (`_filtro_senal_ok`).

---

## 8. Archivos clave

| Archivo | Qué hace |
|---------|----------|
| `Class_Screener.py` | Popup Consenso, Screener, `refresh_consenso_tags()` |
| `Class_DashBot.py` | `Agente_ConsensoCache` (refresca cada 5 min), gate Telegram |
| `Class_AgentManager.py` | `Agente_Sentimiento`, `Agente_InterpreteSentimiento` |
| `ConvergIA/Scanner_Sentimiento.py` | Descarga noticias → clasifica con Haiku → `market_sentiment` |
| `ConvergIA/Interprete_Sentimiento.py` | Lee historial → detecta patrón → `market_sentiment_analysis` |
| `ConvergIA/ThemeMapper.py` | `voto_tech_alignment()` — convierte patrón a +1 / 0 / −1 |
| `Mysql_Market.py` → `MarketScreen` | Lectura/escritura de sentimiento, `load_sentiment_features()` |

---

## Historial

| Versión | Fecha | Cambio |
|---------|-------|--------|
| 1.0 | 2026-07-01 | Creado — reemplaza spec-consenso como referencia de lectura |
| 1.1 | 2026-11-28 | Pantalla Historia de un símbolo: el 13F por trimestre y las fotos de la empresa |
