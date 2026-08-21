<a id="inicio"></a>
# Estado y telemetría de la simulación

> Leer el estado interno de Gazebo no es lo mismo que simular un sensor. Esta hoja reúne pose, orientación, velocidades, aceleraciones, estados articulares, fuerzas y propiedades físicas accesibles desde la API o mediante ROS 2.

## 📌 Ficha rápida
| Campo | Información |
|---|---|
| Nivel | Intermedio |
| Objetos | Model, Link, Joint, World |
| Acceso | API C++ nativa y, cuando exista equivalente, servicios/tópicos ROS 2 en C++/Python |

<a id="indice"></a>
## 📑 Índice
1. [Estado interno vs sensor](#1-estado-vs-sensor)
2. [Pose](#2-pose)
3. [Velocidad lineal y angular](#3-velocidad)
4. [Aceleración](#4-aceleracion)
5. [Joints](#5-joints)
6. [Fuerzas y torques](#6-fuerzas)
7. [Propiedades físicas](#7-propiedades)
8. [Frames de referencia](#8-frames)
9. [ROS 2: estado de entidades](#9-ros2)
10. [Frecuencia y derivadas numéricas](#10-frecuencia)

<a id="1-estado-vs-sensor"></a>
# 1. Estado interno vs sensor

Un “sensor de pose perfecto” que lee directamente `WorldPose()` no reproduce un dispositivo físico: consulta el **ground truth** del simulador. Es útil para validar algoritmos, generar métricas o depurar, pero debe etiquetarse como verdad terreno/estado de simulación.

Un GPS, cámara o IMU, en cambio, tienen un modelo de medida, frecuencia, ruido y limitaciones.

<a id="2-pose"></a>
# 2. Pose

La pose combina posición y orientación:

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
# 3. Velocidad lineal y angular

Un link puede tener velocidad lineal del origen/centro de masa y velocidad angular. Siempre documentar el frame en el que está expresada la magnitud.

```cpp
auto v_world = link->WorldLinearVel();
auto w_world = link->WorldAngularVel();
```

Para obtener componentes en el frame local se debe transformar el vector usando la orientación correspondiente.

<a id="4-aceleracion"></a>
# 4. Aceleración

No debe suponerse que toda magnitud tiene un getter/setter perfectamente simétrico. Cuando la API no exponga directamente la aceleración deseada, puede estimarse mediante diferencia finita:

```math
a_k \approx \frac{v_k-v_{k-1}}{t_k-t_{k-1}}
```

Esto introduce sensibilidad al timestep y al ruido numérico. Para aceleración angular se procede de forma análoga sobre velocidad angular cuando sea apropiado.

> El código antiguo de `sensores_gazebo` se conservará en `legacy` como referencia histórica de este enfoque; el ejemplo oficial futuro documentará cuidadosamente el tiempo usado para la derivada.

<a id="5-joints"></a>
# 5. Joints

Para un joint interesa normalmente:

- posición/coordenada articular;
- velocidad;
- fuerza/torque aplicado o medido por el solver según API;
- límites y propiedades;
- parent/child links.

La interpretación depende del tipo de joint: rad/rad·s⁻¹/N·m para rotación y m/m·s⁻¹/N para traslación.

<a id="6-fuerzas"></a>
# 6. Fuerzas y torques

Debe distinguirse entre:

- fuerza/torque que nosotros ordenamos aplicar;
- wrench resultante de contactos o restricciones;
- esfuerzo articular;
- lectura de un sensor force-torque configurado explícitamente.

Estas magnitudes no son intercambiables.

<a id="7-propiedades"></a>
# 7. Propiedades físicas

ROS 2 Iron mantiene servicios para consultar propiedades como masa, centro de masa y tensor de inercia de links. Es útil para verificar que el URDF/SDF fue interpretado como esperábamos.

```bash
ros2 interface show gazebo_msgs/srv/GetLinkProperties
ros2 interface show gazebo_msgs/srv/GetModelProperties
```

<a id="8-frames"></a>
# 8. Frames de referencia

Una misma velocidad o fuerza tiene coordenadas diferentes en frames diferentes. Para un vector `v`:

```math
{^B v} = {^B R_A}\,{^A v}
```

Para fuerzas aplicadas en puntos distintos aparecen además momentos por brazo de palanca:

```math
\tau = r \times F
```

Esta relación será importante en [Actuadores](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Actuadores).

<a id="9-ros2"></a>
# 9. ROS 2: estado de entidades

`gazebo_ros` proporciona un `WorldPlugin` de estado que expone servicios como `GetEntityState` y `SetEntityState` para posición y velocidad.

```bash
ros2 interface show gazebo_msgs/srv/GetEntityState
ros2 interface show gazebo_msgs/srv/SetEntityState
```

Esto permite crear ejemplos equivalentes C++/Python sin escribir un plugin nativo cuando la interfaz ROS ya cubra la operación.

<a id="10-frecuencia"></a>
# 10. Frecuencia, derivadas y muestreo

Una estimación numérica debe utilizar el **tiempo de simulación**, no asumir un `dt` constante si el callback real puede variar. Si se quiere publicar telemetría a 50 Hz pero Gazebo calcula física a 1000 Hz, conviene limitar la publicación sin perder el estado interno de alta frecuencia.

> **💻 Código completo pendiente:** C++ nativo que publique ground truth de link/joint y versión C++/Python mediante interfaces ROS 2 cuando sean equivalentes.

> **🖼️ Imagen pendiente:** RViz2 mostrando TF/pose de ground truth y terminal mostrando velocidades/aceleraciones del mismo link.

## Bibliografía y enlaces de interés

- [GazeboRosState — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosState.html) — servicios de estado.
- [GetLinkProperties](https://docs.ros.org/en/iron/p/gazebo_msgs/interfaces/srv/GetLinkProperties.html) — masa e inercia.
- [GetModelProperties](https://docs.ros.org/en/iron/p/gazebo_msgs/interfaces/srv/GetModelProperties.html) — estructura del modelo.
- [Gazebo Classic API](https://classic.gazebosim.org/tutorials) — acceso a entidades físicas y tutoriales.

---
[⬅️ Plugins](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Plugins-de-Gazebo) · [🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki) · [➡️ Actuadores](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Actuadores)
