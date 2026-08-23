<a id="inicio"></a>
# Estado y telemetría de la simulación

> Leer el estado interno de Gazebo no es lo mismo que simular un sensor. Esta hoja reúne pose, orientación, velocidades, aceleraciones, estados articulares, fuerzas y propiedades físicas accesibles desde la API o mediante ROS 2.

## 📌 Ficha rápida
| Campo | Información |
|---|---|
| Nivel | Intermedio |
| Objetos | Model, Link, Joint, World |
| Acceso | API C++ nativa y, cuando exista equivalente, servicios/tópicos ROS 2 en C++/Python |

<a id="antes-de-leer"></a>
## 🧭 Antes de leer esta página

**Conocimientos previos:** Fundamentos de Gazebo, frames y nociones de cinemática.

Antes de continuar conviene tener claras estas ideas:

- Estado interno y sensor no son sinónimos.
- Toda pose, velocidad o wrench debe interpretarse junto con su frame y su instante de tiempo.
- Las derivadas numéricas amplifican ruido y errores de muestreo incluso cuando parten de ground truth.

La hoja pertenece a **observación directa del estado interno del simulador** y su objetivo es distinguir ground truth, propiedades, frames, velocidades, aceleraciones, esfuerzos y mediciones de sensores.

<a id="indice"></a>
## 📑 Índice maestro

1. [Naturaleza del estado y ground truth](#apartado-1-naturaleza-estado)
   - 1.1. [Estado interno vs sensor](#1-estado-vs-sensor)
   - 1.2. [Qué significa “estado” en simulación](#11-estado-completo)
2. [Pose, velocidades y aceleración](#apartado-2-estado-cartesiano)
   - 2.1. [Pose](#2-pose)
   - 2.2. [Velocidad lineal y angular](#3-velocidad)
   - 2.3. [Aceleración](#4-aceleracion)
   - 2.4. [Velocidades y frames](#12-velocidades-frames)
   - 2.5. [Aceleración y derivación numérica](#13-aceleracion-numerica)
3. [Joints, esfuerzos y propiedades](#apartado-3-joints-esfuerzos)
   - 3.1. [Joints](#5-joints)
   - 3.2. [Fuerzas y torques](#6-fuerzas)
   - 3.3. [Propiedades físicas](#7-propiedades)
   - 3.4. [Fuerzas, esfuerzos y contactos](#14-esfuerzos-contactos)
4. [Frames, interfaces ROS 2 y muestreo](#apartado-4-referencia-ros)
   - 4.1. [Frames de referencia](#8-frames)
   - 4.2. [ROS 2: estado de entidades](#9-ros2)
   - 4.3. [Frecuencia, derivadas y muestreo](#10-frecuencia)

<a id="mapa-mental-general"></a>
## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    SIM["Estado interno"]
    POSE["Pose"]
    VEL["Velocidad"]
    ACC["Aceleración"]
    JOINT["Joints"]
    WRENCH["Fuerza / torque"]
    ROS["Interfaces ROS 2"]
    SIM --> POSE
    SIM --> VEL
    VEL --> ACC
    SIM --> JOINT
    SIM --> WRENCH
    SIM --> ROS
```

<a id="apartado-1-naturaleza-estado"></a>
# 1. Naturaleza del estado y ground truth

### 📚 Bibliografía del apartado

- [gazebo_ros::GazeboRosState — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosState.html)
- [gazebo_ros::GazeboRosProperties — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosProperties.html)
- [gazebo_msgs 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_msgs/)
- [Gazebo Classic — Physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Naturaleza del estado y ground truth"] --> B["Estado interno"]
    B --> C["Frame + tiempo"]
    C --> D["Telemetría interpretable"]
```

<a id="1-estado-vs-sensor"></a>
## 1.1. Estado interno vs sensor

Un “sensor de pose perfecto” que lee directamente `WorldPose()` no reproduce un dispositivo físico: consulta el **ground truth** del simulador. Es útil para validar algoritmos, generar métricas o depurar, pero debe etiquetarse como verdad terreno/estado de simulación.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Estado interno vs sensor"] --> B["Estado interno"]
    B --> C["Frame + tiempo"]
    C --> D["Telemetría interpretable"]
```

Un GPS, cámara o IMU, en cambio, tienen un modelo de medida, frecuencia, ruido y limitaciones.

<a id="11-estado-completo"></a>
## 1.2. Qué significa “estado” en simulación

El estado dinámico mínimo de un cuerpo rígido suele asociarse a pose y twist, pero una simulación contiene mucha más información:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Qué significa “estado” en simulación"] --> B["Estado interno"]
    B --> C["Frame + tiempo"]
    C --> D["Telemetría interpretable"]
```

- pose;
- velocidad lineal;
- velocidad angular;
- aceleraciones derivadas o disponibles;
- masa y tensor de inercia;
- estado de joints;
- contactos;
- fuerzas y torques;
- flags como gravedad o estático;
- tiempo de simulación.

No toda esta información tiene la misma naturaleza. Masa e inercia son **propiedades**; pose y velocidad son **estado**; una fuerza aplicada es una **entrada**; un contacto puede ser una **interacción/constraint**. Separarlas evita construir mensajes de “telemetría” que mezclan conceptos.

### 1.2.1. Ground truth

En esta Wiki `ground truth` significará una magnitud obtenida directamente del simulador con una precisión y semántica determinadas por la API, sin pasar por el modelo de un sensor físico. Puede utilizarse para:

- evaluar estimadores;
- medir error de odometría;
- comprobar frames;
- generar métricas;
- depurar controladores.

No debe presentarse como una medición disponible en un robot real.

### 💡 Ideas importantes

- El apartado **Naturaleza del estado y ground truth** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Estado interno vs sensor**, **Qué significa “estado” en simulación**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Naturaleza del estado y ground truth** conecta Estado interno vs sensor, Qué significa “estado” en simulación. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-2-estado-cartesiano"></a>
# 2. Pose, velocidades y aceleración

### 📚 Bibliografía del apartado

- [gazebo_ros::GazeboRosState — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosState.html)
- [gazebo_ros::GazeboRosProperties — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosProperties.html)
- [gazebo_msgs 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_msgs/)
- [Gazebo Classic — Physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Pose, velocidades y aceleración"] --> B["Estado interno"]
    B --> C["Frame + tiempo"]
    C --> D["Telemetría interpretable"]
```

<a id="2-pose"></a>
## 2.1. Pose

La pose combina posición y orientación:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Pose"] --> B["Estado interno"]
    B --> C["Frame + tiempo"]
    C --> D["Telemetría interpretable"]
```

```math
T = \begin{bmatrix} R & t \\ 0 & 1 \end{bmatrix}
```

En la API moderna de Gazebo Classic 11 aparecen tipos de `ignition::math` para `Pose3d`, `Vector3d` y `Quaterniond`.

Fragmento conceptual C++:

```cpp
auto pose = link->WorldPose();
auto p = pose.Pos();
auto q = pose.Rot();
```

La orientación puede expresarse como cuaternión o convertirse a RPY para presentación. Para cálculo general se recomienda evitar encadenar RPY si puede trabajarse directamente con matrices/cuaterniones.

<a id="3-velocidad"></a>
## 2.2. Velocidad lineal y angular

Un link puede tener velocidad lineal del origen/centro de masa y velocidad angular. Siempre documentar el frame en el que está expresada la magnitud.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Velocidad lineal y angular"] --> B["Estado interno"]
    B --> C["Frame + tiempo"]
    C --> D["Telemetría interpretable"]
```

```cpp
auto v_world = link->WorldLinearVel();
auto w_world = link->WorldAngularVel();
```

Para obtener componentes en el frame local se debe transformar el vector usando la orientación correspondiente.

<a id="4-aceleracion"></a>
## 2.3. Aceleración

No debe suponerse que toda magnitud tiene un getter/setter perfectamente simétrico. Cuando la API no exponga directamente la aceleración deseada, puede estimarse mediante diferencia finita:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Aceleración"] --> B["Estado interno"]
    B --> C["Frame + tiempo"]
    C --> D["Telemetría interpretable"]
```

```math
a_k \approx \frac{v_k-v_{k-1}}{t_k-t_{k-1}}
```

Esto introduce sensibilidad al timestep y al ruido numérico. Para aceleración angular se procede de forma análoga sobre velocidad angular cuando sea apropiado.

> El código antiguo de `sensores_gazebo` se conservará en `legacy` como referencia histórica de este enfoque; el ejemplo oficial futuro documentará cuidadosamente el tiempo usado para la derivada.

<a id="12-velocidades-frames"></a>
## 2.4. Velocidades y frames

Decir “velocidad del link” es incompleto. Debe indicarse:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Velocidades y frames"] --> B["Estado interno"]
    B --> C["Frame + tiempo"]
    C --> D["Telemetría interpretable"]
```

- lineal o angular;
- expresada en world o frame local;
- medida en qué punto del cuerpo;
- instante temporal;
- si es absoluta o relativa.

Para un cuerpo rígido, la velocidad lineal de dos puntos distintos difiere cuando hay rotación. Si se conoce la velocidad de un punto de referencia, la de otro punto puede relacionarse mediante la velocidad angular. Esta diferencia será importante al aplicar wrenches y al comparar ground truth con sensores.

### 2.4.1. Velocidad de joint

Un joint tiene coordenadas generalizadas propias. Para un revolute interesa posición angular y velocidad angular alrededor de su eje; para un prismatic, desplazamiento y velocidad lineal. No debe confundirse con la velocidad cartesiana del link hijo.

<a id="13-aceleracion-numerica"></a>
## 2.5. Aceleración y derivación numérica

Este subapartado desarrolla **Aceleración y derivación numérica** dentro del marco de observación directa del estado interno del simulador. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Aceleración y derivación numérica"] --> B["Estado interno"]
    B --> C["Frame + tiempo"]
    C --> D["Telemetría interpretable"]
```

La forma elemental:

```math
a_k \approx \frac{v_k-v_{k-1}}{t_k-t_{k-1}}
```

es útil para entender el concepto, pero amplifica perturbaciones. Si el intervalo temporal cambia, usar una frecuencia asumida introduce error adicional.

La futura práctica comparará:

- derivada simple;
- derivada filtrada;
- aceleración obtenida desde una API cuando exista;
- lectura de IMU, que no es sinónimo de “aceleración lineal world”.

### 2.5.1. Pausa y reset

Si el tiempo simulado no avanza, una derivada no puede dividir por un `dt` nulo. Después de un reset, el estado anterior puede dejar de ser válido. El código debe tratar explícitamente estos cambios de régimen.

### 💡 Ideas importantes

- El apartado **Pose, velocidades y aceleración** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Pose**, **Velocidad lineal y angular**, **Aceleración**, **Velocidades y frames**, **Aceleración y derivación numérica**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Pose, velocidades y aceleración** conecta Pose, Velocidad lineal y angular, Aceleración, Velocidades y frames, Aceleración y derivación numérica. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-3-joints-esfuerzos"></a>
# 3. Joints, esfuerzos y propiedades

### 📚 Bibliografía del apartado

- [gazebo_ros::GazeboRosState — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosState.html)
- [gazebo_ros::GazeboRosProperties — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosProperties.html)
- [gazebo_msgs 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_msgs/)
- [Gazebo Classic — Physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Joints, esfuerzos y propiedades"] --> B["Estado interno"]
    B --> C["Frame + tiempo"]
    C --> D["Telemetría interpretable"]
```

<a id="5-joints"></a>
## 3.1. Joints

Para un joint interesa normalmente:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Joints"] --> B["Estado interno"]
    B --> C["Frame + tiempo"]
    C --> D["Telemetría interpretable"]
```

- posición/coordenada articular;
- velocidad;
- fuerza/torque aplicado o medido por el solver según API;
- límites y propiedades;
- parent/child links.

La interpretación depende del tipo de joint: rad/rad·s⁻¹/N·m para rotación y m/m·s⁻¹/N para traslación.

<a id="6-fuerzas"></a>
## 3.2. Fuerzas y torques

Este subapartado desarrolla **Fuerzas y torques** dentro del marco de observación directa del estado interno del simulador. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Fuerzas y torques"] --> B["Estado interno"]
    B --> C["Frame + tiempo"]
    C --> D["Telemetría interpretable"]
```

Debe distinguirse entre:

- fuerza/torque que nosotros ordenamos aplicar;
- wrench resultante de contactos o restricciones;
- esfuerzo articular;
- lectura de un sensor force-torque configurado explícitamente.

Estas magnitudes no son intercambiables.

<a id="7-propiedades"></a>
## 3.3. Propiedades físicas

ROS 2 Iron mantiene servicios para consultar propiedades como masa, centro de masa y tensor de inercia de links. Es útil para verificar que el URDF/SDF fue interpretado como esperábamos.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Propiedades físicas"] --> B["Estado interno"]
    B --> C["Frame + tiempo"]
    C --> D["Telemetría interpretable"]
```

```bash
ros2 interface show gazebo_msgs/srv/GetLinkProperties
ros2 interface show gazebo_msgs/srv/GetModelProperties
```

<a id="14-esfuerzos-contactos"></a>
## 3.4. Fuerzas, esfuerzos y contactos

Este subapartado desarrolla **Fuerzas, esfuerzos y contactos** dentro del marco de observación directa del estado interno del simulador. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Fuerzas, esfuerzos y contactos"] --> B["Estado interno"]
    B --> C["Frame + tiempo"]
    C --> D["Telemetría interpretable"]
```

Conviene distinguir:

**fuerza/torque aplicados**: acciones que un plugin o servicio introduce;

**joint effort**: esfuerzo asociado a una coordenada del joint;

**contact forces**: fuerzas que aparecen como consecuencia de la resolución de contactos;

**wrench**: representación conjunta de fuerza y torque respecto a un frame y punto.

Un valor sin contexto puede parecer correcto y, sin embargo, representar otra magnitud.

> [!NOTE]
> TODO — Código: registrador de ground truth que guarde pose, twist, joint state y tiempo simulado en una estructura coherente, con pruebas de pause/reset y dos frames de referencia.

### 💡 Ideas importantes

- El apartado **Joints, esfuerzos y propiedades** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Joints**, **Fuerzas y torques**, **Propiedades físicas**, **Fuerzas, esfuerzos y contactos**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Joints, esfuerzos y propiedades** conecta Joints, Fuerzas y torques, Propiedades físicas, Fuerzas, esfuerzos y contactos. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-4-referencia-ros"></a>
# 4. Frames, interfaces ROS 2 y muestreo

### 📚 Bibliografía del apartado

- [gazebo_ros::GazeboRosState — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosState.html)
- [gazebo_ros::GazeboRosProperties — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosProperties.html)
- [gazebo_msgs 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_msgs/)
- [Gazebo Classic — Physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Frames, interfaces ROS 2 y muestreo"] --> B["Estado interno"]
    B --> C["Frame + tiempo"]
    C --> D["Telemetría interpretable"]
```

<a id="8-frames"></a>
## 4.1. Frames de referencia

Una misma velocidad o fuerza tiene coordenadas diferentes en frames diferentes. Para un vector `v`:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Frames de referencia"] --> B["Estado interno"]
    B --> C["Frame + tiempo"]
    C --> D["Telemetría interpretable"]
```

```math
{^B v} = {^B R_A}\,{^A v}
```

Para fuerzas aplicadas en puntos distintos aparecen además momentos por brazo de palanca:

```math
\tau = r \times F
```

Esta relación será importante en [Actuadores](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Actuadores).

<a id="9-ros2"></a>
## 4.2. ROS 2: estado de entidades

`gazebo_ros` proporciona un `WorldPlugin` de estado que expone servicios como `GetEntityState` y `SetEntityState` para posición y velocidad.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["ROS 2: estado de entidades"] --> B["Estado interno"]
    B --> C["Frame + tiempo"]
    C --> D["Telemetría interpretable"]
```

```bash
ros2 interface show gazebo_msgs/srv/GetEntityState
ros2 interface show gazebo_msgs/srv/SetEntityState
```

Esto permite crear ejemplos equivalentes C++/Python sin escribir un plugin nativo cuando la interfaz ROS ya cubra la operación.

<a id="10-frecuencia"></a>
## 4.3. Frecuencia, derivadas y muestreo

Una estimación numérica debe utilizar el **tiempo de simulación**, no asumir un `dt` constante si el callback real puede variar. Si se quiere publicar telemetría a 50 Hz pero Gazebo calcula física a 1000 Hz, conviene limitar la publicación sin perder el estado interno de alta frecuencia.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Frecuencia, derivadas y muestreo"] --> B["Estado interno"]
    B --> C["Frame + tiempo"]
    C --> D["Telemetría interpretable"]
```

> [!NOTE]
> TODO — Código: C++ nativo que publique ground truth de link/joint y versión C++/Python mediante interfaces ROS 2 cuando sean equivalentes.

> [!NOTE]
> TODO — Imagen: RViz2 mostrando TF/pose de ground truth y terminal mostrando velocidades/aceleraciones del mismo link.

### 💡 Ideas importantes

- El apartado **Frames, interfaces ROS 2 y muestreo** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Frames de referencia**, **ROS 2: estado de entidades**, **Frecuencia, derivadas y muestreo**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Frames, interfaces ROS 2 y muestreo** conecta Frames de referencia, ROS 2: estado de entidades, Frecuencia, derivadas y muestreo. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


## 📚 Bibliografía general de la hoja

- [gazebo_ros::GazeboRosState — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosState.html)
- [gazebo_ros::GazeboRosProperties — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosProperties.html)
- [gazebo_msgs 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_msgs/)
- [Gazebo Classic — Physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics)
- [REP-103 — Standard Units of Measure and Coordinate Conventions](https://www.ros.org/reps/rep-0103.html)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)

## ➡️ Siguiente lectura recomendada

Continúa con **[Actuadores](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Actuadores)**. La secuencia está diseñada para que los conceptos de esta hoja se utilicen inmediatamente en la siguiente.

---
[⬅️ Plugins de Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Plugins-de-Gazebo) · [🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki) · [➡️ Actuadores](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Actuadores)
