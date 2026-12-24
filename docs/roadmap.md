# Plan de desarrollo y validación

Fecha de referencia: 24-12-2026. Estados: **diseño seleccionado** o **propuesta pendiente**. Este repositorio no certifica el estado del código local.

## Hito 1 — Base ejecutable

- Comprobación breve de los proyectos, backend, herramientas existentes, dependencias y permisos. Empezar la construcción sin una auditoría interminable.
- Conectar aplicación Mac/iPhone, sesiones y flujo de agentes.
- Implementar HOA-XCODE-MCP como módulo independiente. Demostrar una creación, compilación, ejecución y modificación de una app de prueba en Xcode.
- Confirmar modelo configurado y conectividad sin exponer claves.

## Hito 2 — El núcleo de ejecución

- Implementar PACTO, esquema de Intent Mesh, autorización CBA y árbitro TRAMA.
- Probar una tarea sencilla y no destructiva, con evidencia independiente del resultado.
- Simular conflicto de recursos; verificar paralelismo solo cuando sea seguro, una autorización usada fuera de alcance debe fallar y las operaciones duplicadas no deben repetirse.
- Validar parada humana, reanudación, registro y fallo explícito.

## Hito 3 — Skydive e interacción

- Probar los ocho cursores: uno de coordinación y siete de agentes.
- Una tarea real en una escena de Blender desechable, con verificación del resultado y posibilidad de intervenir.
- Probar PIN y ANCLA frente a cambios de posición, renombrados y referencias ambiguas.
- Incorporar PRISMA y HOA Call con pruebas de segundo plano, micrófono y pantalla bloqueada en el dispositivo.

## Hito 4 — Privacidad, memoria y atención

- Implementar Baúl y Baúl Inverso y sus controles de acceso.
- RETRATO: sugerir, confirmar, editar, borrar, añadir recuerdos y caducidad.
- RAÍZ: demostrar que una corrección invalida los derivados afectados, no los respaldados de forma independiente.
- FOCO: cola, prioridades configurables, pausas, duplicados y explicación de decisiones; verificar que una notificación urgente no se pierde.

## Ideas exploradas, pendientes de selección formal

- **HOA Continuity / Eye / AirPointer / Touch:** utilizar el iPhone como cámara, control físico o panel táctil complementario al Mac. Permisos explícitos y conexión cifrada.
- **HOA Scan:** fotogrametría con fotografías solapadas del iPhone y reconstrucción en el Mac mediante RealityKit Object Capture si está soportado; comprobar PhotogrammetrySession.isSupported y memoria antes de prometer resultados. Exportación a Blender según formato compatible.
- **Living Answers:** respuestas conectadas a fuentes y actualización controlada cuando cambia la información.
- **HOA Font MCP:** diseño y validación de glifos, métricas, espaciado y exportación TTF/OTF empleando motores como FontForge y fontTools.

## Criterios de entrega

Código fuente y documentación de arranque, pruebas repetibles, resultados y errores registrados, inventario de herramientas reales, estado de implementación por módulo y limitaciones claramente señaladas. Integrar una capacidad a la vez; no dar por hecho que las trece tecnologías están funcionando hasta superar sus pruebas.

### Fuentes técnicas para implementación

- [CallKit](https://developer.apple.com/documentation/callkit)
- [ActivityKit](https://developer.apple.com/documentation/activitykit)
- [RealityKit Object Capture](https://developer.apple.com/documentation/realitykit/creating-3d-objects-from-photographs)
- [FontForge Python scripting](https://fontforge.org/docs/scripting/python.html)
- [fontTools](https://fonttools.readthedocs.io/en/latest/)
