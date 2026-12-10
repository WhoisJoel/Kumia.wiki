# Arquitectura multi-tenant

Una de las decisiones más importantes de Kumia Menu: **una única aplicación atiende a múltiples negocios** (no hay una aplicación por cliente).

## Identificación de negocios

Cada negocio (tenant) tiene: ID único, nombre comercial, slug, logotipo, descripción, teléfono, dirección, horarios, redes sociales, configuración visual y estado de suscripción.

```json
{
  "id": "tenant_001",
  "name": "Café Central",
  "slug": "cafe-central",
  "description": "Cafetería y pastelería",
  "phone": "59170000000",
  "currency": "BOB",
  "status": "active"
}
```

## Rutas públicas

Inicialmente basadas en slug:

```text
kumia-menu.workers.dev/cafe-central
kumia-menu.workers.dev/dulce-tentacion
kumia-menu.workers.dev/coffee-house
```

El slug identifica el negocio y carga su configuración.

## Separación de datos

Todas las entidades de un negocio llevan `tenant_id`.

```text
products
--------------------------------
id
tenant_id
category_id
name
description
price
image_key
is_available
created_at
updated_at
```

**Regla fundamental:** un usuario de Café Central nunca podrá consultar ni modificar los productos de Dulce Tentación.

- La autorización se realiza **en el backend**, no solo ocultando información en Angular.
- Se usarán restricciones y claves foráneas compuestas cuando corresponda para impedir referencias entre negocios.

Más detalle en [Seguridad](Seguridad).
