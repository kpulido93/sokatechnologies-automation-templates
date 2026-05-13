# Guia de Plantillas

## Objetivo

Estandarizar como se crean nuevas plantillas de automatizacion para que sean seguras, reutilizables y faciles de operar.

## Donde ubicar cada componente

- Plantilla base: `src/templates/`
- Conector reutilizable: `src/connectors/`
- Workflow compuesto: `src/workflows/`
- Job programado o batch: `src/jobs/`
- Utilidades transversales: `src/shared/`
- Ejemplos ficticios: `examples/`
- Pruebas o validaciones futuras: `tests/`

## Convenciones minimas

- Usar nombres descriptivos y estables.
- Separar configuracion, logica y acceso externo.
- Evitar hardcodear endpoints, credenciales o ids de cliente.
- Definir parametros de entrada y salida de forma explicita.
- Documentar limitaciones, supuestos y side effects.

## Requisitos obligatorios para una nueva plantilla

1. Objetivo funcional claro.
2. Variables de entorno requeridas.
3. Soporte de `dry-run`.
4. Estrategia de logging seguro.
5. Validacion previa a escritura o cambios externos.
6. Guia de ejecucion y rollback.
7. Ejemplo con datos ficticios cuando aplique.

## Checklist de diseno

- La plantilla se puede reutilizar en mas de un cliente o contexto.
- El comportamiento por defecto es seguro.
- Los errores relevantes se reportan sin exponer datos sensibles.
- Se identifican dependencias externas y permisos necesarios.
- Se explican escenarios de fallo y recuperacion.

## Lo que no se debe hacer

- Incluir secretos o muestras reales.
- Llamar servicios reales por defecto.
- Diseñar scripts que solo funcionen en una maquina.
- Omitir `dry-run` cuando exista posibilidad de mutacion.
- Mezclar en un mismo modulo logging, configuracion y acceso a terceros sin separacion.
