# SokaTechnologies Automation Templates

Biblioteca base de plantillas reutilizables para automatizaciones, integraciones, jobs, scripts operativos y flujos B2B de SokaTechnologies.

## Proposito

Este repositorio existe para acelerar la construccion de automatizaciones entre proyectos sin copiar soluciones ad hoc ni exponer riesgos innecesarios.

El alcance inicial de esta base incluye:

- Plantillas para nuevos flujos y automatizaciones.
- Estructura comun para conectores e integraciones futuras.
- Documentacion operativa, de seguridad y despliegue.
- Ejemplos ficticios y espacio para pruebas.

No incluye en esta etapa:

- Integraciones reales.
- Dependencias instaladas.
- Credenciales.
- Datos de clientes.

## Principios operativos

- Toda automatizacion debe soportar `dry-run` o un modo seguro equivalente.
- La configuracion debe entrar por variables de entorno y cambiar por entorno.
- Los logs deben ser utiles para operar, pero nunca filtrar secretos ni datos sensibles.
- Las ejecuciones deben ser trazables con identificadores de corrida y contexto minimo.
- Los scripts deben ser idempotentes cuando sea razonable.
- Toda plantilla nueva debe documentar validacion, rollback, riesgos y dependencias externas.

## Estructura del repositorio

```text
.
|-- AGENTS.md
|-- README.md
|-- docs/
|   |-- architecture.md
|   |-- decisions.md
|   |-- deployment.md
|   |-- runbook.md
|   |-- security.md
|   `-- template-guidelines.md
|-- examples/
|-- scripts/
|-- src/
|   |-- connectors/
|   |-- jobs/
|   |-- shared/
|   |-- templates/
|   `-- workflows/
`-- tests/
```

## Uso esperado

1. Crear una nueva plantilla a partir de las guias en [`docs/template-guidelines.md`](docs/template-guidelines.md).
2. Definir configuracion por entorno en `.env` local basado en [`.env.example`](.env.example).
3. Validar primero en `dry-run` y con datos ficticios.
4. Documentar ejecucion, riesgos y rollback en el runbook correspondiente.

## Documentacion disponible

- [`docs/architecture.md`](docs/architecture.md): modelo base del repositorio y responsabilidades por capa.
- [`docs/deployment.md`](docs/deployment.md): lineamientos de despliegue y promocion por entorno.
- [`docs/security.md`](docs/security.md): controles minimos de seguridad para automatizaciones.
- [`docs/decisions.md`](docs/decisions.md): decisiones iniciales de arquitectura y operacion.
- [`docs/template-guidelines.md`](docs/template-guidelines.md): normas para crear nuevas plantillas.
- [`docs/runbook.md`](docs/runbook.md): ejecucion, validacion, rollback y respuesta operativa.

## Estado inicial

Esta entrega crea solo la estructura y la documentacion base. El siguiente paso, fuera de este alcance, seria incorporar plantillas concretas y ejemplos falsos por dominio o tipo de integracion.
