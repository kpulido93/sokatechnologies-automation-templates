# Runbook Base

## Objetivo

Servir como referencia minima para ejecutar, validar y revertir automatizaciones de forma segura.

## Checklist previo a ejecucion

1. Confirmar entorno objetivo.
2. Verificar variables de entorno requeridas.
3. Validar que los secretos provienen de una fuente segura y externa al repositorio.
4. Revisar alcance del job o workflow.
5. Ejecutar primero en `dry-run` siempre que exista soporte.

## Ejecucion

- Usar configuracion especifica del entorno.
- Registrar `run_id`, timestamp y version de la plantilla.
- Mantener logging estructurado y sin campos sensibles.
- No habilitar mutaciones reales sin haber validado previamente el resultado esperado.

## Validacion

- Comparar entradas y salidas esperadas.
- Revisar logs en busca de errores, warnings y side effects no previstos.
- Confirmar que no se escribieron datos reales durante `dry-run`.
- Validar metricas basicas: volumen procesado, duracion, reintentos y fallos.

## Rollback

- Detener la ejecucion o desactivar el job si el riesgo continua.
- Restaurar la version anterior conocida si el cambio fue de codigo o configuracion.
- Revertir manualmente efectos secundarios solo si existe procedimiento documentado.
- Registrar causa, impacto y acciones siguientes.

## Escalado

- Escalar cuando haya riesgo de perdida de datos, duplicidad, impacto operativo o exposicion de informacion sensible.
- Incluir en el incidente: `run_id`, entorno, cambio desplegado, sintomas observados y mitigacion aplicada.
