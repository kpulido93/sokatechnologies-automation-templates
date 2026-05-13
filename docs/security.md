# Seguridad

## Principios no negociables

- No guardar secretos en el repositorio.
- No persistir datos reales de clientes en ejemplos, pruebas o logs.
- Aplicar minimo privilegio a cuentas tecnicas e integraciones.
- Aislar configuracion y credenciales por entorno.
- Preferir `dry-run` antes de habilitar escritura real.

## Controles minimos

- Variables de entorno o gestor de secretos para configuracion sensible.
- Redaccion de tokens, payloads y PII en logs.
- Timeouts y control de reintentos para limitar impacto operativo.
- Confirmacion explicita antes de modos destructivos o mutaciones irreversibles.
- Trazabilidad por `run_id`, timestamps y contexto operativo no sensible.

## Contenido prohibido

- Claves API reales.
- Certificados privados.
- Dumps de bases de datos.
- Exportaciones de clientes.
- URLs internas productivas no anonimizadas.

## Revision de seguridad para nuevas plantillas

1. Verificar que la configuracion sensible no aparece en el repositorio.
2. Confirmar que existe modo `dry-run`.
3. Revisar que los logs no exponen datos sensibles.
4. Revisar permisos necesarios y superficie de red.
5. Documentar riesgos y mitigaciones en el runbook.
