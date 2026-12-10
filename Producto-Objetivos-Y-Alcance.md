# Objetivos y alcance

## Objetivos principales

1. Desarrollar una plataforma multi-tenant.
2. Permitir que diferentes negocios utilicen el mismo sistema.
3. Proporcionar un panel administrativo independiente para cada negocio.
4. Ofrecer menús públicos personalizados.
5. Facilitar la recepción de pedidos mediante WhatsApp.
6. Mantener los costos de infraestructura iniciales en Bs 0.
7. Crear una arquitectura que permita incorporar nuevos módulos comerciales.

## Objetivos secundarios

- Permitir personalización visual por negocio.
- Generar códigos QR automáticamente.
- Ofrecer estadísticas básicas.
- Facilitar la incorporación de nuevos clientes.
- Permitir administrar múltiples negocios desde una cuenta de superadministrador.

## Alcance funcional

El sistema se divide en tres interfaces, para mantener responsabilidades claras:

| Interfaz | Usuarios | Módulos relacionados |
|---|---|---|
| Panel de superadministrador | Equipo Kumia Menu | [01](Modulos-01-Superadmin) |
| Panel administrativo de negocios | OWNER, MANAGER, STAFF | [02](Modulos-02-Autenticacion) a [06](Modulos-06-Personalizacion), [10–12](Modulos-10-Gestion-Pedidos) |
| Interfaz pública para clientes | Clientes finales (sin login) | [07](Modulos-07-Menu-Publico), [08](Modulos-08-Carrito), [09](Modulos-09-Pedidos-Whatsapp) |

Ver [índice de módulos](Modulos-Indice).
