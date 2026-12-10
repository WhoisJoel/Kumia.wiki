# Módulo 02 — Autenticación y usuarios

Cada propietario accede a su propio panel.

## Funcionalidades

- Registro de usuarios mediante invitación.
- Inicio y cierre de sesión.
- Recuperación y cambio de contraseña.
- Gestión de sesiones.
- Protección de rutas.
- Control de roles.
- Asociación de usuarios a negocios.

## Roles

| Rol | Permisos |
|---|---|
| `SUPER_ADMIN` | Administración global |
| `OWNER` | Administración completa de su negocio |
| `MANAGER` | Gestión operativa |
| `STAFF` | Consulta y gestión de pedidos |

Un usuario podrá pertenecer a **más de un negocio** en el futuro, por lo que no se asume una relación estricta de un usuario por tenant (por eso existe `tenant_members`).

Ver [Seguridad](Seguridad) y [API de autenticación](Api-Rest#autenticación).
