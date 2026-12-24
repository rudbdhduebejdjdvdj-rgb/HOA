# Especificación funcional

Las siguientes tecnologías están seleccionadas como diseño de producto. Su implementación y resultados deberán verificarse.

## PACTO, Intent Mesh y CBA

- **PACTO:** acuerdo de ejecución estructurado que registra el objetivo, los entregables, límites, autorizaciones, criterios de aceptación y evidencia esperada. El usuario debe poder comprenderlo, editarlo, aprobarlo o detenerlo.
- **Intent Mesh:** protocolo declarativo de objetivos. Una aplicación o agente expresa el resultado deseado, no una secuencia fija de comandos. El sistema descubre capacidades, propone rutas, negocia dependencias y verifica la consecución. Cuando existen consecuencias o alternativas ambiguas, eleva la decisión al usuario.
- **Consequence-Bound Authority (CBA):** permiso acotado al efecto autorizado, el recurso, el destinatario, la duración y el número de usos. Autoridad de un solo uso, revocación y prueba independiente del resultado. Debe impedir duplicados con consumo atómico o idempotencia. La autorización se aplica a herramientas mediadas por HOA, no sustituye los permisos del sistema operativo.

Ejemplo: entregar un informe a un destinatario concreto. Intent Mesh selecciona una ruta autorizada; PACTO define condiciones y evidencia; CBA limita el efecto a ese informe y ese destinatario, sin acceso general a contactos o correo.

## TRAMA

Los agentes declaran recursos y efectos antes de actuar. TRAMA asigna el acceso, evita conflictos, permite simultaneidad en recursos independientes y gestiona prioridades y cancelación. Debe distinguir bloqueos exclusivos y lecturas compartidas, detectar cambios de contexto y garantizar prioridad humana sobre el control físico del ordenador. Las decisiones rutinarias pueden automatizarse; las acciones sensibles requieren la autorización correspondiente.

## PIN y ANCLA

- **PIN:** vincula un elemento digital real a una conversación. Guarda una referencia resoluble a un archivo, objeto de una escena, documento o control de interfaz. No se limita a una captura estática. Incluye identidad y estado observable, sin guardar contenido privado innecesario.
- **ANCLA:** identifica elementos por su significado, función, rol y atributos disponibles; las coordenadas son un recurso de último nivel. Si cambia una interfaz, intenta resolver nuevamente la referencia. Si hay varias coincidencias o no existe suficiente confianza, solicita confirmación en lugar de actuar a ciegas.

PIN almacena la referencia viva; ANCLA ayuda a encontrarla de forma resiliente mediante integraciones, APIs semánticas o accesibilidad.

## PRISMA y HOA Call

- **PRISMA:** una identidad digital compartida entre texto, voz, llamadas y superficies compatibles en Mac e iPhone. Continuidad del contexto, sesiones y tareas, sin mezclar proyectos por accidente.
- **HOA Call:** experiencia conversacional de voz en tiempo real. Integración nativa para llamadas VoIP cuando sea compatible, interfaz SwiftUI, estado de llamada visible, silencio, audio, altavoz, auriculares y finalización.
- Dynamic Island y pantalla bloqueada mediante ActivityKit y CallKit cuando corresponda. La interfaz del sistema permanece bajo control de iOS; las llamadas entrantes reales requieren infraestructura VoIP y permisos. Cámara y micrófono solo se activan con autorización y visualización del estado.

## FOCO

Gestiona las interrupciones de HOA, no impone un control global sobre todas las notificaciones de iOS. Detecta actividad de tarea y pausas, mantiene cola con prioridad y plazo, agrupa avisos y ofrece un resumen. Presupuesto de interrupciones por hora y sincronización Mac–iPhone para evitar duplicados. Panel discreto estilo Liquid Glass, con ver ahora o aplazar. Clasificación mediante el modelo en la nube, datos mínimos y controles deterministas en la aplicación. No necesita modelo local ni capturas continuas. Las alertas importantes deben tener reglas explícitas de prioridad y nunca descartarse silenciosamente. El usuario puede revisar por qué se retuvo un aviso.

## RETRATO y RAÍZ

RETRATO ofrece revisión mensual y edición de memoria: sugerencias no confirmadas, memoria principal aprobada expresamente por el usuario y recuerdos temporales con caducidad. Permite editar, borrar, ampliar y añadir manualmente; muestra evidencia y procedencia cuando esté disponible.

RAÍZ registra dependencias entre recuerdos, observaciones y conclusiones. Corregir o eliminar un recuerdo desencadena invalidación de los derivados afectados y revisión de sus dependencias, sin recalcular innecesariamente toda la memoria. Una conclusión con evidencia independiente puede conservarse tras revisión. Debe considerar copias, cachés e índices derivados; no prometer eliminar datos de sistemas externos sin verificarlo.

## Baúl y Baúl Inverso

Baúl protege secretos mediante almacenamiento cifrado, autenticación biométrica cuando corresponda y accesos explícitos. Los agentes no reciben valores sensibles por defecto; no deben incluirlos en registros ni instrucciones.

Baúl Inverso protege el envío de información secreta, con destino y alcance claros. El usuario controla qué se comparte, con quién y cuándo. Cualquier expiración o revocación debe distinguir acceso futuro de información que el destinatario ya haya recibido. Evitar garantías de borrado remoto imposible.

## Segunda ronda: ocho diseños seleccionados

Todos los nombres son internos; su marca formal se decidirá más adelante.

### VECTOR — Editor gestual de contenido y geometría

Selecciona o arrastra sobre texto, imágenes y modelos 3D para expresar el cambio visualmente. Convierte el gesto en una operación semántica según el tipo de elemento y muestra una previsualización reversible. PIN y ANCLA identifican el objetivo. No modificar la fuente sin confirmación cuando el efecto sea ambiguo.

### UMBRAL — Reutilización eficiente de procedimientos

Detecta tareas repetidas que ya tienen un procedimiento comprobado. Ejecuta las rutas deterministas con validaciones, sin invocar innecesariamente el modelo, y vuelve al modelo cuando cambian los datos, el entorno o las condiciones. No omite autorizaciones.

### MOLDE — Programación por demostración

Registra voluntariamente una demostración, identifica pasos, parámetros y precondiciones, y genera una herramienta reutilizable. Permite revisar, editar y ensayar el flujo en un entorno seguro antes de activarlo. UMBRAL puede reutilizar esos procedimientos.

### FANTASMA — Diagnóstico automático de errores

Detecta señales de errores en sesiones y aplicaciones observables y autorizadas, incluyendo navegación integrada o conectada. Analiza contexto, síntomas, evidencia y causas posibles, y muestra una ventana flotante discreta con gravedad, explicación y acción recomendada. Prioriza alertas con FOCO, agrupa repeticiones y evita avisos falsos. Puede recopilar diagnósticos permitidos de forma automática, pero una reparación que implique cambios requiere la autorización correspondiente. No se presupone acceso universal a los errores de apps externas.

### ECO — Aprendizaje por correcciones

Convierte una corrección explícita en una regla o procedimiento contextual y reutilizable, con ámbito, fuente, caducidad y revisión. No requiere reentrenar el modelo. RETRATO y RAÍZ permiten ajustar o invalidar reglas derivadas.

### VELO — Uso de IA con menor exposición

Antes de transferir datos al modelo, aplica filtrado local, anonimización o sustitución por referencias cuando sea viable. Los valores sensibles permanecen separados y solo se usan mediante operaciones autorizadas. El usuario puede inspeccionar qué datos salen; no se promete anonimato absoluto.

### PULSO — Estado operativo entre dispositivos

Comparte disponibilidad, tareas autorizadas, capacidades y estados de conexión entre Mac e iPhone, sin sincronizar contenido privado innecesario. Vincula sesiones con autenticación y cifrado, y permite desconectar cada dispositivo.

### MUTACIÓN — Transformación automática de datos

Detecta formatos incompatibles, identifica esquemas de entrada y salida, selecciona o compone transformaciones verificables y valida el resultado antes de entregarlo. Registra procedencia y pérdida de datos, conserva el original, y pide confirmación si se requiere una conversión con pérdidas, transferencia sensible o efecto no autorizado.

ELÁSTICA, VACÍO, FRACCIÓN y ENJAMBRE continúan como propuestas sin selección formal.

## Alcance

No se presume que todas las APIs o capacidades propuestas estén disponibles en todos los dispositivos. Cada herramienta debe declarar sus requisitos, permisos, compatibilidad y limitaciones, y verificar sus resultados.
