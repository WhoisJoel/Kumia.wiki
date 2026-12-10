# Módulo 05 — Gestión de productos

Uno de los módulos principales.

## Información del producto

| Campo | Descripción |
|---|---|
| Nombre | Nombre comercial |
| Descripción | Información del producto |
| Precio | Precio en Bs |
| Categoría | Categoría asociada |
| Fotografía | Imagen del producto |
| Disponibilidad | Disponible o agotado |
| Destacado | Producto recomendado |
| Orden | Posición en el menú |

## Funcionalidades

- Crear, editar y eliminar productos.
- Subir fotografías.
- Cambiar precios.
- Marcar productos agotados.
- Destacar productos.
- Filtrar por categorías.
- Buscar y ordenar productos.

## Consideraciones

**Precios como enteros** en unidades menores de la moneda, para evitar errores de precisión decimal:

```text
Bs 15,50 = 1550
Bs 25,00 = 2500
Bs 7,50  = 750
```

**Historial de pedidos:** los productos usados en pedidos históricos no se eliminan físicamente si compromete el historial. Se usa desactivación lógica y se conserva una copia de los datos relevantes (nombre, precio) en cada pedido (`order_items`).
