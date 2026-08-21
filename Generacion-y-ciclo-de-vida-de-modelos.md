<a id="inicio"></a>
# Generación y ciclo de vida de modelos

> Esta hoja no explica cómo escribir el robot, sino cómo **hacer aparecer, consultar, modificar, eliminar y volver a crear** entidades URDF/SDF dentro de Gazebo Classic.

## 📌 Ficha rápida
| Campo | Información |
|---|---|
| Nivel | Intermedio |
| Requisitos | URDF/Xacro/SDF, servicios ROS 2, launch |
| Interfaces | `gazebo_ros_factory`, `gazebo_ros_state`, `gazebo_msgs` |

<a id="indice"></a>
## 📑 Índice
1. [Qué significa generar una entidad](#1-spawn)
2. [Factory de Gazebo ROS](#2-factory)
3. [`SpawnEntity`](#3-spawn-entity)
4. [URDF, Xacro y SDF como entrada](#4-formatos)
5. [Python y C++](#5-python-cpp)
6. [Launch y `robot_description`](#6-launch)
7. [Multi-robot](#7-multirobot)
8. [Consultar y modificar estado](#8-estado)
9. [Eliminar y reiniciar](#9-eliminar-reset)
10. [Generación desde el propio world](#10-world)
11. [Diagnóstico](#11-diagnostico)

<a id="1-spawn"></a>
# 1. Qué significa generar una entidad

Hacer *spawn* significa insertar una nueva entidad en el mundo en tiempo de ejecución. Deben distinguirse dos casos:

- el modelo ya aparece declarado dentro del `.world` al iniciar;
- el mundo se inicia y posteriormente una interfaz factory recibe URDF/SDF y crea una entidad.

La segunda estrategia es especialmente útil desde ROS 2 y para sistemas multi-robot.

<a id="2-factory"></a>
# 2. Factory de Gazebo ROS

`libgazebo_ros_factory.so` es un SystemPlugin de `gazebo_ros` que inicializa las interfaces de factory necesarias para crear y eliminar entidades desde ROS 2.

```bash
gazebo --verbose \
  -s libgazebo_ros_init.so \
  -s libgazebo_ros_factory.so
```

Comprobar:

```bash
ros2 service list | grep entity
```

<a id="3-spawn-entity"></a>
# 3. `SpawnEntity`

En ROS 2 Iron, `gazebo_msgs/srv/SpawnEntity` contiene:

- `name`: nombre deseado de la entidad;
- `xml`: descripción completa URDF o SDF como texto;
- `robot_namespace`: namespace aplicado a interfaces ROS asociadas;
- `initial_pose`: pose de inserción;
- `reference_frame`: frame respecto al cual se interpreta esa pose.

Ejemplo conceptual por CLI:

```bash
ros2 interface show gazebo_msgs/srv/SpawnEntity
```

No conviene memorizar la estructura: `ros2 interface show` permite verificar la interfaz instalada en el propio equipo.

<a id="4-formatos"></a>
# 4. URDF, Xacro y SDF como entrada

`SpawnEntity` recibe XML, no una “ruta de archivo”. Un nodo puede:

1. abrir un `.urdf` y cargar su contenido;
2. ejecutar Xacro y usar la salida URDF;
3. abrir directamente un `.sdf`;
4. obtener el XML desde `robot_description`.

Xacro debe procesarse **antes** de enviar la petición.

```bash
xacro robot.urdf.xacro > /tmp/robot.urdf
```

<a id="5-python-cpp"></a>
# 5. Python y C++

El flujo será equivalente en ambos lenguajes cuando se cree el código definitivo:

```text
obtener XML → esperar /spawn_entity → construir request → enviar → comprobar response
```

C++ utiliza `rclcpp` y `gazebo_msgs::srv::SpawnEntity`; Python utiliza `rclpy` y `gazebo_msgs.srv.SpawnEntity`.

> **💻 Código completo pendiente:** cliente C++ y cliente Python funcionalmente equivalentes que procesen el mismo Xacro y generen el mismo robot en la misma pose.

<a id="6-launch"></a>
# 6. Launch y `robot_description`

Un launch reproducible puede iniciar:

1. Gazebo con plugins ROS;
2. `robot_state_publisher` con `robot_description`;
3. el proceso o nodo de spawn;
4. opcionalmente RViz2.

Fragmento conceptual:

```python
robot_description = Command(['xacro ', xacro_file])
```

`robot_state_publisher` no “crea” el robot en Gazebo. Publica la estructura cinemática/TF a partir del URDF. El spawn y TF son responsabilidades distintas aunque normalmente se inicien juntos.

> Para launch, nodos y parámetros consultar la [wiki de ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki).

<a id="7-multirobot"></a>
# 7. Multi-robot

Cada instancia debe resolver correctamente:

- nombre de entidad único en Gazebo;
- namespace ROS 2;
- nombres de tópicos y servicios;
- TF y posibles prefijos de frame;
- pose inicial;
- parámetros propios.

Un error frecuente es cambiar solo `robot_namespace` y olvidar que nombres de entidades, frames o plugins pueden seguir colisionando.

> **💻 Código completo pendiente:** lanzar dos robots idénticos en `(0,0)` y `(2,0)` con namespaces independientes.

<a id="8-estado"></a>
# 8. Consultar y modificar estado

El plugin de estado de `gazebo_ros` proporciona servicios para consultar/modificar pose y velocidad de entidades. En Iron existe `GetEntityState` / `SetEntityState`; interfaces antiguas como `GetLinkState` se mantienen principalmente por compatibilidad.

```bash
ros2 interface show gazebo_msgs/srv/GetEntityState
ros2 interface show gazebo_msgs/srv/SetEntityState
```

Modificar directamente pose o velocidad no equivale a aplicar una fuerza. La diferencia física se estudia en [Actuadores](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Actuadores).

<a id="9-eliminar-reset"></a>
# 9. Eliminar y reiniciar

El ciclo de vida práctico incluye:

- eliminar entidad;
- reiniciar mundo;
- reiniciar tiempo/estado según la operación disponible;
- volver a crear una entidad con nuevas condiciones iniciales.

Antes de automatizar, inspeccionar siempre los servicios presentes:

```bash
ros2 service list
ros2 service type /delete_entity
```

<a id="10-world"></a>
# 10. Generación desde el propio world

Para escenarios estáticos o reproducibles, incluir un modelo desde SDF puede ser preferible a spawnearlo dinámicamente:

```xml
<include>
  <uri>model://mi_robot</uri>
  <pose>1 0 0 0 0 0</pose>
</include>
```

La elección depende de si la entidad forma parte fija del escenario o se gestiona dinámicamente desde un sistema externo.

<a id="11-diagnostico"></a>
# 11. Diagnóstico

| Síntoma | Comprobación |
|---|---|
| `/spawn_entity` no existe | ¿se cargó factory? |
| XML vacío | ejecutar Xacro manualmente |
| entidad ya existe | cambiar `name` o eliminar anterior |
| pose inesperada | revisar `reference_frame` |
| TF correcto pero robot no aparece | TF no equivale a spawn |
| robot aparece y cae/explota | validar inercia/collision |

> **🖼️ Imagen pendiente:** Gazebo vacío y la misma escena después de spawnear dos instancias del robot.

## Bibliografía y enlaces de interés

- [SpawnEntity — gazebo_msgs 3.8.0](https://docs.ros.org/en/iron/p/gazebo_msgs/interfaces/srv/SpawnEntity.html) — definición exacta del servicio en Iron.
- [GazeboRosFactory — gazebo_ros 3.8.0](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosFactory.html) — SystemPlugin de factory.
- [GazeboRosState — gazebo_ros 3.8.0](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosState.html) — estado de entidades.
- [URDF in Gazebo](https://classic.gazebosim.org/tutorials?tut=ros_urdf) — conversión URDF/SDF.

---
[⬅️ URDF/Xacro/SDF](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Descripcion-de-modelos-URDF-Xacro-y-SDF) · [🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki) · [➡️ Comunicación Gazebo–ROS 2](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Comunicacion-Gazebo-ROS2)
