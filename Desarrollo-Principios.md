# Principios de desarrollo

1. **No sobreingeniería:** sin microservicios; una arquitectura modular es suficiente.
2. **Independencia:** evitar acoplar la lógica de negocio directamente a Cloudflare para facilitar futuras migraciones.
3. **Seguridad:** el aislamiento entre negocios tiene prioridad sobre la velocidad de desarrollo.
4. **Costos:** cada funcionalidad se evalúa considerando los límites gratuitos de infraestructura.

Además:

- Validar Better Auth en el entorno Cloudflare antes de adoptarlo (adaptadores, sesiones, mecanismos de autenticación). No darlo por compatible sin probarlo.
- Revisar los límites de [Workers](https://developers.cloudflare.com/workers/platform/limits/) y [D1](https://developers.cloudflare.com/d1/platform/limits/) antes de cada despliegue importante.
