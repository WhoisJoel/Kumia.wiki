# Estrategia de testing

Las pruebas no se agregan al final: se desarrolla con pruebas desde el comienzo.

## Pruebas unitarias (Vitest)

- Validación de productos.
- Cálculos de precios.
- Validación de cantidades.
- Permisos.
- Funciones auxiliares.
- Servicios.

## Pruebas de integración

- Crear un negocio.
- Registrar productos.
- Consultar categorías.
- Actualizar precios.
- Consultar menú público.
- Subir fotografías.
- Comprobar restricciones de acceso.

## Pruebas E2E (Playwright)

| # | Escenario |
|---|---|
| 1 | Un propietario inicia sesión y crea una categoría |
| 2 | El propietario registra un producto con fotografía |
| 3 | Un cliente accede al menú sin autenticación |
| 4 | Un cliente agrega productos al carrito |
| 5 | El cliente genera un pedido por WhatsApp |
| 6 | Un usuario de otro negocio intenta consultar un producto privado |

> El escenario 6 **debe fallar siempre** (el acceso debe ser denegado).
