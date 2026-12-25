# Diseño de producto y familias tecnológicas

**Estado: diseño seleccionado, no implementación certificada.** Actualizado el 25-12-2026. Las denominaciones y siglas públicas son provisionales y no constituyen una afirmación de exclusividad ni un estándar aprobado.

## Principio de integración invisible

Las 48 tecnologías y las 14 familias forman parte de la arquitectura interna. No son un menú de funciones, complementos, interruptores ni sistemas que el usuario deba seleccionar, activar o configurar. El orquestador decide automáticamente qué capacidades invocar durante cada proceso, según el contexto, las autorizaciones y los requisitos de la tarea. Las interfaces presentan el resultado y el estado inteligible del trabajo, no el inventario de componentes. Los controles de las experiencias (por ejemplo, editar un recuerdo, gestionar un espacio o autorizar una acción) siguen disponibles para la persona; la implementación y la selección de los módulos internos no se exponen como ajustes. Las excepciones de seguridad, permisos, cancelación y acceso anticipado permanecen bajo control explícito.

## 14 familias y 48 módulos

| Familia (denominación pública provisional) | Módulos internos | Objetivo |
|---|---|---|
| Intent Coordination Protocol (ICP) | Intent Mesh, PACTO, CBA, TRAMA, SWARM, PHANTOM, SPECTRA, RELEVO, CONTRAPRUEBA | Coordinar objetivos, agentes, permisos y recursos, verificando los resultados. |
| Semantic Interaction Layer (SIL) | PIN, ANCLA, VECTOR, SENSE, REFLEX, EXTENSION, MIRROR, PRESENCE | Referencias semánticas, interacción con aplicaciones y representación de agentes. |
| Cross-Device Context Service (CDCS) | PRISMA, Call, PULSO | Mantener identidad, actividad y contexto entre Mac, iPhone y otras interfaces. |
| Selective Disclosure Service (SDS) | Baúl, Baúl Inverso, VELO | Custodiar y compartir datos minimizando su divulgación. |
| Provenance Memory Layer (PML) | RETRATO, RAÍZ, ECO, CONTEXTO CERO | Memoria trazable, corregible y controlada por la persona. |
| Adaptive Workflow Engine (AWE) | MOLDE, UMBRAL, MUTACIÓN, SYNAPSE, INSTINCT, HORIZON, BIFURCA, CICATRIZ | Aprender, reutilizar, adaptar y verificar procedimientos. |
| Contextual Event Response System (CERS) | FOCO, FANTASMA, NERVE | Gestionar eventos, fallos e interrupciones. |
| Interactive Application Platform (IAP) | PORTAL | Crear, ejecutar y compartir miniapps, bots y herramientas web. |
| Interactive Learning Engine (ILE) | NOVA, LUMEN | Transformar documentos en aprendizaje y simulaciones interactivas. |
| Cross-Application Workspace Protocol (CAWP) | ÓRBITA | Colaboración de personas y aplicaciones en espacios compartidos. |
| User-Adaptive Dialogue System (UADS) | SINTONÍA | Adaptar el diálogo al conocimiento, contexto y preferencias confirmadas. |
| Semantic Web Navigator (SWN) | ESENCIA | Navegación semántica y búsqueda agéntica autónoma dentro del ámbito autorizado, con fuentes verificables. |
| Interactive Experience Package (IXP) | CÁPSULA | Compartir experiencias digitales completas, incluidas animaciones e interacción. |
| Accessible Interaction Layer (AIL) | BRIDGE, SIGNAL, ADAPT | Interacción accesible mediante voz, gestos y adaptación de interfaces. |

## Cinco ampliaciones internas seleccionadas

| Módulo | Diseño y validación prevista |
|---|---|
| BIFURCA (AWE) | Crear versiones aisladas del estado de trabajo para explorar soluciones en paralelo. Aislar cambios en copias o ramas verificadas, comparar resultados y fusionar solo cambios compatibles; conservar el original y elevar conflictos o efectos irreversibles. |
| RELEVO (ICP) | Transferir un objetivo activo a otro agente/modelo incluyendo estado, decisiones, pendientes, referencias a recursos y evidencia. Revalidar permisos y capacidades; preservar condiciones y evitar repetir efectos. |
| CICATRIZ (AWE) | Registrar efectos por operación y recuperar la tarea ante fallos parciales. Revertir cambios compensables, detectar operaciones ya realizadas, retomar desde un punto comprobado y escalar efectos irreversibles. |
| CONTRAPRUEBA (ICP) | Verificación independiente que intenta refutar el resultado mediante pruebas, invariantes, contraejemplos y evidencia reproducible; devolver fallos accionables al agente. No confiar solo en la opinión de otro modelo. |
| CONTEXTO CERO (PML) | Preparar el contexto mínimo verificable para la tarea, preservando restricciones, permisos y procedencia. Obtener información adicional a demanda, reducir tokens redundantes y evitar la pérdida silenciosa de instrucciones relevantes. |

## Ecosistema externo y estándares propuestos

A diferencia de las tecnologías internas, estas especificaciones y paquetes podrán ser desarrollados o publicados por proveedores y la comunidad. No se consideran estándares existentes o exclusivos hasta comprobar su originalidad y viabilidad.

### Seleccionados: Outcome Exchange Protocol (OEP) y Portable Execution State (PES)

- **OEP:** protocolo externo complementario a MCP e Intent Mesh. Un proveedor declara resultados que puede producir, requisitos, restricciones, coste y pruebas ofrecidas. Los agentes negocian las condiciones, solicitan autorizaciones aisladas y comprueban las evidencias del resultado. No supone autorización para efectuar acciones externas sin aprobación.
- **PES, propuesta de archivo `.pes`:** paquete portable que describe una tarea en curso (objetivo, estado, versiones y referencias de archivos, decisiones, pendientes, evidencias y dependencias). Permite transferirla entre agentes y modelos heterogéneos sin reconstruir el trabajo. Separar contenido, estado y artefactos; versionar el manifiesto, verificar integridad, limitar los datos exportados y volver a autorizar recursos al importar. La extensión y la denominación son provisionales y requieren comprobar colisiones y compatibilidad.

### Extensiones de comunidad en desarrollo conceptual

- **Lenses:** paquetes de percepción y evaluación de dominios, con tipos semánticos, criterios y verificadores. Diferenciación respecto a Skills aún por desarrollar; no basta con almacenar instrucciones.
- **Stations:** entornos de trabajo distribuibles que reúnen herramientas MCP, agentes, plantillas, pruebas y configuración, con aislamiento y permisos explícitos.
- **Panels:** extensiones visuales interactivas instalables que exponen controles a la persona y a agentes autorizados, con entorno aislado y permisos limitados.
- **Proof Kits:** paquetes reproducibles de criterios, pruebas y evidencias; CONTRAPRUEBA puede utilizarlos para verificar resultados. Deben declarar entradas, salidas, dependencias, límites y criterios de éxito.

Signals y Live Objects se mantienen como ideas exploradas no seleccionadas en esta ronda.

## Decisiones de experiencia y producto

Estas no son nuevas familias técnicas: combinan tecnologías existentes en experiencias completas para el usuario.

### Comunidad de creadores

Espacio integrado para crear y publicar bots, webs y miniapps, además de paquetes externos compatibles desde una conversación o espacio de trabajo; descubrir creaciones de otras personas, probarlas y reutilizarlas. La publicación debe ser voluntaria y distinguir contenido privado, enlace compartido y catálogo público; cada creación necesita permisos y ámbito de ejecución explícitos. Los bots y las miniapps no obtienen automáticamente acceso a secretos, memoria ni ordenador de terceros. La comunidad se apoya en PORTAL, CÁPSULA y el motor de herramientas. 

### Interfaz contextual

El diseño de la aplicación cambia según la actividad, no solamente el tema visual: conversación minimalista para hablar, espacio de trabajo para desarrollar, lectura interactiva para aprender y panel coordinado de agentes durante tareas. El cambio debe preservar navegación, identidad, contexto y control humano. Evitar sorpresas, mantener una opción de interfaz fija y respetar las preferencias de accesibilidad. 

### Laboratorio de acceso anticipado

Área de experimentación disponible únicamente para cuentas autorizadas que reciban acceso anticipado. Permite probar innovaciones que aún no se han publicado de forma general, con etiquetas visibles de estado experimental, feedback y posibilidad de desactivar o revertir. Cada capacidad experimental se activa mediante autorización por cuenta verificada en servidor, no con una mera ocultación en la interfaz. La pertenencia al laboratorio no concede permisos extra para acceder a secretos ni ejecutar acciones sensibles. Las pruebas deben validarse antes de pasar a la versión estable.

## Next Generation Interface — dirección de diseño

Ocho propuestas de interacción valoradas favorablemente. Son experiencias de producto apoyadas en la arquitectura ya definida, no ocho módulos internos adicionales ni capacidades implementadas. Las puntuaciones conceptuales no constituyen resultados de evaluación.

| Experiencia | Comportamiento | Sistemas de apoyo |
|---|---|---|
| MATTER | Las respuestas se materializan en objetos funcionales y transferibles: código, gráficos, documentos, modelos y miniapps. Permisos y procedencia acompañan cada referencia. | PIN, ANCLA, CÁPSULA, PORTAL, MUTACIÓN |
| PARALLEL | Abrir conversaciones específicas sobre partes de un resultado sin perder el contexto principal; reincorporar resultados con referencias y revisión. | BIFURCA, RELEVO, CONTEXTO CERO |
| EMBODY | Representar agentes como entidades interactivas dentro del espacio de trabajo; asignarles un objeto o tarea mediante interacción directa y autorización acotada. | PRESENCE, PIN, ICP, TRAMA |
| SHIFT | Generar o adaptar controles funcionales según el objetivo y las herramientas compatibles; conservar navegación y acceso a la interfaz fija. | PORTAL, VECTOR, ANCLA, Panels, Stations |
| LUCID | Mostrar una representación editable de objetivos, criterios y límites antes de una tarea compleja. | PACTO, Intent Mesh, CBA |
| SYNCHRON | Permitir que persona y agentes trabajen sobre un mismo resultado con control de concurrencia, conflictos y prioridad humana. | TRAMA, REFLEX, BIFURCA, ÓRBITA |
| ZERO | Seleccionar objetos y descubrir operaciones compatibles sin necesidad de redactar comandos; indicar consecuencias y pedir aprobación cuando proceda. | SIL, AIL, Intent Mesh |
| GENOME | Aprender herramientas reutilizables para necesidades repetidas y, tras prueba, revisión y autorización, incorporarlas a un catálogo controlado. Evitar la modificación autónoma no aprobada del núcleo de aplicación. | MOLDE, UMBRAL, CONTRAPRUEBA, Proof Kits |

**Pilares visibles propuestos:** respuestas manipulables (MATTER), agentes manipulables (EMBODY) e interfaces generativas (SHIFT). LUCID y GENOME aportan control y evolución verificable. Antes de afirmar originalidad o viabilidad completa, investigar antecedentes y realizar prototipos.

## Orden de desarrollo acordado

1. MCP de Xcode funcional en iOS y macOS, integrado sin romper herramientas existentes.
2. App nativa base con chat, modelo configurado, historial y ajustes.
3. Herramientas autorizadas y un agente funcional; después coordinación de múltiples agentes.
4. Acuerdos, permisos, memoria y automatizaciones, una capacidad por vez.
5. Continuidad Mac–iPhone y características de producto adicionales.

No considerar una capacidad terminada hasta demostrarla con pruebas reales, ni confundir una propuesta o acceso experimental con una función publicada.
