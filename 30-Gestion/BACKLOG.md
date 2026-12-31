---
tipo: backlog
tags: [gestion, pendientes]
fuente_de_verdad: true
---

# BACKLOG — AppOO Trading Platform

Historial de versiones al final del archivo.

---

## Pendiente

| # | Módulo | Tarea | Prioridad |
|---|--------|-------|-----------|
| 68 | **Infraestructura/MCP** | Tools MCP bajo demanda + detección de recurrencia — agregar tools específicos en `routes/mcp.js` cuando una consulta se repite. Evitar SQL libre (riesgo Tunnel). **Criterio manual:** si Claude hizo el mismo script externo más de una vez → candidato a tool. **Criterio automático (idea):** loguear queries recurrentes en sesiones de co-work (VS Code + Desktop) → cuando un patrón se repite N veces → sugerir o auto-crear el endpoint. Objetivo: reducir fricción progresivamente sin intervención manual cada vez. | Baja |
| 39 | **BotCrypto/Analytics** | `run_bot_analytics.py`: parsear JSON técnico en `booktrading` (RSI/MACD/ATR/Fibonacci × 3 timeframes diaria/semanal/mensual) de trades cerrados → tabla correlación condición→WR; identificar patrones de entrada ganadores/perdedores para mejorar reglas del scoring | Media |
| 51 | **IA/Investigación** | Revisar agentes financieros que ofrece Claude (Managed Agents API) y evaluar integración al proyecto de inversiones — análisis de portafolio, señales, alertas u otros casos de uso relevantes | Media |
| 52 | **Infraestructura/Agentes** | Panel Agentes — niveles jerárquicos: N1 Datos (MarketScreener, EdgarFunds, FundFilings, 13FHoldings, Sentimiento, YouTubeScanner), N2 Señales (13FScores, InstitucionalScore, ConsensoCache, InterpreteSentimiento, ClasificadorETF, StockBeta), N3 Decisiones (ManagerPreservation, SyncOrders, LtvControl, OrderEodCleanup), N4 Soporte (PriceSync, PerformaValidator, SplitsControl, ExtractosWatcher, AuditPortfolio, ApiCostTracker). Agregar campo `nivel` en `AGENTES_SCHEDULE`, agrupar por nivel en treeview con separador visual, ajustar columnas del panel (ancho + orden). | Media |
| 62 | **Infraestructura/Migración** | Mantenimiento versiones Node.js — definir proceso equivalente a Python: evaluar `nvm-windows` como gestor de versiones, documentar versión mínima requerida por `server-api`, validar PM2 + dependencias npm tras cada upgrade. Ref: [[ref-instalacion]] | Baja |
| 80 | **UI/Style Guide** | **Mover `font_base`/`btn`/`entry` al JSON de `DataHub.colors` en BD** — hoy `Flat.TButton` y el font Segoe UI 9 son constantes en `style_app()` (`Modulos_Utilitarios.py`), no forman parte del JSON configurable de la sesión `DataHub` (ver [[ref-datahub]]). Requiere `UPDATE` sobre esa sesión en producción — evaluar antes de hacerlo. | Baja |
| 81 | **IA/Agente_ClaudeIA** | **Correcciones previas a integrar riesgos/`salida_emergencia` en Capa 4** — bloqueado hasta resolver, tras revisión crítica independiente ([[prompt-revision-opus-riesgos-salida-emergencia]], ver [[debate-2026-08-19-integracion-tabs-datahub]]). (1) **Corregir modelo mental del rollout** — `Agente_ClaudeIA` corre solo en Stock (`Class_DashBot.py:93,100-102,545,570,861,2615`), no hay 3 vehículos entre los que "propagar"; el plan de rollout debe partir de eso. (2) **Verificar ancho real de columna `variablesplan.ditem`/`observaciones`** — hoy truncados a 50 chars en `Modulos_Mysql.py` (`update_variablesplan_item()` líneas 3766-3772, `insert_variablesplan_item()` líneas 3783-3790); insuficiente para un criterio de decisión (~250 tokens máx sumando ambos campos), evaluar subir el límite (posible migración de columna). (3) **Definir el gate ejecutable de `salida_emergencia`** — sobre las columnas `valor`/`unidad` de `variablesplan` (hoy hardcodeadas a `0`/`''` en el insert), no solo como texto en el prompt; debe decidirse antes de tocar `_armar_contexto_ia()`/`_claude_ia_eval()`, con vista a dónde engancha (antes de `_claude_ia_eval()` en Fase 1, antes de `execute_order()` en Fase 3). (4) **Trazabilidad real, no fake** — `gates_ok` hoy es `{}` literal (`Class_DashBot.py:575`); si se agrega, debe ser un campo que el propio modelo declare en el JSON de salida (ej. `riesgos_aplicados`, contrato en líneas 878-880), no algo recalculado en Python post-hoc a partir de lo que se envió al prompt. **Colateral, no bloqueante:** verificar si el callback Telegram `ia_ejecutar\|{trace_id}` (Fase 2 "Voz", `Class_DashBot.py:589`) realmente ejecuta algo o el botón "✅ Ejecutar" no hace nada todavía. | **Alta** |
| 87 | **IA/Dataset** | **La etiqueta del dataset dice "no la ejecuté", no "era mala"** — Métricas al 2026-09-03: **Sell** 121 muestras, accuracy 79%±6; las 71 *rechazadas* promedian ROI 37,5% y $65 de profit contra 43,3% y $102 de las 50 aprobadas — la separación es chica porque `rec=-1` marca lo que el usuario no ejecutó, no una operación perdedora. Ese es el techo del 79% y no lo mueve reentrenar. **Buy** está peor: 84 muestras, accuracy 61%±8, contra un baseline de clase mayoritaria de 51% (43 de 84) — el modelo aporta ~10 puntos con ±8 de desvío, por eso sigue en modo **Etiquetando**. **Nota operativa:** en ambos paneles "Muestras para entrenar" == "Total con decisión" (84 y 121), o sea el modelo ya consumió todo el dataset y reentrenar hoy devuelve el mismo modelo; el entrenamiento es manual, con el botón **Entrenar** del Monitor IA (`obtener_dataframe_entrenamiento_IA` + `entrenar_modelo`), no hay agente. *Corregido el 2026-12-02:* decía `run_entraminetoSell` / `run_entrenamientoBuy`, que nadie llama. **Del 2026-12-02:** la confianza que mostraba Buy era la probabilidad de `wait`, no la de `buy`, desde `176175f` (2026-01-20); la corrige `0f1cb89`. No cambia la accuracy ni el AUC de arriba, que estaban bien; sí las `Confianza` de las filas `buy` guardadas antes, que se leen como 1 − Confianza ([[ref-modelos-ia]] § "Clase base"). **Ruta:** definir una etiqueta con resultado real — cruzar contra `booktrading` el ROI que la operación habría dado — en vez de la decisión del usuario. Se apoya en la herramienta del ítem 83. | Media |
| 90 | **Finanzas/Vehículos** | **Cuadrar el flujo de dinero entre vehículos: distinguir rotación de "salir de apuros"** — El usuario lo planteó el 2026-09-19: *"los FCI no me marcan, lo uso para salir de apuros también... eso es lo que debemos cuadrar, aunque a veces puedo rotar"*. Un retiro de vehículo hoy es ambiguo: **si la plata reaparece en otro vehículo (o en otro fondo del mismo banco) es rotación** y el patrimonio no se mueve; **si no reaparece en ninguno, salió a consumo** — el patrimonio baja y el ahorro de ese mes fue menor de lo que muestra el panel. Es el espejo exacto del interés de margen: usar crédito ya pesa en el objetivo de libertad financiera, **usar el colchón todavía no**. El FCI cumple las dos funciones (inversión y fondo de emergencia) y nada lo distingue. **Etapa 1 — bloqueante: `extractos.depositos`/`retiros` significa cuatro cosas distintas según el vehículo**, así que sumar entre vehículos hoy da un número sin significado. Solo IB registra flujo de dinero real (`Class_DataFrame.py`: `Amount` de `Electronic Fund Transfer` / `Disbursement`); Crypto cuenta **compras y ventas** como depósito/retiro (`Class_gestion.py` `construir_extracto_crypto`, `codigo='O'`/`'C'`); FCI hace lo mismo dividido por `factor_cambio` (`construir_extracto_fci`), mezclando suscripción real con rotación entre fondos; BotCrypto está en **`0.0` fijo** (`construir_extracto_botcrypto`) con el comentario *"realmente no es nuevo capital solo itera sobre el mismo capital"* — o sea el error conceptual ya se detectó y se corrigió **solo ahí**, sin volver a Crypto ni a FCI. Consecuencia medible: una rotación FCI→IB se ve de un solo lado. **Etapa 2 — el cuadre:** emparejar retiro de A contra depósito en B por monto y ventana (mes y mes siguiente, por el lag de acreditación), y lo que no empareja marcarlo como salida a consumo. La contrapartida bancaria ya está en `fin_transactions` como `transfer`, así que el cruce tiene tres puntas, no dos. **Riesgo de doble conteo a descartar primero:** si un rescate de FCI quedó clasificado como **ingreso** en vez de transferencia, infla el ingreso del mes y la tasa de ahorro — el panel diría que ahorró cuando consumió patrimonio. Hay una consulta de verificación entregada (sin correr) en la sesión del 2026-09-19. **Relación con otros pasos:** es la sustancia del paso **1.7** de [[spec-finanzas]] (conciliar inversiones contra el extracto del vehículo) y se apoya en el **1.6** (saldos). **No hay ahorro real medido hoy:** la tasa de ahorro del panel es *"lo que no gasté"* (`fin_transactions`), no *"lo que invertí"*; `extractos.depositos` es el mismo hecho visto del otro lado y el contraste entre ambos es lo que valida el número de libertad financiera. | **Alta** |
| 89 | **Finanzas/Doc** | **Documentar cómo se construye cada vista del panel de Finanzas — hoy los números no se pueden auditar sin leer el código** — El panel muestra cinco vistas (KPIs, Movimientos, Cobertura, Comprometido, Flujo) y ninguna dice de dónde sale su número. **Por qué importa, con dos casos de esta misma sesión (2026-09-19):** (1) el promedio de la vista Flujo divide por **meses con movimiento**, no por meses de calendario —1Y divide por 8— y eso cambia todas las categorías sin que nada en pantalla lo declare; (2) el KPI `Deuda Total` del panel superior **suma margen IB + préstamo Binance**, así que leerlo contra el techo de 7.000 USD (que es solo sobre IB) da un número equivocado — se leyó mal dos veces antes de mirar el código. Un número que el usuario no puede reconstruir no lo puede desafiar. **Qué debe llevar cada vista:** el método que la calcula, la tabla y las columnas de origen, **con qué fecha agrupa** (`_SQL_FECHA` = `COALESCE(billing_date, date)` en casi todas, y la excepción deliberada de `get_coverage()`, que mide cuándo se cargó movimiento real), qué filas entran y cuáles se excluyen y por qué (`category_type`, `expense_class`, `SKIP_MARKERS`, `tracked_since`), el divisor y la ventana, los supuestos numéricos con su valor (`_FLOW_TASA_RETIRO` 4%, `_FREEDOM_RENDIMIENTO_REAL` 5% real, `_FREEDOM_HORIZONTE_CUOTAS` 120 meses, el ×300 del número de libertad financiera) y **qué NO cubre** — el mes en curso queda afuera, el avance del progreso es un techo mientras falte el saldo del préstamo (paso 1.6), y el interés del préstamo Binance no entra al costo de vida porque `extractos.imargen` es solo IB. **Dónde:** sección nueva en `20-Proyecto/spec-finanzas.md`, una subsección por vista, no un doc nuevo (ver [[doc-creation-protocol]]). Lo escrito hasta ahora está repartido en el registro de fases y se lee como historia, no como referencia. **Candidato natural a que parte viva en el panel:** un tooltip o una línea al pie con el divisor y la ventana de la vista activa, por la regla de que una consulta que se mira dos veces termina siendo una vista de la app. | Media |
| 92 | **Stock/Reconcile** | **Tres filas de `booktrading` con identificador fabricado o mal copiado — el reconcile no las puede ver** — Detectadas el 2026-09-21 al cruzar por `exec_id` (ítem cerrado, ver [[ref-ib-reconcile]]). Ninguna es un hecho faltante: son filas cuyo `idtrans` no identifica la ejecución que dicen representar, así que **el cruce por execID las da por buenas y el difuso también** — la cantidad cuadra en las tres. **(a) CIG `sec=9` — la única fila del libro con un `idtrans` inventado.** Es una copia de `sec=8` (14/01/2025, 50 @ 1,72) con una `W` pegada al execID para esquivar la clave única. El hecho real está en Flex: **25/03/2025, 50 @ 1,84** en dos fills de la orden `0065e681.00031072.67e234a0.0003` — `000100df.67e2cb07.01.01` (10 acc) y `000100df.67e2cc9e.01.01` (40 acc), a las 18:45:50 y 20:01:19 hora del libro (Flex va 2h atrás). Fecha y precio falsos; **costo base subestimado en 6,00 USD**, de los cuales **5,18 ya se realizaron** como ganancia declarada de más en las 4 ventas posteriores (2,00 + 1,82 + 0,68 + 0,68) y **0,82 siguen vivos** en el `basico` (2,0811 cuando debería ser 2,0820 sobre 872 acciones). Corregirlo es el procedimiento ENB —borrar `sec=9`, `raw_insert_bt_trade()` de los dos hechos reales, `recalculate_stock_chain()`— y **reescribe cuatro años de la serie por 6 USD**: la decisión de si vale la pena está abierta. **(b) TLRY `sec=23`** (19/04/2024) lleva el execID de `sec=22` (15/04). El correcto está en Flex: `0002258e.662271b9.01.01`. Es un `UPDATE` de una sola columna, no toca cantidades ni la cadena — el más barato de los tres. (Las cantidades del libro son post-split 1:10 contra el pre-split de Flex, por eso las sumas no comparan; no es un hallazgo aparte.) **(c) FIRY `sec=34/35`** (24/04/2025) comparten execID siendo dos compras de 1 acción distintas. La secuencia de esa orden va `...fca`, falta `...fcb`, sigue `...fcc` → casi seguro una debería ser `fcb`, **pero no se puede confirmar**: los CSV Flex traen 5 filas de FIRY desde junio 2026 contra 58 del libro desde 2021 — el ticker viene de un rename y esa fecha no está cubierta con ese nombre. Queda pendiente de un Flex que cubra el ticker anterior. **Lo que importa más que los tres casos:** un error de fecha/precio con la cantidad correcta **no lo detecta ningún control actual** — ni el reconcile ni la cadena de `stock`. Vale evaluar un chequeo de coherencia fecha+precio contra `ib_flex_trades` sobre las filas que ya cruzan por execID, que es donde el dato existe de los dos lados. | Media |
| 95 | **Finanzas/Saldos** | **El `Saldo anterior` de la tarjeta Santander esta en el PDF y se guarda NULL** — `SantanderArTarjetaResumen._extract_balances()` (`Class_Finance.py:3787`) lee **solo la hoja 1 y la última**, así que `balance_prev` queda NULL en los 6 resúmenes de Visa y Amex. **El PDF sí lo publica:** en la hoja 2, `Saldo anterior $ 258.140,96` a x403 — dentro del `x_max=500` que ya usa el método, lo único que falta es leer esa hoja. **Encadena exacto, medido el 2026-09-27 con `AppTest/run_saldo_probe.py`:** TC-9541 258.140,96 → 95.969,38 → 177.653,24 → 184.469,70 y TC-0925 323.168,54 → 314.340,19 → 329.418,18 → 495.113,37 — cada `Saldo anterior` es el cierre del resumen previo, y el primero de cada cadena es el valor que hoy tiene la cuenta en BD. **Por qué no se lee hoy:** el docstring de `_total_a_pagar()` advierte que `Saldo anterior` **también** titula el saldo de la cuenta que paga el resumen y esa línea cae en una hoja del medio — leer todas las hojas a ciegas metería ese saldo como saldo de la tarjeta. **Lo que hay que resolver antes de tocar el método:** distinguir las dos líneas, probablemente por la fecha `dd/mm/aa` que acompaña a la de la tarjeta (`07/07/26 Saldo anterior $ 258.140,96`) o por la hoja fija (la 2). **No bloquea el paso 5 del 1.6**, que necesita el cierre y ese ya entra; sirve para el control de continuidad entre resúmenes. | Baja |
| 96 | **Infraestructura/Observabilidad** | **Un aviso que tiene que despertarte no puede viajar por un logger apagable desde la UI — 37 de 44 están en ERROR** — Es el criterio general que dejó el ítem 93 al cerrarse (2026-11-04), ahora medido con datos propios y no heredados. **Medición 2026-11-04 sobre `deploy/tmp/ui_state` → `logger_levels`:** 44 loggers registrados, **37 en ERROR**, 6 en WARNING (`root`, `GainsCapture`, `Preservation`, `IBroks_Client`, `ClassMoodeloIA`, `RepositorioOportunidades`) y 1 en CRITICAL (`yfinance`). O sea: el 84% del código no tiene forma audible de avisar nada que no sea un ERROR. **Caso 1 — el manejador que existe para avisar que Telegram falló está mudo.** `_telegram_error_handler` (`Class_DashBot.py:1734`) y el `except` de `query.answer()` (`:1971`) emiten por `self.logger.warning`, y el `self.logger` de la clase `Telegram` es **`ClassChatbot`** (`:856`), que está en **ERROR**. **Corrige un dato del ítem 93**, que atribuía estas dos emisiones a `ClassAgenteIA`: también está en ERROR, así que la conclusión no cambiaba, pero el logger sí — y es el que hay que mirar. **Caso 2 — un arreglo de observabilidad ya quedó inerte por esta misma causa, y nadie lo notó.** El commit `934d3a7` (23-10) pasó los dos `print()` de `_save_message()` y `clear_bot_chat()` a `self.logger.warning` con el motivo escrito *"al logger ClassChatbot, que ya esta registrado en WARNING"*. Hoy ese logger está en ERROR: el `Timed out` de Telegram **sigue sin llegar al log rotativo**, y ahora tampoco sale por stdout. El arreglo dejó el caso peor que antes. El nivel guardado en `ui_state` manda sobre el default del código (`_apply_saved_levels()`), así que **razonar sobre el nivel declarado en `Class_debugging.py` no sirve** — hay que leer el JSON. **Lo que el caso enseña:** el panel Debugging es una herramienta de ruido y se usa para eso — subir un logger a ERROR es la acción correcta y frecuente, no un descuido. El defecto es que **un solo dial controle el ruido y la alarma**. **Criterio para decidir qué se mueve:** si esto pasa a las 3am y nadie lo ve, ¿hay plata o datos en riesgo? Sí → `add_alert` con `dedup_key` (incidencia + Telegram, independiente del nivel de logger); no → queda como log. **Barrido pendiente**, en este orden: los manejadores de Telegram del caso 1; `Mysql` (en ERROR — un fallo de conexión a BD no deja hoy ningún rastro audible); y los emisores de órdenes. **Lo que NO hay que tocar:** los 6 `logging.warning` del tickle de IB (`Class_ApiIBrks.py:146, 203, 206, 214, 219, 281`), que el ítem 93 señalaba como el defecto original — el evento crítico ya sale por `add_alert(dedup_key="ib_sso_expired")`, así que esos quedaron como traza y está bien que sean log. **La objeción que bloqueaba mover más cosas a `add_alert` ya no existe:** era que agrupar por `dedup_key` dejaba la alerta muda y sin agrupar inundaba el panel. `renotify` (commit `3636e9b`) resuelve las dos. | Media |
| 107 | **IA/Asistente** | **Resumen por empresa y trimestre para la Consulta IA del Asistente** — Lo que queda del plan de 3 pasos (los pasos 1 y 2 se cerraron el 2026-11-19, ver Historial v6.6). El chat ya conoce la cartera, el Consenso y la traza, pero no lo que dijo cada empresa en su trimestre. Los 10-Q de EDGAR ya se bajan (`Agente_downloads_filings_EDGAR`); las presentaciones no tienen fuente. **Diseño propuesto:** el resumen se genera una vez por filing, se guarda en la BD y `AsesorCartera` lo expone como una quinta tool de solo lectura. Mandar los documentos crudos en cada pregunta no entra en el contexto. **A decidir antes:** con qué modelo se resume (es una tarea batch, candidata a la Batch API a mitad de precio) y qué campos se guardan. | Media |
| 118 | **Refactor** | **Reducir código sin cambiar comportamiento, con línea base y seguimiento; graphify con condiciones** — Plan y tabla de seguimiento en [[plan-refactor]]. Base 2026-11-29: 78.640 líneas, 68 funciones D/E/F, 339 líneas duplicadas exactas, 21 métodos copiados entre clases. Fase 0 hecha: `AppOO/metricas_codigo.py` mide un commit con `git archive` y guarda la fila en `app_metrics` (radon, funciones largas, duplicados, nombres repetidos y vulture al 60 %); `Agente_MetricasCodigo` lo corre cada 30 días y la pestaña Código del System muestra la serie. La serie está cargada: 20 commits, del 2025-10-25 al 2026-11-29. Fase 1: unificar las 21 copias, de los parsers de Finanzas a `_call_claude`, un paso por commit. El paso 1a (parsers de Finanzas) está hecho desde el 2026-12-01: quedan 18 copias. El paso 1a2 (`load` de BBVA y de Santander/Citi) está hecho desde el 2026-12-02: −110 líneas, las copias no cambian porque la métrica cuenta `load` como override. Los pasos 1b (tablas Treeview de Finanzas, −43 líneas) y 1c (`_centrar`, `disable_mousewheel`, `obtener_resumen`, −33 líneas) están hechos desde el 2026-12-02. El 1d (`_SocketDaemon`, stream de Binance, `0b2ce1c`) también, pero falta probar la reconexión tras un corte de internet. Quedaban 13 copias. El 1e (los modelos Buy y Sell heredan de `_ModeloOportunidades`, `6be847e`, −416 líneas) y el 1f (`call_claude` en `Modulos_Utilitarios.py`, `4f04dd1`, −15) están hechos desde el 2026-12-02. Unificar Buy y Sell destapó que la confianza de Buy era la probabilidad de esperar (`0f1cb89`, ver el 87). **Estado de la Fase 1: los 7 pasos hechos y las metas no se cumplieron.** Quedan 3 copias y 270 líneas duplicadas. Las copias son `_load_params` (se queda), `_features_externas` (falso positivo de la métrica) y `_parse_date` ×3 de los parsers de Finanzas (0,96). `_parse_date` quedó hecho el 2026-12-04 como paso 1g (`0e46776`, −6 líneas): BBVA cuenta y Citi pasan a `parse_date_sin_anio` y Santander solo compartía el nombre; medido en `1b80327`: quedan 2 copias. De las 270 líneas, 252 son de IB (`Class_ApiIBrks` contra `Class_Ibrks`) y van con el 58 (**hecho el 2026-12-07, `42a6f93` y `4af27ac`: medido sin guardar en `4af27ac`, 0 líneas duplicadas, meta cumplida**); las otras 18 son copias anidadas (`seleccionar_item`, `_safe_date`), hechas el 2026-12-04 como paso 1h (`1b80327`, −26 líneas): la copia de `seleccionar_item` estaba muerta y se borró, y `_safe_date` y `_safe_float` pasan a módulo en `Class_Screener.py`; medido en `1b80327`: quedan 252. Detalle en [[plan-refactor]] § "Estado de la Fase 1". Fase 1-bis (antes "1b"): los 78 candidatos a código muerto, los decide el usuario. El código muerto del 1e (`run_*`, `__main__`, `self.feature_names`, y con ellos `convertir_dataset_entrenamiento` y `CAMPOS_DETALLE`) se borró el 2026-12-05 como paso 1i (`1661236`, −59 líneas). Fase 2 hecha el 2026-12-01, antes de la 1, por decisión del usuario: graphify 0.9.124 corrió local, sin API y fuera de los repos. Pasa el criterio en parte: `DatosVehivulo` se parte por broker, la ventana de órdenes activas sale de `DashMain`, y el libro y `order_trader` salen de `RepositorioOportunidadesBuySell`. Queda instalado, sin MCP. Los overrides idénticos de `IB` van con el 58 (hecho el 2026-12-07: `IB` ya no hereda). Fase 3: la partición de `Modulos_Mysql.py` y el segundo corte están hechos desde el 2026-12-05 (el 121, cerrado) | Media |
| 122 | **IA/Herramientas** | **Evaluar ECC (`github.com/affaan-m/ECC`) para pasar de una idea a un plan y a código** — Es un plugin de Claude Code (licencia MIT, un solo mantenedor): 72 agentes, 329 skills, hooks, memoria propia y un escáner de seguridad (AgentShield). Lo que nos sirve: `product-lens` (de una idea vaga a un brief con go/no-go), `blueprint` (de un objetivo a pasos del tamaño de un commit, con contexto para retomar en otra sesión), `orch-build-mvp` (de un spec a un MVP por cortes verticales), `python-reviewer`, `database-reviewer`, `mysql-patterns` y `llm-trading-agent-security` (límites de un agente con autoridad para operar). Encaja en el flujo idea en `10-Memoria` → spec en `20-Proyecto`. **Punto de atención antes de instalar:** (1) los hooks escriben en `~/.claude/settings.json`, que guarda credenciales; (2) trae memoria y reglas propias que pueden chocar con `MEMORY.md` y los `CLAUDE.md`; (3) 329 skills cargan contexto; (4) en Windows algunas rutas piden Bash o Python; (5) instalar solo desde el repo oficial: el README avisa de copias con malware. **Paso propuesto:** instalarlo a nivel de proyecto y sin hooks (perfil `minimal`, con `--dry-run` primero) en una carpeta de prueba, nunca sobre AppOO, y probar `product-lens` + `blueprint` con una idea real del BACKLOG; si sirve, copiar solo esos skills. Relacionado con el 51. | Media |
| 123 | **Infraestructura/Observabilidad** | **Tablero de procesos en Claude: los procesos programados que hoy nadie mira** — Medido el 2026-12-25: el reporte semanal de MySQL corre (último lunes 21-12, resultado 0) pero no avisa nada, y de 7 hallazgos abiertos 6 son `tabla_grande`, que entra en cada corrida; el activador de gmail-purge no había corrido nunca (nada se depuraba desde septiembre) y el de monitor-drive no existía. **Qué cubre:** (1) **Reporte MySQL** — hallazgos abiertos de `reportes_historial` y fecha de la última corrida ([[Reporte-Semanal-MySQL]]); (2) **Backup diario** — dumps en `G:\Mi unidad\Backup\dumps` (cuántos, el más nuevo) y el `ESTADO` del log ([[Backup-Diario-MySQL]]); (3) **gmail-purge** y (4) **monitor-drive** — su planilla de estadísticas en Drive, que guarda la corrida más nueva en la fila 2 porque el conector de Drive lee solo las primeras filas. **Alertas:** reporte sin correr hace más de 8 días; un `full_scan` o `indice_sin_uso` nuevo; buffer pool sobre 60%; backup de más de 26 h, más de 5 dumps (la rotación no borra), ningún dump o `ESTADO` de error; gmail-purge o monitor-drive sin fila en 26 h; gmail-purge con 3 corridas seguidas cortadas; la columna Alerta de monitor-drive, que decide el propio script (menos de 15% libre, archivos a la papelera en 24 h o una rotación de dumps que falló). **Cómo:** la tool MCP `get_procesos` (`lib/procesos.js`), de solo lectura, con consultas fijas y sin SQL libre (criterio del 68), que no devuelve `query_sample_text` (trae literales); monitor-drive pasa a dejar una fila por corrida como gmail-purge; el tablero es el artifact privado [Procesos programados](https://claude.ai/artifact/QmH4huyUKyuSre7aNr1hRY), que lee en vivo con los conectores MCP - Appoo y Google Drive y no guarda datos. **Estado 2026-12-25:** andan el tablero, la tool `get_procesos` (server-api reiniciado) y las dos planillas; la de monitor-drive nació con la corrida manual del mismo día. **2026-12-26:** la fecha de las dos planillas lleva formato con hora (gmail-purge 1.4, monitor-drive 1.3): monitor-drive guardaba solo el día y el tablero lo leía como 00:00. La rotación de los dumps pasa del `.bat` (v2.6) a monitor-drive 1.4, que los borra sin pasar por la papelera: el `.bat` v2.5 borraba con rclone, que nunca se instaló ([[Backup-Diario-MySQL]]). **Punto de atención:** `MyNode/mysql-weekly-report/` sigue en el repo sin uso desde el 2026-07-12. **2026-12-27 — quinto proceso, Fallos de AppOO:** `get_procesos` devuelve también el bloque `fallos` (los tipos de ERROR y CRITICAL vistos en los últimos 7 días, con veces, primera y última vez, de la tabla `fallos`, nunca el mensaje crudo) y el tablero tiene su tarjeta y su tabla. **Alertas:** `Agente_FallosLog` sin correr hace más de 13 h, la tabla no se puede leer, un CRITICAL nuevo o tipos de ERROR nuevos en 24 h. Sin la tabla, el tablero muestra la alerta y sigue con los otros cuatro ([[spec-autoremediation]] § 3). Relacionado con el 68 y con el 38, cerrado el 2026-12-27. | Media |
| 124 | **Valoración/SEC** | **Medir cada tipo de empresa con su métrica: la auditoría y la ficha por grupo** — Sale del piloto del universo (2026-12-26). Los mismos grupos aparecen en la tabla de métrica por tipo de empresa del skill `equities` (repo `JoelLewis/finance_skills`), revisado sin instalar. El criterio ya estaba aprobado el 2026-12-13 en los ejes: ningún eje usa la deuda ni el capex de bancos, aseguradoras y BDC, y Real Estate y midstream miden con el flujo operativo sin restar el capex. Por eso la deuda corta de JPM, MET, FITB y TD y el capex que falta en JPM, MET, TD, O y MAIN no mueven ningún voto, y no se persiguen. La deuda de TSM y la de O 2017 sí importan: fuera de esos grupos, Salud mide deuda neta / EBITDA. **A decidir:** (1) que la auditoría (`nosuma:deuda`, `hueco`) no marque bancos ni aseguradoras: sin eso, la lista de revisión del universo se llena con 238 símbolos que no se van a arreglar; la fila sigue guardando lo que lee. (2) Que la ficha cambie según el tipo: sin EV/EBITDA ni P/FCF en bancos y aseguradoras, y en un REIT el P/FFO en lugar del P/E (FFO = resultado + D&A − ganancia por venta de inmuebles, que hoy no se lee). **Para más adelante:** el modelo de ingreso residual como valor intrínseco de un banco (skill `quantitative-valuation` del mismo repo). Va con el paso 5c, después de la carga del universo. Detalle en [[idea-valoracion-sec]] § 5t, "Contraste con un criterio externo". | Media |
| 125 | **Infraestructura/IB** | **Defectos de la sesión de IB: quedan `orderconfirm` y el arranque con `connected=False`** (`ib_is_connet` arreglado el 2026-12-31) — Verificados en el código el 2026-12-31. (1) **`ib_is_connet` (`Class_ApiIBrks.py:99`) — arreglado el 2026-12-31 (`7d876ce`).** Llamaba `is_authenticated("connected")` e `is_authenticated("authenticated")`, pero ese argumento solo elige GET o POST y el método devuelve el dict entero de `auth/status`: cualquier respuesta no vacía daba True. Ahora devuelve el campo `authenticated`, como `create_session`, el tickle y el websocket. **No exige `connected`, a diferencia del arreglo anotado al abrir la fila:** en una reconexión `_ib_on_reconnect` arranca el websocket una sola vez, y con un `connected=False` momentáneo, que IB recupera solo, Stock quedaba sin websocket hasta otro corte de sesión. Probado reiniciando la app: el websocket de Stock arrancó. (2) **`orderconfirm`** (`Class_ApiIBrks.py:828`) contesta "confirmado" al aviso que IB devuelve al enviar o modificar una orden (POST `iserver/reply/{replyid}`). Lo hace con `requests` directo: sin `_make_request` (headers, reintento del 500 "query /accounts first", log del error HTTP) y sin mirar el código HTTP. Un cuerpo vacío o que no es JSON, una página de error incluida, devuelve `[{"order_status": "Submitted", "order_id": ""}]`. `place_OrderStock` (`Class_customer.py:1551`) la graba en `order_trader` como `Submitted` con `clientOrderId` vacío. La modificación (`DashMain.py:3238`) graba el precio nuevo en `order_trader` aunque la confirmación no llegue. La llamada de `envia_orders_stock` (`DashMain.py:3491`) es provisional e ignora la respuesta. **Arreglo:** pasar por `_make_request` y no dar por enviada una orden sin `order_id`. `_make_request` devuelve un dict y no un texto JSON, así que se adaptan los `json.loads` de los llamadores. **Prueba:** sin cuenta paper, con órdenes reales: app abierta y mercado cerrado, una orden límite lejos del precio, su modificación y su cancelación. (3) **Arranque con `connected=False`** (agregado el 2026-12-31): si al abrir la app IB responde autenticada pero con `connected=False`, `is_localhost` (`Class_ApiIBrks.py:54`) da False, abre la página de login de IB y Stock arranca sin IB (`DashMain.py:2500`). El tickle no lo rescata, aunque el comentario de `DashMain.py:2551` diga que sí: `was_disconnected` nace en False (`Class_ApiIBrks.py:168`) y solo pasa a True si `authenticated` es False, así que con la sesión autenticada nunca llama `_ib_on_reconnect`. Stock queda sin websocket hasta un corte de sesión o un reinicio de la app. **Arreglo:** a analizar; el candidato es que `is_localhost` mire solo `authenticated`, como `ib_is_connet`. Relacionado con el 120 (cerrado el 2026-12-31) y con [[state-ib-gateway-sso]]. | Media |


---

## Historial

### v8.1 — 2026-12-31

**#120 — Autenticar IB con OAuth 1.0a first party — CERRADO sin hacer: IB no lo da a cuentas individuales.** El
Self-Service Portal contestó el 2026-12-31: "OAuth1.0a is only available to institutional clients. For retail and
individual clients, authentication to our WebAPI is managed using the Client Portal Gateway". El proyecto ibind
informaba que funcionaba con cuentas individuales sin aprobación; para esta cuenta no es así, y como IB clasifica la
cuenta y no el usuario, el de negociación recibiría la misma respuesta. OAuth 2.0 ya se había descartado el
2026-12-02 por la misma razón. No se registró nada en IB, así que no hay nada que revocar, y las claves generadas para
la prueba se borraron. **Queda como está:** el gateway local es el único camino y la regla "IB Gateway corre local"
del CLAUDE.md no cambia. Siguen el login por navegador y el 401 intermitente de la validación del gateway
([[state-ib-gateway-sso]]). **Los dos arreglos que iban con este cambio quedan en el 125:** `orderconfirm` usa
`requests` directo en vez de `_make_request`, e `ib_is_connet` (`Class_ApiIBrks.py:97`, usado en `DashMain.py:1840`)
da True con cualquier respuesta no vacía de `auth/status`, sin mirar `connected` ni `authenticated`.

### v8.0 — 2026-12-27

**#22 — UI de fallos — CERRADO, en el tablero y no en el System.** Lo decidió el usuario: los fallos se ven en el
tablero "Procesos programados" (el 123), desde Claude, junto a los otros procesos y sin la app abierta. La tool
`get_procesos` (`server-api/lib/procesos.js`, `estadoFallos`) lee la tabla `fallos` y el tablero muestra la tarjeta
"Fallos de AppOO" y la tabla por firma: nivel, módulo, firma, veces, días, última vez y si es nueva. Sale solo la
firma normalizada; el mensaje crudo, que puede traer la cuenta de IB, no sale de la BD. Los datos llegan cuando
se cierren el 18 y el 19 ([[spec-autoremediation]] § 3).

**#18 y #19 — Tabla `fallos` y `Agente_FallosLog` — CERRADOS** (MyPython `4e7be1c`, MyNode `a99bda7`).
- El usuario creó la tabla el 2026-12-27. Tiene una fila por tipo de fallo, identificado por la huella de módulo,
  nivel y firma, con primera vez, última vez y veces.
- **El diseño cambió ese mismo día, antes de crear la tabla:** el primero guardaba una fila por día y tipo, y el
  usuario lo pasó a una por tipo. Por eso la tabla del tablero muestra la primera vez en lugar de los días que dice
  el #22.
- `Agente_FallosLog` (`Class_AgentManager.py`) corre cada 6 h con `persist` y llama a
  `fallos_log.registrar_fallos()`. Esa función lee los ERROR y CRITICAL de los logs y sus rotaciones, y de cada tipo
  suma solo lo posterior a la última vez guardada.
- **Primera corrida:** a las 08:29, con 4 archivos, 59 registros y 6 tipos. Una corrida a mano posterior leyó 61
  registros y sumó solo los 2 nuevos, de 2 tipos nuevos, sin duplicar nada. Quedan 8 tipos, y `get_procesos` los
  devuelve con la cuenta de IB enmascarada.
- **Lo que no se recupera:** el log común anterior al reinicio, con unos 600 registros (513 eran pérdidas de la
  sesión SSO de IB). Se borró al arrancar la app, antes de la primera lectura.
- La otra mitad de los dos ítems, `app_metrics` y `Agente_MetricasCodigo`, está hecha desde el 2026-11-29 (el 118).

**#38 — Depuración de Gmail — CERRADO con gmail-purge, no con Claude Desktop.**
- Lo cerró el usuario el 2026-12-27. La depuración la hace el Apps Script gmail-purge (v1.4), que corre todos los
  días de 2 a 3 con un activador.
- Manda a la papelera el correo de cada remitente cuando pasa su plazo de retención (reglas 1 a 6), nunca un hilo
  con un mensaje destacado.
- Su activador no había corrido nunca, así que no se depuraba nada desde septiembre. La corrida a mano del
  2026-12-25 mandó 820 hilos a la papelera y dejó el buzón al día.
- Cada corrida deja una fila en su planilla de estadísticas, que lee el tablero del 123.
- No se hizo lo que pedía el ítem de clasificar y etiquetar con las tools de Gmail de Claude Desktop.

**BrowserFCI — el login de BBVA se verifica y la descarga es una por día** (MyPython `c8e5298`). Bloqueado desde
el **2026-12-25 09:45:57**, sin datos perdidos: el 25 ya había bajado a las 08:44 y el agente no corre el fin de
semana.
- **La causa:** el agente es horario y la franja dura 90 minutos, así que corría dos veces por día cuando la primera
  caía antes de las 9 (el 24 y el 25). En la segunda del 25, BBVA no completó el login: el historial del navegador
  del bot muestra que volvió a la página pública sin llegar a la posición global. Como `_bbva_login()` no lo
  verificaba, el error salió 30 s después en el selector de la tarjeta, que había andado una hora antes, y el
  bloqueo apagó también Santander.
- **Login:** `_bbva_login()` espera la posición global (`#/globalposition`). Si no llega, el motivo del bloqueo dice
  "login no completado" y el título de la página donde quedó. Cierra el punto (a) del v7.6.
- **Una descarga por día:** `sync_fci_browser()` anota el día en `tmp/browser_fci_descarga.json` cuando bajaron
  todos los bancos con credenciales, y las corridas siguientes de ese día no abren el navegador. Una corrida
  parcial no lo anota: se reintenta al liberar el bloqueo. "Forzar ejecución" baja igual.
- **Por qué no se pasó el agente a 24 h:** con la guarda horaria adentro, una corrida fuera de la franja sellaría el
  turno sin bajar; con `ventana=`, el rescate `_overdue` lo haría correr de noche.
- **Las ocurrencias en `fallos`** (46 al diagnosticar) son la línea "BLOQUEADO desde" de cada hora: un solo
  bloqueo, no 46 fallos.
- `date` no estaba importado en `Class_FondosInversion.py`: sin filas en booktrading, `sync_fci_browser()` fallaba
  con NameError.
- **Medido el 2026-12-29:** el martes a las 08:59 quedó una sola línea `procesados=['BBVA', 'SANT']`, sin segunda
  descarga ni errores al procesar los archivos. El lunes no bajó: la primera pulsación del botón, el 12-27, no llegó
  (ver (d) del v7.6) y el bloqueo se liberó el 12-28 a las 11:03, pasada la franja. No se pierde nada: la descarga
  arranca desde el último movimiento de booktrading. Siguen abiertos los puntos (b), (c) y (d) del v7.6.

### v7.9 — 2026-12-25

**#71 — Ejecución de operaciones FCI con BrowserFCI — CERRADO sin hacer.** El usuario lo cerró porque por ahora no
es posible. No se escribió código: el traspaso de Santander, el rescate y la suscripción de BBVA y la aprobación por
Telegram quedan solo como idea en `10-Memoria/idea-fci-browser-ejecucion.md`. La descarga de los dos bancos
(`Agente_BrowserFCI`) no cambia.

### v7.8 — 2026-12-23

**#99 — `inst_score` en 0–1 con el ownership como percentil por formulario — CERRADO** (MyPython `47d53f2`).
El score no tenía techo (mediana 1,67, máximo 2,30): `log(max(fh_count, 1)) * 0.20` valía 1,21 en la mediana y
dominaba el ranking. Además el ownership de un ADR es bajo por estructura y no por error: el 13F cuenta unidades de
ADR y la mayor parte de las acciones está fuera de los fondos que presentan 13F (verificado contra Yahoo: BP 14,4% /
14,6%, AEG 6,7% / 6,98%, HSBC 2,5% / 2,5%; KO 74,1% / 68,3% como control).

- **Fórmula nueva** (`sync_13f_scores`): percentil del ownership dentro del grupo de su formulario anual × 0,40 +
  `log(fh_count) / log(mayor fh_count de la corrida)` × 0,20 + `fh_buy_ratio` × 0,20 + flujo neto × 0,20. Va de
  −0,2 a 1; medido de −0,15 a 0,71 en las 1.269 filas recalculadas.
- **Tres grupos, no dos:** 10-K, 20-F y 40-F. La mediana de ownership del 40-F (Canadá) es 0,69, contra 0,157 del
  20-F y 0,899 del 10-K; juntar 20-F con 40-F dejaba abajo a los ADR. El formulario sale del índice de EDGAR de los
  4 últimos trimestres que ya bajaba `sync_edgar_funds` y queda en la columna nueva `market.sec_form`
  (1.214 10-K, 164 20-F, 52 40-F, 15 sin dato). Sin dato se mide en el grupo 10-K.
- **Efecto medido en la Inst Señal:** 96 de 1.299 cambian, ninguno de la cartera. ACOMPAÑAR / MANTENER / REVISAR
  pasa de 199 / 1.087 / 13 a 114 / 1.161 / 24.
- **30 símbolos sin cusip** (sin 13F, la corrida no los escribe) traían un score de la escala anterior, hasta 1,18
  (EPRT). Se pasaron a NULL; el respaldo es `market_inst_score_bk_20261223`, que el usuario borra cuando decida.
- **Modelo Buy reentrenado el mismo día** (`inst_score` es feature de `COLS_CONSENSO`): 132 muestras, accuracy
  77% ± 8, AUC 0,84; `inst_score` es la tercera feature por importancia (8%). El `COMMENT` de `market.inst_score`
  describe la fórmula nueva.
- El prompt de Claude IA pasa `inst_score_min=0.5` (`Class_DashBot.py:997`); con la mediana en 0,43 ahora sí filtra.
- `AppTest/run_sync_edgar_funds.py` (local, sin versionar) quedó sin `account` y falla; duplica el paso `padron` de
  `AppTest/run_sync_13f_cli.py`.

**Error 1265 en `symbol_decision_history.tag` — CERRADO.** El descarte en capa 3 del 2026-12-22 escribe
`tag = 'DESCARTADO'` y el enum no lo admitía: el ALTER de ese día agregó `Oportunidades` solo a `agente`. Los
descartes de esos dos días no quedaron. ALTER aplicado por el usuario el 2026-12-23 a las 08:17; con la app
reiniciada a las 08:32 entraron las primeras filas `DESCARTADO`.

### v7.7 — 2026-12-22

**#83 y #88 — fusionados en el #85.** Los tres describían el mismo eje: no se puede medir qué hicieron los módulos
de venta. Lo que cada uno entregó, para no perderlo:

**#83 — Calibración de umbrales de venta contra `booktrading` — ENTREGADO.** Queda la herramienta
`AppTest/run_booktrading_roi.py` (solo lectura, ventana `6m`/`ytd`/`12m`/fecha), el `Agente_RoiVentas`
(`Class_AgentManager.py`, `@wait_rate(2592000)`, ventana fija 6m, lógica en `PlanInversion.roi_ordenes_venta()`,
log `Agente.Infra`) y la **regla asentada**: ningún umbral de venta se mueve sin correr esa medición sobre la
ventana vigente — el histórico arranca en 2020 y describe una operación que ya no existe. Medido el 2026-08-25:
*Stock* sobre 44 órdenes de 2026, ganancia mediana 110 USD, `min_ganancia`=90 deja pasar el 64% y 200 cae en el p90
(4 de 44) — **los dos valores validados**, y con eso se corrige, no se borra, la nota del #53 sobre que 200 dejaba
solo el escenario 100%, que venía de leer el histórico. *Crypto* sin muestra: 2 órdenes en todo 2026, así que
150/300 queda sin evidencia y se revisa cuando haya ventas del año, no por analogía con Stock. *Escalón de ROI*
(×2.2 Stock / ×1.5 Crypto): medido y cerrado, queda como está. Detalle en [[design-autonomo]] § 3.5.

**#85 — El puente decisión ↔ orden — CERRADA (2026-12-22).** Punto de partida: `order_trader_id` estaba en NULL
en las 89 filas de `symbol_decision_history` (Preservation 65, GainsCapture 24) y `json_audit_log` vacío en las 502
órdenes; con las dos puntas nulas se veía qué recomendó Claude y qué se ejecutó, pero no que lo segundo saliera de lo
primero — el dato con el que se calibra el modo autónomo.

**El puente, escrito en los cinco caminos.**
`symbol_decision_history.order_trader_id` deja de estar siempre en NULL: **Preservation** lo escribe en
`ENVIADA`/`MODIFICADA` y en `EXIT` (`_preservation_run_vehiculo`), **GainsCapture** en el `ENVIADA` del modo
AUTONOMO (`_gains_capture_run`) y ya lo hacía en la aprobación por Telegram desde `7129494` (2026-11-14), y el
**`FILLED`** de los dos módulos lo escribe el sincronizador (`sync_orders_from_ib` y `sync_orders_from_binance`,
`Mysql_OrderTrader.py`), que es el eslabón que dice si la orden llegó a ejecutarse. Ninguno de los cinco agrega una
consulta: usan el `clientOrderId` que el agente ya maneja o la fila que el sincronizador ya tenía leída. **Lo que
queda NULL es información, no una falta:** `CLAUDE` se escribe antes de emitir y la orden puede no existir nunca;
los dos `CANCELLED` significan que no hubo orden; y el camino `SIN_CONFIRMAR` inserta la fila justamente sin
`clientOrderId`, que es el dato que falta. Los motivos, en [[design-preservation]] y [[design-gains-capture]]
§ "El puente a la orden". **Sin backfill:** las 89 filas guardadas son todas `tag='CLAUDE'` y la última orden
`PRESERV` es del 2026-07-31, así que la columna empieza a poblarse con la próxima venta de un módulo. Commits
`5196b5b`, `a9c61d5` y `bf77139`.

**La punta que venía del #88 — el descarte en capa 3 — también quedó escrita.** La oportunidad nace en capa 4, así
que un símbolo descartado por el modelo no tenía `json_detalle` que actualizar y el descarte no existía en ninguna
parte. `_persistir_capas` ahora usa el retorno de `actualizar_capas` y, cuando dice que no había fila (`False`;
`None` es fallo de BD y ahí no escribe), anota el hecho en `symbol_decision_history` con `agente='Oportunidades'` y
`tag='DESCARTADO'`. No agrega escrituras por tick: el candado de firma decide antes. Detalle en
[[ref-oportunidades]] § 9. Commit `694c148`.

**`order_trader.json_audit_log` no requería decisión:** se escribe en los mismos cuatro caminos
(`append_order_audit_log`) y está vacío por el mismo motivo que la otra columna — desde que existe no hubo ninguna
venta de los módulos. Si una de las dos sobra se verá con la primera venta real, cuando las dos se llenen.

**Lo que queda esperando dato, no código:** el siguiente paso del #83 era que la medición de umbrales pase de
describir lo que hizo el usuario a describir lo que hicieron los módulos. Eso ya es posible y se mide con la primera
venta. El caso testigo del #88 (BTG vendido a mano el 25/08 mientras GainsCapture recomendaba vender) sigue en
[[design-gains-capture]] § "La traza cuenta repeticiones en vez de repetirse".

**#88 — `json_detalle.capas` sólo existe para SELL — CERRADO salvo una punta, que pasa al #85.** Lo que se
resolvió: el rastro de las 7 capas quedó implementado en el camino de venta (v5.2); **replicarlo en BUY está
descartado** — BUY tiene otros nombres de capa y hoy corre con la capa 3 en cortocircuito y la 6 salteada por
`modo_etiquetado_buy`, así que copiarlo tal cual no aplica; el dedup que bloqueaba la fila rechazada se resolvió
el 2026-08-31 con `dedup_key` y `veces`; y la numeración 6→7 se deja como está a propósito — el gate de calendario
(numerado 7 por convención del usuario) corre **antes** de `Agente_message_Manager_sell` (6), así que con el mercado
cerrado el JSON muestra `7:false` sin `6`, y esa es la numeración con la que el usuario lee el flujo. Lo único vivo
—escribir la fila del símbolo rechazado en capa 3— queda en el #85.

### v7.6 — 2026-12-19

**#94 (el bloqueo) — `Agente_BrowserFCI` vuelve a descargar los dos bancos — CERRADO (MyPython `f0193e4` +
`e71428c`).** Bloqueado desde el **2026-12-17 09:10:22**. Eran cuatro causas encadenadas, cada una tapando a la
siguiente:

1. **La clave.** El usuario cambió la de Santander. `_sant_login()` no escribía las credenciales que recibía:
   esperaba el autofill del perfil persistente de Chrome (`tmp/santander_profile`), que tenía la vieja — la nueva
   está en el gestor de Brave, que no es ese perfil. Ahora las escribe desde `fin_banks`, como BBVA.
2. **`#plazos-fijos`** y 3. **`#tab-3`**: ids del layout anterior de Santander. Reemplazados por los nombres de
   producto, "Superfondos" y "Operaciones", que son estables.
4. **El iframe.** Los tabs de Superfondos y el botón Descargar viven en un frame anidado y `page.locator` no lo
   atraviesa: el locator daba timeout con la pestaña visible en pantalla. `_frame_visible()` recorre `page.frames`.

**Lo que impidió verlo antes:** el `page.screenshot()` del diagnóstico estaba en el `except AsyncTimeout`, fuera del
`async with async_playwright()`, con el navegador ya cerrado, y un `except Exception: pass` se tragaba el fallo —
0 ocurrencias de la línea en `agentes.log` y `dashmain_log_even`, y ningún `sant_timeout.png` en `deploy/tmp` desde
que se escribió. Movido adentro, con `page.url` en el log: las tres causas restantes se resolvieron leyendo la foto,
una por corrida.

**El ruido medido en `incidencias`:** fila 1918, 206 repeticiones desde el 2026-11-04, y fila 1486, 1.195 entre el
2026-07-24 y el 2026-11-04 — **1.401 alertas del mismo hecho**, por `renotify=3600` sobre un agente de intervalo 1 h
que chequea el bloqueo las 24 h. Ahora `86400`: una por día.

**BBVA nunca estuvo roto:** `procesados=['BBVA']` el 2026-12-17 09:10 y dos veces el 2026-12-19. Lo que lo paraba era
el bloqueo global que ponía Santander — el punto (c) de abajo.

**Medido al cerrar:** `Agente_BrowserFCI: procesados=['BBVA', 'SANT']`, 2026-12-19 17:11:35.

**Lo que queda frágil en `BrowserFCI`** — cuatro defectos de diseño que el caso destapó. No abren ficha: son
arreglos de código sin decisión pendiente, y se hacen cuando se vuelva a tocar la clase.

- **(a) `_bbva_login()` no verifica que el login haya funcionado.** `_fill_shadow()` devuelve bool y se ignora, el
  click va con `force=True` y `_wait_nav()` no mira la URL resultante; un login rechazado se propaga y muere 30 s
  después en otro punto, con otro nombre — que es exactamente lo que pasó con Santander. **Cerrado el 2026-12-27**
  (v8.0): espera la posición global y, si no llega, el motivo del bloqueo dice dónde quedó.
- **(b) BBVA no saca screenshot al fallar.** `_bbva_async()` no tiene el `except` con `page.screenshot()` que
  Santander sí tiene dentro del `async with`. Sin la foto, los tres selectores obsoletos habrían seguido invisibles.
- **(c) El bloqueo es global para los dos bancos.** `download_bbva()` y `download_santander()` leen el mismo
  `browser_fci_blocked.json`, así que un timeout de uno apaga al otro.
- **(d) La liberación depende de la alerta.** El botón "🔓 Liberar bloqueo FCI" viaja pegado al mensaje de Telegram
  y, con `renotify` en 86400, llega una vez por día; si se pierde ese mensaje hay que editar
  `browser_fci_blocked.json` a mano. Darle ruta propia (un comando `/fci_reset`). Además, si el mensaje no cambia a
  "🔓 Bloqueo FCI liberado…", la pulsación no llegó: el bot arranca con `drop_pending_updates=True` y descarta lo
  que se tocó mientras la app reiniciaba (lo más probable en el caso del 12-27, v8.0).

**Nota de convención:** la franja L-V 8:30–9:59 se filtra con una guarda dentro del método en vez de `ventana=` en el
decorador, y se deja así a propósito: el chequeo de bloqueo debe notificar aunque sea fuera del horario.

**#72 — Contexto FCI en Claude IA — CERRADO (ya estaba hecho: MyPython `e74363a`, 2026-07-21).** La ficha quedó
abierta después de implementada. Medido el 2026-12-19:
- `_armar_contexto_ia()` (`Class_DashBot.py:830-842`) arma el bloque FCI con `_FCI_ENTIDADES` y
  `cnv_db.get_fci_contexto(...)`, y devuelve las claves `fci_rotacion` y `fci_contexto`.
- `get_fci_contexto` (`Mysql_DiariaCNV.py`) devuelve rendimiento 30d/90d, alpha, tipo (RV vs RF/Mix) y señal
  `NEUTRO` / `RV_OPORTUNIDAD` (spread < −3) / `RF_CAUTELA` (spread > 5), más `candidatos_rf` de
  `select_fci_rf_candidato`.
- El prompt los consume en `Class_DashBot.py:993-994`, con la instrucción de rotación en la 1001.

No quedaba nada por construir: la recomendación de rotación específica que pedía la ficha ya la emite el asistente.

### v7.5 — 2026-12-12

**#119 (1) y (3) — las preferentes con sector y el registro de las salidas de `market` — CERRADO (MyPython
`b272f6f`).** Con los puntos 2 y 3 en parte de la v7.4, el 119 queda cerrado.
- **Motivo `preferente`** (`_es_preferente`, `Class_Screener.py`): cinco letras y la misma emisora (cik de la SEC)
  tiene un ticker más corto que es el comienzo del suyo. La quinta letra A, B o K no cuenta: es otra clase de
  común. GOOGL, la única común que la regla marcaría, va en `_COMUNES_SYMBOLS`. Se decidió así en vez de la lista
  P/O/N/M propuesta, porque la medición sobre todo NASDAQ mostró preferentes, convertibles y notas también con G,
  H, I, L y Z.
- **Medido el 2026-12-12:** marca 31 filas de `market`, las 10 de la fila más 21, todas preferentes o notas y
  ninguna en cartera. Salen en la próxima corrida de `CleanupMarket`. Lista en `20-Proyecto/spec-consenso.md`
  § "Limpieza".
- **Tabla `market_salidas`** (cuenta, símbolo, fecha, motivo, `lastPrice`): toda fila que sale de `market` deja
  ahí su motivo y su último precio. La escribe `MarketScreen.delete(..., motivo=...)` en la misma transacción que
  el borrado; si no puede registrar, no borra. La usan las tres fases de `cleanup_market` y el deslistado de
  `audit_portfolio`. DDL en `AppOO/SchemasSQL/market_salidas.sql`.
  **A verificar:** filas en `market_salidas` después de la próxima corrida de `CleanupMarket`.

**#112 — `sync_market` descubría por nombre: solo entraban REIT y nombres con "Trust" — CERRADO (MyPython
`0c463e4`).**
- **Antes:** `_is_dividend_candidate` aceptaba sector `Real Estate`, "REIT" en la industria o "Trust" en el
  nombre. Decidía el tipo de activo por el nombre y nunca entraba un pagador maduro que no fuera inmobiliario.
- **Ahora:** es candidato lo que tiene al menos 1B de capitalización en NASDAQ (`_PISO_CAPITALIZACION`) y Yahoo da
  como `EQUITY` con dividendo, en lotes de quote de 250. Cada corrida evalúa con `_motivo_fuera_de_universo` los
  100 más grandes (`_TOPE_EVALUADOS`). La línea `MarketScreener:` de `agentes.log` cambia `omitidos` por
  `candidatos` y `pagadores`.
- **Decidido el 2026-12-12:** piso de 1B (879 pagadores nuevos con 300M, 715 con 1B, 606 con 2B) y tope de 100,
  porque la historia de Yahoo de 715 símbolos en una corrida termina en 429. Corrida en seco ese día: 716
  pagadores en 21 s.
- **Efecto esperado:** `market` puede crecer hasta un 65% en unos 8 días, y la actualización diaria y la foto
  semanal tardan en proporción. Sin piso de rendimiento, entra también la empresa grande con dividendo simbólico
  y maduro. Detalle en `20-Proyecto/spec-consenso.md` § "Cómo se construye la tabla de mercado".
  **A verificar:** la línea `MarketScreener:` de `agentes.log` con `pagadores` cerca de 716 e `insertados` mayor
  que 0.

### v7.4 — 2026-12-08

**#110 — 118 REIT maduros de NASDAQ no estaban en `market` — CERRADO (MyPython `b2fbec0`).**
- **Causa:** la tabla paginada de NASDAQ (`tableonly=true`) devuelve `sector` e `industry` vacíos en las 7.329
  filas, así que `_is_dividend_candidate` decidía solo por "Trust" en el nombre: 230 candidatos en vez de 376.
  Quedaban afuera los REIT sin esa palabra (ADC, CUBE, KIM, WELL, VTR, IRM, AGNC, O, PLD) y `sync_market` corría a
  diario con `insertados=0 rechazados=0`.
- **Arreglo:** `_nasdaq_fetch` baja las filas de `download=true`, la única consulta que trae sector, y el total
  declarado de una consulta de una fila.
- **Efecto medido:** de los 227 candidatos que no están en `market`, 109 ya están en `market_excluidos.json`; los
  otros 118 se evalúan en la corrida siguiente de MarketScreener. **A verificar:** la línea `MarketScreener:` de
  `agentes.log` con `insertados` o `rechazados` mayor que 0.
- `Agente_CleanupMarketNoScore`, la hipótesis anterior, no era la causa: nunca corrió y se borró.

**#119 (2) y (3) en parte — `cleanup_market` salteaba los fondos `X` y su detalle no llegaba a ningún log —
CERRADO (MyPython `09e10ed`).** Siguen abiertos el punto 1 y el registro de los deslistados (ver la fila 119).
- **Fondos `X`:** la Phase 3 protege solo `encartera = 'Y'` y los pares `C`. La exención de `X` entró en `e827ecf`
  sin motivo escrito, y lo que de cartera debe quedarse ya lo protege `encartera`. Los 6 que salteaba son 5 ETF
  (ETHB, OBTC, PINC, YSAG, YSAU) y un fondo cerrado (SWZ), en Stock, con `encartera` NULL y sin operaciones en
  `booktrading`. **A verificar:** que salgan en la próxima corrida de `CleanupMarket` (7 días, ventana 0–6).
- **Detalle por símbolo:** el resultado trae `deslistados`, `conservados` y `fuera_detalle` (símbolo → motivo), y
  el agente los escribe en la línea `CleanupMarket:` de `agentes.log`, que no depende del nivel del logger
  `Screener`.

**Val Div en el Screener y en Señal Stock (MyPython `3bb8314`, sin número de BACKLOG).** La valoración por
dividendo va después de `Div %` en el Screener y después de `Div` en Señal Stock, con `val_div_tag(row)` desde la
fila de `market`. Detalle: `20-Proyecto/plan-valoracion.md` § "El gráfico".

**#91 — El plan de inversión no miraba el valor de mercado — CERRADO.**
- **La tabla del plan** (`widgets_plan()`, `Class_gestion.py`) suma dos columnas después de "Capital Inv.":
  - **A mercado:** el `navcierre` del mes de cierre, sumado en todas las cuentas.
  - **Brecha:** `navcierre / tinversion − 1`.
- **El gráfico:** `chart_trazaplan()` (`Class_DataFrame.py`) recibe el mismo dict y dibuja la línea "A mercado"
  sobre las barras de Alcanzado.
- **Sin escrituras ni consultas nuevas.** Lee `select_extracto("sum*")`, la misma suma de todas las cuentas que
  `update_plan()` escribe en `tinversion`. `extractos` ya guarda la serie mensual y nada la pisa, así que no se copia
  a `trazaplan`.
- **El paso en Ejecución** no tiene extracto de cierre: lleva el último mes, igual que su `tinversion`.
- **Un `navcierre` en 0 o ausente** se muestra `S/D`, nunca como pérdida total.
- **Verificado antes de cambiar nada:**
  - Los 7 cierres fiscales (2020–2026) tienen `navcierre` en todas las cuentas.
  - Los 2 meses en 0 de toda la tabla (BBVA.ARS 2024-04, BotCrypto 2026-01) no son cierres.
  - El `navcierre` de Stock de noviembre (0,638 del costo) cuadra con la cartera viva de `inversion` (0,631).
- **Lo que muestra:**

  | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | En curso |
  |---|---|---|---|---|---|---|---|
  | +1,8% | −11,3% | −25,6% | −17,4% | −17,8% | −30,5% | −29,1% | −37,4% |

  La brecha se abrió en los años fiscales 2021–2022 y volvió a abrirse en 2025.
- **Límite que queda:** si en el último mes un vehículo tiene costo y no tiene `navcierre`, la suma lo lee como
  pérdida. Afecta solo al paso en Ejecución.
- **Hallazgo de la misma medición (Stock): la brecha no es el resultado total.**
  - La ganancia realizada neta y los dividendos cubren el 88% de la pérdida abierta, y los costos restan el 14%. El
    resultado total queda en ≈ −10% del costo actual.
  - Lo que hace crecer la brecha es la asimetría de salida: todos los años se realizó entre 2 y 9 veces más ganancia
    que pérdida, y 285 a 1 en 2026, con 32 de 40 posiciones en pérdida.
  - Próximo paso propuesto, sin decidir: comparar contra un índice con los mismos aportes y cruzar las 20 posiciones
    peores que −30% con su historia de dividendos.

**#110 — hipótesis descartada, sigue abierto.** `Agente_CleanupMarketNoScore`, la causa probable que declaraba el
ítem, nunca corrió: desde que nació (`edad5ed`, 2026-08-02) no estaba en `register_threads()`. Se borró en la
limpieza de código muerto del mismo día.

**Limpieza de código muerto, segunda pasada (MyPython `6118230`, `f84bc3d`, `78a659c`, `4fe0586`, sin número de
BACKLOG).** Nada de lo borrado tenía lector; ningún resultado cambia.
- **Archivos:** `AppCrypto/`, `AppStock/` y `AppIA/` (scripts sueltos que nadie importaba) y `Class_GitHubMCP.py` con
  su test: comiteaba docs a una rama `docs` que no existe.
- **DataHub:** `DCpu`, `DMem`, `CpuLock`, `yf_rate_limit_until`, `JsonMSell`, `max_mensajes` y `SupervisedThread`. El
  campo "CPU Lock" salió del formulario de configuración. Detalle en `20-Proyecto/ref-datahub.md`.
- **Imports sin uso** en seis módulos, el parámetro `a_key` de `ed25519()`, `is_magnitud` y 12 variables locales de
  `Class_customer`.
- **`ia_mejoras`:** DROP corrido por el usuario, con 0 filas. Salió de `run_create_ia_tables` y de la lista del
  `mysqldump` de `export_hijo.bat`, que corta ante una tabla inexistente. La estructura queda en
  `design-agente-ia.md` para la Capa 6.

### v7.3 — 2026-12-07

**Historia de `gutierrezw/MyPython` reescrita: el repo público ya no trae la cuenta de IB, credenciales ni Oliday.**
- `git filter-repo` sobre las 3 ramas y los 7 tags:
  - **Enmascara** en archivos y mensajes la cuenta y el usuario de IB (`<cuenta_ib>`, `<usuario_ib>`), 23
    credenciales reales (`<secreto>`) y las claves privadas PEM (`<clave_privada>`).
  - **Saca de toda la historia** `AppOliday/` (y sus nombres anteriores, `App_Oliday/` y `Oliday_app/`),
    `keysSeguridad/`, `AppOO/Dividends/` (extractos de IB con la cuenta en el nombre del archivo), los `.pyc`, los
    dos `config.ini`, `AppTest/Private_key_Bnc.pem` y `AppOO/AppTest/hijo_datos.sql`.
- Antes de reescribir, `87d992c` dejó la punta igual a como la iba a dejar el filtro:
  - borra `AppOliday/`, un proyecto abandonado;
  - destrackea los `.pyc` y los `config.ini`, que eran plantillas en blanco pero en la historia tenían las claves;
  - saca la clave de MySQL del notebook `analisis_FCI` y la cuenta de IB del `clientId` de `IBpy.py`.
- **La rama `Oliday` se borró** en GitHub y en local.
- **Verificado:** ninguna expresión aparece en ningún objeto (blobs, árboles, commits y tags) y el árbol de `main` no
  cambió. En `Appoo` y `skills`, lo único que cambia es el enmascarado.
- **Cambiaron todos los SHA.** Los citados en el vault, la memoria y MyPython se actualizaron con el `commit-map`:
  284 referencias en 44 archivos. Un clon anterior no se actualiza con `pull`: se vuelve a clonar.
- ⚠️ **Punto de atención — reescribir no cierra la exposición:**
  - GitHub conserva los commits viejos en caché, por SHA, hasta que su soporte los purgue, y cualquiera pudo
    clonarlos antes.
  - Lo que la cierra es **rotar en cada proveedor**, y eso lo hace el usuario: Binance (keys y claves PEM),
    Anthropic, los dos bots de Telegram, el refresh token de Google y la clave de MySQL si sigue vigente.
  - Los `.sql` adjuntos a los releases v10.1.0, v9.1.0-hijo y v10.5.1 siguen trayendo la cuenta, porque están
    fuera de git.

**Historia del vault (`MyObsidian`, público) reescrita el mismo día: tampoco trae la cuenta de IB.**
- **Hallazgo:** desde el 2026-06-22 la punta traía la cuenta de Stock en 11 docs y otra cuenta de IB en
  `ref-datahub.md`. El enmascarado de ese día había cubierto solo los commits sin subir.
- **Primero se tapó la punta,** con un commit propio que redactó las 18 apariciones: `<cuenta_ib>` en código, y texto
  donde Obsidian ocultaría el marcador como HTML (`00-Home.md` y un título de `design-agente-ia.md`).
- **Después, `git filter-repo`** con las mismas expresiones que MyPython.
- **Verificado:** 0 coincidencias en todos los objetos; el árbol de `main`, los paths y los 355 commits quedaron
  iguales.
- **Cambiaron todos los SHA,** porque la cuenta estaba desde el primer commit. Los citados se corrigieron con el
  `commit-map`: 23 referencias en 4 archivos.
- ⚠️ **`obsidian-git`** hace pull al arrancar y push cada 6 minutos. Un clon del vault en otro dispositivo no se
  actualiza: se vuelve a clonar.

**#58 — Consolidar la integración con IB en una sola clase — CERRADO (`42a6f93` y `4af27ac`).**
- El ítem pedía migrar `Class_Ibrks.py` a la librería oficial de IB. El usuario lo redefinió: primero sacar los
  métodos duplicados y dejar una sola clase, la de hoy. El cambio de librería y de autenticación queda en el 120.
- `Class_ApiIBrks.IB` deja de heredar de `Class_Ibrks.IBClient`, una copia de la librería de areed1192 con el
  puerto 5000 que `IB` pisaba casi entera. De la base se usaban 5 métodos: `validate`, `reauthenticate`,
  `server_accounts`, `update_server_account` y `_set_server`. Pasan a `IB`, y `Class_Ibrks.py` (1.676 líneas, 42
  métodos sin uso) y `clientportal.py` se borran.
- Los 11 métodos de fundamentals de la base no se rescataron para el Screener: contra el gateway autenticado,
  `iserver/fundamentals/{conid}/summary` contesta 400 "Data not available", y `tws.proxy/fundamentals` y los 9
  widgets de `fundamentals/landing`, 404.
- También salen de `IB` los métodos sin llamador (`order_confirm`, `deleteorder`, `place_orders`,
  `place_order_reply`, `ensure_connection`, `stop_tickle`) y el código muerto de antes (el import `traceback`, el
  parámetro `set_server` de `create_session` y la variable `version` de `_headers`). Se borran 4 scripts que ya no
  corrían: `AppStock/api_buySell.py`, `api_client.py`, `check_conexion_ibrks.py` y `AppTest/insert_trader_api.py`.
- `orderconfirm` no se tocó: pasarlo por `_make_request` cambia lo que ve el llamador ante un error HTTP en el
  camino de órdenes. Queda en el 120, junto con el defecto de `ib_is_connet`.
- Probado en la app: arranque con la cuenta verificada, websocket con los 40 símbolos y una BUY limit de PBR
  ejecutada (`place_order` → `orderconfirm`). Duplicación exacta del 118: 252 → 0 líneas.

**#56 — Re-entry Scanner: aviso por Telegram de una ex-cartera que vuelve a ser oportunidad — CERRADO.**
- `Agente_ReentryScanner` (`Class_DashBot.py`, 24 h) avisa una ex-cartera con Señal `consenso_suma >= 3`, sin la
  marca de no reingreso, que no es ETF, que salió con ganancia realizada y que hoy cotiza bajo su costo medio de
  compra. El umbral 3 lo decidió el usuario; el agente IA sigue usando `gate_consenso_min` (4).
- No avisa una ex-cartera cuyo sector está saturado en la cartera, pedido del usuario: saturado es el `▲
  sobreponderado` que ya ve el agente IA, más de 3 puntos sobre el objetivo de equiponderación
  (`BANDA_EQUILIBRIO`, `RebalanceEngine.sector_saturado`). Sin los pesos por sector cargados, el turno espera.
- El sector que compara es el interno (`sector_de_posicion`), pedido del usuario: ni el de Yahoo ni el de FINVIZ.
  De paso se corrigió el ranking del motor de rebalanceo, que leía el sector crudo de Yahoo: `Financial Services`
  (2 de 40 posiciones) y el oro no encontraban su peso.
- El filtro es `select_candidatos_ia(..., reentrada=True)`, que suma el libro de esa salida. No hizo falta
  `get_reentry_candidates()` en `PlanInversion` ni `DataHub.system_alerts` (no existe): el aviso entra por
  `add_alert`, con `dedup_key` por símbolo y recordatorio semanal mientras siga calificando. Corta comprándola o
  marcándola `✗`. El `Doc/reentry_scanner_design.md` que citaba el ítem no existía.
- Hoy califica una sola: ACI, 37% bajo el costo, en un sector que no está saturado.

**#117 — `diaria_cnv` sin precios del 2026-11-06, el 11-09 y el 11-10 — CERRADO, sin código.**
- CNV no publicó planillas con datos de esos días: su página lista 3.236 planillas desde 2020 y salta del 5 al 11
  de noviembre. La carga no falló.
- El ítem los daba por hábiles con el calendario de lunes a viernes. Argentina tiene muchos feriados y no sigue el
  calendario de EEUU: un día de semana sin planilla de CNV es un día sin operación local, no un hueco.
- El relleno automático ya lo trata así: `tmp/cnv_huecos.json` marca el 9 y el 10 como sin planilla y no los
  reintenta. El 6 no figura porque la descarga diaria, al pedirlo, tomó la fecha siguiente con planilla, el 11.
- Sin efecto en el valor: el precio del 11-11 trae el devengo de esos días y el índice de referencia se acumula
  sobre su propia serie. La diaria y la performa de las dos cuentas FCI quedan con tres puntos menos, como en
  cualquier feriado.

**#115 (2) — La performa podía quedar escrita con un día incompleto y nada la corregía — CERRADO.**
- `proceso_update_performance` compara, en cada ciclo y en todos los vehículos, el `costo_base` de la performa de
  los últimos 30 días con la suma de la diaria del mismo día. Desde el primer día distinto borra la performa
  (`purgar_desde(..., diaria=False)`) y la reescribe en la misma pasada.
- Va en el escritor y no en el validador: cubre los bancos y BotCrypto, no retrocede el schedule y corre una vez
  por cierre.
- La historia no se reconstruye (decisión del usuario): Stock 2025-12-08 a 2026-05-15, Crypto 2025-12-18 a
  2026-01-08, Santander 10 días de julio y agosto, BotCrypto 1 día.
- Antes de activarlo se corrió en solo lectura sobre las 5 cuentas: nada que borrar.

**#114 — La suma del filtro `diaria_app` podía sacar entero a un símbolo vivo — CERRADO.**
- La consulta trae la posición y los movimientos del mes en filas separadas (`UNION ALL`, sin la suma exterior).
- Medido con la consulta vieja en fechas de muestra del último año: sacaba con posición viva a ABEV, PBR y SWK en
  Stock, a FBA Horizonte en BBVA y a Supergestión MIX VI en Santander.
- No dejó daño: en los días hábiles esos símbolos tienen fila en la diaria y en la performa; las demás fechas eran
  fines de semana. Hoy la consulta nueva da los mismos vivos que la vieja en las 5 cuentas.

**#108 y la mitad (1) del #115 — `Agente_PerformaValidator` validaba Crypto con la cuenta de Stock — CERRADO.**
- Cada pasada toma su cuenta con `get_sesion_by_vehiculo`. Antes la pasada Crypto repetía la de Stock (cada detección
  salía dos veces en `agentes.log` y reseteaba `diaria_Crypto`) y la diaria de Crypto no se validaba nunca.
- Antes de activarlo se corrieron en solo lectura las consultas del validador contra la cuenta de Crypto: nada que
  purgar. La mitad (2) del #115 sigue abierta.

**#104 — Tablas de respaldo sin política de retención — CERRADO.**
- **Regla, decidida por el usuario el 2026-12-07:** una tabla de respaldo se borra cuando se valida el cambio que
  respalda. No espera a un release.
- Las cinco `*_bak_*` del ítem (`incidencias_bak_20260906`, `fin_txn_cat_bak_20260913`, `fin_rules_cat_bak_20260913`,
  `fin_categories_bak_20260913`, `fin_statement_imports_bak_20260926`) ya no estaban en la BD el 12-07.
- Quedan `bk_fba_diaria_20261207` y `bk_fba_performa_20261207` (116): se borran cuando la performa BBVA.ARS se
  reescriba desde el 10-15 y se verifique.

**#116 — La diaria difería del libro en FIRY y FBA RENTA FIJA PESOS II — CERRADO.**
- **FBA RENTA FIJA PESOS II: la causa era el filtro de `diaria_app` anterior al 2026-11-23.** Después del rescate
  total del 10-07, pasados 10 días la consulta dejó de traer el rescate y conservó la compra del 10-02 por ser del
  mes en curso. `completa_diaria` escribió 104.371 cuotapartes con 931,14 de costo del 10-08 al 10-30: 16 filas,
  unos 935 USD por día. La performa BBVA.ARS lo arrastró del 10-15 al 12-03, y el 11-02, cuando el fantasma
  desapareció, marcó −10,09 %. Del 10-08 al 10-14 estaba bien: se calculó antes de que entraran esas filas.
- El código de hoy no lo repite: la consulta arranca en el movimiento vigente en la última fila del símbolo en la
  diaria, que es el rescate. `diaria_app`, corrido el 12-07, ya no trae el símbolo.
- El usuario borró el 2026-12-07 las 16 filas y la performa desde el 10-15 (32 filas), con respaldo en
  `bk_fba_diaria_20261207` y `bk_fba_performa_20261207`. La performa la reescribe `proceso_update_performance` en
  el próximo ciclo de BBVA. Simulado en seco, escribe 33 filas del 10-15 al 12-04 sin días saltados, y el 11-02
  queda en −3,34 %. Los respaldos se borran cuando se verifique la reescritura.
- **FIRY se deja como está:** +1 unidad en 78 días, entre el 2021-06-22 y el 2026-09-30. Repararlo era
  reconstruir la diaria de Stock desde el 2021 por una unidad.

**#103 — Dos filas duplicadas en `booktrading` — CERRADO.**
- Se borraron ADAUSDT id 984, con el mismo tradeId `488521576` y el mismo hash que la 970, y ARS-0001/USDT id
  5346, la orden de la 5329 releída el 2026-11-02 con la hora corrida una hora: mismo `idtrans`, otro hash. Lo
  hizo `AppTest/run_fix_bt_duplicado.py`, que generaliza el script de FIRY: valida que las dos filas sean el
  mismo trade, guarda la borrada en `tmp/` como INSERT y recalcula stock y costo. ADA pasó de 2935,44 a 2890,24
  y su `basico` de 0,410760 a 0,410302, el mismo valor que quedó en `otros_activos.avgcost`. USDT pasó de
  61421,45 a 61360,75 y su `basico` de 1009,43 a 1008,80.
- **Dos correcciones al texto del ítem.** `recalculate_cost_chain` recalcula la cadena entera, no "desde el
  `sec` de la fila borrada". Y "el código ya no las puede crear" era falso para ARS y VES: guardaban el `advNo`
  del anuncio P2P, que se repite entre compras distintas, y por eso quedaban fuera del guard. Desde `dd2ef64`
  la carga guarda el `orderNumber` y el guard cubre ARS y VES. Las filas viejas conservan el `advNo`, así que
  los 15 grupos de ARS y el de VES con `idtrans` repetido no son duplicados.
- TLRY 937 y 2024 tampoco son un duplicado: son dos trades, y la 2024 lleva el execID de la 937. Es el caso (b)
  del 92, que sigue abierto.
- **En ADA había además, de antes de este arreglo, ventas por 32,76 sin imputar a ningún lote.** El usuario
  corrió `AppTest/run_recalc_lots.py --apply` el 2026-12-07: 13 filas corregidas, el `sell` imputado es igual a
  las ventas (1980,60) y los lotes vivos al neto de la cadena (2890,24). No cambia stock ni costo. Los 63,38 de
  diferencia contra el broker son staking, que el libro no registra. `diaria_performance` de ADA conserva los
  45,2 de más desde el 2024-04-30, unos 5,5 USD de valor: no se reconstruye.

**#116 — Un símbolo en cuarentena se reconstruía con el estado final del libro — CERRADO en esa parte.**
- `carry_forward` (`Modulos_Comunes.py`) escribía la última fila del libro en todas las fechas posteriores a la
  última fila del símbolo en la diaria. En una reconstrucción eso copiaba hacia atrás la cantidad y el costo
  finales. PBR quedó con 22 unidades del 10-01 al 11-10, cuando el libro tenía 20, 0, 5 y 13, y sin los 150,98 de
  `gprealizadas` de la venta del 10-14.
- Ahora cada fecha toma la fila del libro vigente ese día, con la ganancia y la comisión de sus movimientos.
  Después del último movimiento solo sigue si queda posición abierta. Esto cierra también el punto abierto de
  CLAUDE.md: una venta en cuarentena ya no pierde su `gprealizadas`. Se probó con PBR y BP en cuarentena simulada.
- El usuario corrió `run_rebuild_diaria_cartera.py --desde 2026-10-01` el 2026-12-07. Corrió con el código
  anterior, pero sin cuarentena vigente, así que PBR bajó precios reales. Se verificó contra el libro desde el
  09-01. En Stock solo difieren los días de venta total, que son así por diseño, y FIRY antes del 10-01. PBR
  coincide fila por fila con la prueba: 20, la venta del 10-14 con 150,98, 0, 5, 22 y 51 con costo 927,90.
  `performa_inversion` de Stock tiene 50 días hábiles seguidos hasta el 12-04.
- FIRY y FBA RENTA FIJA PESOS II siguen en el 116: tienen el mismo síntoma, pero otra causa. Se cerraron el
  mismo día: ver la entrada de arriba.

### v7.2 — 2026-12-06

**#106 — Histórico global de CMC para los votos cripto de mercado — CERRADO sin cablear nada.**
- El Fear & Greed cripto se midió sobre 8 años (alternative.me, sin clave): 3225 días contra la cesta
  equiponderada de los 17 pares de la cartera sin stablecoins, entrando al cierre del día anterior al índice. No
  pasa. Spearman +0,042 a +1d y +0,084 a +7d, el signo contrario al de la spec, que lo trata como contrarian.
  Después de codicia (> 80, 149 días) la cesta rinde +8,43% a 7 días; después de miedo (< 25, 696 días), −0,16%.
  El signo lo pone casi solo 2021: año por año la correlación a +7d es negativa en 6 de 9 años y nunca supera el
  ruido. Describe el régimen, no lo anticipa. Salvedad: los pares son los de la cartera de hoy, que sobrevivieron.
- Dominancia BTC y Market Cap Trend no se miden. La fuente evaluada es CMC, y su plan Basic (gratuito) trae un
  año de historia diaria, que es un solo régimen. Con el Fear & Greed el resultado agregado y el de cada año se
  contradijeron, así que un año no alcanza para distinguir describir de anticipar.
- Los tres son votos de mercado: un mismo día dan el mismo valor a todos los pares, así que en la Señal Cripto
  no cambiarían el orden. Si algún día se quiere contexto de mercado agregado, su lugar es el régimen
  (`_check_market_regime`, modo autónomo), y eso es diseño nuevo, no este ítem.
- De paso se verificó que el `setup_fear_greed()` de la app es el índice de CNN, de acciones, y no sirve para
  cripto. No hay sesión de CMC en `sesion` y no hace falta crearla.
- Los tres votos quedan marcados en [[spec-convergia]] § 5.3. El script de medición fue de una corrida y no quedó
  en el repo.

### v7.1 — 2026-12-06

**#79 — Migrar la app a la guía de estilo — CERRADO.**
- Se migraron la familia Setup (`13bd1a0`: Riesgos, su editor y los botones de Variables de Entorno, que la
  guía daba por migrados) y `MyMessageBox` (`2fa7fb4`), que deja el celeste por `bgcolor`/`fgcolor` de
  `DataHub.colors`: decisión del usuario, cambia la cara de sus 83 llamadas.
- El resto de la app (popups de órdenes, Screener y Consenso, System, BotCryptoUI, WidgetVehiculo, la barra de
  DashMain, Análisis, Finanzas y el Chatbot) no tiene ítem propio: se migra cuando se toque por otro motivo,
  con las reglas y las excepciones de [[spec-style-guide]].

### v7.0 — 2026-12-05

**#121 — Partir `Modulos_Mysql.py`: una clase por archivo — CERRADO.**
- Fase 3 del [[plan-refactor]]. `Modulos_Mysql.py` pasó de 9.746 a 872 líneas y quedó solo con `BDsystem`. Las
  otras 8 clases salieron tal cual a `Mysql_<dominio>.py`, con import directo y sin reexportar, en tres commits:
  `83ce883` (3a, las 5 clases chicas), `5a91708` (3b, `MarketScreen`) y `be0ce0f` (3c, `PlanInversion` y
  `RepositorioOportunidadesBuySell`).
- El segundo corte se diseñó con graphify corrido de nuevo después del 3c. El 13F sale de `MarketScreen` a
  `Fondos13F` (`Mysql_13F.py`, `faef055`) con instancia directa. El libro y las órdenes salen de
  `RepositorioOportunidadesBuySell` por herencia, sin cambiar los llamadores: a `BookTrading`
  (`Mysql_BookTrading.py`, `7f56b36`) y a `OrderTrader` (`Mysql_OrderTrader.py`, `59e0123`).
  `Mysql_Oportunidades.py` queda con 514 líneas.
- No cambió el comportamiento: cada método movido es byte a byte el de HEAD y la app arrancó con cada paso. Se
  borraron 5 métodos sin llamadores, 4 del 13F y `min_fec_booktrading`.
- `export_hijo.bat` no copia `Mysql_OrderTrader.py`: la versión hijo está en pausa, y retomarla lo incluye
  ([[ref-instalacion-hijo]] § "Pausada el 2026-12-05 — cómo retomar").

### v6.9 — 2026-12-01

**#97 — `select_otros_activos(symbol=...)` ignoraba `account` — CERRADO.**
- La rama por símbolo filtra por `cuenta` cuando llega `account`. En los 4 pares que comparten B0000001 y B0000002
  (FILUSDT, ICPUSDT, VETUSDT, XRPUSDT), cada cuenta recibe ahora su fila. Sin `account` el método se comporta igual
  que antes.
- Pasan la cuenta los tres llamadores que no la daban: `ib_offline_sync` (`Class_customer.py`), la oportunidad de
  `Class_DashBot.py` (la cuenta de la fila de la oportunidad) y la carga de posiciones Crypto de `DashMain.py`, que
  además inserta en la cuenta propia y no en el `B0000001` por defecto.
- Con el filtro en el origen sobraban dos compensaciones que miraban la cuenta de la fila devuelta, en
  `insert_otros_activos` y `_resolver_fondo_fci`, y se borraron. `update_otros_activos` guardaba la tupla entera en
  `found`, que siempre era verdadera, y ahora toma el booleano.
- **Hallazgo:** el respaldo IB→yfinance (`ib_offline_sync`) llamaba al método sobre `BDsystem`, que no lo tiene. Falló
  en cada corrida desde `8b0e446` (2026-05-26): son las 55 líneas `'BDsystem' object has no attribute
  'select_otros_activos'` del log. Ahora usa `PlanInversion` con la cuenta.
- Se dejan sin cuenta, a propósito, la rama FCI de `get_yfinance` (`Class_DataFrame.py`) y `get_yf_CNV`: leen la
  identidad del fondo (`descripcion`, `codCAFCI`), que es la misma en todas las cuentas.
- Ninguna posición Crypto ni FCI viva queda sin fila propia en `otros_activos`, así que ningún llamador pierde un dato
  que antes leía de otra cuenta.
- ~~**Queda abierto:** el `objetivo` de B0000002 sigue con los valores del 2026-11-06, porque `Agente_ObjetivoCrypto`
  refresca solo la cuenta de la sesión.~~ **Cerrado el mismo día:** `sync_objetivo_cartera` recorre las dos cuentas de
  Binance con `_pares_por_cuenta()`. B0000001 sigue con sus pares activos de `inversion` (19) y B0000002, que no escribe
  en `inversion`, con sus filas de `otros_activos` (6), las mismas que carga el bot. Se aplica en la próxima corrida
  del agente después de reiniciar la app.

**#101 — la fórmula de `inst_score` decía cosas distintas en tres lugares — CERRADO.**
- La fuente es el código de `sync_13f_scores` (`Class_InstitucionalScore.py`). El docstring de `consenso_score.py`
  remite ahí y repite la fórmula de cuatro términos. Se borraron las constantes `INST_SCORE_W_*`, que nadie usaba y
  pesaban 0,40/0,40/0,20.
- El `COMMENT` de `market.inst_score` ya tenía la fórmula vigente. `spec-consenso.md` también, pero describía el
  ownership como el ratio propio `fh_total_shares / floatShares`, eliminado el 2026-11-07. Se corrigió y la reversión
  quedó anotada.

**#109 — los deslistados seguían en `market` y entraban a la foto semanal — CERRADO.**
- La corrida forzada del 2026-12-01 a las 07:29 evaluó 1.360 símbolos en 6 lotes y borró 296: 57 deslistados y 239
  fuera del universo (162 `fondo_cerrado`, 43 `no_maduro`, 32 `sin_sector`, 2 `otc`). `market` de Stock quedó con
  1.064 filas, y `Asset Management` pasó de 207 a 46. Ninguno de los 296 tenía posición viva.
- Los 57 deslistados se confirmaron con la historia de precios de yfinance, con KO de control: ninguno operó en los
  últimos 7 días. MERC, que el quote omite, salió como `no_maduro`, no como deslistado. Salieron los 22 testigos, BKH y
  WBS incluidos.
- Los 57, porque no quedan en ningún otro lado (BACKLOG 119): AL BBU BIPC BKH CCLDO CMU CSAN CSGS CUBA CVGW CXE CXH EA
  EEX ESGRO ESGRP EXPI FCT FDP FFIC FGFPP FITBO HTBI HTBK IROQ KTF LANC LBRDP LXFR LXP MCR MPX MRCC MVO NATH NFBK NOM
  NQP NSA NWE NXJ PKST PMD RMAX SCVL SEE SEM SILA SLP TECTP TGNA TPTA TWO UBFO UTZ VFL WBS.
- **Fotos:** se borraron de `valoracion_historia` las 592 filas de las fotos del 2026-11-23 y del 2026-11-30 cuyo
  símbolo ya no está en `market`, y se repusieron BKH y BIPC en la del 11-23: cotizaban el día de la foto, y por
  `plan-valoracion.md` § 8 un deslistado posterior a la foto cuenta como pérdida, no se descarta. Quedan 1.060 y 1.058
  filas.
- **Cambio de enfoque respecto del ítem:** pedía borrar de las fotos todo lo que ya no estuviera en `market`. Eso
  descartaba también a los que se deslistan después de la foto, que es justo el sesgo de supervivencia que § 8 prohíbe.
- Lo que la corrida dejó ver y no resuelve (preferentes con sector, fondos `X` salteados, logs por símbolo mudos) pasó
  al BACKLOG 119.

### v6.8 — 2026-11-30

**#55 — Tech Alignment, voto temático por RSS — DESCARTADO, perdió vigencia.**
- El lugar del voto en el Consenso ya lo ocupa `Sent`, el sentimiento de noticias por símbolo (`975bf26`,
  `6890400`). De ahí viene que el alias se siga llamando `voto_tech_alignment` (`ConvergIA/ThemeMapper.py`).
- Del diseño por RSS no se construyó nada: ni `Scanner_Tecnologias.py`, ni los feeds, ni el mapa de temas a
  símbolos. El diseño queda en `spec-consenso.md` marcado como descartado.

### v6.7 — 2026-11-29

**#111 — `trazaDividends` de `market` quedaba vieja cuando Yahoo no traía dividendos — CERRADO.**
- ✅ La causa la cerró `fff34bb` (2026-11-23): `sync_dividend_status_screener` reescribe la traza siempre que
  la valoración decide, también cuando decide `N`, y el trailing ya no entra en la decisión. HPP, GIPR e ITRN,
  testigos del ítem, ya terminan en 2026.
- Medido el 2026-11-29: 82 de 1.354 filas tienen traza anterior a 2025. 66 todavía no pasaron por la rotación
  (150 cada 3 días, unos 27 días: completa hacia el 2026-12-20). Las otras 16 ya se recalcularon y siguen
  viejas porque la descarga viene vacía, y una descarga vacía no decide nada. Son todas `N`: preferentes,
  fondos cerrados y adquiridas, que saca `CleanupMarket`.
- BKH y WBS: el corte es de Yahoo, que ya no los cotiza. Se confirman en el control del 109. **Confirmado el
  2026-12-01:** salieron como deslistados en la corrida de `CleanupMarket` (v6.9, #109).
- HMC, MUFG, TAK, KT y CEPU sin pagos de 2026 en yfinance: es límite de la fuente, anotado en
  `plan-valoracion.md` § 9.3.

**#113 — un cambio de ticker dejaba la fila vieja de `market` con `encartera = 'N'` — CERRADO.**
- ✅ `MarketScreen.baja_excartera_sin_operaciones(account)` baja a NULL la ex-cartera sin operaciones en
  `booktrading`, y `dividends_en_market_stock` la llama en cada ciclo de Stock con una alerta `datos` por
  símbolo. Cuando un ticker cambia, `rename_symbol` lleva las operaciones al nuevo; el viejo, que puede tomar
  otra empresa, queda sin historia. Es el criterio que destapó GOLD (*Gold.com*, mientras la Barrick que tuvo
  la cuenta está en `B`).
- La otra opción, un cambio de cusip en `audit_portfolio`, no servía: recorre solo `encartera = 'Y'` y
  completa el cusip solo cuando falta, así que nunca ve una ex-cartera.
- Preventivo: el dato de GOLD ya estaba arreglado a mano (`plan-valoracion.md` § 9.4) y las 22 ex-cartera del
  2026-11-29 tienen operaciones.

### v6.6 — 2026-11-19

**#107 (pasos 1 y 2) — la Consulta IA del Asistente responde con la cartera real — CERRADO.**
- ✅ ítem 107, paso 1 — los íconos tienen cada uno su vista: 333 = Sugerencias (oportunidades, Telegram,
  detalle del teletipo) y 334 = Consulta IA. El reemplazo del "⏳ Analizando..." borra desde la marca
  `ultimo` de su propia área y ya no puede pisar una tarjeta. La tarjeta de oportunidad muestra una fila por
  decisión y las cantidades cripto ya no salen 0,0.
- ✅ ítem 107, paso 2 — `Class_AsesorIA.AsesorCartera` reemplaza al Haiku con 20 precios: Opus 5.5 con una
  foto de la cartera congelada 30 min (por vehículo, con Consenso, Fear & Greed y deuda real) y 4 tools de
  solo lectura (lotes, votos del Consenso, traza de decisiones, oportunidades vigentes). `DataHub.deuda_real()`
  es ahora la fuente única de la deuda que leen el chat y el panel de Finanzas. Costo medido ~4-10 centavos
  por pregunta. **El usuario aprobó mandar montos a Anthropic** (excepción a "datos financieros propios nunca
  en terceros"). Probado contra la BD y con la API sobre una cartera ficticia; **la UI real y una pregunta con
  la cartera real quedan para verificar en vivo**. Detalle en [[design-agente-ia]] § "Asistente de Inversión".
- Hallazgo del mismo trabajo: en `kpi_snapshot` la clave `fear_date` es vieja (nadie la escribe; la vigente
  es `fear_ts`), y `vix` es el componente de volatilidad del Fear & Greed de CNN (0-100), **no el VIX**.
  La foto del chat ya lee las claves correctas.

### v6.5 — 2026-11-14

**#84 — el EXIT de Preservation cancelaba en el broker aunque el vehículo estuviera en DRY-RUN — CERRADO.**
- ✅ ítem 84 — la rama EXIT de `_preservation_run_vehiculo()` ahora mira `self._preservation_dry_run` antes
  de cancelar: en simulación loguea `[DRY-RUN] [EXIT] … cancelaria la orden N` y **no toca ni el broker ni
  el estado**. En el mismo cambio entró la **histéresis de salida** (`parameters.preservation.histeresis_salida`,
  default 0,5): un STOP vivo se cancela recién cuando el ROI o la ganancia caen bajo la mitad de su umbral de
  entrada; en la banda intermedia se conserva sin subirse. **El 0,5 no está calibrado** — nunca hubo un STOP
  real cruzando el umbral contra el que medirlo; `1.0` devuelve el comportamiento anterior. Compila, **no
  probado en vivo**: hoy no hay `order_id` en `preservation_state.json`. Con esto la guarda deja de bloquear
  la salida del DRY-RUN; los demás pendientes de esa lista siguen en [[design-preservation]] § "Lo que falta
  antes de sacar el DRY-RUN". Detalle en § "El EXIT respeta el DRY-RUN y tiene histéresis".

### v6.4 — 2026-11-10

**#100 — el `inst_score` se calculaba con un ownership que podía ser de ayer, y nada forzaba el orden.**
`sync_13f_scores` **lee** `inst_ownership_pct` para su término del 40% y no lo escribe: lo escribe
`sync_institutional`. Los dos son `@wait_rate(86400)` independientes, pero el score lleva
`ventana=(0, 6)` y el ownership no, así que la hora del ownership deriva cada día y tarde o temprano
cae dentro de esa franja. Medido el 2026-11-07: **1.172 de 1.294 scores** calculados contra el valor
del día anterior.

- **Se eligió la opción (b) del ítem — saltear el turno — y la marca que hacía falta ya existía.** El
  `last_run` que `wait_rate(persist=True)` escribe en `tmp/agents_schedule.json` **es** la “última
  corrida de ownership”. Sin columna nueva, sin unir los dos agentes.
- **El tope de 48 h es lo que hace viable la (b).** De los 1.185 símbolos con `fh_count > 0`, **37 no
  tienen ownership en Yahoo nunca** (AL con 524 fondos, SEE 509, NSA 446, TGNA 388): diferir sin techo
  los deja sin score de forma permanente. Pasadas las 48 h se calcula igual y se loguea a ERROR.
- **Diferir cuesta 24 h**, no menos: la `ventana=(0, 6)` le da al score una sola oportunidad por día.
- **El costo medido es bajo:** un `inst_score` NULL se lee como `0.0` (`Class_Screener.py:1965`) y **no
  entra a los 7 votos del Consenso** — solo apaga el `Inst Señal` de la ventana de cartera.
- **Fallback seguro:** si `read_json_tmp` no encuentra el JSON devuelve `{}`, `ts_own` queda en 0 y la
  guarda no se aplica. Ante la duda calcula; el pipeline no se bloquea por no poder leer una marca.
- Verificado en vivo: ownership de 18,7 h → calcula; simulado a 30 h → `DIFERIDO (ownership de hace
  30.0h)` sin tocar BD.
- **Punto de atención:** el log del agente ahora termina con la nota (`DIFERIDO (…)` /
  `OWNERSHIP VENCIDO (…)`), así que `símbolos=0 actualizados=0` deja de leerse como un fallo.
**El duplicado no era una orden doble: era peso de mas en el entrenamiento.**
- ✅ **#102 — nada chequeaba si un `hash_id` ya se habia ejecutado, y el dano estaba en otro lado del que decia el titulo.** El item hablaba del riesgo de autorizar dos veces la misma venta; **eso no podia pasar**: `marcar_oportunidad` hace `UPDATE ... WHERE hash_id = %s` **sin LIMIT**, asi que una sola decision mueve el grupo entero — por eso 12 de los 15 grupos traen estado y etiqueta identicos. Lo que si estaba danado es el **dataset IA**, que sale de la misma tabla: tras el filtro `recomendado in [1, -1]`, buy tenia **122 filas con 12 excedentes (9,8%)**, con FIRY pesando 4x y UUUU 3x. Medido el 2026-11-10: 370 filas, 352 hashes distintos, **15 grupos** (13 buy, 2 sell)
- ✅ **El titulo explicaba 2 de los 18 excedentes.** NOMD y PBR —los dos casos que nombraba el item— duplican `ejecutada` + `pendiente`; los otros 13 grupos duplican **dentro del mismo estado**. La causa comun es una sola: el fallback de `actualizar_oportunidad*` filtra `estado = 'pendiente'`, asi que una fila ya cerrada queda invisible, devuelve "no existe" y nace otra pendiente con el mismo hash
- ✅ **Cerrado por los dos lados** (`Modulos_Mysql.py`): `obtener_por_tipo` agrupa por `(hash_id, recomendado)` — no por `hash_id` solo, porque `MAX(id)` elegiria la fila mas nueva, que en 3 grupos es la propuesta sin cerrar y no el hecho consumado (se perdian VGSH rechazada, NOMD y PBR ejecutadas) — y `ya_existe_hash()` corta `insertar_buy` / `insertar_sell` si el hash ya esta en **cualquier** estado. Buy pasa de 122 a **110** decididas, sell queda en **125**, cero grupos duplicados en los dos datasets
- ℹ️ **La pregunta abierta del item queda respondida: `fecha` entra en el hash**, asi que otro dia da otro hash (FIRY sell 17 dias / 18 hashes) y bloquear por hash existente **no bloquea la recurrencia legitima**
- ⚠️ **Punto de atencion — el UNIQUE que proponia el item no se puede poner.** `UNIQUE(hash_id)` abortaria con 1062 el `UPDATE ... SET hash_id` de `actualizar_oportunidad*`, que reescribe el hash de las pendientes sin LIMIT: **3 grupos buy (AMT, BTI, CIG) tienen hoy dos pendientes bajo un mismo hash**. Y `UNIQUE(hash_id, estado)` no cubre los casos `ejecutada` + `pendiente` medidos. El guard vive en codigo, no en la BD
- ⚠️ **Punto de atencion — reentrenar Buy va despues de esto.** El dataset cambio de 122 a 110 filas decididas; las metricas del pkl vivo (`n_samples 111`) describen un dataset que ya no existe
- ℹ️ **Defecto lateral, no arreglado:** `obtener_id_por_hash` usa `fetchone()` **sin `ORDER BY`**, asi que con dos filas del mismo hash devuelve una indeterminada. Inocuo hoy porque `marcar_oportunidad` las toca todas

### v6.3 — 2026-11-10
**Un ítem se retiró sin ejecutarse, porque no era trabajo pendiente:**
- ✅ **#105 (posicionamiento Binance) — pedía acumular la serie de futuros y decía "no se hace todavía". Quedó revertido el 2026-11-09** (`27a1bf7`): la acumulación se construyó, y no por el ítem sino porque la **Señal Cripto** necesitaba un eje medible. Hoy están `crypto_positioning` (upsert por `(symbol, fecha)`), `Agente_CryptoPositioning` cada 24 h y `senal_cripto()` persistiendo `market.consenso_tag` / `consenso_suma`. Medido el 2026-11-10: **558 filas, 18 pares, 2026-10-09 → 2026-11-08**; 18 de los 19 pares con tag (8 TENDENCIA, 6 NEUTRO, 4 ALERTA). El 19º es **FDUSDUSDT** — stablecoin contra stablecoin, sin perpetuo en Binance, NULL a propósito
- ✅ **Se retira en vez de quedar abierto hasta 2027.** Lo que seguía pendiente era la *medición* a 6 meses, que no se puede tocar hasta mediados de 2027. Un ítem intocable durante medio año no es un pendiente: la advertencia vive ahora en [[plan-market-crypto]] § 4.4, que es donde se va a leer cuando alguien pregunte de dónde salió el umbral
- ⚠️ **Punto de atención — el riesgo que se movió, no se resolvió.** `consenso_tag` guarda **la misma cadena** para Stock y cripto, pero en Stock son 7 votos con historia y en cripto **1 eje de un solo régimen** con un umbral de 0,50 **no calibrado contra resultados** (los cortes 0,40/0,50/0,60 dan los mismos 12 votantes de 18). Si el modo autónomo lee ese tag sin la distinción, opera un indicador técnico disfrazado de consenso
- ⚠️ **La serie no se audita desde la tabla.** `crypto_positioning` no tiene columna de inserción y el upsert sobrescribe: un mes sin corridas se ve igual que un mes con el endpoint repitiendo. La única fuente de cuándo corrió es `agents_schedule.json`. El último dato es el 11-08 y **no es hueco** — el agente corrió el 11-09 a las 11:11 y la serie va con un día de rezago
- ℹ️ **Defecto del archivo, no del ítem: el número 105 estaba usado dos veces.** El historial de v6.2 ya cierra un **#105** distinto (las credenciales vivas en el repo público). El próximo ítem nuevo arranca en **107**

### v6.2 — 2026-11-07
**Dos ítems nacieron y se cerraron el mismo día: el error de BD que se leía como "no existe", y las credenciales vivas en el repo público:**
- ✅ **#98 — `MarketScreen.select()` devolvía `[], []` tanto si no había fila como si la consulta falló, y `update_tabla_market` leía eso como "no existe" → insertaba.** Es el segundo camino del duplicado de FIRY (el primero, el `account` que no se pasaba, se cerró en `cbab1d4`). Los tres `except` de la clase hacían `print()` a stdout, así que un fallo de BD no dejaba rastro en el log rotativo. **El arreglo no fue "update primero, insert si False": `update()` tenía la misma confusión** —`False` significaba a la vez "la fila no existe" y "falló la BD"—, así que mover la decisión sin separarlas solo movía el defecto. Hoy `update()` devuelve **`True` / `False` / `None` en error** y `update_tabla_market` corta en `None`. **Por qué es seguro:** `update()` siempre escribe `timestamp` con `datetime.now()`, así que **rowcount ≥ 1 cuando la fila existe** → rowcount 0 solo puede ser "no existe"; y de los 8 llamadores de `update()` **solo `Class_InstitucionalScore.py:141` lee el retorno** (`if ok:`), donde `None` es falsy exactamente como el viejo `False`. Efecto lateral: **una consulta menos por símbolo** — el `select()` previo desapareció del camino. El contrato `[], []` de `select()` se dejó intacto a propósito: tiene **11 llamadores** y hacerlo `raise` o `None, None` los rompe a todos.
- ✅ **#105 — ocho archivos trackeados llevaban credenciales vivas; siete eran código muerto.** Verificado uno por uno que **nadie los importa** antes de borrar: `AppTelegram/WilBot.py`, `AppTelegram/chatbot_telegram.py`, `AppIA/anthropic_basico.py`, `AppCrypto/binance_websocket_bk.py`, `AppCrypto/reconet_user_data_stream.py`, `AppCrypto/Api_rest.py`, `AppTest/order_binance.py` y `AppStock/massive_RESTClient.py` (stub de 21 líneas con dos keys literales). Las plantillas `AppCrypto/config.ini` y `AppTest/config.ini` quedaron con los valores en blanco, conservando los comentarios. `AppOliday/credentials.json` —cliente OAuth de Google— **no se borró, se destrackeó** (`git rm --cached` + `.gitignore`): sigue en disco porque `AppOliday/Class_Calendar.py` lo usa, aunque nada fuera de `AppOliday/` importe ese módulo. **Barrido de cierre:** ningún `.pem`/`.key`/`.p12`/`.pfx`/`keysSeguridad`/`id_rsa` está trackeado, y los tres aciertos de `Class_ApiBinnace.py` son código (`serialization.load_pem_private_key(...)`), no secretos.
- ⚠️ **Punto de atención — borrar el archivo no lo borra del historial.** `gutierrezw/MyPython` es **público** y las credenciales siguen en los commits anteriores. Lo único que cierra la exposición es **rotarlas en el proveedor**, y eso es del usuario: la key de Anthropic, el segundo bot de Telegram (id 7517894179) y la passphrase reusada. Pendiente de decisión aparte: pasar el repo a privado y reescribir el historial. La rotación de Binance de BotCrypto (B0000002) quedó **diferida a pedido del usuario**.
  **Actualizado el 2026-12-07:** el historial se reescribió (v7.3); la rotación sigue pendiente. Ese mismo día se borró
  `AppOliday/` entero, `credentials.json` incluido, porque el proyecto quedó abandonado.

### v6.1 — 2026-11-05
**El backfill de `diaria_cnv` quedó cerrado: de 218 huecos a 1, y el que queda no existe en la planilla:**
- ✅ **El backfill va por fecha, no por fondo.** `AppTest/run_backfill_cnv.py` (gitignored): una planilla trae los ~180 fondos de las dos depositarias, así que son **85 descargas en vez de 1350**. Ese es el motivo de no usar `backfill_historico_cnv`, que baja la planilla completa para extraer un solo `codCAFCI` — y que además tiene **0 call sites**. El script replica el filtro de filas de `load_EXCEL_TBdiaria_CNV_` (depositaria ∈ BBVA/Santander, `V_anterior > 0`, `Fecha != 0`) y parsea con el `_parse_cnv_row_fn` que ya existía. A propósito **no** toca `otros_activos.idcrypto` ni llama a `sync_cnv_superfondos`: escribe histórico, no sincroniza padrón.
- ✅ **Descarga en su propio `APPOO_TMP`** (`AppTest/tmp_cnv_backfill/`) para no pelear con el watcher de 90 s de la app, y borra cada Excel apenas lo carga — los datos quedan en MySQL, el directorio no acumula nada. Reanudable por `procesadas.json` / `sin_planilla.json`.
- 📏 **Resultado:** 85 fechas, **12.781 filas escritas**, **14 sin planilla**, **0 fallidas**, ~175 min (~110 s por fecha — el costo es Selenium abriendo el sitio de CNV una vez por fecha, no la carga del Excel). Cobertura final de los 16 fondos: **15 en 206/206 fechas**, `287` en 205. Se escriben ~180 filas por fecha y no 16 porque el filtro admite todos los fondos de las dos depositarias.
- ⚠️ **El hueco que queda es de CNV, no nuestro.** El 18-08 la planilla trae **176 filas** y `287` (FBA Renta Fija Pesos II) no es una de ellas. No hay nada que descargar, así que no se reintenta.
- ✅ **Ítem 73 cerrado.** Lo único que quedaba era que `get_fechas_incompletas` saca el universo exigido de `inversion` — los **3 fondos en cartera** —, así que los otros 13 de `otros_activos` se siguen descargando dentro de la planilla pero nadie verifica su cobertura. Se cierra igual: son fondos de los que ya se salió, no alimentan ningún cálculo vivo, y el histórico que sí importaba quedó completo con este backfill. Si alguno vuelve a cartera entra solo al universo.
- ℹ️ **`861` es irrecuperable por diseño** — es el código previo al rename del padrón CNV, no está en `otros_activos` ni en el padrón, y el fondo vive hoy como `816` (206/206 completo). Lo único que lo menciona es `inversion.conid` de la fila 155.

### v6.0 — 2026-11-04
**`diaria_cnv` perdía días porque la planilla se elegía por fecha de publicación, no por la fecha de sus datos:**
- 📏 **CNV publica dos planillas por fecha de publicación y la fecha de los datos va en la descripción** (`... al 18 sep. 2026`). `descargar_cnv_hoy()` filtraba por la fecha de publicación (`fecha_dt`), tomaba la inmediata superior y bajaba cualquiera de sus dos documentos: al pedir el **18-09** llegaba `20260917_Planilla_Diaria_A..xlsx`, con la columna E en `17/09/26`. El día pedido quedaba sin cargar y el Excel reinsertaba uno ya cargado. Medido sobre los **3198 documentos** del sitio (1629 fechas, 2020-01-02 → 2026-11-04): **3198 descripciones parsean la fecha de datos, 0 fallan**, y el desfase publicación−datos va de **−29 a +366 días** — por publicación no había forma de acertar.
- 📏 **Huecos medidos antes de tocar nada:** **218 fondo-día de 3296 (6,6%)** en 2026 sobre los **16 fondos con `idcrypto`** de `otros_activos` de BBVA0001/SANT0001, **85 de 206 fechas incompletas**, **0 días hábiles sin ninguna fila** (las 14 fechas ausentes son feriados AR) y **0 duplicados** en `(codCAFCI, fecha)`. Las 3 concentraciones (`1048`/`1458`/`944`) no son fondos nuevos: tienen filas desde junio 2025 y 173–176 contra 475 de `287`/`943`. **Corregido el 05-11 — antes decía 631 de 3690 y 75 de 205:** contaba las 18 filas del universo, dos con `idcrypto` NULL (una es el bono AL30, no un FCI), así que 410 de los 631 eran fondo-día que **nunca** pueden tener fila. De las 85 fechas, **14 no tienen planilla** (feriados AR) → **71 descargables**.
- ⚠️ **La causa que este ítem declaraba era otra, y su fix propuesto no podía funcionar.** El ítem 73 decía "CNV publica tarde" y proponía "usar `update()` en vez de `insert_CNV()`". No hay tal `Agente_DiariaCNV` —el camino es `run_loads()` cada 90 s—, el atraso de publicación no explica que se baje la planilla equivocada, y **`DiariaCNV.update()` estaba roto**: llamaba a `self.select(...)`, que no existe en la clase (es `select_CNV`), y el `except Exception` se tragaba el `AttributeError`. Arreglado en el mismo commit; sin eso el upsert habría sido silenciosamente nulo.
- ✅ **Selección por fecha de datos** (`download_cnv_selenium.py`): `obtener_documentos()` expone `fecha_datos` parseada de la descripción con el `parse_fecha` que ya existía, y `descargar_cnv_hoy()` busca la coincidencia exacta. Si ese día no tiene planilla (feriado) cae a la inmediata superior **de datos**, para no trabar el avance de `last_insert_CNV() + 1`. Con dos planillas del mismo día de datos elige la publicada más tarde — la revisada. Verificado: pedir **18-09** ahora baja `20260918_...` con la columna E en `18/09/26`.
- ✅ **Relleno por cobertura, no por `MAX(fecha)`** (`DiariaCNV.get_fechas_incompletas` + `_rellena_huecos_CNV`). `last_insert_CNV()` es el MAX de **toda** la tabla, así que un fondo con fecha adelantada tapa los días que quedaron sin cargar para los fondos de la cuenta — por eso el hueco se busca contando codCAFCI activos por fecha y no por el MAX. Toma `account` porque el universo exigido sale de `inversion` (cartera), una fecha por ciclo de 90 s.
- ✅ **El `fecha_datos` del retorno de la descarga es lo que corta el reintento infinito.** `get_fechas_incompletas` no conoce los feriados argentinos, así que los lista como incompletos (a 200 días: 01-05, 25-05, 15-06, 09-07, 10-07, 17-08, 12-10, todos feriados, más el 13-05 que es hueco real). Si la descarga devuelve otra fecha de datos, ese día no tiene planilla y queda agotado de una: verificado con **12-10 → 13-10**. El contador vive en `tmp/cnv_huecos.json` y sobrevive reinicios.
- ✅ **`insert_CNV(upsert=True)` en los tres caminos que cargan la planilla** — la planilla manda sobre una fila parcial. `insert_CNV` sin el flag se comporta igual que antes.
- ✅ **`backfill_historico_cnv` tenía el mismo defecto en su segundo camino**: filtraba y ordenaba por `fecha_dt` y comparaba `last_insert_CNV(symbol, date=...)` contra la fecha de **publicación**, cuando `diaria_cnv.fecha` es la de los datos — el chequeo "ya existe" miraba un día distinto del que iba a descargar.
- ℹ️ **El código corregido no recupera los huecos ya existentes**, solo evita que se sigan generando. El backfill se corrió el 05-11 — ver v6.1.

**El panel de Stock mostraba la posición vieja después de una compra, y el dato fresco estaba en memoria sin usarse:**
- 📏 **No era la descarga ni la BD: era la latencia del snapshot del websocket.** FIRY se compró a las **20:20:14** (6 unidades, 96 → 102) y el panel siguió en 96. `inversion` ya tenía el valor correcto a las **20:27:15**. Las re-suscripciones del día, del log rotativo: **19:53:23** y **20:33:26** — entre la compra y las 20:33 no hubo ninguna, y a las 20:33 el panel pasó a 102. No había nada roto: siempre se actualizó, con hasta **40 minutos** de retraso.
- ✅ **El panel pasa a 1 minuto sin tocar ninguna frecuencia** (`DashMain.py`, `procesa_stock`). La cantidad y el costo son datos de *portfolio*: `api_vehiculo_iteractive()` baja las posiciones de IB cada **60 s** (`schedule_operativo`, `interval_sec=60`) y las deja en `self.assets` — de ahí salió el 102 que se escribió en BD. El código las pedía primero al mensaje de precio (campos `76` y `7292_raw` del `smd+`) y solo miraba `self.assets` si el precio venía en `0.0`; como traía 96, el valor viejo ganaba. Ahora sale de `self.assets` y **el mensaje de precio no queda como fallback**: una `position` en 0 no viene en el portfolio de IB, y si viniera, caer al snapshot sería volver al dato viejo. Los campos `76` y `7292_raw` siguen pidiéndose en la suscripción — no se tocaron, pero en el camino de Stock ya no los lee nadie.
- 🔎 **Por qué el valor viejo no se corregía solo.** `conid_inicio` es un caché por conid que conserva el **último valor recibido** de cada campo — `update_field()` solo escribe si el campo viene en el mensaje. IB manda el `76` en el snapshot de la suscripción y no lo re-emite al ejecutarse una orden, así que la única vía de refresco era re-suscribir. Y cada tick de precio volvía a escribir el valor viejo en `self.positions`: recargar desde la BD no habría alcanzado.
- ⚠️ **Descartado bajar `RESUB`** (los 2400 s de la re-suscripción). Habría acortado la espera por el camino equivocado: más carga al gateway, y el valor está calibrado contra la muerte del flujo a los 2694 s. Lo que faltaba no eran más snapshots, era leer el dato que ya teníamos.
- ℹ️ **Sin relación con `2a6b265`** (el eco de fila del treeview, de la incidencia del FCI), que fue la primera sospecha: ese commit iguala la **cantidad de filas** del treeview y el eje del Top 5, no toca valores. **Doc:** la reversión del 23-10 quedó anotada en `ref-datahub.md`, que seguía describiendo la re-suscripción como descartada.

### v5.9 — 2026-11-04
**El reconcile de lotes ya corrige, y el criterio para corregir es el propio detector (ítem 97 cerrado):**
- ✅ **`reconcile_lotes(account, aplicar=True)`** (`Modulos_Mysql.py`, en `RepositorioOportunidadesBuySell`) une las dos piezas que estaban sueltas. No hubo que acoplar clases: `RepositorioOportunidadesBuySell` **hereda de `PlanInversion`**, así que llama al detector `check_lotes_vs_position()` como método propio. `Agente_LotesReconcile` queda coordinador puro — una llamada, el log por símbolo y dos alertas (🔧 corregidos sin `dedup_key` porque cada corrección es un hecho único; ⚠️ pendientes con la `dedup_key` de siempre).
- 🔄 **Reversión del punto (2) del enunciado: no se programó umbral relativo.** El ítem pedía uno porque un umbral absoluto no distingue `GHSI` 0,0003 de `WKHS` 20,000009. Al implementarlo quedó claro que el umbral resuelve la pregunta equivocada: decide *cuándo intentar*, no *cuándo el resultado es confiable*. El criterio que se programó es **el propio detector**: se escribe solo si re-imputar deja el desfase por debajo del umbral de `check_lotes_vs_position()` **y** `sin_imputar` es cero. GHSI y WKHS quedan afuera porque el detector nunca los lista — su delta ya está bajo el umbral. El 0,01 se extrajo a la constante `PlanInversion._TOL_LOTES` para que el que detecta y el que decide usen el mismo número.
- ✅ **El desfase que el recálculo no cierra no se toca.** Si queda remanente `sin_imputar` o el delta simulado sigue arriba del umbral, no es un problema de imputación sino de datos —una compra o una venta que el libro no registra— y ahí reescribir `sell` reparte de menos sin dejar rastro. Se reporta con el motivo y la fila queda igual.
- ✅ **`recalculate_lots_chain(..., dry_run=True)`** simula sin escribir, y el `UPDATE` pasó a tocar **solo las filas que cambian**: antes reescribía las N filas del símbolo y devolvía `rowcount`, así que el conteo no distinguía recalculado de corregido y sellaba `updateStamp` en filas intactas. El dry-run es interno al mecanismo, no un modo de operación: toda corrección simula primero y escribe después.
- 📏 **Medido en seco sobre la cuenta (116 símbolos, 0 diferencias hoy): 16 símbolos cuadrados propondrían otra imputación.** B, BP, BTG, CIG, CVS, FIRY, HASI, INTC, KHC, PBR, RELX, SWK, T, TLRY, VALE y uno más tienen el neto correcto contra IB pero reparten el `sell` distinto de como lo haría el recálculo. Es la prueba de por qué el guardrail tiene que ser el detector: correr el recálculo sobre todo el libro reescribiría 16 cadenas que no tienen desfase.
- ⚠️ **Hallazgo de la misma medición: `CVS` sec=32 vende 10 unidades sin lote de origen.** El recálculo lo deja en `sin_imputar` y loguea a ERROR, así que si CVS llega a descuadrar el reconcile **no lo va a corregir** — es uno de los 5 símbolos con lotes sin cerrar que ya figuran en la nota de IB Reconcile (ABX, CCI, CVS, SHYG, T).
- ➡️ **Punto de atención que queda abierto:** el recálculo re-imputa **toda** la cadena del símbolo, no el tramo del desfase. Si alguno de esos 16 entra al reconcile, su reparto por lote cambia aunque el neto no se mueva, y `lotesGain`/`lotesGainLost` leen `cantidad - sell` → el ROI por lote se recalcula. No afecta `basico` (eso lo escribe `recalculate_cost_chain`) ni el total de la posición.

### v5.8 — 2026-11-04
**El reconcile de lotes vs IB cerró el ciclo completo: detectó, el saneamiento corrigió, y hoy mide cero (ítem 75 cerrado):**
- ✅ **`Agente_LotesReconcile` en producción y verificado contra el resultado, no contra el código.** `check_lotes_vs_position()` (`Modulos_Mysql.py:4967`) compara `SUM(cantidad - sell)` de los lotes vivos contra `inversion.position`; el agente (`Class_AgentManager.py:725`, `@wait_rate(86400, persist=True, nivel=2)`, registrado en `register_threads()`) loguea por símbolo y emite `add_alert(dedup_key="reconcile_lotes")` con el diagnóstico Flex de 90 días al lado de cada delta. Última corrida persistida **2026-11-03 16:52** en `deploy/tmp/agents_schedule.json`.
- 📏 **La traza de lo que midió:** incidencia **1869** con **12 diferencias** (ABX, BP, CCI…) desde el 25-07, 42 corridas; incidencia **1871** con **1** —`SNDL book=420.20 IB=410.00 Δ=+10.20`— desde el 07-09, 47 corridas. Hoy, replicando su criterio exacto sobre la cuenta entera: **40 símbolos, 0 diferencias.**
- ✅ **SNDL lo cerró la re-imputación del 31-10** (`af84aba`), no un saneamiento aparte: las **29 filas** del símbolo llevan el mismo `updateStamp` `2026-10-31 06:22:11.363993` — una sola pasada. El `,20` del desfase eran las **dos fracciones de 0,1** (sec 6 y 9, dividendo reinvertido de 2020) que habían quedado `activa='Y'` con `sell=0`; hoy están cerradas con `sell = 0.1` y los 16 lotes vivos suman 410 exacto. Incidencia 1871 marcada leída → el panel bajó a **6 pendientes**.
- ➡️ **Lo que el ítem 75 no incluía y queda abierto:** el agente **detecta y no corrige**. `recalculate_lots_chain()` (`Modulos_Mysql.py:7508`) existe y **nada lo llama automáticamente** — hoy la corrección es manual. Pasa al ítem **97**.
- 📝 **Del enunciado original quedó fuera el chequeo (1)** —`booktrading.stock` del último registro vs `inversion.position`—, que sigue en `AppTest/run_monitor_booktrading.py`. El propio ítem lo marcaba como opcional ("puede foldearse para unificar"); el que detectaba el bug VGSH era el (2), y ese es el que está.

### v5.7 — 2026-11-04
**La alerta de IB existía, estaba bien redactada y llevaba 12 días muda — el ítem 93 no era un problema de logger (cerrado):**
- ✅ **El núcleo de #93, cerrado y verificado en vivo.** El diagnóstico original —el aviso viaja por el logger `root`, apagable desde el panel Debugging— **ya no era la causa**: el evento crítico salía por `DataHub.add_alert(dedup_key="ib_sso_expired")`, que no depende de ningún nivel. La alerta se disparó el **2026-10-23** y no volvió a sonar nunca: mientras la fila sigue pendiente `add_alert()` cortaba antes de encolar, así que las **862 caídas** siguientes solo sumaron en `veces`. Reiniciar la app no reabre el canal — el reenvío del arranque busca `enviado_tg=0` y esa fila ya estaba en 1 —, de modo que el silencio sobrevivía a todo menos a marcar la fila leída a mano. Lo mismo `ib_gateway_down` (516 repeticiones desde el 08-09) y `fci_blocked` (1195 desde el 24-07).
- ✅ **`renotify` separa notificar de agrupar** (`3636e9b`). La repetición sigue siendo **una sola fila** y sigue sumando en `veces` —el panel no se vuelve a inundar, que es lo que el agrupamiento vino a arreglar en septiembre— pero vuelve a salir por Telegram si el último envío real fue hace más del plazo. El plazo se mide contra `incidencias.notificado`, columna nueva: a diferencia del throttle en memoria que vivía en `DashMain.py` —eliminado en el mismo commit— **sobrevive al reinicio**. `NULL` cuenta como silencio infinito y notifica. **Verificado en vivo:** `ib_sso_expired` id 1917 con `veces=4` y `notificado` sellado, tras 12 días de silencio.
- ✅ **GainsCapture dejó de abrir una fila por cada re-evaluación.** La propuesta se emitía sin `dedup_key` a propósito, porque agrupar cortaba el envío y el usuario tiene que poder autorizarla; `renotify` quita esa objeción. **FIRY había abierto 41 filas** entre el 22-09 y el 03-11 por re-evaluarse ~1 vez por día, todas el mismo hecho. La tabla pasó de **111 pendientes a 5**.
- 📏 **MySQL y Python corrían con una hora de diferencia, y lo encontró el fix.** Al medir "cuánto hace que avisé" apareció que `@@system_time_zone` era *Hora estándar de Venezuela* (UTC−4) —cacheada cuando arrancó el servicio— mientras Windows ya estaba en Argentina (UTC−3): **desvío de 3600,9 s**. El servicio llevaba 6 días y 11 horas arriba, así que nunca releyó la zona. Con eso `renotify=3600` habría renotificado **siempre**, y el arreglo nacía roto. Se cerró con `SET PERSIST time_zone='-03:00'` —en caliente, sin reiniciar el servicio, porque las tablas `mysql.time_zone_name` están vacías y un nombre de zona no es opción— y el silencio se mide con `TIMESTAMPDIFF` dentro de MySQL. **Regla que deja:** el que sella la fecha y el que la mide tienen que ser el mismo reloj. Explica además la incidencia `ntp_drift` pendiente desde el 23-10.
- ➡️ **El criterio general que dejaba #93 pasa al ítem 96**, con medición propia: 37 de 44 loggers están en ERROR, el manejador de errores de Telegram está entre los mudos, y el arreglo de `934d3a7` quedó inerte por esa razón.

### v5.6 — 2026-09-22
**Las reconexiones del websocket de IB eran tres fallas distintas con el mismo síntoma — dos atacadas, una medida:**
- 📏 **El día tuvo 116 reconexiones y no tenían una sola causa.** Medido sobre `starting ws:` en `gw.2026-09-22.log`, el desglose por hora las separa limpio: **57 entre las 00h y las 06h** (el watchdog cerrando un socket sano), **45 en la hora 09** (corte de red — `java.net.SocketException: Connection reset` + `Host desconocido (api.ibkr.com)`, DNS caído entre 09:31 y 09:59) y **14 en el resto del día**, de las cuales **6 caen dentro de la rueda** (12h–16h ART) y son el corte real de market data. Solo **70** de las 116 llegaron a suscribirse; las demás murieron antes de mandar el `sor+{}`.
- ✅ **El watchdog de Stock ya no cierra el socket fuera de sesión.** `_watchdog()` (`DashMain.py:2004`) cerraba el WS tras 300 s sin un `smd+`, y no puede distinguir "mercado cerrado" de "feed muerto": de ahí las 57 de la madrugada, **todas sobre un socket sano** — el `{"topic":"system","hb":...}` del gateway llegaba cada 10 s durante todo el silencio. **No se escribió un helper nuevo:** `mercado_abierto()` (`Class_customer.py:602`) ganó un parámetro `con_horario=False` y sus 3 consumidores previos quedaron intactos. La franja se compara en `America/New_York`, no en hora local, así que el horario de verano la corre sola (10:31–17:00 ART en septiembre, 11:31–18:00 en diciembre) y no hay nada que tocar en marzo ni en noviembre. Se chequea dos veces, antes y después de la espera, para que no cierre el socket a caballo del cierre de las 16:00. El watchdog de Crypto **no se tocó**: está en `MERCADO_24X7` y el cambio sería inerte.
- ✅ **El market data moría a los 2700 s exactos porque nunca mandábamos `ech+hb`.** Seis ciclos ininterrumpidos del día midieron **2700, 2700, 2700, 2700, 2696 y 2698 segundos** desde la suscripción hasta el silencio. La causa está en la documentación que trae el propio Gateway (`MyPython/IBGateway/doc/RealtimeSubscription.md:292`): *"To maintain an active websocket connection the topic **ech** is used to send a hearbeat with the argument **hb**. It is advised to send a heatbeat at least once per minute."* En todo el día la app mandó **solo** `smd+` y `sor+`, ni un `ech+hb`. Hoy `MyWebsocket` levanta un thread por conexión que lo manda cada 60 s, con `self._hb_stop` seteado en `on_close` — el loop de reconexión crea una instancia nueva cada vez y sin esa señal los threads se acumulan.
- ⚠️ **El heartbeat que veníamos viendo cada 10 s es el del gateway, no el nuestro.** `{"topic":"system","hb":...}` lo manda el servidor (`RealtimeSubscription.md:316`) y **no sustituye** al del cliente. Confundirlos fue lo que hizo parecer sano al socket durante los 45 minutos de silencio.
- ⚠️ **Se descartó re-suscribir antes del corte, que fue el enfoque inicial y llegó a quedar registrado como resuelto.** Re-suscribir son ~40 `smd+` cada 40 minutos más una ráfaga de ~130 mensajes de snapshot; el heartbeat son 6 bytes por minuto y ataca el origen. Que el corte se lleve **todos los símbolos juntos** (33/28/29/32/29/30 conids por minuto hasta las 16:14, 23 conids en el minuto parcial 16:15, cero después) dice que expira la sesión de streaming, no las suscripciones una por una. La corrección del enfoque está anotada en `ref-datahub.md` sin borrar la entrada previa.
- ⚠️ **Costo aceptado del primer arreglo:** fuera de 09:30–16:00 NY el watchdog ya no protege, e IB **sí** entrega datos fuera de rueda (5–25 msg/min contra 130–250 en sesión). El corte de las 19:00 de hoy no se habría detectado. Se acepta porque el segundo arreglo ataca la causa de fondo.
- ℹ️ **`ba91bc1` (2026-09-20) no causó las desconexiones — las destapó.** `Class_ApiIBrks.py` tenía dos `create_session()` en la clase `IB`; Python se queda con la última, así que corría la copia legacy interactiva, que bloquea en un `input()`. Eso pasaba dentro de `_tickle_loop`, un thread daemon: la primera pérdida de sesión dejaba la reconexión colgada para siempre, o mataba el thread sin log en el exe. **No hay nada que revertir**: antes del cambio el síntoma existía igual y no se veía.
- **Verificado el mismo día, parcialmente.** Tras reiniciar a las 20:13, el `ech+hb` sale **cada 60 segundos exactos** (20:16:19, 20:17:19, 20:18:19, 20:19:19, 20:20:19) y el orden de los frames confirma que el thread arranca antes de la suscripción. El gateway registra los frames del cliente como `user message received from front-end: <frame>` en `gw.<fecha>.log` — **no** en `gw.message.<fecha>.log`, que solo tiene HTTP.
- **Falta la prueba de fondo, que necesita mercado abierto.** Sobre el log del 2026-09-23, contando `front-end: sor+{}` (uno por conexión que llega a suscribirse): entre 00h y 06h **hoy 57, esperado 0** (valida el watchdog, no necesita rueda) y entre 12h y 16h ART **hoy 6, esperado 0–1** (valida el heartbeat).
- **Qué NO se cierra con esto:** (1) el **backoff fijo de 30 s** del loop de reconexión, que durante el corte de red produjo 45 intentos inútiles en 28 minutos — sin escalado, no se tocó; (2) los `time.sleep(3)` de `subscribe_get_order()` y `subscribe_to_idsymbol()` **dentro de `on_open`**, que retrasan 6 s el arranque de la lectura de frames en cada conexión y no esperan nada (`on_open` se invoca con el handshake ya terminado). No son la causa de nada de lo anterior y se dejaron para no volver ambigua la verificación de mañana.
- **Commits:** `7171bc4` y `14a4046` (MyPython); `1952fe8` y `5b21f92` (vault). **Doc:** `20-Proyecto/ref-datahub.md`.
- **Estado:** CERRADO por implementación y verificado el envío del heartbeat. La validación de que el corte desaparece queda para el 2026-09-23 con la rueda abierta.

### v5.5 — 2026-09-09
**GainsCapture y Preservation salen de observación — ítems 53 y 76 CERRADOS:**
- ✅ **ítem 🧪 53 — `Agente_GainsCapture`.** Desbloqueado el 2026-08-29 (H5 cerrado con el gate cruzado). El único punto que quedaba abierto era calibrar `min_ganancia`, resuelto hoy: Stock baja de **200 a 150** en `sesion.parameters`. Medido con `AppTest/run_booktrading_roi.py` sobre la ventana vigente (12m, 61 órdenes): la cobertura pasa de **4 órdenes (6,6%) a 10 (16,4%)** — B ×2, HASI ×2, PBR ×2, de 157 a 196 USD y ROI 33–85%, ninguna marginal. El valor cargó en vivo a las **06:43:18** (`config cargada | min_roi=20% | min_gan=150.0 | modo=SUPERVISADO`). Crypto queda en 300, sin tocar.
  ⚠️ **Se cierra sin una sola orden emitida, y eso queda dicho.** GainsCapture no produjo ninguna venta en 12 meses. La corrida de las 06:43, ya con 150, sigue en cero: de **13 candidatos** `categoriaActivo='N'`, **10 mueren en `min_roi` y 3 en `min_ganancia`**. Lo que se cierra es la implementación, no la prueba de que el mandato dispare. **El gate que hoy manda es `min_roi=20%`**, no la ganancia — si el agente sigue mudo, ese es el parámetro a mirar, y el hilo vive en el ítem 83.
  **Doc:** `20-Proyecto/design-gains-capture.md` § "Calibrado 2026-09-09" — `8db3fd5` (vault).
- ✅ **ítem 🧪 76 — Preservation Fase 1 mejorada.** Los cinco puntos del ítem están implementados y los cinco hallazgos que la revisión independiente abrió sobre él quedaron cerrados el 2026-08-27 (H3 ratchet, H4 cancel+send, H6 Crypto en DRY-RUN, H7 `PRECIO_MINIMO` eliminado, H8 fallback SMA20). Se suma hoy el reorden del gate del techo, que evita el contexto de Claude en los símbolos que igual se descartan sin cambiar ninguna decisión — `a83e3ad` (MyPython), `eb8698e` (vault).
  ⚠️ **Se cierra con el módulo en DRY-RUN y con el reorden sin correr una sola vez.** `_preservation_dry_run = True` para los dos vehículos (`Class_AgentManager.py:67`) y el log todavía no tiene ninguna línea `→ SKIP (sin consultar a Claude)`: la app corre el código anterior y necesita reinicio con `__pycache__` limpio. **El hilo de salir de DRY-RUN no muere con este ítem** — queda anclado al ítem 84, que es su bloqueante.
- **Qué NO se cierra con esto:** el ítem **83** (calibración por ventana — sigue abierto para Crypto, para Oportunidades y para el `min_roi` de GainsCapture) y el ítem **84** (el EXIT cancela en el broker aunque Preservation simule).
- **Estado:** CERRADOS por implementación completa y sin bloqueantes. La validación en vivo de los dos módulos continúa bajo los ítems 83 y 84, no bajo estos.

### v5.4 — 2026-09-06
**Los importes del panel se leen de un vistazo — `mask_numero()` reutilizado:**
- ✅ **El dGyP y los importes del header/grid pasan a escala K/M/B.** Se mostraban completos (`dGyP: -36519`, `Valor liq. 12617179.29`) y en ARS no se leen de un vistazo. **No se creó un formateador nuevo:** `mask_numero()` (`Modulos_Utilitarios.py`) ya escalaba a K/M/B/T para el Screener y se extendió con `decimales`, `ancho` y `base`. Sin `base` sigue devolviendo `str(numero)` — es de lo que depende `Class_Screener.py:888`, así que el uso existente no cambia. Un valor no numérico vuelve intacto: el header mezcla importes con `Conexión` y `%Mrg/Risk`.
- ⚠️ **El mask se aplica al texto que se pinta, nunca al dato — lo advirtió el usuario y evitó el bug.** Los importes del panel se releen como número y se suman: `self.resumen` pasa por `float()` en Cash y Dividendos (`Class_customer.py:2150`, `:4643`, `:4703`, `:6721`), `create_styles()` decide el color contra `row[idx]` numérico y la fila de totales se calcula sobre los números. Guardar el string enmascarado rompía esas tres cuentas **en silencio**, porque el `try/except` de cada método se traga el `ValueError`. Por eso `set_header_panel()` sigue guardando `"{:>11.2f}"` y el mask vive en el `.config(text=...)` y en el `values=` del Treeview. `DashMain.py:1281` también escribe Cash con ese formato. Del Treeview solo se re-lee la columna `ticket`.
- **Qué se enmascara:** `dGyP`, `Valor liq.`, `Debit`, `UnProfit`, `UnPyl`, `Dividendos`, `Cash`, `costobase`, `ValueMkt`, `GyP`. **Qué no:** `mktPrice`, `AvgCost`, `Objetivo`, `%ROI` — son precios de decisión y ahí el decimal es el dato. Las claves del header viven en `PANEL_CAMPOS_MONETARIOS`, al lado de `POSICION_CAMPOS_MONETARIOS`.
- **Dos decimales, no uno, en lo que se compara entre sí:** con un decimal `Valor liq.` (12617179.29) y `costobase` (12592650.03) se muestran **los dos** como `12.6M` y la diferencia entre ambos es justamente el dGyP del día. El label grande de dGyP sí queda en un decimal — se lee de un vistazo, no se compara contra nada.
- **Doc:** `20-Proyecto/spec-style-guide.md` **Regla 6 — Importes largos**.
- **Estado:** CERRADO — comiteado el 2026-09-06 (`54ac418`, MyPython) y **verificado en pantalla ese mismo día**, conforme el usuario.

### v5.3 — 2026-09-04
**Revisión de `agentes_venta.log`: un defecto real y 96% de ruido — CORREGIDOS:**
- ✅ **Preservation Crypto no podía evaluar ningún símbolo — doble conversión de ticket.** BNBUSDT calificaba (`ROI=18.4% ≥ 18% → evaluando`) y moría en el paso siguiente (`datos insuficientes (0 rows, CacheHut + yfinance) → SKIP`), **9 corridas seguidas** cada 2h entre el 2026-09-03 11:37 y el 2026-09-04 03:37. `get_yfinance(vehiculo="Crypto")` **espera el símbolo Binance**: convierte internamente para `yf.Ticker` y pasa el `ticket` crudo a `get_klines_info()`. `preservation_get_atr()` y `preservation_get_sma()` (`Class_customer.py:1082` y `:1103`) lo pre-convertían con `convierte_ticket_crypto()`, así que Binance recibía `BNB-USD` y devolvía 0 filas. **El fallo es silencioso** porque la conversión es idempotente sobre `BNB-USD` y nada levanta excepción — solo el `return None, "datos insuficientes"` del helper, que el loop trata como SKIP normal. Afectaba a los **dos** helpers, o sea ATR y SMA20: sin ellos no hay stop y **ningún símbolo Crypto llegaba a evaluarse**. Corregido pasando `symbol` directo. **Stock nunca estuvo afectado.** No se detectó antes porque Crypto entró al loop recién el 2026-08-31 y en DRY-RUN. **Encontrado por lectura de código, no reproducido** — falta verlo en la próxima revisión Crypto en vivo.
- ✅ **El log de venta pasa de ~288 líneas/día a ~2 por reinicio más una por cambio real.** De 711 líneas del archivo, **455 son de los dos días post-deploy** de la apertura de corrida (`d8f788c`) y ~30 son señal. GainsCapture escribía 3 líneas por corrida por vehículo cada 30 min y las tres eran idénticas entre corridas. Dos cambios: (1) la config (`min_roi`, `min_gan`, `modo`) se loguea **al cargarla y cuando cambia**, igual que la línea `config cargada` que Preservation ya tenía, en vez de repetirse en cada corrida; (2) el par posiciones + CIERRE se emite **solo cuando cambia el desglose**, con `repetidas=N` diciendo cuántas corridas mudas hubo antes — mismo criterio que `symbol_decision_history.veces`. El estado vive en memoria del proceso: tras un reinicio la primera corrida vuelve a emitir todo, que es lo correcto porque un reinicio es información. **No se revierte la apertura** — sigue haciendo falta distinguir "corrió y no había candidatos" de "no corrió"; lo que cambia es cuándo habla.
- ⚠️ **Falsa alarma descartada, queda anotada.** El conteo global de aperturas contra cierres daba desparejo (GainsCapture 99/71, Preservation Crypto 48/17) y parecía un `return` mudo a mitad de corrida. No lo es: el CIERRE lo agregó `d8f788c` (2026-09-02 18:45) y todas las aperturas huérfanas son anteriores. **Desde el 2026-09-03 el pareo es exacto** (2/2, 15/15, 63/63, 63/63). Anotado para no volver a investigarlo.
- **Señal que sí dejó el log:** PBR (Stock) subió de ROI 12,2% a 20,6% entre el 08-31 y el 09-03 sin gatillar nunca — siempre `protege N < gainInversion 70.00 → SKIP`, con máximo en `protege 65.67` el 09-02 12:36, corto por **4,33**. Entre el 09-02 y el 09-03 la posición pasó de `qty` 22 a 14 (venta manual). Es el dato que pide el ítem 83 para calibrar.
- **Doc:** `20-Proyecto/design-preservation.md` § "Preservation Crypto no podía evaluar ningún símbolo" y `20-Proyecto/design-gains-capture.md` § "La apertura se emitía en cada corrida".
- **Estado:** comiteado el 2026-09-06 — `84ab0bc` (MyPython). **Falta verificarlo en vivo:** la revisión Crypto corre cada 2h y tiene que emitir `Preservation(Crypto/BNBUSDT): ... ATR=... sma20=...` en vez de `datos insuficientes (0 rows, CacheHut + yfinance) → SKIP`. Si vuelve `datos insuficientes`, la causa es otra y la doble conversión no era el problema.

### v5.2 — 2026-09-03
**Camino único de predicción y trazabilidad de las 7 capas de venta — SIN COMITEAR (validado en vivo):**
- ✅ **El panel y el agente dejan de dar números distintos** — el panel Sell/Buy IA reconstruía la predicción por su cuenta y llegaba a otro número que el agente sobre la misma fila. Caso testigo: **PBR 33% — panel 0.9449 contra agente 0.5705**; en BUY la divergencia además invertía el resultado (PFLT 0.470 mostrado contra 0.694 real, 3 COMPRAR en pantalla contra 5 reales). Ahora los dos caminos entran por `predecir_oportunidades(df, account, columnas_map)` (`Class_IA_modelos.py`), que fija la secuencia `hash_id → rename → aplanar → sentimiento → modelo → merge por hash_id`. Se agregó un candado: `ClassMoodeloIA` emite **WARNING** cuando `predecir_modelo` rellena features ausentes con 0.0 — es el que destapó el ítem 86. El logger ya está en WARNING por defecto (`Class_debugging.py:338`); si el panel Debugging lo subió a ERROR en una sesión previa, `tmp/logger_levels.json` lo reaplica al arrancar y el mensaje no se escribe.
- ✅ **Traza de las 7 capas en `oportunidadesbuysell.json_detalle.capas`** — cada capa del camino de venta se marca **donde realmente decide** (no hay un reconstructor central), en un objeto `{"<capa>": {"ok": bool, "dato": "<motivo o valor medido>"}}`. Las claves son los nombres reales de los métodos, a pedido del usuario: `1_csv_OptionSales_write`, `2_Agente_ManagerSell`, `3_evaluar_oportunidades_sell_con_IA`, `4_oportunity_handler_sell`, `5_gate_menu`, `6_Agente_message_Manager_sell`, `7_opportunity_handler_message_sell`. Método nuevo `actualizar_capas()` (`Modulos_Mysql.py`) con `JSON_SET` sobre la columna `json` — **no toca `timestamp`**: esa columna dice cuándo corrió el pipeline completo y es diagnóstico cargado (una fila de venta congelada a las 18:14 mientras las compras marcaban 20:12 fue lo que probó que el pipeline de venta se había detenido); anotar una capa no es una corrida.
  **Defecto encontrado y corregido en la misma sesión, a raíz de que el usuario pidió sustentar el volumen de escrituras:** `Agente_ManagerSell` **no tiene `@wait_rate`** — corre dentro de `agentesIA()` con `time.sleep(15)` todo el día → **5.760 ciclos/día** × 23 filas del CSV = **~132.000 UPDATE/día** si se escribe en cada pasada. El candado `_capas_ultimo` firmaba `json.dumps(capas)` **incluyendo el `dato`**, y el dato de la capa 1 lleva ROI y ganancia vivos que se mueven con cada tick: la firma cambiaba casi siempre y el candado no frenaba nada — exactamente las escrituras que decía evitar. Corregido: la firma toma **sólo los `ok`**. **Consecuencia aceptada:** el `dato` guardado es una foto del momento en que el veredicto cambió por última vez, no un valor vivo; para valores vivos están `roi` y `profit` en el mismo `json_detalle`, que sí se refrescan en cada corrida.
  **Verificado en vivo tras reinicio (2026-09-03):** la fila 658 (PBR 33%) escribió capas 1–3 con `3_evaluar_oportunidades_sell_con_IA` en `false` (`confianza 0.57 vs umbral 0.65`) y **dejó el `timestamp` intacto** en 02:14:40. Las capas 4–7 no aparecen porque la corrida se corta en la 3, que es el comportamiento esperado. Las filas anteriores al cambio quedan sin capas — no se rellenan hacia atrás.
- **Doc:** `20-Proyecto/ref-oportunidades.md` v2.3 — secciones nuevas **§8 Camino único de predicción** y **§9 Trazabilidad — json_detalle.capas**.
- **Estado:** comiteado y pusheado el 2026-09-03 — `6ca5a56` (MyPython) y `7710c92` (vault). *(El título decía "SIN COMITEAR": era cierto al escribirlo, quedó superado ese mismo día.)*

### v5.1 — 2026-08-30
**TWR real, deriva del reloj, ganancias realizadas Crypto y monitoreo de schema — CERRADOS:**
- ✅ ítem 74 — **TWR real para cartera Stock**: la rama `tipo in ("Stock", "Crypto")` de `performa_asset()` (`Modulos_Comunes.py`) ya no usa el ratio simple `performa / raiz - 1`; calcula TWR diario `value / (value.shift(1) + new_capital) - 1` y lo compone, reutilizando `select_bbva_ars_cashflows(categoria=, cuentas=)` — el mismo método de BBVA.ARS parametrizado, no uno nuevo. Umbral de anulación de saltos 0.50 (contra 0.30 de FCI) porque Stock/Crypto son más volátiles. **Dos defectos encontrados al cerrarlo, ambos corregidos en la misma sesión:** (1) el cashflow se calculaba con `basico` — el promedio móvil de la posición — en vez de `preciotrans`, el precio real de la operación, inflando el denominador y empujando el acumulado hacia −100% (Stock: 93.068 de flujo contra 51.222 reales; commit `691057a`); (2) las ventanas del gráfico recortaban la serie acumulada sin rebasear, así que 1M/3M/6M/1Y/5Y mostraban el mismo % final y solo cambiaba el zoom — ahora se recomponen contra el primer día de la ventana, `(1+c)/(1+c[0])-1` (commit `ed845c2`). El mismo error, en su variante de **resta de acumulados**, vivía también en `crear_grafico_vs_indice()` de `Class_Analisis.py` y afectaba cartera, índice y Alpha (commit `1a37c0c`). Resultado: Stock −92,76% → **+1,64%**, Crypto −98,87% → **−93,67%**, BBVA.ARS −54,54% → **−24,45%**. Detalle en `10-Memoria/sesion-2026-08-30-twr-y-rebase.md`.
- ✅ ítem 🧪 84 — **Deriva del reloj**: se cierra por evidencia de las dos capas sosteniéndose, no porque se haya encontrado la causa física. `time_watchdog.csv` acumula 427 mediciones desde 2026-08-27: **426 `OK`** con offset típico bajo 2 ms, y **un solo `RESYNC`** el 2026-08-30 05:38 con −0,58 s — fuera de la grilla de 10 minutos, o sea un arranque/reanudación, no deriva acumulada; el watchdog lo corrigó a 1,5 ms en el mismo tick. Eso es exactamente lo que la red de seguridad existía para hacer. **Lo que queda como deuda conocida:** los 690 ppm siguen intactos y sin diagnosticar (pila CMOS, C-states, HPET). Está compensada, no resuelta — si W32Time o el watchdog se caen, el problema vuelve entero. Reabrir si aparecen `RESYNC` recurrentes en el CSV.
- ✅ ítem 82 — **`diaria_performance` y las ganancias realizadas de Crypto/BotCrypto**: se cierra con el alcance que el propio ítem declaraba — *solo diagnosticar*. Causa confirmada en código: `acumula_igual_date()` (`Modulos_Comunes.py`) escribe `gprealizadas` únicamente cuando la fecha del `booktrading` existe en los datos de mercado del símbolo; si ese día no vino de Yahoo, la venta no tiene fila donde aterrizar. De ahí las 82 combinaciones sin fila y las 78 con `gyp_dia` distinto.
  **Relación con el 74, que es lo que permite cerrarlo:** este ítem nació persiguiendo el rendimiento absurdo de Crypto, y hoy quedó establecido que ese −98,87% era la fórmula de cashflow (`basico` en vez de `preciotrans`), **no** este hueco de datos — el ítem pierde su rol de explicación del síntoma. Corregida la fórmula, Crypto da −93,67% con los mismos datos.
  **Lo que el 74 sí dejó acotado:** `crea_dataframe_diaria()` compone `value Portafolio = value + dividends + gyp_dia`, o sea el hueco **sí** toca la curva TWR, pero por un monto medido y chico — +$186,95 Crypto / −$78,25 BotCrypto sobre una cartera de ~$7.000. No es lo que movía el número.
  **Deuda conocida, no reabierta:** el fix de `detalle_book` (que una descarga vacía deje traza en vez de perder el día) y el reproceso de las tres capas encadenadas siguen sin hacer. Reabrir con alcance de *fix*, no de diagnóstico, cuando se decida tocar el histórico — `IPerformance.purgar_desde()` y `AppTest/run_purgar_performance_desde.py` ya existen para esa fase.
- ✅ ítem 69 — **Tools MCP schema MySQL Fase 1**: verificado en `MyNode/server-api/routes/mcp.js` (líneas 258–290). `get_schema_health` y `get_slow_queries` existen, son read-only y ambos loguean por `audit()` en `mcp_audit.jsonl`. `run_schema_fix` **no** está implementado, que es exactamente lo que el ítem resolvía: queda pausado hasta que aparezca un caso de uso real que lo justifique.
- ✅ ítem 70 — **Report Center**: backend completo y en producción. `lib/ReportManager.js` + `lib/reportPage.js` + `routes/reports.js` con las 7 rutas (`GET /:tipo`, `GET /:tipo/historico`, `POST /:tipo/run`, `/resolver`, `/proponer`, `/descartar`, `/schema_health/reset-stats`); `no_reproducido`, `pesoRegistro()` y `marcarPropuesto` presentes. **Evidencia de operación:** `reportes_historial` tiene 52 hallazgos de `schema_health`, el último del 2026-08-24 08:00 — 15 resueltos, 31 descartados, 6 detectados sin atender.
  **El pendiente (a) — archivar `mysql-weekly-report/` — está hecho de facto:** la tarea de Task Scheduler "Reporte Semanal MySQL" ya no ejecuta el Node viejo, apunta a `server-api/scripts/trigger-schema-health.ps1` (última corrida 2026-08-24, resultado 0; próxima 08-31), y el último output de `mysql-weekly-report/` es del 2026-07-06: ocho semanas sin correr. Ya no hay nada que validar.
  **Deuda menor:** la carpeta `MyNode/mysql-weekly-report/` sigue en disco, huérfana. Borrarla es una decisión del usuario, no un pendiente de diseño — por eso no vuelve al backlog.

### v5.0 — 2026-08-20
**"Riesgos del Plan" — CERRADO:**
- ✅ ítem 57 — Panel UI editable para restricciones de cartera del agente: implementado vía `edit_plan()`/`_edit_riesgos()` en `Class_gestion.py`, persistido en `sesion.parameters.agente_ia.plan` (no `llave_privada`, nombre de columna corregido respecto al ítem original), editable desde UI sin reiniciar app. Sesión 2026-08-19 extendió esto a plan compartido entre Stock/Crypto/BotCrypto (`_sync_plan_restricciones()`, commit `943a9fe`) y conectó las barras KPI Leverage/Deuda Total del panel superior de `DashMain.py` a `deuda_max_pct` (commit `a58a52f`). `leverage_max` y `risk_real_max` quedan documentados como pendientes de aclarar semántica (ver `10-Memoria/sesion-2026-08-19-kpi-panel-deuda-max-pct.md`) — no bloquean el cierre de este ítem, que era sobre la existencia del panel editable.

### v4.9 — 2026-08-15
**Gate Crypto 24/7 en performa_inversion — CERRADO:**
- ✅ ítem 78 — Desfase performa_inversion Crypto: root cause definitivo era `get_ultimo_dia_mercado(market="Crypto")` (Class_DataFrame.py:626) dependiendo de la serie `BTC-USD` de Yahoo para decidir "hay día nuevo" — un hueco en esa serie (falta fila 08-14) dejaba el gate trabado, aunque las diarias de booktrading ya estaban listas. Fix (commit 51dda71): Crypto ya no descarga el índice para el gate, retorna `hoy - 1 día` directo — el índice de referencia real (`p_referencia`) se sigue descargando aparte, sin cambios, en `crea_dataframe_index()`. Mismo bug duplicado en `Class_BotCryptoUI.py:1819`, corregido por ser la misma función compartida. Validado: usuario reinició la app y confirmó "funciono".

### v4.8 — 2026-08-04
**Gráficos Diversificación — fix NaN en lugar correcto:**
- 🧪 ítem 77 — Gráficos de rentabilidad (sesión 2026-08-04):
  - 🐛 **Root cause identificado:** `draw_rentabilidad()` en Class_DataFrame.py usaba `datos["Close"].iloc[-1]` sin validar NaN. Cuando yfinance devuelve último registro vacío (común en PLUG), falla silenciosamente.
  - ✅ **Fix aplicado (commit 8b67577):** Filtrar `datos_valid = datos[datos["Close"].notna()]` antes de usar price_now. Valida que datos_valid no esté vacío.
  - ✅ **Stock (PLUG):** Gráfico de rentabilidad ahora se muestra ✓
  - ❌ **FCI (FBA HORIZONTE):** Aún no muestra gráfico. Investigando: `get_yf_CNV()` retorna DataFrame vacío. Pendiente verificar si hay registros en `diaria_cnv` para ese símbolo.
  - 📝 **Cambios innecesarios:** Commits c16bf36, 810e60f, cd81db3 (debug/fixes en Class_customer) no eran necesarios — el problema estaba en Class_DataFrame.

### v4.7 — 2026-08-03
**Preservation Fase 1 mejorada + Gráficos Diversificación — en observación:**
- 🧪 ítem 76 — `Agente_ManagerPreservation` enhancements (2026-08-03):
  - ✅ **Configuración dinámica:** usar `sesion.gainInversion` (dólares) en lugar de `parameters.preservation.roi_minimo`. Stock=$100/Crypto=$20 — garantiza ganancia mínima absoluta antes de comisiones.
  - ✅ **Registro de cancelaciones:** cuando Preservation cancela orden por ROI < threshold, ejecutar `update_order_trader_by_client_id()` con status=CANCELED. Ahora cancelaciones aparecen en lista de órdenes (rojo, CANCELED).
  - ✅ **Validación RSI semanal:** agregar gate `RSI_semanal >= 70` (overbought) antes de crear orden de venta. Evita venta en debilidad.
  - ✅ **Validación precio mínimo:** agregar floor por vehiculo — Stock=$50, Crypto=$0.001. Cancela órdenes pendientes si precio cae por debajo.
  - ✅ **Reducción de ruido:** comentar logs [CLAUDE] y [ATR-CAP] intermedios (solo show cuando orden aceptada).
  - 🧪 **Estado:** En observación — implementado y testeado (BP venta, cancelación con precio floor), pero NO committeado. Validar 1-2 semanas antes de hacer commit. Changes en `Class_DashBot.py` líneas 1287-1482.

- 🧪 ítem 77 — Gráficos de rentabilidad (Diversificación popup) — normalización vehiculo params (sesión 2026-08-02, varias iteraciones):
  - 🐛 **Bug raíz:** parámetros vehiculo inconsistentes — algunos módulos usaban "hist"/"download" (inválidos), otros "Stock"/"Crypto". Gráficos no se mostraban para Stock/Crypto.
  - ✅ **Fixes aplicados:** `dividends_rendimiento.py:30` ("hist"→"Stock"), `Modulos_Comunes.py:573` (typo "donwload"→"download"), `Class_customer.py` líneas 4821/4823/4754 (mapeos correctos Stock/Crypto).
  - ✅ **Validación yfinance:** confirmado que `yf.Ticker().history()` SÍ retorna Dividends; `yf.download()` NO retorna Dividends (behavior esperado).
  - ❌ **Rejected approach:** agregación de validación `_vehiculo` en `ts_yfinance_symbol()` → causó cache duplicates. Descartado.
  - ✅ **Datos:** `diaria_cnv` contiene 412 registros — información presente.
  - 🧪 **Estado:** En observación — múltiples intentos/reversiones durante debug. Cambios NO committeados ("no confirmes tengo otro ajuste"). **Pendiente:** (a) validar que 3 gráficos se renderizan (rentabilidad, dividendos, acumulado) para Stock/Crypto/FCI en próxima sesión; (b) si falla, diagnosticar con `get_yfinance()` access pattern en `Class_AnalisisDiversificacion.window_estrategia()`.

### v4.6 — 2026-07-23
- ✅ ítem 75 — `Agente_LotesReconcile` @24h — detecta desfase `SUM(cantidad WHERE activa='Y' AND codigo='O')` vs `inversion.position` por símbolo. Diagnóstico: cruce con `ib_flex_trades` (últimos 90d). Log WARNING por delta + `DataHub.system_alerts`. `check_lotes_vs_position(account)` en `PlanInversion` (`Modulos_Mysql.py`). Excluye FCI (`divisa='ARS'`), delisted, `codigo<>'O'`.
- ✅ ítem 67 — Cerrado sin implementación de panel UI: cubierto por `Agente_LotesReconcile` (#75) que detecta desfases y envía diagnóstico (Flex 90d) directo a Alertas + Telegram. Panel visual redundante.
- ✅ Tab "Alertas" en System Status — visualiza `DataHub.system_alerts` en tiempo real (refresh 5s), botón Limpiar. Complementa el botón Telegram "🚨 Alertas".
- ✅ Preservation fixes (2026-07-22): `write_json_tmp` loguea error en vez de falla silenciosa; snapshot unificado preserva `_last_run_` en cada write; `Decimal` → `float` en audit trail `insert_preservation_order`.
- ✅ RSI en mensajes Telegram — BUY y SELL incluyen `RSI d/w` con emoji semáforo (BUY: 💚<30/🟢<45/🟡<60/🟠≥60; SELL: 💚≥70/🟢≥60/🟡≥50/🟠≥40/🔴<40). SELL agrega ⚠️ si RSI<45 (vendiendo en debilidad).
- ✅ Importe en mensajes Telegram — `cantidad × precio` en BUY y SELL (útil para FCI en ARS).

### v4.5 — 2026-07-13
- ✅ ítem 70(b) — umbral de severidad por ejecución para `full_scan`: `sum_rows_examined / count_star >= 10.000.000` en vez de `sum_rows_examined` acumulado (`schemaHealth.js`). Motivado por el hallazgo #239, diagnosticado con `EXPLAIN`+`SHOW INDEX` como falso positivo (artefacto de materialización de subquery derivada, no falta de índice real). Verificado con corrida forzada: `full_scan: 0` post-fix, #239 pasó a `no_reproducido`.
- ✅ Report Center UI — columna ID visible (`#id`), botón "🔄 Reiniciar estadísticas" (trunca `performance_schema.events_statements_summary_by_digest`, solo en `schema_health`, confirm() explícito), columnas "Ejec."/"Filas por ejecución" para priorizar atención por peso real de la query (`ReportManager.pesoRegistro()`), no por recurrencia entre corridas.

### v4.4 — 2026-07-13
- 🐛 **Root cause `full_scan` en `diaria_performance` resuelto — no era falta de índice.** El índice ya existía y el optimizer lo usaba correctamente; el diagnóstico real fue ausencia de connection pooling en `Modulos_Mysql.py:connect_dbase()` (~150 callsites abriendo/cerrando conexión cruda por llamada, evidenciado por millones de `SET NAMES`/`SET AUTOCOMMIT` acumulados). Fix aplicado en sesión VS Code separada con `DBUtils.PooledDB` (pymysql no trae pooling nativo), sin tocar los ~150 callsites (`.cursor()`/`.close()` siguen funcionando igual, `.close()` devuelve la conexión al pool). Verificado con medición en vivo (delta de `SHOW GLOBAL STATUS LIKE 'Connections'` en ventana de 30s, no promedios acumulados de `performance_schema` que tardan en reflejar la mejora): antes ~25 conexiones nuevas/seg, después 0/seg sosteniendo 129 queries/seg reales. `performance_schema.events_statements_summary_by_digest` reseteado para baseline limpio post-fix. Cerrado en Report Center vía `marcarResuelto` (id 241) con la narrativa completa en `propuesta_correccion`.
- ✅ ítem 70 — Report Center: botón "🔧 Proponer corrección" (bandeja de pendientes manual) + detección de hallazgos "no reproducidos" (ver detalle en la fila del ítem). Diseño ya preveía este botón exactamente así (`design-report-center.md` v1.0) — se reusó sin inventar mecanismo nuevo.
- 🚫 Automatización de análisis programado — evaluada y **descartada explícitamente por el usuario** ("no!!") tras recordarle el precedente `feedback_cowork_propio_shelved` (2026-07-12). Se mantiene la bandeja manual como único mecanismo; no reabrir esta idea sin que aparezca una razón nueva.
- ⏳ Pendiente inmediato: verificar "no reproducido" end-to-end (falta `pm2 restart server-api` + prueba con datos reales) y actualizar `design-report-center.md` (documentar botón + detección de ausencia + congelar sección Estilo visual, pendiente desde v1.1).

### v4.3 — 2026-07-12
- 🏷️ Taxonomía de dominio establecida (creciendo rápido, necesario para no re-mezclar): **Auto-Remediación** (fallas de AppOO app) / **Infraestructura/Salud** (monitoreo continuo — BD hoy, ítems 69/70) / **Infraestructura/Migración** (cambios puntuales de entorno — Python/Node/MySQL/máquina, ítem 62). Categoría de 69/70 renombrada de `Infraestructura/MCP` → `Infraestructura/Salud`; 62 renombrada de `Infraestructura` → `Infraestructura/Migración`.

### v4.2 — 2026-07-12
- ✅ ítem 21 — Depuración imports `Modulos_python.py`: vulture 69 → 0 hallazgos (commit b745c4d)
- ✅ ítem 28 — `Agente_NtpCheck` @5min en AgentManager. Alerta Telegram si deriva >500ms.
- ✅ ítem 65 — Cloudflare Tunnel activo como servicio Windows. Dominio `wildaga.com`. Rutas `api-main.wildaga.com` + `api-son.wildaga.com` → `localhost:8050`.
- ✅ ítem 66 — OAuth en server-api: Authorization Code + PKCE. Discovery `/.well-known/oauth-authorization-server`. Registrado en claude.ai Connectors.
- ✅ ítem 64 — Retrain modelos BUY/SELL con sentimiento: BUY reentrenado semana 2026-07-07 (33 filas, prerequisito ≥30 cumplido). SELL con 24 filas / 1 señal sell — reentrenar cuando acumule más ejemplos positivos.

### v4.1 — 2026-07-10
**Documentación centralizada en Obsidian + modelos IA:**
- ✅ ítem 63 — Docs conectadas a Obsidian vía URI scheme (`obsidian://open?vault=...`). Reemplazada función `documentar_estructura` (popup+BD BLOB) por apertura directa en Obsidian. Estructuras: DataHub, Cache, BuySell, Rebalanceo, Screener, modelos IA (Buy/Sell). Vault configurable en `profiles/*.json` → `APPOO_OBSIDIAN_VAULT` env var. Hijo con vault vacío = botón silencioso.
- ✅ Toggle "Modelo ON / Etiquetando" en tabs Buy IA y Sell IA — botón rojo cuando modo etiquetado activo. Persiste en `paramts` JSON de BD.
- ✅ "Ver Docs" en Buy IA / Sell IA → abre `ref-modelos-ia` en Obsidian.
- ✅ Ventana parámetros modelo simplificada — solo Modelo (readonly) + checkbox Modo Etiquetado + JSON parámetros.
- ✅ `documents` column eliminada de `insert_modelo_ia` / `update_modelo_ia` (`Modulos_Mysql.py`). SQL: `ALTER TABLE bdinv.modelos_ia DROP COLUMN documents;`

### v4.0 — 2026-07-03
**server-api Fase 3 (ítems 61 + 20) — MCP server operativo:**
- ✅ ítem 61 / ítem 20 — MCP server en `routes/mcp.js` (`@modelcontextprotocol/sdk` v1.29). 6 tools: `query_portfolio`, `get_consenso`, `get_market_data`, `get_booktrading`, `execute_order` (simula por default), `get_agent_status`. Audit log en `logs/mcp_audit.jsonl`. Endpoint `/mcp` con API key en `server.js`.
- ✅ `routes/tv.js` exporta `state` — compartido con `mcp.js` para `get_agent_status`
- ✅ Userscript de contexto eliminado — primer intento de co-work, superado por MCP

### v3.9 — 2026-07-03
**server-api Fase 2 (ítem 60) + fixes TradingView bridge:**
- ✅ ítem 60 — `Class_BrowserBridge.py` reescrito: AppOO empuja a Node via `POST /internal/update`. Mini-server Python en 5051 recibe callbacks de órdenes desde Node. Puerto 5050 deprecado.
- ✅ `routes/tv.js` — nuevos endpoints `/tv/*` (position, current, price, ping, contexto, symbols, balance, order, current POST). `/internal/update` sin rate limit (valida IP). Rate limit 120 req/min solo en `/tv/*`.
- ✅ `_push()` — `json.dumps(default=str)` para serializar datetime/Decimal de MySQL (fix silencioso que bloqueaba el push de lotes)
- ✅ Script Tampermonkey tv_panel actualizado a v2.2.
- ✅ `Class_SystemStatus.py` — endpoint TradingView Server actualizado a 5051

### v3.8 — 2026-07-02
**server-api Fase 1 + fixes freeze UI + retiros FCI:**
- ✅ ítem 59 — `server-api` Fase 1 operativo en `MyNode/server-api/` (PM2, puerto 8050). Express + mysql2 + API key + rate limit. Endpoints: `/health`, `/db/portfolio`, `/db/market`, `/db/consenso`, `/db/booktrading`, `/db/extractos`, `/db/query`, `/db/diagnostics`. Config en `Claude-Cowork-Scripts/mysql_config.json`.
- ✅ `MyMessageBox.grab_release()` — fix freeze app tras cerrar diálogo (grab_set no se liberaba con withdraw)
- ✅ `start_stock` — carga BD primero, `run()` (yfinance×41) en hilo background `InitStock_BG` — mismo patrón que Crypto
- ✅ `on_treeview_select` — guard `if self.select_activo:` evita crash con selección vacía
- ✅ `construir_extracto_fci` — retiros con `abs()` para evitar negativos cuando `cantidad` es negativa (rescates)

### v3.7 — 2026-07-01
**Sentimiento integrado en modelos IA + fixes SELL/BUY:**
- ✅ ítem 48 — Módulo Sentimiento operativo: `Agente_Sentimiento` @8h + `Agente_InterpreteSentimiento` @24h. Voto `Sent` activo en Consenso. Depuración extendida a 5 meses. 40 días de histórico, 39 símbolos, 22K lecturas.
- ✅ ítem 50 — Sentimiento como feature en modelos BUY/SELL: `enriquecer_con_sentimiento()` en flujo de entrenamiento. Modelos reentrenados (SELL: 81%±7 / BUY: 81%±8 precisión). `predecir_modelo()` con guard para columnas faltantes. 2do retrain programado agosto → ítem 64.
- ✅ `Agente_ClasificadorCrypto` — reclasifica activos crypto con estrategia NULL o vieja vía Claude Haiku
- ✅ `MyMessageBox` — fix TclError bad window path (withdraw+wait_variable)
- ✅ Fix raíz SWK/CRNT: `filtrar=False` en ManagerSell/ManagerBuy + gate bypass por confianza IA
- ✅ EMA tendencia SELL corregida: `e20>e50>e100` (pico alcista = momento de toma de ganancias)
- ✅ Entrenamiento en hilo de fondo — UI no se bloquea durante RF fit
- ✅ `ref-consenso.md` creado en Obsidian — referencia simple votos/tags/screener

### v3.6 — 2026-06-23
**IB WebSocket + colores panel APIs + rename automático tickers:**
- ✅ `Class_SystemStatus.py` — colores en panel APIs: verde=conectado, rojo=inactivo (lista principal + ventana detalle). Simplificado a solo verde/rojo (sin naranja intermedio)
- ✅ `Class_ApiIBrks.py` — override `create_session()` no-interactivo: loguea banner con timestamp al logger `IBroks_Client` pero nunca llama `input()` ni bloquea el thread daemon
- ✅ `Class_websocket_IB.py` legacy movido a `AppTest/run_ib_websocket.py` — credenciales desde `BDsystem.get_sesion_by_vehiculo("Stock")`, puerto 5501, `import ssl` agregado; eliminado del raíz para evitar sesiones IB competidoras desde VS Code
- ✅ `Modulos_Mysql.py` — `MarketScreen.rename_symbol(old, new, account)`: renombra ticker en 7 tablas en una sola transacción: `market`, `booktrading`, `oportunidadesbuysell`, `order_trader`, `trazaplan`, `youtube_candidatos`, `ia_trace`
- ✅ `Class_Screener.py` — `cleanup_market` Phase 2: consulta Yahoo individual para cada `not_found`; si Yahoo redirige a nuevo ticker → `rename_symbol()` en lugar de eliminar; si no → `market.delete()` como antes
- 📋 ítem 58 anotado — migración IB legacy a nueva librería (intento anterior revertido)

### v3.5 — 2026-06-15
**FCI — Descarga automática + cierre residuales + Telegram menu:**
- ✅ `Class_BrowserFCI.py` — módulo async Playwright: `download_bbva()` + `download_santander()` con `launch_persistent_context` (sesión persistente entre runs), shadow DOM traversal para DNI BBVA, `download.suggested_filename` para conservar nombre original Santander (`movimientos-de-superfondos-*.xlsx`)
- ✅ Bloqueo en primera falla: `_check_blocked()` / `_set_blocked()` / `reset_blocked()` vía `browser_fci_blocked.json` — impide reintentos automáticos hasta intervención manual
- ✅ `Agente_BrowserFCI` en `Class_AgentManager.py` — `@wait_rate(3600, persist=True)`, ventana L-V 8:30–9:59; si bloqueado → agrega a `DataHub.system_alerts` (no push directo)
- ✅ `FinanceScreen.get_bank_credentials(bank_name)` en `Modulos_Mysql.py` — lee `login_user`/`login_pass` de tabla `fin_banks`
- ✅ `AppTest/run_test_browser_fci.py` + `run_test_browser_santander.py` — scripts de prueba con env var `APPOO_PROFILE` + `BDsystem.configure()`
- ✅ `PlanInversion.close_residual_fci(account, symbol)` en `Modulos_Mysql.py` — cierra posición FCI residual (<$5): `activa='N'` + `stock=0` en booktrading; `iactiva='N'` + `position=0` en inversion
- ✅ `Agente_MonitorBooktrading` — auto-llama `close_residual_fci()` para alertas `residual_fci`; solo notifica manualmente las de `book_stock≈0` (stocks/crypto)
- ✅ `update_FCI_en_positions()` — filtra `costobase<=5 or position<=0` en `self.ars.positions` para no renderizar residuales en el panel
- ✅ `schedule_diaria_performace` — mensaje "CNV gate bloqueado" bajado de WARNING → DEBUG (eliminado ruido cada 90s)
- ✅ Telegram menú — botón dinámico "🚨 Alertas (N)" / "🔕 Alertas"; handler `"alertas"` muestra y limpia `DataHub.system_alerts`; `/start` y `/menu` muestran el menú con botones; menú auto-enviado al iniciar el bot (sin necesidad de escribir `/menu`)

### v3.4 — 2026-06-03
**Escalonamiento de salida — diseño completo:**
- 📋 ítem 53 anotado — escalonamiento activos volátiles (categoriaActivo='N')
- ✅ Fix `otros_activos.symbol` CHAR(25) → VARCHAR(100) + `descripcion` CHAR(80) → VARCHAR(120) — evita error 1406 en insert_otros_activos con nombres de fondos FCI
- ✅ `Doc/preservation_claude_dynamic_design.md` — Fase 2 diseñada: tipo orden LMT (last×0.995), validación Claude técnicos (RSI_d/RSI_w/EMA), modos automatico/autorizado, estados normal/escalon_pendiente/esperando_reset, botón toggle panel Agentes, timeout autorizado 30min → cancela sin ejecutar, json_detalle para aprendizaje futuro

### v3.3 — 2026-06-02
**Preservation activo + fixes Lista de Ordenes + alertas IB Gateway:**
- ✅ ítem 42 — `Agente_ManagerPreservation` activo y validado: 5 STOPs colocados en primera corrida
- ✅ Fix preservation first-run skip — `_preservation_get_config` ya no retorna `False` en primera llamada; evalúa inmediatamente
- ✅ Fix duplicate STOP orders — `preservation_last_run` ahora persiste como `_last_run_{vehiculo}` en `preservation_state.json`; sobrevive cierre/reapertura del Chatbot
- ✅ Fix ventana Diversificación — tamaño ampliado `847×780` + `resizable(True,True)`; botón Cancel ya no queda cortado
- ✅ Lista de Ordenes — columna `Stop` (auxPrice de IB) para órdenes STP LMT; columna `id_enviar` eliminada de la vista; `displaycolumns` para ocultar columnas internas sin líneas separadoras fantasma; sort automático por symbol dentro de cada grupo vehiculo
- ✅ Alerta IB Gateway caído → Telegram vía `DataHub.system_alerts` (class-level queue); `_flush_system_alerts()` async en loop agentesIA; alerta reconexión exitosa en `_ib_on_reconnect`
- ✅ Preservation dinámica con Claude Haiku — `_claude_preservation_eval` + `_build_preservation_context` (DataHub tiempo real) + `insert_preservation_order`; key `ClaudeAPIP` separada; `json_detalle` en `order_trader`; `select_preservation_context` (market + sentiment, sin oportunidades)
- ✅ Lista de Ordenes — columna `IA` (🤖) con doble-click abre popup análisis Claude: stop_final, urgencia, razón, consenso, inst_score, RSI, MACD
- ✅ `Class_SystemStatus.py` — fix canvas matplotlib `fill=tk.X` para que `self.connect` (panel API) sea visible debajo del área de recursos
- ✅ `AppTest/run_preservation_eval.py` — script standalone de validación preservation con Claude; validado contra TradingView (BP, CVS, CRNT, PLUG, UUUU, VALE)
- 📋 ítem 52 anotado — niveles jerárquicos en panel Agentes + ajuste columnas

### v3.2 — 2026-05-25
**YouTube Scanner + AgentManager + Cache tab:**
- ✅ `ConvergIA/Scanner_YouTube.py` — RSS 6 canales hispanos → Claude extrae nombres → `yf.Search()` ticker → `yf.fast_info` valida → `youtube_candidatos` BD
- ✅ Tablas `youtube_canales` (score, detecciones, validados, last_scan) + `youtube_candidatos` (apariciones, confidence, canales, status: pending/approved/rejected)
- ✅ `Agente_YouTubeScanner` @wait_rate(86400) registrado en `AgentManager.register_threads()`
- ✅ Popup "Candidatos" en Screener: tabla con En Market / En Cartera; colores verde=cartera / gris=market; Comprar → market(T) + status=approved; Rechazar → status=rejected
- ✅ Deduplicación `seen_ids` = solo IDs del RSS actual (máx ~90), no acumulado histórico
- ✅ Cleanup automático cada scan: rechaza candidatos expirados (apariciones=1 AND >15d ó <3 AND >30d)
- ✅ `ApiCostTracker` filtrado por `workspace_id` — muestra costos del workspace AppOO, no org total
- ✅ Cache tab rediseñado: árbol agrupado por vehiculo (Stock/Crypto/Referencia), collapsed por defecto, OHLCV últimas 15 filas, preserva selección en refresh
- ✅ `AgentManager` 4 domain loggers (Agente.Stock/Crypto/IA/Infra) + `YouTubeScanner` registrado en `Class_debugging.py`
- ✅ `version.py` → 10.3.0 / 2026-05-25
- ✅ ítem 51 — fixes producción: `date` → `datetime.now().date()`, rate-limit Yahoo (`time.sleep(0.3)` + eliminar `yf.fast_info`), `canal_origen` busca por nombre empresa en lugar de ticker, filtra símbolos >10 chars. Pendiente: `market_cap` (Yahoo Search no lo devuelve).

### v3.1 — 2026-05-23
**Panel Agentes + fixes:**
- ✅ ítem 49 — Panel "Agentes" en SystemStatus: treeview con Intervalo/Estado/Run/Próxima/Descripción; doble-click toggle activo/inactivo; clic derecho Activar/Desactivar; "Activar todos"; persistencia en `tmp/agents_config.json`; auto-refresh cada 10s (una sola lectura de `agents_schedule.json` por tick)
- ✅ Fix Run(0): `task_name = name` alineado con nombre de hilo — contadores ahora muestran iteraciones reales
- ✅ `Agente_ManagerPreservation`: SKIP por IB offline bajado de WARNING → DEBUG (estado normal, no error)
- ✅ Docs branch limpiada: eliminados 142 archivos `.py/.bat` — `docs` ahora solo contiene `.md` y `Doc/`; resuelve conflictos al cambiar de rama
- ✅ ítem 48 fixes: voto `Sent` como columna explícita en popup Consenso; weekend guard en `Agente_Sentimiento` e `Agente_InterpreteSentimiento` (sáb/dom = SKIP)
- 🧪 ítem 50 infra: `load_sentiment_features` en `MarketScreen` + `enriquecer_con_sentimiento` en modelos sell/buy — retrain pendiente ~1 mes de histórico

### v3.0 — 2026-05-22
**Módulo Sentimiento + Keys Claude por módulo:**
- ✅ ítem 48 — `ConvergIA/Scanner_Sentimiento.py`: fetch noticias por símbolo vía `yf.Ticker.news` + clasificación Claude Haiku en batches → {sym: +1/0/-1} → `market_sentiment` BD
- ✅ `ConvergIA/Interprete_Sentimiento.py`: análisis histórico 7 días por símbolo → patrón (acumulacion/distribucion/neutro/inflexion) + interpretación en español → `market_sentiment_analysis` BD
- ✅ `ConvergIA/ThemeMapper.py`: lee BD → `voto_tech_alignment(sym, sentiment, analysis)` → prioridad patrón histórico > sentimiento puntual
- ✅ 7 métodos nuevos en `MarketScreen`: `bulk_save_sentiment`, `load_latest_sentiment`, `load_sentiment_history`, `save_sentiment_analysis`, `load_sentiment_analysis`, `sentiment_already_run_today`, `cleanup_sentiment`
- ✅ `SchemasSQL/market_sentiment.sql` — DDL tablas `market_sentiment` + `market_sentiment_analysis` (creadas en BD)
- ✅ `Agente_Sentimiento` @wait_rate(3600) + `Agente_InterpreteSentimiento` @wait_rate(86400) registrados en loop agentes
- ✅ Voto `"Sent"` agregado al Consenso en `Class_Screener.py` (logger: `Sentimiento`)
- ✅ Keys Claude separadas por módulo en tabla `sesion`: `ClaudeAPIS` (Sentimiento), `ClaudeAPIE` (ETF), `ClaudeAPIC` (Chat) — permite monitorear consumo por módulo en console.anthropic.com
- ✅ `AppTest/run_claude_api_test.py` — valida las 3 keys en una sola corrida
- ✅ `AppTest/run_tech_alignment.py` — prueba end-to-end: Scanner + Intérprete + votos resultantes
- ✅ `AGENTES_SCHEDULE` — `Agente_Sentimiento` + `Agente_InterpreteSentimiento` agregados al dashboard
- ✅ `version.py` — `10.1.0` → `10.2.0`

### v2.9 — 2026-05-21
**Infraestructura + Pipeline 13F + Modelos IA:**
- ✅ ítem 47 — `sync_fund_filings` Opción B corrió 2026-05-21 05:47, OK
- ✅ `load_screener_health` — `pendientes` y `por_renovar` filtrados por account (antes contaban universo global 98K → ahora solo ~7.7K fondos relevantes); números correctos: 389 por_renovar / 4910 pendientes
- ✅ `profiles/main.json` — `tmp_path` absoluto `deploy\tmp` (relativo `"..\tmp"` daba `MyPython\tmp` desde VS Code → log en lugar equivocado)
- ✅ VS Code terminal — venv activo automáticamente + `APPOO_TMP` inyectado vía `terminal.integrated.env.windows`; log siempre en `deploy\logs\`
- ✅ `register_thread` — agrega thread a `DataHub.procesos` e incrementa `Run(N)` en cada iteración del wrapper; todos los agentes muestran contador real
- ✅ `sync_fund_filings` — parámetro `progress_cb` opcional; `Agente_FundFilings` pasa callback que actualiza `Run(i)` cada 100 fondos
- ✅ Modelos BUY/SELL — `rango_13w_pct`, `rango_26w_pct`, `rango_52w_pct` agregados como features en `aplanar_datos_tecnicos()` y `cargar_datos()`; reentrenamiento ejecutado sin novedad

### v2.8 — 2026-05-13
**TV Panel + Consenso + Infraestructura:**
- ✅ ítem 44 — TV panel v2: toggle QTY/USD con estado persistente entre redraws; equivalente siempre visible en ambas direcciones; Crypto usa `toFixed(4)` (no `Math.floor`); minimize no se pierde en el redraw 3s; Crypto incluido en chips cartera
- ✅ `stop_tv_server()` — `shutdown()` antes de `server_close()`: elimina `WinError 10038` al cerrar la app
- ✅ `refresh_consenso_tags` — incluye voto Mod (7 votos unificados con panel Consenso); `_load_csv_signals()` extraída como función de módulo
- ✅ Notificación Telegram: denominador corregido `/6` → `/7`
- ✅ `Panel Crypto mrg (FALLBACK equity)` — bajado de WARNING → DEBUG (no ensucia log mientras LtvControl no corrió)
- ✅ `profiles/main.json` + `profiles/hijo.json` — `tmp_path` corregido a `AppOO\tmp` (era `dist\AppOO\tmp`)
- ✅ `edgar_13f.py` — `_13F_SAVE_DIR` usa `APPOO_TMP` env var (fix path en build PyInstaller)
- ✅ `Class_debugging.py` — log path derivado de `APPOO_TMP` (unifica logs en `MyPython\logs\` siempre)
- ✅ `buildExe.bat` — `%~dp0` + backup/restore `tmp/` antes/después del build

### v2.7 — 2026-05-12
**Releases + UI + Infraestructura:**
- ✅ ítem 45 — `DashMainV9_ia.py` → `DashMain.py`; `version.py` con `APP_NAME="DashMain"`, `VERSION="10.0.0"`, `RELEASE_DATE`; splash y título de ventana leen de `version.py`; `DashMain_hijo.py` y `buildExe.bat` actualizados
- ✅ Splash screen: barra de progreso `ttk.Progressbar` 12 pasos — muestra avance módulo a módulo al iniciar
- ✅ Fix ventana vacía al arrancar: `self.root.withdraw()` en `__init__` justo después de `tk.Tk()`; `state("zoomed")` movido a después de `deiconify()` en `run()` — eliminado el flash de ventana en blanco
- ✅ Fix `Class_FondosInversion` — `self.path` usa `APPOO_TMP` env var con fallback `os.getcwd()/tmp` + `makedirs(exist_ok=True)` — resuelve `WinError 3` al correr desde VS Code
- ✅ Fix `tmp_old/` en git status — agregado a `.gitignore`
- ✅ BUY dialog — "Importe" renombrado a "USD"; `lbl_calc` reubicado en misma fila que entry (column=2) — recupera botón Cancel que quedaba desplazado
- ✅ ítem 43 — Modo "importe USD" implementado: `bt2` readonly Entry (QTY/USD), `lbm` Listbox, `lbl_calc` muestra qty calculado en tiempo real, `_get_qty_final()` calcula qty correcta al enviar; `_get_lot_exp()` nuevo método privado respeta decimales lotSize Crypto

### v2.6 — 2026-05-11
**FCI extractos — corrección NAV real + distribución hijo:**
- ✅ ítem 41 — Ejecutable hijo: `buildExe_hijo.bat` → `dist/AppOO_hijo.exe` onefile; `profiles/hijo.json` (Crypto, Ars, BotCrypto, Finance); tag `v9.1.0-hijo` publicado en GitHub Releases; `AppTest/export_hijo.bat` exporta schema + datos de referencia para setup BD hijo
- ✅ Fix tabs en blanco (`DashMainV9_ia.py`): eliminadas 10 llamadas `.pack()` en frames hijos del Notebook — conflicto con geometry manager de `ttk.Notebook` hacía desaparecer todas las tabs
- ✅ Splash screen minimalista al arranque: `_splash_open()` / `_splash_step()` — ventana borderless centrada, actualiza estado por módulo hasta `mainloop()`
- ✅ `tmp_path` absoluto en `profiles/main.json` — evita que el tmp se cree en `AppOO/` en vez de `dist/AppOO/tmp`
- ✅ `construir_extracto_fci` — parámetro `vehiculo` explícito; SANT0001 pasa `vehiculo="BBVA.ARS"` (único vehiculo en `performa_inversion` para ambas cuentas)
- ✅ `construir_extracto_fci` — `is_month_end` reemplazado por `groupby(to_period("M")).last()` — captura último día de mercado del mes aunque no sea fin de mes calendario; extracto siempre graba fecha fin de mes calendario
- ✅ UPDATE extractos BD — 25 registros: BBVA0001 (Nov-2024→Abr-2026) + SANT0001 (Oct-2025→Abr-2026) actualizados con `navcierre` y `costobase` reales desde `performa_inversion`

### v2.5 — 2026-05-06
**Defensa multicapa precios yfinance + Agente Splits:**
- ✅ ítem 34 — `Agente_SplitsControl` + `sync_splits()`: ya implementado y activo; fix bug timezone `datetime64[ns, America/New_York]` vs Timestamp naive en comparación de índice — `tz_localize` al timezone del índice antes de filtrar
- ✅ fix `auto_adjust=False` en `get_yfinance(vehiculo=Dividends)` — elimina corrupción de precios ADR (ABEV, BP) en raíz
- ✅ Cache quirúrgica: `DataFrameCache.add_bypass(symbol)` — invalida solo el símbolo corrupto, no todo el caché
- ✅ Cuarentena automática: 3+ purgas en 6h → `quarantine_symbols.json` → `detalle_book` saltea símbolo 24h (rompe loop infinito)
- ✅ `Agente_PerformaValidator`: log cache stats + `add_bypass` por anomalía + CRITICAL si cuarentena
- ✅ Guardian `close > basic*200` eliminado de `write_csv` — creaba gaps silenciosos incompatibles con validator
- ✅ `DataFrameCache.stats()`: size, maxsize, ttl, hits, misses, clears, bypass, symbols
- ✅ Decorator no cachea DataFrames vacíos (evita cachear errores transitorios de yfinance)
- ✅ fix `sync_splits` timezone: `pd.Timestamp(primera_compra).tz_localize(splits.index.tz)` cuando índice es tz-aware
- ✅ `AppTest/run_diag_abev_yfinance.py` — script diagnóstico reproducción exacta de detalle_book

**Cambio de enfoque 2026-11-10 (`5888d73`) — la cuarentena y la purga del hueco no quedaron como se cerraron
acá.** Las líneas de arriba siguen describiendo lo que se implementó ese día; lo que cambió es el enfoque:

- **Un hueco ya no se purga.** El `DELETE ... WHERE Date >= fecha` borraba hacia **adelante** desde una fila
  **ausente**: en esa fecha no hay nada que borrar y se llevaba las posteriores, que son las buenas. Y la
  condición del hueco exige una fila posterior, así que el borrado destruía la evidencia sin reparar nada y
  el hueco volvía a detectarse a la hora siguiente. Lo único que regenera un hueco es el retroceso del
  schedule.
- **La cuarentena se evaluaba al final y sólo condicionaba el reset del schedule**, así que un símbolo
  cuarentenado se seguía borrando y ya no se regeneraba: frenaba el rescate, no el daño. Hoy se evalúa
  **antes** de purgar y bloquea la purga.
- **El archivo `quarantine_symbols.json` no existe en disco** — el estado vive en la clave `quarantine` de
  `cache_health`. `_QUARANTINE_TTL` era un local muerto.
- **La cuarentena manufacturaba el hueco que el validador detectaba:** `detalle_book`
  (`Modulos_Comunes.py:408`) saltea el símbolo cuarentenado, y ese salto **crea** la fila ausente.

Daño medido antes del arreglo: **13 símbolos con la serie truncada** y `performa_inversion` vacía desde el
**2026-11-03**. Reparado en la misma corrida.

### v2.4 — 2026-05-05
**Booktrading monitor + corrección cantidades:**
- 🐛 Root cause identificado y corregido: `insert_booktrading` leía `ustock` antes del commit → segundo insert del mismo símbolo/fecha quedaba con stock incorrecto
- ✅ Fix `Modulos_Mysql.py` — `insert_booktrading` + `insert_booktrading_bottrader`: tras INSERT+commit, UPDATE recalcula `stock = SUM(cantidad)` desde BD usando `cursor.lastrowid` — elimina el desfase sin importar cuántas transacciones del mismo símbolo se inserten en la misma fecha
- ✅ `AppTest/run_monitor_booktrading.py` — compara `booktrading.stock` del último registro vs `inversion.position` (fuente de verdad IB); reporta desvíos; flag `--fix` genera SQLs correctivos
- ✅ 4 cantidades corregidas manualmente en booktrading + inversion: CRNT (+20 fantasma — fila duplicada 2026-03-23), SKLZ (+12 fantasma), BTI (+1 — doble entrada 2026-03-31), CVS (−2 — compras faltantes)
- ✅ KYN corregido — booktrading mostraba stock=150 pero inversion=0 (posición cerrada)
- ✅ Monitor post-corrección: 1 alerta activa restante — CFRXQ (340 en inversion, sin registros en booktrading)

### v2.3 — 2026-05-02
- ✅ ítem 6 — `backup_diario.bat` v2.2: dumps planos en Drive sin subcarpetas, retención 5 últimos `.sql` por conteo, log fijo `backup_diario.log` (sobreescribe cada corrida), dump local se elimina tras copia a Drive

### v2.2 — 2026-05-02
- ✅ ítem 29 — Órdenes desde TV: `POST /order` en `Class_BrowserBridge.py` conecta con broker vía `_order_callback` → `put_order`; userscript muestra estado (Submitted/PreSubmitted/FILLED) y limpia qty; refresh automático del panel post-orden
- ✅ ítem 29 (extensión) — Selector de cartera en TV panel: botón ≡ en header abre lista de chips con todos los símbolos en posición; clic en chip hace `POST /current` → `_switch_callback` → `_abrir_tradingview(symbol)` → TV navega al símbolo; botón flotante 📊 siempre visible para reabrir el panel
- ✅ ítem 25 — primer intento de conectar cartera con co-work (superado por MCP server Fase 3 — 2026-07-03)
- ✅ ítem 33 — rebuild diaria_performance desde 2025-12-20: `run_balance_booktrading.py` sin residuos; `run_fix_hasi_stock.py` corrigió 19 registros HASI (5 acciones fantasma desde sec=25); rebuild completo ejecutado

### v2.1 — 2026-05-01
- ✅ ítem 36 — Guard anti doble-tap Telegram: `put_order_aprovate_telegram()` verifica `estado == "ejecutada"` antes de enviar al broker; `handle_callback()` llama `edit_message_reply_markup(reply_markup=None)` al primer tap para quitar los botones inmediatamente — dos capas de protección evitan ejecución duplicada de órdenes

### v2.0 — 2026-04-30
- 🐛 4 bugs identificados y corregidos en `Modulos_Comunes.py` + `Modulos_Mysql.py` (pipeline diaria_performance → performa_inversion)
- ✅ `detalle_book`: soporte `fecha_deliste` por símbolo
- ✅ `mark_booktrading_delisted(fecha_deliste=None)` — nuevo parámetro opcional
- ✅ `AppTest/run_balance_booktrading.py` + `run_diag_missing_symbols.py` + `run_solo_performa.py` + `run_rebuild_diaria_cartera.py`

### v1.9 — 2026-04-26
- ✅ Guardián precios yfinance en `write_csv()` — descarta precios que difieren >20x del costo promedio
- ✅ `IPerformance.purgar_desde(account, vehiculo, desde)` — reparación limpia de diaria_performance + performa_inversion
- ✅ Pre-carga `DataHub.info` al arranque para IB offline

### v1.8 — 2026-04-24
- ✅ ítem 26 — Fallback yfinance cuando IB offline
- ✅ ítem 27 — Fix sector preservation en `update_inversion_stock()`

### v1.7 — 2026-04-20
- ✅ floatShares + inst_score v2 + Gate Consenso Telegram

### v1.6 — 2026-04-15
- ✅ Chatbot rediseñado + `_consultar_claude()` Claude Haiku API

### v1.5 — 2026-04-14
- ✅ Race condition stocks + `Agente_ClasificadorETF` Claude Haiku

### v1.4 — 2026-04-13
- ✅ TV toggle + BUY/SELL desde TV + Gmail Fase 0

### v1.3 — 2026-04-13
- ✅ `Class_ServiciosCrypto.py` Earn↔Spot + LTV gráfico

### v1.2 — 2026-04-13
- ✅ Parsers extractos BBVA + Santander (PDF)

### v1.1 — 2026-04-13
- ✅ `BinancePay` + KPIs Finance rediseñados

### v1.0 — 2026-04-05
- ✅ TradingView integrado + Módulo Finanzas Personales
