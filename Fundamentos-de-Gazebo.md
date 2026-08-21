<a id="inicio"></a>
# Fundamentos de Gazebo

> Antes de crear robots conviene entender qué está simulando Gazebo, qué procesos participan y cómo se relacionan física, renderizado, sensores, comunicación y tiempo.

## 📌 Ficha rápida
| Campo | Información |
|---|---|
| Nivel | Básico → Intermedio |
| Requisitos | [Instalación](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Instalacion) |
| Conceptos | arquitectura, world, model, link, joint, collision, visual, sensor, tiempo, física, GUI, Transport |

<a id="indice"></a>
## 📑 Índice
1. [Arquitectura general](#1-arquitectura-general)
2. [Jerarquía de una simulación](#2-jerarquia-de-una-simulacion)
3. [Física, renderizado y sensores](#3-fisica-renderizado-y-sensores)
4. [Servidor y cliente](#4-servidor-y-cliente)
5. [Tiempo de simulación](#5-tiempo-de-simulacion)
6. [Motores físicos](#6-motores-fisicos)
7. [Gazebo Transport](#7-gazebo-transport)
8. [Interfaz gráfica y ejecución headless](#8-interfaz-grafica-y-ejecucion-headless)
9. [Logging, playback y reproducibilidad](#9-logging-playback-y-reproducibilidad)

<a id="1-arquitectura-general"></a>
# 1. Arquitectura general

Gazebo Classic separa responsabilidades: el servidor mantiene la simulación, la física y la generación de sensores; el cliente ofrece una interfaz gráfica; y la biblioteca de comunicación permite intercambiar mensajes entre procesos. Esto explica por qué una simulación puede ejecutarse sin ventana gráfica y por qué un plugin puede actuar sobre el mundo aunque `gzclient` no esté abierto.

```mermaid
flowchart LR
    MASTER[Gazebo master] --> SERVER[gzserver]
    MASTER --> CLIENT[gzclient]
    SERVER --> PH[Physics]
    SERVER --> SEN[Sensors]
    SERVER --> PL[Plugins]
    CLIENT --> GUI[GUI / render]
    SERVER <--> TR[Gazebo Transport]
    CLIENT <--> TR
```

`gazebo` es un lanzador cómodo que normalmente inicia `gzserver` y `gzclient`. Ejecutarlos por separado ayuda a entender la arquitectura y es útil en servidores o pruebas automáticas.

<a id="2-jerarquia-de-una-simulacion"></a>
# 2. Jerarquía de una simulación

La unidad superior es el **world**. Dentro se encuentran modelos, luces, actores, plugins y la configuración física. Un **model** representa un robot, objeto o estructura. Un modelo contiene **links** unidos mediante **joints**.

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
# 3. Física, renderizado y sensores

La física decide posiciones, contactos y velocidades a partir de masas, inercias, restricciones y fuerzas. El renderizado convierte la escena en píxeles. Los sensores consumen el estado físico y/o la escena renderizada para producir mediciones.

Ejemplos:

- una cámara necesita renderizar la escena;
- una IMU utiliza el movimiento del modelo y un modelo de ruido;
- un sensor de contacto depende de las colisiones físicas;
- cambiar solo el `visual` no cambia cómo colisiona el robot;
- mover una entidad mediante una operación de estado puede evitar la dinámica que aparecería si se aplicara una fuerza.

<a id="4-servidor-y-cliente"></a>
# 4. Servidor y cliente

```bash
# Solo simulación
gzserver --verbose

# Interfaz gráfica que se conecta al servidor
gzclient --verbose
```

Ejecutar solo `gzserver` se denomina habitualmente **headless**. Es la forma preferida para benchmarks, CI, simulaciones remotas o ejecuciones masivas cuando no se necesita visualizar continuamente.

<a id="5-tiempo-de-simulacion"></a>
# 5. Tiempo de simulación

El tiempo de Gazebo no tiene por qué avanzar a la misma velocidad que el reloj real.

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
# 6. Motores físicos

Gazebo Classic puede trabajar con varios backends. En esta wiki se prioriza **ODE**, porque es el motor habitual del entorno de referencia. Bullet, DART y Simbody se presentan como alternativas con diferencias en solvers, contactos, restricciones y prestaciones.

Los parámetros que más afectan a estabilidad suelen ser:

- `max_step_size`;
- `real_time_update_rate`;
- iteraciones y parámetros del solver;
- ERP/CFM en restricciones;
- masas e inercias;
- fricción y restitución;
- geometrías de colisión;
- relaciones extremas de masa entre links conectados.

> **🖼️ Imagen pendiente:** comparación visual de un mismo robot estable frente a uno con inercia irreal o collision mal configurada.

<a id="7-gazebo-transport"></a>
# 7. Gazebo Transport

Gazebo Classic posee su propio sistema de comunicación, independiente de ROS 2. Utiliza un master para descubrimiento y un modelo publish/subscribe para temas internos.

Comandos útiles:

```bash
gz topic -l
gz topic -i <topic>
gz topic -e <topic>
```

La existencia de Gazebo Transport es importante porque `gazebo_ros_pkgs` **no convierte Gazebo en ROS**: añade una capa de integración. La hoja [Comunicación Gazebo Classic ↔ ROS 2](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Comunicacion-Gazebo-ROS2) profundiza en esta frontera.

<a id="8-interfaz-grafica-y-ejecucion-headless"></a>
# 8. Interfaz gráfica y ejecución headless

La GUI es útil para inspección, pero no debe ser la fuente oficial de configuración cuando una acción puede describirse de forma reproducible.

Se utilizará para:

- pausar, reanudar y avanzar por pasos;
- seleccionar entidades y consultar propiedades;
- insertar modelos durante exploración;
- mostrar colisiones, joints, centros de masa u otras ayudas;
- capturar imágenes y vídeos;
- mencionar Model Editor / Building Editor como herramientas auxiliares.

Los mundos, robots y escenarios oficiales deben quedar descritos mediante archivos y scripts versionables.

<a id="9-logging-playback-y-reproducibilidad"></a>
# 9. Logging, playback y reproducibilidad

Gazebo Classic dispone de herramientas de logging y playback que permiten registrar el estado del mundo y reproducir ejecuciones. Son útiles para depuración, comparación de algoritmos y demostraciones.

La reproducibilidad no depende solo del archivo `.world`: también intervienen versión de Gazebo, motor físico, timestep, condiciones iniciales, orden de plugins y fuentes aleatorias usadas por ruido o scripts.

Cuando un sensor utiliza ruido pseudoaleatorio, documentar la semilla —si la API concreta permite fijarla— ayuda a repetir experimentos.

> **💻 Código completo pendiente:** ejemplo mínimo que ejecute un mundo headless, registre una secuencia y reproduzca el resultado.

## Bibliografía y enlaces de interés

- [Gazebo Architecture](https://classic.gazebosim.org/tutorials?cat=get_started&tut=architecture) — arquitectura oficial de Gazebo Classic.
- [Gazebo Quick Start](https://classic.gazebosim.org/tutorials?cat=get_started&tut=quick_start) — separación `gzserver` / `gzclient`.
- [Gazebo Transport tutorials](https://classic.gazebosim.org/tutorials?cat=transport) — comunicación interna.
- [Physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics) — parámetros y motores físicos.
- [Guided tutorials](https://classic.gazebosim.org/tutorials?cat=guided_i) — GUI, logging, modelos y sensores.

---
[⬅️ Instalación](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Instalacion) · [🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki) · [➡️ URDF, Xacro y SDF](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Descripcion-de-modelos-URDF-Xacro-y-SDF)
