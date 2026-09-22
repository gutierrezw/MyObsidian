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
| 🧪 75 | **Stock/Reconcile** | **`Agente_LotesReconcile` — detección automática de desfase lotes vs posición IB** — Detectar cuando `SUM(cantidad WHERE activa='Y' AND codigo='O')` ≠ `inversion.position` por símbolo. Motivado por VGSH (2026-07-22): el campo `booktrading.stock` final era correcto (14) pero la suma de lotes activos daba 18 — el desfase solo se notó por casualidad en una captura de pantalla. **Contexto del bug VGSH:** SELL -4 del 2026-03-20 no marcó el lote Jan-27 (5 shares) como `activa='N'`; hubo que partir manualmente el lote en 4-cerrado + 1-abierto. **Dos chequeos necesarios (el segundo es el que faltaba):** (1) `booktrading.stock` último registro vs `inversion.position` — ya existe en `AppTest/run_monitor_booktrading.py`; (2) `SUM(cantidad) WHERE activa='Y' AND codigo='O'` vs `inversion.position` — el que detecta el bug de lotes. **Implementación:** lógica en `Class_customer.py` o `Modulos_Mysql.py` método `check_lotes_vs_position(account, divisa)` → retorna lista de dicts `{simbolo, lotes_sum, ib_position, delta}`. Agente en `Class_AgentManager.py` `@wait_rate(86400, persist=True, desc="Reconcile lotes vs IB (24h)", nivel=2)` → llama al método → si hay deltas ≠ 0 → log WARNING con detalle por símbolo + `DataHub.system_alerts`. **Excluir:** `divisa='ARS'` (FCI — lotes no aplican igual), `delisted=1`, `codigo='C'`. **Reutilizar:** lógica de `run_monitor_booktrading.py` para obtener `inversion.position`; el chequeo (1) puede foldearse en el mismo agente para unificar. | **Alta** |
| 68 | **Infraestructura/MCP** | Tools MCP bajo demanda + detección de recurrencia — agregar tools específicos en `routes/mcp.js` cuando una consulta se repite. Evitar SQL libre (riesgo Tunnel). **Criterio manual:** si Claude hizo el mismo script externo más de una vez → candidato a tool. **Criterio automático (idea):** loguear queries recurrentes en sesiones de co-work (VS Code + Desktop) → cuando un patrón se repite N veces → sugerir o auto-crear el endpoint. Objetivo: reducir fricción progresivamente sin intervención manual cada vez. | Baja |
| 18 | **Auto-Remediación** | BD: crear tablas `fallos`, `app_metrics` (`bd_metrics` se retiró — no era del dominio app, era BD/infraestructura) | Media |
| 19 | **Auto-Remediación** | Agentes: `Agente_FallosLog` + `Agente_MetricasCodigo` (`Agente_MetricasBD` se retiró — no era del dominio app) | Media |
| 22 | **Auto-Remediación** | UI tab System: panel "Fallos & Métricas" — treeview fallos + resumen calidad de código | Media |
| 38 | **Gmail/Productividad** | Depuración bandeja Gmail con Claude Desktop: clasificar, etiquetar y archivar correos masivos; definir reglas de limpieza recurrente; usar MCP Gmail tools de Claude Desktop | Media |
| 39 | **BotCrypto/Analytics** | `run_bot_analytics.py`: parsear JSON técnico en `booktrading` (RSI/MACD/ATR/Fibonacci × 3 timeframes diaria/semanal/mensual) de trades cerrados → tabla correlación condición→WR; identificar patrones de entrada ganadores/perdedores para mejorar reglas del scoring | Media |
| 51 | **IA/Investigación** | Revisar agentes financieros que ofrece Claude (Managed Agents API) y evaluar integración al proyecto de inversiones — análisis de portafolio, señales, alertas u otros casos de uso relevantes | Media |
| 52 | **Infraestructura/Agentes** | Panel Agentes — niveles jerárquicos: N1 Datos (MarketScreener, EdgarFunds, FundFilings, 13FHoldings, Sentimiento, YouTubeScanner), N2 Señales (13FScores, InstitucionalScore, ConsensoCache, InterpreteSentimiento, ClasificadorETF, StockBeta), N3 Decisiones (ManagerPreservation, SyncOrders, LtvControl, OrderEodCleanup), N4 Soporte (PriceSync, PerformaValidator, SplitsControl, ExtractosWatcher, AuditPortfolio, ApiCostTracker). Agregar campo `nivel` en `AGENTES_SCHEDULE`, agrupar por nivel en treeview con separador visual, ajustar columnas del panel (ancho + orden). | Media |
| 55 | **IA/Consenso** | Tech Alignment — 7º voto Consenso: RSS TechCrunch+MIT Review → `voto_tech_alignment(symbol)`. Señal para **nuevas oportunidades** según tesis de inversión, no para gestión de cartera activa. **Diseño revisado 2026-07-23:** los feeds RSS ya vienen organizados por tema (no hay que clasificar con Haiku). Feeds directos: `techcrunch.com/category/artificial-intelligence/feed/`, `/biotech-health/feed/`, `/fintech/feed/`; MIT: `/topic/artificial-intelligence/feed/`, `/biotechnology/feed/`, `/climate/feed/`. Sin suscripción, gratis. **Lógica simplificada:** si feed temático tiene ≥ N artículos nuevos hoy → tema "caliente" → símbolos mapeados a ese tema reciben +1. Haiku no necesario para clasificar artículos. **Pendiente clave:** mapeo símbolo→tema — no sale directo de `sector`/`industry` Yahoo. Opciones: (a) tabla manual, (b) Haiku infiere una vez por símbolo y se persiste en BD. `Scanner_Tecnologias.py` en `ConvergIA/` aún no existe. | Baja |
| 56 | **Stock/Oportunidades** | Re-entry Scanner — detectar ex-activos con condiciones mejores que la entrada original: ROI histórico > 0 + consenso favorable + precio actual < avgcost histórico. `get_reentry_candidates()` en `PlanInversion` + `Agente_ReentryScanner` @24h → `DataHub.system_alerts`. Diseño en `Doc/reentry_scanner_design.md`. | Media |
| 58 | **Infraestructura/IB** | Migrar `Class_Ibrks.py` legacy a librería oficial de IB — intento anterior revertido por complejidad. Arrancar en rama separada, validar con `AppTest/run_ib_websocket.py` antes de tocar main. La reconexión automática (`_tickle_loop`) debe quedar igual que hoy. | Baja |
| 71 | **FCI/BrowserFCI** | **Primera automatización ejecución FCI** — Santander: traspaso directo entre fondos vía Playwright. BBVA: rescate + suscripción separados. Canal Telegram como aprobador (propuesta → /ok → ejecuta). Candidato destino por `select_fci_rf_candidato` (más deprimido). Todo en `Class_BrowserFCI.py`, reutilizando perfiles Chrome y credenciales existentes. **Pendiente:** guide & capture de ambos bancos + separar señal RV-captura vs RF-acumulación. Idea en `10-Memoria/idea-fci-browser-ejecucion.md`. | Alta |
| 72 | **FCI/IA** | **Contexto FCI en Claude IA** — agregar bloque FCI en `_armar_contexto_ia()` (`Class_DashBot.py`): spread actual por fondo (vs_piso, vs_techo, señal), candidato RF más deprimido (`select_fci_rf_candidato`), señales RV con ganancia + destino de rotación sugerido. Requiere método en `AnalisisFCI` que devuelva dict de contexto sin abrir ventana. Objetivo: Claude puede recomendar rotación específica ("rotá hacia FBA Renta Pesos, está 24.5% bajo el piso"). Primer producto para cuenta supervisada. | Alta |
| 62 | **Infraestructura/Migración** | Mantenimiento versiones Node.js — definir proceso equivalente a Python: evaluar `nvm-windows` como gestor de versiones, documentar versión mínima requerida por `server-api`, validar PM2 + dependencias npm tras cada upgrade. Ref: [[ref-instalacion]] | Baja |
| 73 | **FCI/DiariaCNV** | **Bug: días faltantes en `diaria_cnv` cuando CNV publica tarde** — El `Agente_DiariaCNV` corre durante el día; si CNV publica la planilla de Fecha N después del horario de corrida, ese día queda con datos parciales o sin datos para algunos fondos. `backfill_historico_cnv` solo aplica para fondos nuevos, no para gaps de fondos existentes. **Fix temporal:** threshold 30% en TWR (Modulos_Comunes.py) anula saltos imposibles causados por precios faltantes. **Fix definitivo:** al terminar el download diario, verificar si algún CAFCI activo tiene gaps en los últimos 3 días; si los hay, descargar la planilla de esa fecha y usar `update()` en vez de `insert_CNV()` (para que sobreescriba registros parciales). Ver `insert_diaria_CNV()` — usa `if not found → INSERT`, ignorando registros parciales. | Media |
| 79 | **UI/Style Guide** | **Migrar resto de la app a `Flat.TButton` + Segoe UI 9 + Entry con bg/fg explícitos + `ui_section_bar()` para sesiones** — hoy migradas Editar Plan, Editar Vehículo, botón Cancel de Diversificación y Variables de Entorno completa (ver `spec-style-guide.md`). Migrar el resto (Screener, Consenso, popups de órdenes, Setup general, etc.) de a una, cuando se toquen por otro motivo — no es un sprint de refactor dedicado. | Baja |
| 80 | **UI/Style Guide** | **Mover `font_base`/`btn`/`entry` al JSON de `DataHub.colors` en BD** — hoy `Flat.TButton` y el font Segoe UI 9 son constantes en `style_app()` (`Modulos_Utilitarios.py`), no forman parte del JSON configurable de la sesión `DataHub` (ver [[ref-datahub]]). Requiere `UPDATE` sobre esa sesión en producción — evaluar antes de hacerlo. | Baja |
| 81 | **IA/Agente_ClaudeIA** | **Correcciones previas a integrar riesgos/`salida_emergencia` en Capa 4** — bloqueado hasta resolver, tras revisión crítica independiente ([[prompt-revision-opus-riesgos-salida-emergencia]], ver [[debate-2026-08-19-integracion-tabs-datahub]]). (1) **Corregir modelo mental del rollout** — `Agente_ClaudeIA` corre solo en Stock (`Class_DashBot.py:93,100-102,545,570,861,2615`), no hay 3 vehículos entre los que "propagar"; el plan de rollout debe partir de eso. (2) **Verificar ancho real de columna `variablesplan.ditem`/`observaciones`** — hoy truncados a 50 chars en `Modulos_Mysql.py` (`update_variablesplan_item()` líneas 3766-3772, `insert_variablesplan_item()` líneas 3783-3790); insuficiente para un criterio de decisión (~250 tokens máx sumando ambos campos), evaluar subir el límite (posible migración de columna). (3) **Definir el gate ejecutable de `salida_emergencia`** — sobre las columnas `valor`/`unidad` de `variablesplan` (hoy hardcodeadas a `0`/`''` en el insert), no solo como texto en el prompt; debe decidirse antes de tocar `_armar_contexto_ia()`/`_claude_ia_eval()`, con vista a dónde engancha (antes de `_claude_ia_eval()` en Fase 1, antes de `execute_order()` en Fase 3). (4) **Trazabilidad real, no fake** — `gates_ok` hoy es `{}` literal (`Class_DashBot.py:575`); si se agrega, debe ser un campo que el propio modelo declare en el JSON de salida (ej. `riesgos_aplicados`, contrato en líneas 878-880), no algo recalculado en Python post-hoc a partir de lo que se envió al prompt. **Colateral, no bloqueante:** verificar si el callback Telegram `ia_ejecutar\|{trace_id}` (Fase 2 "Voz", `Class_DashBot.py:589`) realmente ejecuta algo o el botón "✅ Ejecutar" no hace nada todavía. | **Alta** |


| 83 | **Venta/Umbrales** | **Calibración de umbrales de venta contra `booktrading` — medición por ventana, no histórica** — Herramienta: `AppTest/run_booktrading_roi.py` (solo lectura), acepta ventana `6m` / `ytd` / `12m` / fecha y reporta por vehículo la distribución de ROI y ganancia **por orden** (símbolo+día, que es lo que mide `min_ganancia`) y cuántas habrían pasado cada umbral. Ver sección 3.5 de [[design-autonomo]]. **Automatizado 2026-08-25:** `Agente_RoiVentas` (`Class_AgentManager.py`, `@wait_rate(2592000)`, ventana fija 6m) corre la misma medición para Stock y Crypto con los umbrales vigentes de `DataHub.gains_config()` y la deja en el log `Agente.Infra`; lógica en `PlanInversion.roi_ordenes_venta()`. Qué se hace con la serie queda pendiente. **Regla que queda asentada:** ningún umbral de venta se mueve sin correr esta medición sobre la ventana vigente — el histórico completo arranca en 2020 y describe una operación que ya no existe (otro capital, otro tamaño de posición, ninguna de las herramientas actuales). **Estado 2026-08-25:** *Stock* medido sobre 2026 (44 órdenes) — ganancia mediana 110 USD, `min_ganancia`=90 deja pasar 64% de las órdenes y `min_ganancia`=200 cae justo en el p90 (4 de 44): **los dos valores quedan validados**, y con esto se corrige —no se borra— la nota del ítem #53 sobre que 200 dejaba solo el escenario 100%, que venía de leer el histórico. *Crypto* no tiene muestra: 2 órdenes en todo 2026 (BTCUSDT y BNBUSDT, 22-23 de agosto, menos de 30 USD cada una) — `min_ganancia` 150/300 queda **sin evidencia ni a favor ni en contra**, se revisa cuando haya ventas del año, no por analogía con Stock. *Escalón de ROI* (×2.2 Stock / ×1.5 Crypto): medido y **cerrado, queda como está**. **Siguiente paso natural:** cuando Oportunidades/GainsCapture/Preservation acumulen ventas propias, la misma medición pasa de describir lo que hizo el usuario a describir lo que hicieron los módulos — que es el dato con el que se calibra el modo autónomo. | Media |
| 84 | **Stock/Preservation** | **El EXIT cancela en el broker aunque Preservation esté en DRY-RUN** — `_preservation_run_vehiculo()` (`Class_AgentManager.py:1021-1050`) llama a `DataHub.preservation_cancel_order()` en la rama EXIT sin ninguna guarda de simulación; `is_live` se calcula recién en la línea 1171, muy por debajo. Un DRY-RUN que debería no tocar nada cancelaría una orden real en IB. **Hoy no dispara**: la rama EXIT necesita un símbolo con `order_id` persistido en `deploy/tmp/preservation_state.json`, y ese archivo hoy solo tiene `_last_run_Stock` / `_last_run_Crypto`. **Se abre apenas Preservation persista un STOP** — es decir, en la primera corrida que emita de verdad. **Anotado para pensarlo el 2026-08-31, no arreglado**: el fix (mover el cálculo de `is_live` arriba de la rama EXIT, o guardar la cancelación) es chico, pero toca el orden de un método que se está observando en producción y no se quiso mezclar con el cambio de ventana ni con el contador. Retomar antes de sacar el DRY-RUN. Ver [[design-preservation]] § "Lo que falta antes de sacar el DRY-RUN". **Bloquea la salida de DRY-RUN de Preservation** — hilo heredado del ítem 76 al cerrarse el 2026-09-09: mientras el EXIT cancele en el broker sin guarda de simulación, `_preservation_dry_run = False` no es una decisión que se pueda tomar. | **Alta** |
| 85 | **Venta/Trazabilidad** | **No hay puente entre una recomendación y la orden que produjo** — `symbol_decision_history.order_trader_id` está en NULL en el 100% de las filas (Preservation y GainsCapture lo pasan literalmente como `None`), y `order_trader.json_audit_log` está vacío en las 50 órdenes de agosto pese a que [[MEMORY]] lo describe como "el HUB de historial de decisiones". Con las dos puntas nulas **no existe forma de unir una decisión con su orden**: se puede ver qué recomendó Claude y se puede ver qué se ejecutó, pero no que lo segundo salga de lo primero. Consecuencia práctica: no se puede medir la tasa de acierto de los módulos de venta, que es justo el dato que pide #83 para calibrar el modo autónomo. **Anotado para pensarlo el 2026-08-31.** El contador `veces` (2026-08-31) redujo el ruido de la tabla — 64 filas a 9 — pero no toca este puente. Evidencia y caso testigo (BTG vendido a mano el 25/08 mientras GainsCapture recomendaba vender) en [[design-gains-capture]] § "La traza cuenta repeticiones en vez de repetirse". **A decidir antes de implementar:** si el puente se escribe al emitir (el agente ya tiene el `id` de `order_trader`) o al confirmar en `Agente_SyncOrders`; y si `json_audit_log` sigue teniendo razón de ser una vez que exista `order_trader_id`, o queda como duplicado. | Media |
| 86 | **IA/Sentimiento** | **El sentimiento se carga para una sola cuenta y el CSV de venta trae tres** — `predecir_oportunidades()` (`Class_IA_modelos.py:494` y `:952`) llama `MarketScreen().load_sentiment_features(account)` con **una** cuenta; los dos paneles de `Class_SystemStatus.py` (`:3164`, `:3731`) hacen lo mismo con `chatbot.account`. El CSV de venta mezcla `<cuenta_ib>`, `BBVA0001` y `SANT0001`, así que los símbolos de las otras dos cuentas predicen con las features de sentimiento rellenadas en 0.0. **Síntoma medido 2026-09-03:** los FCI del panel Sell (SUPERFONDO, FBA ACCIONES, SUPERGESTIÓN) salen todos entre 0.43 y 0.47 — confianza aplastada al centro, sin capacidad de discriminar entre ellos. El WARNING de `ClassMoodeloIA: predecir_modelo(): features ausentes rellenadas con 0.0` es el que lo delata. **Ruta:** cargar el sentimiento por las cuentas presentes en el df (agrupar por `account` y hacer el merge por cuenta), no por una sola. Sin esto cualquier calibración de umbral sobre FCI mide ruido. | **Alta** |
| 87 | **IA/Dataset** | **La etiqueta del dataset dice "no la ejecuté", no "era mala"** — Métricas al 2026-09-03: **Sell** 121 muestras, accuracy 79%±6; las 71 *rechazadas* promedian ROI 37,5% y $65 de profit contra 43,3% y $102 de las 50 aprobadas — la separación es chica porque `rec=-1` marca lo que el usuario no ejecutó, no una operación perdedora. Ese es el techo del 79% y no lo mueve reentrenar. **Buy** está peor: 84 muestras, accuracy 61%±8, contra un baseline de clase mayoritaria de 51% (43 de 84) — el modelo aporta ~10 puntos con ±8 de desvío, por eso sigue en modo **Etiquetando**. **Nota operativa:** en ambos paneles "Muestras para entrenar" == "Total con decisión" (84 y 121), o sea el modelo ya consumió todo el dataset y reentrenar hoy devuelve el mismo modelo; el entrenamiento es manual (`run_entraminetoSell` / `run_entrenamientoBuy`, botón **Entrenar**), no hay agente. **Ruta:** definir una etiqueta con resultado real — cruzar contra `booktrading` el ROI que la operación habría dado — en vez de la decisión del usuario. Se apoya en la herramienta del ítem 83. | Media |
| 91 | **Plan/Medición** | **El plan de inversión no mira el valor de mercado en ningún punto, y el dato ya viaja descartado** — Detectado el 2026-09-20 midiendo la brecha del panel de Finanzas: la cartera valía **0,727 de lo aportado** (79.713 invertidos → 57.847 a mercado, −21.866; Stock 0,71, Crypto 0,62, BBVA.ARS 0,98, con `SUM(unrealizedpnl)` cuadrando la brecha al centavo). Los dos indicadores de `trazaplan` son ciegos a esa pérdida: `efectividad = (tinversion − vision) / vision` compara aportes contra meta de aportes, y `trendimiento = beneficios / costobase` usa `extractos.crecimiento`, que es `Realized S/T Profit + Realized L/T Profit` (`Class_DataFrame.py:840`) — **solo realizado**. Con eso un año puede cerrar `Cumplido` mientras el patrimonio cae. **El dato para arreglarlo ya se lee y se tira:** `select_extracto("sum*")` trae `SUM(navcierre)` —el valor de cierre de cada mes— y `update_plan()` (`Class_gestion.py`) usa solo `costobase`; `navcierre` llega al dict y nadie lo toca. Propuesta: mostrar `navcierre` junto a `tinversion` en la tabla del plan y en `chart_trazaplan()`, para ver **en qué año se abrió la brecha** — sin tablas ni consultas nuevas. Verificar primero que `navcierre` esté poblado hacia atrás (un cierre con 0 leería como pérdida total). Contexto y medición completa en `20-Proyecto/spec-finanzas.md` § "La base del avance pasa a ser el capital invertido". | Media |
| 90 | **Finanzas/Vehículos** | **Cuadrar el flujo de dinero entre vehículos: distinguir rotación de "salir de apuros"** — El usuario lo planteó el 2026-09-19: *"los FCI no me marcan, lo uso para salir de apuros también... eso es lo que debemos cuadrar, aunque a veces puedo rotar"*. Un retiro de vehículo hoy es ambiguo: **si la plata reaparece en otro vehículo (o en otro fondo del mismo banco) es rotación** y el patrimonio no se mueve; **si no reaparece en ninguno, salió a consumo** — el patrimonio baja y el ahorro de ese mes fue menor de lo que muestra el panel. Es el espejo exacto del interés de margen: usar crédito ya pesa en el objetivo de libertad financiera, **usar el colchón todavía no**. El FCI cumple las dos funciones (inversión y fondo de emergencia) y nada lo distingue. **Etapa 1 — bloqueante: `extractos.depositos`/`retiros` significa cuatro cosas distintas según el vehículo**, así que sumar entre vehículos hoy da un número sin significado. Solo IB registra flujo de dinero real (`Class_DataFrame.py`: `Amount` de `Electronic Fund Transfer` / `Disbursement`); Crypto cuenta **compras y ventas** como depósito/retiro (`Class_gestion.py` `construir_extracto_crypto`, `codigo='O'`/`'C'`); FCI hace lo mismo dividido por `factor_cambio` (`construir_extracto_fci`), mezclando suscripción real con rotación entre fondos; BotCrypto está en **`0.0` fijo** (`construir_extracto_botcrypto`) con el comentario *"realmente no es nuevo capital solo itera sobre el mismo capital"* — o sea el error conceptual ya se detectó y se corrigió **solo ahí**, sin volver a Crypto ni a FCI. Consecuencia medible: una rotación FCI→IB se ve de un solo lado. **Etapa 2 — el cuadre:** emparejar retiro de A contra depósito en B por monto y ventana (mes y mes siguiente, por el lag de acreditación), y lo que no empareja marcarlo como salida a consumo. La contrapartida bancaria ya está en `fin_transactions` como `transfer`, así que el cruce tiene tres puntas, no dos. **Riesgo de doble conteo a descartar primero:** si un rescate de FCI quedó clasificado como **ingreso** en vez de transferencia, infla el ingreso del mes y la tasa de ahorro — el panel diría que ahorró cuando consumió patrimonio. Hay una consulta de verificación entregada (sin correr) en la sesión del 2026-09-19. **Relación con otros pasos:** es la sustancia del paso **1.7** de [[spec-finanzas]] (conciliar inversiones contra el extracto del vehículo) y se apoya en el **1.6** (saldos). **No hay ahorro real medido hoy:** la tasa de ahorro del panel es *"lo que no gasté"* (`fin_transactions`), no *"lo que invertí"*; `extractos.depositos` es el mismo hecho visto del otro lado y el contraste entre ambos es lo que valida el número de libertad financiera. | **Alta** |
| 89 | **Finanzas/Doc** | **Documentar cómo se construye cada vista del panel de Finanzas — hoy los números no se pueden auditar sin leer el código** — El panel muestra cinco vistas (KPIs, Movimientos, Cobertura, Comprometido, Flujo) y ninguna dice de dónde sale su número. **Por qué importa, con dos casos de esta misma sesión (2026-09-19):** (1) el promedio de la vista Flujo divide por **meses con movimiento**, no por meses de calendario —1Y divide por 8— y eso cambia todas las categorías sin que nada en pantalla lo declare; (2) el KPI `Deuda Total` del panel superior **suma margen IB + préstamo Binance**, así que leerlo contra el techo de 7.000 USD (que es solo sobre IB) da un número equivocado — se leyó mal dos veces antes de mirar el código. Un número que el usuario no puede reconstruir no lo puede desafiar. **Qué debe llevar cada vista:** el método que la calcula, la tabla y las columnas de origen, **con qué fecha agrupa** (`_SQL_FECHA` = `COALESCE(billing_date, date)` en casi todas, y la excepción deliberada de `get_coverage()`, que mide cuándo se cargó movimiento real), qué filas entran y cuáles se excluyen y por qué (`category_type`, `expense_class`, `SKIP_MARKERS`, `tracked_since`), el divisor y la ventana, los supuestos numéricos con su valor (`_FLOW_TASA_RETIRO` 4%, `_FREEDOM_RENDIMIENTO_REAL` 5% real, `_FREEDOM_HORIZONTE_CUOTAS` 120 meses, el ×300 del número de libertad financiera) y **qué NO cubre** — el mes en curso queda afuera, el avance del progreso es un techo mientras falte el saldo del préstamo (paso 1.6), y el interés del préstamo Binance no entra al costo de vida porque `extractos.imargen` es solo IB. **Dónde:** sección nueva en `20-Proyecto/spec-finanzas.md`, una subsección por vista, no un doc nuevo (ver [[doc-creation-protocol]]). Lo escrito hasta ahora está repartido en el registro de fases y se lee como historia, no como referencia. **Candidato natural a que parte viva en el panel:** un tooltip o una línea al pie con el divisor y la ventana de la vista activa, por la regla de que una consulta que se mira dos veces termina siendo una vista de la app. | Media |
| 88 | **Venta/Trazabilidad** | **`json_detalle.capas` sólo existe para SELL** — el rastro de las 7 capas se implementó únicamente en el camino de venta (ver v5.2). BUY tiene otros nombres de capa y hoy corre con la capa 3 en cortocircuito y la capa 6 salteada por `modo_etiquetado_buy`, así que replicarlo tal cual no aplica. **Además queda abierto, del mismo trabajo:** (1) una fila rechazada en capa 3 sólo deja rastro si el símbolo **ya** tiene registro en `oportunidadesbuysell` — las filas nacen en capa 4, un símbolo que nunca llegó ahí no tiene dónde escribir, y ese caso pertenece a `symbol_decision_history` (necesita diseño de dedup, ver ítem 85); (2) el orden real del código no es 6→7 — el gate de calendario (numerado 7 por convención del usuario) corre **antes** de `Agente_message_Manager_sell` (6), así que con el mercado cerrado el JSON muestra `7:false` sin `6`. Se dejó la numeración del usuario a propósito: es la que usa para leer el flujo. | Baja |
| 92 | **Stock/Reconcile** | **Tres filas de `booktrading` con identificador fabricado o mal copiado — el reconcile no las puede ver** — Detectadas el 2026-09-21 al cruzar por `exec_id` (ítem cerrado, ver [[ref-ib-reconcile]]). Ninguna es un hecho faltante: son filas cuyo `idtrans` no identifica la ejecución que dicen representar, así que **el cruce por execID las da por buenas y el difuso también** — la cantidad cuadra en las tres. **(a) CIG `sec=9` — la única fila del libro con un `idtrans` inventado.** Es una copia de `sec=8` (14/01/2025, 50 @ 1,72) con una `W` pegada al execID para esquivar la clave única. El hecho real está en Flex: **25/03/2025, 50 @ 1,84** en dos fills de la orden `0065e681.00031072.67e234a0.0003` — `000100df.67e2cb07.01.01` (10 acc) y `000100df.67e2cc9e.01.01` (40 acc), a las 18:45:50 y 20:01:19 hora del libro (Flex va 2h atrás). Fecha y precio falsos; **costo base subestimado en 6,00 USD**, de los cuales **5,18 ya se realizaron** como ganancia declarada de más en las 4 ventas posteriores (2,00 + 1,82 + 0,68 + 0,68) y **0,82 siguen vivos** en el `basico` (2,0811 cuando debería ser 2,0820 sobre 872 acciones). Corregirlo es el procedimiento ENB —borrar `sec=9`, `raw_insert_bt_trade()` de los dos hechos reales, `recalculate_stock_chain()`— y **reescribe cuatro años de la serie por 6 USD**: la decisión de si vale la pena está abierta. **(b) TLRY `sec=23`** (19/04/2024) lleva el execID de `sec=22` (15/04). El correcto está en Flex: `0002258e.662271b9.01.01`. Es un `UPDATE` de una sola columna, no toca cantidades ni la cadena — el más barato de los tres. (Las cantidades del libro son post-split 1:10 contra el pre-split de Flex, por eso las sumas no comparan; no es un hallazgo aparte.) **(c) FIRY `sec=34/35`** (24/04/2025) comparten execID siendo dos compras de 1 acción distintas. La secuencia de esa orden va `...fca`, falta `...fcb`, sigue `...fcc` → casi seguro una debería ser `fcb`, **pero no se puede confirmar**: los CSV Flex traen 5 filas de FIRY desde junio 2026 contra 58 del libro desde 2021 — el ticker viene de un rename y esa fecha no está cubierta con ese nombre. Queda pendiente de un Flex que cubra el ticker anterior. **Lo que importa más que los tres casos:** un error de fecha/precio con la cantidad correcta **no lo detecta ningún control actual** — ni el reconcile ni la cadena de `stock`. Vale evaluar un chequeo de coherencia fecha+precio contra `ib_flex_trades` sobre las filas que ya cruzan por execID, que es donde el dato existe de los dos lados. | Media |


---

## Historial

### v5.5 — 2026-09-09
**GainsCapture y Preservation salen de observación — ítems 53 y 76 CERRADOS:**
- ✅ **ítem 🧪 53 — `Agente_GainsCapture`.** Desbloqueado el 2026-08-29 (H5 cerrado con el gate cruzado). El único punto que quedaba abierto era calibrar `min_ganancia`, resuelto hoy: Stock baja de **200 a 150** en `sesion.parameters`. Medido con `AppTest/run_booktrading_roi.py` sobre la ventana vigente (12m, 61 órdenes): la cobertura pasa de **4 órdenes (6,6%) a 10 (16,4%)** — B ×2, HASI ×2, PBR ×2, de 157 a 196 USD y ROI 33–85%, ninguna marginal. El valor cargó en vivo a las **06:43:18** (`config cargada | min_roi=20% | min_gan=150.0 | modo=SUPERVISADO`). Crypto queda en 300, sin tocar.
  ⚠️ **Se cierra sin una sola orden emitida, y eso queda dicho.** GainsCapture no produjo ninguna venta en 12 meses. La corrida de las 06:43, ya con 150, sigue en cero: de **13 candidatos** `categoriaActivo='N'`, **10 mueren en `min_roi` y 3 en `min_ganancia`**. Lo que se cierra es la implementación, no la prueba de que el mandato dispare. **El gate que hoy manda es `min_roi=20%`**, no la ganancia — si el agente sigue mudo, ese es el parámetro a mirar, y el hilo vive en el ítem 83.
  **Doc:** `20-Proyecto/design-gains-capture.md` § "Calibrado 2026-09-09" — `e46d6d2` (vault).
- ✅ **ítem 🧪 76 — Preservation Fase 1 mejorada.** Los cinco puntos del ítem están implementados y los cinco hallazgos que la revisión independiente abrió sobre él quedaron cerrados el 2026-08-27 (H3 ratchet, H4 cancel+send, H6 Crypto en DRY-RUN, H7 `PRECIO_MINIMO` eliminado, H8 fallback SMA20). Se suma hoy el reorden del gate del techo, que evita el contexto de Claude en los símbolos que igual se descartan sin cambiar ninguna decisión — `be8cd8b` (MyPython), `f858d54` (vault).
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
- **Estado:** CERRADO — comiteado el 2026-09-06 (`dc229cf`, MyPython) y **verificado en pantalla ese mismo día**, conforme el usuario.

### v5.3 — 2026-09-04
**Revisión de `agentes_venta.log`: un defecto real y 96% de ruido — CORREGIDOS:**
- ✅ **Preservation Crypto no podía evaluar ningún símbolo — doble conversión de ticket.** BNBUSDT calificaba (`ROI=18.4% ≥ 18% → evaluando`) y moría en el paso siguiente (`datos insuficientes (0 rows, CacheHut + yfinance) → SKIP`), **9 corridas seguidas** cada 2h entre el 2026-09-03 11:37 y el 2026-09-04 03:37. `get_yfinance(vehiculo="Crypto")` **espera el símbolo Binance**: convierte internamente para `yf.Ticker` y pasa el `ticket` crudo a `get_klines_info()`. `preservation_get_atr()` y `preservation_get_sma()` (`Class_customer.py:1082` y `:1103`) lo pre-convertían con `convierte_ticket_crypto()`, así que Binance recibía `BNB-USD` y devolvía 0 filas. **El fallo es silencioso** porque la conversión es idempotente sobre `BNB-USD` y nada levanta excepción — solo el `return None, "datos insuficientes"` del helper, que el loop trata como SKIP normal. Afectaba a los **dos** helpers, o sea ATR y SMA20: sin ellos no hay stop y **ningún símbolo Crypto llegaba a evaluarse**. Corregido pasando `symbol` directo. **Stock nunca estuvo afectado.** No se detectó antes porque Crypto entró al loop recién el 2026-08-31 y en DRY-RUN. **Encontrado por lectura de código, no reproducido** — falta verlo en la próxima revisión Crypto en vivo.
- ✅ **El log de venta pasa de ~288 líneas/día a ~2 por reinicio más una por cambio real.** De 711 líneas del archivo, **455 son de los dos días post-deploy** de la apertura de corrida (`eef4873`) y ~30 son señal. GainsCapture escribía 3 líneas por corrida por vehículo cada 30 min y las tres eran idénticas entre corridas. Dos cambios: (1) la config (`min_roi`, `min_gan`, `modo`) se loguea **al cargarla y cuando cambia**, igual que la línea `config cargada` que Preservation ya tenía, en vez de repetirse en cada corrida; (2) el par posiciones + CIERRE se emite **solo cuando cambia el desglose**, con `repetidas=N` diciendo cuántas corridas mudas hubo antes — mismo criterio que `symbol_decision_history.veces`. El estado vive en memoria del proceso: tras un reinicio la primera corrida vuelve a emitir todo, que es lo correcto porque un reinicio es información. **No se revierte la apertura** — sigue haciendo falta distinguir "corrió y no había candidatos" de "no corrió"; lo que cambia es cuándo habla.
- ⚠️ **Falsa alarma descartada, queda anotada.** El conteo global de aperturas contra cierres daba desparejo (GainsCapture 99/71, Preservation Crypto 48/17) y parecía un `return` mudo a mitad de corrida. No lo es: el CIERRE lo agregó `eef4873` (2026-09-02 18:45) y todas las aperturas huérfanas son anteriores. **Desde el 2026-09-03 el pareo es exacto** (2/2, 15/15, 63/63, 63/63). Anotado para no volver a investigarlo.
- **Señal que sí dejó el log:** PBR (Stock) subió de ROI 12,2% a 20,6% entre el 08-31 y el 09-03 sin gatillar nunca — siempre `protege N < gainInversion 70.00 → SKIP`, con máximo en `protege 65.67` el 09-02 12:36, corto por **4,33**. Entre el 09-02 y el 09-03 la posición pasó de `qty` 22 a 14 (venta manual). Es el dato que pide el ítem 83 para calibrar.
- **Doc:** `20-Proyecto/design-preservation.md` § "Preservation Crypto no podía evaluar ningún símbolo" y `20-Proyecto/design-gains-capture.md` § "La apertura se emitía en cada corrida".
- **Estado:** comiteado el 2026-09-06 — `fb53756` (MyPython). **Falta verificarlo en vivo:** la revisión Crypto corre cada 2h y tiene que emitir `Preservation(Crypto/BNBUSDT): ... ATR=... sma20=...` en vez de `datos insuficientes (0 rows, CacheHut + yfinance) → SKIP`. Si vuelve `datos insuficientes`, la causa es otra y la doble conversión no era el problema.

### v5.2 — 2026-09-03
**Camino único de predicción y trazabilidad de las 7 capas de venta — SIN COMITEAR (validado en vivo):**
- ✅ **El panel y el agente dejan de dar números distintos** — el panel Sell/Buy IA reconstruía la predicción por su cuenta y llegaba a otro número que el agente sobre la misma fila. Caso testigo: **PBR 33% — panel 0.9449 contra agente 0.5705**; en BUY la divergencia además invertía el resultado (PFLT 0.470 mostrado contra 0.694 real, 3 COMPRAR en pantalla contra 5 reales). Ahora los dos caminos entran por `predecir_oportunidades(df, account, columnas_map)` (`Class_IA_modelos.py`), que fija la secuencia `hash_id → rename → aplanar → sentimiento → modelo → merge por hash_id`. Se agregó un candado: `ClassMoodeloIA` emite **WARNING** cuando `predecir_modelo` rellena features ausentes con 0.0 — es el que destapó el ítem 86. El logger ya está en WARNING por defecto (`Class_debugging.py:338`); si el panel Debugging lo subió a ERROR en una sesión previa, `tmp/logger_levels.json` lo reaplica al arrancar y el mensaje no se escribe.
- ✅ **Traza de las 7 capas en `oportunidadesbuysell.json_detalle.capas`** — cada capa del camino de venta se marca **donde realmente decide** (no hay un reconstructor central), en un objeto `{"<capa>": {"ok": bool, "dato": "<motivo o valor medido>"}}`. Las claves son los nombres reales de los métodos, a pedido del usuario: `1_csv_OptionSales_write`, `2_Agente_ManagerSell`, `3_evaluar_oportunidades_sell_con_IA`, `4_oportunity_handler_sell`, `5_gate_menu`, `6_Agente_message_Manager_sell`, `7_opportunity_handler_message_sell`. Método nuevo `actualizar_capas()` (`Modulos_Mysql.py`) con `JSON_SET` sobre la columna `json` — **no toca `timestamp`**: esa columna dice cuándo corrió el pipeline completo y es diagnóstico cargado (una fila de venta congelada a las 18:14 mientras las compras marcaban 20:12 fue lo que probó que el pipeline de venta se había detenido); anotar una capa no es una corrida.
  **Defecto encontrado y corregido en la misma sesión, a raíz de que el usuario pidió sustentar el volumen de escrituras:** `Agente_ManagerSell` **no tiene `@wait_rate`** — corre dentro de `agentesIA()` con `time.sleep(15)` todo el día → **5.760 ciclos/día** × 23 filas del CSV = **~132.000 UPDATE/día** si se escribe en cada pasada. El candado `_capas_ultimo` firmaba `json.dumps(capas)` **incluyendo el `dato`**, y el dato de la capa 1 lleva ROI y ganancia vivos que se mueven con cada tick: la firma cambiaba casi siempre y el candado no frenaba nada — exactamente las escrituras que decía evitar. Corregido: la firma toma **sólo los `ok`**. **Consecuencia aceptada:** el `dato` guardado es una foto del momento en que el veredicto cambió por última vez, no un valor vivo; para valores vivos están `roi` y `profit` en el mismo `json_detalle`, que sí se refrescan en cada corrida.
  **Verificado en vivo tras reinicio (2026-09-03):** la fila 658 (PBR 33%) escribió capas 1–3 con `3_evaluar_oportunidades_sell_con_IA` en `false` (`confianza 0.57 vs umbral 0.65`) y **dejó el `timestamp` intacto** en 02:14:40. Las capas 4–7 no aparecen porque la corrida se corta en la 3, que es el comportamiento esperado. Las filas anteriores al cambio quedan sin capas — no se rellenan hacia atrás.
- **Doc:** `20-Proyecto/ref-oportunidades.md` v2.3 — secciones nuevas **§8 Camino único de predicción** y **§9 Trazabilidad — json_detalle.capas**.
- **Estado:** comiteado y pusheado el 2026-09-03 — `0cf9c09` (MyPython) y `4e5f294` (vault). *(El título decía "SIN COMITEAR": era cierto al escribirlo, quedó superado ese mismo día.)*

### v5.1 — 2026-08-30
**TWR real, deriva del reloj, ganancias realizadas Crypto y monitoreo de schema — CERRADOS:**
- ✅ ítem 74 — **TWR real para cartera Stock**: la rama `tipo in ("Stock", "Crypto")` de `performa_asset()` (`Modulos_Comunes.py`) ya no usa el ratio simple `performa / raiz - 1`; calcula TWR diario `value / (value.shift(1) + new_capital) - 1` y lo compone, reutilizando `select_bbva_ars_cashflows(categoria=, cuentas=)` — el mismo método de BBVA.ARS parametrizado, no uno nuevo. Umbral de anulación de saltos 0.50 (contra 0.30 de FCI) porque Stock/Crypto son más volátiles. **Dos defectos encontrados al cerrarlo, ambos corregidos en la misma sesión:** (1) el cashflow se calculaba con `basico` — el promedio móvil de la posición — en vez de `preciotrans`, el precio real de la operación, inflando el denominador y empujando el acumulado hacia −100% (Stock: 93.068 de flujo contra 51.222 reales; commit `28c3ee4`); (2) las ventanas del gráfico recortaban la serie acumulada sin rebasear, así que 1M/3M/6M/1Y/5Y mostraban el mismo % final y solo cambiaba el zoom — ahora se recomponen contra el primer día de la ventana, `(1+c)/(1+c[0])-1` (commit `52b414c`). El mismo error, en su variante de **resta de acumulados**, vivía también en `crear_grafico_vs_indice()` de `Class_Analisis.py` y afectaba cartera, índice y Alpha (commit `924ad94`). Resultado: Stock −92,76% → **+1,64%**, Crypto −98,87% → **−93,67%**, BBVA.ARS −54,54% → **−24,45%**. Detalle en `10-Memoria/sesion-2026-08-30-twr-y-rebase.md`.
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
- ✅ ítem 57 — Panel UI editable para restricciones de cartera del agente: implementado vía `edit_plan()`/`_edit_riesgos()` en `Class_gestion.py`, persistido en `sesion.parameters.agente_ia.plan` (no `llave_privada`, nombre de columna corregido respecto al ítem original), editable desde UI sin reiniciar app. Sesión 2026-08-19 extendió esto a plan compartido entre Stock/Crypto/BotCrypto (`_sync_plan_restricciones()`, commit `9a1a1b3`) y conectó las barras KPI Leverage/Deuda Total del panel superior de `DashMain.py` a `deuda_max_pct` (commit `71a4aa7`). `leverage_max` y `risk_real_max` quedan documentados como pendientes de aclarar semántica (ver `10-Memoria/sesion-2026-08-19-kpi-panel-deuda-max-pct.md`) — no bloquean el cierre de este ítem, que era sobre la existencia del panel editable.

### v4.9 — 2026-08-15
**Gate Crypto 24/7 en performa_inversion — CERRADO:**
- ✅ ítem 78 — Desfase performa_inversion Crypto: root cause definitivo era `get_ultimo_dia_mercado(market="Crypto")` (Class_DataFrame.py:626) dependiendo de la serie `BTC-USD` de Yahoo para decidir "hay día nuevo" — un hueco en esa serie (falta fila 08-14) dejaba el gate trabado, aunque las diarias de booktrading ya estaban listas. Fix (commit ad786aa): Crypto ya no descarga el índice para el gate, retorna `hoy - 1 día` directo — el índice de referencia real (`p_referencia`) se sigue descargando aparte, sin cambios, en `crea_dataframe_index()`. Mismo bug duplicado en `Class_BotCryptoUI.py:1819`, corregido por ser la misma función compartida. Validado: usuario reinició la app y confirmó "funciono".

### v4.8 — 2026-08-04
**Gráficos Diversificación — fix NaN en lugar correcto:**
- 🧪 ítem 77 — Gráficos de rentabilidad (sesión 2026-08-04):
  - 🐛 **Root cause identificado:** `draw_rentabilidad()` en Class_DataFrame.py usaba `datos["Close"].iloc[-1]` sin validar NaN. Cuando yfinance devuelve último registro vacío (común en PLUG), falla silenciosamente.
  - ✅ **Fix aplicado (commit 3ff3892):** Filtrar `datos_valid = datos[datos["Close"].notna()]` antes de usar price_now. Valida que datos_valid no esté vacío.
  - ✅ **Stock (PLUG):** Gráfico de rentabilidad ahora se muestra ✓
  - ❌ **FCI (FBA HORIZONTE):** Aún no muestra gráfico. Investigando: `get_yf_CNV()` retorna DataFrame vacío. Pendiente verificar si hay registros en `diaria_cnv` para ese símbolo.
  - 📝 **Cambios innecesarios:** Commits a345dc3, a5aa55c, 4480dac (debug/fixes en Class_customer) no eran necesarios — el problema estaba en Class_DataFrame.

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
- ✅ ítem 21 — Depuración imports `Modulos_python.py`: vulture 69 → 0 hallazgos (commit 777ea82)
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
