# API REST

La API centraliza la lógica de negocio. Prefijo versionado desde el inicio:

```text
/api/v1
```

## Autenticación

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/auth/register` | Registro mediante invitación |
| POST | `/auth/login` | Inicio de sesión |
| POST | `/auth/logout` | Cierre de sesión |
| GET | `/auth/me` | Usuario autenticado |
| POST | `/auth/forgot-password` | Recuperación |
| POST | `/auth/reset-password` | Restablecimiento |

Si se usa Better Auth, varios de estos endpoints los gestiona la biblioteca.

## Administración de negocios

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/tenants` | Listar negocios autorizados |
| GET | `/tenants/:id` | Consultar negocio |
| POST | `/tenants` | Crear negocio |
| PATCH | `/tenants/:id` | Modificar negocio |
| DELETE | `/tenants/:id` | Desactivar negocio |
| GET | `/tenants/:id/members` | Consultar miembros |
| POST | `/tenants/:id/members` | Invitar miembro |

## Productos

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/products` | Listar productos |
| GET | `/products/:id` | Consultar producto |
| POST | `/products` | Crear producto |
| PATCH | `/products/:id` | Modificar producto |
| DELETE | `/products/:id` | Desactivar producto |

## Categorías

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/categories` | Listar categorías |
| POST | `/categories` | Crear categoría |
| PATCH | `/categories/:id` | Modificar categoría |
| DELETE | `/categories/:id` | Desactivar categoría |

## Pedidos

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/orders` | Listar pedidos |
| GET | `/orders/:id` | Consultar pedido |
| POST | `/orders` | Registrar pedido |
| PATCH | `/orders/:id/status` | Cambiar estado |
| GET | `/orders/stats` | Estadísticas de pedidos |

## Menú público

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/public/:slug` | Información del negocio |
| GET | `/public/:slug/categories` | Categorías públicas |
| GET | `/public/:slug/products` | Productos públicos |
| GET | `/public/:slug/menu` | Menú completo |
| POST | `/public/:slug/visits` | Registrar visita |

Las rutas públicas **nunca** exponen información privada: correos de propietarios, contraseñas, datos internos o registros de administración.

> Para los endpoints no públicos (`/products`, `/categories`, `/orders`), el negocio se determina en el backend a partir de la sesión y la membresía del usuario, **nunca** por un `tenant_id` enviado por el frontend. Ver [Seguridad](Seguridad).
