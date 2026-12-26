---
fecha: 2026-06-28
tipo: infraestructura
estado: activo
tags: [infraestructura, mysql, backup, task-scheduler]
---

# Backup Diario MySQL — "Wildaga Backup"

## Qué es

Respaldo diario automático de la base MySQL local (`bdinv`), más carpetas de ebooks e inversiones, hacia Google Drive.

## Ubicación del script

`C:\Users\InversionesWildaga\Documents\backup_script\backup_diario.bat`

## Qué respalda

- **Base de datos:** MySQL local, base `bdinv`, usuario `root`, dump completo (schema + data) → `dumps\bdinv_YYYYMMDD.sql`
- **Ebooks:** carpeta de libros electrónicos
- **Inversiones:** carpeta de inversiones

## Destino

Google Drive para escritorio: `G:\Mi unidad\Backup\`, sin subcarpeta de fecha.
- `dumps\bdinv_YYYYMMDD.sql`: el dump local se borra después de copiarlo.
- `ebook\` e `Inversiones\`: robocopy copia solo lo nuevo (`/XC /XN /XO`) y ebook excluye `.caltrash`, para que lo
  que Calibre reescribe no llene "Reciente" en Drive. Un `.xlsx` editado de Inversiones no se vuelve a subir.

## Retención

**Quedan los 5 dumps más nuevos y nada en la papelera.** La rotación no la hace el `.bat`: la hace
monitor-drive (Apps Script en `Documents\AppsScript`, v1.4 del 2026-12-26), que corre de 8 a 9,
después del backup. Borra con `Drive.Files.remove`, que no pasa por la papelera, y también borra los dumps que ya
estén en ella.

- Un `DEL` sobre `G:\` manda el archivo a la papelera de Drive, que lo guarda 30 días y lo cuenta en la cuota (15 GB,
  con dumps de medio GB diarios).
- **Reversión, 2026-12-26:** la v2.5 del `.bat` (2026-12-25) borraba con `rclone deletefile --drive-use-trash=false`,
  pero rclone nunca se instaló: con el sexto dump el paso 4 habría dado ERROR sin borrar. La v2.6 saca ese paso y la
  rotación pasa a monitor-drive. Antes de la v2.5 la rotación era con `DEL` y los dumps viejos iban a la papelera.
- Si la rotación falla, la planilla de monitor-drive marca `rotación` en la columna Alerta y llega el mail. Un dump
  que a las 8 todavía no terminó de subir se cuenta al día siguiente: puede haber 6 durante un día.

## Programación (Task Scheduler)

| Campo | Valor |
|---|---|
| Nombre tarea | `Wildaga Backup` |
| Frecuencia | Diaria |
| Hora | 07:00 |
| Usuario | InversionesWildaga |
| Logon type | Solo interactivo |

## Comandos útiles

```powershell
# Ver estado de la tarea
schtasks /query /tn "Wildaga Backup" /fo LIST /v

# Forzar ejecución manual
schtasks /run /tn "Wildaga Backup"

# Ver el log de la última corrida (cada corrida lo pisa)
type C:\Users\InversionesWildaga\Documents\backup_diario.log
```

## Control

La tool MCP `get_procesos` (server-api, `lib/procesos.js`) lee el log y los dumps de `G:\Mi unidad\Backup\dumps`, y
el tablero [Procesos programados](https://claude.ai/artifact/QmH4huyUKyuSre7aNr1hRY) lo muestra (BACKLOG 123). Avisa
con log o dump de más de 26 h, `ESTADO` distinto de OK, líneas de ERROR, ningún dump o más de 5.

## Pendiente

Activar sección MCP del script cuando se configuren MCPs en VS Code:
- Descomentar sección MCP en `backup_diario.bat`
- Ruta config: `%APPDATA%\Code\User\globalStorage\saoudrizwan.claude-dev\settings`
- Destino: `G:\Mi unidad\Backup\VSCode-MCP\YYYYMMDD\`

## Referencias

- [[Reporte-Semanal-MySQL]]
- [[ref-instalacion]]
