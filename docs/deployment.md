# Despliegue

## Alcance

Este repositorio no define aun pipelines ni infraestructura concreta. Este documento fija lineamientos para futuros despliegues de automatizaciones.

## Principios

- Promocion por entornos separados: desarrollo, staging y produccion.
- Configuracion externa por variables de entorno o gestor de secretos.
- `dry-run` habilitado para pruebas iniciales y smoke checks.
- Logs y metricas con redaccion de campos sensibles.
- Despliegues pequenos, reversibles y trazables.

## Requisitos previos para una plantilla desplegable

- README o documentacion local con objetivo, dependencias externas y variables requeridas.
- Runbook con ejecucion, validacion y rollback.
- Estrategia explicita de timeouts, reintentos y manejo de errores.
- Definicion clara de permisos minimos necesarios.

## Promocion sugerida

1. Validar localmente con datos ficticios y `dry-run`.
2. Probar en un entorno no productivo con credenciales segregadas.
3. Revisar logs, metricas y side effects esperados.
4. Activar produccion solo tras aprobacion operativa.

## Rollback

- Mantener una version anterior conocida y recuperable.
- Poder desactivar el job o workflow sin borrar evidencia.
- Documentar si el rollback es tecnico, funcional o manual.
- Evitar despliegues que no puedan detenerse rapidamente.
