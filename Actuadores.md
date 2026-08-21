<a id="inicio"></a>
# Actuadores: modificar Models, Links y Joints

> Cómo provocar movimiento o interacción física desde Gazebo Classic. La hoja separa **imponer estado** de **aplicar dinámica**, porque aunque ambos cambien el movimiento, no representan la misma acción física.

## 📌 Ficha rápida
| Campo | Información |
|---|---|
| Nivel | Intermedio → Avanzado |
| Objetos | Model, Link, Joint |
| Magnitudes | pose, velocidad, fuerza, torque; aceleración como consecuencia/objetivo indirecto cuando proceda |
| ros2_control | No utilizado |

<a id="indice"></a>
## 📑 Índice
1. [Mapa de operaciones](#1-mapa)
2. [Imponer pose](#2-pose)
3. [Imponer velocidad](#3-velocidad)
4. [Aceleración](#4-aceleracion)
5. [Aplicar fuerza](#5-fuerza)
6. [Aplicar torque](#6-torque)
7. [Aplicar wrench en un punto](#7-wrench)
8. [Actuar sobre joints](#8-joints)
9. [Frames local/global](#9-frames)
10. [ROS 2](#10-ros2)
11. [Seguridad física y estabilidad](#11-estabilidad)

<a id="1-mapa"></a>
# 1. Mapa de operaciones

| Acción | Model | Link | Joint | Naturaleza |
|---|---:|---:|---:|---|
| leer pose | ✓ | ✓ | derivada de su geometría/links | observación |
| imponer pose | ✓ | ✓ según API | posición articular mediante API específica | cambio de estado |
| leer velocidad | ✓/links | ✓ | ✓ | observación |
| imponer velocidad | según API | ✓ | ✓ | cambio de estado/control |
| aplicar fuerza | vía links | ✓ | esfuerzo articular | dinámica |
| aplicar torque | vía links | ✓ | esfuerzo articular | dinámica |
| “imponer aceleración” | no tratar como primitiva universal | normalmente resultado de dinámica | normalmente resultado de esfuerzo/control | depende de API/modelo |

La tabla es conceptual; cada ejemplo futuro comprobará la función exacta de Gazebo 11.10.2.

<a id="2-pose"></a>
# 2. Imponer pose

Cambiar directamente la pose equivale a reposicionar una entidad. Es útil para condiciones iniciales, reset, teletransporte o tests, pero **no reproduce un actuador físico**.

```text
pose nueva → estado de simulación cambia directamente
```

No debe utilizarse para simular un motor si se pretende estudiar dinámica, contactos o consumo de esfuerzo.

<a id="3-velocidad"></a>
# 3. Imponer velocidad

Fijar velocidad puede ser útil para ruedas o pruebas controladas, pero puede saltarse parte de la dinámica que aparecería al aplicar torque. En cada ejemplo debe indicarse si la velocidad es una consigna física integrada por el solver o un estado impuesto por la API.

<a id="4-aceleracion"></a>
# 4. Aceleración

Una aceleración deseada se obtiene físicamente mediante fuerzas/torques según:

```math
F = m a
```

Y para rotación, de forma simplificada en el frame adecuado:

```math
\tau = I\alpha + \omega \times (I\omega)
```

Por tanto, esta wiki no inventará un supuesto `SetAcceleration()` universal. Si una API concreta ofrece una operación apropiada se documentará; en caso contrario se explicará cómo la aceleración emerge de fuerzas, masa, inercia y restricciones.

<a id="5-fuerza"></a>
# 5. Aplicar fuerza

Aplicar fuerza a un link modifica su movimiento a través del motor físico. El resultado depende de masa, gravedad, contactos, joints y timestep.

Fragmento conceptual C++:

```cpp
link->AddForce({Fx, Fy, Fz});
```

La función exacta y el frame se validarán en el ejemplo oficial.

<a id="6-torque"></a>
# 6. Aplicar torque

```cpp
link->AddTorque({Tx, Ty, Tz});
```

Un torque produce aceleración angular según inercia y restricciones. Aplicar torque al chasis no equivale a ejercer esfuerzo directamente sobre un joint de rueda.

<a id="7-wrench"></a>
# 7. Aplicar wrench en un punto

Un wrench combina fuerza y torque. Si una fuerza `F` se aplica en un punto desplazado `r` respecto al origen:

```math
\tau = r \times F
```

ROS 2 Iron dispone de `gazebo_msgs/srv/ApplyLinkWrench`, que permite definir `reference_frame`, `reference_point`, fuerza/torque, tiempo de inicio y duración.

```bash
ros2 interface show gazebo_msgs/srv/ApplyLinkWrench
```

<a id="8-joints"></a>
# 8. Actuar sobre joints

Sobre una articulación interesa principalmente:

- establecer posición para inicialización/prueba;
- imponer o controlar velocidad cuando corresponda;
- aplicar esfuerzo (torque o fuerza según tipo);
- respetar límites de URDF/SDF;
- distinguir eje `0` de otros ejes en joints con más DoF.

Un `revolute` usa torque; un `prismatic` usa fuerza lineal.

<a id="9-frames"></a>
# 9. Frames local y global

Antes de aplicar una fuerza hay que responder: **¿en qué frame están expresados sus componentes?**

Ejemplo: “10 N hacia delante del robot” no es el vector `(10,0,0)` del mundo si el robot está girado. Debe transformarse del frame del robot al mundo si la API espera coordenadas globales.

```math
{^W F}={^W R_B}\,{^B F}
```

<a id="10-ros2"></a>
# 10. ROS 2

Cuando exista una interfaz de `gazebo_msgs` capaz de hacer exactamente la misma operación, se crearán ejemplos C++ y Python equivalentes. Cuando una operación requiera acceso nativo a la API de Gazebo, se implementará únicamente el plugin C++.

Ejemplos de interfaces a estudiar:

- `SetEntityState` para pose/velocidad;
- `ApplyLinkWrench` para fuerza/torque sobre links;
- servicios/joint APIs disponibles en la versión instalada.

No se usará `ros2_control` en este repositorio.

<a id="11-estabilidad"></a>
# 11. Seguridad física y estabilidad

Errores comunes:

- aplicar fuerzas enormes para una masa pequeña;
- ignorar unidades SI;
- imponer pose repetidamente mientras el solver intenta satisfacer joints;
- cambiar velocidad de un link hijo ignorando restricciones;
- usar el frame equivocado;
- aplicar torque cada step sin limitar duración;
- comparar resultados con distinto timestep.

> **💻 Código completo pendiente:** para Link y Joint, ejemplos independientes de pose, velocidad, fuerza y torque; versiones C++/Python cuando ROS 2 permita equivalencia y C++ nativo cuando no.

> **🎥 Vídeo pendiente:** comparación del mismo robot teletransportado, movido imponiendo velocidad y acelerado aplicando fuerza/torque.

## Bibliografía y enlaces de interés

- [ApplyLinkWrench — gazebo_msgs 3.8.0](https://docs.ros.org/en/iron/p/gazebo_msgs/interfaces/srv/ApplyLinkWrench.html) — aplicación de wrench desde ROS 2.
- [GazeboRosState](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosState.html) — fijar/leer estado de entidades.
- [Gazebo Classic physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics) — dinámica y parámetros físicos.
- [Gazebo Classic plugins](https://classic.gazebosim.org/tutorials?cat=plugins) — acceso nativo desde C++.

---
[⬅️ Estado y telemetría](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Estado-y-telemetria) · [🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki) · [➡️ Explicación de sensores](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Explicacion-de-sensores)
