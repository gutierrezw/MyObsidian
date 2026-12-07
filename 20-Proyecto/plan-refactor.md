# Plan — Refactor: mapa del código, reducción y graphify

**Estado:** línea base medida el 2026-11-29 (§ 1). Fase 0 implementada: `AppOO/metricas_codigo.py` guarda una fila
por commit en `app_metrics`, `Agente_MetricasCodigo` mide una vez por mes y la serie se ve en la pestaña Código del
System. Fase 2 (graphify) ejecutada el 2026-12-01, antes de la Fase 1: pasa el criterio en parte. Seguimiento en el
BACKLOG 118 y en § 3.
**Qué se decide:** cómo se reduce el código de AppOO sin cambiar comportamiento, en qué orden, y si graphify suma
a la vista de conjunto antes de partir los archivos gigantes.
**Fuera de alcance:**
- Renombrar los 44 métodos con nombre repetido que son legítimos: overrides y lógica distinta (§ 1.3).
- `_preservation_run_vehiculo` (F 102) y `_gains_capture_run` (F 101) sin un diseño propio en
  [[design-preservation]] y [[design-gains-capture]]: deciden órdenes reales.
- Los overrides de `IB` idénticos a su padre `IBClient`: van con el BACKLOG 58, que reemplaza `Class_Ibrks.py`.
  **Hecho el 2026-12-07 con el 58 (`6921084`):** `IB` deja de heredar y `Class_Ibrks.py` se borra.

Relacionado: [[spec-autoremediation]] (la serie larga de métricas: `app_metrics`, BACKLOG 18, 19 y 22) ·
[[ref-modelos-ia]] · [[spec-finanzas]]

---

## 0. ¿graphify mide la mejora del código?

**No.** graphify describe estructura: nodos (clases y funciones), aristas (llamadas e imports), comunidades y
"god nodes". No calcula complejidad, duplicación ni código muerto, y no compara una corrida contra otra.

La mejora se mide con la línea base de § 1, re-medida al cerrar cada paso:

| Herramienta | Qué mide |
|---|---|
| radon | Complejidad ciclomática por función (A a F) |
| vulture | Código muerto: imports, variables, métodos y ramas sin uso |
| jscpd | Bloques duplicados o casi duplicados, aunque no sean un método entero |
| Inventario AST | Tamaño, funciones largas y nombres repetidos por clase |

graphify entra después de la Fase 1, para decidir **por dónde partir** los archivos grandes.

---

## 1. Línea base — 2026-11-29

Medida sobre los `.py` de AppOO del commit `63ccc3f` (`git archive`), sin `AppTest/`. Es la primera fila de
`app_metrics` con este código.

### 1.1 Tamaño y complejidad

| Métrica | Valor |
|---|---|
| Archivos | 60 |
| Líneas | 78.640 |
| Clases | 93 |
| Funciones y métodos | 2.254 |
| Funciones de más de 100 líneas | 182 (38.780 líneas) |
| Funciones de más de 200 líneas | 61 |
| Complejidad promedio (radon) | B (6,13) |
| Funciones D / E / F | 44 / 11 / 13 (68) |
| Cuerpos duplicados exactos (≥ 8 líneas) | 16 grupos, 18 copias de más, 339 líneas |
| Candidatos a código muerto (el nombre aparece una sola vez) | 78, sin confirmar |
| vulture (confianza ≥ 60 %) | 251: 145 funciones y métodos, 59 variables, 39 atributos, 4 argumentos, 2 imports, 2 clases |
| Nombres de método repetidos en varias clases | 65 |

### 1.2 Lo más grande

| Archivos más largos | Líneas | Funciones más largas | Líneas | Peor complejidad | radon |
|---|---|---|---|---|---|
| `Modulos_Mysql.py` | 9.692 | `setup_config` | 1.296 | `_preservation_run_vehiculo` | F (102) |
| `Class_customer.py` | 8.068 | `car_ordenes_activas` | 940 | `_gains_capture_run` | F (101) |
| `DashMain.py` | 6.735 | `detalle_graph` | 891 | `generate_alerts` | F (68) |
| `Class_BotCryptoUI.py` | 5.888 | `window_estrategia` | 682 | `SantanderAr._extract_all` | F (57) |
| `Class_Finance.py` | 5.057 | `_gains_capture_run` | 596 | `cleanup_market` | F (51) |

### 1.3 Nombres de método repetidos — 65

| Grupo | Nombres | Líneas | Qué se hace |
|---|---|---|---|
| Copia exacta | 8 | 149 | Se unifica (Fase 1) |
| Casi copia (≥ 75 % igual) | 13 | 1.399 | Se unifica (Fase 1) |
| Override (la clase hereda de otra del grupo) | 22 | 2.204 | Se deja: es herencia |
| Mismo nombre, lógica distinta | 22 | 1.608 | Se deja: es Python |

Dentro de los overrides, `_prepare_arguments_list`, `modify_order`, `place_orders` y
`portfolio_account_positions` de `IB` (`Class_ApiIBrks.py`) son idénticos a los de `IBClient` (`Class_Ibrks.py`).
Borrarlos no cambia nada en teoría, pero tocan órdenes reales y el padre se reemplaza en el BACKLOG 58: van ahí.
**Hecho el 2026-12-07 (`6921084`):** con la base borrada, la copia que queda es la de `IB`.

### 1.4 Sin medir todavía

- **jscpd:** duplicación entre bloques, no solo métodos enteros.

---

## 2. Fases

Reglas para todas:

- Un paso por commit.
- El comportamiento no cambia.
- Re-medir al cerrar cada paso y agregar la fila en § 3.
- `vulture` sobre lo tocado.
- Mapa código → doc del `CLAUDE.md`.

### Fase 0 — Línea base reproducible

**Implementada el 2026-11-29.** `AppOO/metricas_codigo.py` guarda una fila por commit en `app_metrics` (diseño en
[[spec-autoremediation]]) y muestra el delta contra la fila de código anterior. Nació como
`CodeAnalysis/weekly_report.py`, el script que escribía reportes JSON en `CodeAnalysis/reports/`; ese mismo día pasó
a AppOO para que lo pueda llamar un agente, y la carpeta `CodeAnalysis/` se eliminó.

```
python metricas_codigo.py                 # desde AppOO/: mide HEAD y lo guarda
python metricas_codigo.py --commit SHA    # mide otro commit
python metricas_codigo.py --sin-guardar   # mide y muestra, sin escribir en la BD
```

1. **Mide un commit, no la carpeta.** `git archive` extrae los `.py` de `AppOO/` del commit a una carpeta temporal,
   sin `AppTest/`. El `os.walk` anterior entraba en `.claude/worktrees/` y en archivos sin versionar: la corrida
   W48 contó 168 archivos y 147.424 líneas, de los que 107 archivos y 68.784 líneas eran el worktree `hola-cbda5c`.
   Los archivos se leen con `utf-8-sig`: el BOM de `test_configure.py` rompía el `ast.parse`.
2. **vulture corre con `--min-confidence 60`.** Con 80 nunca informa funciones, métodos, clases ni variables
   locales sin uso, porque vulture les da 60 %. Una variable al 100 % es un argumento sin uso y va a su columna.
3. **Una columna por número que se sigue en el tiempo**: tamaño, funciones de más de 100 y 200 líneas, radon
   (promedio y D/E/F), duplicación exacta, los cuatro grupos de nombres repetidos y vulture por tipo. Lo que hay
   detrás de cada número (por archivo, bloques D/E/F, grupos, líneas de vulture, errores de lectura, versiones de
   radon y vulture) va en la columna JSON `detalle`.
4. **Medir es lectura** (unos 30 s por commit) y lo corre Claude con `--sin-guardar`. **Guardar escribe en la BD y
   lo corre el usuario.**
5. **jscpd es un comando aparte, que corre el usuario:**
   `npx jscpd@5.4.3 --min-lines 8 --gitignore --reporters json --output <carpeta fuera de los repos> AppOO`.
   Antes de la primera corrida, confirmar los flags con `--help`.
6. Los scripts de una vez del scratchpad (`mapa_codigo.py`, `colisiones.py`) se descartan: su lógica está en
   `metricas_codigo.py`.
7. **`Agente_MetricasCodigo` (`Class_AgentManager.py`) mide HEAD cada 30 días, entre las 0 y las 6**, con
   `registrar_metricas()`, y deja la línea `MetricasCodigo:` en `agentes.log`. **Bajo AppOO.exe no mide**
   (`sys.frozen`): el release vive en otro directorio, sin fuentes ni repo git, y `sys.executable` sería el propio
   exe. La pestaña **Código** del System muestra la serie, una fila por commit, con el delta de la última medición
   en la línea de estado. **Si ningún número cambió contra la medición anterior, no guarda** (`sin_variacion` en el
   log, y el mismo corte con `python metricas_codigo.py`): un mes con commits que no tocan los `.py` medidos
   agregaría una fila igual a la previa. Se compara a 2 decimales y sin `detalle`.
8. **Desde el commit que mudó el script, `metricas_codigo.py` entra en su propia medición**: un archivo y unas 330
   líneas más que no son crecimiento de la app. Las dos funciones de `app_metrics` en `Modulos_Mysql.py` dejan de
   contar como funciones sin uso.

**Verificación:**

- `63ccc3f` reproduce § 1: 60 archivos, 78.640 líneas, radon 6,13 y 44 / 11 / 13, 339 líneas duplicadas,
  8 / 13 / 22 / 22 nombres repetidos y 251 hallazgos de vulture.
- Los commits de la rama `Appoo` vigentes en las corridas W12 (`d191e0e`) y W13 (`caa623c`) reproducen exacto sus
  JSON: 50.279 y 51.633 líneas, 1.294 y 1.351 funciones, y 63 y 64 hallazgos de vulture al 80 %. Por eso los
  reportes se borran: todo lo que guardaban se vuelve a medir desde git.

### Fase 1 — Unificar las 21 copias

Orden por riesgo, de menor a mayor.

| Paso | Qué | Dónde | Riesgo | Cómo se verifica |
|---|---|---|---|---|
| 1a | `_words_to_lines` ×4, `_is_date` ×4, `preview` ×7 | Parsers de bancos en `Class_Finance.py`: `BbvaArCuenta`, `BbvaArTarjeta`, `CitibankUs`, `SantanderAr`, `BdvVes`, `BinanceC2c`, `BinancePay` | Bajo: lee extractos, sin órdenes | El mismo extracto da las mismas filas antes y después |
| 1a2 | `load`, dos pares casi copia | `BbvaArTarjeta` ~ `BbvaArCuenta` y `SantanderAr` ~ `CitibankUs` (`Class_Finance.py`) | Bajo: escribe en las tablas `fin_*`, sin órdenes | Cada extracto manda a la BD los mismos SQL, con los mismos parámetros, antes y después |
| 1b | `_build` ×5 (339 líneas) | Tablas de Finanzas: `FinancePanel`, `_TxnTable`, `_CommitmentsTable`, `_CoverageTable`, `_FlowTable` | Bajo: UI | ~~Captura de cada tabla antes y después~~ Huella del contenido de cada tabla (ver "1b hecho") |
| 1c | `_center` ×2, `disable_mousewheel` ×2, `obtener_resumen` ×3 | Popups de `Class_Finance.py`; `CustomTreeview` y `WidgetVehiculo` (`Class_customer.py`); `AnalisisStock`, `AnalisisCrypto` y `AnalisisFCI` (`Class_Analisis.py`) | Bajo | El resumen de cada análisis es idéntico |
| 1d | `_initialize_socket` ×2 | `BinanceStreamClient` y `BinanceWSApiClient` (`Class_ApiBinnace.py`) | Medio: es el stream de Binance | El stream conecta y reconecta después de un corte |
| 1e | Modelos Buy y Sell: `load_modelo`, `_cargar_params_bd`, `entrenar_modelo`, `cargar_datos`, `aplanar_datos_tecnicos`, `predecir_modelo`, `predecir_oportunidades`, `convertir_dataset_entrenamiento`, `metricas_de_clases`, `calcular_feature_importance` | `Class_IA_modelos.py` | Medio: alimenta Oportunidades | El mismo CSV da las mismas predicciones, sin reentrenar. Doc: [[ref-modelos-ia]] |
| 1f | `_call_claude`, `_load_params` | `AgentManager` (`Class_AgentManager.py`) y `ClassAgenteIA` (`Class_DashBot.py`) | Alto: los llaman `_claude_preservation_eval`, `_claude_ia_eval` y `_gains_capture_claude_eval` | Solo en ese commit, fuera de horario de mercado. El mismo prompt da la misma respuesta parseada |

**Metas:** 21 nombres copiados a 0 y 339 líneas de duplicación exacta a 0.

**1a hecho el 2026-12-01 (`159493f`).** `_is_date` y `_words_to_lines` pasan a funciones de módulo, y el `preview`
de `SantanderAr` y `CitibankUs` comparte `_preview_secciones`. `SantanderAr` conserva su tolerancia con
`Y_TOL = 4.0`. Verificado con la huella de lo que extraen los 98 PDFs de extractos: idéntica antes y después.
Contra su commit padre: −45 líneas, duplicación exacta de 339 a 303, copias de 21 a 18.

- **De los 7 `preview`, solo el de Santander y el de Citi eran copia** (0,88). Los otros 5 hacen cosas distintas y
  se quedan: el "×7" de la tabla contaba clases con ese nombre, no copias.
- ~~**Abierto:** `load` tiene dos pares casi copia, `SantanderAr` ~ `CitibankUs` (0,96) y `BbvaArTarjeta` ~
  `BbvaArCuenta` (0,86). No estaba en ningún paso. A decidir si entra como paso propio de la Fase 1.~~ Entró como
  paso 1a2.

**1a2 hecho el 2026-12-02 (`cbb541e`).** `_load_seccion_unica` junta el `load` de `BbvaArTarjeta` y `BbvaArCuenta`
(`BbvaArAhorro` hereda de la segunda): `con_ciclo` es lo propio de la tarjeta (ciclo y `billing_date`) y `parse_date`
el parser del período de la cuenta. `_load_secciones` junta el de `SantanderAr` y `CitibankUs`, y `sellar_cierre` es
el sellado final que solo hace Santander. Contra su commit padre: −110 líneas.

- **Cómo se verificó sin escribir en la BD:** una conexión falsa graba cada `execute` con sus parámetros, cada
  commit y cada línea de log, sobre 58 extractos en tres escenarios: import nuevo, ya importado, e import previo del
  mismo período con una cuenta faltante. Antes y después dan los mismos 14.305 eventos, salvo el `SELECT` del import
  de la tarjeta, que pedía `id, status` y usaba solo el id.
- **Las copias siguen en 18:** la métrica agrupa por nombre, y el grupo `load` es override porque `BinanceC2cApi`
  hereda de `BinanceC2c`. Lo que baja este paso son líneas.

**1b hecho el 2026-12-02 (`bae12e9`).** `_tabla_con_scroll` arma el Treeview con su scroll, encabezados, alineación y colores
por tag. La usan `_TxnTable`, `_CoverageTable`, `_CommitmentsTable`, `_FlowTable` y la vista previa de reglas de
`_CategoryEditPopup`, y los colores de cada tabla quedan en su constante `TAGS`. Contra su commit padre: −43 líneas,
copias de 18 a 17. La duplicación exacta sigue en 303 porque cuenta funciones enteras idénticas, y los `_build`
diferían en los tags y la alineación: eran casi copia.

- **`FinancePanel._build` no era copia:** arma el panel entero (barra, chips, KPI, notebook). El "×5" de la tabla
  contaba clases con ese nombre; la quinta copia real era la vista previa de reglas, que no se llama `_build`.
- **Cómo se verificó:** una huella de cada tabla, instanciada en una ventana oculta y cargada con filas inventadas:
  jerarquía de widgets con su `pack`, columnas, encabezados, anchos, alineación, tags con su color, filas y
  bindings. Las 5 son idénticas antes y después. Lo único que cambia entre corridas es el nombre del callback de Tcl
  (`<id()>yview`), que se normaliza.

**1c hecho el 2026-12-02 (`826e053`).** `_centrar` (`Class_Finance.py`) y `disable_mousewheel` (`Class_customer.py`)
pasan a funciones de módulo, y el `obtener_resumen` de `AnalisisCrypto` y `AnalisisStock` sube a `AnalisisBase`.
Contra su commit padre: −33 líneas, copias de 17 a 14. La duplicación exacta sigue en 303: `_center` y
`disable_mousewheel` tienen menos de 8 líneas, y los dos `obtener_resumen` diferían en el docstring.

- **El `obtener_resumen` de `AnalisisFCI` no era copia:** convierte con `factor_cambio`, devuelve la divisa y carga
  los lotes si faltan. Queda como override.
- **Cómo se verificó:** una huella con el resumen de los 3 análisis, sin lotes y con lotes en USD y en ARS, y la
  posición de los 2 popups en una ventana fija. Idéntica antes y después.

**1d hecho el 2026-12-02 (`e26cbfe`).** El `_initialize_socket` de `BinanceStreamClient` y `BinanceWSApiClient`, que
marca el hilo del socket como daemon antes de `start()`, pasa a la clase `_SocketDaemon` (`Class_ApiBinnace.py`),
primera en las bases de las dos. Contra su commit padre: 0 líneas, porque el docstring de la clase nueva ocupa lo que
se sacó, y copias de 14 a 13.

- **Cómo se verificó:** una huella con el socket de la librería reemplazado por uno falso, en PRODUCTION y TESTNET:
  el hilo es daemon al arrancar, con la misma URL y los mismos callbacks. En la app, el stream conectó.
- **Pendiente:** la prueba de reconexión, que pide cortar internet unos segundos y ver `counter=2` en el log. El
  mensaje del commit dice "probado en la app", pero en ese momento solo se había probado la conexión.

**1e hecho el 2026-12-02 (`9dc3d8a`).** Sell y Buy heredan de `_ModeloOportunidades` (`Class_IA_modelos.py`), que
tiene lo común: carga, entrenamiento, aplanado, predicción y métricas. Cada subclase declara solo lo propio, en
atributos de clase (`TIPO`, `SUBTIPO`, `SCALAR_FEATURES`, `COLS_OBLIGATORIAS`) y en `_features_externas`, que
devuelve el sentimiento en Sell y el Consenso en Buy. `enriquecer_con_sentimiento` desaparece: el botón Entrenar de
`Class_SystemStatus` usa `enriquecer_con_features` con `modelo.COLS_SENTIMIENTO`. Contra su commit padre: −416
líneas, copias de 13 a 4.

- **Cómo se verificó:** sobre una copia congelada de los CSV, con los `.pkl` reales y sin reentrenar, las
  predicciones de Sell y de Buy son idénticas antes y después. Única diferencia: Sell ya no arma las 60 columnas de
  niveles de Fibonacci que ningún modelo usaba.
- **Las copias bajan a 4 y no a 3:** `_features_externas` es el hook de las dos subclases, y la métrica lo cuenta como
  casi copia (0,86) porque son hermanas y ninguna hereda de la otra. Es un falso positivo.
- **Arreglo que salió del paso (`0ad92d7`): la confianza de Buy era la probabilidad de esperar.**
  `predecir_oportunidades` tomaba la columna 1 de `predict_proba`, y sklearn ordena `classes_` alfabéticamente: en
  Sell (`hold`, `sell`) la columna 1 es `sell`, pero en Buy (`buy`, `wait`) es `wait`. Ahora toma la columna de
  `classes_.index(TIPO)`.
  - Medido sobre los mismos CSV: Sell sin cambio, y en Buy cada fila da 1 − la confianza anterior. Con los umbrales
    por defecto, de 15 filas, 9 pasan de descartar a `buy` y 1 de `buy` a descartar.
  - Estaba invertido desde `e822594` (2026-01-20). Las métricas de entrenamiento estaban bien: `roc_auc_score` toma
    `classes_[1]` como positiva. Detalle en [[ref-modelos-ia]].
- **Arreglo de la misma sesión, fuera del refactor (`82f6af1`):** una posición vendida seguía en Sell IA y en
  Telegram (caso RELX). El riesgo que dejaba abierto, una SELL de Stock sin posición que la cubra, lo cerró
  `862a8fc` el 2026-12-05. Detalle en [[ref-oportunidades]].

**1f hecho el 2026-12-02 (`8ccdbe1`).** El `_call_claude` de `AgentManager` y el de `ClassAgenteIA` pasan a
`call_claude` (`Modulos_Utilitarios.py`), que recibe el logger de quien llama. El texto del log pasa de
`_call_claude(` a `call_claude(`. Contra su commit padre: −15 líneas, copias de 4 a 3.

- **`_load_params` queda:** es una línea sobre `load_vehiculo_params` en cada clase, y unificarla no ahorra nada.
- **Cómo se verificó, sin llamar a la API:** con `requests.post` falso, las dos copias viejas y la nueva dan la
  misma salida, el mismo POST, el mismo `track_claude_usage` y el mismo log en 72 casos (9 respuestas, 4 formas de
  llamar y 2 loggers). El AST de los 3 llamadores (`_claude_preservation_eval`, `_claude_ia_eval` y
  `_gains_capture_claude_eval`) es idéntico salvo la llamada.

**Estado de la Fase 1 al 2026-12-02: los 7 pasos están hechos y las metas no se alcanzaron.** Las copias bajaron de
21 a 3 y la duplicación exacta, de 339 a 270 líneas.

- **Quedan 3 copias:**
  - `_load_params` (`AgentManager`, `ClassAgenteIA`): a propósito, ver el 1f.
  - `_features_externas` (Sell, Buy): falso positivo de la métrica, ver el 1e.
  - `_parse_date` ×3 (`BbvaArCuenta`, `SantanderAr` y `CitibankUs`, en `Class_Finance.py`), casi copia al 0,96. Estaba
    en la línea base y ningún paso lo tomó: era el nombre que le faltaba a la tabla para llegar a 21. **Hecho el
    2026-12-04 como paso 1g (`2091a90`, −6 líneas).** La copia real eran BBVA cuenta (`DD/MM`) y Citi (`MM/DD`): pasan
    a `parse_date_sin_anio(text, cierre_anio, cierre_mes, mes_primero)`. BBVA cuenta deja `_parse_date` como envoltorio
    porque `_load_seccion_unica` recibe un callable de un argumento; Santander (`DD/MM/YY`) solo compartía el nombre y
    no se tocó. Verificado con 720.504 combinaciones contra el código anterior y las huellas de parsers (98 PDFs) y de
    `load` (58 PDFs), idénticas. Medido en `f823b5b`: quedan las 2 copias de arriba, como se esperaba.
- **Quedan 270 líneas de duplicación exacta:**
  - 252 son de IB: `Class_ApiIBrks` contra `Class_Ibrks` (`market_data`, `_prepare_arguments_list`, `modify_order`,
    `place_orders` y 6 más), y `_data_ratings` contra `_data_events` dentro de `Class_Ibrks`. Van con el BACKLOG 58.
    **Hecho el 2026-12-07 con el 58 (`6921084` y `718c919`).** `Class_ApiIBrks.IB` queda como única clase: toma de
    la base los 5 métodos que la app usaba y `Class_Ibrks.py` y `clientportal.py` se borran. Los métodos de
    fundamentals de la base no se rescatan: contra el gateway autenticado, `iserver/fundamentals` contesta 400 y
    `fundamentals/landing` y `tws.proxy/fundamentals` contestan 404. Medido sin guardar en `718c919`: 0 líneas
    duplicadas.
  - 18 son dos funciones anidadas copiadas dentro de su archivo, 9 líneas cada una: `seleccionar_item`
    (`Class_customer.py`) y `_safe_date` (`Class_Screener.py`). La métrica de copias no las ve porque mira métodos.
    **Hecho el 2026-12-04 como paso 1h (`f823b5b`, −26 líneas).** La copia de `seleccionar_item` en
    `oportunidad_mejorar_buyDividends` estaba muerta: la tabla es un `CustomTreeview` sin doble clic desde antes del
    inicio del historial, así que se borró. `_safe_date` y `_safe_float`, copiado igual al lado con 6 líneas, pasan a
    funciones de módulo que usan `sync_market` y `cleanup_market`. Verificado por AST contra HEAD. Medido en
    `f823b5b`: quedan 252 líneas, todas de IB, como se esperaba.
- **Fuera de las dos métricas:** `Chatbot.obtener_dataframe_entrenamiento_IA` (`Class_DashBot.py`), que arma el
  dataset del botón Entrenar, aplana los indicadores con código propio, una tercera forma además de
  `aplanar_datos_tecnicos`. Tiene otro nombre y otro cuerpo, así que ninguna métrica lo cuenta.

### Fase 1-bis — Código muerto

Se llamaba "Fase 1b" y chocaba con el paso 1b de la Fase 1; renombrada el 2026-12-02.


1. Los 78 candidatos se cruzan con `vulture --min-confidence 60` sobre todo AppOO.
2. Se busca cada nombre en `AppTest/` y en los llamados por nombre: callbacks de Tk, `getattr`, `register_threads`
   y `@wait_rate`.
3. Hallazgos ya confirmados con la W48, que no son del worktree:
   - **`umbral_observacion`** (`Class_DashBot.py:3714` y `:4013`): el parámetro llega desde la config del modelo
     (`SellumbralObserv`, `BuyumbralObserv`, `umbralObserv`), pero la banda de observación está comentada en los
     dos evaluadores. La cadena entera está muerta, junto con la rama `umbral_max` de `filtrar_por_confianza`.
     **Borrada el 2026-11-29.** El `umbral_observacion` de `Class_IA_modelos.py` sigue vivo: clasifica la
     predicción en `observacion` o `descartar` ([[ref-modelos-ia]]).
   - **`parser` y `MonthLocator`** (`Modulos_python.py:65` y `:111`): ningún módulo los usa, tampoco
     `Batch_reproceso_insert_performan.py`, que importa con `*`. **Borrados el 2026-11-29.**
   - **`self.umbral`** (`Class_DashBot.py`, `Chatbot.__init__`): se asigna y nadie lo lee. Junto con él, la lectura
     de `modelo_sellv01` que lo alimenta. Lo decide el usuario.
   - **`ev`** (`Class_gestion.py:917` y `:928`): falso positivo. Es el evento que Tk pasa al callback.
   - **`run_entraminetoSell`, `run_entrenamientoBuy` y el `__main__`** (`Class_IA_modelos.py`): los dos métodos solo
     los llama el `__main__`. El botón Entrenar arma el dataset por otro camino (`obtener_dataframe_entrenamiento_IA`
     y `entrenar_modelo`). Salió del 1e. **Borrados el 2026-12-05 como paso 1i (`fb319e8`).** Con ellos quedaron sin
     uso, y se borraron en el mismo commit, `convertir_dataset_entrenamiento` y el `CAMPOS_DETALLE` de las tres
     clases, que solo leía ese método.
   - **`self.feature_names`** (`Class_IA_modelos.py`, `entrenar_modelo`): se asigna y nadie lo lee. La predicción usa
     el `feature_names_in_` del modelo. **Borrado en el mismo paso 1i.** Los cuatro: −59 líneas, AST idéntico a HEAD
     menos lo borrado.
4. La lista confirmada va a § 3. **El usuario decide qué se borra.** Se borra por archivo, un commit cada uno.
5. Si una columna de BD queda sin uso, se marca muerta en su comentario y se propone el `DROP`, que ejecuta el
   usuario.

### Fase 2 — Instalar graphify

Va después de la Fase 1: con las copias unificadas, el grafo no muestra conexiones falsas.

**Cambiado el 2026-12-01: corrió antes de la Fase 1, por decisión del usuario.** Las 21 copias están en los
parsers de Finanzas, los modelos IA, el stream de Binance y `_call_claude`, fuera de los cortes que se buscaban;
la única que toca un gigante es `disable_mousewheel` (`CustomTreeview` y `WidgetVehiculo`). Re-correr después de la
Fase 1 cuesta un minuto.

| # | Condición | Por qué |
|---|---|---|
| 1 | Verificar el repo canónico, la licencia y que el paquete `graphifyy` de PyPI salga de ese repo. Si no cierra, no se instala | Hay dos repos con el nombre, y un nombre con doble "y" es terreno de typosquatting |
| 2 | Entorno propio, `uv tool install graphifyy`. Nunca en el `.venv` de la app | No mezclar dependencias con la app que opera |
| 3 | La entrada es una carpeta de staging fuera de los repos, con la copia de `git ls-files "*.py"` de AppOO. Nunca la carpeta AppOO | `AppOO/Doc/` es `20-Proyecto/`: graphify manda los `.md` a la API de Claude. `10-Memoria/` nunca entra |
| 4 | La salida (`graphify-out/`) queda fuera de los repos | MyPython y el vault son públicos |
| 5 | Sin el bloque que propone para `~/.claude/CLAUDE.md`, sin `graphify hook install` y sin `--watch` | El `CLAUDE.md` global es solo convenciones de código, y nada corre en background sin pedirlo |
| 6 | Solo código: el AST se arma local con tree-sitter, sin API. Si con solo `.py` pide clave de API, se corta | Sin costo y sin datos afuera |
| 7 | El MCP (`--mcp`) no entra en este paso | Se decide después de ver si sirve |
| 8 | La instalación y la primera corrida las ejecuta el usuario, con los comandos que entrega Claude | Autonomía del usuario |

**Criterio de utilidad:** el `GRAPH_REPORT.md` tiene que decir algo que § 1 no dice: comunidades dentro de
`Modulos_Mysql.py`, `Class_customer.py` y `DashMain.py` que sirvan de corte. Si solo repite que son grandes, se
desinstala (`uv tool uninstall graphifyy`), se borra la salida y la fase se cierra así.

**Re-corridas:** `python AppTest/graphify_refresh.py`, que Claude corre como primer paso cada vez que va a usar
el grafo (un refactor o un análisis de impacto). Arma la copia con `git archive` del último commit que tocó los
`.py` de AppOO en la carpeta temporal de Windows, corre `extract --code-only --force` y `cluster-only --no-label`
sin claves de API en el entorno y la borra al terminar, aunque graphify falle: no queda ninguna copia del programa
y un archivo movido no puede quedar en el grafo. `GRAPHIFY_OUT` deja la salida fuera de la copia, en
`Documents\graphify-appoo\graphify-out`. Cada comunidad lleva el nombre del `.py` que más nodos le aporta, más el
segundo si aporta el 20 % y su nodo de más grado si el nombre se repite (`Class_customer.py · DataHub`). Lo arma el
script en `.graphify_labels.json`, sin LLM, y una segunda pasada de `cluster-only` lo pasa al reporte y al html;
`GRAPHIFY_NO_BACKUP=1` evita la copia por fecha que graphify haría en cada corrida. Sella la salida con ese commit
en `graphify-out/.appoo_commit`: si no cambió, no corre nada (`--forzar` lo salta). Lo sin comitear no entra, y el
script avisa cuántos `.py` quedaron afuera. Tarda unos 30 segundos. Sin hook ni `--watch`: la condición 5 sigue.

#### Resultado — 2026-12-01

**Pasa el criterio, en parte.** Las ocho condiciones se cumplieron:

- versión 0.9.124, instalada con `uv tool` (la 0.9.28 estaba instalada desde el 2026-07-27);
- staging en `%USERPROFILE%\graphify-appoo`, armado con `git archive` de `6438a29`: 61 `.py`, sin `AppTest/`;
- `graphify extract --code-only` y `graphify cluster-only --no-label`, con `OPENAI_API_KEY` vacía en la sesión;
- costo de tokens 0.

El paquete no tiene telemetría. El aviso de Graphify Cloud es solo un `print`, y la red se usa únicamente en
`llm.py` y en `add <url>`.

Grafo: 3.612 nodos, 7.617 aristas (91 % del AST, 9 % inferidas) y 200 comunidades, sin ciclos de import.

**El `GRAPH_REPORT.md` solo no alcanza.** Con `--no-label` las comunidades se llaman "Community N", y el reporte
lista sus miembros sin decir de qué archivo ni de qué clase son. Los cortes salen de cruzar `graph.json` con los
rangos de cada clase (`ast`): para cada clase, en cuántas comunidades caen sus métodos.

| Archivo | Lo que el grafo agrega | Corte que sugiere |
|---|---|---|
| `DashMain.py` | `DatosVehivulo` (54 métodos) no tiene centro: su comunidad mayor tiene el 16 %. Se reparte por broker: Binance (saldos, préstamos y trades: `api_vehiculo_binance`, `trader_binance`), IB (`api_vehiculo_iteractive`, `procesa_stock`, `on_message_IBrks_websocket`, `schedule_ib_offline_sync`) y el arranque de los streams (`conector_api_vehiclo`, `_watchdog`) | `DatosVehivulo` por broker. Es el principio broker-agnóstico del `CLAUDE.md` |
| `DashMain.py` | En `DashMain`, la ventana de órdenes activas (`car_ordenes_activas`, 940 líneas) es una comunidad de 31 nodos, casi sin vínculos con el resto | La ventana a su propio módulo |
| `Modulos_Mysql.py` | Las comunidades siguen a sus 9 clases, que § 1 ya daba como corte. Lo nuevo: `RepositorioOportunidadesBuySell` (73 métodos) carga dos dominios ajenos, el libro (`insert_booktrading`, `get_hash_booktrading`, `update_codigo_sell`: 16) y `order_trader` (`sync_orders_from_ib`, `append_order_audit_log`: 7). `MarketScreen` (75) carga el 13F (`bulk_upsert_fund_holdings`, `get_cusip_map`: 9, junto con `edgar_13f.py`) | Una clase por archivo, y el libro y `order_trader` fuera de Oportunidades |
| `Class_customer.py` | Poco: sus 10 clases ya son cohesivas (`MyOrders` 92 %; `MyWebsocket`, `MyMessageBox` y `ProgressBar` 100 %). `TickerInfo` (31 métodos) se reparte en 11 comunidades | Una clase por archivo |

**Reservas.** Las comunidades salen de un algoritmo sobre el AST. Las funciones anidadas cuentan como nodos y el
9 % de aristas inferidas no está verificado. Antes de proponer cada corte, se lee el código.

**Se queda instalado**, sin MCP (condición 7). La salida sigue en `Documents\graphify-appoo\graphify-out`, fuera
de los repos: hasta el 2026-12-05 estaba en `%USERPROFILE%\graphify-appoo`, al lado de una copia permanente de los
`.py` que se retiró ese día (versión 1.23).

### Fase 3 — Partir los gigantes

- Con las comunidades de graphify y la línea base, se hace **una propuesta por archivo**. Empieza
  `Modulos_Mysql.py` (9.692 líneas): es la capa de BD y ya está separada en clases por dominio.
- **Cada partición es su propio diseño, con su ítem de BACKLOG.** Mueve imports en toda la app, pero no cambia el
  comportamiento.

#### `Modulos_Mysql.py` — BACKLOG 121

Decidido el 2026-12-05:

- **Una clase por archivo, `Mysql_<dominio>.py`, movida tal cual.** `BDsystem` se queda en `Modulos_Mysql.py`: es
  la base de todas. Cada archivo nuevo la importa y hereda de ella; la configuración y el pool siguen siendo uno solo
  porque son atributos de la clase.
- **Import directo, sin reexportar.** Cada importador pasa a `from Mysql_X import Clase`. Un import viejo falla al
  arrancar en vez de quedar escondido.
- **El logger es el mismo:** cada archivo nuevo usa `logging.getLogger("Mysql")`, así que el panel Debugging no
  cambia.
- **Segundo corte, aparte:** el libro y `order_trader` fuera de `RepositorioOportunidadesBuySell`, y el 13F fuera de
  `MarketScreen` (§ Fase 2, Resultado). Se diseñó con graphify corrido de nuevo después del 3c: «Segundo corte»,
  abajo.

| Paso | Commit | Clases | Archivo nuevo |
|---|---|---|---|
| 3a | `b599d7a` | `IPerformance`, `DiariaCNV`, `EstrategiaInversion`, `FinanceScreen`, `IaTraceScreen` | `Mysql_Performance.py`, `Mysql_DiariaCNV.py`, `Mysql_Estrategia.py`, `Mysql_Finanzas.py`, `Mysql_IaTrace.py` |
| 3b | `8cfb93f` | `MarketScreen`, `_COLS_HISTORIA_EMPRESA` | `Mysql_Market.py` |
| 3c | `746b697` | `PlanInversion`, `RepositorioOportunidadesBuySell`, que hereda de ella | `Mysql_Inversion.py`, `Mysql_Oportunidades.py` |

**Cómo se verifica cada paso:**

- el AST de cada clase movida es idéntico al de HEAD;
- `Modulos_Mysql.py` es HEAD sin esas clases;
- ningún archivo importa una clase movida desde `Modulos_Mysql`, y ningún nombre global queda sin definir;
- `py_compile` y el import real pasan.

**3a:** `Modulos_Mysql.py` pasa de 9.746 a 7.462 líneas. Del import solo salen `read_json_tmp` y `write_json_tmp`,
que usaba únicamente `IPerformance`. Los scripts de `AppTest/` se actualizaron en local, porque la carpeta no se
versiona. La app arranca con el 3a.

**3b:** `Modulos_Mysql.py` pasa de 7.462 a 5.314 líneas y `Mysql_Market.py` queda con 2.154. El import de
`Modulos_Mysql.py` no cambia: todo lo que usaba `MarketScreen` lo siguen usando las clases que quedan. Fuera del
archivo cambian solo líneas de import, en 19 archivos de la app y 32 scripts de `AppTest/`, y `CLAUDE.md`, que
ubica `_COLS_HISTORIA_EMPRESA`. La app arranca con el 3b.

**3c:** `Modulos_Mysql.py` pasa de 5.314 a 872 líneas y queda solo con `BDsystem`; `Mysql_Inversion.py` queda con
1.457 y `Mysql_Oportunidades.py` con 2.982. `RepositorioOportunidadesBuySell` hereda de `PlanInversion`, así que
`Mysql_Oportunidades.py` la importa de `Mysql_Inversion.py`. Del import de `Modulos_Mysql.py` salen `pd`, `yf`,
`datetime`, `math`, `time`, `timedelta`, `hashlib`, `traceback` y la línea de `Modulos_Utilitarios`: solo los usaban
estas dos clases. `np` y `Error` ya estaban sin uso antes de la Fase 3 y no se tocan. Fuera del archivo cambian solo
líneas de import, en 19 archivos de la app y 26 scripts de `AppTest/`, y `export_hijo.bat` copia los dos archivos
nuevos a `setup_hijo\`. La app arranca con el 3c.

**Segundo corte — decidido el 2026-12-05,** con graphify corrido de nuevo después del 3c: 69 archivos, 3.596
nodos, 7.634 aristas y 196 comunidades. Los dos nodos con más aristas siguen siendo `MarketScreen` (165) y
`RepositorioOportunidadesBuySell` (112).

- **El 13F sale con instancia directa:** `Fondos13F` en `Mysql_13F.py`, y cada consumidor la instancia.
  `MarketScreen` y `Fondos13F` no guardan estado, así que `Fondos13F().metodo()` en línea es seguro.
- **El libro y `order_trader` salen por herencia:** `BookTrading(PlanInversion)` en `Mysql_BookTrading.py`,
  `OrderTrader(BDsystem)` en `Mysql_OrderTrader.py` y `RepositorioOportunidadesBuySell(OrderTrader, BookTrading)`.
  Los 107 llamadores no cambian: los caminos de órdenes de `Class_DashBot.py` y `DashMain.py` tocan órdenes reales.
- **Los métodos sin llamadores se borran en el commit de su dominio:** 4 en el 13F y `min_fec_booktrading` en el
  libro.
- **Cómo se verifica:** cada método movido y cada método que queda en la clase de origen es byte a byte el de HEAD,
  ninguna llamada a un método movido queda sobre la clase vieja y ningún nombre global queda sin definir.

| Paso | Commit | Qué sale | Archivo nuevo |
|---|---|---|---|
| 1 | `7311bff` | 17 métodos del 13F (`funds`, `fund_filings`, `fund_holdings`, `market.cusip`), de `MarketScreen` a `Fondos13F` | `Mysql_13F.py` |
| 2 | `25f1cae` | 23 métodos del libro (`booktrading`, `split`, `ib_flex_trades`), de `RepositorioOportunidadesBuySell` a `BookTrading` | `Mysql_BookTrading.py` |
| 3 | `307a697` | 19 métodos de órdenes (`order_trader`, `symbol_decision_history`), de `RepositorioOportunidadesBuySell` a `OrderTrader` | `Mysql_OrderTrader.py` |

**Paso 1:** `Mysql_Market.py` pasa de 2.154 a 1.448 líneas y `Mysql_13F.py` queda con 589. Se borran
`update_fund_cik`, `load_top_funds_with_cik`, `save_fund_filing` y `upsert_fund_holding`, que no tenían llamadores,
y `time` sale del import de `Mysql_Market.py`: solo lo usaban ellos. Fuera de los dos archivos cambian el import, la
instancia y las llamadas en 5 archivos de la app y 8 scripts de `AppTest/`, y el docstring de `historia_13f`
(`edgar_13f.py`), que citaba `MarketScreen.load_historia_13f`. La app arranca con el paso 1.

**Paso 2:** `Mysql_Oportunidades.py` pasa de 2.982 a 1.370 líneas y `Mysql_BookTrading.py` queda con 1.609.
`RepositorioOportunidadesBuySell` hereda de `BookTrading`, y `BookTrading` de `PlanInversion`, de donde el libro
toma `update_otros_activos`, `insert_split`, `select_split`, `check_lotes_vs_position` y `_TOL_LOTES`.
`BookTrading` lleva un `__init__` propio, copia del del repo, con el mismo logger `RepositorioOportunidades` que
registra `Class_debugging`; instanciada sola usaría el `_conectar` de `PlanInversion`. Se borra
`min_fec_booktrading`, que no tenía llamadores, y `pd`, `yf` y `traceback` salen del import de
`Mysql_Oportunidades.py`. Fuera de los dos archivos cambian el comentario del logger en `Class_debugging.py` y
`export_hijo.bat`, que copia `Mysql_BookTrading.py` a `setup_hijo\`. La app arranca con el paso 2.

**Paso 3:** `Mysql_Oportunidades.py` pasa de 1.370 a 514 líneas y `Mysql_OrderTrader.py` queda con 878.
`RepositorioOportunidadesBuySell` hereda de `(OrderTrader, BookTrading)` y conserva su `__init__` y su
`_conectar`, que la MRO resuelve primero. `OrderTrader` lleva los suyos, como el resto de las clases `Mysql_*`;
sus métodos no usan el logger del repo, así que su `__init__` guarda solo `display`. No se borra nada, porque los
19 métodos tienen llamadores, e `is_none`, `time` y `timedelta` salen del import de `Mysql_Oportunidades.py`.
Fuera de los dos archivos no cambia nada: `Class_debugging.py` no registra un logger nuevo, y `export_hijo.bat` no
copia `Mysql_OrderTrader.py` porque la versión hijo está en pausa ([[ref-instalacion-hijo]] § "Pausada el
2026-12-05 — cómo retomar"). La app arranca con el paso 3, y con él se cierra el segundo corte.

---

## 3. Seguimiento

**La serie vive en `app_metrics`**, una fila por commit medido que cambió algún número. Al cerrar cada paso se mide su commit y se agrega
la fila de hito acá abajo.

**Serie previa, cargada desde git.** Arranca en octubre de 2025: antes, `AppOO/` no tenía `.py`. Hasta el
2026-04-04 sale de la rama `Appoo` y después de `main`. Se mide el último commit de cada mes más los de las corridas
semanales viejas (W12, W13, W19, W24 y W28). Cargada el 2026-11-29: 20 commits, de `b652ffd` (2025-10-25) a
`63ccc3f`. El único error de lectura es `tempCodeRunnerFile.py` en `b652ffd`, versionado ese día y sin parsear.

Lo que muestra, de octubre de 2025 a la línea base: las líneas se multiplican por 3,2 (24.581 → 78.640), radon
promedio sube de 4,16 a 6,13, las funciones F pasan de 0 a 13 y vulture funciones de 86 a 145. La duplicación exacta
tocó su pico en julio y agosto (421 líneas) y bajó a 339.

```sql
SELECT LEFT(commit_sha, 7) AS commit_sha, fecha_codigo, archivos, lineas, funciones, func_100, cc_promedio,
       cc_d, cc_e, cc_f, dup_lineas, rep_copia, rep_casi, vulture_funciones, vulture_total
FROM app_metrics
ORDER BY fecha_codigo;
```

**Hitos desde la línea base:**

| Fecha | Hito | Commit | Archivos | Líneas | Funciones | > 100 lín | D / E / F | Dup. exacta (lín) | Copias (de 21) | vulture funciones |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026-11-29 | Línea base | `63ccc3f` | 60 | 78.640 | 2.254 | 182 | 44 / 11 / 13 | 339 | 21 | 145 |
| 2026-12-01 | Fase 1a | `159493f` | 61 | 79.036 | 2.273 | 182 | 45 / 11 / 13 | 303 | 18 | 145 |
| 2026-12-02 | Fase 1a2 | `cbb541e` | 61 | 78.926 | 2.275 | 182 | 45 / 11 / 13 | 303 | 18 | 145 |
| 2026-12-02 | Fase 1b | `bae12e9` | 61 | 78.886 | 2.272 | 182 | 45 / 11 / 13 | 303 | 17 | 145 |
| 2026-12-02 | Fase 1c | `826e053` | 61 | 78.853 | 2.269 | 182 | 45 / 11 / 13 | 303 | 14 | 145 |
| 2026-12-02 | Fase 1d | `e26cbfe` | 61 | 78.853 | 2.268 | 182 | 45 / 11 / 13 | 303 | 13 | 145 |
| 2026-12-02 | Fase 1e + 1f | `8ccdbe1` | 61 | 78.437 | 2.255 | 183 | 45 / 11 / 13 | 270 | 3 | 145 |
| 2026-12-04 | Fase 1g + 1h | `f823b5b` | 61 | 78.405 | 2.252 | 183 | 45 / 11 / 13 | 252 | 2 | 145 |
| 2026-12-05 | Fase 1i, Fase 3 y segundo corte | `307a697` | 72 | 78.333 | 2.250 | 183 | 45 / 11 / 13 | 252 | 2 | 139 |
| 2026-12-07 | BACKLOG 58 (IB) | `718c919` | 70 | 76.649 | 2.185 | 182 | 45 / 11 / 13 | 0 | 2 | 98 |

La fila de `8ccdbe1` mide juntos el 1e (`9dc3d8a`), los dos arreglos (`0ad92d7` y `82f6af1`, +15 líneas) y el 1f.

La fila de `f823b5b` mide juntos el 1g (`2091a90`) y el 1h, y da lo esperado: 2 copias y 252 líneas duplicadas,
todas de IB. La de `307a697` mide juntos el 1i (`fb319e8`), la Fase 3 (`b599d7a`, `8cfb93f` y `746b697`) y los
tres pasos del segundo corte (`7311bff`, `25f1cae` y `307a697`). Los 11 archivos nuevos son la partición, que no
mueve la complejidad ni la duplicación porque mueve los métodos tal cual. Las líneas y vulture funciones bajan por
lo que se borró: el código muerto del 1i y los 5 métodos sin llamadores del segundo corte.

La fila de `718c919` se midió con `--sin-guardar`, así que no está en `app_metrics`. Mide juntos el BACKLOG 58
(`6921084` y `718c919`) y los 15 commits de otros frentes que hubo desde `307a697`. La duplicación exacta llega a 0
y vulture funciones baja de 139 a 98 por la base de IB, que se borró entera.

**Metas:**

- Copias: 0, sin contar los overrides de `IB`, que van al BACKLOG 58. Los overrides ya no existen desde el
  2026-12-07: `IB` no hereda.
- Duplicación exacta: 0 líneas. **Cumplida en `718c919`.**
- Funciones F: menos de 13, sin tocar Preservation ni GainsCapture.
- Líneas: sin meta propia. Bajan como consecuencia.

---

## Historial

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0 | 2026-11-29 | Creación: línea base, fases 0 a 3 y seguimiento. BACKLOG 118 |
| 1.1 | 2026-11-29 | La corrida W48 de `weekly_report.py` confirma que el worktree duplica el conteo y que vulture con 80 no ve métodos. Primeros hallazgos de código muerto en la Fase 1b |
| 1.2 | 2026-11-29 | Fase 0 implementada, con otro enfoque que el de la 1.0: `weekly_report.py` no extiende los reportes JSON, guarda una fila por commit en `app_metrics` y mide con `git archive`, no con `git ls-files`. La serie previa de § 3 deja de ser la tabla de los JSON (medían la carpeta) y se carga midiendo los commits desde octubre de 2025. La línea base pasa a 78.640 líneas, la medida exacta de `63ccc3f`, y la columna "Muertos (cand.)" pasa a vulture funciones |
| 1.3 | 2026-11-29 | `weekly_report.py` pasa a `AppOO/metricas_codigo.py` y `CodeAnalysis/` se elimina. `Agente_MetricasCodigo` mide una vez por mes (no bajo AppOO.exe) y la pestaña Código del System muestra la serie. Una medición sin variación contra la anterior no se guarda |
| 1.4 | 2026-12-01 | Fase 2 ejecutada antes de la Fase 1, por decisión del usuario. graphify 0.9.124 pasa el criterio en parte: cortes en `DashMain.py` (`DatosVehivulo` por broker, la ventana de órdenes activas) y en `Modulos_Mysql.py` (libro y `order_trader` fuera de `RepositorioOportunidadesBuySell`). En `Class_customer.py` no agrega nada |
| 1.5 | 2026-12-01 | Fase 1a hecha (`159493f`): duplicación exacta 339 → 303, copias 21 → 18. Los archivos, las líneas y el radon D de la fila de hito suben por los commits entre la línea base y la 1a, no por la 1a. `load` queda abierto como posible paso nuevo |
| 1.6 | 2026-12-02 | `load` entra a la Fase 1 como paso 1a2, por decisión del usuario, y queda hecho (`cbb541e`): −110 líneas, copias sin cambio porque la métrica cuenta `load` como override |
| 1.7 | 2026-12-02 | Fase 1b hecha (`bae12e9`): las 5 tablas Treeview de Finanzas comparten `_tabla_con_scroll`, copias 18 → 17. `FinancePanel._build` no era copia. Se verifica con una huella del contenido de cada tabla en lugar de capturas. La fila de hito marca −40 líneas contra la 1a2 porque incluye el `+3` de `8b4e7e5` (CNV). La sección "Fase 1b — Código muerto" pasa a "Fase 1-bis" |
| 1.8 | 2026-12-02 | Fase 1c hecha (`826e053`): `_centrar` y `disable_mousewheel` pasan a funciones de módulo y `obtener_resumen` sube a `AnalisisBase`, copias 17 → 14. El de `AnalisisFCI` no era copia y queda como override. Verificado con huella |
| 1.9 | 2026-12-02 | Fase 1d hecha (`e26cbfe`): los dos clientes websocket de Binance comparten `_SocketDaemon`, copias 14 → 13, 0 líneas. Verificado con huella y con la conexión en la app; la prueba de reconexión queda pendiente |
| 1.10 | 2026-12-02 | Fases 1e (`9dc3d8a`) y 1f (`8ccdbe1`) hechas: los modelos Buy y Sell heredan de `_ModeloOportunidades` y `_call_claude` pasa a `call_claude`. Copias 13 → 3, duplicación exacta 303 → 270, −416 líneas. Del 1e salió el arreglo de la confianza de Buy (`0ad92d7`). Estado de la Fase 1: metas no alcanzadas, con lo que queda y por qué. Fase 1-bis: `run_entraminetoSell`, `run_entrenamientoBuy`, el `__main__` y `self.feature_names` |
| 1.11 | 2026-12-04 | Paso 1g hecho (`2091a90`, −6 líneas), por decisión del usuario: `_parse_date` de BBVA cuenta y Citi pasa a `parse_date_sin_anio`; Santander solo compartía el nombre. Verificado con huella. Se esperan 2 copias, falta medir |
| 1.12 | 2026-12-04 | Paso 1h hecho (`f823b5b`, −26 líneas), por decisión del usuario: se borra la copia muerta de `seleccionar_item` y `_safe_date` y `_safe_float` pasan a módulo en `Class_Screener.py`. Se esperan 252 líneas duplicadas, todas de IB, falta medir |
| 1.13 | 2026-12-05 | Paso 1i hecho (`fb319e8`, −59 líneas), por decisión del usuario: se borra el código muerto que dejó el 1e en `Class_IA_modelos.py` (`run_entraminetoSell`, `run_entrenamientoBuy`, el `__main__`, `self.feature_names`) y lo que quedaba sin uso con eso (`convertir_dataset_entrenamiento`, `CAMPOS_DETALLE`). Verificado por AST contra HEAD |
| 1.14 | 2026-12-05 | Fase 3 diseñada para `Modulos_Mysql.py` (BACKLOG 121), por decisión del usuario: una clase por archivo, movida tal cual, import directo y tres commits. Paso 3a hecho (`b599d7a`): las 5 clases chicas salen a su archivo y `Modulos_Mysql.py` pasa de 9.746 a 7.462 líneas. Verificado por AST contra HEAD |
| 1.15 | 2026-12-05 | Paso 3b hecho (`8cfb93f`): `MarketScreen` y `_COLS_HISTORIA_EMPRESA` salen a `Mysql_Market.py` y `Modulos_Mysql.py` pasa de 7.462 a 5.314 líneas. Verificado byte a byte contra HEAD |
| 1.16 | 2026-12-05 | Paso 3c hecho (`746b697`): `PlanInversion` sale a `Mysql_Inversion.py` y `RepositorioOportunidadesBuySell` a `Mysql_Oportunidades.py`; `Modulos_Mysql.py` pasa de 5.314 a 872 líneas y queda solo con `BDsystem`. Verificado byte a byte contra HEAD. La app arranca con el 3c |
| 1.17 | 2026-12-05 | Segundo corte diseñado, por decisión del usuario: el 13F sale con instancia directa, y el libro y `order_trader` por herencia, sin cambiar los llamadores. Paso 1 hecho (`7311bff`): 17 métodos del 13F salen a `Fondos13F` (`Mysql_13F.py`) y se borran 4 sin llamadores; `Mysql_Market.py` pasa de 2.154 a 1.448 líneas. Verificado byte a byte contra HEAD. La app arranca con el paso 1 |
| 1.18 | 2026-12-05 | Paso 2 hecho (`25f1cae`): 23 métodos del libro salen a `BookTrading` (`Mysql_BookTrading.py`) y `RepositorioOportunidadesBuySell` hereda de ella; se borra `min_fec_booktrading`, sin llamadores. `Mysql_Oportunidades.py` pasa de 2.982 a 1.370 líneas. Verificado byte a byte contra HEAD y con la MRO de un import real. La app arranca con el paso 2 |
| 1.19 | 2026-12-05 | Paso 3 hecho (`307a697`): 19 métodos de órdenes salen a `OrderTrader` (`Mysql_OrderTrader.py`) y `RepositorioOportunidadesBuySell` hereda de `(OrderTrader, BookTrading)`; no se borra nada. `Mysql_Oportunidades.py` pasa de 1.370 a 514 líneas. Verificado byte a byte contra HEAD y con la MRO de un import real. La app arranca con el paso 3. Cierra el segundo corte y el BACKLOG 121 |
| 1.20 | 2026-12-05 | Seguimiento: filas de hito de `f823b5b` (1g + 1h: 2 copias y 252 líneas duplicadas, lo esperado) y `307a697` (1i, Fase 3 y segundo corte: 72 archivos, 78.333 líneas, vulture funciones 139) |
| 1.21 | 2026-12-05 | Re-corridas de graphify con `AppTest/graphify_refresh.py`, antes de cada uso y no por horario: el grafo de las 09:30 era de antes del segundo corte. Primera corrida sellada en `307a697`: 72 archivos, 3.601 nodos, 7.631 aristas y 188 comunidades |
| 1.22 | 2026-12-05 | Las comunidades del grafo llevan el nombre de su `.py` dominante en vez de `Community N`: 101 de 188 salen de un solo archivo y 139 tienen un archivo con el 80 % de los nodos. Los nombres los arma `graphify_refresh.py`, sin LLM |
| 1.23 | 2026-12-05 | Sin copia permanente de los `.py`: la copia que lee graphify vive en la carpeta temporal de Windows solo mientras corre el script y se borra al terminar. En `Documents\graphify-appoo` queda solo `graphify-out`. Antes había dos copias (`AppOO` y `AppOO-fase2`) que confundían con el código real |
| 1.24 | 2026-12-07 | BACKLOG 58 hecho (`6921084` y `718c919`): `Class_ApiIBrks.IB` queda como única clase de IB y se borran `Class_Ibrks.py` y `clientportal.py`. Duplicación exacta 252 → 0, meta cumplida. Fila de hito medida sin guardar. Probado en la app con una BUY limit ejecutada |
