---
tipo: ref
modulo: release
version: 1.0
fecha: 2026-11-29
status: activo
---

# Release de AppOO

> Cómo se arma un release de AppOO y qué lleva para la versión hijo. Movido el 2026-11-29 desde `AppOO/CLAUDE.md`
> § "Procedimiento de release", donde quedan las tres reglas que no se pueden saltear. Lo que instala el hijo con
> esos archivos está en [[ref-instalacion-hijo]].

## Pasos

1. **`version.py`:** actualizar `VERSION = "10.x.x"` y `RELEASE_DATE = "YYYY-MM-DD"` y comitear.
2. `git tag -a vX.X.X -m "vX.X.X — descripción"`
3. `git push && git push --tags`
4. `gh release create vX.X.X --draft --verify-tag --title "AppOO vX.X.X" --notes-file notas.md --repo gutierrezw/MyPython`.
   Va como borrador hasta que estén los assets: un release publicado sin `hijo_estructura.sql` no instala.
   `--notes-file` conserva las comillas y los bloques de código, que `--notes` pierde: las notas de v10.5.1
   quedaron con el JSON de `main.json` sin comillas.
5. `buildExe.bat` genera el binario en `deploy\AppOO.exe`. Sus rutas fijas no se tocan (`ref-buildexe` en la
   memoria).
6. `AppTest\export_hijo.bat` arma `deploy\AppOO_hijo\` (exe y perfiles, con `hijo.json` como `main.json`) y
   `deploy\setup_hijo\` (archivos de instalación y los dos dumps). Pide la clave de MySQL dos veces, una por dump.
7. `AppOO_hijo.zip` se arma a mano comprimiendo `deploy\AppOO_hijo\`: no lo genera ningún `.bat`.
8. `gh release upload vX.X.X <archivos> --repo gutierrezw/MyPython --clobber`
9. `gh release edit vX.X.X --draft=false --repo gutierrezw/MyPython` lo publica. Mientras es borrador, la URL
   es `untagged-…`; al publicarse pasa a `releases/tag/vX.X.X`, la que cita `README.txt`.

## Antes de correr `export_hijo.bat`

- **`AppTest\README.txt`:** la URL del release (sección 0) y una sección `NOVEDADES vX.X.X` al pie.
- **Tablas nuevas:** toda tabla creada desde el último release tiene que estar en la lista del `mysqldump` del paso
  `[3/4] Exportando estructura BD`. La lista se escribe a mano, así que una tabla nueva no entra sola. Para
  compararla:

  ```sql
  SELECT table_name, create_time
  FROM information_schema.tables
  WHERE table_schema = 'bdinv' AND table_type = 'BASE TABLE'
  ORDER BY create_time DESC;
  ```

  Medido el 2026-11-29: la BD tiene 42 tablas y el dump lista 33. Faltan las 9 creadas después de v10.5.1:
  `ia_mejoras`, `ia_trace`, `market_sentiment`, `market_sentiment_analysis`, `youtube_canales`,
  `youtube_candidatos` (2026-08-10), `symbol_decision_history` (2026-08-31), `ib_flex_trades` (2026-09-21) y
  `crypto_positioning` (2026-11-09).

  Agregadas el 2026-12-05 para v11.0.0: la BD tiene 43 tablas y el dump las 43. `create_time` no es la fecha de
  creación: un `ALTER` que reconstruye la tabla la mueve, así que la comparación se hace por nombre.

  `ia_mejoras` se borró el 2026-12-08 (vacía, sin uso) y salió de la lista de `export_hijo.bat`: `mysqldump`
  corta si le nombran una tabla que no existe. **Una tabla que se borra sale de la lista en el mismo cambio.**

## Seguridad — `fin_banks` no va en los datos

**`fin_banks` no entra en el paso `[4/4]` de `export_hijo.bat`.** La tabla guarda el login de los bancos, el repo es
público y un release reparte lo que esté en el dump: `mysqldump` no puede excluir columnas. Su estructura sale en el
paso `[3/4]`, así que el hijo la recibe vacía y carga sus bancos. Ninguna tabla con datos la referencia: las dos que
tienen clave foránea, `fin_accounts` y `fin_statement_imports`, también llegan vacías.

`build_setup_hijo.bat`, el otro camino de instalación, sigue la misma regla: `fin_banks` va en el DDL de
`02_tables.sql` y no en `03_data_referencia.sql`.

Hasta el 2026-11-29 el paso `[4/4]` y `03_data_referencia.sql` la incluían. Un `hijo_datos.sql` generado antes de esa
fecha no se sube: se regenera con `export_hijo.bat`.

## Qué se sube

Lo que llevó v10.5.1 (2026-08-01), el último release:

| Asset | De dónde sale |
|---|---|
| `AppOO_hijo.zip` | `deploy\AppOO_hijo\` comprimido a mano |
| `README.txt` | `AppTest\README.txt` |
| `hijo_estructura.sql` | `mysqldump --no-data` del paso `[3/4]` |
| `hijo_sesion_init.sql` | `AppTest\hijo_sesion_init.sql`: sesiones base sin credenciales |
| `config_import.json.template` | `AppTest\` |
| `run_binance_import.py` | `AppTest\` |
| `tv_panel.js` | `externos\userscripts\tv_panel.js` |

`hijo_datos.sql` (los datos de referencia) no está. El próximo release lo vuelve a llevar, generado después del
2026-11-29. `export_hijo.bat` copia también `Modulos_Mysql.py` y `Modulos_python.py` a `setup_hijo\`, y v10.5.1 no
los subió. Desde el paso 3c del refactor (2026-12-05) copia además `Mysql_Inversion.py` y `Mysql_Oportunidades.py`,
de donde `run_binance_import.py` importa `RepositorioOportunidadesBuySell`, y desde el paso 2 del segundo corte
copia `Mysql_BookTrading.py`, de la que hereda.

## Notas del release

Dos secciones, con los ajustes de la versión:

- `### Novedades`: los cambios de esta versión.
- `## Instalacion — Version Hijo`: los pasos completos, MySQL, BD, perfiles, credenciales, Binance y TradingView.

## Estado al 2026-12-05

**v11.0.0 publicado, sin assets.** `version.py` dice `11.0.0` del 2026-12-05 (`bfbc4cd`). El 10.6.0 del
2026-08-29 nunca tuvo tag ni release: v11.0.0 es el primero desde v10.5.1. Lleva la Fase 3 del refactor de la BD
y los pasos 1 y 2 del segundo corte; el paso 3, `order_trader`, queda para después.

**La versión hijo está en pausa desde el 2026-12-05,** por decisión del usuario: el destinatario no está
interesado. El release se publicó sin los pasos 5 a 8 y sin la sección de instalación en las notas.
`README.txt` y el dump `[3/4]` de `export_hijo.bat` quedaron actualizados para v11.0.0 antes de la decisión. Los
pasos de este documento que arman la versión hijo no se borraron. El mismo día se la anotó como abandonada; el
usuario pidió después dejar escrito cómo retomarla, y la lista está en [[ref-instalacion-hijo]] § "Pausada el
2026-12-05 — cómo retomar".

**Defecto que viene de antes, no se persigue durante la pausa:** `run_binance_import.py` no corre en una
instalación hijo. Importa `Modulos_Mysql`, `Mysql_Oportunidades` y `Class_ApiBinnace`, que arrastran
`Modulos_python` con todas las dependencias de la app, y `Modulos_Utilitarios.py` y `Class_ApiBinnace.py` no se
copian a `setup_hijo\`. El paso 5 del `README.txt` instala solo tres paquetes. Ya era así en v10.5.1.
