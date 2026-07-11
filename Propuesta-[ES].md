# 1. Introducción

La ciberseguridad suele enseñarse mediante documentación, laboratorios aislados o plataformas de desafíos técnicos. Aunque estos enfoques permiten aprender herramientas y conceptos, muchas veces dejan de lado el contexto en el que realmente se producen los ataques y la forma en que distintas disciplinas interactúan.

**noClick** propone un enfoque diferente: aprender ciberseguridad mediante un videojuego donde el jugador debe analizar situaciones, tomar decisiones y aplicar conceptos reales dentro de escenarios inspirados en auditorías de seguridad, pruebas de penetración e ingeniería social.

El proyecto busca combinar entretenimiento y aprendizaje, permitiendo que el jugador experimente conceptos técnicos utilizando herramientas y procedimientos similares a los empleados en entornos reales, pero adaptados a una experiencia progresiva.

## 1.1 Objetivo General

Desarrollar un videojuego educativo 2D para PC que permita aprender conceptos reales de ciberseguridad mediante desafíos interactivos.

El proyecto busca:

- Incentivar el pensamiento crítico.
- Enseñar conceptos técnicos reales.
- Relacionar seguridad física y lógica.
- Presentar herramientas utilizadas profesionalmente.
- Promover buenas prácticas.
- Mantener un equilibrio entre entretenimiento y aprendizaje.

## 1.2 Idea General

**noClick** es un videojuego educativo de ciberseguridad donde el jugador asume el rol de un hacker ético que debe superar diferentes misiones inspiradas en escenarios reales de pruebas de penetración. Cada nivel presenta un problema distinto donde el jugador debe observar el entorno, identificar vulnerabilidades y decidir la mejor estrategia.

El juego no pretende enseñar únicamente comandos o herramientas, sino desarrollar una forma de pensar basada en el análisis, la observación y la resolución de problemas.

## 1.3 Filosofía del Juego

El nombre **noClick** representa la filosofía central del proyecto: los ataques más sofisticados no siempre dependen de que la víctima haga clic sobre un enlace. En muchos casos basta con aprovechar la confianza, una conversación, una mala configuración o una vulnerabilidad ya existente. El jugador comprende que la ciberseguridad no consiste únicamente en herramientas informáticas, sino también en comprender el comportamiento humano.

## 1.4 Identidad del Proyecto

**Nombre y slogan:** *noClick: Zero clicks. Full access.*

**Logotipo:** Un cursor de mouse tachado que transmite: no hacer clic (por ser una de las formas más fáciles de ser infectado), no necesitar que la víctima haga clic (ataque más sofisticado), y el concepto moderno de *Zero-Click*.

![noClick-logo](./noClick-logo-small.jpeg)
![noClick logo inverted](./noClick-logo-inverted-small.jpeg)

Representa simultáneamente:

- No hacer clic.
- No necesitar que la víctima haga clic.
- Resolver problemas mediante inteligencia antes que fuerza.
- El concepto moderno de ataques *Zero-Click*.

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
- Visualizar una pantalla de resultados con puntuación y conceptos aprendidos.

### 2.1.1 Nivel 1: Parking

**Objetivo:** Acceder a información dentro de un automóvil mediante un dispositivo SDR (*Software Defined Radio*). El jugador recorre el estacionamiento, identifica el vehículo objetivo, espera que el dueño se acerque y ejecuta un ataque de Jamming o Replay en el momento adecuado. Una vez dentro, busca y fotografía una carpeta con información empresarial.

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

**Interfaz y experiencia:** Vista en tercera persona del estacionamiento. Dispositivo móvil con pantalla táctil simulada. SDR con interfaz técnica simplificada. Retroalimentación visual y textual. Puntos de control automáticos.

**Condiciones de victoria/derrota:** Victoria al obtener la carpeta y escapar. Derrota si se elige frecuencia incorrecta, se falla el timing o se activa una alarma.

---

## 2.2 Alcance Deseable

Expansión con **cuatro niveles adicionales** que introducen progresivamente conceptos más complejos:

### 2.2.1 Nivel 2: Park
Acceso a red WiFi doméstica mediante captura de handshake WPA/WPA2, ataque de deautenticación, generación de diccionario personalizado con pistas OSINT y ataque de fuerza bruta.

### 2.2.2 Nivel 3: Coffee Store
Interceptación de comunicaciones en red pública mediante sniffing, ataque MITM, extracción de credenciales HTTP y phishing con Evil Twin.

### 2.2.3 Nivel 4: Clínica
Infiltración física en una clínica para plantar un dispositivo en la sala de servidores. Combina RFID, lock picking, tailgating y pretexting con sigilo y evasión de guardias.

### 2.2.4 Nivel 5: Datacenter
Infiltración en un datacenter de alta seguridad con zonas de acceso por niveles (Amarillo/Naranja/Rojo). Requiere clonado de credenciales, biometría y extracción de datos con USB Rubber Ducky.

---

# 3. Integración de Materias

## 3.1 Programación Orientada a Objetos

**Version de Lenguaje y Kit de desarrollo:** [**Java 21 LTS**](https://www.oracle.com/java/technologies/downloads/#jdk21-windows)  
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

## 3.2 Bases de Datos

**Motor:** SQLite (local, archivo `.db`)  
**Conexión:** JDBC con URL `jdbc:sqlite:game_data.db`

La base de datos SQLite se ejecutará localmente junto al videojuego, sin requerir instalación de un servidor independiente.

### 3.2.1 Tablas principales

| Tabla | Descripción |
| :--- | :--- |
| Jugador | Perfil, nivel, experiencia, tiempo |
| Misiones | Estado, puntuación, intentos |
| Inventario | Herramientas desbloqueadas y usos |
| Logros | Desbloqueo y fechas |
| Estadísticas | Rendimiento global |
| Configuración | Preferencias del jugador |
| Historial | Registro de eventos |
| Conceptos | Glosario educativo |

### 3.2.2 Operaciones CRUD

Inicialización, carga de datos, guardado automático (cada 5 minutos o al completar nivel), guardado manual, actualización de inventario y estadísticas.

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

## 3.3 Proyecto Informático

Planificación, organización y documentación del desarrollo: definición de objetivos y alcance, identificación de requisitos funcionales y no funcionales, planificación de etapas, documentación técnica, gestión de versiones con Git, y validación del producto/QA (Quality Assurance).

## 3.4 Análisis de Sistemas

Identificación de actores y casos de uso, análisis de requisitos, modelado del funcionamiento general, diseño modular de componentes, definición de interacciones y evaluación de alternativas de implementación. Se redactará un manual de usuario con instrucciones y un glosario.

---

# 4. Descripción del Videojuego

## 4.1 Desarrollo de una Partida

Una partida comienza con la selección de una misión desde el mapa de niveles. Luego el jugador recibe un briefing que explica el objetivo y el contexto de la misión.

El jugador debe explorar el escenario, observar el entorno e identificar elementos clave (vehículos, NPCs, accesos, objetos). Recolecta información mediante el dispositivo móvil (escaneo, fotografías) y utiliza las herramientas disponibles según el nivel (SDR, terminal, clonador RFID, etc.).

Debe resolver el desafío principal del nivel ejecutando las acciones correctas en el momento adecuado. Finalmente, debe escapar del escenario sin ser detectado.

Al completar el nivel, recibe una evaluación con puntuación, estadísticas y conceptos aprendidos.

## 4.2 Mecánicas Generales

**Mecánicas recurrentes:** Movimiento y exploración, observación y reconocimiento, interacción con objetos y NPCs, uso de herramientas, ejecución de ataques, retroalimentación educativa.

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

### 4.2.2 Sistema de pistas 
3 niveles progresivos (general → herramienta → solución paso a paso) con penalización leve en puntuación.

### Victoria y derrota
**Victoria:**

Cada misión posee objetivos principales y secundarios.

La misión finalizará exitosamente cuando se complete el objetivo principal.

Los objetivos secundarios otorgarán mayor puntuación.

**Derrota:**

El jugador podrá fracasar si:

- Es descubierto.
- Pierde el objetivo.
- Agota oportunidades críticas.
- Activa medidas de seguridad.

### 4.2.3 Exploración

Los escenarios podrán recorrerse libremente.

La información relevante no siempre estará marcada explícitamente.

El jugador deberá observar comportamientos y relacionar pistas.

### 4.2.4 Toma de decisiones

Algunas acciones tendrán consecuencias.

Elegir un camino podrá facilitar o dificultar el resto de la misión.


## 4.3 Dinámicas y Curva de Dificultad

| Nivel | Dinámica principal | Dificultad |
| :--- | :--- | :--- |
| Parking | Sigilo y timing | Baja |
| Park | Resolución de problemas | Media-baja |
| Coffee Store | Análisis y filtrado | Media |
| Clínica | Infiltración y sigilo | Media-alta |
| Datacenter | Infiltración avanzada | Alta |

**Tiempo estimado total:** 75-95 minutos.

## 4.4 Controles

El personaje podrá desplazarse libremente por el escenario utilizando teclado y realizará las interacciones mediante teclado y mouse.

| Acción | PC |
| :--- | :--- |
| Moverse | WASD / Flechas |
| Mirar | Mouse |
| Interactuar | E / Click izquierdo |
| Abrir herramientas | Tab / Click en icono |
| Ejecutar | Enter / Click |
| Pausa | Escape |

**Accesibilidad:** Subtítulos y recordatorios en pantalla.

## 4.5 Bocetos

A continuación se presentan wireframes conceptuales de los elementos visuales principales:

### 4.5.1 Menú Principal
Fondo con animación de espectro de frecuencia y nodos de red. Opciones en formato terminal:
```
> JUEGO NUEVO
> CONTINUAR
> OPCIONES
> GLOSARIO
> CRÉDITOS
> SALIR
```

### 4.5.2 Mapa de Niveles
Vista aérea de una ciudad con edificios temáticos que representan cada nivel. Los niveles completados aparecen en verde, disponibles en azul y bloqueados en gris. Conexiones entre niveles que indican la progresión.

![mapa](./mapa-niveles.png)

### 4.5.3 HUD (Interfaz durante el juego)
- **Superior izquierdo:** Objetivo de misión (texto)
- **Inferior central:** Barra de herramientas (slots: dispositivo móvil + herramientas del nivel)
- **Superior derecho:** Minimapa con NPCs y puntos de interés
- **Inferior derecho:** Indicador de sigilo (verde/amarillo/rojo) y estado
- **Centro:** Retroalimentación (pop-ups de éxito/fracaso)

### 4.5.4 Nivel Parking
Vista en tercera persona del estacionamiento con vehículos, NPCs, pilares y zonas de sombra. El jugador aparece como un personaje con mochila y un dispositivo en la misma.

### 4.5.5 Dispositivo Móvil
Pantalla táctil simulada. Secciones: 
- Misión (objetivos con checkboxes)
- Pistas (3 niveles) 
- Escáner (credenciales, código de barras, patentes)
- Cámara (visor con botón de captura)

### 4.5.6 Dispositivo SDR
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
- Conceptos aprendidos (lista)
- Logros desbloqueados (si corresponde)
- Botones: "Siguiente nivel" y "Reintentar"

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

## 5.3 Temas de Investigación

Durante el desarrollo se investigarán los siguientes temas técnicos:

| Tema | Motivo |
| :--- | :--- |
| LibGDX | Motor principal (framework) del juego |
| Scene2D | Interfaz de usuario |
| SQLite | Base de datos persistente |
| JDBC | Conexión Java-SQLite |
| IA para assets | Generación de gráficos |
| Pixel art | Estilo visual |
| Sistemas de diálogo | Narrativa e interacción |
| Diseño de niveles | Experiencia de juego |
| Git | Control de versiones |
| Sonido y música | Inmersión |
| Gestión de dependencias | Reproducibilidad |
| CI/CD | Automatización |
| Documentación técnica | Mantenibilidad |

## 5.4 Control de Versiones

**Git + GitHub** con flujo Git Flow simplificado:
- `main`: versiones estables
- `develop`: integración continua
- `feature/*`: nuevas funcionalidades
- `hotfix/*`: correcciones urgentes

**Conventional Commits:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`.

**Estructura del repositorio:**
```
/noClick
├── .gitignore
├── README.md
├── LICENSE
├── build.gradle
├── /src
│   ├── /main
│   │   ├── /java
│   │   └── /resources
│   └── /test
├── /docs
└── /assets
```

## 5.5 Gestión con Notion

**Estructura:** Dashboard, Roadmap, Sprint actual, Backlog, Documentación técnica, Diseño, Notas de investigación, Pruebas.

**Estados de tareas:** Backlog → Priorizada → En progreso → En revisión → Completada → Bloqueada.

---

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
| PLC y Modbus | Control industrial |
| Exfiltración | Extracción de datos |

En futuras versiones podría utilizarse una distribución GNU/Linux real ejecutándose dentro del juego para aumentar el nivel de inmersión.

---

# 8. Conclusión

**noClick** propone un enfoque innovador para el aprendizaje de ciberseguridad mediante un videojuego que combina entretenimiento y rigor técnico. El proyecto integra las cuatro materias del ciclo lectivo y promueve la investigación autónoma de herramientas y tecnologías.

El PMV (Nivel 1: Parking) valida el concepto con mecánicas simples pero técnicamente precisas. El alcance deseable expande la experiencia con cuatro niveles adicionales que cubren desde ataques WiFi hasta infiltraciones físicas en entornos de alta seguridad.

La inspiración en **Darknet Diaries** asegura que cada nivel esté anclado en historias reales, haciendo el aprendizaje contextualizado y memorable. La planificación detallada en etapas, con herramientas como Git, GitHub y Notion, garantiza un desarrollo ordenado y documentado.

El resultado esperado es un videojuego educativo funcional, entretenido y riguroso, que permita a los jugadores desarrollar una forma de pensar basada en el análisis, la observación y la resolución de problemas en ciberseguridad.

---

# 9. Aprobación

**Firma:** _________________________

**Aclaración:** _________________________

**Fecha:** _________________________