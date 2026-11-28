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

**`Val` — el voto de `valoracion()` (2026-11-27).** `voto_valuacion(fila, pares)` (`consenso_score.py`)
devuelve `valoracion(fila, pares)["voto"]` (`AppValuations/valoracion_radar.py`). Hay un método por tipo de
empresa, y se usa el primero que aplica:

1. `dividendo`: el yield de 12 meses contra su propia media.
2. `pb_industria`: el P/B contra la mediana de su industria.
3. `pe_forward` o `pe_trailing`: el P/E contra la mediana de su sector.

Un desvío positivo es barata. **+1 si pasa de +10%, −1 si pasa de −10%, 0 dentro de la banda.** Con trampa de
yield (el dividendo no se cubre ni con la ganancia esperada ni con el flujo de caja) el voto queda en 0 como
máximo. **Se abstiene** si ningún método aplica (no paga y da pérdida, como LUNR) y si el símbolo no está en el
universo de valoración (ETF, fondo, par cripto). El FCF y la deuda de un emisor extranjero se convierten con el
tipo de cambio de la última foto semanal. `contexto_consenso` arma el universo y las medianas una vez por pasada.
Detalle y medición en `plan-valoracion.md` § 2 y § 9.6.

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
`consenso_tag` **NULL**.

Por eso la ventana de Señal se partió en dos (2026-11-09):

| Ventana | Botón | Fuente | Orden |
|---|---|---|---|
| Señal Stock | `Señal` | `load_cartera_inst(cuenta_stock)` | tag del Consenso |
| Señal Cripto | `Señal Cripto` | `load_cartera_inst(cuentas, categoria="C")` | posición en el rango de 52 semanas |

La ventana de cripto **no inventa un score**. Ordena y colorea por la posición del precio dentro del rango de
52 semanas, que es la dimensión con la que ya se valúa el vehículo —el objetivo de la cartera es el máximo de
52 semanas—, y lo dice en el encabezado: *"el Consenso 13F/analistas no aplica a cripto"*.

Cuando existan votos nativos de cripto (Dominancia BTC, Market Cap Trend, Fear & Greed — `spec-convergia.md`
§5.3, BACKLOG 106) la columna Señal entra en esa ventana. Hoy no se dibuja una columna vacía.

Medición del 2026-11-09 y el punto de atención de las stablecoins: `CLAUDE.md` § "Señal — dos ventanas".

### La ventana Señal Stock: contadores y filtro (2026-11-28)

**Los contadores del pie daban todos 0, y la ventana tampoco ordenaba ni coloreaba por Señal.** Las tres cosas
tenían la misma causa. `senal_consenso` devuelve la etiqueta lista para mostrar ("↗ TENDENCIA"), y la ventana la
buscaba con la clave pelada ("TENDENCIA") en tres lugares: el orden (`_TAG_ORDER`), los contadores y el color de
las filas (`tag_configure`). Ninguno encontraba nada, así que los contadores quedaban en 0, todas las filas caían al
final del orden (quedaba el de la consulta) y ninguna tomaba color.

Venía probablemente de `4167bd9` (2026-06-30, el Consenso a fuente única): antes la ventana asignaba la clave a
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
- **Buy% y Sell% con dos reglas.** "hoy" cuenta la operación guardada, como `market`: (NEW + BUY) / fondos y
  SELL / fondos. "corr" es la corregida: (Entran + Suben) y (Bajan + Salen) sobre la suma de las cinco categorías.
- **Elegir un trimestre lista los fondos que se movieron**, con las acciones de antes y de ahora. Los que mantienen
  no se listan.
- **Empresa por foto semanal**, de `valoracion_historia` (`load_radar` con `columnas`). Las columnas nuevas del 13F
  y de la empresa se llenan desde la foto del 2026-11-30.
- El encabezado muestra los valores de hoy en `market`, que salen de otra ventana: la última fila de cada fondo, de
  cualquier trimestre.

Medido en PSEC:

| Dato | Valor |
|---|---|
| 13F Inst en `market` | 313 |
| Fondos en 2026-T4 | 211 |
| Fondos en 2026-T2 | 105, con 115 "Sin 13F": el hueco de carga de ese trimestre |
| Buy% de 2026-T1 | 65,5% con la regla de hoy y 32,8% con la corregida |

### Quién recibe Señal y quién puede ser candidato (2026-11-23)

| Grupo | `encartera` | Señal persistida | Candidato de compra para el agente IA |
|---|---|---|---|
| Cartera | `Y` | Sí, y arma los percentiles del contexto | No: ya está |
| Ex-cartera | `N` | Sí, contra el contexto de la cartera | Sí, si `consenso_suma >= gate_consenso_min` (4) y no tiene la marca `reingreso = 'N'` |
| Universo | NULL | No | No: una empresa nueva entra a cartera solo por criterio humano |

`select_candidatos_ia` filtra `encartera = 'N' AND reingreso IS NULL`. La marca la pone una persona desde el
menú de la columna Symbol del Screener, y recomprar la borra. Diseño y medición en `plan-valoracion.md` § 5b y
§ 9.4.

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
| `Modulos_Mysql.py` → `MarketScreen` | Lectura/escritura de sentimiento, `load_sentiment_features()` |

---

## Historial

| Versión | Fecha | Cambio |
|---------|-------|--------|
| 1.0 | 2026-07-01 | Creado — reemplaza spec-consenso como referencia de lectura |
| 1.1 | 2026-11-28 | Pantalla Historia de un símbolo: el 13F por trimestre y las fotos de la empresa |
