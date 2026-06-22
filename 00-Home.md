# AppOO — Centro de Control

> Trading platform | Dividendos + Oportunidades | Claude co-work

---

## Navegación rápida

| Área | Descripción |
|------|-------------|
| [[10-Memoria/MEMORY\|Memoria Claude]] | Índice de toda la memoria entre sesiones |
| [[20-Proyecto/INDEX\|Índice Proyecto]] | Todos los docs de diseño y arquitectura |
| [[30-Gestion/BACKLOG\|BACKLOG]] | Tareas pendientes y prioridades |
| [[30-Gestion/Sesiones\|Sesiones]] | Notas por sesión de trabajo |
| [[30-Gestion/Dashboard\|Dashboard Dataview]] | Vistas dinámicas: sesiones, decisiones, memoria |

## Docs clave

| Doc | Área |
|-----|------|
| [[20-Proyecto/agente_ia_autonomo_design\|Agente IA Autónomo]] | Motor de decisiones |
| [[20-Proyecto/rebalanceo_diseno_unificado_y_estado_actual_V3\|Rebalanceo V3]] | Estrategia + restricciones |
| [[20-Proyecto/screener_consenso_modelo\|Screener + Consenso]] | Modelo de scoring |
| [[20-Proyecto/preservation_claude_dynamic_design\|Preservation Claude]] | Stop dinámico con IA |
| [[20-Proyecto/BotCrypto_especificacion_tecnica\|BotCrypto]] | Trading automático crypto |
| [[20-Proyecto/ltv_agent\|LTV Agent]] | Control préstamo Binance |
| [[20-Proyecto/modulo_finanzas\|Finanzas Personales]] | Gmail + finanzas |
| [[20-Proyecto/multi_agent_debate_spec\|Multi-Agent Debate]] | Arquitectura debate IA |

---

## Estado del proyecto

- **Cuenta stock:** <cuenta_ib>
- **Cuenta crypto:** B0000001 / B0000002
- **DB:** MySQL 8.x — schema `bdinv`
- **Branch docs:** `docs` (fuente de verdad para .md)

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
| [[30-Gestion/Sesiones\|Sesiones]] | Historial de sesiones de co-work |

## Links útiles

- [[20-Proyecto/consenso_expansion_design|Consenso Score — diseño]]
- [[20-Proyecto/preservation_claude_dynamic_design|Preservation dinámico Claude]]
- [[20-Proyecto/multi_agent_debate_spec|Multi-Agent Debate]]
- [[20-Proyecto/modulo_finanzas|Módulo Finanzas Personales]]
