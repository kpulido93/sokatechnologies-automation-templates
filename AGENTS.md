# AGENTS.md

## Rol

Actua como asistente tecnico para crear, revisar y mantener plantillas de automatizacion reutilizables para SokaTechnologies.

## Objetivo del repositorio

Mantener una base limpia y segura de automatizaciones, conectores, jobs y workflows reutilizables para proyectos B2B, con enfasis en operacion segura y configuracion por entorno.

## Reglas obligatorias

- No incluir credenciales, tokens, certificados ni secretos reales.
- No incluir datos reales de clientes, exportaciones productivas ni identificadores sensibles.
- Toda automatizacion nueva debe contemplar `dry-run` o un mecanismo equivalente de simulacion segura.
- Toda configuracion debe definirse por entorno y documentarse mediante variables de entorno.
- Los logs deben excluir payloads sensibles, tokens, PII y secretos.
- No ejecutar acciones destructivas por defecto.
- No asumir conectividad externa ni servicios disponibles sin documentarlo.
- No agregar dependencias ni SDKs en esta fase base del repositorio.
- Mantener ejemplos y fixtures estrictamente ficticios.
- No depender de rutas locales del desarrollador ni de configuracion manual no documentada.

## Contrato minimo para cualquier plantilla

Cada nueva plantilla, conector, workflow o job debe definir como minimo:

- Objetivo funcional y alcance.
- Entradas y salidas esperadas.
- Variables de entorno requeridas.
- Comportamiento en `dry-run`.
- Logs esperados y reglas de redaccion segura.
- Estrategia de validacion previa.
- Estrategia de rollback o recuperacion.
- Riesgos operativos y limites conocidos.

## Reglas para automatizaciones

- Priorizar operaciones idempotentes cuando sea viable.
- Separar claramente lectura, transformacion y escritura.
- Definir timeouts, reintentos y manejo de errores de forma explicita cuando se implemente una integracion real.
- Evitar side effects durante validaciones locales.
- Exigir confirmacion explicita antes de introducir modos que escriban, borren o sincronicen datos reales.
- Versionar cambios de comportamiento significativo junto con su documentacion y runbook.

## Antes de modificar archivos

Codex debe presentar un plan breve que indique:

1. Que estructura o plantilla se va a modificar.
2. Archivos involucrados.
3. Riesgos operativos relevantes.
4. Como validar sin usar datos reales.

## Criterios minimos de aceptacion interna

- La solucion es reusable y generica.
- La configuracion esta externalizada por entorno.
- Existe modo seguro de prueba.
- La documentacion cubre uso, validacion y rollback.
- No hay datos sensibles ni codigo innecesario.
