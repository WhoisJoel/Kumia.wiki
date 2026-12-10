# Modelo de datos

Base de datos relacional **SQLite** mediante **Cloudflare D1**, con **Drizzle ORM**.

## Diagrama de entidades

```text
                 USERS
                   |
             TENANT_MEMBERS
                   |
                 TENANTS
                   |
        +----------+----------+
        |          |          |
        v          v          v
    CATEGORIES  PRODUCTS   SETTINGS
                   |
                   v
             ORDER_ITEMS
                   |
                 ORDERS
                   |
                CUSTOMERS
```

## Tablas principales

| Tabla | Responsabilidad |
|---|---|
| `users` | Usuarios del sistema |
| `tenants` | Negocios registrados |
| `tenant_members` | Relación entre usuarios y negocios |
| `categories` | Categorías de productos |
| `products` | Productos |
| `tenant_settings` | Configuración visual y comercial |
| `customers` | Clientes de los negocios |
| `orders` | Pedidos |
| `order_items` | Productos incluidos en pedidos |
| `subscriptions` | Planes y suscripciones |
| `audit_logs` | Registro de actividades |

## Definición de campos

### users
`id`, `name`, `email`, `password_hash` (si aplica), `email_verified_at`, `created_at`, `updated_at`

### tenants
`id`, `name`, `slug`, `description`, `logo_key`, `cover_key`, `phone`, `whatsapp`, `address`, `currency`, `status`, `created_at`, `updated_at`

### tenant_members
`id`, `tenant_id`, `user_id`, `role`, `created_at`

### categories
`id`, `tenant_id`, `name`, `description`, `display_order`, `is_active`, `created_at`, `updated_at`

### products
`id`, `tenant_id`, `category_id`, `name`, `description`, `price`, `image_key`, `is_available`, `is_featured`, `display_order`, `created_at`, `updated_at`

### tenant_settings
`id`, `tenant_id`, `primary_color`, `secondary_color`, `background_color`, `currency`, `opening_hours`, `social_links`, `created_at`, `updated_at`

### customers
`id`, `tenant_id`, `name`, `phone`, `created_at`, `updated_at`

### orders
`id`, `tenant_id`, `customer_id`, `status`, `subtotal`, `total`, `notes`, `created_at`, `updated_at`

### order_items
`id`, `order_id`, `product_id`, `product_name`, `quantity`, `unit_price`, `subtotal`

### subscriptions
`id`, `tenant_id`, `plan`, `status`, `starts_at`, `expires_at`, `created_at`, `updated_at`

### audit_logs
`id`, `tenant_id`, `user_id`, `action`, `entity_type`, `entity_id`, `metadata`, `created_at`

## Consideraciones de diseño

- Identificadores **UUID**.
- Fechas en **UTC**.
- Precios como **enteros** (unidad menor de la moneda).
- Claves foráneas en las relaciones.
- Fechas de creación y actualización en registros importantes.
- Índices en entidades principales.
- Eliminación lógica cuando corresponda.
- Operaciones relacionadas dentro de transacciones.
- Restricciones compuestas para garantizar que un producto pertenezca a la categoría **y** al negocio correspondientes.

> **Importante:** D1 tiene particularidades respecto a transacciones y operaciones concurrentes. Las operaciones de escritura deben diseñarse considerándolas (ver [pendientes](Desarrollo-Pendientes-Y-Riesgos)).
