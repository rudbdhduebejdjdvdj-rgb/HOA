# Plan de desarrollo y validación

Fecha de referencia: 25-12-2026. Estados: **diseño seleccionado** o **propuesta pendiente**. Este repositorio no certifica el estado del código local.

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

## Hito 5 — Segunda ronda seleccionada

- Probar VECTOR sobre un objeto de prueba con previsualización y deshacer.
- MOLDE y UMBRAL: registrar una demostración autorizada y medir si puede repetirse sin llamadas innecesarias al modelo.
- FANTASMA: provocar un error benigno en una sesión de prueba autorizada y verificar que lo detecta, lo explica y presenta una ventana flotante sin ejecutar una reparación no aprobada.
- ECO: confirmar que las correcciones se reutilizan solo en el ámbito acordado y pueden revocarse.
- VELO: comprobar que datos sensibles de prueba no aparecen en solicitudes, respuestas ni registros no autorizados.
- PULSO: verificar sincronización de estado mínimo y reconexión entre dispositivos autorizados.
- MUTACIÓN: detectar incompatibilidad de dos formatos, transformarlos automáticamente y validar el resultado; detectar conversiones con pérdida, mantener el original y bloquear efectos no autorizados.

Todos los nombres son internos provisionales. ELÁSTICA, VACÍO, FRACCIÓN y ENJAMBRE continúan pendientes de selección.

## Ideas exploradas, pendientes de selección formal

- **HOA Continuity / Eye / AirPointer / Touch:** utilizar el iPhone como cámara, control físico o panel táctil complementario al Mac. Permisos explícitos y conexión cifrada.
- **HOA Scan:** fotogrametría con fotografías solapadas del iPhone y reconstrucción en el Mac mediante RealityKit Object Capture si está soportado; comprobar PhotogrammetrySession.isSupported y memoria antes de prometer resultados. Exportación a Blender según formato compatible.
- **Living Answers:** respuestas conectadas a fuentes y actualización controlada cuando cambia la información.
- **HOA Font MCP:** diseño y validación de glifos, métricas, espaciado y exportación TTF/OTF empleando motores como FontForge y fontTools.

## Nuevas decisiones de producto

Consultar [el catálogo de 14 familias y 48 módulos](producto.md). La comunidad de bots, webs y miniapps, la interfaz contextual y el laboratorio limitado a cuentas autorizadas son diseños seleccionados, pendientes de implementación y validación. Se desarrollarán después de la base estable; el acceso anticipado debe habilitarse por cuenta y revocarse desde el servidor.

## Ampliaciones experimentales seleccionadas

BIFURCA, RELEVO, CICATRIZ, CONTRAPRUEBA y CONTEXTO CERO se integrarán en las familias existentes después de disponer de una base de ejecución verificable. OEP y PES son propuestas de interoperabilidad externa; definir especificaciones, versiones, seguridad, pruebas y límites antes de implementar. Lenses, Stations, Panels y Proof Kits requieren diferenciarse y probar su valor frente a extensiones existentes.

## Criterios de entrega

Código fuente y documentación de arranque, pruebas repetibles, resultados y errores registrados, inventario de herramientas reales, estado de implementación por módulo y limitaciones claramente señaladas. Integrar una capacidad a la vez; no dar por hecho que las 48 tecnologías están funcionando hasta superar sus pruebas.

### Fuentes técnicas para implementación

- [CallKit](https://developer.apple.com/documentation/callkit)
- [ActivityKit](https://developer.apple.com/documentation/activitykit)
- [RealityKit Object Capture](https://developer.apple.com/documentation/realitykit/creating-3d-objects-from-photographs)
- [FontForge Python scripting](https://fontforge.org/docs/scripting/python.html)
- [fontTools](https://fonttools.readthedocs.io/en/latest/)
