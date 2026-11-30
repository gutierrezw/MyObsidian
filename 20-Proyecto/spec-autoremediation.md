# Módulo Auto-Remediación — AppOO

## Objetivo

Sistema de monitoreo continuo que detecta fallos de **AppOO como aplicación** (excepciones,
agentes caídos, calidad de código) y mide calidad de código, los registra en BD con
trazabilidad histórica y los expone en la UI (tab System). Sienta las bases para
remediación automática asistida por IA en fases posteriores.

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

### 2. Fallos del log — diarios
**Fuente:** log rotativo `../logs/dashmain_log_*`

Clasificación de fallos (todos se llaman "fallos"):
| Nivel | Tipo | Ejemplo actual |
|-------|------|----------------|
| ERROR | Bug de atributo | `'BotManager' has no attribute '_check_market_regime'` |
| ERROR | Red/conexión | IBroks puerto 5501, Binance WS perdido |
| ERROR | Orden rechazada | Binance 400 STOP_LOSS_LIMIT precio invertido |
| CRITICAL | Thread/socket | TVServer WinError 10038 |
| CRITICAL | Agente caído | `ClassChatbot run_agentesIA(all)` |

El agente lee el log del día, agrupa fallos por módulo+mensaje, descarta los esperados
(IBroks sin gateway = ruido conocido) y registra los nuevos/recurrentes en BD.

---

### 3. UI — Tab System (nueva sección)
Panel "Fallos & Métricas" dentro del tab System existente:

| Sección | Contenido |
|---------|-----------|
| Fallos recientes | Treeview: fecha / módulo / tipo / mensaje / ocurrencias |
| Calidad código | Última snapshot: líneas, métodos, hallazgos vulture (con delta) |
| Tendencia | Mini-gráfico o tabla histórica de métricas clave (fallos + calidad código) |

La calidad de código y su tendencia ya están, desde el 2026-11-29, en una pestaña propia del System, **Código**:
una fila por commit medido y el delta de la última medición en la línea de estado. Falta la parte de fallos.

---

## Diseño de BD

### Tabla `fallos`
```sql
CREATE TABLE fallos (
    id            INT AUTO_INCREMENT PRIMARY KEY,
    fecha         DATE NOT NULL,
    modulo        VARCHAR(60) NOT NULL,
    nivel         ENUM('WARNING','ERROR','CRITICAL') NOT NULL,
    tipo          VARCHAR(80),          -- 'bug_atributo', 'red', 'orden', 'socket', 'agente'
    mensaje       TEXT,
    ocurrencias   INT DEFAULT 1,
    primera_vez   DATETIME,
    ultima_vez    DATETIME,
    resuelto      TINYINT(1) DEFAULT 0,
    INDEX idx_fecha (fecha),
    INDEX idx_modulo (modulo)
);
```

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
| `Agente_FallosLog` | Diario | log rotativo | tabla `fallos` |
| `Agente_MetricasCodigo` | Cada 30 días, de 0 a 6 h. **Creado el 2026-11-29** | `metricas_codigo.registrar_metricas()` | tabla `app_metrics` |

Son coordinadores puros. `Agente_MetricasCodigo` vive en `Class_AgentManager.py`, porque es infraestructura y
tarda unos 30 s; `Agente_FallosLog` está por crear. La lógica va en los módulos dueños del dominio: la de métricas
en `metricas_codigo.py`, la de parseo del log por definir.

No hay `Agente_MetricasBD` acá — desempeño de BD no es un fallo de AppOO, es infraestructura y vive aparte en [[design-schema-monitor]].

---

## Roadmap

| Fase | Tarea | Prioridad |
|------|-------|-----------|
| **1** | Definir BD: tablas `fallos`, `app_metrics` (`app_metrics` creada el 2026-11-29) | Alta |
| **2** | Crear agentes: `Agente_FallosLog` + `Agente_MetricasCodigo` (`Agente_MetricasCodigo` creado el 2026-11-29) | Alta |
| **3** | UI en tab System: panel "Fallos & Métricas" con Treeview + resumen | Media |
| **4** | Auto-remediación IA: feed vulture → Claude API → fix automático | Futura |

---

## Notas técnicas

- `metricas_codigo.medir(commit)` devuelve la fila de `app_metrics` y `registrar_metricas()` la guarda. Bajo
  AppOO.exe (`sys.frozen`) no mide: el release vive en otro directorio, sin fuentes ni repo git, y `sys.executable`
  sería el propio exe, que lanzaría otra instancia de la app en vez de radon. El agente loguea `omitido`.
- La pestaña **Código** (`metricas_codigo_system`, `Class_SystemStatus.py`) lee `BDsystem.select_app_metrics()`,
  arma encabezado y fila desde la misma lista de columnas y muestra en la línea de estado el delta de la última
  medición contra la anterior.
- El parseo del log debe ser robusto: el formato es `timestamp - LEVEL - module - thread - message`.
- Fallos "esperados" (IBroks sin gateway) → configurar whitelist para no registrar como fallo real.
- Toda la lógica de parseo/BD en clases separadas — los agentes solo coordinan.
