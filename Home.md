# 🌍 Gazebo Classic

> Simulación robótica con **Gazebo Classic 11.10.2**, **ROS 2 Iron** y **Ubuntu 22.04.5 LTS**: desde la estructura interna del simulador y la descripción de robots hasta plugins, actuación, sensores, mundos y futuras prácticas reproducibles.

Esta subwiki organiza Gazebo como una disciplina de simulación, no como una colección de comandos. La primera fase desarrolla la **teoría completa**; el código extenso, las capturas, los vídeos y los experimentos se incorporarán en una segunda fase mediante los TODO definidos en cada hoja.

> [!IMPORTANT]
> **Entorno canónico histórico.** Gazebo Classic 11 y ROS 2 Iron están fuera de soporte. Se documentan porque constituyen el stack reproducible del repositorio. Gazebo moderno se introduce solo como contexto; la migración detallada se estudiará en el futuro.

## 🎯 Qué encontrarás

La wiki está organizada en seis bloques conceptuales que coinciden con el Sidebar:

- **Gazebo Classic:** instalación y arquitectura del simulador.
- **Modelos:** URDF, Xacro, SDF y ciclo de vida de entidades.
- **Comunicación y plugins:** frontera Gazebo–ROS 2 y extensibilidad C++.
- **Estado y actuación:** qué sabe el simulador y cómo modificar físicamente o cinemáticamente una entidad.
- **Sensores:** teoría general de medida y su implementación dentro de Gazebo.
- **Mundos y proyectos:** construcción de escenarios, prácticas y futuro Proyecto Final.

> [!NOTE]
> TODO — Imagen: sustituir este bloque por una captura real del futuro robot didáctico en Gazebo y RViz2, con modelo, sensores y escenario visibles.

---

## 🧭 Explorar la wiki

### Gazebo Classic

| Hoja | Qué encontrarás | Nivel | Enlace |
|---|---|---:|---|
| 🧰 Instalación | Stack canónico, versiones, paquetes, variables, comprobaciones y diagnóstico | Básico | [Abrir](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Instalacion) |
| 🧠 Fundamentos de Gazebo | Arquitectura, world/model/link/joint, física, render, tiempo, Transport y reproducibilidad | Básico → Intermedio | [Abrir](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Fundamentos-de-Gazebo) |

### Modelos

| Hoja | Qué encontrarás | Nivel | Enlace |
|---|---|---:|---|
| 🧩 URDF · Xacro · SDF | Geometría, inercia, joints, frames, Xacro, SDFormat 1.7 y validación | Básico → Avanzado | [Abrir](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Descripcion-de-modelos-URDF-Xacro-y-SDF) |
| 🚀 Generación de modelos | Spawn, `GazeboRosFactory`, identidad, multi-robot, estado y ciclo de vida | Intermedio | [Abrir](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Generacion-y-ciclo-de-vida-de-modelos) |

### Comunicación y plugins

| Hoja | Qué encontrarás | Nivel | Enlace |
|---|---|---:|---|
| 🔁 Gazebo ↔ ROS 2 | Gazebo Transport, `gazebo_ros_pkgs`, nodos embebidos, tiempo, QoS, TF y namespaces | Intermedio → Avanzado | [Abrir](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Comunicacion-Gazebo-ROS2) |
| 🔌 Plugins | Model/World/Sensor/System/GUI plugins, lifecycle, eventos, concurrencia y pruebas | Intermedio → Avanzado | [Abrir](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Plugins-de-Gazebo) |

### Estado y actuación

| Hoja | Qué encontrarás | Nivel | Enlace |
|---|---|---:|---|
| 📡 Estado y telemetría | Ground truth, pose, twist, joints, esfuerzos, frames, muestreo y ROS 2 | Intermedio | [Abrir](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Estado-y-telemetria) |
| ⚙️ Actuadores | Pose/velocidad impuestas, fuerzas, torques, wrenches, joints y estabilidad | Intermedio → Avanzado | [Abrir](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Actuadores) |

### Sensores

| Hoja | Qué encontrarás | Nivel | Enlace |
|---|---|---:|---|
| 📘 Explicación de sensores | Modelo de medida, ruido, bias, muestreo, cámara, LiDAR, IMU, GNSS y fuerza-par | Básico → Avanzado | [Abrir](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Explicacion-de-sensores) |
| 📷 Sensores en Gazebo | `<sensor>` SDF, plugins ROS, cámara, LiDAR, IMU, GNSS, contacto y validación | Intermedio → Avanzado | [Abrir](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Sensores-en-Gazebo) |

### Mundos y proyectos

| Hoja | Qué encontrarás | Nivel | Enlace |
|---|---|---:|---|
| 🌍 Entornos y mundos | World SDF, física, recursos, actors, generación procedural, logging y rendimiento | Intermedio → Avanzado | [Abrir](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Entornos-y-mundos) |
| 🧪 Proyectos y prácticas | Plan de la futura fase práctica, robot didáctico, evidencias y criterios del Proyecto Final | Integración | [Abrir](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Proyectos-y-practicas) |

---

## 🧠 Mapa global de conocimiento

```mermaid
flowchart LR
    I["Instalación"] --> F["Fundamentos"]
    F --> M["URDF · Xacro · SDF"]
    M --> G["Generación de modelos"]
    G --> C["Gazebo ↔ ROS 2"]
    C --> P["Plugins"]
    P --> E["Estado y telemetría"]
    E --> A["Actuadores"]
    E --> ST["Explicación de sensores"]
    ST --> SG["Sensores en Gazebo"]
    A --> W["Entornos y mundos"]
    SG --> W
    W --> PR["Proyectos y prácticas"]
    PR --> PF["Proyecto Final futuro"]

    click I "https://github.com/IvanCS-Chenfu/Gazebo/wiki/Instalacion"
    click F "https://github.com/IvanCS-Chenfu/Gazebo/wiki/Fundamentos-de-Gazebo"
    click M "https://github.com/IvanCS-Chenfu/Gazebo/wiki/Descripcion-de-modelos-URDF-Xacro-y-SDF"
    click G "https://github.com/IvanCS-Chenfu/Gazebo/wiki/Generacion-y-ciclo-de-vida-de-modelos"
    click C "https://github.com/IvanCS-Chenfu/Gazebo/wiki/Comunicacion-Gazebo-ROS2"
    click P "https://github.com/IvanCS-Chenfu/Gazebo/wiki/Plugins-de-Gazebo"
    click E "https://github.com/IvanCS-Chenfu/Gazebo/wiki/Estado-y-telemetria"
    click A "https://github.com/IvanCS-Chenfu/Gazebo/wiki/Actuadores"
    click ST "https://github.com/IvanCS-Chenfu/Gazebo/wiki/Explicacion-de-sensores"
    click SG "https://github.com/IvanCS-Chenfu/Gazebo/wiki/Sensores-en-Gazebo"
    click W "https://github.com/IvanCS-Chenfu/Gazebo/wiki/Entornos-y-mundos"
    click PR "https://github.com/IvanCS-Chenfu/Gazebo/wiki/Proyectos-y-practicas"
```

---

## 📚 Cómo recorrerla

La ruta recomendada para una primera lectura es exactamente la del mapa:

1. **Instalación** — fijar qué versiones y componentes se están utilizando.
2. **Fundamentos** — comprender primero qué simula Gazebo.
3. **URDF · Xacro · SDF** — aprender a representar un sistema físico.
4. **Generación de modelos** — convertir la descripción en una entidad viva.
5. **Gazebo ↔ ROS 2** — entender la frontera de comunicación.
6. **Plugins** — extender el simulador desde C++.
7. **Estado y telemetría** — observar ground truth y propiedades.
8. **Actuadores** — modificar el sistema de forma cinemática o dinámica.
9. **Explicación de sensores** — estudiar qué significa realmente medir.
10. **Sensores en Gazebo** — trasladar esa teoría al simulador.
11. **Entornos y mundos** — construir el experimento completo.
12. **Proyectos y prácticas** — planificar la futura capa de implementación.

No es obligatorio leer linealmente cuando se usa la Wiki como referencia, pero las hojas posteriores asumen conceptos introducidos en las anteriores.

---

## 🧪 Proyecto Final

El Proyecto Final **no se diseña todavía**. Se elegirá cuando toda la teoría esté revisada y las prácticas básicas hayan sido implementadas y validadas.

El futuro proyecto deberá integrar, como mínimo, modelado, ciclo de vida, comunicación, plugin o actuación, sensores y un mundo reproducible; deberá producir además resultados medibles, imágenes y una demostración.

> [!NOTE]
> TODO — Proyecto Final: diseñarlo al finalizar la teoría y la segunda fase de prácticas, sin dar preferencia automática a proyectos históricos.

---

## 🛠️ Prácticas y demostraciones

La segunda fase reemplazará los TODO de las hojas por implementaciones reales.

| Demostración futura | Qué deberá probar | Estado |
|---|---|---|
| Robot didáctico progresivo | modelo, joints, spawn y TF coherentes | TODO |
| Ground truth y actuación | diferencia entre estado impuesto y acción física | TODO |
| Robot multisensor | cámara, LiDAR, IMU y tiempo simulado | TODO |
| Mundo reproducible | recursos, actors, procedural y rendimiento | TODO |
| Multi-robot | nombres Gazebo, namespaces ROS y frames TF separados | TODO |

> [!NOTE]
> TODO — Vídeo: crear una demo global cuando exista una práctica integrada suficientemente estable.

---

## 🔗 Conexiones con otras wikis

| Disciplina | Relación con Gazebo |
|---|---|
| [ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki) | nodos, topics, services, actions, QoS, launch, parámetros y TF |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki) | transformaciones, rotaciones, álgebra y fundamentos matemáticos |
| [Visión por Computador](https://github.com/IvanCS-Chenfu/OpenCV/wiki) | modelo de cámara, procesamiento, percepción y futura explotación de imágenes simuladas |
| [Robot Manipulador](https://github.com/IvanCS-Chenfu/Manipulator-Robot/wiki) | cinemática, dinámica y futuras simulaciones de manipuladores |

**Regla editorial:** Gazebo explica cómo se representan, simulan e integran estos conceptos. La teoría transversal debe vivir en su disciplina canónica para evitar duplicación.

---

## 🔄 Gazebo Classic y Gazebo moderno

Gazebo Classic es la tecnología estudiada en esta subwiki. El Gazebo moderno ha reemplazado su arquitectura y utiliza una integración ROS diferente. Aquí solo se explicarán las diferencias imprescindibles para que el lector sepa que existe una ruta de migración.

La migración detallada se realizará en una revisión futura, cuando pueda explicarse como un bloque coherente sin mezclar APIs modernas con las de Classic.

---

## 🌐 Accesos

- 🏠 [Wiki principal del ecosistema](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
- 💻 [Repositorio Gazebo](https://github.com/IvanCS-Chenfu/Gazebo)
- 🧭 [Empezar por Instalación](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Instalacion)
