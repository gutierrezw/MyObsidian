---
tipo: ref
modulo: diaria-performa
version: 1.0
fecha: 2026-11-29
status: activo
---

# Diaria y gráfico de performance

> Cómo se arman `diaria_performance` y `performa_inversion`, qué hace el validador y de dónde sale el gráfico, con
> los casos y las mediciones que decidieron cada regla. Movido el 2026-11-29 desde `AppOO/CLAUDE.md`, donde quedan
> solo las reglas vigentes.

## Diaria — un símbolo sin precio del día aporta su fila igual (2026-11-11)

**El `costo_base` de `performa_inversion` no bajaba por ventas: bajaba porque faltaban símbolos.**
Es la **suma de los símbolos que tienen fila en `diaria_performance` ese día**, así que un símbolo que
no aporta fila se lleva su costo del total. Medido en Stock: el 11-02 y el 11-03 había **28 de 41
símbolos** y el costo caía de 63.571 a **47.002 — 16.246 USD** que ninguna operación explica.

`detalle_book` tenía **dos salidas** que descartaban el símbolo completo, y las dos están antes de la
rama por categoría, así que valen para los cuatro vehículos:

| Salida | Cuándo se dispara |
|---|---|
| cuarentena (`cache_health.quarantine`, 24 h) | el símbolo acumuló purgas de caché — no usar un precio corrupto es correcto |
| `datos is None or datos.empty` | Yahoo no devuelve nada para la ventana pedida |

**Arreglar sólo la cuarentena dejaba la mitad del agujero abierto.** Hoy las dos registran el símbolo
en `pendientes`, con todas sus filas del libro, y `carry_forward()` le escribe su fila al cierre del recorrido.
En cada fecha usa **la cantidad y el costo de la fila del libro vigente ese día, la ganancia y la comisión de
sus movimientos, y el último `AdjClose` conocido de `diaria_performance`**. Pasado el último movimiento, sigue
solo si queda posición abierta. Hasta el 2026-12-07 escribía la última fila del libro con `gyp_dia` 0: el motivo
del cambio está más abajo, en "Corregido el 2026-12-07". Las fechas son las
que escribieron los símbolos sanos (`fechas_escritas`), filtradas a las **posteriores** a la última
fila del símbolo — los huecos interiores son trabajo de una reconstrucción, no de la corrida diaria.

**El costo declarado es que ese día el símbolo queda planchado** (retorno 0). Es mucho más barato que
borrarle 16.246 USD al `costo_base`, que es el número contra el que se lee el histórico.

**La fila del deslistado no se duplica:** el camino de descarga vacía registra el pendiente sólo si
`sym_hasta == f_hasta`; la rama `sym_hasta != f_hasta` sigue escribiendo su `-1.0` de pérdida total.
**Y si todos los símbolos están en cuarentena no se escribe nada** — sin un símbolo sano no hay forma
de saber qué días fueron de mercado.

**El comentario del código decía que `Agente_PerformaValidator` repara el hueco. No lo repara:**
loguea y llama `CacheHut.add_bypass(sym)`, **no escribe ninguna fila**, y `diaria_app` no reconstruye
hacia atrás. Ese comentario es lo que hizo que el defecto pasara sin verse.

Medido tras reconstruir octubre y noviembre (`AppTest/run_rebuild_diaria_cartera.py --desde
2026-10-01`): **41 símbolos todos los días** y el costo continuo. El caso en vivo fue **PBR**, en
cuarentena desde 0,6 h antes de la corrida: aportó sus **29 filas** con su último cierre (20,87) en
vez de desaparecer del 10-01 al 11-10.

**Corregido el 2026-12-07 — esas 29 filas tenían la cantidad equivocada (BACKLOG 116).** `carry_forward`
recibía solo la última fila del libro y la copiaba en todas las fechas. En la corrida diaria eso son uno o dos
días. En la reconstrucción, en cambio, PBR quedó del 10-01 al 11-10 con 22 unidades y 431,59 de costo, que es el
estado posterior a la compra del 11-09. El libro tenía 20 unidades, la venta total del 10-14 y las compras del
10-26 y del 11-04. Fueron 27 días distintos, y además faltaban los 150,98 de ganancia de la venta. Hoy cada
fecha toma la fila vigente, como en el camino con precio. Se probó con la cuarentena simulada: PBR sigue al
libro (20 → 0 → 5 → 13 → 22) y registra la venta. La reconstrucción `--desde 2026-10-01` del mismo día dejó a
PBR igual al libro, fila por fila.

**Punto de atención — el valor queda congelado mientras la cuarentena se renueve.** El costo es
correcto, el `value` no se mueve. A PBR la renueva `Agente_PerformaValidator` por un `ratio=2.44x`
que sus propios números no dan (22 unidades a 20,87 contra 431,59 de costo da 1,06), así que el 2,44
viene de otra fila. Frente aparte — `AppTest/diag_performa_cuarentena.py`.

## El validador compara precio, no valor (2026-11-15)

**`performa_inversion` de Stock quedó congelada en el 11-06 por una compra, no por un dato roto.**
`validate_performa` marcaba como precio corrupto todo `value / value_ayer` fuera de `[0,1 ; 2,0]`. El
09-11 se compraron 14 LUNR (18 → 32 unidades) y el valor pasó de 188,46 a 385,28: **ratio 2,04 con el
precio sano** (12,04 / 10,47 = 1,15).

El lazo no tenía salida porque el dato siempre volvía igual: la diaria reescribía LUNR, el validador
lo borraba a la hora, **borraba `performa_inversion` de Stock desde el 09-11** y devolvía
`diaria_Stock` al 08-11. A las 3 purgas, cuarentena de 24 h; al vencer, de nuevo.

Hoy las tres detecciones dividen por `cantidad`: valor y extremas de Crypto comparan
`value / cantidad`, y el costo compara `costo_base / cantidad`. Medido sobre el último año, las
detecciones bajan en Stock de 17 a 5 (valor) y de 9 a 3 (costo); en Crypto de 3 a 0 y en BotCrypto de
61 a 0 — eran operaciones, no precios.

**Punto de atención — el chequeo de `costo_base` sobre `performa_inversion` sigue por total.** Es el
agregado del vehículo y no tiene cantidad que dividir; solo dispararía si una operación duplica el
costo de toda la cartera. Y la purga sigue sin dejar línea en ningún log: el caso se reconstruyó desde
`cache_health` y `booktrading`.

**Corregido el 2026-11-20 — el costo por unidad tampoco es estable en un día con operación.** Dividir por
`cantidad` arregló la compra pero no la venta: una venta consume lotes y el costo medio de lo que queda
cambia de verdad. FIRY vendió 105 de 112 el 11-18 y le quedaron los 7 lotes de 2021-22: **15,45 → 96,96
por acción, ratio 6,28**, el mismo costo que reporta IB. Fue el mismo lazo de arriba —purga, cuarentena,
`performa_inversion` de Stock cortada en el 11-18— y además, en cuarentena, `carry_forward` le escribió
`gyp_dia` 0: **la ganancia realizada de la venta (380,37 USD) no aparecía en la diaria**.

Hoy el chequeo de costo compara **solo días en que la cantidad no cambió** (`LAG(cantidad)`): con la
cantidad quieta, un costo unitario que salta 2x sí es un dato roto. Medido sobre el último año en Stock:
las 4 detecciones eran todas cambios de cantidad —el split inverso de TLRY (780 → 78), WKHS y dos ventas
de FIRY— y con el filtro quedan **0**. Crypto y BotCrypto ya estaban en 0.

**Punto de atención — sigue abierto que un símbolo en cuarentena el día de una venta pierde su
`gprealizadas`:** `carry_forward` escribe `gyp_dia` 0 por diseño. Con este arreglo FIRY no entra en
cuarentena, pero el agujero existe para cualquier otra causa de cuarentena.
**Cerrado el 2026-12-07:** ahora `carry_forward` suma la ganancia y la comisión de los movimientos de cada
fecha (BACKLOG 116).

**Corregido el 2026-12-07 — la pasada Crypto validaba la cuenta de Stock (BACKLOG 108 y 115).**
`Agente_PerformaValidator` recorre Stock y Crypto, pero pasaba siempre la cuenta de la instancia, que es la de
Stock: cada detección de Stock salía dos veces en `agentes.log`, la segunda como Crypto, reseteaba `diaria_Crypto`
sin nada roto, y la diaria de Crypto no se validaba nunca. Hoy cada pasada toma su cuenta con
`get_sesion_by_vehiculo`. Antes de activarlo se corrieron en solo lectura las consultas del validador contra la
cuenta de Crypto: no había nada que purgar.

## Un hueco interior no lo rellena nadie: el validador lo reporta y no purga (2026-11-25)

**`performa_inversion` de Stock quedó cortada en el 11-13 durante 11 días, y esta vez no hubo ningún precio
roto.** `validate_performa` encontraba huecos interiores en la diaria: PHYS y TLT el 11-16 y el 11-17, y CRNT y
FMC el 11-23. Ante un hueco hacía lo mismo que ante un precio corrupto: cada hora borraba la performa de Stock
desde el 11-16 y retrocedía `diaria_Stock`. `schedule_diario`, cada 3 horas, la volvía a escribir, y a la hora
siguiente el validador la borraba otra vez.

**Revertido: el código decía que el retroceso del schedule regeneraba el hueco, y no es así.**
`read_csv_insert_diaria` y `carry_forward` escriben solo fechas posteriores a la última fila del símbolo, así que
un hueco interior no se rellena nunca. Hoy un hueco:

- no borra la performa ni retrocede el schedule;
- no suma purgas para la cuarentena;
- se loguea a ERROR en el log del agente, con el comando que lo repara:
  `AppTest/run_rebuild_diaria_cartera.py --desde <fecha>`.

**El hueco lo abría la consulta `diaria_app`.** La diaria del día D se escribe en D+2: `f_hasta` es ayer y el
`end` de `yf.download` es exclusivo. La consulta tomaba el último movimiento de cada símbolo y los del mes, así
que una compra del día D arrancaba el símbolo en D. El día D-1 todavía no estaba escrito y quedaba como hueco
interior. Hoy la consulta agrega, para cada símbolo con posición, **el movimiento vigente en su última fila de la
diaria y todos los posteriores**. Un símbolo sin diaria no cambia.

**El mismo cambio cierra unidades fantasma.** El filtro de la consulta suma la fila de la posición con la del
movimiento cuando las dos tienen la misma `fechahora`. Una venta mayor que lo que queda da una suma ≤ 0, y pasados
10 días se descartaba. Si el símbolo tenía otra compra en el mes, arrancaba en esa compra y la diaria escribía la
cantidad previa a la venta:

- **SANT0001 / Super Ahorro Plus**: 1.407,12 unidades del 11-12 al 11-24 contra las 0,0075 que quedaron tras la
  venta del 11-03.
- **FIRY** habría entrado con 112 unidades en vez de 7 desde el 11-28: la venta del 11-18 deja 7 y el mes tiene
  las compras del 11-04 y el 11-16.

Medido con la función real contra la consulta vieja, en las 5 cuentas:

- **Stock**: los 46 símbolos se mantienen. Solo cambia el arranque de GOEVQ, que es inocuo porque está
  deslistado y va por la rama de stock 0.
- **SANT0001**: Super Ahorro Plus suma la venta del 11-03.
- **Las demás cuentas**: sin cambios.

**Punto de atención: la suma del filtro sigue ahí.** Si la única fila del mes de un símbolo es esa venta, el
símbolo sale entero de la consulta hasta que cambia el mes, y su costo desaparece del `costo_base`. No se
corrigió: va al BACKLOG.
**Cerrado el 2026-12-07 (BACKLOG 114).** La consulta trae la posición y los movimientos del mes en filas separadas
(`UNION ALL`, sin la suma exterior): la fila de la posición decide si el símbolo sigue vivo y la del movimiento solo
agrega su fecha. Medida con la consulta vieja en fechas de muestra del último año, sacaba con posición viva a ABEV,
PBR y SWK en Stock, a FBA Horizonte en BBVA y a Supergestión MIX VI en Santander. No dejó daño: en los días hábiles
esos símbolos tienen fila en la diaria y en la performa, y las demás fechas eran fines de semana.

**La reconstrucción escribía el día de la corrida.** `detalle_book` no recortaba el libro, y con `accion="cartera"`
—el camino de `AppTest/run_rebuild_diaria_cartera.py` y de `Batch_reproceso_insert_performan.py`— recibe el libro
entero. Una compra del mismo día abría una fila de hoy: tras la reconstrucción del 11-25, CHPT y WKHS quedaron con
fila del 11-25, y la diaria siguiente no les habría escrito el 11-24, porque escribe solo fechas posteriores a la
última fila. Las dos filas se borraron a mano. Importa porque es el comando que recomienda el ERROR del validador.
Hoy `detalle_book` descarta los movimientos posteriores a `f_hasta`. En `diaria_app` no cambia nada, porque la
consulta ya recorta.

## La performa de los últimos 30 días se corrige sola si la diaria cambia (2026-12-07)

**La performa podía quedar escrita con un día incompleto, y nada la corregía (BACKLOG 115).**
`proceso_update_performance` escribe solo fechas posteriores a su última fila. Si la diaria de un día estaba
incompleta cuando se escribió la performa, y después se completó, la performa conservaba el valor incompleto.
Medido el 2026-12-07, la performa difiere de la diaria del mismo día en:

- **Stock:** del 2025-12-08 al 2026-05-15, 110 días, con un costo entre 1.527 y 4.776 USD menor.
- **Crypto:** del 2025-12-18 al 2026-01-08. El 2025-12-18 tenía 7 de las 12 posiciones del libro.
- **Santander:** 10 días de julio y agosto.
- **BotCrypto:** 1 día.

**Esas diferencias no se reconstruyen**, por decisión del usuario.

**Corrección:** en cada ciclo, antes de escribir, el escritor compara el `costo_base` de la performa guardada en
los últimos 30 días (`_DIAS_REVISION_PERFORMA`) con la suma de la diaria del mismo día. Por construcción son
iguales, y la tolerancia es del 1%. Desde el primer día distinto borra la performa con
`purgar_desde(..., diaria=False)` y la reescribe en la misma pasada. Deja un WARNING en `DiariaPerforma` con la
fecha y las filas borradas.

- **No borra sin el índice de referencia:** sin él, el loop salta todas las fechas y la performa quedaría cortada.
- **Sin borrado no retrocede:** `performa_inversion` no tiene clave única por fecha, y el insert duplicaría.

**Por qué en el escritor y no en el validador:**

- El validador recorre solo Stock y Crypto; el escritor corre en todos los vehículos, los dos bancos y BotCrypto
  incluidos.
- Reescribe en la misma pasada, sin retroceder `diaria_{vehiculo}` en el schedule.
- Corre una vez por cierre, así que no puede entrar en el lazo de borrar y reescribir cada hora que tuvo el
  validador con los huecos.

**Por qué no el filtro de cobertura del 80% de `actualiza_performa_inversion`:** el escritor escribe solo fechas
posteriores a su última fila, así que un día salteado quedaría como hueco permanente.

Antes de activarlo, el chequeo se corrió en solo lectura sobre las 5 cuentas: no había nada que borrar. Con un día
de Stock alterado en memoria, detecta el de hace 5 días e ignora los de 31 días o más.

## FCI — el escritor corre aunque no entre diaria (2026-12-09)

**La performa de BBVA quedó parada del 2026-10-15 al 12-04 con la diaria al día.** `schedule_diaria_performace`
(`Class_FondosInversion.py`) llamaba al escritor solo si ese mismo ciclo insertaba filas de diaria. La diaria de
BBVA entró una fecha por ciclo del 10-19 al 11-20 y la performa no avanzó. Se cerró a mano el 12-09.

**La causa exacta no se pudo recuperar.** El error fue al log común, que se borra cada dos días, y con los datos de
hoy el mismo código escribe bien. Dos caminos calzan con lo visto, y ninguno dejaba rastro:

- **El escritor se llamó y falló:** `crea_dataframe_performa_Index` atrapaba todo con un print y el escritor salía
  sin log.
- **La diaria falló a mitad del CSV:** `read_csv_insert_diaria` no tiene try e inserta fondo por fondo. Los primeros
  fondos quedaban grabados, `diaria_book_performance` devolvía None y el escritor no se llamaba.

**Santander fue otra falla:** se cortó su diaria, del 10-20 al 11-24, que entró toda junta el 11-25. La performa la
siguió.

**Corrección:**

- **El escritor de FCI corre cuando entran filas y, además, una vez por día por cuenta**, pasado el control de CNV.
  Es lo que ya hacía Stock en `schedule_diario`, que lo llama fuera del if. Una vez por día porque sin filas nuevas
  el ciclo se repite cada 90 s y cada pasada baja de Yahoo el índice ARS=X. El registro (`_performa_dia`) vive en
  memoria: tras un reinicio corre una vez más, sin daño, porque escribe solo fechas posteriores a su última fila.
- **Los fallos de la cadena del escritor loguean ERROR.** En `DiariaPerforma`: `crea_dataframe_index`,
  `crea_dataframe_diaria`, `crea_dataframe_performa_Index` y la salida sin dataframe de `proceso_update_performance`.
  En `Mysql`: `insert_performa_inversion` y `select_diaria_performance`. Siguen yendo al log común: un fallo que se
  repite se ve en el log del día.
- `crea_dataframe_diaria` devolvía `pd.Dataframe()` en el except, y el `AttributeError` tapaba la causa real.

## El índice se mide entre dos fechas seguidas de la diaria (2026-12-12)

**El `p_referencia` perdía el movimiento de los días con cotización y sin diaria.** `crea_dataframe_performa_Index`
unía el retorno diario del índice a la diaria con un left join por fecha. En FCI, un feriado argentino no tiene
planilla de CNV ni diaria, pero ARS=X cotiza: ese día salía del join y su movimiento no entraba en ninguna fila. Caso
que lo destapó: el 12-07 (+0,315 %), el 12-08 (−0,062 %) y, en Santander, el 12-10 (+0,198 %), día en que CNV
publicó una sola planilla sin valores de Santander. Son unos 15 feriados por año, y el índice del gráfico quedaba
subestimado o sobrestimado según el día.

**Corrección:** `_retorno_indice_en_fechas` (`Modulos_Comunes.py`) arma el nivel del índice y lo mide entre cada
fecha de la diaria y la anterior. Lo usan los dos caminos que escriben la performa: `proceso_update_performance`,
vía `crea_dataframe_performa_Index`, y `actualiza_performa_inversion`, el de `run_rebuild_diaria_cartera.py`.

- **El 12-09 pasa de −0,013 % a +0,240 %:** suma el 12-07, el 12-08 y el 12-09. En BBVA, el producto de los 60 días
  da igual al del índice diario (7,10 %); antes daba 6,69 %.
- **Un día de diaria sin cotización vale 0**, y el movimiento entra en la fila siguiente. Hasta ahora esa fila salía
  NaN, el escritor la salteaba y quedaba como hueco permanente.
- **Una fecha posterior a la última cotización sigue NaN:** el índice todavía no llegó y el escritor la reintenta.
  El nivel no se arrastra más allá de la última cotización: arrastrarlo escribiría un 0 falso.
- **El índice se baja desde una semana antes de la primera fecha de la diaria**, para tener su nivel aunque ese día
  no haya cotizado. La primera fecha es el mínimo: el select `desde` no ordena y el CSV de `Batch_reproceso` viene
  por símbolo.
- **Stock y Crypto no cambian:** su diaria y su índice tienen las mismas fechas. Se midió en 60 días: 0 diferencias.

**El escritor no reescribe lo guardado:** solo escribe fechas posteriores a su última fila, y el chequeo de 30 días
compara `costo_base`, no el índice. Al medirlo quedaron dos defectos en la historia:

- **BBVA:** 37 filas de 487 distintas, el patrón de los feriados. A eso se suman las revisiones de Yahoo sobre la
  historia de ARS=X.
- **Santander:** 329 filas, de 2024-12 a 2026-05, con `p_referencia = 0`. Las escribió el 2026-07-19 una versión
  vieja que ponía 0 cuando faltaba el índice. Contra ese tramo el gráfico comparaba con un índice plano.

**La historia se corrigió el 2026-12-12 con `AppTest/run_corrige_p_referencia.py`.** El script recalcula con el mismo
armado del escritor y reescribe solo el `p_referencia` de las filas distintas, por `id`. No toca la primera fila, que
no tiene día anterior, ni una fecha sin índice. Corre en modo prueba salvo `--aplicar`, y en su encabezado están el
respaldo y la vuelta atrás.

- Corrigió 37 filas de BBVA y 336 de Santander; una segunda pasada da 0 a corregir.
- 2025 da 42,38 % en las dos cuentas. En 2026 da 11,49 % en BBVA y 11,28 % en Santander, que antes daban 12,22 % y
  18,20 %.
- Usó la historia de ARS=X de Yahoo del día de la corrida, así que también entraron sus revisiones. La mayor: BBVA
  del 2025-09-03, de −1,25 % a +2,11 %.

## Gráfico de performance — la fuente es `performa_inversion`, no un recálculo (2026-11-11)

**Reversión de `cb3dea4` (2026-03-08), que cambió la fuente sin declarar motivo.** Ese commit hizo
que la rama Stock/Crypto de `performa_asset` recalculara la serie leyendo `diaria_performance` fila
por fila en vez de leer `performa_inversion`, la tabla que ya guarda el cierre diario del vehículo.

Dos consecuencias, las dos del mismo tipo: **el gráfico dejaba de ser un espejo de la tabla.**
Dibujaba días que `performa_inversion` no tenía —porque los recalculaba al vuelo— y, al revés, una
tabla congelada **no se veía**: el gráfico seguía saliendo lindo mientras la serie persistida estaba
detenida. Es justo lo que tapó los huecos de cobertura que arregla la sección anterior.

Hoy lee `select_performa_inversion(account, vehiculo)`, agrupa por `fechaclose` y arma
`value Portafolio = value + dividends + gyp_dia` —el mismo agregado que `crea_dataframe_diaria`, el
valor del día incluye lo devengado, no sólo el valor de mercado—. El TWR real sigue igual
(`select_bbva_ars_cashflows`, saltos de `|daily_twr| > 0,50` anulados).

**El índice también sale de la tabla.** `cum_index` se deriva de `p_referencia`, que ya está
persistida, en vez de `crea_dataframe_index`: el gráfico **ya no depende de una descarga de Yahoo
para dibujarse**.

`select_performa_inversion` sumó `gyp_dia, dividends` **al final** del SELECT a propósito:
`calcular_tir` lee ese mismo resultado **por nombre de columna**, así que agregar al final no mueve
nada de lo que ya leía.
