# Módulo 09 — Pedidos por WhatsApp

Una de las funcionalidades comerciales más importantes. El cliente prepara un pedido y lo envía al WhatsApp del negocio.

## Ejemplo de mensaje

```text
Hola, Café Central.

Quisiera realizar el siguiente pedido:

1x Capuccino - Bs 18
2x Brownie - Bs 20

Total: Bs 38

¿Podrían confirmarme el pedido?

Gracias.
```

## Flujo

1. El cliente agrega productos.
2. Abre el carrito.
3. Revisa el pedido.
4. Introduce su nombre y observaciones.
5. Selecciona enviar por WhatsApp.
6. Se genera un mensaje mediante un enlace `wa.me`.
7. WhatsApp abre la conversación con el mensaje preparado.

> **Importante:** abrir WhatsApp no garantiza que el mensaje se haya enviado ni que el negocio haya aceptado el pedido. Por eso, en el MVP **el pedido no se presenta como confirmado automáticamente**.
