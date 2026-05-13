# Decisiones Iniciales

## D-001: Repositorio orientado a plantillas

- Estado: aceptada
- Razon: priorizar reutilizacion antes que implementaciones aisladas.

## D-002: Sin dependencias ni integraciones reales en la base inicial

- Estado: aceptada
- Razon: reducir riesgo y mantener el repositorio neutral durante su arranque.

## D-003: Configuracion por entorno

- Estado: aceptada
- Razon: evitar acoplamiento a entornos locales y facilitar promocion segura.

## D-004: `dry-run` como requisito por defecto

- Estado: aceptada
- Razon: permitir validar flujos sin escribir datos ni tocar sistemas reales.

## D-005: Logs seguros antes que logs exhaustivos

- Estado: aceptada
- Razon: la observabilidad no debe comprometer secretos, PII ni datos del cliente.
