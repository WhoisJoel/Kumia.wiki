# Módulo 10 — Gestión de pedidos

Aunque inicialmente los pedidos se envían por WhatsApp, se prepara un módulo interno para futuras versiones.

## Funcionalidades futuras

- Registro y consulta de pedidos.
- Estados e historial.
- Filtros por fecha.
- Detalle de productos.
- Datos del cliente y observaciones.
- Total.

## Estados

```text
PENDING → CONFIRMED → PREPARING → READY → COMPLETED
                 \
                  → CANCELLED
```

Lista completa: `PENDING`, `CONFIRMED`, `PREPARING`, `READY`, `COMPLETED`, `CANCELLED`.

La confirmación de un pedido la realiza **el negocio**, no el enlace de WhatsApp.
