# Seguridad

Este apartado **no es negociable**. Diferentes negocios comparten infraestructura y base de datos: un error de autorización podría exponer información de varios clientes.

## Autenticación

- Contraseñas con algoritmos seguros de hash.
- Cookies `HttpOnly`, `Secure` en producción, `SameSite` apropiado.
- Protección contra fuerza bruta.
- Expiración y revocación de sesiones.
- Recuperación segura de contraseñas.
- **No** almacenar tokens de autenticación en `localStorage`.
- Evaluar Better Auth antes de desarrollar autenticación propia. No implementar algoritmos criptográficos manualmente.

## Autorización (RBAC)

Cada operación debe comprobar:

1. Que el usuario está autenticado.
2. Que tiene acceso al negocio.
3. Que posee el rol necesario.
4. Que el recurso solicitado pertenece al negocio correspondiente.

Ejemplo conceptual:

```typescript
async function authorizeTenant(
  userId: string,
  tenantId: string
) {
  // Consultar pertenencia del usuario.
  // Verificar estado de su membresía.
  // Comprobar permisos.
}
```

## Protección de la API

- Validación de entradas y sanitización cuando corresponda.
- Límites de solicitudes (rate limiting).
- Control de tamaño de archivos y validación MIME de imágenes.
- Protección contra SQL Injection.
- CORS restrictivo.
- Gestión segura de secretos.
- Manejo centralizado de errores.

## Protección multi-tenant

> **Regla más importante:** nunca confiar en el `tenant_id` enviado por el frontend para determinar permisos.

El backend determina a qué negocios pertenece el usuario y valida cada recurso solicitado.

## Seguridad de imágenes (R2)

Ningún usuario puede escribir directamente en archivos de otros negocios. Claves estructuradas:

```text
tenants/
    {tenant_id}/
        logos/
        products/
        banners/
```

Las subidas pasan por un proceso de autorización.
