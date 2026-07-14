# **noClick**

## ***“Zero clicks. Full access.”***

Asignaturas: Programación Orientada a Objetos, Bases de Datos, Proyecto Informático y Análisis de Sistemas  
Docentes: Pablo Jasinski, Gonzalo Ledesma y Emiliano Dorsi  
Alumno: Gonzalo Vattino  
Curso y División: 5º 2  
Ciclo lectivo: 2026

<div style="page-break-after: always;"></div>


# 1. Introducción

La ciberseguridad suele enseñarse mediante documentación, laboratorios aislados o plataformas de desafíos técnicos. Aunque estos enfoques permiten aprender herramientas y conceptos, muchas veces dejan de lado el contexto en el que realmente se producen los ataques y la forma en que distintas disciplinas interactúan.

**noClick** propone un enfoque diferente: aprender ciberseguridad mediante un videojuego donde el jugador debe analizar situaciones, tomar decisiones y aplicar conceptos reales dentro de escenarios inspirados en ataques reales documentados, pruebas de penetración e ingeniería social.

El proyecto busca combinar entretenimiento y aprendizaje, permitiendo que el jugador experimente conceptos técnicos utilizando herramientas y procedimientos similares a los empleados en entornos reales, pero adaptados a una experiencia progresiva y completamente simulada.

## 1.1 Objetivo General

Desarrollar un videojuego educativo en 2D con perspectiva top-down (vista desde arriba) para PC que permita aprender conceptos reales de ciberseguridad mediante desafíos interactivos.

El proyecto busca:

- Incentivar el pensamiento crítico.
- Enseñar conceptos técnicos reales.
- Relacionar seguridad física y lógica.
- Presentar herramientas utilizadas profesionalmente.
- Promover buenas prácticas.
- Mantener un equilibrio entre entretenimiento y aprendizaje.

## 1.2 Idea General

**noClick** es un videojuego educativo de ciberseguridad donde el jugador asume el rol de un atacante en un entorno completamente simulado, con el objetivo de comprender su lógica, sus herramientas y sus decisiones. Cada nivel presenta un escenario donde el jugador debe observar el entorno, identificar vulnerabilidades y ejecutar un ataque simulado para entender cómo opera un adversario real.

El juego no pretende enseñar únicamente comandos o herramientas, sino desarrollar una forma de pensar basada en el análisis, la observación y la resolución de problemas desde la perspectiva del atacante, para luego aplicar ese conocimiento en la defensa.

## 1.3 Filosofía del Juego

El nombre **noClick** representa la filosofía central del proyecto: los ataques más sofisticados no siempre dependen de que la víctima haga clic sobre un enlace. En muchos casos basta con aprovechar la confianza, una conversación, una mala configuración o una vulnerabilidad ya existente. El jugador comprende que la ciberseguridad no consiste únicamente en herramientas informáticas, sino también en comprender el comportamiento humano.

<div style="page-break-after: always;"></div>

## 1.4 Identidad del Proyecto

**Nombre y slogan:** *noClick: Zero clicks. Full access.*

**Logotipo:** Un cursor de mouse tachado que transmite: no hacer clic (por ser una de las formas más fáciles de ser infectado), no necesitar que la víctima haga clic (ataque más sofisticado), y el concepto moderno de *Zero-Click*.

![noClick-logo-small](https://github.com/GonzaStd/noClick/blob/main/.github/images/noClick-logo-small.jpeg?raw=true)
![noClick-logo-inverted-small](https://github.com/GonzaStd/noClick/blob/main/.github/images/noClick-logo-inverted-small.jpeg?raw=true)

Representa simultáneamente:

- No hacer clic.
- No necesitar que la víctima haga clic.
- Resolver problemas mediante inteligencia antes que fuerza.
- El concepto moderno de ataques *Zero-Click*.

**Aclaración sobre el eslogan:** El eslogan *"Zero clicks. Full access."* no es una invitación a delinquir, sino una advertencia: demuestra el poder destructivo de las vulnerabilidades y por qué es imperativo conocerlas para protegerse. El acceso total es la consecuencia de una falla; el juego enseña a evitarla.

## 1.5 Entorno de Simulación y Marco Ético

Todos los escenarios, dispositivos, redes, vehículos, credenciales, frecuencias y datos representados en **noClick** son **completamente ficticios**. El juego simula ataques sobre sistemas inventados con el único fin de estudiar su funcionamiento y aprender a defenderlos. No se compromete, vulnera ni interactúa con ningún sistema real. La experiencia es puramente educativa y ocurre dentro de un sandbox aislado.

El jugador no interpreta a un auditor ni a un hacker ético contratado. Interpreta a un atacante real en un entorno simulado, con el objetivo de **comprender su lógica, sus herramientas y sus decisiones**. Esta inmersión en la mentalidad ofensiva es la única forma de anticipar y prevenir ataques en el mundo real. Todo ocurre dentro de un sandbox ficticio; ningún sistema real es comprometido.

> "Es de vital importancia enseñar a los estudiantes a abordar los desafíos de seguridad con la mentalidad de un hacker para comprender las vulnerabilidades y asegurar los sistemas de manera preventiva".
> — **Fuente:** [Ethical hacking skills development through the PentestHUB platform (pág. 105)](https://ceur-ws.org/Vol-3949/paper16.pdf)

<div style="page-break-after: always;"></div>

## 1.6 Justificación del Enfoque de Simulación Ofensiva

La ciberseguridad efectiva no se logra únicamente mediante listas de verificación o auditorías de cumplimiento; se logra entendiendo profundamente la lógica, las herramientas y la psicología del adversario. **noClick** adopta la metodología de **Red Team**, ampliamente reconocida por organismos internacionales, donde equipos autorizados simulan ataques reales contra sus propias organizaciones para identificar brechas que los procesos tradicionales no detectan.

> "Un ejercicio de Red Team tiene como objetivo simular el comportamiento de un adversario o actor malicioso cuyo propósito es comprometer a una organización en su definición más amplia: tecnología, personas y procedimientos".
> — **Fuente:** [¿Qué metodologías se emplean habitualmente en ejercicios de Red Team? - Tarlogic](https://www.tarlogic.com/es/blog/metodologias-red-team/)

Estas fuentes validan que **estudiar, simular y ejecutar (en entornos aislados) las técnicas de un atacante es la piedra angular de la defensa moderna**. *noClick* no promueve el delito; promueve la **inteligencia situacional**. Al experimentar el ataque en el simulador, el jugador internaliza el riesgo y comprende la urgencia de las mitigaciones, algo que una simple lectura de buenas prácticas jamás lograría.

> "La emulación de adversarios replica cómo se comportan realmente los actores de amenazas: no solo las técnicas que utilizan, sino la forma en que las encadenan, se adaptan a las defensas y persiguen objetivos a través de campañas de múltiples etapas".
> — **Fuente:** [The Difference Between Cybersecurity Simulation vs Cybersecurity Emulation - Scythe.io](https://scythe.io/library/cybersecurity-simulation-vs-adversary-emulation)

Cada nivel funciona como una obra de teatro: el jugador interpreta el papel de un atacante, toma sus decisiones y ve las consecuencias. Pero al final, el telón se corre y se explica la lección: qué falló, cómo se explotó y, lo más importante, **cómo evitar que eso ocurra en la realidad**. Esta estructura permite una inmersión total sin perder de vista el objetivo educativo.

> "El aprendizaje experiencial es el proceso mediante el cual se crea conocimiento a través de la transformación de la experiencia".
> — **Fuente:** [How to Educate an Organization in Working with Security Topics from a User Experience Perspective (pág. 211)](https://lup.lub.lu.se/student-papers/search/publication/9125333)

Convertir el juego en una auditoría de seguridad —donde el jugador solo selecciona medidas correctivas— destruiría su objeto lúdico y su efectividad pedagógica. La ciberseguridad no se aprende leyendo listas de control; se aprende **experimentando el riesgo** en un entorno seguro. Así como un simulador de vuelo no enseña a pilotar leyendo manuales, sino volando (y estrellándose) en un entorno controlado, *noClick* enseña a defender **dejando que el jugador sienta cómo opera un atacante**.

<div style="page-break-after: always;"></div>

Esta metodología está validada por la práctica del Red Team: los mejores defensores son aquellos que han entrenado su mente en el lado ofensivo. El juego no reemplaza una auditoría; la **complementa**, formando profesionales que entienden el problema desde la raíz. El juego no promueve el delito, sino la **inteligencia situacional**, permitiendo que el aprendizaje ocurra de forma natural al eliminar el miedo al fallo.

> "Al replantear el proceso [efecto Mario], se elimina el miedo de la ecuación y el aprendizaje ocurre de manera más natural".
> — **Fuente:** [Does Gamified Cyber Security Training Actually Work? - Hoxhunt](https://hoxhunt.com/blog/gamified-cyber-security-training)
>
> La frase quiere decir que, al diseñar el aprendizaje como un juego (como en noClick), se reduce el miedo a equivocarse porque los errores no se viven como fracasos, sino como intentos válidos dentro de una dinámica lúdica. Eso hace que la persona se concentre en superar desafíos y alcanzar metas (como rescatar a la princesa en Mario Bros), en lugar de angustiarse por fallar. Al no haber castigo emocional, el cerebro queda más abierto, relajado y receptivo, lo que permite aprender con mayor fluidez, curiosidad y retención, tal como ocurre naturalmente cuando jugamos por diversión.

---

# 2. Alcance

## 2.1 Alcance Mínimo (Producto Mínimo Viable, PMV)

El PMV incluye un único nivel completo que valida la viabilidad del concepto, la integración entre entretenimiento y aprendizaje, el uso de conceptos reales de ciberseguridad y el potencial de expansión.

**Criterio de finalización del PMV:** Se considerará terminado cuando el jugador pueda:
- Iniciar una partida desde el menú principal.
- Completar el nivel Parking (identificar vehículo, ejecutar ataque, obtener carpeta, escapar).
- Guardar la partida manualmente.
- Cargar una partida guardada.
- Finalizar con victoria o derrota según las condiciones del nivel.
- Visualizar una pantalla de resultados con puntuación, conceptos aprendidos y medidas de mitigación.

### 2.1.1 Nivel 1: Parking

**Demostración (ataque simulado):** Acceder a información dentro de un automóvil mediante un dispositivo SDR (*Software Defined Radio*). El jugador recorre el estacionamiento en vista top-down, identifica el vehículo objetivo, espera que el dueño se acerque y ejecuta un ataque de Jamming o Replay en el momento adecuado. Una vez dentro, busca y fotografía una carpeta con información empresarial como prueba de concepto de la vulnerabilidad.

**Conceptos que enseña:** Radiofrecuencias (313/315/433 MHz), Rolling Code, Jamming vs Replay, acceso físico en ciberseguridad.

**Mecánicas principales:**
- Identificación del vehículo objetivo por matrícula.
- Observación de la rutina del NPC (cierre, espera de 2 minutos, apertura).
- Selección entre Jamming (inhibir señal) o Replay (capturar y reproducir).
- Ejecución en el momento adecuado con indicador visual.
- Búsqueda de la carpeta en el interior del vehículo.
- Escape sin ser detectado.

**Herramientas:**
- **Dispositivo móvil:** Universal en todos los niveles. Permite consultar misión, pistas, escanear y fotografiar.
- **Dispositivo SDR:** Permite ajustar frecuencia (313/315/433 MHz), seleccionar ataque (Jamming/Replay) y visualizar espectro simplificado.

**Interfaz y experiencia:** Vista top-down del estacionamiento. Dispositivo móvil con pantalla táctil simulada. SDR con interfaz técnica simplificada. Retroalimentación visual y textual. Puntos de control automáticos.

**Condiciones de victoria/derrota:** Victoria al obtener la carpeta y escapar. Derrota si se elige frecuencia incorrecta, se falla el timing o se activa una alarma.

**Recupero educativo (al finalizar el nivel):** El jugador recibe una explicación detallada de:
- **Vulnerabilidad explotada:** Rolling Code vulnerable a ataque de repetición.
- **Consecuencia posible:** Acceso no autorizado al vehículo y robo de información.
- **Mitigación recomendada:** Actualización a protocolos con cifrado asimétrico, implementación de time-windows más cortos.
- **Principio ético aplicado:** La divulgación responsable de vulnerabilidades protege a los usuarios.

---

<div style="page-break-after: always;"></div>

## 2.2 Alcance Deseable

Expansión con **cuatro niveles adicionales** que introducen progresivamente conceptos más complejos, cada uno con su correspondiente demostración de ataque y recupero educativo.

### 2.2.1 Nivel 2: Park
**Demostración:** Captura de handshake WPA/WPA2 mediante ataque de deautenticación, generación de diccionario personalizado con pistas OSINT y ataque de fuerza bruta.
**Recupero educativo:** Importancia de contraseñas complejas, uso de WPA3, monitoreo de ataques de deautenticación, implementación de políticas de contraseñas robustas.

### 2.2.2 Nivel 3: Coffee Store
**Demostración:** Interceptación de comunicaciones en red pública mediante sniffing, ataque MITM, extracción de credenciales HTTP y phishing con Evil Twin.
**Recupero educativo:** Uso obligatorio de HTTPS, implementación de VPN en redes públicas, detección de redes fraudulentas, educación en hábitos de navegación segura.

### 2.2.3 Nivel 4: Clínica
**Demostración:** Infiltración física en una clínica para plantar un dispositivo en la sala de servidores. Combina RFID, lock picking, tailgating y pretexting con sigilo y evasión de guardias.
**Recupero educativo:** Autenticación multifactor, auditoría de acceso físico, capacitación en ingeniería social, políticas de control de acceso por capas.

### 2.2.4 Nivel 5: Datacenter
**Demostración:** Infiltración en un datacenter de alta seguridad con zonas de acceso por niveles (Amarillo/Naranja/Rojo). Requiere clonado de credenciales, biometría y extracción de datos con USB Rubber Ducky.
**Recupero educativo:** Segmentación de red, Data Loss Prevention (DLP), monitoreo de puertos USB, biometría avanzada, políticas de zero trust.

---

<div style="page-break-after: always;"></div>

## 2.3 Temas de Investigación

Durante el desarrollo del proyecto se investigarán los siguientes temas técnicos y conceptuales para garantizar la viabilidad y calidad del producto final:

| Tema | Motivo |
| :--- | :--- |
| LibGDX | Motor principal del juego. Se investigará su arquitectura, ciclo de vida, manejo de assets y sistema de rendering 2D. |
| Scene2D | Sistema de UI del framework. Se investigará para implementar menús, HUD, herramientas y diálogos. |
| SQLite | Base de datos persistente local. Se investigará su integración con Java y estrategias de versionado de esquema. |
| JDBC | Conexión Java-SQLite. Se investigarán patrones de acceso a datos, transacciones y manejo de excepciones. |
| IA para assets | Herramientas de generación de gráficos con IA. Se investigarán flujos de trabajo y limitaciones para assets 2D. |
| Pixel art | Estilo visual definido. Se investigarán técnicas de sprites, animaciones y paletas de colores. |
| Sistemas de diálogo | Narrativa e interacción con NPCs. Se investigarán máquinas de estados y sistemas de branching. |
| Diseño de niveles | Experiencia de juego. Se investigarán principios de level design, flujo de jugador y curva de dificultad. |
| Git | Control de versiones. Se investigarán flujos de trabajo, branching strategies y buenas prácticas. |
| Sonido y música | Inmersión. Se investigarán formatos de audio, bibliotecas de sonido y sincronización con eventos del juego. |
| Gestión de dependencias | Reproducibilidad del proyecto. Se investigará Gradle y manejo de librerías. |
| CI/CD | Automatización de builds y pruebas. Se investigarán pipelines básicos para proyectos Java. |
| Documentación técnica | Mantenibilidad. Se investigarán herramientas de generación de documentación y estándares. |

---

<div style="page-break-after: always;"></div>

# 3. Integración de Materias

## 3.1 Programación Orientada a Objetos

**Versión de Lenguaje y Kit de desarrollo:** [**Java 21 LTS**](https://www.oracle.com/java/technologies/downloads/#jdk21-windows)  
**Framework:** [**libGDX 1.14.2**](https://github.com/libgdx/libgdx/releases/tag/1.14.2)  
**IDE:** [**IntelliJ IDEA**](https://www.jetbrains.com/idea/download/)

Se pondrán en práctica estos conceptos:

- Clases.
- Objetos.
- Encapsulamiento.
- Herencia.
- Polimorfismo.
- Interfaces.

La lógica del juego administrará el comportamiento del personaje, los eventos de cada nivel y las consecuencias de las decisiones del jugador.

> El diagrama UML detallado será elaborado durante la etapa de diseño del proyecto.

<div style="page-break-after: always;"></div>

## 3.2 Bases de Datos

**Motor:** SQLite (local, archivo `.db`)  
**Conexión:** JDBC con URL `jdbc:sqlite:game_data.db`

La base de datos SQLite se ejecutará localmente junto al videojuego, sin requerir instalación de un servidor independiente.

### 3.2.1 Tablas y campos principales

| Tabla | Campos | Descripción |
| :--- | :--- | :--- |
| **Jugador** | `id` (PK), `nombre`, `nivel_actual`, `puntos_totales`, `tiempo_total_segundos`, `ultima_conexion`, `partidas_completadas` | Perfil del jugador. Se carga al iniciar sesión o crear partida. Se guarda al salir o completar nivel. |
| **Misiones** | `id` (PK), `jugador_id` (FK), `nivel` (1-5), `completada` (0/1), `puntuacion`, `intentos`, `estrellas` (0-3), `tiempo_segundos`, `fecha_completado` | Estado de cada nivel por jugador. Se carga al iniciar cada nivel. Se guarda al completar o fracasar. |
| **Inventario** | `id` (PK), `jugador_id` (FK), `herramienta_nombre`, `desbloqueada` (0/1), `usos_restantes` (NULL si ilimitado) | Herramientas del jugador. Se carga al iniciar partida. Se guarda tras desbloquear o usar herramienta. |
| **Logros** | `id` (PK), `jugador_id` (FK), `logro_id` (1-20), `desbloqueado` (0/1), `fecha_desbloqueo` | Logros obtenidos. Se carga al iniciar sesión. Se guarda al desbloquear un nuevo logro. |
| **Estadisticas** | `id` (PK), `jugador_id` (FK), `total_intentos`, `total_exitos`, `niveles_completados`, `tiempo_promedio`, `total_hallazgos`, `total_errores` | Rendimiento global. Se carga al iniciar sesión. Se actualiza al completar cada nivel. |
| **Configuracion** | `id` (PK), `jugador_id` (FK), `volumen` (0-100), `subtitulos` (0/1), `notificaciones` (0/1), `dificultad` ('facil'/'normal'/'dificil') | Preferencias del jugador. Se carga al iniciar sesión. Se guarda al cambiar cualquier opción. |
| **Historial** | `id` (PK), `jugador_id` (FK), `evento`, `detalle`, `fecha_hora`, `nivel_relacionado` (NULL si global) | Registro de eventos relevantes. Se carga solo para mostrar historial. Se guarda al ocurrir cada evento. |
| **Conceptos** | `id` (PK), `jugador_id` (FK), `concepto_id`, `descubierto` (0/1), `nivel_descubrimiento`, `fecha_descubrimiento` | Glosario educativo personal. Se carga al iniciar sesión. Se guarda al descubrir un nuevo concepto. |

<div style="page-break-after: always;"></div>

### 3.2.2 Operaciones CRUD

- **Inicialización:** Al iniciar el juego, si no existe la base de datos, se crean todas las tablas con sus esquemas.
- **Carga:** Al seleccionar "Continuar", se cargan los datos del jugador y su progreso. Al iniciar un nivel, se carga el estado de ese nivel específico.
- **Guardado automático:** Cada 5 minutos (time-based), al completar un nivel y al cambiar de nivel.
- **Guardado manual:** Cuando el jugador selecciona "Guardar" desde el menú de pausa.
- **Actualización:** Al usar herramientas (se actualiza Inventario), al completar objetivos (se actualiza Misiones), al desbloquear logros (se actualiza Logros) y al cambiar configuración.
- **Eliminación:** Solo se permite eliminar la partida completa (borrado en cascada por `jugador_id`) desde el menú principal.

### 3.2.3 Relaciones

| Tabla origen | Relación | Tabla destino | Descripción |
| :--- | :--- | :--- | :--- |
| Jugador | 1 → M | Misiones | Un jugador tiene registros de misiones para cada nivel. |
| Jugador | 1 → M | Inventario | Un jugador puede poseer múltiples herramientas. |
| Jugador | 1 → M | Logros | Un jugador puede desbloquear múltiples logros. |
| Jugador | 1 → 1 | Estadisticas | Un jugador tiene un único registro de estadísticas. |
| Jugador | 1 → 1 | Configuracion | Un jugador tiene una única configuración. |
| Jugador | 1 → M | Historial | Un jugador puede tener múltiples eventos registrados. |
| Jugador | 1 → M | Conceptos | Un jugador tiene un glosario personal de conceptos. |

**Integridad referencial:** Todas las claves foráneas (`jugador_id`) referencian la tabla `Jugador(id)`. Al eliminar un jugador, se eliminan en cascada todos sus registros asociados.

### 3.2.4 Momentos de carga y guardado

| Momento | Acción | Datos involucrados |
| :--- | :--- | :--- |
| Inicio del juego | Carga | Configuración general |
| Selección de perfil | Carga | Jugador, Estadisticas, Logros, Inventario, Configuracion |
| Inicio de nivel | Carga | Misiones (para ese nivel), Conceptos |
| Uso de herramienta | Guardado | Inventario (usos_restantes) |
| Descubrimiento de concepto | Guardado | Conceptos (descubierto=1) |
| Cambio de configuración | Guardado | Configuracion |
| Completar nivel | Guardado | Misiones, Estadisticas, Logros, Jugador (puntos_totales) |
| Guardado manual | Guardado | Todos los datos del perfil activo |
| Guardado automático | Guardado | Todos los datos del perfil activo (cada 5 minutos) |
| Finalización del juego | Guardado | Todos los datos del perfil activo |

## 3.3 Proyecto Informático

Planificación, organización y documentación del desarrollo: definición de objetivos y alcance, identificación de requisitos funcionales y no funcionales, planificación de etapas, documentación técnica, gestión de versiones con Git, y validación del producto/QA (Quality Assurance).

## 3.4 Análisis de Sistemas

Identificación de actores y casos de uso, análisis de requisitos, modelado del funcionamiento general, diseño modular de componentes, definición de interacciones y evaluación de alternativas de implementación. Se redactará un manual de usuario con instrucciones y un glosario.

---

<div style="page-break-after: always;"></div>

# 4. Descripción del Videojuego

## 4.1 Desarrollo de una Partida

Una partida comienza con la selección de una misión desde el mapa de niveles. Luego el jugador recibe un briefing que explica el objetivo y el contexto de la misión.

El jugador debe explorar el escenario en vista top-down, observar el entorno e identificar elementos clave (vehículos, NPCs, accesos, objetos). Recolecta información mediante el dispositivo móvil (escaneo, fotografías) y utiliza las herramientas disponibles según el nivel (SDR, terminal, clonador RFID, etc.).

Debe resolver el desafío principal del nivel ejecutando el ataque simulado en el momento adecuado. Finalmente, debe escapar del escenario sin ser detectado.

Al completar el nivel, recibe una evaluación con puntuación, estadísticas, conceptos aprendidos y, fundamentalmente, **cómo prevenir y mitigar ese ataque en sistemas reales**.

## 4.2 Mecánicas Generales

**Mecánicas recurrentes:** Movimiento y exploración en vista top-down, observación y reconocimiento, interacción con objetos y NPCs, uso de herramientas, ejecución de ataques simulados, retroalimentación educativa.

### 4.2.1 Sistema de herramientas (barra tipo Minecraft)

| Herramienta | Niveles | Uso |
| :--- | :--- | :--- |
| Dispositivo móvil | Todos | Misión, pistas, escáner, cámara |
| SDR | 1 | Jamming/Replay |
| Terminal simulada | 2, 3, 5 | Comandos predefinidos |
| Sniffer | 3 | Captura y filtrado de paquetes |
| Clonador RFID | 4, 5 | Copia de tarjetas |
| Ganzúa | 4, 5 | Apertura de cerraduras |
| Pwn Plug | 4 | Planta de dispositivo |
| USB Rubber Ducky | 5 | Extracción de datos |

<div style="page-break-after: always;"></div>

### 4.2.2 Sistema de pistas
3 niveles progresivos (general → herramienta → solución paso a paso) con penalización leve en puntuación.

### 4.2.3 Victoria y derrota
**Victoria:**

Cada misión posee objetivos principales y secundarios.

La misión finalizará exitosamente cuando se complete el objetivo principal (ejecutar el ataque simulado y obtener la prueba de concepto).

Los objetivos secundarios otorgarán mayor puntuación.

**Derrota:**

El jugador podrá fracasar si:

- Es descubierto.
- Pierde el objetivo.
- Agota oportunidades críticas.
- Activa medidas de seguridad.

### 4.2.4 Exploración

Los escenarios podrán recorrerse libremente en vista top-down.

La información relevante no siempre estará marcada explícitamente.

El jugador deberá observar comportamientos y relacionar pistas.

### 4.2.5 Toma de decisiones

Algunas acciones tendrán consecuencias.

Elegir un camino podrá facilitar o dificultar el resto de la misión.

## 4.3 Dinámicas y Curva de Dificultad

| Nivel | Demostración (ataque simulado) | Dificultad |
| :--- | :--- | :--- |
| Parking | Ataque RollJam a sistema de apertura vehicular. | Baja |
| Park | Captura de handshake WPA/WPA2 y fuerza bruta. | Media-baja |
| Coffee Store | Interceptación MITM y extracción de credenciales. | Media |
| Clínica | Bypass de control de acceso físico (RFID, lock picking). | Media-alta |
| Datacenter | Exfiltración de datos en infraestructura crítica. | Alta |

**Tiempo estimado total:** 75-95 minutos.

<div style="page-break-after: always;"></div>

## 4.4 Controles

El personaje podrá desplazarse libremente por el escenario en vista top-down utilizando teclado y realizará las interacciones mediante teclado y mouse.

| Acción | PC |
| :--- | :--- |
| Moverse | WASD / Flechas |
| Mirar | Mouse |
| Interactuar | E / Click izquierdo |
| Abrir herramientas | Tab / Click en icono |
| Ejecutar | Enter / Click |
| Pausa | Escape |

**Accesibilidad:** Subtítulos y recordatorios en pantalla.

<div style="page-break-after: always;"></div>

## 4.5 Bocetos

A continuación se presentan wireframes conceptuales de los elementos visuales principales:

### 4.5.1 Menú Principal
Fondo con animación de espectro de frecuencia y nodos de red. Opciones en formato terminal:
![main-menu](https://github.com/GonzaStd/noClick/blob/main/.github/images/main-menu.png?raw=true)
```
> JUEGO NUEVO
> CONTINUAR
> OPCIONES
> GLOSARIO
> CRÉDITOS
> SALIR
```

<div style="page-break-after: always;"></div>

### 4.5.2 Mapa de Niveles
Vista aérea de una ciudad con edificios temáticos que representan cada nivel. Los niveles completados aparecen en verde, disponibles en azul y bloqueados en gris. Conexiones entre niveles que indican la progresión.

![levels-map](https://github.com/GonzaStd/noClick/blob/main/.github/images/levels-map.png?raw=true)

### 4.5.3 HUD (Interfaz durante el juego)
- **Superior izquierdo:** Objetivo de misión (texto)
- **Inferior central:** Barra de herramientas (slots: dispositivo móvil + herramientas del nivel)
- **Superior derecho:** Minimapa con NPCs y puntos de interés
- **Inferior derecho:** Indicador de sigilo (verde/amarillo/rojo) y estado
- **Centro:** Retroalimentación (pop-ups de éxito/fracaso)

### 4.5.4 Nivel Parking
Vista top-down del estacionamiento con vehículos, NPCs, pilares y zonas de sombra. El jugador aparece como un personaje con mochila y un dispositivo en la misma.

### 4.5.5 Dispositivo Móvil
Pantalla táctil simulada. Secciones: 
- Misión (objetivos con checkboxes)
- Pistas (3 niveles) 
- Escáner (credenciales, código de barras, patentes)
- Cámara (visor con botón de captura)

<div style="page-break-after: always;"></div>

### 4.5.6 Dispositivo SDR
![sdr-device](https://github.com/GonzaStd/noClick/blob/main/.github/images/sdr-device.png?raw=true)
Interfaz técnica simplificada: 
- Selector de frecuencia (313/315/433 MHz)
- Espectro de frecuencia (gráfico de líneas) 
- Selector de modo (Jamming/Replay)
- Botón de ejecución 
- Registro de eventos

### 4.5.7 Pantalla de Resultados
- Puntuación (0-1000) 
- Estrellas (1-3) 
- Estadísticas (tiempo) 
- **Vulnerabilidad identificada** (ej. Rolling Code sin protección)
- **Consecuencia posible** (ej. Robo de información sensible)
- **Mitigación recomendada** (ej. Actualizar a protocolos con cifrado asimétrico)
- **Principio ético aplicado** (ej. "La divulgación responsable protege a los usuarios")
- Conceptos aprendidos (lista)
- Logros desbloqueados (si corresponde)
- Botones: "Siguiente nivel" y "Reintentar"
- **Recuadro ético:** *"🔒 Recuerda: Estas técnicas solo deben aplicarse en entornos con autorización explícita o sobre sistemas propios. La ciberseguridad ética protege, no daña."*

---

# 5. Planificación

## 5.1 Tácticas de Trabajo

Al tratarse de un proyecto individual, todas las tareas de investigación, diseño, programación, documentación y pruebas serán realizadas por un único integrante, organizadas mediante Git, GitHub y Notion.

**Criterios de gestión:**
- Priorización estricta: "Primero lo que funciona, luego lo que se ve bonito"
- Desarrollo iterativo: cada etapa produce un entregable funcional
- Documentación continua: escrita en paralelo al desarrollo
- Pruebas regulares: cada funcionalidad se prueba inmediatamente
- Sprints semanales con objetivos concretos

## 5.2 Roadmap

| Etapa | Objetivo | Duración |
| :--- | :--- | :--- |
| Investigación | Definir tecnologías y arquitectura | 1 semana |
| Base | Configurar proyecto Java/libGDX, Git | 1 semana |
| PMV - Núcleo | Menú, mapa, movimiento, Nivel 1 | 3 semanas |
| PMV - Herramientas | SDR, Jamming/Replay, dispositivo móvil | 2 semanas |
| PMV - Pulido | Sonido, pistas, guardado básico (SQLite) | 2 semanas |
| Validación | Pruebas y feedback | 1 semana |
| Expansión | Niveles 2, 3, 4 y 5 | 6 semanas |
| Persistencia | SQLite completo | 1 semana |
| Pulido final | Arte, sonido, logros, documentación | 2 semanas |

**Duración total estimada:** 19 semanas (aproximadamente 5 meses).

<div style="page-break-after: always;"></div>

## 5.3 Control de Versiones

**Git + GitHub** con flujo Git Flow simplificado:
- `main`: versiones estables
- `develop`: integración continua
- `feature/*`: nuevas funcionalidades
- `hotfix/*`: correcciones urgentes

**Conventional Commits:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`.

## 5.4 Gestión con Notion

**Estructura:** Dashboard, Roadmap, Sprint actual, Backlog, Documentación técnica, Diseño, Notas de investigación, Pruebas.

**Estados de tareas:** Backlog → Priorizada → En progreso → En revisión → Completada → Bloqueada.

---

<div style="page-break-after: always;"></div>

# 6. Inspiración

El desarrollo de **noClick** encuentra su principal fuente de inspiración en el podcast **Darknet Diaries** (Jack Rhysider), que se convierte en la columna vertebral narrativa, técnica y pedagógica del juego. Su filosofía —"las historias reales de hackers son más impactantes y educativas que cualquier manual"— se traduce en que cada nivel recrea un escenario auténtico documentado en episodios, el jugador comprende el contexto humano y el "por qué" técnico, y las herramientas se explican en su contexto real.

**Mapeo episodios → niveles:**

| Nivel | Episodios clave |
| :--- | :--- |
| Parking | #82 "RollJam", #113 "The Jeep Hack" |
| Park | #10 "Xbox Underground", #116 "The Pizza Problem" |
| Coffee Store | #28 "Beirut Bank Job", #64 "The Spy" |
| Clínica | #75 "Black Duck Eggs", #89 "Just Visiting" |
| Datacenter | #135 "Stuxnet", #89 "Just Visiting" |

**Otras influencias:**

| Fuente | Influencia |
| :--- | :--- |
| Mr. Robot | Estética hacker, atmósfera de tensión |
| Watch Dogs | Dispositivo móvil como herramienta |
| GreyHack | Terminal simulada y realismo |
| Hacknet | Narrativa y progresión |

---

<div style="page-break-after: always;"></div>

# 7. Aportes

## 7.1 Realismo Técnico

Uno de los principales aportes del proyecto es la utilización de conceptos reales de ciberseguridad adaptados a una experiencia educativa. Aunque el juego simplifica ciertos procedimientos para mantener la jugabilidad, representa herramientas y técnicas auténticas:

| Herramienta/Técnica | Uso en el juego |
| :--- | :--- |
| Terminal GNU/Linux (bash/sh) | Ejecución de comandos simulados |
| Redes Wi-Fi | Captura de handshakes, deautenticación |
| SDR (Radiofrecuencia) | Jamming y Replay en Parking |
| Sniffing y ARP Spoofing | Interceptación en Coffee Store |
| RFID y clonación | Acceso físico en Clínica y Datacenter |
| Lock picking | Bypass de cerraduras |
| OSINT | Recolección de pistas para diccionarios |
| Rolling Code | Sistemas de seguridad vehicular |

En futuras versiones podría utilizarse una distribución GNU/Linux real ejecutándose dentro del juego para aumentar el nivel de inmersión.

---

<div style="page-break-after: always;"></div>

# 8. Conclusión

**noClick** propone un enfoque innovador para el aprendizaje de ciberseguridad mediante un videojuego que combina entretenimiento y rigor técnico. El proyecto integra las cuatro materias del ciclo lectivo y promueve la investigación autónoma de herramientas y tecnologías.

El PMV (Nivel 1: Parking) valida el concepto con mecánicas simples pero técnicamente precisas. El alcance deseable expande la experiencia con cuatro niveles adicionales que cubren desde ataques WiFi hasta infiltraciones físicas en entornos de alta seguridad.

La inspiración en **Darknet Diaries** asegura que cada nivel esté anclado en historias reales, haciendo el aprendizaje contextualizado y memorable. La planificación detallada en etapas, con herramientas como Git, GitHub y Notion, garantiza un desarrollo ordenado y documentado.

El resultado esperado es un videojuego educativo funcional, entretenido y riguroso, que permita a los jugadores desarrollar una forma de pensar basada en el análisis, la observación y la resolución de problemas en ciberseguridad.

---

<div style="page-break-after: always;"></div>

# 9. Aprobación

**Firma:** _________________________

**Aclaración:** _________________________

**Fecha:** _________________________