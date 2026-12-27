# Módulo Auto-Remediación — AppOO

## Objetivo

Sistema de monitoreo continuo que detecta fallos de **AppOO como aplicación** (excepciones,
agentes caídos, calidad de código) y mide calidad de código, los registra en BD con
trazabilidad histórica y los expone: la calidad de código en la pestaña Código del System y los fallos en el tablero
"Procesos programados". Sienta las bases para remediación automática asistida por IA en fases posteriores.

> Este doc es exclusivamente sobre la app (AppOO). El schema de MySQL es infraestructura,
> no una falla de la app — no es un tema relacionado, vive aparte en [[design-schema-monitor]]/[[design-report-center]].

---

## Dimensiones de monitoreo

### 1. Calidad de código — mensual
**Fuente:** `AppOO/metricas_codigo.py`, que mide un commit con `git archive` (AST, radon y vulture) y guarda la
fila en `app_metrics`. Desde el 2026-11-29; cómo mide y cómo se verificó, en [[plan-refactor]] § Fase 0.
La corre `Agente_MetricasCodigo` una vez por mes, salvo bajo AppOO.exe, y la serie se ve en la pestaña **Código**
del System.

Métricas registradas, con delta contra el commit anterior:
- Archivos, líneas, clases, funciones; funciones de más de 100 y de 200 líneas
- Complejidad radon: promedio y bloques D, E y F
- Duplicación exacta y nombres de método repetidos entre clases
- Hallazgos vulture al 60 %, por tipo

La actividad git (commits del período) ya no se guarda: se vuelve a sacar de git cuando haga falta.

**Acción futura:** feed al LLM (Claude API) para sugerir/aplicar limpieza de imports y dead code.

---

### 2. Fallos del log — cada 6 h
**Código listo desde el 2026-12-27:** `AppOO/fallos_log.py`, que corre `Agente_FallosLog`.

**Fuente:** los tres logs de la app con sus rotaciones: el común (`dashmain_log_old` / `dashmain_log_even`),
`agentes.log` y `agentes_venta.log`, en la carpeta que devuelve `dir_logs()` (`Class_debugging.py`).

- **Solo ERROR y CRITICAL.** WARNING no entra: los agentes informan su resultado a ese nivel.
- **Un registro de varias líneas es uno:** el traceback de `logger.exception` y el bloque `====` de
  `handle_exception_*` se pegan al registro que los abre.
- **La firma agrupa el mismo fallo:** el mensaje con los hexadecimales de 16 o más caracteres en `<hex>`, los dígitos
  en `#` y los blancos colapsados. Así la cuenta, el monto o el puerto no lo parten en varios. La **huella** es el
  sha1 de `módulo|nivel|firma` e identifica el tipo de fallo.
- **Una fila por tipo de fallo (huella), sin importar el día:** primera vez, última vez y veces. Lo decidió el
  usuario el 2026-12-27, antes de crear la tabla: un fallo que se repite una semana es un registro, no siete. Lo que
  se pierde es ver si un fallo crece de un día a otro.
- **Cada corrida suma solo lo nuevo:** cuenta los registros posteriores a la `ultima_vez` guardada de ese tipo, con
  milisegundos. Volver a correr no duplica, y un log que rotó o se borró no baja lo contado. Lo que el log común
  tenía sin leer cuando se borró al arrancar la app se pierde. Si no puede leer lo guardado, no escribe.
- **Cada 6 h, no diario:** el log común se borra al arrancar la app en un día de la otra paridad
  (`handled_CacheLogger_name()`), y con una lectura por día ese log se perdería entero.
- **El ruido conocido no se descarta:** la firma lo junta en una sola fila (las 513 pérdidas de sesión SSO de IB de
  la prueba del 2026-12-27 son una). `_NO_ES_FALLO` es solo para lo que se loguea a ERROR o CRITICAL sin ser un
  fallo: hoy, la línea "AgentesIA — schedule al arrancar" (`Class_DashBot.py`).
- La clasificación por categoría (bug de atributo, red, orden, socket, agente) no se hace: la firma y el módulo alcanzan
  para leerlo, y un tipo asignado por regla se desactualiza con cada mensaje nuevo.

Prueba del 2026-12-27 sobre los logs del deploy, sin guardar: 4 archivos, 668 registros, 36 tipos de fallo. Con la
marca en la última vez de cada tipo, la segunda lectura no suma nada.

---

### 3. UI
- **Calidad de código:** desde el 2026-11-29, en una pestaña propia del System, **Código**: una fila por commit medido
  y el delta de la última medición en la línea de estado.
- **Fallos:** desde el 2026-12-27, en el tablero [Procesos programados](https://claude.ai/artifact/QmH4huyUKyuSre7aNr1hRY)
  (BACKLOG 123), no en el System. Lo decidió el usuario al cerrar el 22: se ve desde Claude junto a los otros
  procesos, sin la app abierta. Lo lee la tool `get_procesos` de server-api (`lib/procesos.js`, `estadoFallos`).
  - Tarjeta "Fallos de AppOO": última lectura del agente, tipos vistos en los últimos 7 días y nuevos en 24 h.
  - Tabla: nivel, módulo, firma, veces (total desde la primera vez), primera vez, última vez y si es nuevo. Los
    nuevos van primero.
  - **Alertas:** el agente no corre hace más de 13 h (dos turnos de 6 h y una hora de margen), la tabla no se puede leer,
    un CRITICAL nuevo o tipos de ERROR nuevos en 24 h. "Nuevo" es el tipo cuya primera vez es de las últimas 24 h.
  - **Sale solo la firma.** La consulta no lee `mensaje`, que puede traer la cuenta de IB.

---

## Diseño de BD

### Tabla `fallos`

Una fila por tipo de fallo. La creó el usuario el 2026-12-27 con este DDL (BACKLOG 18, cerrado).

```sql
CREATE TABLE fallos (
  id INT NOT NULL AUTO_INCREMENT,
  huella CHAR(40) NOT NULL COMMENT 'sha1 de modulo|nivel|firma: identifica el tipo de fallo',
  modulo VARCHAR(60) NOT NULL COMMENT 'nombre del logger',
  nivel ENUM('ERROR','CRITICAL') NOT NULL,
  firma VARCHAR(500) NOT NULL COMMENT 'mensaje normalizado (dígitos #, hex <hex>); lo único que sale por el MCP',
  mensaje TEXT COMMENT 'último ejemplo crudo recortado a 2000; puede traer la cuenta de IB; no sale de la BD',
  ocurrencias BIGINT NOT NULL COMMENT 'veces desde primera_vez; cada corrida suma solo lo posterior a ultima_vez',
  primera_vez DATETIME(3) NOT NULL,
  ultima_vez DATETIME(3) NOT NULL COMMENT 'con milisegundos: es la marca hasta donde se contó',
  PRIMARY KEY (id),
  UNIQUE KEY uq_fallos_huella (huella)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
  COMMENT='Tipos de fallo (ERROR y CRITICAL) de los logs de AppOO; lo escribe Agente_FallosLog cada 6 h';
```

Escribe `BDsystem.upsert_fallos` (`Modulos_Mysql.py`) con `ON DUPLICATE KEY UPDATE` sobre `huella`: suma
`ocurrencias` y cambia `mensaje` solo si lo enviado empieza después de la `ultima_vez` guardada, y recién después
mueve `primera_vez` (`LEAST`) y `ultima_vez` (`GREATEST`). El orden importa: MySQL evalúa las asignaciones de
izquierda a derecha, y así dos corridas sobre los mismos registros no suman dos veces. La marca de cada tipo la lee
`BDsystem.select_fallos_ultima_vez`. Fuera de la app, solo lee la tabla `estadoFallos` de server-api.

Cambios contra el diseño original:
- **Sin `WARNING`:** es el nivel en que los agentes informan su resultado (§ 2).
- **Sin `tipo`:** la clasificación por regla no se hace (§ 2).
- **Sin `resuelto`:** un fallo que deja de pasar deja de mover su `ultima_vez`, y el tablero mira 7 días. Marcarlo a
  mano pide una UI que escriba en la BD.
- **`huella` y `firma` nuevas:** sin ellas el mismo fallo es una fila distinta por cada cuenta, monto o puerto.
- **Sin `fecha` (2026-12-27):** el primer DDL entregado ese día era una fila por día y huella, con `ocurrencias` como
  piso. El usuario lo cambió antes de crear la tabla a una fila por tipo (§ 2). Desde entonces `ocurrencias` es un
  conteo exacto, salvo lo que el log común tenía sin leer al borrarse o dos corridas a la vez sobre registros
  distintos.

### Tabla `app_metrics` — creada el 2026-11-29

Una fila por commit medido. Reemplaza el diseño por semana (`semana`, `commits`, `report_json`): la semana no
identifica el código medido y el commit sí, y medir el mismo commit dos veces reescribe la fila. **Si ningún número
cambió contra la medición anterior, la fila no se guarda**: repetiría la previa.

- **`commit_sha`** (único) y **`fecha_codigo`**, la fecha del commit: el eje de la serie y la base del delta.
  `fecha_medicion` es cuándo se midió.
- **Una columna por número que se sigue:** `archivos`, `lineas`, `clases`, `funciones`, `func_100`, `func_200`,
  `lineas_func_100`, `cc_promedio` (`float`), `cc_d`, `cc_e`, `cc_f`, `dup_grupos`, `dup_copias`, `dup_lineas`,
  `rep_copia`, `rep_casi`, `rep_override`, `rep_distinta`, `vulture_total` y vulture por tipo (`imports`,
  `funciones`, `clases`, `variables`, `atributos`, `argumentos`, `inalcanzable`). Los conteos van en `bigint`.
- **`detalle`** (`json`): lo que hay detrás de cada número. Una métrica nueva entra primero ahí y pasa a columna
  cuando se quiere seguir en el tiempo.

Escribe `BDsystem.upsert_app_metrics` y lee `BDsystem.select_app_metrics` (`Modulos_Mysql.py`): la serie entera
para la pestaña Código, o con `antes_de` y `limite=1` la base del delta. Cada columna tiene su `COMMENT` en la BD.

> `bd_metrics` se eliminó de este diseño (2026-07-12) — no era una tabla de este dominio. Desempeño BD (infraestructura) vive en [[design-report-center]], sin relación con Auto-Remediación (app).

---

## Agentes

| Agente | Frecuencia | Fuente | Destino |
|--------|-----------|--------|---------|
| `Agente_FallosLog` | Cada 6 h, `persist`. **Creado el 2026-12-27** | `fallos_log.registrar_fallos()` | tabla `fallos` |
| `Agente_MetricasCodigo` | Cada 30 días, de 0 a 6 h. **Creado el 2026-11-29** | `metricas_codigo.registrar_metricas()` | tabla `app_metrics` |

Son coordinadores puros y viven en `Class_AgentManager.py`, porque son infraestructura. La lógica va en los módulos
dueños del dominio: la de métricas en `metricas_codigo.py` y la del log en `fallos_log.py`.

`registrar_fallos()` devuelve `resultado` (`sin_fallos` si no hay nada nuevo, `ok` o `error_bd`), `archivos`,
`registros` (los ERROR y CRITICAL leídos), y `tipos` y `ocurrencias`, lo sumado en esa corrida. El agente lo deja en
`agentes.log` (logger `Agente.Infra`), a ERROR si es `error_bd`. A mano, desde `AppOO/`:
`python fallos_log.py --carpeta ../../deploy/logs`, con `--sin-guardar` para ver los tipos sin escribir. El
`--carpeta` hace falta porque la app toma la carpeta de logs de `APPOO_TMP` (`.vscode/launch.json`), que la terminal
no tiene: sin él busca `AppOO/logs`, que no existe.

No hay `Agente_MetricasBD` acá — desempeño de BD no es un fallo de AppOO, es infraestructura y vive aparte en [[design-schema-monitor]].

---

## Roadmap

| Fase | Tarea | Prioridad |
|------|-------|-----------|
| **1** | Definir BD: tablas `fallos`, `app_metrics` (`app_metrics` creada el 2026-11-29; `fallos` el 2026-12-27, BACKLOG 18 cerrado) | Hecha |
| **2** | Crear agentes: `Agente_FallosLog` + `Agente_MetricasCodigo` (`Agente_MetricasCodigo` creado el 2026-11-29; `Agente_FallosLog` el 2026-12-27, BACKLOG 19 cerrado) | Hecha |
| **3** | UI: pestaña Código del System (2026-11-29) y fallos en el tablero "Procesos programados" (2026-12-27, BACKLOG 22 cerrado) | Hecha |
| **4** | Auto-remediación IA: feed vulture → Claude API → fix automático | Futura |

---

## Notas técnicas

- `metricas_codigo.medir(commit)` devuelve la fila de `app_metrics` y `registrar_metricas()` la guarda. Bajo
  AppOO.exe (`sys.frozen`) no mide: el release vive en otro directorio, sin fuentes ni repo git, y `sys.executable`
  sería el propio exe, que lanzaría otra instancia de la app en vez de radon. El agente loguea `omitido`.
- La pestaña **Código** (`metricas_codigo_system`, `Class_SystemStatus.py`) lee `BDsystem.select_app_metrics()`,
  arma encabezado y fila desde la misma lista de columnas y muestra en la línea de estado el delta de la última
  medición contra la anterior.
- El formato de todos los handlers es `timestamp - LEVEL - module - thread - message`; `_CABECERA`
  (`fallos_log.py`) lo lee y lo que no lo cumple es continuación del registro anterior.
- `fallos_log.py` lee cada archivo entero y lo cierra antes de procesarlo: con el archivo abierto, el
  `RotatingFileHandler` de la app no puede rotarlo en Windows.
- `dir_logs()` (`Class_debugging.py`) es la única definición de la carpeta de logs: la usan el handler y
  `fallos_log.py`.
