C:\Users\54911\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Python 3.11
==================================================================================
instalacion de modulos

github:
    https://github.com/gutierrezw/MyPython

Softare y Datos:
	./MyPython
	./dumps


Software base:
	java: https://www.java.com/es/download/ie_manual.jsp
	node: https://nodejs.org/es (latest LTS for windows)
	mysql : https://dev.mysql.com/downloads/
	python install Nabager: https://www.python.org/downloads/windows/
	tsw: https://www.interactivebrokers.co.uk/es/trading/ib-api.php
	git: https://git-scm.com/downloads/win
	clientportal.gw:  https://www.interactivebrokers.com/es/trading/ib-api.php

MySQL — configuración del servidor (my.ini):
	Archivo: C:\ProgramData\MySQL\MySQL Server 8.0\my.ini, editado como Administrador, sección [mysqld].
	Los dos valores que corren en producción (slow-query-log=1 ya viene del instalador):
		innodb_buffer_pool_size=2G
		long_query_time=1
	Reiniciar el servicio MySQL80 (services.msc) y verificar:
		SHOW VARIABLES LIKE 'innodb_buffer_pool_size';   -- 2147483648
	El buffer pool lo informa schemaHealth.js (server-api) en el reporte semanal.
	Venía de SETUP_CLAUDE.md (AppOO), borrado el 2026-12-25: era una guía para Claude Desktop, ya vieja.

Node.js — uso en el proyecto:
	Node se usa exclusivamente para server-api: proxy HTTP autenticado sobre MySQL,
	bridge TradingView (Fase 2), y MCP server para el agente autónomo (Fase 3).
	No reemplaza Python — conviven: Python corre la app Tkinter, Node corre el servidor.
	Versión activa: v24.13.1 / npm 11.8.0 (verificado 2026-06-28)
	Proceso gestionado por PM2 (auto-start, auto-restart, logs integrados).
	Diseño completo: ver [[design-api-server]]

	Repo: Documents\MyNode\  (separado de MyPython — código Node puro)
	Credenciales: Documents\Claude-Cowork-Scripts\mysql_config.json  (fuera del repo, nunca commiteado)

==================================================================================
INSTALACION server-api (Fase 1) — pasos completos
==================================================================================

	Qué es:
		Servidor Node.js standalone que actúa como proxy HTTP autenticado sobre MySQL.
		Permite que co-working y el agente autónomo consulten la BD sin exponer el puerto 3306.
		Corre en puerto 8050, independiente de AppOO Tkinter.

	Paso 1 — Clonar / ubicar el código
		Carpeta: C:\Users\InversionesWildaga\Documents\MyNode\server-api\
		Branch:  server-api-fase1

	Paso 2 — Crear el archivo de configuración (NUNCA commitear)
		Ubicación: C:\Users\InversionesWildaga\Documents\Claude-Cowork-Scripts\mysql_config.json
		Copiar desde config.example.json y completar:
		{
		  "api_key": "<generar con comando abajo>",
		  "port": 8050,
		  "db": { "host": "localhost", "port": 3306, "user": "root", "password": "...", "database": "bdinv" }
		}

		Generar API key (PowerShell):
		$bytes = New-Object byte[] 32
		[System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
		[System.Convert]::ToBase64String($bytes)

	Paso 3 — Instalar dependencias
		cd C:\Users\InversionesWildaga\Documents\MyNode\server-api
		npm install

	Paso 4 — Instalar PM2 globalmente
		npm install -g pm2

	Paso 5 — Levantar el servidor con PM2
		pm2 start ecosystem.config.js
		pm2 list   <- verificar status "online"

	Paso 6 — Configurar auto-start con Windows (ejecutar como Administrador)
		npx pm2-windows-startup install
		pm2 save

	Verificación final:
		curl http://localhost:8050/health
		-> { "status": "ok", "version": "1.0.0", "uptime": ... }

	Comandos del día a día:
		pm2 list                  <- estado actual
		pm2 logs server-api       <- logs en tiempo real
		pm2 restart server-api    <- reiniciar
		pm2 stop server-api       <- detener

	PENDIENTE — mantenimiento de versiones Node (BACKLOG #62):
		Al igual que Python, definir proceso de actualización controlada de Node:
		- evaluar nvm-windows como gestor de versiones (permite tener v18/v20/v24 en paralelo)
		- o winget upgrade OpenJS.NodeJS para actualizaciones simples
		- documentar versión mínima requerida por server-api
		- validar PM2 + dependencias npm tras cada upgrade
		

Excepciones:
	clientportal.gw:  mover las carptas a resource ubicada en Mypython
	Ejecutar eventualmente TSW para que se instalen nuevos certificados o prametros globales de las API
	Copiar confg.yaml deszde backup a root -- configuracion personalziada para el puerto 5501	
	


Comandos upgrate python
===================================================================================
pip list
pip install <paquete>
pip uninstall <paquete>
cuando cambie de version
Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope CurrentUser
Get-ExecutionPolicy -List

== identifica las dependencias de APP
pip install pipreqs

== Ejecuta
pipreqs --force
pip install -r requirements.txt


Ejecucion de API
resources\bin\run.bat resources\root\conf.yaml
==================================================================================
Instalacion de API IBKRs  desde directorio

cd  C:\Users\54911\Documents\MyPython\TWS-API\source\pythonclient
pip install .
==================================================================================

==================================================================================
API Key y Secret Key: ver gestor de contrasenas (NO guardar aqui)
==================================================================================
Binance-conector

pip install binance-connector


==================================================================================
BACKUP DIARIO AUTOMATIZADO
==================================================================================

Ubicacion del script:
	C:\Users\InversionesWildaga\Documents\backup_script\backup_diario.bat

Destino:
	Google Drive: G:\Mi unidad\Backup\
		dumps\bdinv_YYYYMMDD.sql <- dump MySQL diario
		ebook\                   <- libros electronicos, solo lo nuevo
		Inversiones\             <- carpeta inversiones, solo lo nuevo

Retencion:
	5 dumps; los rota monitor-drive (Apps Script, 8 a 9) sin pasar por la papelera de Drive.
	Detalle y motivo: 50-Infraestructura/Backup-Diario-MySQL.md

Base de datos respaldada:
	MySQL local - base: bdinv
	Usuario: root
	Dump completo: schema + data
	Archivo generado: dumps\bdinv_YYYYMMDD.sql

Programacion automatica (Task Scheduler):
	Nombre tarea: Wildaga Backup
	Frecuencia: Diaria
	Hora: 07:00
	Usuario: InversionesWildaga

Comandos utiles:
	-- Ver estado de la tarea
	schtasks /query /tn "Wildaga Backup" /fo LIST /v

	-- Forzar ejecucion manual
	schtasks /run /tn "Wildaga Backup"

	-- Ver el log de la ultima corrida (cada corrida lo pisa)
	type C:\Users\InversionesWildaga\Documents\backup_diario.log

Pendiente activar (cuando se configuren MCPs en VS Code):
	Descomentar seccion MCP en backup_diario.bat
	Ruta config MCP: %APPDATA%\Code\User\globalStorage\saoudrizwan.claude-dev\settings
	Destino: G:\Mi unidad\Backup\VSCode-MCP\YYYYMMDD\


==================================================================================
REPORTE SEMANAL MYSQL AUTOMATIZADO
==================================================================================

Que es:
	Revision semanal de la salud del schema bdinv (full scans, indices sin uso, tablas
	grandes, buffer pool). La hace server-api con lib/schemaHealth.js y deja cada hallazgo
	en la tabla reportes_historial. Se ve en el Report Center:
	https://api-main.wildaga.com/reports/schema_health
	NO envia email. Detalle, umbrales y como saber si corrio:
	50-Infraestructura/Reporte-Semanal-MySQL.md y design-schema-monitor.md

Por qué es local (no Cowork cloud):
	El sandbox de Cowork es un contenedor Linux aislado en la nube, sin ruta de red
	hacia este PC. Confirmado con curl -> "Connection refused" a localhost:8050.
	Por eso la tarea programada de Cowork "mysql-weekly-report" fue desactivada
	(quedó en estado enabled:false) y reemplazada por Task Scheduler local,
	igual que "Wildaga Backup".

Programacion automatica (Task Scheduler):
	Nombre tarea: "Reporte Semanal MySQL"
	Frecuencia: Semanal, Lunes
	Hora: 08:00
	Comando: powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\Users\InversionesWildaga\Documents\MyNode\server-api\scripts\trigger-schema-health.ps1"
	Requiere server-api arriba (PM2): el .ps1 llama POST /internal/reports/schema_health/run

Comandos utiles:
	-- Correrlo a mano
	powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\Users\InversionesWildaga\Documents\MyNode\server-api\scripts\trigger-schema-health.ps1"

	-- Ver estado de la tarea
	schtasks /query /tn "Reporte Semanal MySQL" /fo LIST /v

Nota: hasta el 2026-07-12 la tarea corria MyNode\mysql-weekly-report\report.js, que
generaba un HTML suelto. Quedo retirado; la carpeta sigue en MyNode sin uso.

