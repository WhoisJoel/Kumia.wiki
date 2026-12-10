# Flujo de trabajo en GitHub

> Propuesta sugerida (no estaba en el documento original). Ajustar según prefieras.

## Mapeo del plan a GitHub

| Concepto del plan | En GitHub |
|---|---|
| Fases 0–8 | **Milestones** (`Fase 0 - Entorno`, `Fase 1 - Base de datos`, …) |
| Tareas de cada fase | **Issues** dentro del milestone |
| Criterios AC-01…AC-14 | Issues con label `mvp` |
| Módulos 01–12 | Labels `mod:01` … `mod:12` |
| Seguimiento visual | **GitHub Projects** (tablero con columnas `Backlog`, `En curso`, `En revisión`, `Hecho`) |
| Decisiones arquitectónicas | Páginas ADR en este wiki |
| Riesgos y pendientes | Issues con label `riesgo` / `decision-pendiente` |

## Labels sugeridas

- Tipo: `tipo:feature`, `tipo:bug`, `tipo:tarea`, `tipo:docs`
- Área: `area:web`, `area:api`, `area:db`, `area:infra`, `area:seguridad`

## Ramas y commits

- Rama principal: `main` (protegida con *branch protection rules*).
- Ramas de trabajo: `feat/…`, `fix/…`, `docs/…`, enlazadas al issue (`Closes #12`).
- Pull Requests con pruebas pasando (GitHub Actions) antes de fusionar, acorde a "no avanzar sin pruebas".

## Pipeline CI (GitHub Actions)

Etapas mínimas sugeridas: `lint` → `test` (Vitest) → `e2e` (Playwright) → `deploy` (Wrangler).

## Wiki

- El wiki de GitHub es un repositorio Git aparte (`.wiki.git`): se puede clonar y editar en local.
- `Home.md` es la portada y `_Sidebar.md` la barra lateral.
- Las páginas viven en una **estructura plana**; las secciones se distinguen por el prefijo del nombre (`Producto-…`, `Arquitectura-…`).
