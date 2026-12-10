# Decisiones arquitectónicas

**Estado general:** arquitectura propuesta para la versión 1.0, pendiente de validación durante la Fase 0.

| Decisión | Tecnología o estrategia | Estado |
|---|---|---|
| Arquitectura | Multi-tenant | Definida |
| Organización | Monorepo | Definida |
| Frontend | Angular | Definida |
| Backend | Hono | Definida |
| Lenguaje | TypeScript | Definida |
| Base de datos | Cloudflare D1 | Definida |
| Motor | SQLite | Definida |
| ORM | Drizzle | Definida |
| Almacenamiento | Cloudflare R2 | Definida |
| Runtime | Cloudflare Workers | Definida |
| UI | Tailwind CSS | Definida |
| Autenticación | Better Auth | **Sujeta a validación** |
| Testing | Vitest | Definida |
| E2E | Playwright | Definida |
| API | REST | Definida |
| Versionamiento API | `/api/v1` | Definida |
| Identificadores | UUID | Definida |
| Moneda inicial | BOB | Definida |
| Idioma | Español | Definida |
| Despliegue | Workers Static Assets | Pendiente de validar |

> **Sugerencia:** a medida que se tomen decisiones importantes, registrar cada una como página ADR (`arquitectura/adr-001-...`) con contexto, decisión y consecuencias.
