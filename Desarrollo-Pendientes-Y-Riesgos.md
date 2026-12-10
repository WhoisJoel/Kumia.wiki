# Pendientes y riesgos

Puntos abiertos detectados en la documentación original.

## Decisiones pendientes

| # | Tema | Detalle |
|---|---|---|
| 1 | **Better Auth** | Validar compatibilidad con Cloudflare Workers (adaptadores, sesiones, autenticación) antes de adoptarlo |
| 2 | **Despliegue con Workers Static Assets** | Validar durante la Fase 0 |
| 3 | **Dominio** | Se parte de `kumia-menu.workers.dev`; definir dominio propio y si usar slug en ruta o subdominios |
| 4 | **Fuente única de documentación** | Decidir si la carpeta `docs/` del repo se mantiene o se reemplaza por este wiki |

## Riesgos técnicos

| Riesgo | Mitigación |
|---|---|
| Límites de los planes gratuitos (Workers, D1, R2) | Revisar antes de desplegar y al incorporar clientes |
| Particularidades de D1 en transacciones y concurrencia | Diseñar escrituras considerando estas características |
| Sin garantía de disponibilidad en infraestructura gratuita | Posicionar como producto en validación; evaluar infraestructura de producción antes de dar garantías |
| Pérdida de datos de clientes | Estrategia de backups y exportación desde el día uno |
| Fuga de datos entre negocios | Autorización en backend, claves foráneas compuestas, pruebas de aislamiento |

## Aspectos a aclarar

- `POST /orders` existe en la API, pero en el MVP los pedidos van por WhatsApp. Confirmar si el MVP registra pedidos en BD o solo genera el mensaje.
- `POST /public/:slug/visits` y estadísticas: confirmar si entran en el MVP o en una fase posterior (ninguna fase las menciona).
- No hay fase explícita para el **panel de superadministrador** (Módulo 01); ubicarlo en una fase.
- Estrategia de **invitaciones** de usuarios (flujo, expiración del enlace).
