# AppOO — Centro de Control

> Trading platform | Dividendos + Oportunidades | Claude co-work

---

## Navegación rápida

| Área | Descripción |
|------|-------------|
| [[10-Memoria/MEMORY\|Memoria Claude]] | Índice de toda la memoria entre sesiones |
| **Docs de diseño** (abajo) | Todos los docs de arquitectura, spec y diseño |
| [[30-Gestion/BACKLOG\|BACKLOG]] | Tareas pendientes y prioridades |
| [[30-Gestion/Dashboard\|Dashboard Dataview]] | Vistas dinámicas: decisiones, memoria |
| [[30-Gestion/Skills\|Skills y Agentes]] | Slash commands disponibles y cuándo usarlos |

## Docs clave

### Arquitectura central
| Doc | Descripción |
|-----|-------------|
| [[20-Proyecto/ref-datahub\|DataHub]] | Estructura de procesos y monitoring |
| [[20-Proyecto/ref-cache\|CacheHut]] | Caché de datos de mercado |
| [[20-Proyecto/ref-bd-columnas\|Columnas de la BD]] | Por qué cada columna con semántica propia significa lo que significa: casos, mediciones y reversiones |
| [[20-Proyecto/ref-diaria-performa\|Diaria y performance]] | Cómo se arman `diaria_performance` y `performa_inversion`: `carry_forward`, validador, huecos y el gráfico |
| [[20-Proyecto/ref-modelos-ia\|Class IA Modelos]] | Clases del motor IA |
| [[20-Proyecto/PROJECT_INSTRUCTIONS\|Project Instructions]] | Instrucciones generales |
| [[20-Proyecto/plan-refactor\|Refactor]] | Reducir código sin cambiar comportamiento: línea base medida, unificar las 21 copias, código muerto, graphify con condiciones y seguimiento por paso |

### Modelos de decisión IA
| Doc | Descripción |
|-----|-------------|
| [[20-Proyecto/design-agente-ia\|Agente IA Autónomo]] | Diseño motor de decisiones |
| [[20-Proyecto/design-autonomo\|Modo Autónomo — Doctrina]] | Con qué mandato vende cada módulo: Oportunidades/Preservation/GainsCapture |
| [[20-Proyecto/ref-oportunidades\|Oportunidades BUY/SELL]] | Reglas, umbrales, score híbrido TOP10 |
| [[20-Proyecto/ref-dividendos\|Dividendos]] | Lógica de selección por dividendos |
| [[20-Proyecto/design-preservation\|Preservation Claude]] | Stop dinámico con IA |
| [[20-Proyecto/spec-autoremediation\|Auto-Remediación]] | Corrección automática |

### Screener y mercado
| Doc | Descripción |
|-----|-------------|
| [[20-Proyecto/ref-consenso\|Consenso Score]] | Votos, tags, gate Telegram, columnas Screener — referencia rápida |
| [[20-Proyecto/spec-consenso\|Consenso Score (técnico)]] | Pipeline detallado, fórmulas, decisiones de diseño (archivo histórico) |
| [[20-Proyecto/ref-yahoo-loader\|Yahoo Finance Loader]] | Descarga de datos de mercado |
| [[20-Proyecto/ref-precio-objetivo\|Precio objetivo]] | Columna Objetivo de Stock, ETF y Crypto: fuente única, cascada y criterio de fondo |
| [[20-Proyecto/design-sentimiento\|Sentimiento]] | Análisis de sentimiento — flujo técnico |
| [[20-Proyecto/design-gains-capture\|Gains Capture]] | Captura de ganancias |
| [[20-Proyecto/plan-market-crypto\|market ↔ cripto]] | Cargar cripto en `market` para que la Señal sea feature del modelo Buy — plan de 8 etapas, prerequisito: la abstención del Consenso |

### Trading y portfolio
| Doc | Descripción |
|-----|-------------|
| [[20-Proyecto/design-rebalanceo\|Rebalanceo]] | Estrategia + restricciones |
| [[20-Proyecto/spec-botcrypto\|BotCrypto]] | Arquitectura + especificación técnica |
| [[20-Proyecto/spec-ltv-agent\|LTV Agent]] | Control préstamo Binance |
| [[20-Proyecto/spec-apalancamiento-ib\|Apalancamiento IB]] | Módulo Interactive Brokers |

### Visión estratégica
| Doc | Descripción |
|-----|-------------|
| [[10-Memoria/ref-vision-app\|Visión AppOO]] | Automatización 24x7, portabilidad, escalabilidad a terceros — principios que guían cada decisión |
| [[10-Memoria/ref-metodo-claude\|Método Claude + Obsidian]] | Cómo funciona el sistema de co-work — para replicarlo en otros proyectos |

### Infraestructura y MCP
| Doc | Descripción |
|-----|-------------|
| [[20-Proyecto/design-api-server\|server-api Node]] | Bridge AppOO ↔ TradingView/co-work (3 fases) |
| [[20-Proyecto/ref-cowork-tools\|Co-work Tools]] | Tools MCP disponibles para Claude + gaps actuales |
| [[20-Proyecto/spec-convergia\|ConvergIA]] | Especificación multi-agente |
| [[20-Proyecto/spec-multi-agent\|Multi-Agent Debate]] | Arquitectura debate IA |
| [[20-Proyecto/ref-mcp-conectores\|Conectores MCP]] | Resumen conectores |
| [[10-Memoria/ref-arquitectura-claude-github\|Arquitectura Claude ↔ GitHub]] | Dos caminos de acceso (Code local vs Cowork público), bug conector GitHub, config MCP |
| [[20-Proyecto/design-report-center\|Report Center]] | Motor genérico reutilizable: tabla histórica + página `/reports/:tipo` + Cloudflare Access — base para cualquier reporte futuro |
| [[20-Proyecto/design-schema-monitor\|Schema Monitor (Fase 2)]] | Primer consumidor de Report Center — cron de salud de schema MySQL, evolución de hallazgos/correcciones |
| `AppOO/Scripts/README_time_watchdog.md` (repo de código, no del vault) | Sincronización de reloj para trading — deriva de 690 ppm que invalidaba firmas de Binance (`-1021`). Dos capas: endurecimiento de W32Time + tarea `AppOO-TimeWatchdog`, y `BinanceTime` en `Class_ApiBinnace.py`. **En observación**, backlog #84 |

### Finanzas y usuario
| Doc | Descripción |
|-----|-------------|
| [[20-Proyecto/spec-finanzas\|Finanzas Personales]] | Extractos PDF por carpeta vigilada + Binance C2C/Pay por API. §0: objetivos del usuario y etapas E1–E6 |
| [[20-Proyecto/ref-instalacion\|Instalación AppOO]] | Guía de instalación |
| [[20-Proyecto/ref-instalacion-hijo\|Instalación hijo]] | Versión hijo |
| [[20-Proyecto/ref-release\|Release]] | Cómo se arma un release y qué lleva para el hijo; `fin_banks` no viaja en los datos: guarda el login de los bancos |

---

## Estado del proyecto

- **Cuenta stock:** se lee de `sesion` (`vehiculo = 'Stock'`): el número no va en el vault, que es público
- **Cuenta crypto:** B0000001 / B0000002
- **DB:** MySQL 8.x — schema `bdinv`
- **Rama de trabajo:** `main` en MyPython y en el vault. `Appoo` es la historia anterior (último commit 2026-04-04) — `main` no deriva de ella
- **Docs `.md` y BACKLOG:** se comitean en el vault. `AppOO/Doc` es junction → `20-Proyecto/`

---

## Módulos activos

```
Class_DashBot     → Chatbot + Agentes IA + Decisiones Autónomas
Class_BrowserFCI  → Descarga automática BBVA + Santander
Class_Screener    → Screener NASDAQ + Consenso Score
Class_vehiculo    → Binance Prod/Testnet
AgentManager      → Infraestructura lenta (EDGAR 13F, NASDAQ)
```

---

## Configuración co-work Claude

| Archivo | Descripción |
|---------|-------------|
| [CLAUDE.md](file:///C:/Users/InversionesWildaga/Documents/MyPython/AppOO/CLAUDE.md) | Instrucciones del proyecto — convenciones, checklist inicio/cierre |
| [CLAUDE.md global](file:///C:/Users/InversionesWildaga/.claude/CLAUDE.md) | Convenciones Python globales |

## Links útiles

- [[20-Proyecto/ref-consenso|Consenso Score]]
- [[20-Proyecto/design-preservation|Preservation dinámico Claude]]
- [[20-Proyecto/spec-multi-agent|Multi-Agent Debate]]
- [[20-Proyecto/spec-finanzas|Módulo Finanzas Personales]]
- [[10-Memoria/ref-naming-docs|Convención nombres de documentos]]
