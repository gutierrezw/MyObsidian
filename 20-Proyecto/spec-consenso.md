> ⚠ **Archivo histórico** — Para consulta diaria usar [[ref-consenso]] (más simple y actualizado).
> Este archivo conserva el detalle técnico del pipeline, fórmulas y decisiones de diseño.

# CONSENSO SCORE — ARQUITECTURA, IMPLEMENTACIÓN Y EXPANSIÓN
**AppOO · Versión 2026-W25**

---

## PROPÓSITO

Cartera orientada a **ingresos pasivos (dividendos)**. Se analiza cada activo
cruzando 4 fuentes independientes: flujo institucional 13F, recomendaciones
de Wall Street, señal del modelo IA propio y clasificación fundamental.
El Consenso Score sintetiza estas fuentes en una sola señal por activo,
evitando depender de una sola fuente.

---

## DIAGRAMA GENERAL DEL PIPELINE

```
╔══════════════════════════════════════════════════════════════════════╗
║                        FUENTES DE DATOS                             ║
╠══════════════╦═══════════════════════╦═══════════════════════════════╣
║  NASDAQ API  ║    Yahoo Finance      ║        SEC / EDGAR            ║
║  (dividends) ║  (quotes + fundament) ║  (13F institucional)          ║
╚══════╤═══════╩══════════╤════════════╩═════════════╤═════════════════╝
       │                  │                          │
       ▼                  ▼                          ▼
┌──────────────┐  ┌────────────────┐    ┌────────────────────────────┐
│  Phase 1     │  │  Phase 2 & 3   │    │  Pipeline 13F (4 etapas)   │
│  Discovery   │  │  Enriquecimien.│    │                            │
│  NASDAQ      │  │  Yahoo Quote   │    │  1. sync_edgar_funds       │
│  (paginado   │  │  batch=250     │    │     (~9K fondos, mensual)  │
│   offset)    │  │  + Fundamentals│    │                            │
└──────┬───────┘  └───────┬────────┘    │  2. sync_fund_filings      │
       │                  │             │     (XMLs 13F-HR, semanal  │
       └──────────┬────────┘            │      refresh ≥80 días)     │
                  │                     │                            │
                  ▼                     │  3. sync_13f_holdings      │
         ┌────────────────┐             │     (CUSIP→symbol,         │
         │  tabla market  │◄────────────│      fund_holdings)        │
         │                │             │                            │
         │ symbol         │             │  4. sync_13f_scores        │
         │ lastPrice      │             │     (inst_score blendado)  │
         │ floatShares    │             └────────────────────────────┘
         │ sharesOutstand │
         │ inst_score     │
         │ fh_count       │
         │ inst_owner_pct │
         │ analyst_rec    │
         │ categoriaActivo│
         └───────┬────────┘
                 │
                 ▼
     ┌───────────────────────┐
     │   CONSENSO SCORE      │
     │   (7 votos)           │
     └───────────────────────┘
```

---

## CÓMO SE CONSTRUYE LA TABLA DE MERCADO

**Phase 1 — Descubrimiento NASDAQ**
`_nasdaq_fetch` baja el screener de NASDAQ entero (`download=true`, unas 7.300 filas con sector e industria) y el
total que declara, de una consulta de una fila. Es candidato el símbolo que no está en `market` ni en
`market_excluidos.json` y tiene al menos `_PISO_CAPITALIZACION` (1B) de capitalización según NASDAQ. Se filtran
preferreds/warrants (símbolo con "-" o "^"). A los candidatos se les pide el quote de Yahoo en lotes de 250 y siguen
los que Yahoo da como `EQUITY` con `dividendRate` o `trailingAnnualDividendRate` mayor que 0. De esos, cada corrida
evalúa los `_TOPE_EVALUADOS` (100) de mayor capitalización, y entra solo lo que `_motivo_fuera_de_universo` acepta.
Sin el padrón de la SEC no se evalúa nada esa corrida.

**Cambiado el 2026-12-12 (BACKLOG 112).** Hasta ese día era candidato lo que `_is_dividend_candidate` aceptaba:
sector `Real Estate`, "REIT" en la industria o "Trust" en el nombre. Decidía el tipo de activo por el nombre y dejaba
afuera a todo pagador maduro que no fuera inmobiliario. Por qué 1B y 100:
- Debajo de 1B hay pocos fondos 13F por empresa, y el voto institucional de la Señal queda flojo. Medido el
  2026-12-12, los pagadores nuevos eran 879 con piso de 300M, 715 con 1B y 606 con 2B.
- Cada evaluación baja la historia de Yahoo: los 715 en una sola corrida terminan en 429. A 100 por corrida, el
  primer barrido lleva unos 8 días; los rechazados no se reevalúan por 30 días y el resto espera turno.
- Corrida en seco del 2026-12-12 (sin insertar): 716 pagadores en 21 s, descarga de NASDAQ incluida. Entre los
  primeros aparecen notas de la misma emisora (GOOGM y GOOGN de Alphabet): las saca `preferente` sin bajar
  historia.
- `market` puede crecer hasta un 65%, y la actualización diaria de `sync_market` y la foto semanal tardan en
  proporción. El universo no tiene piso de rendimiento: una empresa grande con dividendo simbólico y maduro entra.

**Corregido el 2026-12-08 (BACKLOG 110).** La tabla paginada (`tableonly=true`), que usaba hasta entonces,
devuelve `sector` e `industry` vacíos en las 7.329 filas. El candidato se decidía solo por "Trust" en el nombre:
230 en vez de 376, y quedaban afuera los REIT sin esa palabra (ADC, CUBE, KIM, WELL, VTR, IRM, AGNC, O, PLD).
`sync_market` corría a diario con `insertados=0 rechazados=0`. Medido ese día: de los 227 candidatos que no están
en `market`, 109 ya están en `market_excluidos.json` y los otros 118 se evalúan en la corrida siguiente.

**Phase 2 — Enriquecimiento Yahoo Finance**
Batch de 250 símbolos. Actualiza precio, volume, marketCap,
sharesOutstanding, floatShares, beta, exDividendDate, dividendYield.
Pasa por la sesión de yfinance (`YfData`), que resuelve cookie y crumb. Un lote que falla se omite; si no contesta
ninguno, la limpieza no sigue.

**Cambiado el 2026-12-01.** Antes pedía el crumb con una sesión `requests` propia (`_yahoo_session`, retry x3 con
backoff ante 429) y abortaba sin crumb. Yahoo le contestaba 429, así que las corridas del 2026-11-23 y del
2026-12-01 a las 00:04 no evaluaron nada (BACKLOG 109). La primera corrida efectiva fue la forzada del 2026-12-01 a
las 07:29: 6 de 6 lotes.

**Phase 3 — Fundamentals**
Detecta campos NULL y completa: country, sector, shortName,
analyst_rec, analyst_mean, analyst_count, PE, PB, márgenes,
deuda, floatShares, sharesOutstanding vía `yf.Ticker().info`.

**Limpieza (cleanup_market)**
Valida símbolos vs Yahoo. Elimina delistados.
Preserva siempre los que tienen `encartera='Y'`.

**Actualizado el 2026-11-23 — la limpieza aplica la regla del universo y tiene agente propio.**
`Agente_CleanupMarket` la corre cada 7 días entre las 0 y las 6. Antes `cleanup_market` no tenía llamador
automático. Hoy `market` guarda acciones comunes con dividendo maduro, más lo que está en cartera aunque no
pague. Sale:

- **Deslistado:** falta en una descarga completa de NASDAQ, Yahoo no lo cotiza hace más de 7 días **y** su
  historia de precios no tiene barras en esa semana. NASDAQ solo da falsos positivos: CFR cotiza y no está en su
  lista. El quote de Yahoo también: omite a MERC, EBMT y SOHOO, que operaron la semana del 2026-12-01. Por eso,
  desde esa fecha, la historia confirma antes de borrar. Si la historia no trae al símbolo de control (uno que el
  quote acaba de dar por vigente), esa corrida no borra ningún deslistado.
  **Corregido el 2026-12-01:** esta línea citaba a BIPC, UTZ y LXFR como ejemplos de que cotizan. Dejaron de
  operar entre el 18 y el 20-11.
- **Sin sector:** las preferentes. El filtro por "-" del símbolo no las atrapa, porque NASDAQ las lista como
  BPOPM o FITBO.
- **Preferente** (desde el 2026-12-12): las que Yahoo sí trae con el sector de la emisora. Ver abajo,
  "Cerrado el 2026-12-12".
- **OTC:** según el padrón `company_tickers_exchange.json` de la SEC.
- **Fondo cerrado:** presenta N-CSR en EDGAR. Las BDC presentan 10-K, así que se quedan.
- **ETF** y **no maduro:** menos de 3 años completos de dividendos, o dejó de pagar.

`sync_market` aplica la misma regla en la Phase 1, así que lo que sale no vuelve a entrar. Regla completa:
`CLAUDE.md` § "Universo de `market`".

> Movido el 2026-11-29 desde `AppOO/CLAUDE.md` § "Universo de `market`", donde quedan las reglas.

**La madurez se decide con una descarga nueva, nunca con `market.trazaDividends`.** La traza de la BD queda vieja
cuando Yahoo no trae dividendos, porque `sync_dividend_status_screener` no la reescribe. Ejemplos: TLK, ITRN, HPP
y UNIT terminan en 2021. Con esa traza se habrían borrado símbolos que pagan. La traza se arma con
`get_yfinance` + `valoracion_historial`, el mismo armado que la categoría.

**"Sigue pagando" mira también el año anterior.** El historial de yfinance de HMC, MUFG, KT y CEPU no trae los
pagos de 2026, así que el dividendo de 12 meses sale 0 aunque la empresa pague. Por eso `dividendo_maduro` acepta
lo pagado el año anterior.

Desde el 2026-11-23 los años sin pago del final de la traza entran con 0. Antes, quien dejó de pagar en 2023
tenía la traza 2019..2023 y 2026: el año anterior figuraba con pago y pasaba por maduro.

**Quien empezó a pagar hace poco queda afuera hasta cumplir 3 años, y se decidió así a propósito.** Caso testigo:
NOMD paga desde febrero de 2024, así que tiene 2 años completos y recién califica el 2027-01-01. Hoy no sale porque
está en cartera. Se descartó bajar el umbral del universo a 2 años: `market` es para dividendo maduro. El rechazo no
es permanente, porque `_EXCLUIDOS_DIAS` lo reevalúa a los 30 días y el símbolo entra solo al completar los 3 años.

**Medido el 2026-11-23 sobre la cuenta Stock**, antes de la primera corrida:

- 1.027 filas sujetas a la regla y 45 fuera de su alcance (cartera, `X`, `C`).
- 72 sin sector en la BD; Yahoo lo confirma en 32.
- 2 OTC: GLBZ y TAIT.
- 147 fondos cerrados después de las otras exclusiones.
- Unos 55 deslistados.
- CEPU, HMC, KT y MUFG se salvan por la regla del año anterior.

El conteo final sale en la línea `CleanupMarket:` de `agentes.log`, y desde el 2026-12-08 también el detalle por
símbolo.

**Primera corrida efectiva, 2026-12-01 a las 07:29:** 1.360 evaluados, 296 borrados.

- 57 deslistados, confirmados con la historia de precios. MERC, que el quote omite, salió como `no_maduro`.
- 239 fuera del universo: 162 `fondo_cerrado`, 43 `no_maduro`, 32 `sin_sector`, 2 `otc`.
- `market` de Stock quedó con 1.064 filas. Ninguno de los borrados tenía posición viva.

Quedan 16 símbolos que la regla no alcanza: 10 preferentes a las que Yahoo da sector y 6 fondos `X` fuera de cartera,
que la Phase 3 saltea. Además, las líneas por símbolo no quedan en ningún log: el logger `Screener` está en ERROR.
Las tres cosas están en el BACKLOG 119.

**Corregido el 2026-12-08 (BACKLOG 119, puntos 2 y 3):**

- **La Phase 3 ya no saltea los fondos `X`.** La exención entró en `e827ecf` sin motivo escrito, y lo que en
  cartera debe quedarse ya lo protege `encartera = 'Y'`. Los 6 que salteaba eran 5 ETF (ETHB, OBTC, PINC, YSAG,
  YSAU) y un fondo cerrado (SWZ), todos en Stock, con `encartera` NULL y sin operaciones en `booktrading`. Salen en
  la próxima corrida. La exención de `C` queda: los pares son de la cuenta Crypto y la limpieza corre sobre Stock.
- **El detalle por símbolo va en el resultado** (`deslistados`, `conservados`, `fuera_detalle`), y el agente lo
  escribe en la línea `CleanupMarket:` de `agentes.log`, que no depende del nivel del logger `Screener`.

Sigue abierto: las 10 preferentes con sector y dónde queda el registro de un deslistado para § 8 del plan de
valoración.

**Cerrado el 2026-12-12 (BACKLOG 119, puntos 1 y 3):**

- **Motivo `preferente`** (`_es_preferente`, `Class_Screener.py`). Marca el símbolo de cinco letras cuya emisora
  (cik de la SEC) tiene otro ticker más corto que es el comienzo del suyo: AGNCL de AGNC. La quinta letra A, B o K
  es otra clase de acción común y no cuenta (CENTA, METCB, LILAK). Una común con otra letra va en
  `_COMUNES_SYMBOLS`: medido sobre todo NASDAQ, la única es GOOGL. FOXA, NWSA y UAA tienen cuatro letras o menos y
  no entran. Se evalúa después de OTC y antes de bajar Yahoo, así que no gasta descarga.
- **Medido el 2026-12-12:** marca 31 filas de `market`, todas preferentes o notas y ninguna en cartera. Son las 10
  que tenía el BACKLOG más 21: ACGLN, ACGLO, ADAML, ADAMM, ADAMN, ADAMZ, AGNCL, AGNCM, AGNCN, AGNCO, AGNCP, AIRTP,
  BWBBP, CCNEP, CDZIP, CNOBP, FGBIP, FRMEP, FULTP, GOODN, LANDO, LANDP, MNSBP, NTRSO, REGCO, REGCP, SLMBP, SQFTP,
  VLYPO, VLYPP y WVVIP. Salen en la próxima corrida. La Phase 0, que borra los símbolos con "-" o "^", usa el
  mismo motivo.
- **Tabla `market_salidas`** (cuenta, símbolo, fecha, motivo, `lastPrice`). La escribe `MarketScreen.delete(...,
  motivo=...)` en la misma transacción que el borrado, desde las tres fases de `cleanup_market` y el deslistado de
  `audit_portfolio`. Si no puede registrar la salida, no borra. DDL en `AppOO/SchemasSQL/market_salidas.sql`.

---

## CATEGORIZACIÓN DE ACTIVOS (categoriaActivo)

```
  categoriaActivo   Descripción
  ──────────────────────────────────────────────────────────
  I  Infravalorado  Atractivo para compra
  S  Sobrevalorado  Evitar o reducir
  N  Neutral        Sin dividendo, en análisis     (ej: PLUG, XIFR)
  X  Excluido       ETFs / fondos
  T  Descubierto    Detectado vía 13F              (pendiente clasificar)
```

`I`/`S` sale de `valoracion_historial` desde el 2026-11-23 (detalle en `ref-consenso.md`, voto `Val`).

**La letra ya no vota desde el 2026-11-27.** Hasta el 2026-11-26 el voto Valuación la traducía: `I` +1, `S` −1,
`N` 0, y `X`/`T` se abstenían. Hoy el voto sale de `valoracion()`, con un método por tipo de empresa y una banda
de ±10% (ver el voto 6 más abajo y `ref-consenso.md`).

---

## PIPELINE 13F — DETALLE

| Etapa | Frecuencia | Descripción |
|-------|-----------|-------------|
| `sync_edgar_funds` | Mensual | Descarga company.idx EDGAR → ~9K fondos en tabla `funds` |
| `sync_fund_filings` | Semanal | Descarga XMLs 13F-HR. Refresh si filing ≥ 80 días y accession cambió. Metadata en `fund_filings` |
| `sync_13f_holdings` | **Diario** | Parsea XMLs (`processed=0`), mapea CUSIP→symbol, calcula NEW/BUY/SELL/HOLD, bulk upsert `fund_holdings` |
| `sync_13f_scores` | **Diario** | Recalcula `inst_score` v2 + guarda fh_buy/sell_ratio, CALL/PUT, ΔCall/ΔPut, +Nuevos, -Salidas |

### Resolución CUSIP → symbol (sync_13f_holdings)

Los XMLs 13F usan CUSIP como identificador. La resolución a ticker se hace en dos pasos:

```
1. get_cusip_map(account)     ← tabla cusip_map en BD (cache — evita re-llamar API)
2. resolve_cusips_openfigi()  ← solo los CUSIPs nuevos no cacheados

   POST https://api.openfigi.com/v3/mapping
   [{"idType": "ID_CUSIP", "idValue": "037833100"}]  →  ticker: AAPL

   Free tier: batch de 10, 25 req/min → sleep 2.5s entre requests
   Implementado en: AppValuations/edgar_13f.py:resolve_cusips_openfigi()
```

### CIK EDGAR — fondos top conocidos

| Fondo | CIK SEC |
|-------|---------|
| Vanguard Group | 0000102909 |
| BlackRock | 0001364742 |
| State Street | 0000093751 |
| Fidelity (FMR) | pendiente resolver |
| Capital Group | pendiente resolver |

> Los ~9K fondos restantes se cargan automáticamente desde `company.idx` EDGAR en `sync_edgar_funds`.

---

## COLUMNAS INSTITUCIONALES — MAPA COMPLETO

### Visibles en Screener

| Header | Campo BD | Fuente | Descripción |
|--------|----------|--------|-------------|
| Last | `lastPrice` | Yahoo | Último precio |
| Rotación | calculado | market | floatShares / volume — proxy de liquidez institucional |
| Inst Score | `inst_score` | EDGAR calc | Score blendado (ver fórmula v2 abajo) |
| Inst % | `inst_ownership_pct` | Yahoo | `heldPercentInstitutions`, lo escribe `sync_institutional`. Puede pasar de 1; la UI lo acota a 100%. Hasta el 2026-11-07 era el ratio propio `fh_total_shares / floatShares`, que se eliminó porque el 13F agregado duplica acciones |
| 13F Inst | `fh_count` | EDGAR | Fondos cuyo último 13F es del período vigente y trae el símbolo (STK). Hasta el 2026-12-22, la última fila de cada fondo sin límite de antigüedad |
| 13F Buy% | `fh_buy_ratio` | EDGAR | (Nuevos + Suben) / base, contra el 13F anterior de cada fondo |
| 13F Sell% | `fh_sell_ratio` | EDGAR | (Bajan + Salen) / base |
| CALL | `fh_call_shares` | EDGAR | Total acciones opciones CALL Q4 (en millones) |
| PUT | `fh_put_shares` | EDGAR | Total acciones opciones PUT Q4 (en millones) |
| ΔCall | `delta_call_shares` | EDGAR calc | CALL Q4 − CALL Q3 → acumulación/distribución silenciosa |
| ΔPut | `delta_put_shares` | EDGAR calc | PUT Q4 − PUT Q3 → cobertura bajista creciente/decreciente |
| +Nuevos | `new_entrants` | EDGAR | Lo tienen en su último 13F y su 13F anterior no |
| -Salidas | `full_exits` | EDGAR calc | Lo tenían en su 13F anterior y su último 13F, del período vigente, no lo trae |
| 13F Value | `fh_total_value` | EDGAR | Valor total posiciones STK (USD; hasta el 2026-11-29 venía multiplicado por 1.000) |
| Top Holder | `inst_top_holder` | Yahoo | Nombre del mayor fondo institucional |

### Usadas "tras bambalinas" — scoring y votos, no visibles como columna

| Campo BD | Dónde se usa | Descripción |
|----------|-------------|-------------|
| `floatShares` | Rotación | Hasta el 2026-11-07 también era la base del ownership propio de `sync_13f_scores` |
| `sharesOutstanding` | — | Hasta el 2026-11-07, respaldo de `floatShares` para el ownership propio |
| `fh_total_shares` | ninguno | Sin uso desde el 2026-11-07; el 2026-12-01 salió de `load_fund_holdings_stats` (`Mysql_13F.py`), que lo seguía sumando |
| `analyst_rec` | Voto #3 Consenso | buy/strong_buy/hold/sell |
| `analyst_mean` | Inst Señal | media recomendación numérica |
| `analyst_count` | Consenso display | número de analistas |
| `categoriaActivo` | GainsCapture y filtros por categoría (votó Valuación hasta el 2026-11-26) | I/S/N/X/T |
| `encartera` | Filtro Screener + Consenso | Y = en cartera |
| `insider_ownership_pct` | pendiente | % insiders (Yahoo) |

---

## FÓRMULA inst_score v2 — IMPLEMENTADA

```
Yahoo heldPercentInstitutions (sync_institutional)  ►  inst_ownership_pct

fund_holdings (13F) — STK positions
  ├── fondos con el símbolo en su último 13F vigente  ►  fh_count
  ├── (nuevos + suben) / base    ──────────────►  fh_buy_ratio
  └── (new_entrants − full_exits) / fh_count  ►  flujo_neto  [-1, +1]
       │
       ├── new_entrants  = lo tienen en el último 13F y no en el anterior
       └── full_exits    = lo tenían en el anterior y el último no lo trae

  inst_score = percentil(inst_ownership_pct en su grupo de sec_form)  × 0.40   ← cuánto del float tienen
             + log(fh_count) / log(mayor fh_count de la corrida)    × 0.20   ← cobertura institucional
             + fh_buy_ratio                                         × 0.20   ← dirección del flujo
             + flujo_neto                                           × 0.20   ← entradas netas
                                                                    ──►  Inst Score  [−0,2..1]
```

> **Fuente de la fórmula:** el código de `sync_13f_scores` (`Class_InstitucionalScore.py`). Este bloque, el docstring
> de `consenso_score.py` y el `COMMENT` de `market.inst_score` la repiten; si cambia, se actualizan los tres
> (BACKLOG #101, cerrado el 2026-12-01).
>
> ~~El score no tiene techo~~ **Cambiado el 2026-12-23 (BACKLOG #99):** el término del log llegaba a 1,75 y el score a
> 2,30, y el ownership de un ADR quedaba siempre abajo porque la mayor parte de sus acciones está fuera de los fondos
> que presentan 13F (BP 14% contra 90% de mediana en 10-K). El ownership entra como percentil dentro del grupo de su
> formulario anual (`market.sec_form`: 10-K, 20-F o 40-F; sin dato va al 10-K) y el conteo se divide por el log del
> mayor de la corrida. Un ownership NULL aporta 0 y no entra en la distribución del grupo.
>
> ~~**Nota floatShares:** usamos `floatShares` propio en lugar de `heldPercentInstitutions`~~ **Revertido el
> 2026-11-07:** el ratio propio `fh_total_shares / floatShares` daba 1,92 en GS contra 0,765 real, porque el 13F
> agregado duplica acciones (co-filers y custodios). El ownership volvió a ser el de Yahoo, que también puede pasar
> de 1.
> **Cobertura 2026-W17:** 1299/1349 símbolos con `inst_ownership_pct` (96%) — batch Yahoo v7/finance/quote (250 símbolos/request).

> **Regla de los movimientos (`load_fund_holdings_stats`, desde el 2026-12-22).** El 13F nunca informa una
> posición en cero: el fondo que presentó sin el símbolo salió. Cuenta solo el fondo cuyo último 13F es de
> el período vigente: el día siguiente al cierre del último trimestre cuyo plazo de 45 días ya venció (`_ventanas_13f`), y lo compara con su 13F anterior si es del trimestre previo. La base es nuevos + suben +
> mantienen + bajan + salen. No entran en la base el fondo sin 13F anterior ni el símbolo sin filas hasta la
> fecha de ese 13F: un cusip aprendido tarde no tiene historia y su ausencia no es una compra (RIO leía 100%).
> La presencia se mide en `fund_holdings`, no en la columna `operation`.
>
> ~~Ventanas de calendario (Q_ant: Aug–Dec, Q_act: Jan+) y la última fila de cada fondo~~ **Reemplazado el
> 2026-12-22:** CIG contaba 250 fondos, 50 de ellos ya salidos o sin 13F desde enero. El mismo día
> `parse_13f_xml` pasó a sumar los renglones de un cusip (BlackRock declaraba 24,8 M de acciones de CIG en 7
> renglones y se guardaban 201), el padrón EDGAR pasó a leer los 4 últimos trimestres y `sync_fund_filings` a
> bajar también los fondos sin ningún filing (533, entre ellos las entidades nuevas de Vanguard). Con todo
> recargado, CIG da 210 fondos, 21 nuevos y 20 salidas; WhaleWisdom da 210, 23 y 19.
>
> **Un cusip aprendido entra con su historia (desde el 2026-12-22):** cuando `sync_13f_holdings` aprende un
> cusip, `registros_historia_13f` relee los XML en disco antes de cargar la corrida, unos 20 minutos. Hasta ese
> día se cargaba a mano y quedaban símbolos sin historia: 117 en una sola corrida.

---

## SEÑAL INSTITUCIONAL COMPUESTA (columna "Inst Señal")

Resume en una palabra la postura de los fondos institucionales:

- **ACOMPAÑAR** — inst_score ≥ 0.40 AND buy_ratio ≥ 0.50 AND fh_count ≥ 20
- **MANTENER** — inst_score ≥ 0.25 OR fh_count ≥ 10
- **REVISAR** — resto

---

## MODELO DE CONSENSO — 7 VOTOS (ACTUAL)

Cada señal emite: `+1` favorable | `0` neutral | `-1` desfavorable | `None` abstiene

```
  # FUENTE           CÁLCULO                        VOTO
  ──────────────────────────────────────────────────────────────────
  1. NET (13F)       fh_buy_ratio − fh_sell_ratio   +1 / 0 / -1
                     ranking cartera                None si sin datos
                     top 33%  → +1
                     mid 33%  →  0
                     bot 33%  → -1

  2. OPTIONS (13F)   call_shares/(call+put shares)  +1 / 0 / -1
                     ≥ 0.60   → +1                  None si sin opciones
                     ≥ 0.40   →  0
                     < 0.40   → -1

  3. FLUJO (13F)     (new_entrants − full_exits) /  +1 / 0 / -1
                     fh_count ranking cartera       None si sin fh_count
                     flujo_neto clipeado [-1, +1]
                     top 33%  → +1
                     mid 33%  →  0
                     bot 33%  → -1

  4. ANALISTAS (YF)  recommendationKey              +1 / 0 / -1
                     buy/strong_buy  → +1           None si sin datos
                     hold            →  0
                     sell/strong_sell→ -1

  5. IA SIGNAL (Mod) CSV buy/sell (mercado abierto)  +1 / 0 / -1
                     buy   → +1
                     sell  → -1
                     none  →  0
                     ──────────────────────────────────────────
                     ⚠ SOLO DISPLAY — NO cuenta en
                        gate Telegram ni en consenso_tag.
                        Aparece para referencia visual.

  6. VALUACIÓN       valoracion() (un método por    +1 / 0 / -1
                     tipo de empresa)
                     desvío > +10%  → +1 (barata)
                     ±10% o trampa  →  0
                     desvío < −10%  → -1 (cara)
                     sin método, ETF o cripto → abstiene
                     (hasta 2026-11-26: I +1 / N 0 / S -1)

  7. COBERTURA       fh_count                       +1 / 0 / -1
                     ≥ 20 → +1 / ≥ 5 → 0 / < 5 → -1   None si sin dato
                     el -1 es para 1 a 4 fondos (cobertura baja
                     medida); sin ningun fondo no hay medicion
  ──────────────────────────────────────────────────────────────────

         suma_votos_activos
  pct =  ──────────────────    (abstenciones no cuentan)
         n_votos_activos

  ┌─────────────┬─────────────┬───────────────────────────────────┐
  │  NIVEL      │  CONDICIÓN  │  INTERPRETACIÓN                   │
  ├─────────────┼─────────────┼───────────────────────────────────┤
  │ ★ UNÁNIME   │ todos = +1  │ Máxima convicción — acumular      │
  │ ▲ CONSENSO  │ pct ≥  0.60 │ Comprar / aumentar posición       │
  │ ↗ TENDENCIA │ pct ≥  0.20 │ Mantener / pequeños aumentos      │
  │ → NEUTRO    │ pct > -0.20 │ Observar, sin movimiento          │
  │ ↘ ALERTA    │ pct > -0.60 │ Reducir / revisar tesis           │
  │ ▼ SALIDA    │ pct ≤ -0.60 │ Salir o no entrar                 │
  └─────────────┴─────────────┴───────────────────────────────────┘

  Columna Consenso:  ↗ TENDENCIA  +4/7
                     (suma=+4 sobre 7 señales activas, 0 abstenciones)

  Piso: con menos de MIN_VOTOS_SENAL = 3 votos activos no se emite
  nivel (— S/D). Con n=1 o n=2 el pct lo decide un voto suelto sobre
  un denominador diminuto y el nivel que salga no representa nada.
```

---

## ABSTENCIÓN — EL CÓDIGO NO ABSTENÍA DONDE ESTA SPEC DICE QUE SÍ (CERRADO 2026-11-07)

La tabla de arriba declara que `Net` abstiene *"si sin datos"* y `Flujo` *"si sin fh_count"*.
`AppValuations/consenso_score.py` hacía `return 0` en los dos, así que **entraban al denominador
como voto neutro** en vez de salir de él; `Cobertura` no tenía rama de abstención (0 fondos caía en
`< 5` y votaba **−1**) y `senal_consenso` no exigía un mínimo de votos activos. El filtro de
`Class_Screener.py` solo saca del denominador los `None`, de modo que el efecto neto era un **sesgo
hacia abajo en todo símbolo sin cobertura 13F**: ADR, small caps, recién listados, REIT cuyo CUSIP
no cruza.

Hoy los tres abstienen cuando no hay `fh_count` y el piso es `MIN_VOTOS_SENAL = 3`. El −1 de
`Cobertura` se conserva con 1 a 4 fondos: ahí la poca cobertura es un hecho medido, no ignorancia.

**El sesgo de Stock ya se había ido por el lado del dato, y eso revierte el criterio de validación
que tenía escrito [[plan-market-crypto]].** El 2026-11-06 se midieron **295 de 1361 símbolos sin
`fh_count`** y cinco casos en cartera — DLR, SMR y PHYS en ALERTA, MPT y LUNR en NEUTRO — con **DLR
como caso testigo**: votaba `Ana +1, Val −1, Cob −1, Net 0, Flujo 0` = −1 sobre n=5 → ALERTA, y la
spec lo dejaba en `+1 −1` = 0 sobre n=2 → NEUTRO. El criterio de validación era exactamente ese
salto. **Ya no aplica:** el barrido de cusips siguió poblando y al 2026-11-07 DLR tiene **1.490
fondos** (no 5) y es `→ NEUTRO` por dato propio; SMR 682 y MPT 626 en TENDENCIA, LUNR 413 en
CONSENSO, PHYS fuera de `market` por el override ETF. De las **38 filas en cartera, 0 están sin
`fh_count`** y ninguna en ALERTA. No era un defecto de fórmula: la fórmula leía una tabla incompleta.

**Por eso el cambio se aplicó igual, y con riesgo cero.** Recalculadas las 38 filas con las
funciones reales del módulo: **0 diferencias** contra el `consenso_tag` y el `consenso_suma`
persistidos. Lo que se cierra no es el sesgo de Stock — ese se fue solo — sino el defecto que muerde
a [[plan-market-crypto]]: una cripto sin ETF al contado no tiene 13F ni opciones ni analistas, así
que el código viejo le daba **ALERTA en 3 de los 4 escenarios de sentimiento** y nunca podía darle
un nivel positivo.

| Sentimiento | antes | ahora |
|---|---|---|
| +1 positivo | → NEUTRO  +0/4 | — S/D  +0/1 |
| 0 neutro | ↘ ALERTA  −1/4 | — S/D  +0/1 |
| −1 negativo | ↘ ALERTA  −2/4 | — S/D  +0/1 |
| ausente | ↘ ALERTA  −1/3 | — S/D  +0/0 |

**Un tag `— S/D` ya no persiste `consenso_suma = 0`, persiste NULL.** Sin eso el piso no servía de
nada aguas abajo: `load_consenso_features` filtra `consenso_suma IS NOT NULL`, así que un 0 entra al
modelo Buy (`Class_IA_modelos.py:552`) como **Señal neutra medida** y el modelo no puede distinguirlo
de un consenso realmente neutro. Con NULL la fila simplemente no aporta la feature. Hoy ninguna fila
de Stock cae en ese caso — las 38 tienen los 6 votos —, es la vía por la que entrará cripto.

**Lo que esto no resuelve:** la cripto queda sin Señal, no con una Señal honesta. Con qué llenar el
hueco — el candidato es el *taker buy ratio* diario de las klines que ya se descargan y se tiran —
es la etapa 2 de [[plan-market-crypto]].

**Punto de atención — 41 tags persistidos contra 38 filas en cartera.** Sobran **3 filas con
`NEUTRO` crudo sin glifo** y **1 `▼ SALIDA` fuera de cartera**, residuos de un camino viejo.
`refresh_consenso_tags` solo escribe `encartera = 'Y'`, así que nada los limpia y `Class_DashBot.py`
tiene que comparar el texto pelado contra un set para que los gates no los lean mal.

**Cambiado el 2026-11-23 (etapa 2b de `plan-valoracion.md`) — `refresh_consenso_tags` recorre la cartera y la
ex-cartera** (`encartera` Y y N, 62 filas). Los percentiles del contexto se siguen midiendo solo contra la
cartera, así que la Señal de las posiciones no se mueve. La ex-cartera necesita Señal propia porque es lo único
que `select_candidatos_ia` propone al agente IA. Con esto se reescriben los residuos que quedaban en ex-cartera
(ABX, CVS y HASI con `NEUTRO` sin glifo). **El universo (`encartera` NULL) sigue sin Señal:** hoy 0 de 1.298 filas
tienen `consenso_tag` o `consenso_suma`.

---

## POPUP INSTITUCIONAL — ALIGNMENT CHECK

Muestra alineación para activos en cartera cruzando tres fuentes:
**Inst Señal** (ACOMPAÑAR/MANTENER/REVISAR) · **Analistas** (Wall Street) · **IA Signal** (modelo propio)

| Color | Significado |
|-------|-------------|
| Verde `#00FF88` | Triple coincidencia positiva |
| Cyan | 2 fuentes alineadas |
| Naranja | Señal mixta / alerta |
| Rojo | Divergencia |

---

## FILTROS DEL SCREENER

- **En Cartera** → muestra solo activos con `encartera='Y'`
- **Consenso** → columna ordenable; filtrar ★/▲ para oportunidades
- **Inst Señal** → filtrar ACOMPAÑAR para máxima convicción institucional
- **categoría** → I=compra, N=seguimiento, X=referencia, T=nuevo

---

## GATE CONSENSO → TELEGRAM (implementado 2026-W17)

El Consenso actúa como **capa de permiso** sobre la señal técnica IA antes de enviar
alertas a Telegram. Evita que el modelo IA se confirme a sí mismo.

### Cómo funciona

```
  Señal IA (técnica)          Consenso (7 votos sin Mod)      Acción Telegram
  ─────────────────────────────────────────────────────────────────────────────
  BUY  (score ≥ umbral)  +  UNANIME / CONSENSO / TENDENCIA  →  ✅ Enviar alerta
  BUY                    +  NEUTRO / ALERTA / SALIDA         →  🔇 Silenciar
  SELL (score ≥ umbral)  +  ALERTA / SALIDA                  →  ✅ Enviar alerta
  SELL                   +  NEUTRO / TENDENCIA / CONSENSO    →  🔇 Silenciar
```

### Voto Mod excluido del gate

El voto `Mod` (señal IA técnica, voto #5) **NO cuenta** en el cálculo del gate.
Si se incluyera, la señal se confirmaría a sí misma: un BUY +1 ya empuja
el Consenso hacia TENDENCIA con solo 1 voto más de apoyo → umbral demasiado fácil.

El gate usa los **7 votos independientes del modelo** (Net, Opt, Flujo, Ana, Val, Cob, Sent)
para verificar si los fundamentos apoyan de forma **independiente** la señal técnica.

### Implementación

| Componente | Archivo | Detalle |
|---|---|---|
| `votos_consenso(row, ctx)` | `Class_Screener.py` | **Único dueño de los votos.** `ctx` = `contexto_consenso(account, cartera)` (percentiles, CSV del modelo, sentimiento); `senal_votos(votos)` → (tag, suma, n) sin Mod |
| `refresh_consenso_tags(account)` | `Class_Screener.py` | Persiste `senal_votos(votos_consenso(...))` en `consenso_tag` + `consenso_suma` de market |
| `Agente_ConsensoCache` | `Class_DashBot.py` | `@wait_rate(300)` — refresca tags cada 5 min |
| Gate BUY | `Agente_message_Manager_Buy` | Bloquea si tag ∉ {UNANIME, CONSENSO, TENDENCIA} |
| Gate SELL | `Agente_message_Manager_sell` | Bloquea si tag ∉ {ALERTA, SALIDA} |
| Filtro del usuario | `_filtro_senal_ok()` | Menú Telegram 🎯 Señal — set vacío = todas; `SD` = símbolo sin señal. Vale también para el TOP10 (`_top_con_senal`) |

**Los dos gates no coincidían nunca — corregido 2026-11-04.** `senal_consenso()` devuelve la etiqueta
**ya formateada** (`"▲ CONSENSO"`) y `refresh_consenso_tags()` la persiste tal cual, pero los sets de
los gates son claves peladas, así que `"▲ CONSENSO" not in _BUY_TAGS` era siempre verdadero: el gate BUY
bloqueaba **todo símbolo con señal** y dejaba pasar solo los 1315 sin ella; el SELL bloqueaba toda venta
con señal y `roi < MaxRoi`, incluidas las `↘ ALERTA` / `▼ SALIDA` que existe para dejar pasar. En BUY no
se veía porque `modo_etiquetado_buy` saltea el gate. Hoy todo consumidor normaliza con `_consenso_clave()`
—quita el prefijo y los acentos— antes de comparar.

**El filtro del usuario no vive en los `Agente_message_Manager_*`** sino en `oportunity_handler_sell`
(casilla `5_gate_menu`) y `oportunity_handler_buy`, justo por eso: `modo_etiquetado_buy` saltea el gate y
la preferencia del usuario tiene que valer igual. El Top10 queda exento por construcción —
`send_top10_telegram()` llama al `_message_sell` directo —, que es lo correcto: se pide a mano.

**Revertido el 2026-12-06: el TOP10 respeta el filtro.** "Se pide a mano" era cierto solo para el botón del
menú: `Agente_ManagerTop10` también lo manda solo cuando cambia el ranking. Con el filtro en UNÁNIME, CONSENSO
y TENDENCIA llegó `TOP Buy: XRPUSDT` con `→ NEUTRO`. Hoy `get_top_sell` y `get_top_buy` pasan el ranking por
`_top_con_senal()`, que filtra antes del corte, así que siguen saliendo 5 por lado. La detección de cambio de
ranking lee las mismas listas. Un par cripto no emite UNÁNIME, CONSENSO ni SALIDA (un solo eje), así que con
ese filtro entra solo con TENDENCIA.

**TV y Telegram mostraban otra Señal que el Screener — corregido 2026-11-17.** Los votos se armaban en
tres copias (Desglose, ventana Señales y `refresh_consenso_tags`) y la que persiste en `market` nunca
recibió `Sent` cuando se activó el voto en las otras dos: FIRY era `+3/5` en TV y `+4/6` en pantalla. Sobre
las 39 filas de cartera, **38 diferían en suma y 11 cambiaban de etiqueta** (FMC, BABA y CHPT bajan de
CONSENSO a TENDENCIA; XIFR de NEUTRO a ALERTA). Hoy las tres llaman a `votos_consenso()` y a
`senal_votos()`; verificado contra la copia de la ventana: **0 diferencias** en los 39 símbolos. Cripto
queda fuera a propósito (`senal_cripto`, ver `CLAUDE.md`).

### Columnas BD

| Columna | Tipo | Descripción |
|---|---|---|
| `market.consenso_tag` | VARCHAR(15) | Etiqueta **formateada**, con prefijo: `★ UNÁNIME` / `▲ CONSENSO` / `↗ TENDENCIA` / `→ NEUTRO` / `↘ ALERTA` / `▼ SALIDA`. 3 filas viejas la traen pelada — comparar el texto crudo contra un set de claves no coincide, hay que normalizar |
| `market.consenso_suma` | TINYINT | Suma de los 7 votos sin Mod (-7 a +7) |

> `tag=None` → gate abierto (símbolo sin tag calculado aún — no bloquea)

---

## HEALTH BAR (barra de estado — esquina inferior derecha)

Monitorea la integridad del pipeline en tiempo real:

| Indicador | Descripción | Verde | Naranja | Rojo |
|-----------|-------------|-------|---------|------|
| 📋 pendientes | Filings descargados no procesados (`processed=0`) | 0 | bajo | alto |
| 🔄 por renovar | Filings con `filing_date ≥ 80 días` | 0 | < 50 | ≥ 50 |
| ⚠ inconsistencias | `fund_holdings` sin symbol en market + market sin CUSIP | 0 | bajo | alto |

---

## EXPANSIÓN — DECISIONES DE ALCANCE

Los votos de Consenso deben ser señales **estructuralmente distintas** al análisis técnico:
flujos institucionales, recomendaciones de analistas, fundamentals.

| Señal | Destino | Razón |
|---|---|---|
| Rango 52 semanas | **Modelos IA (BUY/SELL)** | Indicador técnico de precio — el ML aprende el peso óptimo |
| Volumen relativo | **Modelos IA (BUY/SELL)** | Ídem — mejor como feature de entrenamiento que como regla fija |
| Tech Alignment | ~~**Voto nuevo en Consenso**~~ **Descartado el 2026-11-30** | Señal externa (noticias) que el modelo IA no ve. El lugar lo ocupa `Sent` |

Rango 52w y Volumen quedan **pendientes para la próxima revisión de features** de los modelos IA.
Ver `Doc/modelo_buyv01.md` y `Doc/modelo_sellv01.md` para el estado actual de features.

---

## VOTO FUTURO: TECH ALIGNMENT (Descartado el 2026-11-30)

> **Descartado el 2026-11-30 (BACKLOG #55): perdió vigencia.** El lugar del voto en el Consenso lo ocupa `Sent`,
> el sentimiento de noticias por símbolo (`975bf26`, `6890400`), que conserva el nombre `voto_tech_alignment` como
> alias en `ConvergIA/ThemeMapper.py`. Del diseño por RSS de abajo no se construyó nada; queda como registro.

### Qué mide

Si la empresa está alineada con una tendencia tecnológica emergente que aparece en noticias del día.
Es información que **ningún otro voto captura** y que el modelo IA no tiene como input.

### Cómo funcionaría

```
RSS feeds (TechCrunch, MIT Tech Review)
  → feedparser: extrae titulares
      → Claude Haiku: "¿qué categorías tech son prominentes hoy?"
          → retorna lista JSON: ["ai_semiconductors", "clean_energy", ...]
              → THEME_MAP: categoría → tickers en cartera
                  → voto_tech_alignment(symbol, temas_activos)
```

### Comportamiento del voto

| Caso | Voto |
|---|---|
| Símbolo en tema activo hoy | +1 |
| Sin alineación | 0 (abstención — no penaliza) |

No penaliza porque la mayoría de nuestras acciones son dividendo/utilities. Un banco no debería
bajar su consenso por no ser semiconductores.

### THEME_MAP propuesto

```python
THEME_MAP = {
    "ai_semiconductors": ["NVDA", "AMD", "INTC", "ASML", "QCOM", "MU"],
    "clean_energy":      ["VST", "PLUG", "NEE", "ENPH", "FSLR", "CEG"],
    "biotech":           ["PFE", "ABBV", "BMY", "AMGN", "GILD", "MRNA"],
    "blockchain":        ["CGPT", "MSTR", "COIN"],
    "cloud_saas":        ["MSFT", "AMZN", "GOOGL", "CRM", "NOW", "SNOW"],
    "robotics":          ["ISRG", "ABB", "ROK", "TER"],
}
```

### Infraestructura necesaria

| Qué | Detalle |
|---|---|
| Paquetes | `feedparser` + `anthropic` — ya instalados |
| API key | `ANTHROPIC_API_KEY` como env variable (igual que `APPOO_TMP`) |
| Módulo RSS + Claude | `ConvergIA/Scanner_Tecnologias.py` |
| Módulo THEME_MAP | `ConvergIA/ThemeMapper.py` |
| Agente | `Agente_TechAlignment` en `Class_DashBot.py` — 1 vez/día |
| Persistencia | `tmp/tech_temas.json` — el popup lo lee en tiempo real |
| Fallback | JSON vacío → voto 0 para todos → no rompe nada |

### Decisiones pendientes antes de codificar

1. **API key:** ¿env variable en `launch.json` o en tabla `sesion` bajo vehiculo `"CLAUDE"`?
2. **Scope del voto:** ¿solo en el popup Consenso o también en la columna del Screener?
3. **THEME_MAP:** ¿en código Python (archivo editable) o en JSON configurable desde la app?

---

## IDEA FUTURA: SCANNER YOUTUBE (No implementada)

### Origen de la idea

PLUG fue descubierto a través de un video de YouTube antes de que apareciera en ningún screener
institucional. Los canales de inversión de calidad a veces identifican activos antes que los datos
estructurados (13F, analistas). Eso es valor que hoy no capturamos.

### Cómo funcionaría

YouTube expone **RSS feeds por canal** sin necesidad de API key ni costo:
```
https://www.youtube.com/feeds/videos.xml?channel_id=XXXX
```
Devuelve títulos y descripciones de los últimos videos — exactamente el mismo formato que
TechCrunch. `feedparser` ya instalado lo lee sin cambios.

```
RSS feeds de canales de inversión seleccionados
  → feedparser: extrae títulos + descripciones
      → Claude Haiku: "¿qué tickers se mencionan como oportunidad?"
          → lista de símbolos candidatos
              → sync_market() los agrega con categoriaActivo='T' (descubierto externamente)
                  → entran al análisis normal de Consenso
```

### Por qué encaja bien

- Misma infraestructura que Tech Alignment (feedparser + Claude) — costo de implementación bajo
- Los tickers que salen se agregan a `market` con `categoriaActivo='T'`, que ya existe
- Desde ahí el sistema de Consenso los evalúa automáticamente como a cualquier otro activo

### Filtrado necesario (el problema central)

YouTube tiene demasiado volumen — la mayoría es ruido. Se necesitan 4 capas:

1. **Canales curados** — solo 5-10 canales ya validados por el usuario (no rastrear YouTube en general)
2. **Filtro de título** — descartar videos sin tickers o palabras clave de análisis (`buy`, `undervalued`, `dividend`). Bota el 80% sin costo.
3. **Claude como juez** — de los que pasan, evalúa si es análisis genuino o clickbait y si el tono es bullish
4. **Consenso como validación final** — el ticker descubierto entra a `market` con `categoriaActivo='T'` y pasa por los 6 votos existentes. YouTube solo detecta candidatos, no decide compras.

### Estado

**Idea documentada — no implementada.** Dependía de validar Tech Alignment con RSS de noticias, descartado el
2026-11-30: si se retoma, la infraestructura de feedparser + Claude hay que construirla desde cero.

---

## LO QUE NO VAMOS A HACER

- Sistema de consenso paralelo — el existente es la fuente de verdad
- Votos de indicadores técnicos en Consenso (van a los modelos IA)
- Alpha Vantage o Google Trends — otra dependencia inestable
- Tablas nuevas — si hace falta persistir algo, columna nueva en `market`
- Penalización negativa con Tech Alignment
