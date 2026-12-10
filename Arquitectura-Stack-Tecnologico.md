# Stack tecnológico

## Tecnologías

| Capa | Tecnología | Responsabilidad |
|---|---|---|
| Frontend | Angular | Interfaces y lógica del cliente |
| Lenguaje | TypeScript | Desarrollo tipado |
| UI | Tailwind CSS | Estilos y componentes visuales |
| Backend | Hono | API REST |
| Runtime | Cloudflare Workers | Ejecución del backend |
| Base de datos | Cloudflare D1 (SQLite) | Persistencia de información |
| ORM | Drizzle ORM | Consultas y migraciones |
| Almacenamiento | Cloudflare R2 | Fotografías y archivos |
| Autenticación | Better Auth *(por evaluar)* | Identidad y sesiones |
| Testing | Vitest | Pruebas unitarias |
| E2E | Playwright | Pruebas de extremo a extremo |
| Versionamiento | Git + GitHub | Control de versiones |

## Decisión de despliegue

Cloudflare recomienda actualmente **Workers** para proyectos nuevos que sirven sitios estáticos y aplicaciones full-stack. Se propone:

- Desplegar Angular como archivos estáticos mediante **Workers Static Assets**.
- Usar **Hono** para la API en el mismo Worker.

Ventajas: un único dominio, infraestructura centralizada, un solo despliegue. Frontend y backend podrán separarse más adelante si conviene.

## Diagrama de arquitectura

```text
                    INTERNET
                       |
                       v
                 KUMIA MENU PLATFORM
                       |
              CLOUDFLARE WORKERS
                       |
             +---------+---------+
             |                   |
             v                   v
       ANGULAR SPA           HONO API
                                 |
                        +--------+--------+
                        |        |        |
                        v        v        v
                       AUTH     D1       R2
                                (SQLite)
```

> **Nota:** D1 utiliza SQLite, **no** PostgreSQL.

## Responsabilidades por componente

**Angular**: aplicación administrativa, menú público, carrito, formularios, navegación, estado de la interfaz.

**Hono**: endpoints, validación de solicitudes, autorización, lógica de negocio, gestión de pedidos, acceso a base de datos.

**D1**: usuarios, negocios, productos, categorías, pedidos, clientes, configuraciones.

**R2**: fotografías de productos, logotipos, imágenes promocionales.

**Drizzle**: esquema, consultas tipadas, migraciones, relaciones entre entidades.

## Documentación oficial

| Tecnología | Enlace |
|---|---|
| Angular | https://angular.dev/overview |
| Hono | https://hono.dev/docs/ |
| Cloudflare Workers | https://developers.cloudflare.com/workers/ |
| Workers Static Assets | https://developers.cloudflare.com/workers/static-assets/ |
| Límites de Workers | https://developers.cloudflare.com/workers/platform/limits/ |
| Cloudflare D1 | https://developers.cloudflare.com/d1/ |
| Límites de D1 | https://developers.cloudflare.com/d1/platform/limits/ |
| Cloudflare R2 | https://developers.cloudflare.com/r2/ |
| Drizzle ORM | https://orm.drizzle.team/docs/overview |
| Better Auth | https://www.better-auth.com/docs/introduction |
| Tailwind CSS (Angular) | https://tailwindcss.com/docs/installation/framework-guides/angular |
| Vitest | https://vitest.dev/guide/ |
| Playwright | https://playwright.dev/docs/intro |
