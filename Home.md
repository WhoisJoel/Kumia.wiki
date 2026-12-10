# Kumia Menu

Plataforma SaaS multi-tenant de menús digitales y gestión de pedidos para pequeños negocios gastronómicos de Cochabamba, Bolivia.

| | |
|---|---|
| **Versión del documento** | 1.0 |
| **Tipo** | SaaS (Software as a Service) |
| **Modelo** | Multi-tenant |
| **Mercado inicial** | Cafeterías, restaurantes pequeños, pastelerías y emprendimientos gastronómicos |
| **Objetivo económico** | Infraestructura gratuita al inicio; ingresos por implementaciones y suscripciones |
| **Estado** | Arquitectura propuesta, pendiente de validación en la Fase 0 |

## Cómo navegar este wiki

| Sección | Contenido |
|---|---|
| [Producto](Producto-Vision) | Visión, objetivos, alcance, MVP, modelo comercial, futuro |
| [Arquitectura](Arquitectura-Stack-Tecnologico) | Stack, multi-tenant, infraestructura, repositorio, decisiones |
| [Módulos funcionales](Modulos-Indice) | Los 12 módulos del sistema |
| [Datos](Datos-Modelo-De-Datos) | Entidades, tablas y consideraciones de diseño |
| [API](Api-Rest) | Endpoints REST `/api/v1` |
| [Seguridad](Seguridad) | Autenticación, autorización, aislamiento entre negocios |
| [UI/UX](Diseno-UI-UX) | Dirección visual y estructura de interfaces |
| [Calidad](Calidad-Requisitos-No-Funcionales) | Requisitos no funcionales y testing |
| [Desarrollo](Desarrollo-Plan-De-Desarrollo) | Fases, primeros pasos, flujo en GitHub, pendientes |

## Principios rectores

1. **Sin sobreingeniería**: arquitectura modular, sin microservicios.
2. **Independencia**: la lógica de negocio no se acopla directamente a Cloudflare.
3. **Seguridad primero**: el aislamiento entre negocios pesa más que la velocidad.
4. **Costos**: cada funcionalidad se evalúa contra los límites gratuitos.

Detalle en [Principios de desarrollo](Desarrollo-Principios).
