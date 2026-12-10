# Plan de desarrollo

Etapas pequeñas con entregables verificables. **No se avanza a la siguiente fase hasta que la anterior tenga sus pruebas.**

| Fase | Nombre | Entregable |
|---|---|---|
| 0 | Preparación del entorno | Repo funcional con frontend y backend ejecutándose localmente |
| 1 | Arquitectura y base de datos | BD funcional y esquema versionado |
| 2 | Autenticación y multi-tenancy | Diferentes negocios con usuarios independientes |
| 3 | Panel administrativo | Panel administrativo funcional |
| 4 | Gestión de archivos | Gestión de imágenes funcional |
| 5 | Menú público | Menú público independiente por negocio |
| 6 | Pedidos | Flujo de pedidos funcional |
| 7 | Códigos QR | QR personalizado por negocio |
| 8 | Pruebas y despliegue | Primera versión comercial de Kumia Menu |

## Fase 0 — Preparación del entorno
**Objetivo:** entorno de desarrollo listo.
- Instalar Node.js, configurar Angular CLI y TypeScript.
- Crear repositorio Git y monorepo.
- Configurar Hono, Wrangler, proyecto Cloudflare, D1, R2.
- Configurar Drizzle ORM, Tailwind CSS, Vitest.

## Fase 1 — Arquitectura y base de datos
**Objetivo:** cimientos del sistema.
- Definir entidades y relaciones.
- Crear migraciones, restricciones e índices.
- Implementar repositorios y datos de prueba.
- Definir contratos API.

## Fase 2 — Autenticación y multi-tenancy
**Objetivo:** acceso seguro de diferentes negocios.
- Implementar autenticación; crear usuarios, negocios y membresías.
- Implementar roles y middleware de autorización.
- Proteger endpoints.
- Pruebas de aislamiento entre tenants.

## Fase 3 — Panel administrativo
**Objetivo:** administrar un negocio.
- Layout administrativo, dashboard y navegación.
- Formularios y componentes compartidos.
- Gestión de categorías y de productos.

## Fase 4 — Gestión de archivos
**Objetivo:** cargar fotografías.
- Configurar R2, subida de imágenes.
- Validar formatos y tamaños.
- Eliminación y visualización de archivos.
- Asociar fotografías a productos.

## Fase 5 — Menú público
**Objetivo:** que los clientes consulten los productos.
- Rutas públicas e identificación por slug.
- Cargar configuración visual.
- Consultar categorías y productos; búsqueda y filtros.
- Experiencia mobile-first.

## Fase 6 — Pedidos
**Objetivo:** facilitar la compra.
- Carrito, cantidades, subtotales.
- Validar precios.
- Generar mensajes de WhatsApp y enlaces de contacto.
- Probar en distintos dispositivos.

## Fase 7 — Códigos QR
**Objetivo:** facilitar el acceso al menú.
- Generar QR, descargar PNG y SVG.
- Diseño imprimible.
- Probar lectura desde dispositivos móviles.

## Fase 8 — Pruebas y despliegue
**Objetivo:** preparar los primeros clientes.
- Pruebas unitarias, integración, E2E, autorización y aislamiento multi-tenant.
- Optimización de rendimiento.
- Configuración de producción y backups.
- Despliegue y documentación de instalación.
