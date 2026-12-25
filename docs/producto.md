# Diseño de producto y familias tecnológicas

**Estado: diseño seleccionado, no implementación certificada.** Actualizado el 25-12-2026. Las denominaciones y siglas públicas son provisionales y no constituyen una afirmación de exclusividad ni un estándar aprobado.

## Principio de integración invisible

Las 43 tecnologías y las 14 familias forman parte de la arquitectura interna. No son un menú de funciones, complementos, interruptores ni sistemas que el usuario deba seleccionar, activar o configurar. El orquestador decide automáticamente qué capacidades invocar durante cada proceso, según el contexto, las autorizaciones y los requisitos de la tarea. Las interfaces presentan el resultado y el estado inteligible del trabajo, no el inventario de componentes. Los controles de las experiencias (por ejemplo, editar un recuerdo, gestionar un espacio o autorizar una acción) siguen disponibles para la persona; la implementación y la selección de los módulos internos no se exponen como ajustes. Las excepciones de seguridad, permisos, cancelación y acceso anticipado permanecen bajo control explícito.

## 14 familias y 43 módulos

| Familia (denominación pública provisional) | Módulos internos | Objetivo |
|---|---|---|
| Intent Coordination Protocol (ICP) | Intent Mesh, PACTO, CBA, TRAMA, SWARM, PHANTOM, SPECTRA | Coordinar objetivos, agentes, permisos y recursos, verificando los resultados. |
| Semantic Interaction Layer (SIL) | PIN, ANCLA, VECTOR, SENSE, REFLEX, EXTENSION, MIRROR, PRESENCE | Referencias semánticas, interacción con aplicaciones y representación de agentes. |
| Cross-Device Context Service (CDCS) | PRISMA, Call, PULSO | Mantener identidad, actividad y contexto entre Mac, iPhone y otras interfaces. |
| Selective Disclosure Service (SDS) | Baúl, Baúl Inverso, VELO | Custodiar y compartir datos minimizando su divulgación. |
| Provenance Memory Layer (PML) | RETRATO, RAÍZ, ECO | Memoria trazable, corregible y controlada por la persona. |
| Adaptive Workflow Engine (AWE) | MOLDE, UMBRAL, MUTACIÓN, SYNAPSE, INSTINCT, HORIZON | Aprender, reutilizar, adaptar y verificar procedimientos. |
| Contextual Event Response System (CERS) | FOCO, FANTASMA, NERVE | Gestionar eventos, fallos e interrupciones. |
| Interactive Application Platform (IAP) | PORTAL | Crear, ejecutar y compartir miniapps, bots y herramientas web. |
| Interactive Learning Engine (ILE) | NOVA, LUMEN | Transformar documentos en aprendizaje y simulaciones interactivas. |
| Cross-Application Workspace Protocol (CAWP) | ÓRBITA | Colaboración de personas y aplicaciones en espacios compartidos. |
| User-Adaptive Dialogue System (UADS) | SINTONÍA | Adaptar el diálogo al conocimiento, contexto y preferencias confirmadas. |
| Semantic Web Navigator (SWN) | ESENCIA | Navegación semántica y búsqueda agéntica autónoma dentro del ámbito autorizado, con fuentes verificables. |
| Interactive Experience Package (IXP) | CÁPSULA | Compartir experiencias digitales completas, incluidas animaciones e interacción. |
| Accessible Interaction Layer (AIL) | BRIDGE, SIGNAL, ADAPT | Interacción accesible mediante voz, gestos y adaptación de interfaces. |

## Decisiones de experiencia y producto

Estas no son nuevas familias técnicas: combinan tecnologías existentes en experiencias completas para el usuario.

### Comunidad de creadores

Espacio integrado para crear y publicar bots, webs y miniapps desde una conversación o espacio de trabajo; descubrir creaciones de otras personas, probarlas y reutilizarlas. La publicación debe ser voluntaria y distinguir contenido privado, enlace compartido y catálogo público; cada creación necesita permisos y ámbito de ejecución explícitos. Los bots y las miniapps no obtienen automáticamente acceso a secretos, memoria ni ordenador de terceros. La comunidad se apoya en PORTAL, CÁPSULA y el motor de herramientas. 

### Interfaz contextual

El diseño de la aplicación cambia según la actividad, no solamente el tema visual: conversación minimalista para hablar, espacio de trabajo para desarrollar, lectura interactiva para aprender y panel coordinado de agentes durante tareas. El cambio debe preservar navegación, identidad, contexto y control humano. Evitar sorpresas, mantener una opción de interfaz fija y respetar las preferencias de accesibilidad. 

### Laboratorio de acceso anticipado

Área de experimentación disponible únicamente para cuentas autorizadas que reciban acceso anticipado. Permite probar innovaciones que aún no se han publicado de forma general, con etiquetas visibles de estado experimental, feedback y posibilidad de desactivar o revertir. Cada capacidad experimental se activa mediante autorización por cuenta verificada en servidor, no con una mera ocultación en la interfaz. La pertenencia al laboratorio no concede permisos extra para acceder a secretos ni ejecutar acciones sensibles. Las pruebas deben validarse antes de pasar a la versión estable.

## Orden de desarrollo acordado

1. MCP de Xcode funcional en iOS y macOS, integrado sin romper herramientas existentes.
2. App nativa base con chat, modelo configurado, historial y ajustes.
3. Herramientas autorizadas y un agente funcional; después coordinación de múltiples agentes.
4. Acuerdos, permisos, memoria y automatizaciones, una capacidad por vez.
5. Continuidad Mac–iPhone y características de producto adicionales.

No considerar una capacidad terminada hasta demostrarla con pruebas reales, ni confundir una propuesta o acceso experimental con una función publicada.
