# Estructura del repositorio

Se utiliza un **monorepo**.

```text
kumia-menu/
├── apps/
│   ├── web/                      # Angular
│   │   ├── src/
│   │   │   ├── app/
│   │   │   │   ├── core/
│   │   │   │   ├── shared/
│   │   │   │   ├── features/
│   │   │   │   │   ├── auth/
│   │   │   │   │   ├── dashboard/
│   │   │   │   │   ├── products/
│   │   │   │   │   ├── categories/
│   │   │   │   │   ├── orders/
│   │   │   │   │   ├── tenants/
│   │   │   │   │   └── public-menu/
│   │   │   │   └── layouts/
│   │   │   └── assets/
│   │   └── angular.json
│   └── api/                      # Hono
│       ├── src/
│       │   ├── modules/
│       │   ├── middleware/
│       │   ├── services/
│       │   ├── repositories/
│       │   ├── validators/
│       │   ├── lib/
│       │   └── index.ts
│       ├── drizzle/
│       └── wrangler.jsonc
├── packages/
│   ├── shared-types/
│   ├── validators/
│   └── config/
├── docs/
│   ├── architecture.md
│   ├── database.md
│   ├── api.md
│   ├── security.md
│   └── deployment.md
├── .gitignore
├── package.json
└── README.md
```

## ¿Por qué monorepo?

Se comparten tipos TypeScript, interfaces de datos, esquemas de validación, configuración y contratos de API, evitando duplicar definiciones entre Angular y Hono.

> **Nota:** la carpeta `docs/` del repo puede enlazar a este wiki o mantenerse como documentación técnica cercana al código. Conviene decidir una fuente única de verdad para evitar duplicados.
