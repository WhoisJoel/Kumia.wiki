# Infraestructura y costos

Objetivo: desarrollar y validar el producto **sin realizar pagos**.

| Servicio | Uso |
|---|---|
| Cloudflare Workers | Ejecución del backend |
| Workers Static Assets | Archivos de Angular |
| Cloudflare D1 | Base de datos |
| Cloudflare R2 | Fotografías |
| GitHub | Repositorio, issues, wiki |
| GitHub Actions | Automatización opcional |

## Advertencias

- El plan gratuito de Workers tiene cuotas de solicitudes y CPU; D1 y R2 tienen límites propios.
- Los recursos gratuitos **no son ilimitados** ni garantizan disponibilidad permanente.
- Revisar condiciones antes de desplegar y al incorporar clientes:
  - [Límites de Workers](https://developers.cloudflare.com/workers/platform/limits/)
  - [Límites de D1](https://developers.cloudflare.com/d1/platform/limits/)

## Backups y exportación

Desde el primer día debe existir una **estrategia de exportación de datos y copias de seguridad independientes**. No se depende solo de las versiones del código para recuperar información de clientes.

## Disponibilidad

La infraestructura gratuita no ofrece garantía contractual de disponibilidad. Por eso Kumia Menu es inicialmente un **producto en validación**. Antes de ofrecer garantías de servicio a negocios hay que evaluar una infraestructura de producción con backups y disponibilidad apropiados.
