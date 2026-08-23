<a id="inicio"></a>
# Fundamentos de Gazebo

> Antes de crear robots conviene entender qué está simulando Gazebo, qué procesos participan y cómo se relacionan física, renderizado, sensores, comunicación y tiempo.

## 📌 Ficha rápida
| Campo | Información |
|---|---|
| Nivel | Básico → Intermedio |
| Requisitos | [Instalación](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Instalacion) |
| Conceptos | arquitectura, world, model, link, joint, collision, visual, sensor, tiempo, física, GUI, Transport |

<a id="antes-de-leer"></a>
## 🧭 Antes de leer esta página

**Conocimientos previos:** Instalación completada y nociones básicas de cuerpos rígidos y sistemas de coordenadas.

Antes de continuar conviene tener claras estas ideas:

- No se necesita ROS 2 para entender Gazebo Classic: primero se estudia el simulador por sí mismo.
- Visualización, física y sensores son capas relacionadas pero distintas.
- El tiempo simulado es una variable del experimento, no simplemente el reloj del ordenador.

La hoja pertenece a **arquitectura y semántica de la simulación** y su objetivo es construir un modelo mental de world, entidades, física, tiempo, sensores, renderizado y procesos antes de programar.

<a id="indice"></a>
## 📑 Índice maestro

1. [Arquitectura de Gazebo Classic](#apartado-1-arquitectura)
   - 1.1. [Arquitectura general](#1-arquitectura-general)
   - 1.2. [Servidor y cliente](#4-servidor-y-cliente)
   - 1.3. [Gazebo Transport](#7-gazebo-transport)
   - 1.4. [Interfaz gráfica y ejecución headless](#8-interfaz-grafica-y-ejecucion-headless)
2. [Jerarquía y capas de una simulación](#apartado-2-entidades)
   - 2.1. [Jerarquía de una simulación](#2-jerarquia-de-una-simulacion)
   - 2.2. [Física, renderizado y sensores](#3-fisica-renderizado-y-sensores)
3. [Tiempo, física y ciclo de simulación](#apartado-3-tiempo-fisica)
   - 3.1. [Tiempo de simulación](#5-tiempo-de-simulacion)
   - 3.2. [Motores físicos](#6-motores-fisicos)
   - 3.3. [Ciclo de simulación y solver físico](#10-ciclo-simulacion)
4. [Logging, determinismo y reproducibilidad](#apartado-4-reproducibilidad)
   - 4.1. [Logging, playback y reproducibilidad](#9-logging-playback-y-reproducibilidad)
   - 4.2. [Determinismo, estabilidad y reproducibilidad](#11-determinismo)

<a id="mapa-mental-general"></a>
## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    WORLD["World"]
    MODEL["Model"]
    LINK["Link"]
    JOINT["Joint"]
    PHYS["Física"]
    SENS["Sensores"]
    GUI["Render / GUI"]
    TIME["Tiempo simulado"]
    WORLD --> MODEL
    MODEL --> LINK
    MODEL --> JOINT
    WORLD --> PHYS
    LINK --> SENS
    PHYS --> TIME
    WORLD --> GUI
```

<a id="apartado-1-arquitectura"></a>
# 1. Arquitectura de Gazebo Classic

### 📚 Bibliografía del apartado

- [Gazebo Classic — Architecture](https://classic.gazebosim.org/tutorials?cat=get_started&tut=architecture)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)
- [Gazebo Classic — Physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Arquitectura de Gazebo Classic"] --> B["Concepto del simulador"]
    B --> C["Estado y dinámica"]
    C --> D["Comportamiento observable"]
```

<a id="1-arquitectura-general"></a>
## 1.1. Arquitectura general

Gazebo Classic separa responsabilidades: el servidor mantiene la simulación, la física y la generación de sensores; el cliente ofrece una interfaz gráfica; y la biblioteca de comunicación permite intercambiar mensajes entre procesos. Esto explica por qué una simulación puede ejecutarse sin ventana gráfica y por qué un plugin puede actuar sobre el mundo aunque `gzclient` no esté abierto.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Arquitectura general"] --> B["Concepto del simulador"]
    B --> C["Estado y dinámica"]
    C --> D["Comportamiento observable"]
```

```mermaid
flowchart LR
    MASTER["Gazebo master"] --> SERVER["gzserver"]
    MASTER --> CLIENT["gzclient"]
    SERVER --> PH["Physics"]
    SERVER --> SEN["Sensors"]
    SERVER --> PL["Plugins"]
    CLIENT --> GUI["GUI / render"]
    SERVER <--> TR["Gazebo Transport"]
    CLIENT <--> TR
```

`gazebo` es un lanzador cómodo que normalmente inicia `gzserver` y `gzclient`. Ejecutarlos por separado ayuda a entender la arquitectura y es útil en servidores o pruebas automáticas.

<a id="4-servidor-y-cliente"></a>
## 1.2. Servidor y cliente

Este subapartado desarrolla **Servidor y cliente** dentro del marco de arquitectura y semántica de la simulación. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Servidor y cliente"] --> B["Concepto del simulador"]
    B --> C["Estado y dinámica"]
    C --> D["Comportamiento observable"]
```

```bash
# Solo simulación
gzserver --verbose

# Interfaz gráfica que se conecta al servidor
gzclient --verbose
```

Ejecutar solo `gzserver` se denomina habitualmente **headless**. Es la forma preferida para benchmarks, CI, simulaciones remotas o ejecuciones masivas cuando no se necesita visualizar continuamente.

<a id="7-gazebo-transport"></a>
## 1.3. Gazebo Transport

Gazebo Classic posee su propio sistema de comunicación, independiente de ROS 2. Utiliza un master para descubrimiento y un modelo publish/subscribe para temas internos.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Gazebo Transport"] --> B["Concepto del simulador"]
    B --> C["Estado y dinámica"]
    C --> D["Comportamiento observable"]
```

Comandos útiles:

```bash
gz topic -l
gz topic -i <topic>
gz topic -e <topic>
```

La existencia de Gazebo Transport es importante porque `gazebo_ros_pkgs` **no convierte Gazebo en ROS**: añade una capa de integración. La hoja [Comunicación Gazebo Classic ↔ ROS 2](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Comunicacion-Gazebo-ROS2) profundiza en esta frontera.

<a id="8-interfaz-grafica-y-ejecucion-headless"></a>
## 1.4. Interfaz gráfica y ejecución headless

La GUI es útil para inspección, pero no debe ser la fuente oficial de configuración cuando una acción puede describirse de forma reproducible.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Interfaz gráfica y ejecución headless"] --> B["Concepto del simulador"]
    B --> C["Estado y dinámica"]
    C --> D["Comportamiento observable"]
```

Se utilizará para:

- pausar, reanudar y avanzar por pasos;
- seleccionar entidades y consultar propiedades;
- insertar modelos durante exploración;
- mostrar colisiones, joints, centros de masa u otras ayudas;
- capturar imágenes y vídeos;
- mencionar Model Editor / Building Editor como herramientas auxiliares.

Los mundos, robots y escenarios oficiales deben quedar descritos mediante archivos y scripts versionables.

### 💡 Ideas importantes

- El apartado **Arquitectura de Gazebo Classic** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Arquitectura general**, **Servidor y cliente**, **Gazebo Transport**, **Interfaz gráfica y ejecución headless**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Arquitectura de Gazebo Classic** conecta Arquitectura general, Servidor y cliente, Gazebo Transport, Interfaz gráfica y ejecución headless. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-2-entidades"></a>
# 2. Jerarquía y capas de una simulación

### 📚 Bibliografía del apartado

- [Gazebo Classic — Architecture](https://classic.gazebosim.org/tutorials?cat=get_started&tut=architecture)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)
- [Gazebo Classic — Physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Jerarquía y capas de una simulación"] --> B["Concepto del simulador"]
    B --> C["Estado y dinámica"]
    C --> D["Comportamiento observable"]
```

<a id="2-jerarquia-de-una-simulacion"></a>
## 2.1. Jerarquía de una simulación

La unidad superior es el **world**. Dentro se encuentran modelos, luces, actores, plugins y la configuración física. Un **model** representa un robot, objeto o estructura. Un modelo contiene **links** unidos mediante **joints**.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Jerarquía de una simulación"] --> B["Concepto del simulador"]
    B --> C["Estado y dinámica"]
    C --> D["Comportamiento observable"]
```

| Elemento | Idea intuitiva | Ejemplo |
|---|---|---|
| World | escenario completo | almacén, laboratorio, pista |
| Model | objeto compuesto | robot móvil, mesa, persona |
| Link | sólido rígido | chasis, rueda, brazo |
| Joint | relación cinemática entre links | eje de rueda, codo |
| Collision | geometría usada por física | caja simplificada del chasis |
| Visual | geometría usada para dibujar | mesh detallada |
| Sensor | generador de medidas simuladas | cámara, IMU, LiDAR |
| Plugin | código cargado dinámicamente | control, estado, comportamiento |

Una distinción crítica es que **visual y collision no tienen que coincidir**. Un robot puede tener una malla visual compleja y una colisión formada por primitivas simples. Esto reduce el coste de la física y evita contactos inestables.

<a id="3-fisica-renderizado-y-sensores"></a>
## 2.2. Física, renderizado y sensores

La física decide posiciones, contactos y velocidades a partir de masas, inercias, restricciones y fuerzas. El renderizado convierte la escena en píxeles. Los sensores consumen el estado físico y/o la escena renderizada para producir mediciones.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Física, renderizado y sensores"] --> B["Concepto del simulador"]
    B --> C["Estado y dinámica"]
    C --> D["Comportamiento observable"]
```

Ejemplos:

- una cámara necesita renderizar la escena;
- una IMU utiliza el movimiento del modelo y un modelo de ruido;
- un sensor de contacto depende de las colisiones físicas;
- cambiar solo el `visual` no cambia cómo colisiona el robot;
- mover una entidad mediante una operación de estado puede evitar la dinámica que aparecería si se aplicara una fuerza.

### 💡 Ideas importantes

- El apartado **Jerarquía y capas de una simulación** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Jerarquía de una simulación**, **Física, renderizado y sensores**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Jerarquía y capas de una simulación** conecta Jerarquía de una simulación, Física, renderizado y sensores. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-3-tiempo-fisica"></a>
# 3. Tiempo, física y ciclo de simulación

### 📚 Bibliografía del apartado

- [Gazebo Classic — Architecture](https://classic.gazebosim.org/tutorials?cat=get_started&tut=architecture)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)
- [Gazebo Classic — Physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Tiempo, física y ciclo de simulación"] --> B["Concepto del simulador"]
    B --> C["Estado y dinámica"]
    C --> D["Comportamiento observable"]
```

<a id="5-tiempo-de-simulacion"></a>
## 3.1. Tiempo de simulación

El tiempo de Gazebo no tiene por qué avanzar a la misma velocidad que el reloj real.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Tiempo de simulación"] --> B["Concepto del simulador"]
    B --> C["Estado y dinámica"]
    C --> D["Comportamiento observable"]
```

- **simulation time**: tiempo interno del mundo;
- **wall time**: tiempo real transcurrido;
- **real-time factor (RTF)**: cociente aproximado entre ambos;
- **step size**: incremento temporal de cada paso físico;
- **update rate**: frecuencia objetivo de actualización.

```math
RTF \approx \frac{\Delta t_{sim}}{\Delta t_{real}}
```

Un RTF de `1` significa tiempo real. Menor que `1` significa que la simulación va más lenta. Mayor que `1` significa que avanza más deprisa que el reloj real.

Con ROS 2, `/clock` puede transportar el tiempo simulado y los nodos deben activar `use_sim_time` cuando se pretenda sincronizar algoritmos con Gazebo.

> **Idea clave:** frecuencia de sensor, frecuencia de ROS y step físico son conceptos distintos. Configurarlos sin entender el reloj puede producir datos irregulares o controladores inestables.

<a id="6-motores-fisicos"></a>
## 3.2. Motores físicos

Gazebo Classic puede trabajar con varios backends. En esta wiki se prioriza **ODE**, porque es el motor habitual del entorno de referencia. Bullet, DART y Simbody se presentan como alternativas con diferencias en solvers, contactos, restricciones y prestaciones.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Motores físicos"] --> B["Concepto del simulador"]
    B --> C["Estado y dinámica"]
    C --> D["Comportamiento observable"]
```

Los parámetros que más afectan a estabilidad suelen ser:

- `max_step_size`;
- `real_time_update_rate`;
- iteraciones y parámetros del solver;
- ERP/CFM en restricciones;
- masas e inercias;
- fricción y restitución;
- geometrías de colisión;
- relaciones extremas de masa entre links conectados.

> [!NOTE]
> TODO — Imagen: comparación visual de un mismo robot estable frente a uno con inercia irreal o collision mal configurada.

<a id="10-ciclo-simulacion"></a>
## 3.3. Ciclo de simulación y solver físico

Una simulación de cuerpos rígidos avanza mediante pasos discretos. En cada paso, Gazebo debe actualizar fuerzas, restricciones, contactos y estados antes de producir el siguiente estado del mundo. Conceptualmente puede imaginarse:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Ciclo de simulación y solver físico"] --> B["Concepto del simulador"]
    B --> C["Estado y dinámica"]
    C --> D["Comportamiento observable"]
```

```text
estado en t
   ↓
eventos / plugins / comandos
   ↓
fuerzas y restricciones
   ↓
detección de colisiones y contactos
   ↓
solver físico
   ↓
integración temporal
   ↓
estado en t + Δt
   ↓
sensores / render / publicación
```

El orden interno exacto depende de componentes del simulador, pero este modelo mental evita un error frecuente: pensar que “cada callback” es independiente de la física. Un plugin que aplica una fuerza en cada actualización está modificando las entradas del solver; un plugin que impone directamente una pose está modificando el estado de una forma muy diferente.

### 3.3.1. Paso de integración

El `max_step_size` define la escala temporal máxima de cada iteración física. Reducirlo puede mejorar la resolución temporal de contactos o sistemas rápidos, pero aumenta el coste computacional. Aumentarlo reduce el número de iteraciones y puede introducir errores o inestabilidad.

No debe confundirse con la frecuencia de un sensor. La física puede ejecutarse a una frecuencia muy superior a una cámara o a un publicador ROS.

### 3.3.2. Restricciones y contactos

Los joints y los contactos introducen restricciones. El solver busca un estado que satisfaga, aproximadamente y dentro de las tolerancias numéricas, la dinámica y esas restricciones. Por eso una mala inercia, penetraciones iniciales o parámetros de contacto extremos pueden provocar vibraciones aunque las ecuaciones conceptuales del robot sean correctas.

### 💡 Ideas importantes

- El apartado **Tiempo, física y ciclo de simulación** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Tiempo de simulación**, **Motores físicos**, **Ciclo de simulación y solver físico**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Tiempo, física y ciclo de simulación** conecta Tiempo de simulación, Motores físicos, Ciclo de simulación y solver físico. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-4-reproducibilidad"></a>
# 4. Logging, determinismo y reproducibilidad

### 📚 Bibliografía del apartado

- [Gazebo Classic — Architecture](https://classic.gazebosim.org/tutorials?cat=get_started&tut=architecture)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)
- [Gazebo Classic — Physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Logging, determinismo y reproducibilidad"] --> B["Concepto del simulador"]
    B --> C["Estado y dinámica"]
    C --> D["Comportamiento observable"]
```

<a id="9-logging-playback-y-reproducibilidad"></a>
## 4.1. Logging, playback y reproducibilidad

Gazebo Classic dispone de herramientas de logging y playback que permiten registrar el estado del mundo y reproducir ejecuciones. Son útiles para depuración, comparación de algoritmos y demostraciones.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Logging, playback y reproducibilidad"] --> B["Concepto del simulador"]
    B --> C["Estado y dinámica"]
    C --> D["Comportamiento observable"]
```

La reproducibilidad no depende solo del archivo `.world`: también intervienen versión de Gazebo, motor físico, timestep, condiciones iniciales, orden de plugins y fuentes aleatorias usadas por ruido o scripts.

Cuando un sensor utiliza ruido pseudoaleatorio, documentar la semilla —si la API concreta permite fijarla— ayuda a repetir experimentos.

> [!NOTE]
> TODO — Código: ejemplo mínimo que ejecute un mundo headless, registre una secuencia y reproduzca el resultado.

<a id="11-determinismo"></a>
## 4.2. Determinismo, estabilidad y reproducibilidad

Dos ejecuciones pueden divergir aunque partan del mismo `.world`. Entre las causas están:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Determinismo, estabilidad y reproducibilidad"] --> B["Concepto del simulador"]
    B --> C["Estado y dinámica"]
    C --> D["Comportamiento observable"]
```

- diferentes versiones de Gazebo o bibliotecas físicas;
- distinta frecuencia de CPU y planificación de hilos;
- sensores o plugins con aleatoriedad;
- orden de llegada de mensajes externos;
- condiciones iniciales ligeramente diferentes;
- contactos sensibles a pequeñas perturbaciones;
- uso de tiempo de pared dentro de un plugin.

Por eso “repetible” no debe significar necesariamente “bit a bit idéntico”. Para muchas prácticas será suficiente definir condiciones iniciales, semillas cuando sea posible, versiones, timestep y criterios de tolerancia.

### 4.2.1. Física correcta frente a simulación útil

Ningún simulador es la realidad. El objetivo es seleccionar un modelo con fidelidad suficiente para la pregunta que se quiere responder. Una colisión simplificada puede ser mejor que una malla exacta si permite una simulación estable sin alterar la dinámica relevante. Del mismo modo, un sensor ideal puede ser útil para depurar un algoritmo antes de añadir un modelo de ruido.

### 4.2.2. Separación de responsabilidades

Conviene preguntar siempre qué capa produce un efecto:

| Observación | Capa probable |
|---|---|
| objeto atraviesa otro | collision / física |
| robot se ve desplazado pero colisiona bien | visual / pose visual |
| imagen de cámara es negra | render / sensor / plugin |
| ROS no recibe datos | integración ROS / QoS / namespace |
| mundo va lento | física, sensores, render o plugins |
| TF parece correcto pero entidad no existe | ROS no equivale a world de Gazebo |

Esta forma de razonar será reutilizada en todas las hojas posteriores.

> [!NOTE]
> TODO — Vídeo: comparar una misma escena con `gzclient` abierto/cerrado y mostrar que la física puede continuar en `gzserver`.

### 💡 Ideas importantes

- El apartado **Logging, determinismo y reproducibilidad** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Logging, playback y reproducibilidad**, **Determinismo, estabilidad y reproducibilidad**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Logging, determinismo y reproducibilidad** conecta Logging, playback y reproducibilidad, Determinismo, estabilidad y reproducibilidad. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


## 📚 Bibliografía general de la hoja

- [Gazebo Classic — Architecture](https://classic.gazebosim.org/tutorials?cat=get_started&tut=architecture)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)
- [Gazebo Classic — Physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)

## ➡️ Siguiente lectura recomendada

Continúa con **[URDF, Xacro y SDF](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Descripcion-de-modelos-URDF-Xacro-y-SDF)**. La secuencia está diseñada para que los conceptos de esta hoja se utilicen inmediatamente en la siguiente.

---
[⬅️ Instalación](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Instalacion) · [🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki) · [➡️ URDF, Xacro y SDF](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Descripcion-de-modelos-URDF-Xacro-y-SDF)
