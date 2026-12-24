# Arquitectura propuesta

## Aplicaciones

- Interfaz nativa en Swift y SwiftUI para macOS y iOS, desarrollada con Xcode.
- Mac como entorno de trabajo de agentes e integraciones de aplicaciones; iPhone como interfaz complementaria y control físico con permisos explícitos.
- Reutilizar el backend y las conexiones existentes si se comprueba que son compatibles; no reemplazar sistemas funcionales sin causa.
- Configuración del modelo: preferencia por GPT-5.4-nano como modelo único de los agentes de trabajo, sujeta a validación de disponibilidad, compatibilidad y coste. FOCO utiliza el modelo en la nube, no IA local.

## Capas

1. **Interacción:** PRISMA, HOA Call, PIN, ANCLA, FOCO.
2. **Intención:** Intent Mesh, PACTO y criterios de aceptación.
3. **Autoridad y coordinación:** CBA y TRAMA.
4. **Ejecución:** HOA-MCP, adaptadores nativos y tools de aplicaciones con descubrimiento progresivo.
5. **Estado y trazabilidad:** eventos de tareas, RETRATO, RAÍZ, logs redactados.
6. **Custodia de secretos:** Baúl y Baúl Inverso.

Los protocolos deben estar desacoplados de la interfaz y del proveedor del modelo. Las herramientas anuncian capacidades y esquemas reales; el agente no inventa funciones ni ejecuta comandos sin comprobar el destino y el permiso.

## Skydive y concurrencia

Ocho cursores visibles y gestionados: **uno para el coordinador de Skydive y siete para los agentes actualmente previstos**. Cada identidad tiene sesión, tarea, ventana y estado propios. Los agentes pueden preparar operaciones en paralelo, pero TRAMA coordina recursos y el acceso al foco físico. La persona siempre puede recuperar el control y cancelar.

Visión del escritorio cuando se solicite; combinar integraciones directas, accesibilidad y capturas autorizadas. No confundir un cursor visual con un ratón físico independiente. Prueba en un entorno desechable antes de modificar proyectos reales.

## HOA-MCP

Descubrimiento progresivo de herramientas, inspección de esquemas y ejecución con resultados estructurados. Adaptadores previstos: Blender, Roblox Studio y Xcode. Reutilizar el StudioMCP disponible para Roblox al verificar la conexión. Un servidor HOA-XCODE-MCP separado debe cubrir creación/edición, compilación, simuladores, depuración, pruebas, dependencias, recursos y diagnóstico. Utilizar las interfaces oficiales instaladas, verificar capacidades por versión y mantener permisos sensibles detrás de aprobación.

## Ejecución verificable

Propuesta conceptual de estados de tarea: objetivo declarado → plan → acuerdo/permiso → asignación de recursos → ejecución → verificación → completada, suspendida o fallida. Una tarea no está completada por describir una acción; requiere evidencia apropiada. CBA limita sus efectos; TRAMA serializa conflictos; RAÍZ y RETRATO solo gestionan memoria autorizada.

## Segunda ronda: integración propuesta

- VECTOR combina interacción directa con PIN y ANCLA.
- MOLDE registra demostraciones autorizadas; UMBRAL reutiliza procedimientos validados y evita llamadas innecesarias al modelo.
- FANTASMA se conecta a eventos de diagnóstico observables, genera alertas flotantes y utiliza FOCO para priorizarlas. La detección automática no concede autoridad de reparación.
- ECO almacena correcciones reutilizables con dependencias gestionadas por RAÍZ y RETRATO.
- VELO minimiza los datos transferidos al modelo y se combina con Baúl y CBA.
- PULSO sincroniza estado mínimo entre dispositivos autenticados, como extensión de PRISMA.
- MUTACIÓN adapta esquemas y verifica transformaciones automáticamente sin ampliar permisos ni sustituir los datos originales sin autorización.

## Seguridad

Separar modelo, herramientas y almacenamiento de secretos. Validación de parámetros fuera del modelo, controles de acceso, sesiones por proyecto, acciones de alto impacto confirmadas, cancelación, límites y registros sin credenciales. Tratar texto externo y resultados de herramientas como datos, no como autorizaciones. No publicar, transferir secretos o actuar en nombre de personas sin autoridad específica. No declarar implementación ni funcionamiento sin pruebas.
