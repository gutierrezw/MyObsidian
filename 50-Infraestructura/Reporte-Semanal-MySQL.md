---
fecha: 2026-06-28
actualizado: 2026-12-25
tipo: infraestructura
estado: activo
tags: [infraestructura, mysql, monitoreo, task-scheduler]
---

# Reporte Semanal MySQL — salud del schema

## Qué es

Revisión semanal de la salud del schema `bdinv`: queries con full scan, índices sin uso, tablas más grandes y uso del
buffer pool. Cada hallazgo queda como una fila en `reportes_historial` (tipo `schema_health`) y se ve en el Report
Center. **No envía email ni alerta:** hay que ir a mirarlo. El tablero de procesos (BACKLOG 123) es lo que cierra ese
hueco.

La lógica está en una sola implementación, `MyNode/server-api/lib/schemaHealth.js`, que usan también las tools MCP
`get_schema_health` y `get_slow_queries`. Diseño: [[design-schema-monitor]] y [[design-report-center]].

## Por qué corre local (no Cowork cloud)

El sandbox de Cowork es un contenedor Linux aislado en la nube, sin ruta de red hacia este PC — confirmado con `curl`
devolviendo "Connection refused" contra `localhost:8050`. Por eso la tarea programada original de Cowork
(`mysql-weekly-report`) fue desactivada (`enabled: false`) y reemplazada por Task Scheduler local, igual patrón que
[[Backup-Diario-MySQL|Wildaga Backup]].

## Cadena

1. Task Scheduler corre `MyNode/server-api/scripts/trigger-schema-health.ps1`.
2. El `.ps1` lee la `api_key` de `Claude-Cowork-Scripts\mysql_config.json` y llama
   `POST http://localhost:8050/internal/reports/schema_health/run`. **Necesita server-api arriba (PM2).**
3. `runSchemaHealth()` (`routes/reports.js`) llama `getSchemaHealth(pool)` y registra cada hallazgo con
   `ReportManager.registrar()`: si ya hay una fila activa con la misma referencia le actualiza `fecha_ejecucion`; si
   no, inserta una nueva en estado `detectado`.

## Qué registra

| Tipo | Cuándo entra |
|---|---|
| `full_scan` | `sum_rows_examined / count_star ≥ 10.000.000`, las 10 peores |
| `indice_sin_uso` | Solo con MySQL arriba hace 30 días o más (`UMBRAL_UPTIME_DIAS`). `INDICES_USO_VERIFICADO` excluye los que se usan aunque las estadísticas digan que no |
| `tabla_grande` | Siempre las 5 más grandes. Es información, no alerta, y por eso sirve de latido: si corrió, la fila tiene la fecha de esa corrida |
| `buffer_pool` | Solo si el uso supera el 60% del configurado (`UMBRAL_BUFFER_POOL`) |

Estados: `detectado` → `propuesto` → `resuelto` o `descartado`, desde la página del Report Center. Una fila cuya
`fecha_ejecucion` es anterior a la última corrida se muestra como `no_reproducido`.

## Dónde se ve

- Report Center: `https://api-main.wildaga.com/reports/schema_health` (detrás de Cloudflare Access).
- Serie de un hallazgo: `GET /reports/schema_health/historico?referencia=<referencia>`.

## Cómo saber si corrió

- `schtasks /query /tn "Reporte Semanal MySQL" /fo LIST /v` → "Última ejecución" y "Último resultado" 0.
- En la BD, la fecha de la última corrida:

```sql
SELECT MAX(fecha_ejecucion) FROM reportes_historial WHERE tipo_reporte = 'schema_health';
```

Más de 8 días sin corrida es un lunes perdido: server-api caído o la PC apagada a las 08:00.

## Programación (Task Scheduler)

| Campo | Valor |
|---|---|
| Nombre tarea | `Reporte Semanal MySQL` |
| Frecuencia | Semanal, lunes |
| Hora | 08:00 |
| Comando | `powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\Users\InversionesWildaga\Documents\MyNode\server-api\scripts\trigger-schema-health.ps1"` |

## Comandos útiles

```powershell
# Correrlo a mano (server-api tiene que estar arriba)
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\Users\InversionesWildaga\Documents\MyNode\server-api\scripts\trigger-schema-health.ps1"

# Estado de la tarea
schtasks /query /tn "Reporte Semanal MySQL" /fo LIST /v
```

## Historial

- 2026-06-28: reemplazo de la tarea Cowork (rota por aislamiento de red) por `mysql-weekly-report/report.js` +
  Task Scheduler. Verificado: `REPORTE_OK — full_scans:10 sin_uso:21 buffer:0.48GB/2.00GB`.
- 2026-07-12: la tarea pasa a `trigger-schema-health.ps1` → server-api → `schemaHealth.js` → `reportes_historial`.
  `report.js` queda retirado: generaba un HTML suelto con las mismas consultas. La carpeta
  `MyNode/mysql-weekly-report/` sigue en el repo, sin uso.
- 2026-12-25: este doc se reescribe; hasta hoy describía `report.js`. Verificado: última corrida 2026-12-21 08:00,
  resultado 0. Abiertos: 6 `tabla_grande` (ruido esperado) y 1 `full_scan` del 2026-08-10.

## Referencias

- [[Backup-Diario-MySQL]]
- [[ref-instalacion]]
- [[design-schema-monitor]]
- [[design-report-center]]
